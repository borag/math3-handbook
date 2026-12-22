---
title: Çözümler
source: content/G4-manifolds/07-tensors-lie-derivative/solutions.md
source_hash: "e5f03c6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tlie-covectors
1. $F^*(x \, dy) = (s + t) \, d(st) = (s + t)(t \, ds + s \, dt)$. Buna göre bileşenler $(s + t)t$ ve $(s + t)s$'dir.
2. $\int_c x \, dy = \int_0^{2\pi} \cos t \cdot \cos t \, dt = \pi$. Bir $df$ diferansiyelinin her kapalı eğri boyunca integrali, 2. kurala göre $0$'dır. Demek ki $x \, dy$ orada bir diferansiyel değildir.
3. Evet. $\partial(2xy)/\partial y = 2x = \partial(x^2)/\partial x$, dolayısıyla @eq:tlie-closed sağlanır ve gerçekten $\omega = d(x^2 y)$'dir.
:::

::: answer chk:tlie-tensor-bundles
1. $\dim T^3(V^*) = 2^3 = 8$. $\mathbb{R}^3$ üzerindeki simetrik $2$-tensörlerin boyutu $3 \cdot 4/2 = 6$'dır.
2. Hayır: $(dx \otimes dy)(\partial_x, \partial_y) = 1$ ve $(dx \otimes dy)(\partial_y, \partial_x) = 0$. @eq:tlie-symmetric-product eşitliğinden $dx \otimes dy = dx \, dy + \frac12 (dx \otimes dy - dy \otimes dx)$.
3. $c^* dx = -\sin s \, ds$ ve $c^* dy = \cos s \, ds$. Buna göre $c^*(dx^2 + dy^2) = (\sin^2 s + \cos^2 s) \, ds^2 = ds^2$ ve $c^*(x \, dx + y \, dy) = (-\cos s \sin s + \sin s \cos s) \, ds = 0$.
:::

::: answer chk:tlie-metrics
1. Birincisi $(du + dv)^2$'dir ve $g(\partial_u - \partial_v, \partial_u - \partial_v) = 0$. Yani pozitif tanımlı değildir ve bir metrik değildir. İkincisinin matrisi $\begin{pmatrix} 1 & 1/2 \\ 1/2 & 1 \end{pmatrix}$'dir; determinantı $3/4 > 0$ ve sol üst elemanı $1 > 0$'dır. Bu bir metriktir.
2. $\psi(x, y) = (x, y, x^2 + y^2)$ için $\psi_x = (1, 0, 2x)$ ve $\psi_y = (0, 1, 2y)$. Buna göre $g = (1 + 4x^2) \, dx^2 + 8xy \, dx \, dy + (1 + 4y^2) \, dy^2$.
3. Uzunluk $\int_0^1 2/(1 + t^2) \, dt = 2\arctan 1 = \pi/2$'dir. $\varphi_N^{-1}(t, 0) = (2t/(1 + t^2), 0, (t^2 - 1)/(t^2 + 1))$ eğrisi, güney kutbundan ekvatora bir meridyen boyunca, yani bir büyük çemberin dörtte biri boyunca gider.
:::

::: answer chk:tlie-gradient
1. $(\partial_x)^\flat = 4 \, dx$ ve $(dx)^\sharp = \frac14 \partial_x$. Ters matris $\operatorname{diag}(\frac14, 1)$'dir, dolayısıyla $\operatorname{grad}(x + y) = \frac14 \partial_x + \partial_y$.
2. $\operatorname{grad} h = \mathbf{e}_3 - 0.8 \, p = (-0.48, 0, 0.36)$. Bunun $p$ ile iç çarpımı $-0.288 + 0.288 = 0$'dır, yani teğettir.
3. $df = -\sin v \, dv$ ve $g^{vv} = 1/b^2$, dolayısıyla $\operatorname{grad} f = -(\sin v/b^2) \, \partial_v$.
:::

::: answer chk:tlie-lie-derivative
1. $\theta_t^* f = (e^t x)^2 = e^{2t} x^2$ ve $t = 0$'daki türevi $2x^2$'dir. Ayrıca $Xf = x \cdot 2x = 2x^2$.
2. $\theta_t^* dx = d(x) = dx$ ve $\theta_t^* dy = d(y + tx) = dy + t \, dx$. Buna göre $\mathcal{L}_X dx = 0$ ve $\mathcal{L}_X dy = dx$.
3. Akış $\theta_t(\mathbf{x}) = e^t \mathbf{x}$'tir. Bu durumda $\theta_t^*(dx^2 + dy^2) = e^{2t}(dx^2 + dy^2)$ ve $\mathcal{L}_S(dx^2 + dy^2) = 2(dx^2 + dy^2)$.
:::

::: answer chk:tlie-formulas
1. $Xx = -y$ ve $Xy = x$. Çarpım kuralı ve @prop:tlie-lie-d gereğince $\mathcal{L}_X(x \, dy) = (Xx) \, dy + x \, d(Xy) = -y \, dy + x \, dx$.
2. $\mathcal{L}_X(df) = d(Xf) = d0 = 0$. Karşıtı yanlıştır: $X = \partial_x$ ve $f = x$ için $\mathcal{L}_X dx = d(1) = 0$ ama $Xf = 1$. Genel olarak $\mathcal{L}_X df = 0$, $Xf$'nin yerel sabit olduğunu söyler.
3. Burada $X^1 = x$ ve $X^2 = 0$'dır ve $\bar{g}$'nin bileşenleri sabittir. @eq:tlie-lie-2-tensor eşitliği $(\mathcal{L}_X \bar{g})_{ij} = \partial_i X^j + \partial_j X^i$ verir, dolayısıyla $\mathcal{L}_X \bar{g} = 2 \, dx^2$. Bu $0$ değildir, bu yüzden @thm:tlie-invariance gereğince $(x, y) \mapsto (e^t x, y)$ akışı izometrilerden oluşmaz. $x$ yönünü uzatır.
:::

::: answer chk:tlie-killing
1. $\partial_x$ ve $-y \, \partial_x + x \, \partial_y$ Killing alanlarıdır: $DX$ matrisleri $0$ ve $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'dir ve ikisi de çarpık simetriktir. $x \, \partial_x$ için $\mathcal{L}_X \bar{g} = 2 \, dx^2$. $y \, \partial_x + x \, \partial_y$ için $DX$ matrisi simetriktir ve $\mathcal{L}_X \bar{g} = 2(dx \otimes dy + dy \otimes dx)$.
2. @thm:tlie-killing-sphere gereğince bir Killing alanı $V_{\mathbf{a}}$ biçimindedir ve $V_{\mathbf{a}}(\mathbf{e}_3) = \mathbf{a} \times \mathbf{e}_3 = \mathbf{0}$ ancak ve ancak $\mathbf{a}$, $\mathbf{e}_3$'ün bir katı ise geçerlidir. Yani bunlar $c \, L_z$ alanlarıdır.
3. $4 \cdot 5/2 = 10$: @prop:tlie-killing-plane gereğince $6$ dönme ve $4$ öteleme.
:::

## Alıştırmalar

::: solution exr:tlie-dtheta-components
$dx = \cos t \, dr - r\sin t \, dt$ ve $dy = \sin t \, dr + r\cos t \, dt$ ile,
$$ x \, dy - y \, dx = r\cos t \, (\sin t \, dr + r\cos t \, dt) - r\sin t \, (\cos t \, dr - r\sin t \, dt) = r^2 \, dt . $$
Buna göre bileşenler $0$ ve $r^2$'dir. Dönme alanı için $\eta(X) = x \cdot x - y \cdot (-y) = x^2 + y^2$. Ölçekleme alanı için $\eta(S) = x \cdot y - y \cdot x = 0$. Alan @eq:tlie-closed testini geçemez, çünkü $\partial(-y)/\partial y = -1$ ve $\partial x/\partial x = 1$. Dolayısıyla $\eta$ hiçbir açık kümede bir diferansiyel değildir. $\eta/(x^2 + y^2)$'nin açı formu $\omega$ olduğuna dikkat edin.
:::

::: solution exr:tlie-equator-length
$c$ eğrisinin hızı $|c'| = 1$ ve $D = 2$'dir, dolayısıyla uzunluğu $\int_0^{2\pi} 2 \cdot 1/2 \, dt = 2\pi$. $u^2 + v^2 = 1$ olan noktalarda $z = 1 - 2/D = 0$'dır, yani $c$ ekvatoru bir kez dolaşır. $c_\rho$ için hız $\rho$ ve $D = 1 + \rho^2$'dir, dolayısıyla uzunluk $4\pi\rho/(1 + \rho^2)$'dir. $\rho$'ya göre türevi $4\pi(1 - \rho^2)/(1 + \rho^2)^2$'dir, bu yüzden en büyük uzunluk $2\pi$, ekvator üzerinde $\rho = 1$'de elde edilir.
:::

::: solution exr:tlie-lie-function
Akış $\theta_t(x, y) = (e^t x, e^{2t} y)$'dir. Bu durumda $\theta_t^* f = (e^t x)^2 e^{2t} y = e^{4t} x^2 y$ ve $t = 0$'daki türevi $4x^2 y$'dir. Ayrıca $Xf = x \cdot 2xy + 2y \cdot x^2 = 4x^2 y$. Sonra, $\theta_t^* dx = e^t \, dx$ ve $\theta_t^* dy = e^{2t} \, dy$. Dolayısıyla $\theta_t^*(dx \otimes dy) = e^{3t} \, dx \otimes dy$ ve $\mathcal{L}_X(dx \otimes dy) = 3 \, dx \otimes dy$.
:::

::: solution exr:tlie-polar-metric
1. Matris $\operatorname{diag}(1, r^2)$'dir. Buna göre $(\partial_r)^\flat = dr$, $(\partial_t)^\flat = r^2 \, dt$, $(dr)^\sharp = \partial_r$ ve $(dt)^\sharp = r^{-2} \, \partial_t$.
2. $df = f_r \, dr + f_t \, dt$ ve ters matris $\operatorname{diag}(1, r^{-2})$'dir. Dolayısıyla $\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$.
3. $\operatorname{grad} t = r^{-2} \, \partial_t$. Kartezyen koordinatlarda $\partial_t = -y \, \partial_x + x \, \partial_y$'dir, dolayısıyla $\operatorname{grad} t = (-y \, \partial_x + x \, \partial_y)/(x^2 + y^2)$. Bu, açının Öklid gradyanıdır. Uzunluğu $1/r$'dir.
:::

::: solution exr:tlie-round-stereo
1. $\sigma(x, y, z) = (x, y, -z)$ olsun. Ortogonaldir, dolayısıyla @ex:tlie-sphere-isometries gereğince yuvarlak metriğin bir izometrisidir. Ayrıca $\varphi_N(\sigma(x, y, z)) = (x, y)/(1 + z) = \varphi_S(x, y, z)$. Buna göre $\varphi_S^{-1} = \sigma \circ \varphi_N^{-1}$ ve $(\varphi_S^{-1})^* g = (\varphi_N^{-1})^* \sigma^* g = (\varphi_N^{-1})^* g$. Bu, $\mathbf{w}$ koordinatlarında @eq:tlie-round-metric ifadesidir.
2. $\mathbf{w} = \mathbf{u}/|\mathbf{u}|^2$ olsun. Kısmi türev matrisi $J = |\mathbf{u}|^{-2} (I - 2\mathbf{u}\mathbf{u}^{\mathsf T}/|\mathbf{u}|^2)$'dir. Parantez içindeki matris bir yansımadır, dolayısıyla $J^{\mathsf T} J = |\mathbf{u}|^{-4} I$. $\mathbf{w}$ cinsinden metriğin matrisi $4(1 + |\mathbf{w}|^2)^{-2} I$'dir ve $1 + |\mathbf{w}|^2 = (1 + |\mathbf{u}|^2)/|\mathbf{u}|^2$. Buna göre @eq:tlie-change-of-components şunu verir:
$$ J^{\mathsf T} \, \frac{4 |\mathbf{u}|^4}{(1 + |\mathbf{u}|^2)^2} \, J = \frac{4}{(1 + |\mathbf{u}|^2)^2} \, I , $$
yani kuzey haritasında yuvarlak metriğin matrisi. İki harita, olması gerektiği gibi, kesişimde aynı metriği verir.
:::

::: solution exr:tlie-torus-metric
1. $\mathbf{x}_u = (-(a + b\cos v)\sin u, (a + b\cos v)\cos u, 0)$ ve $\mathbf{x}_v = (-b\sin v\cos u, -b\sin v\sin u, b\cos v)$. Buna göre @eq:tlie-induced-components gereğince $g_{uu} = (a + b\cos v)^2$, $g_{uv} = 0$ ve $g_{vv} = b^2$.
2. $\sqrt{\det(g_{ij})} = b(a + b\cos v)$ ve $\int_0^{2\pi}\int_0^{2\pi} b(a + b\cos v) \, du \, dv = 2\pi \cdot b \cdot 2\pi a = 4\pi^2 ab$.
3. $v = v_0$ çemberinin $u$ yönündeki hızı $a + b\cos v_0$'dır, dolayısıyla uzunluğu $2\pi(a + b\cos v_0)$'dır. Bu, dışta $2\pi(a + b)$, içte $2\pi(a - b)$'dir. $u = \text{sabit}$ çemberlerinin hızı $b$, uzunluğu $2\pi b$'dir.
:::

::: solution exr:tlie-angle-closed
1. $T = -y \, \partial_x + x \, \partial_y$ alanı $S^1$'e teğettir ve $(\iota^*\omega)(T) = 1$'dir. $S^1$'in her teğet uzayının boyutu $1$'dir, dolayısıyla $h = \eta(T)$ olmak üzere $\eta = h \, \iota^*\omega$. Bu $h$ pürüzsüzdür.
2. $\tilde{h}(t) = h(c(t))$ olsun; periyodu $2\pi$ olan pürüzsüz bir fonksiyondur. $(\iota^*\omega)(c'(t)) = 1$ olduğundan $\int_c \eta = \int_0^{2\pi} \tilde{h}(t) \, dt$. $F(t) = \int_0^t (\tilde{h}(s) - k) \, ds$ olsun. $k$ seçimi gereğince $F(2\pi) = 0$'dır, dolayısıyla $F$'nin periyodu $2\pi$'dir. Böylece $f(c(t)) = F(t)$, $S^1$ üzerinde bir fonksiyon tanımlar; çemberden kısa her yayda $t$ bir koordinat olduğu için pürüzsüzdür. $c$ üzerinde $\frac{d}{dt} f(c(t)) = \tilde{h}(t) - k$ ve bu $(\eta - k \, \iota^*\omega)(c'(t))$'dir. Dolayısıyla $df = \eta - k \, \iota^*\omega$.
3. $\eta = df$ ise $\int_c \eta = f(c(2\pi)) - f(c(0)) = 0$. Tersine, integral $0$ ise $k = 0$'dır ve 2. maddeye göre $\eta = df$.
:::

::: solution exr:tlie-bracket-translation
1. $\theta_{-t}$'nin diferansiyeli birim dönüşümdür, dolayısıyla $(\theta_t^* Y)(\mathbf{x}) = Y(\mathbf{x} + t\mathbf{e}_1)$. $t = 0$'daki türev $\partial Y/\partial x$'tir. Ayrıca $DX = 0$, dolayısıyla $[X, Y] = DY \cdot \mathbf{e}_1 = \partial Y/\partial x$.
2. Akış, $t$ açısı kadar $R_t$ dönmesidir. Bu durumda $(\theta_t^* Y)(\mathbf{x}) = R_{-t} \mathbf{e}_1 = (\cos t, -\sin t)$, yani her noktada $\theta_t^* Y = \cos t \, \partial_x - \sin t \, \partial_y$. $t = 0$'daki türev $-\partial_y$'dir. Formüle göre $[X, Y] = DY \cdot X - DX \cdot Y = -DX \, \mathbf{e}_1 = -(0, 1)$, yani yine $[X, Y] = -\partial_y$.
:::

::: solution exr:tlie-sphere-gradient
Haritada $h = 1 - 2/D$ ve $D = 1 + u^2 + v^2$'dir. Buna göre $dh = (4u/D^2) \, du + (4v/D^2) \, dv$. Yuvarlak metriğin ters matrisi $(D^2/4) I$'dir, dolayısıyla @eq:tlie-gradient-coordinates eşitliği $\operatorname{grad} h = u \, \partial_u + v \, \partial_v$ verir. Güney kutbunda $u = v = 0$'dır ve gradyan $0$'dır. Bu, @eq:tlie-gradient-height ile uyumludur, çünkü $\mathbf{e}_3 - (-1)(-\mathbf{e}_3) = \mathbf{0}$.
:::

::: solution exr:tlie-metric-exists
1. @thm:pou-whitney gereğince bir $F \colon M \to \mathbb{R}^{2n+1}$ gömmesi vardır. Gömme bir daldırmadır, dolayısıyla @prop:tlie-induced-metric gereğince $F^*\bar{g}$ bir Riemann metriğidir.
2. $s g_1 + t g_2$ pürüzsüz bir simetrik $2$-tensör alanıdır. $v \ne 0$ için $s g_1(v, v) + t g_2(v, v) > 0$'dır, çünkü iki terim de $\ge 0$'dır ve biri $> 0$'dır.
3. Evet: $\ge 0$ olan iki değerin toplamı $\ge 0$'dır. Hayır: $\mathbb{R}^2$ üzerinde $dx^2 - dy^2$ ve $dy^2 - dx^2$ dejenere değildir ve toplamları $0$'dır. @thm:tlie-metric-exists teoremindeki birimin ayrışımlarının metrikler için işlemesinin ve başka imzalı metrikler vermemesinin nedeni budur.
:::

::: solution exr:tlie-sphere-distance
1. $\alpha = \arccos(\mathbf{p} \cdot \mathbf{q})$ olsun. $\mathbf{q} \ne \pm\mathbf{p}$ ise $\mathbf{e}$, $\mathbf{q} - (\mathbf{p} \cdot \mathbf{q})\mathbf{p}$ yönündeki birim vektör olsun. $\gamma(s) = \cos s \, \mathbf{p} + \sin s \, \mathbf{e}$, $0 \le s \le \alpha$ eğrisinin hızı $1$'dir ve $\mathbf{q}$'da biter. $\mathbf{q} = -\mathbf{p}$ ise herhangi bir yarım büyük çember alın. $\mathbf{q} = \mathbf{p}$ ise ispatlanacak bir şey yoktur.
2. $F(\mathbf{x}) = \arccos(\mathbf{p} \cdot \mathbf{x})$ için $|\mathbf{p} \cdot \mathbf{x}| < 1$ olan yerde $\nabla F = -\mathbf{p}/\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$'dir. @prop:tlie-gradient-height gereğince $\operatorname{grad} f$ izdüşümdür: $-(\mathbf{p} - (\mathbf{p} \cdot \mathbf{x})\mathbf{x})/\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$. $|\mathbf{x}| = 1$ için payın uzunluğu $\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$'dir, dolayısıyla uzunluk $1$'dir.
3. $f$ fonksiyonu $S^2$ üzerinde süreklidir ve $f(\mathbf{p}) = 0$, $f(-\mathbf{p}) = \pi$'dir. $s$, $\gamma(s) = \mathbf{p}$ olduğu son an olsun. $r$, $s$'den sonra $\gamma(r) = -\mathbf{p}$ olduğu ilk an olsun; böyle bir an yoksa $r = b$ alın. $(s, r)$ üzerinde eğri $\pm\mathbf{p}$'den kaçınır ve $|(f \circ \gamma)'| = |\langle \operatorname{grad} f, \gamma' \rangle_g| \le \lvert \gamma' \rvert_g$. $[s + \varepsilon, r - \varepsilon]$ üzerinde integral alıp $\varepsilon \to 0$ yapın: $f(\gamma(r)) \le L_g(\gamma)$. $\gamma(r) = -\mathbf{p}$ ise $f(\gamma(r)) = \pi \ge f(\mathbf{q})$'dur. Aksi hâlde $\gamma(r) = \mathbf{q}$'dur. Her iki durumda da $L_g(\gamma) \ge \arccos(\mathbf{p} \cdot \mathbf{q})$.
:::

::: solution exr:tlie-killing-stereo
1. $DX$'in satırları $X^1 = uv$ ve $X^2 = \frac12(1 - u^2 + v^2)$'nin türevleridir, yani $(v, u)$ ve $(-u, v)$. Sonra, $\partial_u \lambda = -16u/D^3$ ve $\partial_v \lambda = -16v/D^3$. Buna göre $X\lambda = -16(u^2 v + \frac12 v(1 - u^2 + v^2))/D^3 = -8v(1 + u^2 + v^2)/D^3 = -8v/D^2$.
2. $g_{ij} = \lambda \delta_{ij}$ ile @eq:tlie-killing-equation eşitliğinin ilk terimi $(X\lambda)\delta_{ij}$'dir. Diğer ikisi $\lambda \, \partial_i X^j$ ve $\lambda \, \partial_j X^i$'dir.
3. $DX + DX^{\mathsf T} = 2v \, I$. Buna göre sol taraf $(-8v/D^2 + (4/D^2) \cdot 2v) \, \delta_{ij} = 0$.
:::

::: solution exr:tlie-tori-not-isometric
1. Açılarla yapılan parametrizasyon, $\mathbb{R}^2$'deki küçük bir açık kareyi düz simidin bir açık kümesine gönderir ve metrik $du^2 + dv^2$'ye geri çekilir. Dolayısıyla bu, Öklid metrikli düzlemin bir açık kümesinden bir izometridir.
2. $F$'nin düz simitten dönel simit üzerine bir izometri olduğunu varsayın. $q$ dış çember üzerinde olsun ve $p = F^{-1}(q)$ olsun. 1. maddeye göre $p$'nin bir $U$ komşuluğu düzlemin bir açık kümesine izometriktir. Bu durumda $F(U)$, $q$'nun bir komşuluğudur ve $F$, $U$'yu bu komşuluğun üzerine izometrik olarak gönderir; dolayısıyla $F(U)$ de düzlemin bir açık kümesine izometriktir. Düzlemde $K = 0$'dır. @thm:egr-theorema-egregium gereğince yerel bir izometri $K$'yi korur, dolayısıyla $K(q) = 0$. Ama $K(q) = 1/(b(a + b)) > 0$.
3. $v = \pm\pi/2$ çemberlerinde $K = \cos v/(b(a + b\cos v)) = 0$'dır. Dolayısıyla orada $K$'nin değeri bir çelişki vermez. $\cos v \ne 0$ olan her nokta işe yarar.
:::

::: solution exr:tlie-killing-bracket
1. Bir fonksiyon için $\mathcal{L}_{[X, Y]} f = X(Yf) - Y(Xf)$'dir; bu, parantezin tanımıdır. Bir kovektör alanı $A$ için @eq:tlie-lie-formula eşitliğini iki kez uygulayın:
$$ (\mathcal{L}_X \mathcal{L}_Y A)(Z) = X(Y(A(Z))) - X(A([Y, Z])) - Y(A([X, Z])) + A([Y, [X, Z]]) . $$
$X$ ile $Y$'nin yerini değiştirin ve farkı alın. Ortadaki terimler sadeleşir ve geriye $[X, Y](A(Z)) - A([X, [Y, Z]] - [Y, [X, Z]])$ kalır. Jacobi özdeşliği gereğince $[X, [Y, Z]] - [Y, [X, Z]] = [[X, Y], Z]$. Dolayısıyla fark, yine @eq:tlie-lie-formula gereğince $(\mathcal{L}_{[X, Y]} A)(Z)$'dir. $k$ argüman için aynı hesap, her seferinde bir argümanla yapılır.
2. $\mathcal{L}_X g = 0$ ve $\mathcal{L}_Y g = 0$ ise $\mathcal{L}_{[X, Y]} g = \mathcal{L}_X 0 - \mathcal{L}_Y 0 = 0$.
3. @exr:tlie-bracket-translation gereğince $[-y \, \partial_x + x \, \partial_y, \partial_x] = -\partial_y$ ve bu bir Killing alanıdır.
:::

::: solution exr:tlie-riemann
Riemann, $n - 1$ boyutlu bir manifoldu hareket ettirerek $n$ katlı genişlemiş bir manifold kurar; böylece bir nokta $n$ sayıyla belirlenir. Çizgi elemanı için $ds$'in $dx$'lerde birinci dereceden homojen olmasını ve bütün $dx$'ler işaret değiştirdiğinde değişmemesini ister. Böyle en basit ifade, her yerde pozitif olan bir kuadratik formun, $\sum g_{ij} \, dx^i \, dx^j$'nin karekökü, yani bir Riemann metriğidir. Bir sonraki durum olarak dördüncü dereceden bir formun dördüncü kökünü anar ve onu bir kenara bırakır. Formda $n(n + 1)/2$ fonksiyon vardır ve bir koordinat değişimi bunlardan $n$ tanesini seçebilir. Böylece her noktada $n(n - 1)/2$ sayı kalır. Riemann bu sayıların, noktada $n(n - 1)/2$ yüzey yönündeki eğrilikler olduğunu gösterir. Bir yüzey yönündeki eğrilik, o yönde başlayan jeodeziklerin oluşturduğu yüzeyin Gauss eğriliğidir.
:::

::: solution exr:tlie-killing
Killing çizgi elemanını diferansiyellerde kuadratik bir form olarak yazar ve onu koruyan $\delta x_i = \xi_i \, \delta t$ sonsuz küçük dönüşümlerini arar. Koşul, her $(i, j)$ çifti için bir tane olmak üzere, $\xi_i$ için birinci mertebeden $n(n + 1)/2$ doğrusal denklemden oluşan bir sistemdir. Bu, şimdi Killing denklemi denen @eq:tlie-killing-equation denklemidir.

Sınır için $Y_j = \sum_l g_{jl} X^l$ alın. Çarpım kuralı gereğince @eq:tlie-killing-equation denklemi $\partial_i Y_j + \partial_j Y_i = 2\sum_l \Gamma^l_{ij} Y_l$ olur; burada $\Gamma^l_{ij}$, $g$ ve birinci türevlerinden yapılan fonksiyonlardır. $T_{ijk} = \partial_i \partial_j Y_k$ olsun; böylece $T_{ijk} = T_{jik}$ olur. $(j, k)$ denkleminin $\partial_i$ türevi $T_{ijk} + T_{ikj} = R_{ijk}$ verir; burada $R_{ijk}$, $Y$ ve $DY$ cinsinden doğrusaldır. @prop:tlie-killing-plane içindeki gibi, $2T_{ijk} = R_{ijk} + R_{jki} - R_{kij}$. Dolayısıyla ikinci türevler $(Y, DY)$ cinsinden doğrusaldır.

Haritada pürüzsüz bir $c$ eğrisi boyunca $z(s) = (Y(c(s)), DY(c(s)))$, $z' = M(s) z$ doğrusal sistemini çözer. $z(0) = 0$ ise çözümlerin tekliği gereğince $z = 0$'dır. $p$ çevresindeki bir harita yuvarının her noktasına bir doğru parçasıyla ulaşılır, dolayısıyla yuvar üzerinde $X = 0$'dır. Demek ki yakınında $X = 0$ olan noktaların kümesi açıktır. Bu küme kapalıdır da: kümenin bir $q$ yığılma noktasında süreklilikten $X(q) = 0$ ve $DX(q) = 0$'dır ve argüman $q$'da uygulanır. $M$ bağlantılı olduğundan $M$ üzerinde $X = 0$'dır.

Böylece $X \mapsto (Y(p), DY(p))$ doğrusal dönüşümü Killing alanları üzerinde birebirdir. Denklem, $DY(p)$'nin simetrik kısmının $Y(p)$ ile belirlendiğini söyler. Dolayısıyla görüntü, boyutu $n + n(n - 1)/2 = n(n + 1)/2$ olan bir uzayda yer alır.
:::

::: solution exr:tlie-compute
1. `TestEllipseOnSphere` testi, $4096$ adımlı `Length` ile $6.3544750680$ uzunluğunu verir. Görüntünün $200000$ kenarlı çokgeninin uzunluğu $6.3544750676$'dır. Olması gerektiği gibi $4 \times 10^{-10}$ hassasiyetle uyuşurlar: $S^2$ üzerindeki bir eğrinin uzunluğu haritaya bağlı değildir.
2. $[0, 1]$ üzerinde $n = 4$, $8$, $16$ ve $32$ ile Simpson kuralının hataları $-9.822 \times 10^{-5}$, $-6.917 \times 10^{-6}$, $-4.316 \times 10^{-7}$ ve $-2.696 \times 10^{-8}$'dir. Her ikiye katlamada hata yaklaşık $16$'ya bölünür, dolayısıyla yöntemin mertebesi $4$'tür. $100$, $200$ ve $400$ kenarlı çokgenin hataları $-1.843 \times 10^{-3}$, $-4.609 \times 10^{-4}$ ve $-1.152 \times 10^{-4}$'tür ve her adımda dörtte birine iner. Bir kiriş, yayından uzunluğunun küpü mertebesinde bir terim kadar kısadır, dolayısıyla hata $O(n^{-2})$'dir. Bütün periyot üzerinde, integrand pürüzsüz ve periyodik olduğundan Simpson kuralı mertebe $4$'ten çok daha hızlı yakınsar. Testin $[0, 1]$ aralığını kullanmasının nedeni budur.
3. $L_x$ için ızgaradaki en büyük eleman formülle $2.8 \times 10^{-10}$, akışla $1.9 \times 10^{-8}$'dir. Bunlar yuvarlama hatalarıdır ve $L_x$ bir Killing alanıdır. Ölçekleme alanı için iki yöntem de orijinde en büyük elemanı $8.000$ verir. Bu, $8(1 - u^2 - v^2)/D^3$'ün $0$'daki değeridir ve ölçekleme alanı bir Killing alanı değildir.
:::

::: solution exr:tlie-lean
Yeni iç çarpımı $2 \cdot g$ olarak tanımlayın ve yapının beş alanını kontrol edin.

```lean
example {B : Type*} [TopologicalSpace B] {F : Type*} [NormedAddCommGroup F] [NormedSpace ℝ F]
    {E : B → Type*} [TopologicalSpace (Bundle.TotalSpace F E)]
    [∀ b, TopologicalSpace (E b)] [∀ b, AddCommGroup (E b)] [∀ b, Module ℝ (E b)]
    [∀ b, IsTopologicalAddGroup (E b)] [∀ b, ContinuousConstSMul ℝ (E b)]
    [FiberBundle F E] [VectorBundle ℝ F E] (g : Bundle.RiemannianMetric E) :
    ∃ g' : Bundle.RiemannianMetric E, ∀ b (v w : E b), g'.inner b v w = 2 * g.inner b v w := by
  refine ⟨{ inner := fun b => (2 : ℝ) • g.inner b
            symm := fun b v w => by simp [g.symm b v w]
            pos := fun b v hv => by
              have := g.pos b v hv
              simp only [smul_apply, smul_eq_mul]
              positivity
            continuousAt := fun b => by
              simpa [smul_apply, smul_eq_mul] using
                (g.continuousAt b).const_mul (2 : ℝ)
            isVonNBounded := fun b => by
              refine (g.isVonNBounded b).subset ?_
              intro v hv
              simp only [Set.mem_ofPred_eq, smul_apply, smul_eq_mul] at hv ⊢
              by_contra h
              push Not at h
              linarith }, ?_⟩
  intro b v w
  simp
```

`symm` ve `pos` alanları metriğin simetrisi ve pozitifliğidir. `continuousAt`, $v \mapsto 2g(v, v)$ fonksiyonunun $0$'da sürekli olmasını ister. `isVonNBounded`, yeni iç çarpımın birim yuvarının lif topolojisinde sınırlı olmasını ister. Bu yuvar $g$'nin birim yuvarının içinde kalır, çünkü $2g(v, v) < 1$ ise $g(v, v) < 1$'dir.
:::
