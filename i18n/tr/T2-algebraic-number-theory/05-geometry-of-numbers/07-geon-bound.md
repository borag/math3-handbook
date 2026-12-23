---
title: "Minkowski sınırı"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/07-geon-bound.md
source_hash: "007bec12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her idealde küçük bir eleman

Derecesi $n$ ve imzası $(r_1, r_2)$ olan bir $K$ sayı cismi için şöyle olsun:
$$ M_K = \Bigl( \frac4\pi \Bigr)^{r_2}\frac{n!}{n^n}\sqrt{\lvert d_K \rvert} . $$ {#eq:geon-mk}
Bu sayı $K$'nin **Minkowski sınırı**dır (Minkowski bound). Yalnızca $n$, $r_2$ ve $d_K$'ye bağlıdır.

::: theorem thm:geon-small-element (Her idealde küçük bir eleman)
$\mathcal{O}_K$'nin sıfırdan farklı her $\mathfrak{a}$ ideali, şunu sağlayan bir $\alpha \neq 0$ elemanı içerir:
$$ \lvert\operatorname{N}(\alpha)\rvert \leq M_K \operatorname{N}\mathfrak{a} . $$
:::

::: proof
$t > 0$'ı, @eq:geon-body içindeki $B_{r_1,r_2}(t)$ dışbükey cisminin hacmi tam olarak $2^n\operatorname{covol}(j_K(\mathfrak{a}))$ olacak biçimde seçin. @lem:geon-volume ve @thm:geon-covolume gereğince bu şu demektir:
$$ 2^{r_1}\Bigl( \frac\pi2 \Bigr)^{r_2}\frac{t^n}{n!} = 2^{n-r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
$n - r_1 = 2r_2$ olduğundan $2$'nin kuvvetleri $4^{r_2}$'de birleşir ve şu geçerlidir:
$$ t^n = n!\,\Bigl( \frac4\pi \Bigr)^{r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
Dışbükey cisim kompakt, dışbükey ve simetriktir. @cor:geon-compact gereğince $\mathfrak{a}$'daki bir $\alpha \neq 0$ için $j_K(\alpha)$'yı içerir. @eq:geon-norm ve @lem:geon-volume lemmasının 2. maddesi gereğince $\lvert\operatorname{N}(\alpha)\rvert \leq (t/n)^n = t^n/n^n$'dir ve bu, $M_K\operatorname{N}\mathfrak{a}$'dır.
:::

::: lean thm:geon-small-element
:::

$\lvert\operatorname{N}(\alpha)\rvert/\operatorname{N}\mathfrak{a}$ oranı pozitif bir tam sayıdır. Demek ki teorem, $K$'nin bütün idealleri için tek bir sınırla, bu tam sayının en çok $\lfloor M_K \rfloor$ yapılabileceğini söyler. Bölüm 6'nın sınıf grubu için gereksindiği budur.

::: algorithm alg:geon-bound (Minkowski sınırı)
Girdi: $n$ derecesi, $r_2$ sayısı ve $d_K$ diskriminantı. Çıktı: kayan noktalı sayı olarak $M_K$.

```go file=examples/T2/lattice/lattice.go region=bound
// Bound returns the constant M_K of a number field of degree n with r2 pairs
// of complex embeddings and the discriminant d.
func Bound(n, r2 int, d int64) float64 {
    m := math.Sqrt(math.Abs(float64(d)))
    for i := 1; i <= n; i++ {
        m *= float64(i) / float64(n) // together n!/n^n
    }
    for range r2 {
        m *= 4 / math.Pi
    }
    return m
}
```
:::

::: lean alg:geon-bound
:::

| $K$ | $n$ | $r_2$ | $d_K$ | $M_K$ |
| --- | --- | --- | --- | --- |
| $\mathbb{Q}(\sqrt{-5})$ | $2$ | $1$ | $-20$ | $2.847$ |
| $\mathbb{Q}(\sqrt{-23})$ | $2$ | $1$ | $-23$ | $3.053$ |
| $\mathbb{Q}(\sqrt{10})$ | $2$ | $0$ | $40$ | $3.162$ |
| $\mathbb{Q}(\sqrt[3]2)$ | $3$ | $1$ | $-108$ | $2.940$ |

$\mathbb{Q}(\sqrt{-5})$ için bu, disklerden gelen @eq:geon-opening-bound sınırıdır. Kuadratik cisimler için $M_K$, $\frac2\pi\sqrt{\lvert d_K \rvert}$ ya da $\frac12\sqrt{d_K}$'dir (@fig:geon-bound). Gerçek bir cismin sabiti daha iyidir.

::: figure fig:geon-bound {fig=t2-geon-bound width=0.85}
$\lvert d_K \rvert \leq 200$ olan kuadratik cisimlerin Minkowski sınırı, her cisim için bir nokta. Üstteki eğri sanal cisimler için $\frac2\pi\sqrt{\lvert d \rvert}$, alttaki eğri gerçek cisimler için $\frac12\sqrt d$'dir. $M_K = 2$ doğrusunun altında sıfırdan farklı her ideal, $\lvert\operatorname{N}(\alpha)\rvert = \operatorname{N}\mathfrak{a}$ olan bir eleman içerir, dolayısıyla her ideal esastır.
:::

::: example ex:geon-two-ideals (İki ideal)
1. $K = \mathbb{Q}(\sqrt{-23})$ ve $\omega = \frac12(1 + \sqrt{-23})$ olsun, dolayısıyla $\operatorname{N}(x + y\omega) = x^2 + xy + 6y^2$ olur. Teorem gereğince her ideal, $\operatorname{N}(\alpha) = k\operatorname{N}\mathfrak{a}$ ve $1 \leq k \leq 3$ olan bir $\alpha$ içerir. $(2, \omega)$ idealinin normu $2$'dir. Hiçbir elemanın normu $2$ değildir, çünkü $y \neq 0$, en az $\frac{23}{4}$ olan bir norm verir. Demek ki $k = 1$ olanaksızdır ve normu $4$ olan $2$ elemanı $k = 2$'yi verir.
2. $K = \mathbb{Q}(\sqrt{10})$ olsun. $\mathfrak{a} = (3, 1 + \sqrt{10})$ idealinin normu $3$'tür ve yine bir $\alpha$ için, $k \leq 3$ ile $\lvert\operatorname{N}(\alpha)\rvert = k\operatorname{N}\mathfrak{a}$'dır. $a^2 - 10b^2 = \pm3$ denkleminin çözümü yoktur, çünkü $\pm3$, $10$ modülünde bir kare değildir. $\mathfrak{a}$'nın $4 + \sqrt{10} = 3 + (1 + \sqrt{10})$ elemanının normu $6$'dır, dolayısıyla $k = 2$ olanaklıdır ve en küçük değerdir. Bu eleman $7.16\ldots$, eşleniği ise $0.83\ldots$'tür. Demek ki düzlemde $0$'a yakın değildir, ama normu küçüktür.
:::

## Sanal kuadratik durumda en kısa eleman

Teorem $\alpha$'nın var olduğunu söyler. Sanal kuadratik bir cisimde, neredeyse Öklid algoritması olan bir yöntem en iyisini bulur. Norm $\lvert\alpha\rvert^2$'dir, dolayısıyla bir düzlem kafesinin en kısa vektörünü arıyoruz. Düzlemdeki $v, w$ vektörleri için $\operatorname{Re}(v\bar w)$ onların iç çarpımıdır.

::: lemma lem:geon-reduced (Bir düzlem kafesinin indirgenmiş tabanı)
$v, w$, $\mathbb{C} = \mathbb{R}^2$'deki bir $\Lambda$ kafesinin, $\lvert v \rvert \leq \lvert w \rvert$ ve $2\lvert\operatorname{Re}(v\bar w)\rvert \leq \lvert v \rvert^2$ olan bir tabanı olsun. O zaman $\Lambda$'nın sıfırdan farklı hiçbir vektörü $v$'den kısa değildir.
:::

::: proof
$a, b$, ikisi birden $0$ olmayan tam sayılar olsun. O zaman
$$ \lvert av + bw \rvert^2 = a^2\lvert v \rvert^2 + 2ab\operatorname{Re}(v\bar w) + b^2\lvert w \rvert^2 \geq (a^2 - \lvert ab \rvert + b^2)\lvert v \rvert^2 , $$
olur ve $a^2 - \lvert ab \rvert + b^2$ pozitif bir tam sayıdır, çünkü en az $\frac12(a^2 + b^2) > 0$'dır.
:::

::: lean lem:geon-reduced
:::

::: algorithm alg:geon-short (Bir idealin en kısa elemanı) {lean="none: the input is the Hermite normal form of an ideal, which Mathlib does not have"}
Girdi: sanal kuadratik bir cismin tam sayılar halkasının, Hermite normal biçiminde verilen, sıfırdan farklı bir $\mathfrak{a}$ ideali. Çıktı: $\mathfrak{a}$'nın indirgenmiş bir $v, w$ tabanı; dolayısıyla $v$, normu en küçük olan bir elemandır.

```go file=examples/T2/lattice/lattice.go region=short
// Short returns a reduced basis v, w of the ideal a in the ring Z[w] of an
// imaginary quadratic field. The first vector v is a shortest nonzero element
// of a, so N(v) is the smallest norm.
func Short(r ideals.Ring, a ideals.Ideal) (v, w ideals.Elem) {
    v = ideals.Elem{a[0][0], a[0][1]}
    w = ideals.Elem{a[1][0], a[1][1]}
    for {
        if Pairing(r, w, w) < Pairing(r, v, v) {
            v, w = w, v
        }
        q := nearest(Pairing(r, v, w), Pairing(r, v, v))
        if q == 0 {
            return v, w
        }
        w = ideals.Elem{w[0] - q*v[0], w[1] - q*v[1]}
    }
}
```
:::

Her adım $w$'nin yerine $w - qv$ koyar; burada $q$, $\operatorname{Re}(v\bar w)/\lvert v \rvert^2$'ye en yakın bir tam sayıdır. Demek ki $v, w$ taban olarak kalır. $q = 0$ olduğunda lemmanın her iki koşulu da geçerlidir. Program sona erer, çünkü $\operatorname{N}(v) + \operatorname{N}(w)$, bir istisna dışında her adımda küçülen pozitif bir tam sayıdır. Oran tam olarak $\frac12$ ise $\operatorname{N}(w)$ aynı kalır, sıradaki oran $-\frac12$'dir ve program orada durur.

::: example ex:geon-short (Normu $103$ olan bir ideal)
$43^2 + 5 = 18 \cdot 103$ olmak üzere $\omega = \sqrt{-5}$ ve $\mathfrak{a} = (103, 43 + \omega)$ olsun. İki taban elemanından uzun olanı $103$'tür. $43 + \omega$'nın iki katını çıkarın; bu, normu $309$ olan $17 - 2\omega$'yı bırakır. Bunun iki katını $43 + \omega$'dan çıkarın; bu, normu $206$ olan $9 + 5\omega$'yı bırakır. O zaman $v = 9 + 5\omega$ ile $17 - 2\omega$'nın iç çarpımı $153 - 50 = 103 = \frac12\operatorname{N}(v)$'dir, dolayısıyla taban indirgenmiştir. $\mathfrak{a}$'daki en küçük norm $206 = 2 \cdot 103$'tür ve $\mathfrak{a}$ esas değildir.
:::

Paketin testleri programı bir aramayla karşılaştırır. $d = -1, -5, -23, -26, -163$ olan $\mathbb{Q}(\sqrt d)$ cisimlerinde normu en çok $200$ olan bütün idealler için @thm:geon-small-element teoremini kontrol ederler.

## Öteki her cismin dallanan bir asalı vardır

$\mathfrak{a} = \mathcal{O}_K$ için teoremin, diskriminant hakkında bir sonucu vardır.

::: theorem thm:geon-ramified-prime (Diskriminant $\pm1$ değildir)
$K$, derecesi $n$ olan bir sayı cismi olsun. O zaman şu geçerlidir:
$$ \lvert d_K \rvert \geq \Bigl( \frac\pi4 \Bigr)^{2r_2}\Bigl( \frac{n^n}{n!} \Bigr)^2 \geq \frac{\pi^n}{4} . $$ {#eq:geon-lower}
$K \neq \mathbb{Q}$ ise $\lvert d_K \rvert > 1$'dir ve $K$'de en az bir asal dallanır.
:::

::: proof
$\mathcal{O}_K$ ideali, $1 \leq \lvert\operatorname{N}(\alpha)\rvert \leq M_K$ olan bir $\alpha \neq 0$ içerir. Demek ki $M_K \geq 1$'dir ve bu, birinci eşitsizliktir. $2r_2 \leq n$ ve $\frac\pi4 < 1$ olduğundan ortadaki terim en az şudur:
$$ a_n = \Bigl( \frac\pi4 \Bigr)^n\Bigl( \frac{n^n}{n!} \Bigr)^2 . $$
Burada $a_1 = \frac\pi4$'tür ve
$$ \frac{a_{n+1}}{a_n} = \frac\pi4\Bigl( 1 + \frac1n \Bigr)^{2n} \geq \frac\pi4 \cdot 2^2 = \pi , $$
olur, çünkü $(1 + \frac1n)^n \geq 1 + n \cdot \frac1n = 2$'dir. Demek ki $a_n \geq \frac\pi4\pi^{n-1} = \frac{\pi^n}{4}$ olur.

$n \geq 2$ için bu en az $\frac{\pi^2}{4} = 2.46\ldots > 1$'dir. Demek ki $d_K \neq \pm1$'dir ve bir $p$ asalı $d_K$'yi böler. @thm:ramk-discriminant gereğince bu asal $K$'de dallanır.
:::

::: lean thm:geon-ramified-prime
:::

Demek ki $\mathbb{Q}$'nun kendisinden başka dallanmamış genişlemesi yoktur. Neden geometriktir. Bir $n \geq 2$ için $\lvert d_K \rvert$, $1$ olsaydı $j_K(\mathcal{O}_K)$ kafesinin eş hacmi o kadar küçük olurdu ki $K$'nin $0$'dan başka bir tam sayısının normu $-1$ ile $1$ arasında olurdu.

::: check chk:geon-bound
1. $K = \mathbb{Q}(i)$, $\mathbb{Q}(\sqrt2)$ ve $\mathbb{Q}(\sqrt{-7})$ için $M_K$'yi hesaplayın. Bu cisimlerin idealleri için ne çıkar?
2. $(2, 1 + \sqrt{-5})$ idealinin normu $2$'dir. Ona @alg:geon-short algoritmasını elle uygulayın.
3. Bir kübik cisim için $\lvert d_K \rvert \geq 13$, üç gerçek gömmesi olan bir kübik cisim için ise $d_K \geq 21$ olduğunu gösterin.
:::
