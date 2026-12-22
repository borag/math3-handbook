---
title: Çözümler
source: content/N2-multivariable-calculus/16-differential-forms/solutions.md
source_hash: "d152daee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:df-why
1. Küme $M = [a, b]$'dir ve sınırı, $+$ işaretli $b$ noktası ile $-$ işaretli $a$ noktasıdır. Form $\omega = G$ fonksiyonudur ve $d\omega = G'(x) \, dx$ olur. O zaman $\int_M d\omega = \int_a^b G' = G(b) - G(a) = \int_{\partial M} \omega$.
2. $\mathbb{R}^5$ üzerindeki bir 2-formun $\binom{5}{2} = 10$ bileşeni vardır. $\binom{n}{2} = n(n - 1)/2 = n$ denkleminin $n \ge 1$ için çözümü $n = 3$'tür. Rotasyonelin yalnızca $\mathbb{R}^3$ içinde bir vektör alanı olmasının nedeni budur.
:::

::: answer chk:df-one-forms
1. $\omega(1, 1)(2, 3) = 1 \cdot 3 - 1 \cdot 2 = 1$.
2. $df = e^{yz} \, dx + xz e^{yz} \, dy + xy e^{yz} \, dz$.
3. $x = \cos t$, $y = \sin t$ ve $z = t$ ile integrand $-t \sin t + \cos^2 t + \sin t$ olur. $[0, 2\pi]$ üzerindeki üç integral $2\pi$, $\pi$ ve $0$'dır, yani cevap $3\pi$'dir.
:::

::: answer chk:df-k-forms
1. $(dx \wedge dz)(\mathbf{u}, \mathbf{v}) = u_1 v_3 - u_3 v_1 = 1 \cdot (-1) - 3 \cdot 0 = -1$.
2. $(dx + 2 \, dy) \wedge (3 \, dx - dy) = -dx \wedge dy + 6 \, dy \wedge dx = -7 \, dx \wedge dy$.
3. $\binom{5}{3} = 10$.
:::

::: answer chk:df-d
1. $d(xy \, dz + z \, dx) = (y \, dx + x \, dy) \wedge dz + dz \wedge dx = x \, dy \wedge dz + (1 - y) \, dz \wedge dx$.
2. $\mathbf{F} = (x, y, z)$ ile @eq:df-grad-curl-div denkleminin son satırına göre cevap $3 \, dx \wedge dy \wedge dz$'dir.
3. Form $d(xyz)$'dir, yani tamdır, dolayısıyla kapalıdır.
:::

::: answer chk:df-pullback
1. $\boldsymbol{\varphi}^{*}(x \, dy) = u^2 \, d(uv) = u^2 v \, du + u^3 \, dv$.
2. $(du + dv) \wedge (du - dv) = -du \wedge dv + dv \wedge du = -2 \, du \wedge dv$. $D\boldsymbol{\varphi}$'nin determinantı $-2 < 0$'dır, yani $\boldsymbol{\varphi}$ yönlendirmeyi tersine çevirir.
:::

::: answer chk:df-stokes-cube
1. Burada $d\omega = dx \wedge dy$ ve $\int_{I^2} d\omega = 1$'dir. $(2, 0)$ ve $(2, 1)$ yüzlerinde $y$ koordinatı sabittir, bu yüzden $dy$ geri çekilince 0 olur. $(1, 0)$ yüzünde $x = 0$'dır. $(1, 1)$ yüzünde, $t \mapsto (1, t)$ için geri çekme $dt$'dir, integral 1'dir ve işaret $(-1)^{1+1} = +1$'dir. İki taraf da 1'dir.
2. Bir 3-küpün $3 \cdot 2 = 6$ yüzü vardır. $(-1)^{i + \alpha}$ işaretleri $(1, 0)$ için $-1$, $(2, 1)$ için $-1$ ve $(3, 1)$ için $+1$'dir.
:::

::: answer chk:df-poincare
1. $k = 2$ için $(K\omega)(\mathbf{x})(\mathbf{v}) = \int_0^1 t \, (dx \wedge dy)(\mathbf{x}, \mathbf{v}) \, dt = \frac{1}{2}(x v_2 - y v_1)$. Yani $K\omega = \frac{1}{2}(x \, dy - y \, dx)$ ve $d(K\omega) = \frac{1}{2}(dx \wedge dy - dy \wedge dx) = dx \wedge dy$.
2. Evet. $U$ kümesi $(1, 0)$ noktasına göre yıldız biçimlidir, bu yüzden Poincaré lemması uygulanır. Bir fonksiyon, değerleri $(-\pi, \pi)$ içinde olan ve $f(x, y) = 2 \arctan\big( y / (x + \sqrt{x^2 + y^2}) \big)$ ile verilen kutupsal açı $f$'dir. @fig:df-closed-not-exact içindeki sıçrama, $U$'nun dışarıda bıraktığı yarı doğru üzerindedir.
:::

## Alıştırmalar

::: solution exr:df-compute-d
1. $d(x^2 y) \wedge dx + d(e^z) \wedge dy = x^2 \, dy \wedge dx + e^z \, dz \wedge dy = -x^2 \, dx \wedge dy - e^z \, dy \wedge dz$.
2. $d(\sin(xy)) \wedge dz \wedge dx = x \cos(xy) \, dy \wedge dz \wedge dx = x \cos(xy) \, dx \wedge dy \wedge dz$. $dx$ içeren terim 0'dır, çünkü $dx$ iki kez görünür.
3. Sonuç $\mathbb{R}^2$ üzerinde bir 3-formdur, yani 0'dır. Ayrıntılı olarak, $f_x \, dx \wedge dx \wedge dy + f_y \, dy \wedge dx \wedge dy = 0$.
4. $dx_1 \wedge dx_2 + dx_3 \wedge dx_4$.
:::

::: solution exr:df-wedge
1. $\alpha \wedge \beta = xz \, dx \wedge dx - x \, dx \wedge dz + yz \, dy \wedge dx - y \, dy \wedge dz = -y \, dy \wedge dz + x \, dz \wedge dx - yz \, dx \wedge dy$.
2. Yalnızca $dy$ içermeyen terim kalır: $\alpha \wedge \beta \wedge \gamma = x \, dz \wedge dx \wedge dy = x \, dx \wedge dy \wedge dz$. Ayrıca her 1-formda olduğu gibi $\beta \wedge \beta = 0$'dır.
3. $(1, 1, 1)$ noktasında $\alpha \wedge \beta = -dy \wedge dz + dz \wedge dx - dx \wedge dy$. $\mathbf{u}$, $\mathbf{v}$ üzerinde üç temel form $0$, $-1$ ve $1$ verir, yani değer $0 - 1 - 1 = -2$'dir. İkinci yolla, bu noktada $\alpha = dx + dy$ ve $\beta = dx - dz$'dir; $\alpha(\mathbf{u}) = 1$, $\alpha(\mathbf{v}) = 1$, $\beta(\mathbf{u}) = 1$ ve $\beta(\mathbf{v}) = -1$. Determinant $1 \cdot (-1) - 1 \cdot 1 = -2$'dir.
:::

::: solution exr:df-line-integral-form
1. $f = x^2 y + z$ için $\omega = df$'dir. Eğri $(1, 0, 0)$ noktasından $(-1, 0, \pi)$ noktasına gider, yani $\int_{\boldsymbol{\gamma}} \omega = \pi - 0 = \pi$.
2. İntegrand $-2 \sin^2 t \cos t + \cos^3 t + 1$'dir. İlk terimin ters türevi $-\frac{2}{3} \sin^3 t$'dir ve iki uçta da 0'dır. İkinci terim $t = \pi/2$ noktasına göre tek fonksiyondur, bu yüzden $[0, \pi]$ üzerindeki integrali 0'dır. Cevap $\pi$'dir.
3. İntegrand $\sin^2 t + \cos^2 t = 1$'dir, yani integral $\pi$'dir.
:::

::: solution exr:df-closed-exact
1. Kapalıdır; $\eta = xy$ alınabilir.
2. Kapalı değildir: $d\omega = dy \wedge dx - dx \wedge dy = -2 \, dx \wedge dy$.
3. Kapalıdır: $d\omega = \partial_x(yz) \, dx \wedge dy \wedge dz = 0$. $\eta = g \, dz$ deneyin. O zaman $d\eta = g_x \, dx \wedge dz + g_y \, dy \wedge dz$, yani $g_x = 0$ ve $g_y = yz$ gerekir. $g = y^2 z / 2$ fonksiyonu işe yarar ve $\eta = \frac{1}{2} y^2 z \, dz$.
4. Kapalı değildir: $d\omega = (1 + 1) \, dx \wedge dy \wedge dz$.
:::

::: solution exr:df-dd-vector
1. @eq:df-grad-curl-div denkleminin ilk satırına göre $df$, $\nabla f$'nin iş formudur. İkinci satıra göre $d(df)$, $\operatorname{curl} \nabla f$'nin akı formudur. Bir akı formu ancak ve ancak alanı $\mathbf{0}$ ise 0'dır, yani $d(df) = 0$ demek $\operatorname{curl} \nabla f = \mathbf{0}$ demektir. Aynı biçimde, $\mathbf{F}$'nin iş formu $\omega$ için $d\omega$, $\operatorname{curl} \mathbf{F}$'nin akı formudur ve $d(d\omega) = \operatorname{div} \operatorname{curl} \mathbf{F} \, dx \wedge dy \wedge dz$.
2. $d(df) = d(f_x \, dx + f_y \, dy) = (f_{yx} - f_{xy}) \, dx \wedge dy = 0$: bir gradyan alanının skaler rotasyoneli 0'dır.
3. $\mathbb{R}^3$ üzerindeki bir 2-form $\omega$ için $d(d\omega)$, $\mathbb{R}^3$ üzerinde bir 4-formdur ve $\mathbb{R}^3$ üzerindeki her 4-form 0'dır.
:::

::: solution exr:df-polar
1. @ex:df-polar-pullback ile, $\mathbf{P}^{*}(x \, dx + y \, dy) = r \cos\theta (\cos\theta \, dr - r \sin\theta \, d\theta) + r \sin\theta (\sin\theta \, dr + r \cos\theta \, d\theta) = r \, dr$. Aynı biçimde $\mathbf{P}^{*}(-y \, dx + x \, dy) = r^2 \, d\theta$.
2. $1/(x^2 + y^2)$ katsayısı $1/r^2$ olarak geri çekilir. Yani $\mathbf{P}^{*} d\theta = r^2 \, d\theta / r^2 = d\theta$.
3. $b(t) = (1, 2\pi t)$ olsun. O zaman $c = \mathbf{P} \circ b$ ve $c^{*} = b^{*} \mathbf{P}^{*}$, dolayısıyla $\int_c d\theta = \int_b \mathbf{P}^{*} d\theta = \int_b d\theta = \int_0^1 2\pi \, dt = 2\pi$.
:::

::: solution exr:df-spherical
1. $g = 1$ ile @eq:df-pullback-det denklemine göre $\mathbf{S}^{*}(dx \wedge dy \wedge dz) = \det D\mathbf{S} \; d\rho \wedge d\varphi \wedge d\theta$ ve determinant $\rho^2 \sin\varphi$'dir.
2. $\mathbf{F}(\mathbf{x}) = \mathbf{x}$ ile @eq:df-pullback-value ve @eq:df-two-form-flux denklemlerine göre $\boldsymbol{\sigma}^{*} \omega$'nın katsayısı $\boldsymbol{\sigma} \cdot (\boldsymbol{\sigma}_\varphi \times \boldsymbol{\sigma}_\theta)$'dır. Burada $\boldsymbol{\sigma}_\varphi = (\cos\varphi \cos\theta, \cos\varphi \sin\theta, -\sin\varphi)$, $\boldsymbol{\sigma}_\theta = (-\sin\varphi \sin\theta, \sin\varphi \cos\theta, 0)$ ve $\boldsymbol{\sigma}_\varphi \times \boldsymbol{\sigma}_\theta = \sin\varphi \, \boldsymbol{\sigma}$. $\lVert \boldsymbol{\sigma} \rVert = 1$ olduğundan katsayı $\sin\varphi$'dir.
3. $L(s, t) = (\pi s, 2\pi t)$ olsun, böylece $c = \boldsymbol{\sigma} \circ L$ olur. O zaman $c^{*} \omega = L^{*}(\sin\varphi \, d\varphi \wedge d\theta) = 2\pi^2 \sin(\pi s) \, ds \wedge dt$ ve $\int_c \omega = 2\pi^2 \int_0^1 \sin(\pi s) \, ds = 2\pi^2 \cdot \frac{2}{\pi} = 4\pi$.
:::

::: solution exr:df-stokes-check
1. $\partial c = -c_{(1,0)} + c_{(1,1)} + c_{(2,0)} - c_{(2,1)}$. Bir 1-küp $b$'nin sınırı $b(1) - b(0)$'dır. Böylece
$$ \partial(\partial c) = -\big( c(0,1) - c(0,0) \big) + \big( c(1,1) - c(1,0) \big) + \big( c(1,0) - c(0,0) \big) - \big( c(1,1) - c(0,1) \big) = 0 . $$
2. $d\omega = dz \wedge dx$ ve $c^{*}(dz \wedge dx) = (t \, ds + s \, dt) \wedge ds = -s \, ds \wedge dt$. Yani $\int_c d\omega = -\int_0^1 \int_0^1 s \, ds \, dt = -\frac{1}{2}$. $(1, 0)$ ve $(1, 1)$ yüzlerinde $x$ koordinatı sabittir, $(2, 0)$ yüzünde de $z = 0$'dır, bu yüzden bu yüzler 0 verir. $(2, 1)$ yüzü $s \mapsto (s, 1, s)$'dir, $z \, dx$'in geri çekmesi $s \, ds$'dir ve işareti $-1$'dir. Dolayısıyla $\int_{\partial c} \omega = -\frac{1}{2}$ de çıkar.
:::

::: solution exr:df-pullback-comp
1. $\boldsymbol{\varphi}^{*} \omega = v \, d(uv) = v^2 \, du + uv \, dv$ ve $d(\boldsymbol{\varphi}^{*} \omega) = 2v \, dv \wedge du + v \, du \wedge dv = -v \, du \wedge dv$.
2. $d\omega = dy \wedge dz$ ve $\boldsymbol{\varphi}^{*}(dy \wedge dz) = dv \wedge (v \, du + u \, dv) = -v \, du \wedge dv$. İki sonuç aynıdır.
3. Geri çekme $\mathbb{R}^2$ üzerinde bir 3-formdur, yani 0'dır. $\boldsymbol{\varphi}$'nin görüntüsü bir yüzeydir ve bir yüzeyin hacmi yoktur.
:::

## İpuçları

::: hint exr:df-green-cube
1. $c$ dönüşümü karenin sınırını $\partial D$ üzerine taşır. İşaretlerle birlikte yüzler kareyi saat yönünün tersine dolaşır (@fig:df-cube-boundary) ve $\det Dc > 0$ bu yönü korur.
2. Sol taraf, @eq:df-cov-forms denklemine göre $\int_{[0, 1]^2} c^{*}(d\omega) = \int_D d\omega$'dir ve sağ taraf $\partial D$ çevresindeki eğrisel integraldir.
3. İspat kare üzerinde Fubini teoremi ve analizin temel teoremiyle yürür ve geri çekme sonucu $c$'ye taşır.
:::

::: hint exr:df-poincare-one
1. Zincir kuralını kullanın, sonra $\partial a_i / \partial x_j = \partial a_j / \partial x_i$ kapalılık koşulunu kullanın.
2. @lem:li-differentiate-under ile integral işareti altında türev alın, sonra madde 1'i ve analizin temel teoremini kullanın.
:::

::: hint exr:df-annulus
1. $(1, 0)$ ve $(1, 1)$ yüzleri, yarıçapı 1 ve 2 olan, saat yönünün tersine dönen çemberlerdir ve işaretleri $-1$ ve $+1$'dir. $(2, 0)$ ve $(2, 1)$ yüzlerinin ikisi de $s \mapsto (1 + s, 0)$'dır ve işaretleri zıttır.
2. @thm:stokes-cube teoremini $d\omega = 0$ ile uygulayın.
3. Teorem iki integralin eşit olduğunu söyler, 0 olduğunu değil.
:::

::: hint exr:df-sphere-not-exact
1. Alanın diverjansı 0'dır (@ex:sg-radial). @eq:df-grad-curl-div denkleminin son satırını kullanın.
2. $s = 0$ ve $s = 1$ yüzleri kutuplara gider, bu yüzden her 1-form bunlar üzerinde 0 olarak geri çekilir. $t = 0$ ve $t = 1$ yüzleri zıt işaretli aynı yarım meridyendir.
3. Birim küre üzerinde $\lVert \mathbf{x} \rVert = 1$'dir, bu yüzden @exr:df-spherical $\int_c \omega = 4\pi$ verir. $\omega = d\eta$ ise @thm:stokes-cube ve madde 2 sonucu 0 verir.
:::

::: hint exr:df-lean
1. Bir ifade `example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] (ω : E → E [⋀^Fin 1]→L[ℝ] ℝ) (h : ContDiff ℝ ∞ ω) : extDeriv (extDeriv ω) = 0` biçimindedir. İspat şudur: `extDeriv_extDeriv h _`; burada ikinci argüman `minSmoothness ℝ 2 ≤ ∞` önermesini ispatlar. `minSmoothness_of_isRCLikeNormedField` lemması `minSmoothness ℝ 2` ifadesini `2` olarak yeniden yazar ve `norm_cast` ya da `simp` geri kalanı kapatır.
2. $\mathbb{R}^3$ üzerindeki bir 1-form, bir $\mathbf{F}$ alanının iş formudur ve ifade $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$'dır.
:::

::: hint exr:df-poincare-k
1. $dx_I(\mathbf{x}, \mathbf{v}_1, \dots, \mathbf{v}_{k-1})$ değeri, ilk sütunu $(x_{i_1}, \dots, x_{i_k})$ olan bir determinanttır. Onu bu sütun boyunca açın.
2. $A(\mathbf{x}) = \int_0^1 t^{k-1} a(t\mathbf{x}) \, dt$ ve $B_j(\mathbf{x}) = \int_0^1 t^k \, \partial_j a(t\mathbf{x}) \, dt$ olsun, böylece $\partial_j A = B_j$ olur. $d(K\omega)$'nın $dx_{i_l} \wedge dx_{I \setminus i_l}$ içeren terimleri $k A \, dx_I$ verir. $\partial_j A$ içeren terimler, $K(d\omega)$'nın $x_{i_l}$ içeren terimleriyle birbirini götürür. Geriye $\big( kA + \sum_j x_j B_j \big) dx_I$ kalır ve $\frac{d}{dt}\big( t^k a(t\mathbf{x}) \big)$ bu katsayının integrandıdır.
:::
