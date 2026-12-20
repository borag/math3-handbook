---
title: Minimizasyon ve en dik iniş
source: content/C1-numerical-analysis/08-iterative-methods/05-itm-descent.md
source_hash: "ba676d93"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eğri bir yüzey üzerindeki bir top aşağı yuvarlanır ve en alçak noktada durur. Simetrik pozitif tanımlı bir matris için, en alçak noktası $Ax = b$ sisteminin çözümü olan bir yüzey vardır. Sistemi yalnızca $A$ ile çarpımlar kullanarak aşağı yürüyerek çözebiliriz. Bu bakış eşlenik gradyan yöntemine götürür. Onun en basit biçimi en dik iniştir.

## İkinci dereceden fonksiyon

$A$ simetrik pozitif tanımlı olsun, $x^{*} = A^{-1} b$ olsun ve
$$ f(x) = \frac{1}{2} x^{\mathsf T} A x - b^{\mathsf T} x . $$ {#eq:itm-quadratic}
[A-normu]{.idx}, yani enerji normu, $\lVert v \rVert_A = (v^{\mathsf T} A v)^{1/2}$ ile verilir. $A$ pozitif tanımlı olduğu için bu bir normdur.

::: proposition prop:itm-quadratic (Pozitif tanımlı bir sistemin ikinci dereceden fonksiyonu)
Her $y$ için
$$ f(y) - f(x^{*}) = \frac{1}{2} \lVert y - x^{*} \rVert_A^{2} , \qquad \nabla f(y) = A y - b = -r(y) , $$
olur. Burada $r(y) = b - Ay$ artıktır. Bu yüzden $x^{*}$, $f$ fonksiyonunun tek minimumudur ve $f$ değerini küçültmek, hatanın A-normunu küçültmek demektir.
:::

::: proof
$y = x^{*} + e$ koyalım ve $A x^{*} = b$ ile $A^{\mathsf T} = A$ eşitliklerini kullanalım:
$$ f(x^{*} + e) = \tfrac{1}{2} x^{*\mathsf T} A x^{*} + e^{\mathsf T} A x^{*} + \tfrac{1}{2} e^{\mathsf T} A e - b^{\mathsf T} x^{*} - b^{\mathsf T} e = f(x^{*}) + \tfrac{1}{2} e^{\mathsf T} A e . $$
Simetrik $A$ için $\frac{1}{2} x^{\mathsf T} A x$ ifadesinin gradyanı $Ax$'tir ve $b^{\mathsf T} x$ ifadesinin gradyanı $b$'dir.
:::

$f$ fonksiyonunun seviye kümeleri, eksenleri $A$'nın özvektörleri doğrultusunda olan, $x^{*}$ çevresindeki elipsoitlerdir. $\lambda$ özdeğerine ait eksenin uzunluğu $\lambda^{-1/2}$ ile orantılıdır. Bu yüzden en uzun eksenin en kısa eksene oranı $\sqrt{\kappa}$'dır. Burada $\kappa = \lambda_n/\lambda_1$ koşul sayısıdır.

Artığı $r$ olan bir $x$ noktasında olalım ve bir $p$ doğrultusunda yürüyelim. $\alpha \mapsto f(x + \alpha p)$ fonksiyonu bir paraboldür: $f(x) - \alpha p^{\mathsf T} r + \frac{1}{2} \alpha^{2} p^{\mathsf T} A p$. Minimumu, yani [kesin doğru araması]{.idx}, şu noktadadır:
$$ \alpha = \frac{p^{\mathsf T} r}{p^{\mathsf T} A p} , $$ {#eq:itm-line-search}
ve yeni artık $r - \alpha A p$, $p$'ye ortogonaldir. Bir doğrultu, ancak ve ancak $p^{\mathsf T} r \ne 0$ ise $f$ değerini düşürür.

## En dik iniş

Fonksiyon, artık olan negatif gradyan doğrultusunda en hızlı düşer. Bu, çok değişkenli analizdeki [[gradient-descent|en dik iniş yöntemidir]]. Adımı kesin olarak hesaplayabiliriz.

::: definition def:itm-steepest-descent (Bir doğrusal sistem için en dik iniş)
$A$ simetrik pozitif tanımlı olsun. $Ax = b$ için [en dik iniş]{.idx} yöntemi $x_0$ noktasından başlar ve $k = 0, 1, 2, \dots$ için şunları hesaplar:
$$ r_k = b - A x_k , \qquad \alpha_k = \frac{r_k^{\mathsf T} r_k}{r_k^{\mathsf T} A r_k} , \qquad x_{k + 1} = x_k + \alpha_k r_k . $$ {#eq:itm-steepest}
:::

Her adımda $A$ ile tek bir çarpım yeterlidir, çünkü $r_{k + 1} = r_k - \alpha_k A r_k$ aynı çarpımı yeniden kullanır:

```go file=examples/C1/iterative/iterative.go region=steepest
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(r, ar)
    alpha := dot(r, r) / dot(r, ar) // the minimum of the quadratic along r
    for i := range x {
        x[i] += alpha * r[i]
        r[i] -= alpha * ar[i] // the new residual b - Ax
    }
    res = append(res, norm(r)/nb)
}
```

Örnek: $A = \operatorname{diag}(1, 2)$, $b = (1, 2)$ ve $x_0 = 0$ için artık $r_0 = (1, 2)$'dir. Buna göre $r_0^{\mathsf T} r_0 = 5$, $r_0^{\mathsf T} A r_0 = 9$ ve $x_1 = \frac{5}{9}(1, 2)$ olur. Cevap $(1, 1)$'dir, yani hata $(1, 1)$'den $(\frac{4}{9}, -\frac{1}{9})$'a düşmüştür.

Karşı örnek: sabit bir $\tau$ ile $x_{k + 1} = x_k + \tau r_k$ yinelemesi de artık doğrultusunda yürür ama en dik iniş değildir. Bu, Richardson yinelemesidir ve $\tau > 2/\lambda_n$ olduğunda ıraksar. En dik iniş ise $f$ değerini hiçbir zaman büyütmez.

## Hız

::: theorem thm:itm-descent-rate (En dik inişin hızı)
$A$ simetrik pozitif tanımlı olsun, koşul sayısı $\kappa$ olsun ve $e_k = x^{*} - x_k$ olsun. En dik iniş şu eşitsizliği sağlar:
$$ \lVert e_{k + 1} \rVert_A \le \frac{\kappa - 1}{\kappa + 1} \lVert e_k \rVert_A . $$
:::

::: proof
$r_k = A e_k$ ve $e_{k + 1} = e_k - \alpha_k r_k$ olur. $r = r_k$ alarak açalım:
$$ \lVert e_{k + 1} \rVert_A^{2} = e_k^{\mathsf T} A e_k - 2\alpha_k r^{\mathsf T} A e_k + \alpha_k^{2} r^{\mathsf T} A r = \lVert e_k \rVert_A^{2} - \frac{(r^{\mathsf T} r)^{2}}{r^{\mathsf T} A r} . $$
$\lVert e_k \rVert_A^{2} = e_k^{\mathsf T} A e_k = r^{\mathsf T} A^{-1} r$ olduğundan bu ifade şuna eşittir:
$$ \lVert e_{k + 1} \rVert_A^{2} = \lVert e_k \rVert_A^{2} \left( 1 - \frac{(r^{\mathsf T} r)^{2}}{(r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r)} \right) . $$
Kesir, $r$ ölçeklendiğinde değişmez, bu yüzden $\lVert r \rVert_2 = 1$ alalım. Bize [Kantorovich eşitsizliği]{.idx} [@kantorovich1948] gerekir:
$$ (r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r) \le \frac{(\lambda_1 + \lambda_n)^{2}}{4 \lambda_1 \lambda_n} \qquad \text{şu koşulla: } \lVert r \rVert_2 = 1 . $$
$A$'nın her $\lambda$ özdeğeri için $(\lambda - \lambda_1)(\lambda - \lambda_n) \le 0$ olur ve $\lambda$'ya bölmek $\lambda + \lambda_1 \lambda_n / \lambda \le \lambda_1 + \lambda_n$ verir. $r = \sum_i c_i q_i$ yazalım. Burada $q_i$ ortonormal özvektörlerdir ve $\sum_i c_i^{2} = 1$'dir. O zaman
$$ r^{\mathsf T} A r + \lambda_1 \lambda_n \, r^{\mathsf T} A^{-1} r = \sum_i c_i^{2} \Bigl( \lambda_i + \frac{\lambda_1 \lambda_n}{\lambda_i} \Bigr) \le \lambda_1 + \lambda_n . $$
Aritmetik ve geometrik ortalama eşitsizliğine göre sol taraf en az $2 \bigl( \lambda_1 \lambda_n (r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r) \bigr)^{1/2}$ kadardır. Karesini alıp bölerek Kantorovich eşitsizliğini elde ederiz. O zaman
$$ 1 - \frac{4 \lambda_1 \lambda_n}{(\lambda_1 + \lambda_n)^{2}} = \frac{(\lambda_n - \lambda_1)^{2}}{(\lambda_n + \lambda_1)^{2}} = \Bigl( \frac{\kappa - 1}{\kappa + 1} \Bigr)^{2} . $$
:::

Bu hız, en iyi sabit adımlı Richardson yinelemesinin hızıyla aynıdır (@ex:itm-richardson). En dik iniş $\lambda_1$ ve $\lambda_n$ değerlerine ihtiyaç duymaz ama daha hızlı da değildir: $1 - \rho$ farkı yine yaklaşık $2/\kappa$'dır. $m = 16$ olan model problemde Go kodu 1044 en dik iniş adımı gerektirir. Bu, yaklaşık Jacobi kadardır.

Neden bu kadar yavaş? Kesin doğru araması yeni artığı eskisine ortogonal yapar, bu yüzden yürüyüş her adımda dik açıyla döner. Uzun ve dar bir vadide vadiyi tekrar tekrar geçer ve vadi boyunca az ilerler. @fig:itm-zigzag bunu $\kappa = 8$ için gösterir. Başlangıç noktası, @thm:itm-descent-rate içindeki sınırın her adımda eşitlikle sağlandığı bir noktadır.

::: figure fig:itm-zigzag {fig=c1-itm-zigzag width=0.8}
Özdeğerleri 1 ve 8 olan, $30^\circ$ döndürülmüş $2 \times 2$ bir matris için $f$ fonksiyonunun seviye kümeleri. En dik iniş (siyah) sol alttan başlar ve her adımda dik açıyla döner. Hatanın A-normu her adımda tam olarak $7/9$ oranında düşer. Eşlenik gradyanlar (vurgu rengi) aynı noktadan başlar ve merkez $x^{*}$'a iki adımda ulaşır.
:::

::: pitfall pit:itm-descent-residual
En dik iniş her adımda $f$ değerini, dolayısıyla hatanın A-normunu küçültür. Artığı küçültmesi gerekmez. $A = \operatorname{diag}(1, 100)$ ve $e_0 = (1, 0.001)$ için ilk adım $\lVert e \rVert_A$ değerini 0.70 ile çarpar ama $\lVert r \rVert_2$ değerini yaklaşık 4.9 ile çarpar (@exr:itm-cg-monotone).
:::

Zikzakın çaresi daha iyi bir adım uzunluğu seçmek değil, daha iyi bir doğrultu seçmektir. İlk adımdan sonra, sonraki doğrultu önceki doğrultular boyunca elde edilen ilerlemeyi geri almamalıdır. Eşlenik doğrultular fikri budur.

::: check chk:itm-descent
1. $A = \operatorname{diag}(2, 4)$ ve $b = (2, 4)$ için $f$, $x^{*}$ ve $f(x^{*})$ değerlerini bulun.
2. En dik inişte $r_{k + 1}^{\mathsf T} r_k = 0$ olduğunu gösterin.
3. Bir matrisin koşul sayısı $\kappa = 10^{4}$ olsun. A-normundaki hatayı $10^{6}$ kat küçültmek için yaklaşık kaç en dik iniş adımı gerekir?
:::
