---
title: "Hızlı yöntemler ve Fourier verileri"
source: content/C6-signal-processing/10-compressed-sensing/08-cpsr-algorithms.md
source_hash: "7e8417d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uygulamada $N$ milyonlarca olabilir. O zaman elemanları normal olan bir matrisi saklayamayız ve simpleks yöntemi çok uzun sürer. Çarpımları hızlı olan matrislere, yalnızca $A$ ve $A^*$ ile çarpımları kullanan iki yönteme ve bölümün başındaki tarayıcıya bakıyoruz.

## Fourier matrisinin satırları

Tarayıcı frekansları seçer, dolayısıyla matrisi Fourier matrisinin satırlarından oluşur. Onunla bir çarpım bir hızlı Fourier dönüşümüne mal olur.

::: proposition prop:cpsr-fourier (Rastgele frekanslar, ispatsız) {lean="none: the book states this result without a proof, and its proof needs chaining bounds for random processes that Mathlib does not have"}
Şu özellikte bir $C$ sabiti vardır. $0 < \delta < 1$ ve $m \ge C \delta^{-2} k (\log N)^4$ olsun. $\{0, \dots, N - 1\}$'den $m$ tane $j_1, \dots, j_m$ frekansını bağımsız olarak ve eşit olasılıklarla seçin ve $A$'nın elemanları $1 \le l \le m$ ve $0 \le n < N$ için $\frac{1}{\sqrt m} e^{-2\pi i j_l n/N}$ olsun. O zaman en az $1 - N^{-(\log N)^3}$ olasılıkla $\delta_k \le \delta$'dır.
:::

Bir ispat [@foucartrauhut2013, Bölüm 12] kaynağındadır ve @exr:cpsr-fourier onun üzerine bir rapordur. Satırlar bağımsızdır, ama bir satırdaki elemanlar bağımsız değildir. Demek ki tek bir vektör için kuyruk sınırı @lem:cpsr-concentration lemmasınınkinden zayıftır ve bir ağ üzerinden birleşim sınırı çok şey yitirir. İspat, ağların daha ince bir seçimini gerektirir [@rudelsonvershynin2008]. Sabit tutulan bir $\delta$ ve $1$'e yakın bir olasılık için Haviv ve Regev kuvveti $4$'ten $3$'e indirdi [@havivregev2016]. Olanaklı en küçük kuvvet bilinmemektedir.

## Ayırma

Taban takibi küçük bir 1-normu ve $Ax = y$ ister. ADMM (@def:prox-admm) iki isteği sırayla ele alır. Problemi, bilinmeyenin $x$ ve $z$ olmak üzere iki kopyasıyla yazıyoruz:
$$ \text{minimize edin: } \lVert z \rVert_1 \quad \text{kısıtlar:} \quad Ax = y , \ \ x - z = 0 . $$
$\rho > 0$ parametresiyle bir adım $Ax = y$'nin çözümleri üzerine izdüşürür, yumuşak eşikleme uygular ve $u$ çarpanını düzeltir:
$$ \begin{aligned} x_{n+1} &= v + A^{\mathsf T} (A A^{\mathsf T})^{-1} (y - Av) , \qquad v = z_n - u_n , \\ z_{n+1} &= S_{1/\rho} (x_{n+1} + u_n) , \\ u_{n+1} &= u_n + x_{n+1} - z_{n+1} . \end{aligned} $$ {#eq:cpsr-splitting}

::: algorithm alg:cpsr-basis-pursuit (Ayırmayla taban takibi)
Matris, sütunlarının bir listesidir ve satırları bağımsız olmalıdır. Program $AA^{\mathsf T}$'nin üçgensel çarpanını bir kez hesaplar ve onu her adımda kullanır.

```go file=examples/C6/sensing/splitting.go region=splitting

// Splitting runs n steps of the method of multipliers for basis pursuit. The
// rows of A must be independent.
func Splitting(a [][]float64, y []float64, rho float64, n int) []float64 {
    l := factor(a) // A A^T = L L^T
    z, u := make([]float64, len(a)), make([]float64, len(a))
    for range n {
        v := make([]float64, len(a))
        for j := range v {
            v[j] = z[j] - u[j]
        }
        r := Image(a, v)
        for i := range r {
            r[i] = y[i] - r[i]
        }
        w := solve(l, r)
        for j := range v {
            x := v[j] + Dot(a[j], w) // the point of Ax = y next to v
            z[j] = sparse.Soft(x+u[j], 1/rho)
            u[j] += x - z[j]
        }
    }
    return z
}

```
:::

@thm:prox-admm-convergence gereğince $x_n - z_n \to 0$'dır ve $\lVert z_n \rVert_1$ en küçük 1-normuna yakınsar. Demek ki taban takibinin yalnız bir çözümü varsa $z_n$ ona yakınsar. Çarpan yaklaşık $m^2 N$ işleme, her adım yaklaşık $4mN$ işleme mal olur. @ex:cpsr-rows örneğinin $m = 64$ olan ilk $20$ çifti üzerinde ve $\rho = 1$ ile, $200$ adım vektörlerin $13$'ünü her elemanda $10^{-6}$'ya kadar bir hatayla bulur, $1000$ adım $20$'sini de bulur. Sayımlar için kullandığımız simpleks yöntemi sonlu sayıda adımdan sonra kesindir, ama bir adım, $m$ satırı ve $N$ sütunu olan bütün bir tabloyu değiştirir.

## Yinelemeli sert eşikleme

$k$'yi biliyorsak daha basit bir yöntem vardır. **Yinelemeli sert eşikleme** (iterative hard thresholding) $\frac12 \lVert Ax - y \rVert^2$ için bir gradyan adımı atar, sonra yalnızca en büyük $k$ elemanı tutar. $H_k(u)$, büyüklüğü en büyük olan $k$ elemanda $u$ ile aynı olan ve başka her yerde $0$ olan vektör olsun. Birkaç seçim olanaklıysa bunlardan birini alırız. Yöntem $x_0 = 0$ ile başlar ve şunu alır:
$$ x_{n+1} = H_k \big( x_n + A^* (y - A x_n) \big) . $$ {#eq:cpsr-hard}

::: algorithm alg:cpsr-hard-thresholding (Yinelemeli sert eşikleme)
`Hard` fonksiyonu $H_k$'dir ve `Dot(a[j], r)`, $A^{\mathsf T} r$'nin $j$ numaralı elemanıdır.

```go file=examples/C6/sensing/sensing.go region=threshold

// Threshold runs n steps of iterative hard thresholding for y = Ax, where x
// has at most k entries that are not 0.
func Threshold(a [][]float64, y []float64, k, n int) []float64 {
    x := make([]float64, len(a))
    for range n {
        r := Image(a, x)
        for i := range r {
            r[i] = y[i] - r[i]
        }
        u := make([]float64, len(a))
        for j := range a {
            u[j] = x[j] + Dot(a[j], r)
        }
        x = Hard(u, k)
    }
    return x
}

```
:::

::: theorem thm:cpsr-hard-thresholding (Yinelemeli sert eşiklemenin hatası) {lean="none: the error of iterative hard thresholding needs the best k-term approximation as an operator and the bound for products of sparse vectors, which the Lean files do not state"}
$3k \le N$ olsun, $x \in \mathbb{K}^N$, $k$-seyrek olsun ve $y = Ax + e$ olsun. O zaman @eq:cpsr-hard içindeki vektörler şunu sağlar:
$$ \lVert x_{n+1} - x \rVert \le 2 \delta_{3k} \lVert x_n - x \rVert + 2 \sqrt{1 + \delta_{2k}} \, \lVert e \rVert . $$ {#eq:cpsr-hard-error}
$\delta_{3k} < \frac12$ ve $e = 0$ ise $x_n \to x$ olur.
:::

::: proof
$u = x_n + A^* (y - A x_n)$ olsun; o zaman $x_{n+1} = H_k(u)$ olur. Bütün $k$-seyrek vektörler arasında $x_{n+1}$, $u$'ya en yakın olanlardan biridir ve $x$, $k$-seyrektir. Demek ki $\lVert x_{n+1} - u \rVert^2 \le \lVert x - u \rVert^2$'dir. $v = x_{n+1} - x$ ile $x_{n+1} - u = v - (u - x)$ yazar ve kareyi açarız:
$$ \lVert v \rVert^2 \le 2 \operatorname{Re} \langle v, u - x \rangle . $$ {#eq:cpsr-hard-step}
$w = x_n - x$ ile $y - A x_n = e - Aw$ ve $u - x = w - A^* A w + A^* e$'dir. Buradan şu çıkar:
$$ \langle v, u - x \rangle = \langle v, w \rangle - \langle Av, Aw \rangle + \langle Av, e \rangle . $$
$x$, $x_n$ ve $x_{n+1}$'in desteklerinin birlikte en çok $3k$ elemanı vardır ve bunlar $v$ ile $w$'nin desteklerini içerir. @lem:cpsr-disjoint gereğince ilk iki terim arasındaki fark en çok $\delta_{3k} \lVert v \rVert \lVert w \rVert$'dir. $v$, $2k$-seyrek olduğundan sonuncusu en çok $\sqrt{1 + \delta_{2k}} \, \lVert v \rVert \lVert e \rVert$'dir. Bunu @eq:cpsr-hard-step içinde yerine koyar ve $\lVert v \rVert$'ye böleriz. $v = 0$ ise gösterilecek bir şey yoktur.
:::

$\delta_{3k} \le \frac14$ için her adım hatayı yarıya indirir ve $20$ adım milyonluk bir çarpan kazandırır. Verilerdeki bir $e$ hatasıyla, $n$ adımdan sonraki hata en çok $2^{-n} \lVert x - x_0 \rVert + 4 \sqrt{1 + \delta_{2k}} \, \lVert e \rVert$'dir.

::: example ex:cpsr-hard (Taban takibine karşı eşikleme)
$k = 8$ ve $N = 256$ için, her $m$ için $200$ rastgele çift üzerinde, $300$ adım çalıştırıyoruz.

| $m$ | 64 | 96 | 128 | 160 | 192 |
| --- | --- | --- | --- | --- | --- |
| $200$ vektörden bulunanlar | 5 | 118 | 197 | 199 | 200 |

Taban takibi $64$ satırla $200$ vektörün hepsini bulur. Basit yöntem bunun yaklaşık üç katını gerektirir. Teoremi iyi sonuçları da açıklamaz. $m = 160$ için @fig:cpsr-isometry içindeki gibi rastgele bir arama $\delta_8 \ge 0.70$ bulur, dolayısıyla $2\delta_{24} > 1$'dir.
:::

## Deneylerde bir sınır çizgisi

@fig:cpsr-transition, $N = 128$ ve birçok $(m, k)$ çifti için taban takibiyle bir deney gösterir. Bir eğrinin altında rastgele vektörlerin neredeyse hepsi bulunur, üstünde neredeyse hiçbiri bulunmaz. Aralarındaki bölge dardır. Buna **seyrek geri kazanmanın faz geçişi** (phase transition of sparse recovery) denir. $m = 64$ için, test edilen $k \le 16$ değerlerinde $20$ vektörün hepsi geri gelir, $k = 32$ için $20$'nin $1$'i geri gelir. $m$, $N$ ve $k$ sabit oranlarda büyürse bölge daralır ve normal matrisler için limit eğrisi hesaplanabilir [@donohotanner2009]. Deneylerimizde basit $m = k \log \frac{eN}{k}$ formülü sınır çizgisine yakındır. Bu, rastgele vektörlerle yapılan deneylerden bir kuraldır ve bütün vektörler için ispatladığımız sınırlardan çok daha iyidir.

::: figure fig:cpsr-transition {fig=c6-cpsr-transition width=0.7}
$\mathbb{R}^{128}$'de sıfırdan farklı $k$ elemanı olan $20$ rastgele vektörden, taban takibinin $m$ rastgele ölçümden bulduklarının oranı. Koyu hücreler hepsinin bulunduğu anlamına gelir. Eğri $m = k \log \frac{eN}{k}$'dir.
:::

## Yine fantom

@fig:cpsr-scan içindeki resme dönüyoruz. Bilinmeyen, $128 \times 128 = 16\,384$ değerli bir $f$ resmidir. Değerlerin kendileri seyrek değildir, ama resim büyük bölgelerde sabittir: noktaların yalnızca $1004$'ü sağındaki noktadan ya da altındaki noktadan farklıdır. Demek ki farkların vektörü seyrektir ve bir noktadaki iki fark birlikte düzlemin bir vektörü olarak alındığında 1-normu, @sec:imgp-total-variation kısmının toplam değişimidir. Yöntem şudur:
$$ \text{minimize edin: } \operatorname{TV}(g) \quad \text{kısıtlar:} \quad \hat g(\kappa) = \hat f(\kappa) \ \text{ ölçülen şu frekanslar için: } \kappa . $$ {#eq:cpsr-tv}
ADMM bunu çözer. Kısıt üzerine izdüşüm de farklar için en küçük kareler problemi de frekanslarda basittir ve eşikleme her noktadaki farklara etki eder. $1500$ adım çalıştırdık.

| doğrular | frekansların ölçülen oranı | ötekiler için $0$ ile hata | @eq:cpsr-tv probleminin hatası |
| --- | --- | --- | --- |
| 16 | $\%12.5$ | $\%37.6$ | $\%1.8$ |
| 17 | $\%14.0$ | $\%35.6$ | yüzde $10^{-9}$'un altında |

Teoremlerimiz bu resim hakkında ne söyler? Doğrudan hiçbir şey. Frekanslar doğruların üzerindedir ve rastgele değildir. Seyrek vektör farklardan oluşur ve bunlar bir resim oluşturacak biçimde birbirine uymalıdır. Yaklaşık $1000$ sıçrama için $m = 2049$ ölçüm de ispatlardaki sayılardan uzaktır. Teori, böyle bir yöntemin neden işleyebileceğini ve hangi matrisler için işlemek zorunda olduğunu açıklar. Bu tarama için işlemesi bir gözlemdir. Aynı türden, $22$ doğrulu bir deney Candès, Romberg ve Tao'nun makalesinin başında durur [@candesrombergtao2006] ve hastanelerdeki tarayıcılar fikri başka frekans kümeleriyle kullanır [@lustig2007].

::: check chk:cpsr-algorithms
1. $A$ ortogonal bir matrisse yinelemeli sert eşikleme bir adımdan sonra hangi vektörü döndürür?
2. $\delta_{3k} = 0.1$ ve $e = 0$ olduğunu varsayın. Kaç adımdan sonra hata en çok $10^{-6} \lVert x \rVert$'dir?
3. @eq:cpsr-tv probleminin yalnız bir çözümü olması için ölçülen bir frekans kümesi neden $0$ frekansını içermelidir?
:::
