---
title: Alıştırmalar
source: content/N2-multivariable-calculus/16-differential-forms/exercises.md
source_hash: "a4f98ab1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:df-compute-d {level=1}
Her formun dış türevini hesaplayın.

1. $\mathbb{R}^3$ üzerinde $x^2 y \, dx + e^z \, dy$.
2. $\mathbb{R}^3$ üzerinde $\sin(xy) \, dz \wedge dx$.
3. $\mathbb{R}^2$ üzerinde, pürüzsüz bir $f$ fonksiyonu için $f(x, y) \, dx \wedge dy$.
4. $\mathbb{R}^4$ üzerinde $x_1 \, dx_2 + x_3 \, dx_4$.
:::

::: exercise exr:df-wedge {level=1}
$\mathbb{R}^3$ üzerinde $\alpha = x \, dx + y \, dy$, $\beta = z \, dx - dz$ ve $\gamma = dy$ olsun.

1. $\alpha \wedge \beta$ çarpımını hesaplayın ve $dy \wedge dz$, $dz \wedge dx$, $dx \wedge dy$ tabanında yazın.
2. $\alpha \wedge \beta \wedge \gamma$ ve $\beta \wedge \beta$ çarpımlarını hesaplayın.
3. $(1, 1, 1)$ noktasında, $\mathbf{u} = (1, 0, 0)$ ve $\mathbf{v} = (0, 1, 1)$ için $(\alpha \wedge \beta)(\mathbf{u}, \mathbf{v})$ değerini iki yolla hesaplayın: madde 1'den ve @prop:df-wedge-rules önermesinin 3. maddesinden.
:::

::: exercise exr:df-line-integral-form {level=1}
$0 \le t \le \pi$ için $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$ olsun.

1. $\omega = 2xy \, dx + x^2 \, dy + dz$ formunun bir $f$ fonksiyonunun diferansiyeli olduğunu gösterin ve @eq:df-gradient-theorem ile $\int_{\boldsymbol{\gamma}} \omega$ integralini hesaplayın.
2. Aynı integrali @eq:df-line-integral ile hesaplayın.
3. $\int_{\boldsymbol{\gamma}} (-y \, dx + x \, dy)$ integralini hesaplayın.
:::

::: exercise exr:df-closed-exact {level=1}
$\mathbb{R}^3$ üzerindeki her formun kapalı olup olmadığına karar verin. Kapalı olan her form için $d\eta = \omega$ olacak şekilde bir $\eta$ formu bulun.

1. $\omega = y \, dx + x \, dy$.
2. $\omega = y \, dx - x \, dy$.
3. $\omega = yz \, dy \wedge dz$.
4. $\omega = x \, dy \wedge dz + y \, dz \wedge dx$.
:::

::: exercise exr:df-dd-vector {level=2}
1. @eq:df-grad-curl-div bağıntısını kullanarak, @thm:d-squared-zero teoreminin $\mathbb{R}^3$ üzerinde 0-formlar için $\operatorname{curl} \nabla f = \mathbf{0}$ özdeşliği, 1-formlar için $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ özdeşliği olduğunu gösterin.
2. @thm:d-squared-zero teoremi, $\mathbb{R}^2$ üzerinde 0-formlar için Bölüm 13'ün diliyle ne söyler?
3. @thm:d-squared-zero teoremi $\mathbb{R}^3$ üzerinde 2-formlar için neden bir şey söylemez?
:::

::: exercise exr:df-polar {level=2}
$(0, \infty) \times \mathbb{R}$ üzerinde $\mathbf{P}(r, \theta) = (r \cos\theta, r \sin\theta)$ olsun.

1. $\mathbf{P}^{*}(x \, dx + y \, dy)$ ve $\mathbf{P}^{*}(-y \, dx + x \, dy)$ ifadelerini hesaplayın.
2. $\mathbf{P}^{*} d\theta = d\theta$ olduğunu gösterin. Burada soldaki $d\theta$, @eq:df-angle-form ile verilen açı formu, sağdaki $d\theta$ ise $\theta$ koordinatının diferansiyelidir.
3. $c(t) = (\cos 2\pi t, \sin 2\pi t)$ olsun. $c$'yi, $(r, \theta)$-düzleminde bir $b$ 1-küpüyle $c = \mathbf{P} \circ b$ biçiminde yazın ve $\int_c d\theta$ integralini $\int_b \mathbf{P}^{*} d\theta$ olarak hesaplayın.
:::

::: exercise exr:df-spherical {level=2}
$\mathbf{S}(\rho, \varphi, \theta) = (\rho \sin\varphi \cos\theta, \ \rho \sin\varphi \sin\theta, \ \rho \cos\varphi)$, @def:spherical-map tanımındaki küresel dönüşüm olsun. Bu alıştırmada formülünü her gerçek $\varphi$ ve $\theta$ için kullanıyoruz.

1. @eq:df-pullback-det ve @prop:chain-spherical-determinant önermesini kullanarak $\mathbf{S}^{*}(dx \wedge dy \wedge dz) = \rho^2 \sin\varphi \, d\rho \wedge d\varphi \wedge d\theta$ olduğunu gösterin.
2. $\boldsymbol{\sigma}(\varphi, \theta) = \mathbf{S}(1, \varphi, \theta)$ ve $\omega = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ olsun. $\boldsymbol{\sigma}^{*} \omega = \sin\varphi \, d\varphi \wedge d\theta$ olduğunu gösterin.
3. $c(s, t) = \boldsymbol{\sigma}(\pi s, 2\pi t)$ olsun. $\int_c \omega$ integralini hesaplayın.
:::

::: exercise exr:df-stokes-check {level=2}
1. $c$ tekil bir 2-küp olsun. $\partial c$ zincirini dört 1-küpün zinciri olarak yazın ve $\partial(\partial c) = 0$ olduğunu gösterin: karenin her köşesi, zıt işaretlerle iki kez görünür.
2. $c(s, t) = (s, t, st)$ ve $\mathbb{R}^3$ üzerinde $\omega = z \, dx$ olsun. $\int_c d\omega$ ve $\int_{\partial c} \omega$ integrallerini hesaplayın ve eşit olduklarını kontrol edin.
:::

::: exercise exr:df-pullback-comp {level=2}
$\mathbb{R}^2$'den $\mathbb{R}^3$'e $\boldsymbol{\varphi}(u, v) = (u^2, v, uv)$ olsun ve $\omega = y \, dz$ olsun.

1. $\boldsymbol{\varphi}^{*} \omega$ ve $d(\boldsymbol{\varphi}^{*} \omega)$ ifadelerini hesaplayın.
2. $d\omega$ ve $\boldsymbol{\varphi}^{*}(d\omega)$ ifadelerini hesaplayın ve @thm:pullback-commutes-d teoremini kontrol edin.
3. $\boldsymbol{\varphi}^{*}(dx \wedge dy \wedge dz)$ ifadesini hesap yapmadan bulun ve cevabınızı açıklayın.
:::

::: exercise exr:df-green-cube {level=3}
$c$, $[0, 1]^2$'yi içeren bir açık kümeden görüntüsü üzerine bir difeomorfizma olan ve $\det Dc > 0$ koşulunu sağlayan, $\mathbb{R}^2$ içindeki tekil bir 2-küp olsun. $D = c([0, 1]^2)$ ve $\omega = P \, dx + Q \, dy$ olsun.

1. $c$'nin dört yüzünün, @eq:df-cube-boundary içindeki işaretlerle, $\partial D$ çevresinde saat yönünün tersine bir kez dolandığını gösterin.
2. $c$ ve $\omega$ için @eq:df-stokes-cube eşitliğini, $D$ için Green teoreminden türetin.
3. @thm:stokes-cube teoreminin ispatının neden Green teoremine ihtiyaç duymadığını açıklayın.
:::

::: exercise exr:df-poincare-one {level=3}
$U \subseteq \mathbb{R}^n$ açık ve $\mathbf{0}$'a göre yıldız biçimli olsun ve $\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$, $U$ üzerinde kapalı bir 1-form olsun. @eq:df-cone içindeki gibi $f = K\omega$ olsun, yani $f(\mathbf{x}) = \int_0^1 \sum_i a_i(t\mathbf{x}) \, x_i \, dt$.

1. $\frac{\partial}{\partial x_j} \big( \sum_i a_i(t\mathbf{x}) \, x_i \big) = \frac{d}{dt} \big( t \, a_j(t\mathbf{x}) \big)$ olduğunu gösterin.
2. $df = \omega$ olduğu sonucunu çıkarın.
:::

::: exercise exr:df-annulus {level=3}
$c(s, t) = \big( (1 + s) \cos 2\pi t, \ (1 + s) \sin 2\pi t \big)$ olsun. Bu, görüntüsü $1 \le \lVert \mathbf{x} \rVert \le 2$ halkası olan tekil bir 2-küptür.

1. $c$'nin dört yüzünü ve $\partial c$ zincirini hesaplayın. $(2, 0)$ ve $(2, 1)$ yüzlerinin aynı 1-küp olduğunu gösterin.
2. $\omega$, $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde kapalı bir 1-form olsun. Yarıçapı 2 olan çember boyunca integralinin, yarıçapı 1 olan çember boyunca integraline eşit olduğunu gösterin. İki çember de saat yönünün tersine dolanılır.
3. Açı formu her iki çember boyunca $2\pi$ verir. Halkada bir delik olmasına rağmen bunun @thm:stokes-cube teoremiyle neden çelişmediğini açıklayın.
:::

::: exercise exr:df-sphere-not-exact {level=3}
$\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde $\omega = (x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy) / \lVert \mathbf{x} \rVert^3$ olsun. Bu, ters kare alanının akı formudur.

1. $\omega$'nın kapalı olduğunu gösterin.
2. $c(s, t) = \mathbf{S}(1, \pi s, 2\pi t)$ olsun. Bu, tekil bir 2-küp olarak birim küredir. Her 1-form $\eta$ için $\int_{\partial c} \eta = 0$ olduğunu gösterin.
3. $\int_c \omega$ integralini hesaplayın ve $\omega$'nın tam olmadığı sonucunu çıkarın.
:::

::: exercise exr:df-lean {level=3 lean=true}
Mathlib'de gerçek bir normlu $E$ uzayı üzerinde bir $k$-form, her noktada $k$ vektörün sürekli bir alterne dönüşümünü veren `ω : E → E [⋀^Fin k]→L[ℝ] ℝ` dönüşümüdür. Dış türev `extDeriv` fonksiyonudur ve `extDeriv_extDeriv` lemması, `ContDiff ℝ r ω` ve `minSmoothness ℝ 2 ≤ r` varsayımları altında `extDeriv (extDeriv ω) = 0` olduğunu söyler.

1. Lean'de şunu yazın: $E$ üzerindeki $C^\infty$ sınıfından her 1-form `ω` için `extDeriv (extDeriv ω) = 0`. Bunu `extDeriv_extDeriv` ile ispatlayın.
2. $E = \mathbb{R}^3$ için bu ifade, Bölüm 15'teki hangi özdeşliktir?
:::

::: lean exr:df-lean
:::

::: exercise exr:df-poincare-k {level=4 source=spivak1965}
@eq:df-homotopy-formula eşitliğini ispatlayın. $U$ açık ve $\mathbf{0}$'a göre yıldız biçimli olsun ve $\omega = a \, dx_I$ olsun, burada $I = (i_1, \dots, i_k)$.

1. @eq:df-dx-list eşitliğini kullanarak $K\omega$ ifadesini koordinatlarla yazın:
$$ K\omega(\mathbf{x}) = \sum_{l=1}^{k} (-1)^{l-1} \Big( \int_0^1 t^{k-1} a(t\mathbf{x}) \, dt \Big) \, x_{i_l} \, dx_{i_1} \wedge \dots \wedge \widehat{dx_{i_l}} \wedge \dots \wedge dx_{i_k} . $$
2. $d(K\omega)$ ve $K(d\omega)$ ifadelerini hesaplayın ve toplamlarının $\omega$ olduğunu gösterin.
:::
