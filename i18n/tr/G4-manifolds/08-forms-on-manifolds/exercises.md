---
title: Alıştırmalar
source: content/G4-manifolds/08-forms-on-manifolds/exercises.md
source_hash: "9874de1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dfm-wedge-compute {level=1}
$\mathbb{R}^3$ ve $\mathbb{R}^4$ üzerindeki şu kama çarpımlarını @eq:dfm-wedge ve @sec:dfm-alternating kısmındaki kurallarla hesaplayın.

1. $(dx + dy) \wedge (dx - dy)$.
2. $(dx + 2 \, dy + dz) \wedge (dy - dz)$.
3. $\mathbb{R}^4$ üzerinde $(x, y, z, w)$ koordinatlarıyla $(dx \wedge dy + dz \wedge dw) \wedge (dx \wedge dy + dz \wedge dw)$.
:::

::: exercise exr:dfm-wedge-eval {level=1}
$\mathbb{R}^3$ üzerinde $\alpha = dx \wedge dy + 3 \, dy \wedge dz$ olsun ve $u = (1, 0, 2)$, $v = (0, 1, 1)$ alın.

1. $\alpha(u, v)$ değerini @eq:dfm-wedge-det ile hesaplayın.
2. Her $u$ ve $v$ için $\alpha(u, v) = n \cdot (u \times v)$ olacak şekilde $n$ vektörünü bulun ve madde 1'deki değeri onunla kontrol edin.
3. $\alpha(u, v) = 0$ olan, paralel olmayan iki $u$, $v$ vektörü bulun. Böyle bütün düzlemlerin ortak özelliği nedir?
:::

::: exercise exr:dfm-interior {level=1}
Şu içsel çarpımları @eq:dfm-interior-covectors ile hesaplayın.

1. $X = \partial_x$ için ve $X = -y \, \partial_x + x \, \partial_y$ dönme alanı için $i_X(dx \wedge dy)$.
2. $X = \partial_x$ için ve $X = x \, \partial_x + y \, \partial_y + z \, \partial_z$ için $i_X(dx \wedge dy \wedge dz)$.
3. Madde 2'deki ikinci alan için $i_X i_X (dx \wedge dy \wedge dz) = 0$ olduğunu kontrol edin.
:::

::: exercise exr:dfm-polar-pullback {level=1}
$P(r, t) = (r \cos t, r \sin t)$ olsun. $P^*(x \, dy - y \, dx)$, $P^*(x \, dx + y \, dy)$ ve $P^*(dx \wedge dy)$ ifadelerini @sec:dfm-pullback kısmındaki kurallarla hesaplayın. Sonuncuyu @prop:dfm-top-pullback ile karşılaştırarak kontrol edin.
:::

::: exercise exr:dfm-curl-grad {level=2}
@eq:dfm-grad-curl-div eşitliğini kullanarak, $\mathbb{R}^3$'ün bir açık kümesinde bir $f$ fonksiyonu için $d(df) = 0$ olmasının $\operatorname{curl} \operatorname{grad} f = 0$ özdeşliği olduğunu gösterin. Sonra bir $1$-form $\omega$ için $d(d\omega) = 0$ olmasının $\operatorname{div} \operatorname{curl} F = 0$ özdeşliği olduğunu gösterin. İki özdeşliği de $f = x^2 y z$ ve $F = (yz, xz^2, x^3)$ üzerinde kontrol edin.
:::

::: exercise exr:dfm-angle-not-exact {level=2}
$\mathbb{R}^2 \setminus \{0\}$ üzerinde $d\theta = (x \, dy - y \, dx)/(x^2 + y^2)$ olsun.

1. $d\theta$ formunun kapalı olduğunu gösterin.
2. $c(s) = (0.2 + 1.3 \cos s, -0.1 + 0.9 \sin s)$, @fig:dfm-angle içindeki $A$ döngüsü olsun. Bir $f$ fonksiyonu için $d\theta = df$ olduğunu varsayın. $\int_0^{2\pi} (c^* d\theta) = 0$ olduğunu gösterin ve resmin bununla neden çeliştiğini açıklayın.
3. Resimdeki $B$ döngüsü $x > 0$ yarı düzleminde yer alır. Bu yarı düzlemde $df = d\theta$ olan bir $f$ fonksiyonu bulun ve $B$ üzerindeki integralin neden $0$ olduğunu açıklayın.
:::

::: exercise exr:dfm-sphere-stereo {level=2}
$S^2$'nin güney haritası $\varphi_S(x, y, z) = (x, y)/(1 + z)$ için ters dönüşüm $\psi_S(w) = (2w_1, 2w_2, 1 - \lvert w \rvert^2)/(1 + \lvert w \rvert^2)$'dir.

1. $\psi_S(0)$ kuzey kutbu olmak üzere, $w = 0$ noktasında $\psi_S^*\omega$ ifadesini hesaplayın.
2. Her yerde $\psi_S^*\omega = 4 (1 + \lvert w \rvert^2)^{-2} \, dw_1 \wedge dw_2$ olduğunu gösterin. $w = u/\lvert u \rvert^2$ geçiş dönüşümünü, @eq:dfm-area-stereo eşitliğini ve @prop:dfm-top-pullback önermesini kullanın.
3. İki harita arasındaki işaret değişimini açıklayın.
:::

::: exercise exr:dfm-cartan-functions {level=2}
1. @eq:dfm-cartan ile verilen Cartan formülünü bir $f$ fonksiyonu için ve onun $df$ diferansiyeli için kontrol edin.
2. $\mathbb{R}^2$ üzerinde $X = -y \, \partial_x + x \, \partial_y$ olsun. $\mathcal{L}_X(x \, dy)$ ifadesini Cartan formülüyle ve @eq:dfm-lie-coordinates ile hesaplayın.
3. Aynı alan için $\mathcal{L}_X(dx \wedge dy)$ ifadesini hesaplayın ve bunun akış için ne anlama geldiğini söyleyin.
:::

::: exercise exr:dfm-pendulum {level=2}
$\omega = dq \wedge dp$ ile $T^*S^1$ silindiri üzerinde $H = \frac12 p^2 - \cos q$ olsun.

1. $X_H$ alanını @eq:dfm-hamiltonian eşitliğinden hesaplayın ve $X_H H = 0$ olduğunu kontrol edin.
2. $0 < k < 1$ için $q = 2 \arcsin(k \sin s)$, $p = 2k \cos s$ eğrisi üzerinde $H = 2k^2 - 1$ olduğunu ve $p = \pm 2 \cos(q/2)$ üzerinde $H = 1$ olduğunu gösterin.
3. Silindir üzerinde $X_H$ alanının sıfırlarını ve her birinde $H$'nin değerini bulun.
4. Alan formuyla $S^2$ üzerinde $H = x$ için $X_H$ alanını bulun.
:::

::: exercise exr:dfm-torus-forms {level=2}
$(\theta, \varphi)$ açılarıyla $T^2$ simidi üzerinde $F(\theta, \varphi) = (2\theta + \varphi, \theta + \varphi)$ dönüşümü iyi tanımlıdır.

1. $F^*d\theta$, $F^*d\varphi$ ve $F^*(d\theta \wedge d\varphi)$ ifadelerini hesaplayın.
2. $a \, d\theta + b \, d\varphi$ formunun yalnızca $a = b = 0$ için tam olduğunu gösterin. $\varphi = 0$ ve $\theta = 0$ çemberlerini kullanın.
3. $F^*d\theta$ tam mıdır? $F$ bir difeomorfizma mıdır?
:::

::: exercise exr:dfm-prove-d {level=3}
Bu alıştırma, @thm:dfm-exterior-derivative teoreminin varlık kısmının ikinci bir ispatını ve @prop:dfm-invariant-formula önermesinin bir kontrolünü verir.

1. Bir $(U, \varphi)$ haritası için $U$ üzerinde $d_\varphi \omega = \varphi^* \, d\big( (\varphi^{-1})^* \omega \big)$ tanımlayın. Burada $d$, $\varphi(U)$ üzerindeki N2'nin $d$'sidir. @thm:pullback-commutes-d teoremini kullanarak iki haritanın kesişiminde $d_\varphi \omega = d_{\tilde\varphi} \omega$ olduğunu gösterin.
2. @eq:dfm-invariant-formula eşitliğinin sağ tarafının $Y$ bakımından $C^\infty(M)$-doğrusal olduğunu gösterin: $Y$ yerine $fY$ yazıldığında $f$ çarpanı dışında değişmez.
3. Madde 2'nin ve $X$, $Y$ bakımından antisimetrinin, sağ tarafın bir $2$-form olduğunu neden gösterdiğini açıklayın.
:::

::: exercise exr:dfm-prove-cartan {level=3}
1. Cartan formülünü $f \, dg$ üzerinde doğrudan $\mathcal{L}_X$ kurallarından, @eq:dfm-interior-antiderivation eşitliğinden ve $d^2 = 0$ eşitliğinden kontrol edin.
2. Formlar üzerinde $\mathcal{L}_X i_Y - i_Y \mathcal{L}_X = i_{[X, Y]}$ olduğunu gösterin. Önce fonksiyonlar ve $df$ formları üzerinde kontrol edin, sonra iki tarafın da yerel olduğunu ve $-1$ dereceli birer antitüretme olduğunu kullanın.
3. Formlar üzerinde $\mathcal{L}_X \mathcal{L}_Y - \mathcal{L}_Y \mathcal{L}_X = \mathcal{L}_{[X, Y]}$ olduğunu gösterin.
:::

::: exercise exr:dfm-gauge {level=3}
$\mathbb{R}^4$ üzerinde $A = -\phi \, dt + A_x \, dx + A_y \, dy + A_z \, dz$ ve $F = dA$ olsun.

1. $dA$ ifadesini hesaplayın ve $B = \operatorname{curl} \vec{A}$ ile $E = -\nabla \phi - \partial_t \vec{A}$ eşitliklerini okuyun.
2. $d(dA) = 0$ eşitliğini ve @prop:dfm-maxwell önermesini kullanarak bu $E$ ve $B$ alanlarının iki homojen Maxwell denklemini sağladığını gösterin. Vektör analizinin hangi özdeşliklerini kullandınız?
3. $A + df$ formunun aynı $E$ ve $B$ alanlarını verdiğini gösterin ve $\phi$ ile $\vec{A}$'nın değişimini yazın.
4. $E = (0, 0, 1)$ ve $B = (0, 0, 2)$ sabit alanları için bir potansiyel bulun.
:::

::: exercise exr:dfm-canonical-nondegenerate {level=3}
1. $\tilde{q}$, $M$'nin ikinci bir haritası ve $\tilde{p}$, onun verdiği $T^*M$ kanonik haritasının momentumları olsun. $\tilde{p}_j = \sum_i p_i \, \partial q^i / \partial \tilde{q}^j$ olduğunu gösterin ve $\sum_j \tilde{p}_j \, d\tilde{q}^j = \sum_i p_i \, dq^i$ eşitliğini doğrudan kontrol edin.
2. $\omega$, boyutu $2n$ olan bir vektör uzayında bir $2$-form olsun. $\omega^n \ne 0$ ise $\omega$'nın dejenere olmadığını gösterin.
3. Madde 2'yi ve @eq:dfm-canonical eşitliğini kullanarak $-d\lambda$ formunun dejenere olmadığının ikinci bir ispatını verin.
:::

::: exercise exr:dfm-cartan1899 {level=4 source=cartan1899}
Pfaff problemi, bir $1$-formun yazılabileceği en az fonksiyon sayısını sorar. Cartan'ın 1899 tarihli makalesi onu dış türevle çözdü. $\alpha = f \, dg$ formu iki fonksiyon ister.

1. $\alpha = f \, dg$ olduğunda $\alpha \wedge d\alpha = 0$ olduğunu gösterin.
2. $(x, z, p)$ koordinatlarıyla $\mathbb{R}^3$ üzerinde $\alpha = dz - p \, dx$ olsun. $d\alpha$ ve $\alpha \wedge d\alpha$ ifadelerini hesaplayın ve $\alpha$'nın hiçbir açık kümede $f \, dg$ biçiminde olmadığı sonucuna varın.
3. $\alpha = dg_1 + f \, dg_2$ olacak şekilde fonksiyonlar bulun.
4. [@cartan1899] makalesinin ilk kısımlarını okuyun. Cartan, bir Pfaff ifadesinin türev formunu nasıl yazar?
:::

::: exercise exr:dfm-maxwell1865 {level=4 source=maxwell1865}
$E = (\cos(z - t), 0, 0)$ ve $B = (0, \cos(z - t), 0)$ olsun.

1. Bunların alan formu için $dF = 0$ ve $d{\star}F = 0$ olduğunu @eq:dfm-maxwell-df ve @eq:dfm-minkowski-star ile kontrol edin.
2. $\rho = 0$ ve $J = 0$ olan bir bölgede $E$'nin her bileşeninin $\partial_t^2 E = \Delta E$ dalga denklemini sağladığını gösterin. $\operatorname{curl} \operatorname{curl} = \nabla \operatorname{div} - \Delta$ özdeşliğini kullanın.
3. [@maxwell1865] çalışmasının VI. kısmında Maxwell böyle dalgaları türetir ve hızlarını ışık hızıyla karşılaştırır. Hangi sayıları karşılaştırır?
:::

::: exercise exr:dfm-compute {level=2 compute=true}
`examples/G4/forms` paketi, $\mathbb{R}^n$ üzerindeki bir formu indis kümelerinden polinomlara giden bir dönüşüm olarak saklar (@alg:dfm-exterior-algebra, @alg:dfm-d).

1. `NewForm` ve `Plus` ile $\mathbb{R}^4$ üzerinde $w = x_1 x_2 \, dx_3 + x_4^2 \, dx_1$ formunu kurun ve `w.D()` ile `w.D().D()` ifadelerini yazdırın. İlkini elle kontrol edin.
2. `RandomForm` ile $d \circ d = 0$ eşitliğini, $\mathbb{R}^4$ üzerinde dereceleri $0$'dan $3$'e kadar olan ve katsayılarının derecesi en çok $4$ olan $200$ rastgele form üzerinde test edin.
3. `Lie`, `Interior` ve `D` ile Cartan formülünü, dereceleri $0$'dan $4$'e kadar olan $100$ rastgele form üzerinde ve rastgele polinom alanlarla test edin.
4. $\omega = dx_1 \wedge dx_3 + dx_2 \wedge dx_4$ için $\omega \wedge \omega$ ifadesini hesaplayın ve @eq:dfm-canonical ile karşılaştırın.
:::

::: exercise exr:dfm-lean {level=2 lean=true}
Mathlib'de, bir $E$ normlu uzayı üzerinde bir $k$-form, sürekli alterne dönüşümlere giden bir `E → E [⋀^Fin k]→L[ℝ] ℝ` dönüşümüdür ve `extDeriv` onun dış türevidir. $C^2$ sınıfından bir form için $d \circ d = 0$ olduğunu ispatlayın.

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {k : ℕ}
    (ω : E → E [⋀^Fin k]→L[ℝ] ℝ) (hω : ContDiff ℝ 2 ω) :
    extDeriv (extDeriv ω) = 0 := by
  sorry
```
:::

::: lean exr:dfm-lean
:::
