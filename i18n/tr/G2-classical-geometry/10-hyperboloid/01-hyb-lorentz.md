---
title: Lorentz formu
source: content/G2-classical-geometry/10-hyperboloid/01-hyb-lorentz.md
source_hash: "124d49de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$'ün standart iç çarpımı, sıfırdan farklı her vektörde pozitiftir. Bu kısımda son teriminin işaretini değiştiriyoruz. Yeni form negatif değerler de alır ve Cauchy-Schwarz eşitsizliği ters döner.

::: definition def:hyb-lorentz-form (Lorentz formu)
$\mathbb{R}^3$ üzerindeki **Lorentz formu** (Lorentz form) şudur:
$$\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3 = x^{\mathsf{T}} J y, \qquad J = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -1 \end{pmatrix}.$$
:::

::: lean def:hyb-lorentz-form
:::

Bölüm 10, 11 ve 12'de $\langle x, y \rangle$ parantezleri Lorentz formunu, $x \cdot y$ ise standart iç çarpımı gösterir. Form simetriktir ve çift doğrusaldır (@def:form-bilinear). Matrisi olan $J$ tersinirdir, bu yüzden form dejenere değildir (@def:form-nondegenerate) ve imzası $(2, 1)$'dir (@def:form-signature). Sylvester yasası (@thm:form-sylvester) gereğince, $\mathbb{R}^3$ üzerinde imzası $(2, 1)$ olan her formun uygun bir tabandaki matrisi $J$'dir. Yani bu tek form bütün durumları kapsar. $J^2 = I$ ve $\langle J a, x \rangle = a \cdot x$ olduğuna dikkat edin.

## Üç tür vektör

::: definition def:hyb-timelike (Zaman benzeri, uzay benzeri ve ışık benzeri vektörler)
$x \ne 0$, $\mathbb{R}^3$'ün bir vektörü olsun. $\langle x, x \rangle < 0$ ise $x$'e **zaman benzeri vektör** (timelike vector), $\langle x, x \rangle > 0$ ise **uzay benzeri vektör** (spacelike vector), $\langle x, x \rangle = 0$ ise **ışık benzeri vektör** (lightlike vector) denir.
:::

::: lean def:hyb-timelike
:::

::: definition def:hyb-light-cone (Işık konisi)
$\langle x, x \rangle = 0$, yani $x_1^2 + x_2^2 = x_3^2$ olan $x$ vektörlerinin kümesine **ışık konisi** (light cone) denir.
:::

::: lean def:hyb-light-cone
:::

$x' = (x_1, x_2)$ yazın. Bir vektör, @fig:hyb-light-cone içindeki çift koninin içinde kalıyorsa, yani $|x'| < |x_3|$ ise zaman benzeridir. Koninin dışında kalıyorsa, yani $|x'| > |x_3|$ ise uzay benzeridir. Adlar fizikten gelir. Hermann Minkowski 1908'de böyle bir formla uzayı ve zamanı tek bir uzayda birleştirdi ve zaman olarak $x_3$'ü aldı [@minkowski1909]. $0$ noktasından çıkan ışık koni boyunca yayılır, daha yavaş bir cisim ise koninin içinde hareket eder.

::: figure fig:hyb-light-cone {fig=g2-hyb-light-cone width=0.62}
$x_2 = 0$ düzlemi. Işık konisi bu düzlemi iki kesikli doğruda keser ve gölgeli bölge $x_3 > 0$ olan zaman benzeri vektörleri içerir. $e_3 = (0, 0, 1)$ noktasından geçen üst kol, @sec:hyb-model kısmındaki $\mathbf{H}^2$ kanadının bir parçasıdır.
:::

$x$ vektörünün ortogonal tümleyeni $x^{\perp} = \{ y : \langle x, y \rangle = 0 \}$ kümesidir. $x \ne 0$ için bu küme $0$'dan geçen bir düzlemdir. Standart iç çarpımdakinden farklı olarak, $x$ ışık benzeri ise $x$ kendi $x^{\perp}$ düzleminin içindedir.

::: lemma lem:hyb-complement (Zaman benzeri bir vektörün tümleyeni)
$x$ zaman benzeri olsun. O zaman $x^{\perp}$ içindeki sıfırdan farklı her $y$ için $\langle y, y \rangle > 0$ olur ve her $v$ vektörü, tek bir $a$ sayısı ve $x^{\perp}$ içindeki tek bir $z$ için $a x + z$ biçiminde yazılır.
:::

::: proof
$y \ne 0$, $x^{\perp}$ içinde olsun; bu durumda $x' \cdot y' = x_3 y_3$ olur. $y_3 = 0$ ise $\langle y, y \rangle = |y'|^2 > 0$ olur. Aksi hâlde $\mathbb{R}^2$'deki Cauchy-Schwarz eşitsizliği şunu verir:
$$|x_3| \, |y_3| = |x' \cdot y'| \le |x'| \, |y'| < |x_3| \, |y'|.$$
Böylece $|y_3| < |y'|$ ve $\langle y, y \rangle > 0$ olur. İkinci iddia için tek seçenek $a = \langle v, x \rangle / \langle x, x \rangle$ ve $z = v - a x$'tir.
:::

::: lean lem:hyb-complement
:::

Demek ki $x^{\perp}$ düzleminde Lorentz formu bir iç çarpımdır ve uzunluklar ile açılar vardır. Hiperbolik düzlemde açıların anlamlı olmasının nedeni budur.

## Ters dönen eşitsizlik

::: theorem thm:hyb-reverse-cauchy-schwarz (Ters Cauchy-Schwarz eşitsizliği) {lean="none: this library has not stated it yet"}
$x$ zaman benzeri, $y$ herhangi bir vektör olsun.

1. $\langle x, y \rangle^2 \ge \langle x, x \rangle \langle y, y \rangle$ olur; eşitlik ancak ve ancak $y$, $x$'in bir katı ise geçerlidir.
2. $y$ de zaman benzeri ise, $x_3$ ve $y_3$ aynı işaretliyken $\langle x, y \rangle < 0$, zıt işaretliyken $\langle x, y \rangle > 0$ olur.
:::

::: proof
Madde 1 için @lem:hyb-complement gereğince $z$, $x^{\perp}$ içinde olmak üzere $y = a x + z$ yazın. O zaman
$$\langle x, y \rangle^2 - \langle x, x \rangle \langle y, y \rangle = a^2 \langle x, x \rangle^2 - \langle x, x \rangle (a^2 \langle x, x \rangle + \langle z, z \rangle) = -\langle x, x \rangle \langle z, z \rangle,$$
ve bu ifade $z = 0$ olmadıkça pozitiftir. Madde 2 için: $|x' \cdot y'| \le |x'| \, |y'| < |x_3 y_3|$ olur, bu yüzden $\langle x, y \rangle = x' \cdot y' - x_3 y_3$ ifadesi $-x_3 y_3$'ün işaretini taşır.
:::

Uzay benzeri $(1, 0, 0)$ ve $(0, 1, 0)$ vektörleri için madde 1 geçersizdir, çünkü $0 < 1$.

::: check chk:hyb-lorentz
1. $(1, 1, 2)$, $(3, 4, 5)$ ve $(2, 0, 1)$ vektörlerini zaman benzeri, uzay benzeri ve ışık benzeri olarak ayırın.
2. @thm:hyb-reverse-cauchy-schwarz teoreminin 1. maddesini $x = (0, 0, 1)$ ve $y = (1, 1, 2)$ için kontrol edin.
3. $e_3^{\perp}$ içinde sıfırdan farklı bir vektör bulun. Bu vektör hangi türdendir ve @lem:hyb-complement bunu neden öngörür?
:::
