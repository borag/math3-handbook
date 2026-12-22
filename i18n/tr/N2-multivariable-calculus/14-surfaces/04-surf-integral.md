---
title: Fonksiyonların yüzey integralleri
source: content/N2-multivariable-calculus/14-surfaces/04-surf-integral.md
source_hash: "69e72110"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İnce bir metal kabuk $S$ yüzeyi biçimindedir ve $\mathbf{x}$ noktasındaki yoğunluğu $f(\mathbf{x})$ değerindedir, birimi gram bölü santimetrekaredir. Kabuğun $\mathbf{r}(u, v)$ çevresindeki küçük bir parçasının alanı yaklaşık $\lVert \mathbf{N}(u, v) \rVert \, \Delta u \, \Delta v$, kütlesi yaklaşık $f(\mathbf{r}(u, v)) \, \lVert \mathbf{N}(u, v) \rVert \, \Delta u \, \Delta v$ olur. Bütün parçalar üzerindeki toplam bir Riemann toplamıdır ve limiti kabuğun kütlesidir.

::: definition def:surface-integral-scalar (Bir fonksiyonun yüzey integrali)
$\mathbf{r}$, parametre tanım kümesi $D$ olan bir regüler yüzey yaması olsun, $S = \mathbf{r}(D)$ olsun ve $f$, $S$ üzerinde sürekli bir fonksiyon olsun. $f$ fonksiyonunun $S$ üzerindeki **yüzey integrali** (surface integral) şudur:
$$ \iint_S f \, dS = \iint_D f\big( \mathbf{r}(u, v) \big) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$ {#eq:surf-integral}
Görüntüleri yalnızca kenarları boyunca kesişen sonlu sayıda yamadan oluşan bir yüzey için bu, yamalar üzerindeki integrallerin toplamıdır.
:::

::: lean def:surface-integral-scalar
:::

Sağdaki integrand $D$ üzerinde süreklidir, bu yüzden integral vardır. $f = 1$ için @def:surface-area ile verilen alanı elde ederiz. Yüzey integrali, Bölüm 10'daki integrallerin kurallarına uyar. $f$ bakımından doğrusaldır, $f \ge 0$ olduğunda negatif değildir ve $\min f \cdot \operatorname{area}(S)$ ile $\max f \cdot \operatorname{area}(S)$ arasında kalır. Yamanın seçimine bağlı olmadığını @sec:surf-reparametrization kısmında ispatlarız.

Yüzey integraliyle, düzlemin bir bölgesi için tanımladığımız niceliklerin aynılarını tanımlarız. $f$ fonksiyonunun $S$ üzerindeki [ortalama değer]{.idx}i $\iint_S f \, dS / \operatorname{area}(S)$ ifadesidir. Yoğunluğu $\rho$ olan bir kabuğun kütlesi $M = \iint_S \rho \, dS$ olur ve kütle merkezinin koordinatları şunlardır:
$$ \bar{x} = \frac{1}{M} \iint_S x \, \rho \, dS , \qquad \bar{y} = \frac{1}{M} \iint_S y \, \rho \, dS , \qquad \bar{z} = \frac{1}{M} \iint_S z \, \rho \, dS . $$

## Örnekler

::: example ex:surf-sphere-z2 (Küre üzerinde bir integral)
$S$, orijin merkezli $a$ yarıçaplı küre olsun. $\iint_S z^2 \, dS$ integralini iki yolla hesaplarız. @ex:surf-sphere örneğindeki yama ile $z = a\cos\varphi$ ve $dS = a^2 \sin\varphi \, d\varphi \, d\theta$ olur, bu yüzden şunu buluruz:
$$ \iint_S z^2 \, dS = \int_0^{2\pi} \int_0^\pi a^2 \cos^2\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^4 \Big[ -\frac{\cos^3\varphi}{3} \Big]_0^\pi = \frac{4\pi a^4}{3} . $$
İkinci yol simetriyi kullanır. Eksenleri birbiriyle değiştiren bir uzay dönmesi küreyi kendine götürür, bu yüzden $\iint_S x^2 \, dS = \iint_S y^2 \, dS = \iint_S z^2 \, dS$ olur. Üç integralin toplamı $\iint_S a^2 \, dS = a^2 \cdot 4\pi a^2$ olduğundan her biri $4\pi a^4 / 3$ eder.
:::

İkinci yol, yüzeyi bir dönmeyle hareket ettirdiğimizde integralin değişmediği gerçeğine dayanır. Bu, @sec:surf-reparametrization kısmından çıkar, ya da doğrudan şöyle görülür: $Q$ bir ortogonal matris ise $Q\mathbf{r}$ yamasının normal vektörünün uzunluğu, @prop:cross-orthogonal gereğince $\lVert Q\mathbf{r}_u \times Q\mathbf{r}_v \rVert = \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$ olur, çünkü $Q$ uzunlukları ve iç çarpımları korur.

::: example ex:surf-hemisphere-centroid (Yarım kürenin kütle merkezi)
$H$, $a$ yarıçaplı kürenin üst yarısı olsun ve sabit yoğunluğu 1 olsun. Bu, @ex:surf-sphere örneğindeki yamanın $[0, \pi/2] \times [0, 2\pi]$ üzerindeki hâlidir ve alanı $2\pi a^2$ olur. Simetriden $\bar{x} = \bar{y} = 0$ çıkar. Yükseklik için şunu buluruz:
$$ \iint_H z \, dS = \int_0^{2\pi} \int_0^{\pi/2} a \cos\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^3 \cdot \frac{1}{2} = \pi a^3 , $$
bu yüzden $\bar{z} = \pi a^3 / (2\pi a^2) = a/2$ olur. Kabuğun kütle merkezi, merkezle tepe noktası arasının tam ortasındadır. İçi dolu yarım yuvarın kütle merkezi daha aşağıdadır, $3a/8$ yüksekliğindedir.
:::

::: example ex:surf-plane-integral (Bir düzlem parçası üzerinde integral)
$S$, $x + y + z = 1$ düzleminden üç koordinat düzleminin kestiği üçgen olsun. Bu, köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan $T$ üçgeni üzerinde $f(x, y) = 1 - x - y$ fonksiyonunun grafiğidir. Burada $\sqrt{1 + f_x^2 + f_y^2} = \sqrt{3}$ olur, bu yüzden şunu buluruz:
$$ \iint_S x \, dS = \sqrt{3} \iint_T x \, dA = \sqrt{3} \int_0^1 x (1 - x) \, dx = \frac{\sqrt{3}}{6} . $$
$S$ yüzeyinin alanı $\sqrt{3} \cdot \tfrac{1}{2}$ olduğundan $x$ değişkeninin $S$ üzerindeki ortalama değeri $1/3$ eder, bu da üçgenin merkezinin $x$-koordinatıdır.
:::

$D$ üzerinde bir $z = g(x, y)$ grafiği için @prop:graph-surface-area kuralı genel olarak şunu verir:
$$ \iint_S f \, dS = \iint_D f\big( x, y, g(x, y) \big) \sqrt{1 + g_x^2 + g_y^2} \, dA . $$ {#eq:surf-graph-integral}

::: check chk:surf-integral
1. @ex:surf-sphere-z2 örneğindeki simetri akıl yürütmesini kullanarak $a$ yarıçaplı küre üzerinde $\iint_S (x^2 + y^2) \, dS$ integralini hesaplayın.
2. Kapalı bir teneke kutu, $x^2 + y^2 = 1$, $0 \le z \le 2$ silindiri ile alttaki ve üstteki iki diskten oluşur. Bütün kutu üzerinde $\iint z \, dS$ integralini hesaplayın.
:::
