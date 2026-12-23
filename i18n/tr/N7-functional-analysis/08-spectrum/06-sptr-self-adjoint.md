---
title: "Öz-eşlenik ve normal operatörler"
source: content/N7-functional-analysis/08-spectrum/06-sptr-self-adjoint.md
source_hash: "8080392d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A2'de öz-eşlenik bir matrisin özdeğerleri gerçektir (@thm:cip-self-adjoint-real) ve normal bir matris ortonormal bir tabanda köşegendir. Bir Hilbert uzayında birinci olgu spektrum için geçerlidir ve ikincinin iki sonucu normal operatörler için geçerlidir. Bu kısımda $H \ne \{0\}$ karmaşık bir Hilbert uzayıdır ve $T \in B(H)$'dir. A2'deki gibi, $T^* = T$ ise $T$ [[self-adjoint-operator|öz-eşleniktir]], $T^* T = T T^*$ ise $T$ [[normal-operator|normaldir]].

## Sayısal değer kümesi

$\langle x, T x \rangle$'in birim vektörler üzerindeki değerleri, A2'de bir matrisin özdeğerlerinin yerini belirledikleri gibi, spektrumun yerini belirler.

::: definition def:sptr-numerical-range (Sayısal değer kümesi)
Şu kümeye, $T$ ile verilen **operatörün sayısal değer kümesi** (numerical range of the operator) denir:
$$ W(T) = \{ \langle x, T x \rangle : x \in H, \ \lVert x \rVert = 1 \} . $$
:::

::: lean def:sptr-numerical-range
:::

Cauchy-Schwarz eşitsizliği gereğince $W(T)$, $\lVert T \rVert$ yarıçaplı kapalı diskin içindedir. Her $z$ özdeğeri $W(T)$'nin içindedir: birim bir $x$ özvektörü için $\langle x, T x \rangle = z$'dir. $T$ öz-eşlenik ise $\langle x, T x \rangle = \langle T x, x \rangle$ olur; bu, $\langle x, T x \rangle$'in karmaşık eşleniğidir. Demek ki $W(T)$ gerçektir.

Toeplitz ve Hausdorff, $W(T)$'nin dışbükey olduğunu ispatladı. Matrisler için bu @exr:cip-numerical-range alıştırmasıdır ve @exr:sptr-toeplitz-hausdorff onu sınırlı operatörlere genişletir. $2 \times 2$ bir matris için $W(A)$, odakları özdeğerler olan dolu bir elipstir (@exr:spec-numerical-range-normal). @fig:sptr-numerical-range içindeki resim onu, odakları $i$ ve $1$ olan şu matris için gösteriyor:
$$ A = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix} , $$
burada köşegenin üstündeki $2$ elemanı küçük eksenin uzunluğudur. Normal bir $2 \times 2$ matris için elips yassıdır ve $W(A)$ özdeğerler arasındaki doğru parçasıdır. $y_j$'ler $x$'in, özvektörlerden oluşan ortonormal bir tabandaki koordinatları olmak üzere $\langle x, A x \rangle = \sum_j \lambda_j |y_j|^2$ olduğundan, her normal matris için $W(A)$ özdeğerlerin dışbükey örtüsüdür.

::: figure fig:sptr-numerical-range {fig=n7-sptr-numerical-range width=0.55}
Köşegeni $i$, $1$ ve köşegenin üstündeki elemanı $2$ olan $A$ üst üçgen matrisinin sayısal değer kümesi: odakları $i$ ve $1$ (noktalar), küçük ekseni $2$ olan dolu bir elips. Sınır noktaları (küçük çemberler), $24$ açıyla @alg:sptr-numerical-range algoritmasından gelir.
:::

$W(A)$'nın sınırı Hermitsel matrislerden gelir. Bir $t$ açısı için $G_t = \frac12 (e^{-it} A + e^{it} A^*)$ olsun; bu matris öz-eşleniktir. O zaman $\operatorname{Re} (e^{-it} \langle x, A x \rangle) = \langle x, G_t x \rangle$ olur. A1'in [[rayleigh-quotient|Rayleigh bölümü]] gereğince $\langle x, G_t x \rangle$'in birim vektörler üzerindeki en büyük değeri, $G_t$'nin en büyük $\mu_t$ özdeğeridir ve bu değere bir $x_t$ özvektöründe ulaşılır. Demek ki $W(A)$, $\operatorname{Re} (e^{-it} w) \le \mu_t$ yarı düzleminin içindedir ve $\langle x_t, A x_t \rangle$ noktası bu yarı düzlemin kenarındadır.

::: algorithm alg:sptr-numerical-range (Sayısal değer kümesinin sınırı)
1. girdi: karmaşık bir $n \times n$ $A$ matrisi ve açıların $m$ sayısı
2. $k = 0, \dots, m - 1$ için: $t = 2 \pi k/m$ ve $G_t = \frac12 (e^{-it} A + e^{it} A^*)$ olsun
3. $c$, $G_t$'nin Frobenius normu olmak üzere, $G_t + c I$ üzerinde kuvvet yöntemiyle, $G_t$'nin en büyük özdeğerinin birim bir $x$ özvektörünü bulun
4. $p_k = \langle x, A x \rangle$ değerini döndürün
:::

```go file=examples/N7/spectrum/spectrum.go region=numerical-range
p := make([]complex128, m)
for k := 0; k < m; k++ {
    t := 2 * math.Pi * float64(k) / float64(m)
    h := rotatedHermitian(a, t)
    x := topVector(h, frobenius(h))
    p[k] = inner(x, apply(a, x))
}
```

$c I$ kaydırması $G_t + c I$'nın bütün özdeğerlerini en az $0$ yapar, dolayısıyla kuvvet yöntemi en büyüğünü bulur. Satırları $(0, 1)$ ve $(0, 0)$ olan Jordan bloğu için $p_k$ noktalarının modülü, yuvarlama farkıyla, $\frac12$'dir.

## Öz-eşlenik operatörler

::: theorem thm:sptr-self-adjoint (Öz-eşlenik bir operatörün spektrumu)
$T \in B(H)$ öz-eşlenik olsun ve şöyle tanımlansın:
$$ a = \inf \{ \langle x, T x \rangle : \lVert x \rVert = 1 \} , \qquad b = \sup \{ \langle x, T x \rangle : \lVert x \rVert = 1 \} . $$
O zaman $\sigma(T) \subseteq [a, b]$ olur ve $a$ da $b$ de $\sigma(T)$'nin içindedir. Özel olarak $\sigma(T)$ gerçektir.
:::

::: lean thm:sptr-self-adjoint
:::

İspatı, $\lVert (z - T) x \rVert \ge \operatorname{dist}(z, [a, b]) \, \lVert x \rVert$ alt sınırıyla, @exr:sptr-self-adjoint verir.

Simetrik bir $2 \times 2$ matris için $a$ ve $b$ sayıları iki özdeğerdir. @fig:sptr-self-adjoint içindeki resim, satırları $(2, 1)$ ve $(1, 0)$ olan matrisi gösteriyor. $x = (\cos\theta, \sin\theta)$ birim vektöründe şu geçerlidir:
$$ \langle x, T x \rangle = 2 \cos^2\theta + 2 \sin\theta \cos\theta = 1 + \cos 2\theta + \sin 2\theta = 1 + \sqrt2 \, \sin \Big( 2\theta + \frac{\pi}{4} \Big) . $$
Demek ki $a = 1 - \sqrt2$ ve $b = 1 + \sqrt2$'dir; bunlar $\lambda^2 - 2\lambda - 1 = 0$'ın kökleridir.

::: figure fig:sptr-self-adjoint {fig=n7-sptr-self-adjoint width=0.8}
Satırları $(2, 1)$ ve $(1, 0)$ olan simetrik matrisin, $0 \le \theta \le \pi$ için $x = (\cos\theta, \sin\theta)$ birim vektörleri üzerindeki $\langle x, T x \rangle$ değerleri. Kesikli doğrular en küçük değer $a$ ile en büyük değer $b$'dir ve noktalar bu değerlere ulaşılan açıları işaretler.
:::

$M$ çarpma operatörü öz-eşleniktir ve $\lVert f \rVert = 1$ için $\langle f, M f \rangle = \int_0^1 x |f(x)|^2 \, dx$, $[0, 1]$ içindedir. Demek ki @thm:sptr-self-adjoint gereğince $\sigma(M) \subseteq [0, 1]$'dir. @fig:sptr-approximate içindeki resmin yaklaşık özvektörleri, herhangi bir $z \in [0, 1]$'e taşınınca öteki kapsamayı verir. Demek ki yine $\sigma(M) = [0, 1]$'dir; bu kez hiçbir ters hesaplanmamıştır.

::: proposition prop:sptr-numerical-norm (Sayısal değer kümesinden norm)
$T \in B(H)$ öz-eşlenik olsun. O zaman $\lVert T \rVert = \sup \{ |\langle x, T x \rangle| : \lVert x \rVert = 1 \}$ olur.
:::

::: proof
$c$ bu supremum olsun. O zaman Cauchy-Schwarz eşitsizliği gereğince $c \le \lVert T \rVert$'dir ve her $u$ için $|\langle u, T u \rangle| \le c \lVert u \rVert^2$ olur. $x$ ve $y$ birim vektörler olsun. $\langle x, T y \rangle = \langle T x, y \rangle$, $\langle y, T x \rangle$'in karmaşık eşleniği olduğundan şu geçerlidir:
$$ \langle x + y, T (x + y) \rangle - \langle x - y, T (x - y) \rangle = 2 \langle y, T x \rangle + 2 \langle x, T y \rangle = 4 \operatorname{Re} \langle y, T x \rangle . $$
Paralelkenar yasası gereğince sol yanın modülü en çok $c (\lVert x + y \rVert^2 + \lVert x - y \rVert^2) = 4 c$'dir. $T x \ne 0$ ise $y = T x/\lVert T x \rVert$ alın. O zaman $\operatorname{Re} \langle y, T x \rangle = \lVert T x \rVert \le c$ olur. Demek ki $\lVert T \rVert \le c$'dir.
:::

::: lean prop:sptr-numerical-norm
:::

## Normal operatörler

Öz-eşlenik bir operatör normaldir; $U^* U = U U^* = I$ olan üniter bir operatör de normaldir. Normal bir operatörün, normal bir matrisle iki ortak özelliği vardır.

::: theorem thm:sptr-normal-radius (Normal operatörler)
$T \in B(H)$ normal olsun.

1. Her $x \in H$ için $\lVert T x \rVert = \lVert T^* x \rVert$ ve her $z \in \mathbb{C}$ için $\ker (z - T) = \ker (\overline{z} - T^*)$ olur.
2. $T$'nin artık spektrumu yoktur.
3. $\lVert T^2 \rVert = \lVert T \rVert^2$ ve $r(T) = \lVert T \rVert$ olur.
:::

::: proof
Madde 1 için $\lVert T x \rVert^2 = \langle T x, T x \rangle = \langle x, T^* T x \rangle = \langle x, T T^* x \rangle = \lVert T^* x \rVert^2$ olur. $z - T$ operatörünün eşleniği $\overline{z} - T^*$'dır ve bu operatör normaldir, çünkü $z - T$ ile $\overline{z} - T^*$'ın iki çarpımı da $|z|^2 - \overline{z} T - z T^* + T^* T$'ye eşittir. Demek ki $\lVert (z - T) x \rVert = \lVert (\overline{z} - T^*) x \rVert$ olur ve iki çekirdek aynıdır.

Madde 2 için $z - T$ birebir olsun. Madde 1 gereğince $\overline{z} - T^*$ birebirdir, dolayısıyla @prop:sptr-kernel-range gereğince $z - T$'nin görüntü kümesi yoğundur. Demek ki $z \notin \sigma_r(T)$ olur.

Madde 3 için 1. maddeyi $T x$ vektörüne uygulayın: $\lVert T^2 x \rVert = \lVert T^* T x \rVert$ olur. Demek ki @thm:sptr-adjoint gereğince $\lVert T^2 \rVert = \lVert T^* T \rVert = \lVert T \rVert^2$ olur. $T$'nin her kuvveti normaldir, dolayısıyla tümevarımla $\lVert T^{2^k} \rVert = \lVert T \rVert^{2^k}$ olur. Gelfand formülü (@thm:sptr-gelfand), $n = 2^k$ kuvvetleri boyunca $r(T) = \lVert T \rVert$ verir.
:::

::: lean thm:sptr-normal-radius
:::

Öz-eşlenik $M$ operatörü için bu, $r(M) = \lVert M \rVert = 1$ verir. $V$ için bir test verir: $r(V) = 0 < 2/\pi = \lVert V \rVert$'dir, dolayısıyla $V$ normal değildir. $S^* S = I$ ve $S S^* \ne I$ olduğundan sağa kaydırma da normal değildir ve gerçekten de bir artık spektrumu vardır.

::: check chk:sptr-self-adjoint
1. Köşegen elemanları $1$ ve $i$ olan köşegen matris için $W(T)$'yi bulun.
2. $\ell^2$ üzerinde $T = S + S^*$ olsun. $T$'nin öz-eşlenik olduğunu ve $\sigma(T) \subseteq [-2, 2]$ olduğunu gösterin.
3. $T = M^2$ için @thm:sptr-self-adjoint teoremindeki $a$ ve $b$'yi bulun.
:::
