---
title: "Gelfand dönüşümü"
source: content/N7-functional-analysis/11-banach-algebras/04-gelf-transform.md
source_hash: "6543d687"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $A$'nın her elemanı, kompakt $\Delta(A)$ uzayı üzerinde sürekli bir fonksiyon olur. Bu kısımda $A$ yine birimli değişmeli bir Banach cebiridir.

::: definition def:gelf-transform (Gelfand dönüşümü)
$\hat{a} \colon \Delta(A) \to \mathbb{C}$, $\hat{a}(\varphi) = \varphi(a)$ fonksiyonuna $a \in A$'nın **Gelfand dönüşümü** (Gelfand transform) denir.
:::

::: lean def:gelf-transform
:::

$A = C(K)$ için, $\Delta(A)$'yı @prop:gelf-ck-characters ile $K$'yle özdeşleştirin. O zaman $\hat{f}(\delta_s) = f(s)$'dir, dolayısıyla $f$'nin dönüşümü $f$'nin kendisidir.

::: theorem thm:gelf-transform (Gelfand dönüşümünün özellikleri)
1. Her $\hat{a}$, $\Delta(A)$ üzerinde süreklidir ve $a \mapsto \hat{a}$, $\hat{1} = 1$ olan, $A$'dan $C(\Delta(A))$'ya bir cebir homomorfizmasıdır.
2. $\hat{a}$'nın görüntü kümesi $\sigma(a)$'dır.
3. $\lVert \hat{a} \rVert_\infty = r(a) \le \lVert a \rVert$ olur.
4. $a$, ancak ve ancak $\hat{a}$'nın sıfırı yoksa tersinirdir.
:::

::: proof
Madde 1 için, $\hat{a}$ zayıf-yıldız topolojisinin tanımı gereğince süreklidir. $a \mapsto \hat{a}$ dönüşümü doğrusaldır, $\widehat{a b}(\varphi) = \varphi(a) \varphi(b) = \hat{a}(\varphi) \hat{b}(\varphi)$ ve $\hat{1}(\varphi) = \varphi(1) = 1$ olur.

Madde 2 için, @lem:gelf-character-norm gereğince $\hat{a}(\varphi) = \varphi(a) \in \sigma(a)$'dır. $z \in \sigma(a)$ olsun. O zaman $z - a$ tersinir değildir ve @prop:gelf-maximal önermesinin 2. maddesi $\varphi(z - a) = 0$, yani $\hat{a}(\varphi) = z$ olan bir karakter verir.

Madde 3, 2. maddeden ve @prop:gelf-radius önermesinden çıkar; madde 4 ise $z = 0$ için 2. maddedir.
:::

::: lean thm:gelf-transform
:::

Demek ki dönüşüm, "$a$ tersinir midir?" sorusunu "$\hat{a}$ sıfır oluyor mu?" sorusuna çevirir. Dönüşüm birebir olmak zorunda değildir. $\hat{a}$'nın normu $\lVert a \rVert$'dan küçük olabilir. Şimdi dönüşümü Kısım 11.2'nin cebirleri için hesaplıyoruz.

## Çemberin cebiri

::: proposition prop:gelf-l1-characters ($\ell^1(\mathbb{Z})$'nin karakterleri)
$w \in \mathbb{T}$ için $\varphi_w(x) = \sum_{n \in \mathbb{Z}} x_n w^n$ dönüşümü $\ell^1(\mathbb{Z})$'nin bir karakteridir. Her karakter bu biçimdedir ve $w \mapsto \varphi_w$, $\mathbb{T}$'den $\Delta(\ell^1(\mathbb{Z}))$ üzerine bir homeomorfizmadır.
:::

::: proof
$|w| = 1$ için seri mutlak yakınsar ve Kısım 11.1'deki gruplama, $e^{i t}$ yerine $w$ ile, $\varphi_w(x * y) = \varphi_w(x) \varphi_w(y)$ verir. Demek ki $\varphi_w$ bir karakterdir. $\varphi$ bir karakter ve $w = \varphi(e_1)$ olsun. O zaman @lem:gelf-character-norm gereğince $|w| \le \lVert e_1 \rVert_1 = 1$ olur. Ayrıca $e_1 * e_{-1} = e_0$'dır, dolayısıyla $\varphi(e_{-1}) = 1/w$ ve $|1/w| \le 1$ olur. Buradan $|w| = 1$ ve her $n \in \mathbb{Z}$ için $\varphi(e_n) = w^n$ çıkar. Her $x \in \ell^1(\mathbb{Z})$, $\ell^1(\mathbb{Z})$ içinde yakınsayan $\sum_n x_n e_n$ toplamıdır ve $\varphi$ süreklidir. Demek ki $\varphi(x) = \sum_n x_n w^n = \varphi_w(x)$ olur.

$\varphi_w(e_1) = w$ olduğundan $w \mapsto \varphi_w$ dönüşümü birebirdir. Zayıf-yıldız topolojisine göre süreklidir, çünkü her $w \mapsto \varphi_w(x)$, $\mathbb{T}$ üzerinde $w$ ve $1/w$'nin polinomlarının düzgün limitidir. Kompakt $\mathbb{T}$ uzayından $\Delta(\ell^1(\mathbb{Z}))$ Hausdorff uzayı üzerine sürekli birebir örten bir dönüşüm bir homeomorfizmadır (@thm:tcpt-homeomorphism).
:::

::: lean prop:gelf-l1-characters
:::

@fig:gelf-circle içindeki resim bir karakteri çemberin bir $w$ noktası olarak gösteriyor. $\varphi(e_n) = w^n$ değerleri öteki bütün değerleri belirler.

::: figure fig:gelf-circle {fig=n7-gelf-circle width=0.5}
$\ell^1(\mathbb{Z})$'nin bir $\varphi$ karakteri, birim çemberin $w = \varphi(e_1)$ noktasıdır. $n = 1, \dots, 5$ için $w^n = \varphi(e_n)$ kuvvetleri çemberin çevresinde dolanır ve $w^{-1} = \varphi(e_{-1})$, $w$'nin ayna görüntüsüdür.
:::

$w = e^{i t}$ ile $x$'in dönüşümü $\hat{x}(\varphi_{e^{i t}}) = \sum_n x_n e^{i n t}$'dir. Demek ki $\ell^1(\mathbb{Z})$'nin Gelfand dönüşümü Fourier serisidir ve $\Delta(\ell^1(\mathbb{Z}))$, bu serinin üzerinde yaşadığı çemberdir. @thm:gelf-transform teoreminin 2. maddesi gereğince $x$'in spektrumu, Fourier serisinin görüntü kümesidir. @fig:gelf-transform içindeki resim bir örnek gösteriyor.

::: figure fig:gelf-transform {fig=n7-gelf-transform width=0.95}
Solda: $\ell^1(\mathbb{Z})$'nin $x = e_1 + \frac12 e_{-2}$ elemanı. Sağda: $e^{i t} + \frac12 e^{-2 i t}$ dönüşümünün karmaşık düzlemdeki görüntü kümesi; bu, $\sigma(x)$'tir. Eğri $0$'ın çevresinde dolanır, ama $0$'dan geçmez, dolayısıyla $x$ tersinirdir.
:::

Resimdeki spektrum eğridir, içindeki bölge değildir. $|e^{i t} + \frac12 e^{-2 i t}| = |e^{3 i t} + \frac12| \ge \frac12$ olduğundan dönüşümün sıfırı yoktur.

## Wiener lemması

::: theorem thm:gelf-wiener (Wiener lemması)
$\sum_n |c_n| < \infty$ olmak üzere $f(t) = \sum_n c_n e^{i n t}$ olsun ve her $t \in \mathbb{R}$ için $f(t) \ne 0$ olduğunu varsayalım. O zaman $\sum_n |d_n| < \infty$ olmak üzere $1/f(t) = \sum_n d_n e^{i n t}$ olur.
:::

::: proof
$x = (c_n) \in \ell^1(\mathbb{Z})$ olsun. @prop:gelf-l1-characters gereğince her karakter bir $t$ için $\varphi_{e^{i t}}$'dir ve $\hat{x}(\varphi_{e^{i t}}) = f(t) \ne 0$ olur. @thm:gelf-transform teoreminin 4. maddesi gereğince $x$'in $\ell^1(\mathbb{Z})$ içinde bir $y = (d_n)$ tersi vardır. $g(t) = \sum_n d_n e^{i n t}$ olsun. @eq:gelf-product gereğince $f g$, $x * y = e_0$'ın serisidir, dolayısıyla $f g = 1$ ve $g = 1/f$ olur.
:::

::: lean thm:gelf-wiener
:::

İspat, $1/f$'nin hiçbir katsayısı için kestirim yapmadı. Bütün iş Gelfand-Mazur teoreminde, Zorn lemmasında ve karakterlerin betimlenmesindedir.

## Katsayıların hesaplanması

Lemma $\sum_n |d_n| < \infty$ verir ve $1/f$'nin katsayılarını hesaplanabilir yapan budur. $1/f$'den $N$ tane $t_j = 2 \pi j / N$ noktasında örnek alın ve şunu tanımlayın:
$$ \tilde{d}_n = \frac{1}{N} \sum_{j = 0}^{N - 1} \frac{e^{-i n t_j}}{f(t_j)} = \sum_{m \in \mathbb{Z}} d_{n + m N} . $$
İkinci eşitlik için, mutlak yakınsayan $1/f(t_j) = \sum_k d_k e^{i k t_j}$ serisini yerine koyun ve $\frac{1}{N} \sum_j e^{i (k - n) t_j}$ toplamının, $N$ sayısı $k - n$'yi bölüyorsa $1$, bölmüyorsa $0$ olduğunu kullanın. Demek ki $|n| < N/2$ için $|\tilde{d}_n - d_n|$ hatası en çok $\sum_{|k| > N/2} |d_k|$'dir ve bu, $N \to \infty$ iken $0$'a yakınsar.

::: algorithm alg:gelf-inverse ($1/f$'nin katsayıları)
1. girdi: $f$'nin sonlu sayıdaki sıfırdan farklı $c_n$ katsayıları ve 2'nin kuvveti olan bir $N$
2. $j = 0, \dots, N - 1$ için $f(t_j)$'yi hesaplayın; bir $|f(t_j)| < 10^{-12}$ ise $f$'nin bir sıfırı olduğunu bildirin
3. $1/f(t_j)$ değerlerine hızlı Fourier dönüşümünü uygulayın ve $N$'ye bölün
4. $-N/2 < n \le N/2$ için $\tilde{d}_n$'yi döndürün
:::

```go file=examples/N7/gelfand/gelfand.go region=inverse
a := make([]complex128, n)
for j := range n {
    t := 2 * math.Pi * float64(j) / float64(n)
    f := complex(0, 0)
    for k, c := range x.C {
        f += complex(c, 0) * cmplx.Exp(complex(0, float64(x.Lo+k)*t))
    }
    if cmplx.Abs(f) < 1e-12 {
        return nil, ErrZero
    }
    a[j] = 1 / f
}
fft(a)
c := make([]complex128, n)
for m := -n/2 + 1; m <= n/2; m++ {
    c[m+n/2-1] = a[(m+n)%n] / complex(float64(n), 0)
}
return c, nil
```

İki sonlu dizinin çarpımı @eq:gelf-product formülünden gelir ve sonucu test eder.

::: algorithm alg:gelf-convolution (İki sonlu dizinin çarpımı)
1. girdi: $p \le n < p + k$ için $x_n$ ve $q \le m < q + l$ için $y_m$
2. $p + q \le n < p + q + k + l - 1$ için $z_n = 0$ olsun
3. her $(n, m)$ çifti için $x_n y_m$'yi $z_{n + m}$'ye ekleyin
4. $z$'yi döndürün
:::

```go file=examples/N7/gelfand/gelfand.go region=convolution
z := Seq{Lo: x.Lo + y.Lo, C: make([]float64, len(x.C)+len(y.C)-1)}
for i, a := range x.C {
    for j, b := range y.C {
        z.C[i+j] += a * b
    }
}
return z
```

$f = 2 + \cos t$ ve $N = 64$ için $\tilde{d}_n$ değerleri @eq:gelf-two-plus-cos açılımıyla $10^{-12}$ yakınlıkla uyuşur.

## Disk

$\ell^1(\mathbb{N})$ alt cebiri üzerinde daha çok karakter vardır, çünkü $e_1$'in orada tersi yoktur.

::: proposition prop:gelf-disc ($\ell^1(\mathbb{N})$'nin ve disk cebirinin karakterleri)
1. $w \in \overline{\mathbb{D}}$ için $\varphi_w(x) = \sum_{n \ge 0} x_n w^n$ dönüşümü $\ell^1(\mathbb{N})$'nin bir karakteridir. Her karakter bu biçimdedir ve $w \mapsto \varphi_w$, $\overline{\mathbb{D}}$'den $\Delta(\ell^1(\mathbb{N}))$ üzerine bir homeomorfizmadır.
2. $\mathcal{A}(\mathbb{D})$'nin karakterleri, $w \in \overline{\mathbb{D}}$ noktalarındaki $f \mapsto f(w)$ değerlendirmeleridir ve aynı dönüşüm $\overline{\mathbb{D}}$'den $\Delta(\mathcal{A}(\mathbb{D}))$ üzerine bir homeomorfizmadır.
:::

::: proof
Madde 1 için, seri $|w| \le 1$ iken mutlak yakınsar ve $\varphi_w$, @prop:gelf-l1-characters önermesindeki gibi çarpımsaldır. $\varphi$ bir karakter ve $w = \varphi(e_1)$ olsun. O zaman $|w| \le 1$ olur, $n \ge 0$ için $\varphi(e_n) = w^n$ olur ve süreklilik gereğince $\varphi = \varphi_w$ olur. Gerisi, $\mathbb{T}$ yerine $\overline{\mathbb{D}}$ ile, @prop:gelf-l1-characters önermesindeki gibidir.

Madde 2 için, $w \in \overline{\mathbb{D}}$'deki bir değerlendirme bir karakterdir. $\varphi$ bir karakter olsun ve $u(z) = z$ fonksiyonu için $w = \varphi(u)$ olsun. O zaman $|w| \le \lVert u \rVert_\infty = 1$ ve her $p$ polinomu için $\varphi(p) = p(w)$ olur. Her $f \in \mathcal{A}(\mathbb{D})$, $p_k$ polinomlarının düzgün limitidir ve $\varphi$ süreklidir, dolayısıyla $\varphi(f) = \lim p_k(w) = f(w)$ olur. $u$'daki değer $w$ olduğundan dönüşüm birebirdir. $\mathcal{A}(\mathbb{D})$'ye kısıtlama zayıf-yıldız yakınsamayı koruduğundan, dönüşüm $K = \overline{\mathbb{D}}$ için @prop:wtop-dirac gereğince süreklidir. @thm:tcpt-homeomorphism teoremini uygulayın.
:::

::: lean prop:gelf-disc
:::

Demek ki $e_1$'in spektrumu $\ell^1(\mathbb{Z})$ içinde $\mathbb{T}$, $\ell^1(\mathbb{N})$ içinde $\overline{\mathbb{D}}$'dir. Genel olarak $x \in \ell^1(\mathbb{N})$ için dönüşüm, kapalı disk üzerindeki $\hat{x}(w) = \sum_n x_n w^n$ kuvvet serisidir. Görüntü kümesi, $x$'in $\ell^1(\mathbb{N})$ içindeki spektrumudur. $\ell^1(\mathbb{Z})$ içinde yalnızca çember üzerindeki değerler sayılır. @fig:gelf-disc içindeki resim, spektrumu bu biçimde değişen bir eleman gösteriyor.

::: figure fig:gelf-disc {fig=n7-gelf-disc width=0.95}
Solda: kapalı diskte $\frac14$, $\frac12$, $\frac34$ ve $1$ yarıçaplı çemberler. Sağda: bunların $x = e_1 + 0.4 e_2 \in \ell^1(\mathbb{N})$'nin $\hat{x}(w) = w + 0.4 w^2$ dönüşümü altındaki görüntüleri. Boyalı bölge, $x$'in $\ell^1(\mathbb{N})$ içindeki spektrumudur. $\ell^1(\mathbb{Z})$ içindeki spektrumu yalnızca dıştaki eğridir.
:::

Resimde $\hat{x}(0) = 0$'dır, dolayısıyla $x$, $\ell^1(\mathbb{N})$ içinde tersinir değildir. Çember üzerinde $|w + 0.4 w^2| = |1 + 0.4 w| \ge 0.6$'dır, dolayısıyla $x$, $\ell^1(\mathbb{Z})$ içinde tersinirdir.

::: check chk:gelf-transform
1. $x = e_1 + e_{-1}$ için $\ell^1(\mathbb{Z})$ içinde $\sigma(x)$'i bulun.
2. $e_0 + e_1 + e_2$, $\ell^1(\mathbb{Z})$ içinde tersinir midir?
3. $x \in \ell^1(\mathbb{N})$ ve her $n$ için $x_n \ge 0$ olsun. $r(x) = \lVert x \rVert_1$ olduğunu gösterin.
:::
