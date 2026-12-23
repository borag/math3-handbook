---
title: Hiperboloit modeli
source: content/G2-classical-geometry/10-hyperboloid/02-hyb-model.md
source_hash: "22b556b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim küre, $x \cdot x = 1$ olan vektörlerin kümesidir. Lorentz formu için bunun akrabası, $\langle x, x \rangle = -1$ olan kümedir. Bu kümenin iki kanadı vardır ve biz bunlardan birini alırız.

::: definition def:hyb-hyperboloid (Hiperboloit modeli)
Hiperbolik düzlemin **hiperboloit modeli** (hyperboloid model) şu kümedir:
$$\mathbf{H}^2 = \{ x \in \mathbb{R}^3 : \langle x, x \rangle = -1, \ x_3 > 0 \},$$
Bu küme @def:hyb-distance tanımındaki uzaklık ve @def:hyb-line tanımındaki doğrularla birlikte ele alınır.
:::

::: lean def:hyb-hyperboloid
:::

Düzlemin her $(x_1, x_2)$ noktasının üstünde $\mathbf{H}^2$'nin tek bir noktası bulunur: $(x_1, x_2, \sqrt{1 + x_1^2 + x_2^2})$. En alçak nokta olan $e_3 = (0, 0, 1)$ orijinin rolünü oynar.

## Uzaklık

$x$ ve $y$, $\mathbf{H}^2$ içinde olsun. @thm:hyb-reverse-cauchy-schwarz gereğince $\langle x, y \rangle^2 \ge 1$ ve $\langle x, y \rangle < 0$ olur, yani $-\langle x, y \rangle \ge 1$. $\cosh$ fonksiyonu $[0, \infty)$ aralığını $[1, \infty)$ aralığının üzerine götürür ve orada artandır (@def:cosh). Tersi $\operatorname{arcosh}$ fonksiyonudur.

::: definition def:hyb-distance (Uzaklık)
$\mathbf{H}^2$'nin iki $x$ ve $y$ noktasının uzaklığı, şu koşulu sağlayan $d(x, y) \ge 0$ sayısıdır:
$$\cosh d(x, y) = -\langle x, y \rangle.$$
:::

::: lean def:hyb-distance
:::

Uzaklık ancak ve ancak @thm:hyb-reverse-cauchy-schwarz içinde eşitlik sağlanıyorsa $0$'dır. O zaman $y = a x$ olur ve $\langle y, y \rangle = -1$ ile $y_3 > 0$ koşulları $a = 1$ olmasını gerektirir. Üçgen eşitsizliği aşağıdaki @thm:hyb-triangle-inequality teoremidir.

::: example ex:hyb-distance (Bir kol boyunca noktalar)
$p(t) = (\sinh t, 0, \cosh t)$ olsun. Bu, her gerçek $t$ için $\mathbf{H}^2$ içinde bir noktadır. O zaman
$$-\langle p(s), p(t) \rangle = \cosh s \cosh t - \sinh s \sinh t = \cosh(t - s),$$
yani $d(p(s), p(t)) = |t - s|$ olur. @fig:hyb-light-cone içindeki kol birim hızla çizilir.
:::

## Doğrular

Küre üzerinde bir büyük çember, $0$'dan geçen bir düzlemle kesilir. Burada da aynı doğruları alırız.

::: definition def:hyb-line (Hiperbolik doğru)
$W$, $0$'dan geçen bir düzlem olmak üzere boş olmayan bir $\mathbf{H}^2 \cap W$ kümesine **hiperbolik doğru** (hyperbolic line) denir.
:::

::: lean def:hyb-line
:::

$0$'dan geçen bir düzlem, bir $a \ne 0$ için $\{ x : a \cdot x = 0 \}$ kümesidir. $n = J a$ ile bu düzlem $n^{\perp}$ olur ve $n$ vektörüne $\mathbf{H}^2 \cap n^{\perp}$ doğrusunun bir normali deriz.

::: proposition prop:hyb-line-normal (Doğruların normalleri) {lean="none: this library has not stated it yet"}
$n \ne 0$ olsun. $n^{\perp}$ düzlemi $\mathbf{H}^2$ ile ancak ve ancak $n$ uzay benzeri ise kesişir.
:::

::: proof
$n^{\perp}$ düzlemi $\mathbf{H}^2$'nin bir $x$ noktasını içeriyorsa $n$, $x^{\perp}$ içinde yer alır ve @lem:hyb-complement gereğince $n$ uzay benzeridir. Tersine, $n$ uzay benzeri olsun. $n^{\perp}$ düzleminin bir ortogonal tabanı (@thm:form-orthogonal-basis), $n$ ile birlikte $\mathbb{R}^3$'ün bir ortogonal tabanıdır. Sylvester yasası gereğince bu tabanda $\langle v, v \rangle < 0$ olan bir $v$ vektörü vardır ve $v \ne n$ olur. $v$'nin bir katı, $\mathbf{H}^2$'nin $n^{\perp}$ içindeki bir noktasıdır.
:::

Bundan sonra normal derken $\langle n, n \rangle = 1$ olan bir birim normali kastederiz. Birim normal işaret farkıyla belirlidir ve normali $n$ olan doğruyu $L_n$ ile gösteririz (@fig:hyb-lines).

::: figure fig:hyb-lines {fig=g2-hyb-lines width=0.72}
Normali $m = (\cosh 0.6, 0, \sinh 0.6)$ olan düzlem, kanadı $p = (\sinh 0.6, 0, \cosh 0.6)$ noktasından geçen bir hiperbolik doğru boyunca keser. Normal ışık konisinin dışındadır. Öklid anlamında düzleme dik değildir.
:::

$p$, $L_n$ üzerinde olsun. @lem:hyb-complement gereğince $n^{\perp} \cap p^{\perp}$ doğrusu $\langle u, u \rangle = 1$ olan bir $u$ vektörü içerir ve $p$ ile $u$, $n^{\perp}$ düzlemini gerer. @thm:hyb-reverse-cauchy-schwarz teoreminin 2. maddesi gereğince $a p + b u$ vektörü $b^2 - a^2 = -1$ ve $a > 0$ olduğunda $\mathbf{H}^2$ içinde yer alır. Bu yüzden
$$L_n = \{ \gamma(t) = \cosh t \, p + \sinh t \, u : t \in \mathbb{R} \},$$
ve @ex:hyb-distance örneğindeki gibi $d(\gamma(s), \gamma(t)) = |t - s|$ olur. Her doğru, $\mathbb{R}$'nin bir kopyasıdır.

::: proposition prop:hyb-unique-line (İki noktadan geçen doğru) {lean="none: this library has not stated it yet"}
$\mathbf{H}^2$'nin iki farklı $x$ ve $y$ noktasından tek bir hiperbolik doğru geçer. $\langle n, n \rangle = 1$ olacak biçimde ölçeklenmiş $J(x \times y)$ vektörü bu doğrunun bir normalidir.
:::

::: proof
Noktalar birbirinin katı değildir, bu yüzden $0$'dan geçen tek bir düzlemi gerer. $n = J(x \times y)$ için $\langle n, x \rangle = (x \times y) \cdot x = 0$ olur ve aynı biçimde $\langle n, y \rangle = 0$ bulunur. Vektörel çarpım $0$ değildir (@def:cross-product).
:::

## Açılar ve üçgen eşitsizliği

$x \ne y$, aralarındaki uzaklık $a$ olan iki nokta olsun. $x + \langle x, y \rangle y$ vektörü $y^{\perp}$ içinde yer alır ve formun bu vektörün kendisiyle değeri $\langle x, y \rangle^2 - 1 = \sinh^2 a$ olur. Bu yüzden $y^{\perp}$ içindeki bir $u$ birim vektörü, yani $y$'den $x$'e doğru yön için şu eşitlik geçerlidir:
$$x = \cosh a \, y + \sinh a \, u$$
$y^{\perp}$ üzerinde form bir iç çarpımdır.

::: definition def:hyb-angle (Açı)
$x$ ve $z$, $y$'den farklı noktalar olsun; $y$'den bu noktalara doğru yönler $u$ ve $v$ olsun. $y$ noktasında $x$'e ve $z$'ye giden doğru parçaları arasındaki açı, $[0, \pi]$ aralığında $\cos \theta = \langle u, v \rangle$ olan $\theta$ sayısıdır.
:::

::: lean def:hyb-angle
:::

::: theorem thm:hyb-triangle-inequality (Üçgen eşitsizliği) {lean="none: the proof is long and is left to a later pass"}
$\mathbf{H}^2$'nin $x$, $y$, $z$ noktaları için $a = d(y, x)$, $b = d(y, z)$ ve $y$ noktasındaki açı $\theta$ ise şu eşitlik geçerlidir:
$$\cosh d(x, z) = \cosh a \cosh b - \sinh a \sinh b \cos \theta.$$
Dolayısıyla $d(x, z) \le d(x, y) + d(y, z)$ olur; eşitlik ancak ve ancak $y$, $x$ ile $z$'den geçen doğru üzerinde ve bu iki noktanın arasında ise sağlanır.
:::

::: proof
$a, b > 0$ için $x = \cosh a \, y + \sinh a \, u$ ve $z = \cosh b \, y + \sinh b \, v$ yazın. $u$ ve $v$, $y^{\perp}$ içinde olduğundan $-\langle x, z \rangle$ değeri sağ taraftaki ifadeye eşittir. Şimdi $\langle u, v \rangle \ge -1$ olur ve eşitlik yalnızca $v = -u$ için sağlanır. Bu yüzden $\cosh d(x, z) \le \cosh(a + b)$ bulunur. Eşitlik durumunda $x$ ve $z$, $\cosh t \, y + \sinh t \, u$ doğrusu üzerinde, $t = a$ ve $t = -b$ değerlerine karşılık gelen noktalardır.
:::

Demek ki $d$ bir metriktir. Formül, @sec:hyb-trigonometry kısmının temeli olan hiperbolik kosinüs teoremidir.

::: check chk:hyb-model
1. $(0, 1)$ noktasının üstündeki $\mathbf{H}^2$ noktasını ve bu noktanın $e_3$'e uzaklığını bulun.
2. $e_3$ ile $(\sinh 1, 0, \cosh 1)$ noktalarından geçen doğrunun bir birim normalini bulun.
3. $(0, 0, 1)$ bir hiperbolik doğrunun normali midir? $(1, 1, 1)$ midir?
:::
