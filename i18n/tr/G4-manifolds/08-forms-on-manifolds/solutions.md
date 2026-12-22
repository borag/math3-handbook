---
title: Çözümler
source: content/G4-manifolds/08-forms-on-manifolds/solutions.md
source_hash: "51575453"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dfm-alternating
1. $(dx \wedge dy)(u, v) = 1 \cdot 1 - 2 \cdot 3 = -5$ ve $(dy \wedge dx)(u, v) = 5$. İşaret negatiftir, bu yüzden $u$'dan $v$'ye dönüş saat yönündedir.
2. $\alpha(u, v) = \mathbf{n} \cdot (u \times v)$ ve $\mathbf{n} = (2, 0, 1)$. O zaman $(i_u \alpha)(w) = \mathbf{n} \cdot (u \times w) = (\mathbf{n} \times u) \cdot w$ olur. Bu değer, ancak ve ancak $u$, $(2, 0, 1)$'in bir katı ise her $w$ için $0$'dır.
3. $\binom{4}{2} = 6$ ve $5 > 4$ olduğundan $\Lambda^5(V^*) = 0$.
:::

::: answer chk:dfm-forms
1. $(r, t) \mapsto (r\cos t, r\sin t)$ dönüşümünün Jacobi matrisinin determinantı $r$'dir, dolayısıyla $dx \wedge dy = r \, dr \wedge dt$.
2. $\omega_p(e_1, e_2) = \det(e_3, e_1, e_2) = 1$ ve $\omega_p(e_2, e_1) = -1$.
3. Evet. Antipodal dönüşüm $a(p) = -p$ için $a^*(z \, dz) = (-z) \, d(-z) = z \, dz$ olur. Böylece form, $da$'nın eşleştirdiği vektörler üzerinde $p$ ve $-p$ noktalarında aynı değeri alır ve $\mathbb{R}P^2$ üzerine iner.
:::

::: answer chk:dfm-pullback
1. $c^*(x \, dx + y \, dy) = \cos t \, (-\sin t) \, dt + \sin t \cos t \, dt = 0$. Kural 4 gereğince $x \, dx + y \, dy = d\big( \frac12 (x^2 + y^2) \big)$ formunun geri çekmesi, $\frac12$ sabitinin $d$'sidir ve bu $0$'dır.
2. $\det \begin{pmatrix} 1 & 1 \\ v & u \end{pmatrix} = u - v$, dolayısıyla $F^*(dx \wedge dy) = (u - v) \, du \wedge dv$. Bu, $F$'nin düzlemi katladığı $u = v$ doğrusu üzerinde $0$'dır.
3. $da_p(v) = -v$, dolayısıyla $(a^*\omega)_p(v, w) = \omega_{-p}(-v, -w) = \det(-p, -v, -w) = -\det(p, v, w) = -\omega_p(v, w)$.
:::

::: answer chk:dfm-exterior-derivative
1. $d(xy \, dz) = y \, dx \wedge dz + x \, dy \wedge dz$. Bunun $d$'si $dy \wedge dx \wedge dz + dx \wedge dy \wedge dz = 0$ olur.
2. $d\omega = dx \wedge dy$, dolayısıyla $d\omega(X, Y) = 1 \cdot x - 0 \cdot 0 = x$. Sağ tarafta $X(\omega(Y)) = \partial_x(x^2) = 2x$ ve $Y(\omega(X)) = 0$. Ayrıca $[X, Y] = \partial_y$, dolayısıyla $\omega([X, Y]) = x$. Sağ taraf $2x - 0 - x = x$ olur.
3. Birincisi, $\eta$ bir $1$-manifold üzerinde $1$-formdur, dolayısıyla $d\eta$ orada bir $2$-formdur ve bu $0$'dır. İkincisi, $d\eta = \iota^* d(x \, dy) = \iota^*(dx \wedge dy)$ olur ve bir doğrunun $\Lambda^2$'si $0$ olduğundan bu $0$'dır.
:::

::: answer chk:dfm-cartan
1. $i_X(dx \wedge dy) = x \, dy$, dolayısıyla $\mathcal{L}_X(dx \wedge dy) = d(x \, dy) + i_X(0) = dx \wedge dy$. Akış $\theta_t^*(dx \wedge dy) = d(e^t x) \wedge dy = e^t \, dx \wedge dy$ verir ve $t = 0$'da türevi $dx \wedge dy$'dir.
2. $(x, -y, 0)$ alanının diverjansı $1 - 1 + 0 = 0$'dır, dolayısıyla akışı @prop:dfm-divergence-free gereğince hacmi korur. $(x, y, z)$ alanının diverjansı $3$'tür ve akışı $e^t p$ hacimleri $e^{3t}$ ile çarpar.
3. $d\omega = 0$ ise Cartan formülü $\mathcal{L}_X \omega = d(i_X \omega)$ verir.
:::

::: answer chk:dfm-closed-exact
1. $d\eta = 2 \, dx \wedge dy \ne 0$, dolayısıyla $\eta$ kapalı değildir. $S^1$'e geri çekmesi $d\theta$'dır; bu form kapalıdır ve @prop:dfm-angle-form gereğince tam değildir.
2. $\gamma(t) = (\cos t, \sin t)$ ile $(1 + x) \, d\theta$ formu $dt + \cos t \, dt$ olarak geri çekilir. $f = y$ fonksiyonu için $\gamma^* df = \cos t \, dt$ olur. Dolayısıyla $f = y$ ve $c = 1$.
3. Hayır. $d(x \, dy \wedge dz) = dx \wedge dy \wedge dz \ne 0$, dolayısıyla form kapalı bile değildir.
:::

::: answer chk:dfm-maxwell
1. $F = 2 \, dx \wedge dy + dz \wedge dt$. Katsayıları sabittir, dolayısıyla $dF = 0$.
2. $A = x \, dy - y \, dx$ için $dA = 2 \, dx \wedge dy$ olur. $A = 2x \, dy$ için de öyle. İkisi $d(xy)$ kadar farklıdır; bu bir ayar dönüşümüdür.
3. ${\star}(dx \wedge dt) = dy \wedge dz$ ve ${\star}(dy \wedge dz) = -dx \wedge dt$. Dolayısıyla ${\star}{\star}(dx \wedge dt) = -dx \wedge dt$.
:::

::: answer chk:dfm-symplectic
1. $X_H = p \, \partial_q - q \, \partial_p$. İntegral eğrileri $q = r\cos(t - t_0)$, $p = -r\sin(t - t_0)$ olup $0$ etrafında, $1$ açısal hızıyla saat yönünde dönen çemberlerdir.
2. $\omega$ kapalıdır, çünkü katsayıları sabittir. $v = (a, b, c, e)$ için $i_v \omega = a \, dy - b \, dx + c \, dw - e \, dz$ olur ve bu yalnızca $v = 0$ için $0$'dır. $2$-formlar değişmeli olduğundan iki çapraz terim eşittir ve $\omega \wedge \omega = 2 \, dx \wedge dy \wedge dz \wedge dw$.
3. $x$-ekseni etrafındaki dönme, $X = -z \, \partial_y + y \, \partial_z$. $(x, y, z) \mapsto (y, z, x)$ devirli değişimi bir dönmedir, dolayısıyla $\omega$'yı korur ve @sec:dfm-symplectic içindeki $H = z$ durumunu bu duruma taşır.
:::

## Alıştırmalar

::: solution exr:dfm-wedge-compute
1. $(dx + dy) \wedge (dx - dy) = -dx \wedge dy + dy \wedge dx = -2 \, dx \wedge dy$. Paket bu çarpım için `(-2) dx1^dx2` yazdırır.
2. $dy \wedge dy$ ve $dz \wedge dz$ terimleri $0$'dır ve $dz \wedge dy = -dy \wedge dz$. Dolayısıyla çarpım $dx \wedge dy - dx \wedge dz - 3 \, dy \wedge dz$ olur.
3. $(dx \wedge dy)^2$ ve $(dz \wedge dw)^2$ kareleri $0$'dır. $2$-formlar değişmeli olduğundan iki çapraz terim eşittir. Dolayısıyla çarpım $2 \, dx \wedge dy \wedge dz \wedge dw$ olur.
:::

::: solution exr:dfm-wedge-eval
1. $(dx \wedge dy)(u, v) = 1 \cdot 1 - 0 \cdot 0 = 1$ ve $(dy \wedge dz)(u, v) = 0 \cdot 1 - 2 \cdot 1 = -2$. Dolayısıyla $\alpha(u, v) = 1 - 6 = -5$.
2. $dy \wedge dz$, $dz \wedge dx$ ve $dx \wedge dy$ katsayıları $n = (3, 0, 1)$ verir. O zaman $u \times v = (-2, -1, 1)$ ve $n \cdot (u \times v) = -6 + 0 + 1 = -5$.
3. $\alpha(u, v)$, ancak ve ancak $u \times v$ vektörü $n$'ye ortogonal ise, yani $u$ ve $v$'nin düzlemi $n$'yi içeriyorsa $0$ olur. Örneğin $u = (3, 0, 1)$ ve $v = (0, 1, 0)$: $\alpha(u, v) = 3 + 3 \cdot (-1) = 0$. Böyle bütün düzlemler, $n$'den geçen doğruyu içerir.
:::

::: solution exr:dfm-interior
1. $i_{\partial_x}(dx \wedge dy) = dy$, paketin de doğruladığı gibi. Dönme alanı için $i_X(dx \wedge dy) = X^x \, dy - X^y \, dx = -y \, dy - x \, dx$.
2. $i_{\partial_x}(dx \wedge dy \wedge dz) = dy \wedge dz$. Radyal alan için sonuç $x \, dy \wedge dz - y \, dx \wedge dz + z \, dx \wedge dy$ olur ve bu $\Phi$'dir.
3. $i_X(dy \wedge dz) = y \, dz - z \, dy$, $i_X(dz \wedge dx) = z \, dx - x \, dz$ ve $i_X(dx \wedge dy) = x \, dy - y \, dx$. Dolayısıyla $i_X \Phi = x(y \, dz - z \, dy) + y(z \, dx - x \, dz) + z(x \, dy - y \, dx) = 0$.
:::

::: solution exr:dfm-polar-pullback
$P^*dx = \cos t \, dr - r \sin t \, dt$ ve $P^*dy = \sin t \, dr + r \cos t \, dt$ ile:
$$ P^*(x \, dy - y \, dx) = r^2 \, dt , \qquad P^*(x \, dx + y \, dy) = r \, dr , \qquad P^*(dx \wedge dy) = r \, dr \wedge dt . $$
$P$'nin Jacobi matrisinin determinantı $r \cos^2 t + r \sin^2 t = r$'dir; @prop:dfm-top-pullback de bunu öngörür.
:::

::: solution exr:dfm-curl-grad
@eq:dfm-grad-curl-div gereğince $df = \omega_{\operatorname{grad} f}$ ve $d\omega_F = \Phi_{\operatorname{curl} F}$. Dolayısıyla $d(df) = \Phi_{\operatorname{curl} \operatorname{grad} f}$ olur ve bir akı formu yalnızca $0$ alanı için $0$'dır. Aynı biçimde, $G = \operatorname{curl} F$ ile $d(\Phi_G) = (\operatorname{div} G) \, \mathrm{vol}$ ifadesi $\operatorname{div} \operatorname{curl} F = 0$ verir.

$f = x^2 y z$ için $\operatorname{grad} f = (2xyz, x^2 z, x^2 y)$ ve rotasyoneli $(x^2 - x^2, 2xy - 2xy, 2xz - 2xz) = 0$'dır. $F = (yz, xz^2, x^3)$ için $\operatorname{curl} F = (-2xz, y - 3x^2, z^2 - z)$ ve diverjansı $-2z + 1 + 2z - 1 = 0$'dır.
:::

::: solution exr:dfm-angle-not-exact
1. $r^2 = x^2 + y^2$ ile $\partial_x(x/r^2) = (y^2 - x^2)/r^4$ ve $\partial_y(-y/r^2) = (y^2 - x^2)/r^4$. $d(d\theta)$ içindeki $dx \wedge dy$ katsayısı bunların farkıdır, yani $0$.
2. $c^* df = d(f \circ c)$, dolayısıyla $\int_0^{2\pi} c^* df = f(c(2\pi)) - f(c(0)) = 0$. @fig:dfm-angle içindeki (b) paneli, $A$ boyunca sürekli açının $2\pi$ arttığını gösterir; dolayısıyla $d\theta$'nın $A$ üzerindeki integrali $2\pi$'dir.
3. $x > 0$ üzerinde $f = \arctan(y/x)$ için $df = (x \, dy - y \, dx)/(x^2 + y^2)$ olur. Dolayısıyla $d\theta$ orada tamdır ve kapalı $B$ döngüsü üzerindeki integrali, madde 2 gereğince $0$'dır.
:::

::: solution exr:dfm-sphere-stereo
1. Kuzey kutbunda, $(x, y)$-düzlemi üzerinde $\omega = dx \wedge dy$ olur ve $d\psi_S$'nin $0$'daki değeri o düzleme giden birim dönüşümün $2$ katıdır. Dolayısıyla $0$'da $\psi_S^*\omega = 4 \, dw_1 \wedge dw_2$.
2. $\tau(u) = u/\lvert u \rvert^2$ geçişi kendi tersidir ve $0$ dışında $\psi_S = \psi_N \circ \tau$. Jacobi matrisi $(I - 2\hat{u}\hat{u}^T)/\lvert u \rvert^2$'nin özdeğerleri $-\lvert u \rvert^{-2}$ ve $\lvert u \rvert^{-2}$'dir, dolayısıyla $\det D\tau(u) = -\lvert u \rvert^{-4}$. @prop:dfm-top-pullback ve @eq:dfm-area-stereo ile,
$$ \psi_S^*\omega = \tau^*\psi_N^*\omega = \frac{-4}{(1 + \lvert w \rvert^{-2})^2} \cdot \big( -\lvert w \rvert^{-4} \big) \, dw_1 \wedge dw_2 = \frac{4}{(1 + \lvert w \rvert^2)^2} \, dw_1 \wedge dw_2 . $$
$w = 0$'da madde 1 aynı değeri verir.
3. $\tau$ geçişinin Jacobi determinantı negatiftir, dolayısıyla iki harita düzlemi $\omega$'ya göre zıt yönlerde çevirir. Bölüm 9 buna zıt yönlendirmeli bir harita çifti der.
:::

::: solution exr:dfm-cartan-functions
1. $i_X f = 0$, dolayısıyla sağ taraf $i_X(df) = Xf = \mathcal{L}_X f$ olur. $df$ için sağ taraf $d(i_X df) + i_X(d \, df) = d(Xf)$ olur ve kural 3 gereğince bu $\mathcal{L}_X df$'dir.
2. $i_X(x \, dy) = x^2$ ve $d(x \, dy) = dx \wedge dy$, ayrıca $i_X(dx \wedge dy) = -y \, dy - x \, dx$. Dolayısıyla $\mathcal{L}_X(x \, dy) = 2x \, dx - x \, dx - y \, dy = x \, dx - y \, dy$. @eq:dfm-lie-coordinates $(Xx) \, dy + x \, dX^y = -y \, dy + x \, dx$ verir; aynı sonuç.
3. $\mathcal{L}_X(dx \wedge dy) = d(-x \, dx - y \, dy) = 0$. Düzlemin dönmeleri alanı korur.
:::

::: solution exr:dfm-pendulum
1. $dH = \sin q \, dq + p \, dp$ ve @eq:dfm-hamilton-equations $X_H = p \, \partial_q - \sin q \, \partial_p$ verir. O zaman $X_H H = p \sin q - \sin q \, p = 0$.
2. Eğri üzerinde $\sin(q/2) = k \sin s$, dolayısıyla $\cos q = 1 - 2k^2 \sin^2 s$ ve $\frac12 p^2 = 2k^2 \cos^2 s$. O zaman $H = 2k^2 - 1$. $p = \pm 2\cos(q/2)$ üzerinde $\frac12 p^2 = 2\cos^2(q/2) = 1 + \cos q$, dolayısıyla $H = 1$.
3. $X_H = 0$ olduğu yerler $p = 0$ ve $\sin q = 0$ noktalarıdır: $H$'nin minimumu olan $H = -1$ ile $q = 0$ alt noktası ve ayırıcı eğri üzerinde bulunan $H = 1$ ile $q = \pi$ üst noktası.
4. $X_H = -z \, \partial_y + y \, \partial_z$, yani $x$-ekseni etrafındaki dönme, @chk:dfm-symplectic içindeki gibi.
:::

::: solution exr:dfm-torus-forms
1. $F^*d\theta = 2 \, d\theta + d\varphi$ ve $F^*d\varphi = d\theta + d\varphi$. Dolayısıyla $F^*(d\theta \wedge d\varphi) = (2 \, d\theta + d\varphi) \wedge (d\theta + d\varphi) = 2 \, d\theta \wedge d\varphi + d\varphi \wedge d\theta = d\theta \wedge d\varphi$.
2. $a \, d\theta + b \, d\varphi$ formunun $\varphi = 0$ çemberi üzerindeki integrali $2\pi a$, $\theta = 0$ üzerindeki integrali $2\pi b$'dir. Tam bir formun her kapalı eğri üzerindeki integrali $0$'dır, dolayısıyla $a = b = 0$.
3. Madde 2 gereğince $F^*d\theta = 2 \, d\theta + d\varphi$ tam değildir. $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ matrisinin determinantı $1$'dir ve tersi $\begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$ tam sayı elemanlıdır. Dolayısıyla $F$ bir difeomorfizmadır ve madde 1 onun $d\theta \wedge d\varphi$'yı koruduğunu gösterir.
:::

::: solution exr:dfm-prove-d
1. $\varphi(U \cap \tilde U)$ üzerinde $\tau = \tilde\varphi \circ \varphi^{-1}$ olsun. O zaman $(\varphi^{-1})^*\omega = \tau^*(\tilde\varphi^{-1})^*\omega$ ve @thm:pullback-commutes-d, $d\big( (\varphi^{-1})^*\omega \big) = \tau^* d\big( (\tilde\varphi^{-1})^*\omega \big)$ verir. $\varphi^*$ uygulayın ve $\varphi^* \tau^* = (\tau \circ \varphi)^* = \tilde\varphi^*$ eşitliğini kullanın. Bu $d_\varphi \omega = d_{\tilde\varphi} \omega$ verir. Dolayısıyla yerel operatörler kesişimlerde çakışır ve $M$ üzerinde $d$'yi tanımlar.
2. $Y$ yerine $fY$ koyun. O zaman $X(\omega(fY)) = (Xf) \, \omega(Y) + f \, X(\omega(Y))$ ve $fY(\omega(X)) = f \, Y(\omega(X))$. Ayrıca $[X, fY] = (Xf) \, Y + f \, [X, Y]$. $Xf$ içeren terimler birbirini götürür ve geriye sağ tarafın $f$ katı kalır.
3. Antisimetri gereğince sağ taraf $X$'e göre de $C^\infty(M)$-doğrusaldır. $Y_p = 0$ ise $p$ yakınında $Y = \sum_i Y^i \partial_i$ yazın, burada $Y^i(p) = 0$, ve $p$ yakınında $1$ olan bir tümsek fonksiyonuyla çarpın. Fonksiyonlar üzerinden doğrusallık, $p$'deki değerin $0$ olduğunu gösterir. Dolayısıyla $p$'deki değer yalnızca $X_p$ ve $Y_p$'ye bağlıdır ve onların alterne çift doğrusal bir dönüşümüdür; yani bir $2$-formdur.
:::

::: solution exr:dfm-prove-cartan
1. $\mathcal{L}_X(f \, dg) = (Xf) \, dg + f \, d(Xg)$. Öbür tarafta $d(i_X(f \, dg)) = d(f \, Xg) = (Xg) \, df + f \, d(Xg)$ ve $i_X(df \wedge dg) = (Xf) \, dg - (Xg) \, df$. Toplam $(Xf) \, dg + f \, d(Xg)$ olur.
2. $D = \mathcal{L}_X i_Y - i_Y \mathcal{L}_X$ olsun. $\mathcal{L}_X$ bir türetme, $i_Y$ ise $-1$ dereceli bir antitüretme olduğundan $D$ de $-1$ dereceli bir antitüretmedir. Bir fonksiyon üzerinde $D f = 0 - i_Y(Xf) = 0$. $df$ üzerinde $D(df) = X(Yf) - i_Y d(Xf) = X(Yf) - Y(Xf) = [X, Y] f = i_{[X, Y]} df$. Fonksiyonlar üzerinde $0$ olan $-1$ dereceli bir antitüretme fonksiyonlar üzerinden doğrusaldır, dolayısıyla bir haritada $dx^i$ üzerindeki değerleriyle belirlenir. İki taraf orada çakışır.
3. $\mathcal{L}_X \mathcal{L}_Y - \mathcal{L}_Y \mathcal{L}_X$, $d$ ile değişmeli olan, $0$ dereceli yerel bir türetmedir. Fonksiyonlar üzerinde $X(Yf) - Y(Xf) = [X, Y] f$ olur. @thm:dfm-cartan ispatındaki argümanla bu, $\mathcal{L}_{[X, Y]}$'ye eşittir.
:::

::: solution exr:dfm-gauge
1. $d(\vec{A} \cdot dx)$ formunun uzay kısmı $\Phi_{\operatorname{curl} \vec{A}}$, zaman kısmı $\sum_i \partial_t A_i \, dt \wedge dx^i = -(\partial_t \vec{A} \cdot dx) \wedge dt$ olur. Ayrıca $d(-\phi \, dt) = -(\nabla\phi \cdot dx) \wedge dt$. @eq:dfm-maxwell-form ile karşılaştırın: $B = \operatorname{curl} \vec{A}$ ve $E = -\nabla\phi - \partial_t \vec{A}$.
2. $dF = d(dA) = 0$, dolayısıyla @prop:dfm-maxwell gereğince $\operatorname{div} B = 0$ ve $\operatorname{curl} E + \partial_t B = 0$. Doğrudan bakılırsa bunlar $\operatorname{div} \operatorname{curl} \vec{A} = 0$ ve $-\operatorname{curl} \operatorname{grad} \phi - \partial_t \operatorname{curl} \vec{A} + \partial_t \operatorname{curl} \vec{A} = 0$ eşitlikleridir.
3. $d(A + df) = dA$. Değişim $\phi \mapsto \phi - \partial_t f$ ve $\vec{A} \mapsto \vec{A} + \nabla f$ biçimindedir.
4. $F = 2 \, dx \wedge dy + dz \wedge dt$ ve $A = -y \, dx + x \, dy + z \, dt$ için $dA = F$. Dolayısıyla $\phi = -z$ ve $\vec{A} = (-y, x, 0)$. Kontrol: $-\nabla\phi = (0, 0, 1)$ ve $\operatorname{curl}(-y, x, 0) = (0, 0, 2)$.
:::

::: solution exr:dfm-canonical-nondegenerate
1. Bir kovektör $\xi = \sum_i p_i \, dq^i = \sum_j \big( \sum_i p_i \, \partial q^i/\partial \tilde{q}^j \big) d\tilde{q}^j$ biçimindedir ve bu $\tilde{p}_j$'yi verir. $T^*M$ üzerinde $d\tilde{q}^j = \sum_l (\partial \tilde{q}^j / \partial q^l) \, dq^l$. Dolayısıyla $\sum_j \tilde{p}_j \, d\tilde{q}^j = \sum_{i, l} p_i \big( \sum_j \frac{\partial q^i}{\partial \tilde{q}^j} \frac{\partial \tilde{q}^j}{\partial q^l} \big) dq^l = \sum_i p_i \, dq^i$; çünkü iki Jacobi matrisi birbirinin tersidir.
2. Bir $v \ne 0$ için $\omega(v, \cdot) = 0$ olsun ve $v = e_1$'i $e_1, \dots, e_{2n}$ tabanına tamamlayın. @eq:dfm-wedge gereğince $\omega^n(e_1, \dots, e_{2n})$, indislerin bir bölüntüsündeki çiftler üzerinden $n$ tane $\omega(e_a, e_b)$ değerinin çarpımlarının toplamıdır. Her çarpım bir $\pm\omega(e_1, e_b) = 0$ değeri içerir. Dolayısıyla bir taban üzerinde $\omega^n = 0$ ve $\omega^n = 0$.
3. @eq:dfm-canonical gereğince $\omega^n$, bir taban $2n$-formunun $\pm n!$ katıdır ve bu $0$ değildir. Madde 2 gereğince $\omega$ her noktada dejenere değildir.
:::

::: solution exr:dfm-cartan1899
1. $d\alpha = df \wedge dg$, dolayısıyla $\alpha \wedge d\alpha = f \, dg \wedge df \wedge dg = 0$.
2. $d\alpha = -dp \wedge dx = dx \wedge dp$ ve $\alpha \wedge d\alpha = dz \wedge dx \wedge dp - p \, dx \wedge dx \wedge dp = dz \wedge dx \wedge dp$; bu hiçbir noktada $0$ değildir. Madde 1 gereğince $\alpha$, hiçbir açık küme üzerinde $f \, dg$ değildir.
3. $g_1 = z$, $f = -p$ ve $g_2 = x$. Dolayısıyla $\alpha$ üç fonksiyon ister; bu, $\mathbb{R}^3$ üzerinde bir $1$-form için en fazladır.
4. Cartan, bir Pfaff ifadesi $\omega$ için katsayılarının diferansiyellerinden kurulan türetilmiş ifadeyi $\omega'$ ile yazar. Bu, bizim $d\omega$'mızdır.
:::

::: solution exr:dfm-maxwell1865
1. $\operatorname{div} B = \partial_y \cos(z - t) = 0$. $\operatorname{curl} E = (0, -\sin(z - t), 0)$ ve $\partial_t B = (0, \sin(z - t), 0)$, dolayısıyla $\operatorname{curl} E + \partial_t B = 0$ ve @eq:dfm-maxwell-df gereğince $dF = 0$. ${\star}F$ için $E$ yerine $-B$, $B$ yerine $E$ koyun: $\operatorname{div} E = 0$ ve $\operatorname{curl} B = (\sin(z - t), 0, 0) = \partial_t E$. Dolayısıyla $d{\star}F = 0$.
2. $\rho = 0$ ile $\operatorname{curl} \operatorname{curl} E = \nabla(\operatorname{div} E) - \Delta E = -\Delta E$. $J = 0$ ile $\operatorname{curl} \operatorname{curl} E = -\partial_t \operatorname{curl} B = -\partial_t^2 E$. Dolayısıyla $\partial_t^2 E = \Delta E$; bizim birimlerimizde hızı $1$ olan bir dalga.
3. Maxwell, Weber ile Kohlrausch'un elektrik birimlerinin oranı olan saniyede $v = 310\,740\,000$ metreyi, ışık hızı için Fizeau'nun bulduğu $314\,858\,000$, Foucault'nun bulduğu $298\,000\,000$ ve yıldızların aberasyonundan bulunan $308\,000\,000$ değerleriyle karşılaştırır.
:::

::: solution exr:dfm-compute
1. Program `(x2) dx1^dx3 + (x1) dx2^dx3 + (-2*x4) dx1^dx4` ve `0` yazdırır. Elle, $d(x_1 x_2) \wedge dx_3 = x_2 \, dx_1 \wedge dx_3 + x_1 \, dx_2 \wedge dx_3$ ve $d(x_4^2) \wedge dx_1 = 2x_4 \, dx_4 \wedge dx_1 = -2x_4 \, dx_1 \wedge dx_4$.
2. $200$ formun hepsi kesin olarak $d(dw) = 0$ verir, çünkü katsayılar tam sayı katsayılı polinomlardır ve karışık kısmi türevler çakışır.
3. $100$ denemenin hepsi $\mathcal{L}_X w = d(i_X w) + i_X(dw)$ ve ayrıca $\mathcal{L}_X(dw) = d(\mathcal{L}_X w)$ verir.
4. $q = (x_1, x_2)$ ve $p = (x_3, x_4)$ ile paket $\omega \wedge \omega = -2 \, dx_1 \wedge dx_2 \wedge dx_3 \wedge dx_4$ verir. Bu, $n = 2$ için @eq:dfm-canonical eşitliğidir: $(-1)^1 \, 2! = -2$.
:::

::: solution exr:dfm-lean
`extDeriv_extDeriv` lemması $C^2$ sınıfından pürüzsüzlüğü ve `simp`'in kanıtladığı `minSmoothness ℝ 2 ≤ 2` koşulunu ister.

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {k : ℕ}
    (ω : E → E [⋀^Fin k]→L[ℝ] ℝ) (hω : ContDiff ℝ 2 ω) :
    extDeriv (extDeriv ω) = 0 := by
  exact extDeriv_extDeriv hω (by simp)
```
:::
