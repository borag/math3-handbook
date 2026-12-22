---
title: Çözümler
source: content/G4-manifolds/02-tangent-spaces/solutions.md
source_hash: "3832ba18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tgt-smooth-maps
1. Burada $\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$ olur, dolayısıyla $h \circ \varphi_S^{-1}(\mathbf{u}) = (1 - s)/(1 + s)$ bulunur. Gradyanı $-4\mathbf{u}/(1 + s)^2$ olur ve bu yalnızca $\mathbf{u} = \mathbf{0}$ noktasında, yani kuzey kutbunda sıfırdır. $\varphi_N$ haritası bu türden ikinci noktayı, güney kutbunu verir.
2. Evet. Yerel temsilci $s \mapsto \psi\big( 2\psi^{-1}(s) \big) = (2s^{1/3})^3 = 8s$ olur ve bu pürüzsüzdür.
3. @def:smf-real-projective-space gereğince $\mathbb{R}P^2$'nin topolojisi, $S^2/\{ \pm 1 \}$ yörünge uzayının topolojisidir. $S^2 \to \mathbb{R}P^2$ dönüşümü yörünge dönüşümüdür ve bölüm topolojisinin tanımı gereğince süreklidir.
:::

::: answer chk:tgt-velocities
1. $x^2 + y^2$ ifadesinin $(0, 1)$ noktasındaki gradyanı $(0, 2)$ olur. Teğet uzay bu gradyanın çekirdeğidir, yani $(a, 0)$ vektörlerinin doğrusudur. $t \mapsto (\sin 3t, \cos 3t)$ eğrisinin $t = 0$ anındaki hız vektörü $(3, 0)$ olur.
2. $xy$ ifadesinin gradyanı $(y, x, 0)$ olur ve $\mathbf{p}$ noktasında $\mathbf{0}$ eder, dolayısıyla $D_{\mathbf{v}} f(\mathbf{p}) = 0$ bulunur. $xyz$ ifadesinin gradyanı $(yz, xz, xy)$ olur ve $\mathbf{p}$ noktasında yine $\mathbf{0}$ eder, dolayısıyla cevap yine $0$ olur.
3. Eğri $\cos t \, \mathbf{p} + \sin t \, \mathbf{v}$ olur, dolayısıyla ikinci türevi $-\cos t \, \mathbf{p} - \sin t \, \mathbf{v}$ eder. $t = 0$ için bu $-\mathbf{p}$ olur ve kürenin merkezine doğru yönelir.
:::

::: answer chk:tgt-derivations
1. Yalnızca birincisi. İkincisi $1$ sabitini $1$'e gönderir ve bu @prop:tgt-constants ile çelişir. Üçüncüsü için $f = x$ ve $g = y$ alın: o zaman $\partial_1 \partial_2 (xy)(\mathbf{0}) = 1$ olur, oysa $f(\mathbf{0}) v(g) + g(\mathbf{0}) v(f) = 0$ eder.
2. @thm:tgt-basis gereğince $v = 2 \, \partial/\partial x|_{\mathbf{0}} - \partial/\partial y|_{\mathbf{0}}$ olur. $e^x \cos y$ ifadesinin $\mathbf{0}$ noktasındaki kısmi türevleri $1$ ve $0$'dır. Böylece $v(e^x \cos y) = 2$ bulunur.
3. $h = x - 1$ ve $k = y - 1$ yazın. İspattaki formül $g_1 = \int_0^1 2(1 + th)(1 + tk) \, dt = 2 + h + k + 2hk/3$ ve $g_2 = \int_0^1 (1 + th)^2 \, dt = 1 + h + h^2/3$ verir. $x^2 y - 1 = (x - 1)(x + 1)y + (y - 1)$ çarpanlara ayırması ikinci bir cevap verir: $g_1 = (x + 1)y$ ve $g_2 = 1$. Her iki ikilide de $g_1(\mathbf{a}) = 2$ ve $g_2(\mathbf{a}) = 1$ olur.
:::

::: answer chk:tgt-differential
1. $F$'nin Jacobi matrisi $\begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$ olur ve $(1, 1)$ noktasında $\begin{pmatrix} 2 & -2 \\ 2 & 2 \end{pmatrix}$ eder. İlk sütunu, $F(1, 1) = (0, 2)$ noktasında $dF_{(1, 1)}(\partial/\partial x) = 2 \, \partial/\partial x + 2 \, \partial/\partial y$ verir.
2. $r = \sqrt{x^2 + y^2}$ ve $\theta$ açı olmak üzere @eq:tgt-change-basis gereğince $\partial r/\partial x = \cos\theta$ ve $\partial\theta/\partial x = -\sin\theta/r$ olur. Dolayısıyla $\partial/\partial x = \cos\theta \, \partial/\partial r - (\sin\theta/r) \, \partial/\partial\theta$ bulunur.
3. Eğri $\gamma(t) = (2t, 0, t^2 - 1)/(t^2 + 1)$ olur ve $\gamma(0) = (0, 0, -1)$, yani güney kutbudur. $0$ noktasındaki türevi $(2, 0, 0)$ eder.
:::

::: answer chk:tgt-tangent-bundle
1. $\tau(x, y) = (r, \theta)$, Kartezyen haritadan kutupsal haritaya geçiş dönüşümü olsun. $(x, y) = (2, 0)$ noktasında $D\tau = \begin{pmatrix} x/r & y/r \\ -y/r^2 & x/r^2 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1/2 \end{pmatrix}$ olur. Dolayısıyla @eq:tgt-bundle-transition, $(2, 0, v^1, v^2)$ noktasını $(2, 0, v^1, v^2/2)$ noktasına gönderir.
2. Evet. $M$'nin bir haritasında ve $TM$'nin buna karşılık gelen doğal haritasında sıfır kesitinin yerel temsilcisi $\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$ olur ve bu pürüzsüzdür.
3. $TM$'nin boyutu $2n$'dir, dolayısıyla $T(TM)$'nin boyutu $4n$ olur.
:::

::: answer chk:tgt-inverse
1. Jacobi determinantı $e^{2x} > 0$ olur, dolayısıyla @thm:tgt-inverse-function gereğince $F$, $\mathbb{R}^2$'nin her noktasında yerel difeomorfizmadır. $F(x, y + 2\pi) = F(x, y)$ olduğundan $F$ birebir değildir. Bu yüzden görüntüsü olan $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ üzerine bir difeomorfizma değildir.
2. Kaynakta bir açı haritasında ve hedefte uygun bir açı haritasında dönüşüm $\theta \mapsto 2\theta$ olur ve türevi $2 \ne 0$ eder. Dolayısıyla yerel difeomorfizmadır. Her $e^{i\alpha}$ noktasının $e^{i\alpha/2}$ ve $-e^{i\alpha/2}$ olmak üzere iki ters görüntüsü vardır.
3. Bir homeomorfizmanın hiçbir noktada türevi olmayabilir, dolayısıyla zincir kuralı onun hakkında bir şey söylemez. Homeomorfizmalar için ilgili önerme Brouwer'in boyut değişmezliğidir [@brouwer1911b] ve ispatı cebirsel topoloji gerektirir.
:::

::: answer chk:tgt-cotangent
1. $df = 2xy \, dx + x^2 \, dy$ olur, dolayısıyla $df_{(1, 2)} = 4 \, dx + dy$ bulunur. $\mathbf{v} = (1, -1)$ üzerinde $4 - 1 = 3$ verir.
2. $x = r\cos\theta$ ve @eq:tgt-covector-change ile $dx = \cos\theta \, dr - r\sin\theta \, d\theta$ olur.
3. $SO(3)$'ün boyutu $3$'tür, dolayısıyla $T^*_pSO(3)$'ün boyutu $3$ olur. $T^*S^2$'nin boyutu $4$'tür, dolayısıyla kotanjant uzaylarının her birinin boyutu $4$ olur.
:::

::: answer chk:tgt-link-g3
1. $(1, 0, 0)$ noktasında $u = v = 0$ olur. Kısmi türevler $\mathbf{x}_u = (-\sin u\cos v, \cos u\cos v, 0) = (0, 1, 0)$ ve $\mathbf{x}_v = (-\cos u\sin v, -\sin u\sin v, \cos v) = (0, 0, 1)$ olur. Bunlar $d\iota(\partial/\partial u)$ ve $d\iota(\partial/\partial v)$ vektörleridir.
2. Dönme, $(x, y, z) \mapsto (-y, x, z)$ doğrusal dönüşümüdür. Dolayısıyla $\mathbf{p}$ noktasındaki diferansiyeli, $\mathbf{p}^\perp$ düzleminde, yani $yz$-düzleminde aynı doğrusal dönüşümdür. Bu düzlemi $(0, 1, 0)$ noktasındaki teğet düzlem olan $xz$-düzlemi üzerine gönderir ve $\mathbf{e}_2 \mapsto -\mathbf{e}_1$, $\mathbf{e}_3 \mapsto \mathbf{e}_3$ olur.
:::

## Alıştırmalar

::: solution exr:tgt-height-south
$\varphi_S$ haritasında $s = \lVert \mathbf{u} \rVert^2$ olmak üzere $\hat{h}(\mathbf{u}) = (1 - s)/(1 + s)$ olur. Dolayısıyla şu eşitlik vardır:
$$ \frac{\partial \hat{h}}{\partial u^i} = \frac{-2u^i (1 + s) - 2u^i (1 - s)}{(1 + s)^2} = -\frac{4u^i}{(1 + s)^2} . $$
@eq:tgt-differential-coordinates gereğince $dh_p$'nin matrisi $-4(u^1, u^2)/(1 + s)^2$ satırıdır. Bu yalnızca $\mathbf{u} = \mathbf{0}$ noktasında, yani kuzey kutbunda sıfırdır. $u^1$ ekseni üzerinde $\lvert dh_p(\partial/\partial u^1|_p) \rvert = 4\lvert u \rvert/(1 + u^2)^2$ olur. $u/(1 + u^2)^2$ ifadesinin türevi $(1 - 3u^2)/(1 + u^2)^3$ olduğundan en büyük değer $u = \pm 1/\sqrt{3}$ noktalarında alınır. Değer $3\sqrt{3}/4$ olur ve enlemi $\pi/6$ olan $(\pm\sqrt{3}/2, 0, 1/2)$ noktalarında elde edilir.
:::

::: solution exr:tgt-spherical
@eq:tgt-change-basis gereğince koordinat vektörleri, $(\rho, \theta, \phi) \mapsto (x, y, z)$ dönüşümünün Jacobi matrisinin sütunlarıdır:
$$ \frac{\partial}{\partial\rho} = \cos\phi\cos\theta \, \frac{\partial}{\partial x} + \cos\phi\sin\theta \, \frac{\partial}{\partial y} + \sin\phi \, \frac{\partial}{\partial z} , \qquad \frac{\partial}{\partial\theta} = -\rho\cos\phi\sin\theta \, \frac{\partial}{\partial x} + \rho\cos\phi\cos\theta \, \frac{\partial}{\partial y} , $$
$$ \frac{\partial}{\partial\phi} = -\rho\sin\phi\cos\theta \, \frac{\partial}{\partial x} - \rho\sin\phi\sin\theta \, \frac{\partial}{\partial y} + \rho\cos\phi \, \frac{\partial}{\partial z} . $$
Bileşenleri $\mathbb{R}^3$ vektörleri olarak alırsak iç çarpımlar şöyledir: $-\rho\cos^2\phi \sin\theta\cos\theta + \rho\cos^2\phi\sin\theta\cos\theta = 0$, sonra $-\rho\sin\phi\cos\phi(\cos^2\theta + \sin^2\theta) + \rho\sin\phi\cos\phi = 0$ ve $\rho^2\cos\phi\sin\phi(\sin\theta\cos\theta - \sin\theta\cos\theta) = 0$. Uzunlukların kareleri $1$, $\rho^2\cos^2\phi$ ve $\rho^2$ olur.
:::

::: solution exr:tgt-powers
$k = 1$ için formül $v(f) = v(f)$ olur. $k - 1$ için doğruysa @eq:tgt-leibniz şunu verir:
$$ v(f^k) = v(f \cdot f^{k-1}) = f(p) \, (k - 1) f(p)^{k-2} v(f) + f(p)^{k-1} v(f) = k f(p)^{k-1} v(f) . $$
$f(p) \ne 0$ ise $p$'yi içeren bir $U$ açık kümesinde $f \ne 0$ olur ve $1/f$, $U$ üzerinde pürüzsüzdür. @prop:tgt-local ve @prop:tgt-open-subset gereğince $v$, $U$ üzerindeki pürüzsüz fonksiyonlara etki eder. $U$ üzerinde $f \cdot (1/f) = 1$ eşitliğinden ve @prop:tgt-constants ile $0 = f(p) \, v(1/f) + v(f)/f(p)$ olur. Dolayısıyla $v(1/f) = -v(f)/f(p)^2$ bulunur.
:::

::: solution exr:tgt-equator
Ekvatorda $z = 0$ olur, dolayısıyla $\varphi_N(\gamma(t)) = (\cos t, \sin t)/(1 - 0) = (\cos t, \sin t)$ bulunur. Türevi şunu verir:
$$ \gamma'(t) = -\sin t \, \frac{\partial}{\partial u^1}\Big|_{\gamma(t)} + \cos t \, \frac{\partial}{\partial u^2}\Big|_{\gamma(t)} . $$
Ters harita $\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$ olur. $s = 1$ olan bir noktada kısmi türevleri, satırları $(1 - (u^1)^2, \, -u^1 u^2)$, $(-u^1 u^2, \, 1 - (u^2)^2)$ ve $(u^1, u^2)$ olan matrisi verir. Dolayısıyla $d\iota(\mathbf{w}) = \big( \mathbf{w} - (\mathbf{u} \cdot \mathbf{w})\mathbf{u}, \, \mathbf{u} \cdot \mathbf{w} \big)$ olur. $\mathbf{u} = (\cos t, \sin t)$ ve $\mathbf{w} = (-\sin t, \cos t)$ için $\mathbf{u} \cdot \mathbf{w} = 0$ ve $d\iota\big( \gamma'(t) \big) = (-\sin t, \cos t, 0)$ bulunur. Bu, @prop:tgt-level-set önermesinin söylediği gibi $\iota \circ \gamma$ eğrisinin türevidir.
:::

::: solution exr:tgt-antipodal
$a$ dönüşümü $\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$ noktasını $(-2\mathbf{u}, 1 - s)/(s + 1)$ noktasına gönderir. Bu noktada $1 + z = 2/(1 + s)$ olur ve $\varphi_S(x, y, z) = (x, y)/(1 + z)$ eder. Dolayısıyla $\varphi_S \circ a \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$ bulunur. $da_p$'nin bu haritalardaki matrisi $-I$ olur ve determinantı $1$ eder. $a$ dönüşümü, $\mathbb{R}^3$'ün doğrusal $-I$ dönüşümünün kısıtlamasıdır. Dolayısıyla $da_{\mathbf{p}}$, $\mathbf{p}^\perp$ üzerinden $(-\mathbf{p})^\perp = \mathbf{p}^\perp$ üzerine giden $\mathbf{v} \mapsto -\mathbf{v}$ dönüşümüdür. Bölüm 9, $a$'nın $S^2$'nin yönlendirmesini ters çevirdiğini gösterir. Buradaki $1$ determinantı, zıt yönlendirmeli iki haritadan gelir.
:::

::: solution exr:tgt-odd-powers
$F = \psi_l^{-1} \circ \psi_k \colon \mathbb{R}_k \to \mathbb{R}_l$ olsun; bu, derecesi tek sayı olan gerçek kök ile $t \mapsto (t^k)^{1/l}$ dönüşümüdür. $\psi_k$ ve $\psi_l$ haritalarındaki yerel temsilcisi $\psi_l \circ F \circ \psi_k^{-1} = \mathrm{id}$ olur ve $F^{-1}$'inki de birim dönüşümdür. Dolayısıyla $F$ bir difeomorfizmadır. $\mathbb{R}_k \to \mathbb{R}_l$ birim dönüşümünün yerel temsilcisi $s \mapsto (s^{1/k})^l = s^{l/k}$ olur. $k$, $l$'yi bölüyorsa bu, $m = l/k$ olmak üzere $s^m$ kuvvetidir ve pürüzsüzdür. $l$, $k$'yi bölüyorsa ve $l < k$ ise $m = k/l > 1$ bir tek sayı olmak üzere $s^{1/m}$ olur ve $0$ noktasında türevi yoktur. Dolayısıyla ikinci durumda birim dönüşüm yalnızca $k = l$ iken pürüzsüzdür.
:::

::: solution exr:tgt-rp1
$(-\pi/2, \pi/2)$ üzerinde açı haritası, $x > 0$ olan noktalar üzerine $\theta \mapsto (\cos\theta, \sin\theta)$ dönüşümünün tersidir. Bu durumda $\pi(\cos\theta, \sin\theta) = [\cos\theta : \sin\theta]$ noktasının afin koordinatı $\sin\theta/\cos\theta = \tan\theta$ olur. Türevi $\sec^2\theta \ge 1$ olduğundan $\pi$, $x > 0$ olan her noktada yerel difeomorfizmadır. $(\pi/2, 3\pi/2)$ üzerinde, $x < 0$ olan noktalar için temsilci yine $\tan$ olur. $(0, \pm 1)$ noktalarında $(0, \pi)$ ya da $(\pi, 2\pi)$ üzerindeki açı haritasını ve $[x : y] \mapsto x/y$ haritasını kullanın. Temsilci $\cot$ olur ve türevi $-\csc^2\theta \ne 0$ eder. @exr:smf-rp1 gereğince Bölüm 1'deki $Q$ dönüşümü $[\cos\theta : \sin\theta]$ noktasını $(\cos 2\theta, \sin 2\theta)$ noktasına gönderir. Dolayısıyla $Q \circ \pi$, karmaşık gösterimde $S^1$'in $z \mapsto z^2$ dönüşümüdür.
:::

::: solution exr:tgt-circle-bundle
1. $\mathbf{p} = (\cos\theta, \sin\theta)$ için bir $\mathbf{v}$ vektörü, ancak ve ancak $\mathbf{v} = t(-\sin\theta, \cos\theta)$ ise $\mathbf{p}$'ye ortogonaldir ve bu durumda $t = -p^2 v^1 + p^1 v^2$ olur. Dolayısıyla $\chi$, $\theta(W) \times \mathbb{R}$ üzerine bir birebir örten dönüşümdür ve tersi $(\theta, t) \mapsto \big( (\cos\theta, \sin\theta), \, t(-\sin\theta, \cos\theta) \big)$ olur. Bu ters, $\mathbb{R}^4$'e giden pürüzsüz bir dönüşümdür. Bir açı fonksiyonu, $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ içinde $W$ üzerindeki açık koni üzerinde pürüzsüzdür, dolayısıyla $\chi$, $\mathbb{R}^4$'ün bir açık kümesindeki pürüzsüz bir dönüşümün kısıtlamasıdır. Böylece her $\chi$ bir homeomorfizmadır, haritalar $E$'yi örter ve $E$, $\mathbb{R}^4$'ün bir alt kümesi olarak Hausdorff ve ikinci sayılabilirdir. @lem:smf-ambient-charts gereğince bu haritalardan herhangi ikisi pürüzsüz uyumludur.
2. Açı haritasının doğal haritasında $TS^1$'in bir noktası $(\theta, a)$ olur; bu, $a \, \partial/\partial\theta$ vektörüdür. Birinci dönüşüm altındaki görüntüsü $\big( \mathbf{p}, a(-\sin\theta, \cos\theta) \big)$ olur ve $\chi$ haritası bu noktaya $(\theta, a)$ değerini verir. Dolayısıyla yerel temsilci birim dönüşümdür ve dönüşüm bir difeomorfizmadır. İkinci dönüşümün açı haritasında ve $\chi$ içindeki temsilcisi $(\theta, t) \mapsto (\theta, t)$ olur, dolayısıyla o da bir difeomorfizmadır.
:::

::: solution exr:tgt-column-e1
Küçük $\mathbf{w}$ için @ex:tgt-column-differential örneğindeki gibi $c^{-1}(\mathbf{w}) = I - 2\hat{\mathbf{w}} + O(\lVert \mathbf{w} \rVert^2)$ olur. $\hat{\mathbf{w}}\mathbf{e}_1 = \mathbf{w} \times \mathbf{e}_1 = (0, w^3, -w^2)$ olduğundan yerel temsilci şudur:
$$ \mathbf{w} \mapsto (y, z) = (-2w^3, \, 2w^2) + O(\lVert \mathbf{w} \rVert^2) . $$
Dolayısıyla $dG_I$'nın matrisi $\begin{pmatrix} 0 & 0 & -2 \\ 0 & 2 & 0 \end{pmatrix}$ olur. Rankı $2$'dir ve çekirdeği $\partial/\partial w^1|_I$ tarafından gerilir. Bunlar, $\mathbf{e}_1$'i sabit bırakan, $x$ ekseni etrafındaki dönmelerin $I$ noktasındaki hız vektörleridir.
:::

::: solution exr:tgt-integral
Analizin temel teoremi gereğince $L(f) = f(1) - f(0)$ olur, dolayısıyla $L$ doğrusaldır. $L$'nin $p$ noktasında bir türetme olduğunu varsayın. $f = g = x$ ile @eq:tgt-leibniz, $L(x^2) = 1 = 2p \cdot L(x) = 2p$ verir, dolayısıyla $p = 1/2$ olur. $f = x$ ve $g = x^2$ ile $L(x^3) = 1 = p \cdot L(x^2) + p^2 L(x) = 1/2 + 1/4$ elde edilir ve bu bir çelişkidir.

Şimdi $v$, $p \ne q$ olmak üzere hem $p$ hem $q$ noktasında bir türetme olsun. Her $f$ için $g = f$ ile Leibniz kuralları $2f(p) v(f) = v(f^2) = 2f(q) v(f)$ verir. Dolayısıyla $f(p) \ne f(q)$ iken $v(f) = 0$ olur. Özellikle $v(x) = 0$ bulunur. $f(p) = f(q)$ ise $f + x$, $p$ ve $q$ noktalarında farklı değerler alır, dolayısıyla $v(f) = v(f + x) - v(x) = 0$ olur.
:::

::: solution exr:tgt-dtheta
$\mathbf{p} = (\cos\theta, \sin\theta)$ noktasında $\omega_{\mathbf{p}}(\mathbf{v}) = -p^2 v^1 + p^1 v^2$, $\mathbb{R}^2$ üzerinde bir doğrusal formdur. $\omega_{\mathbf{p}} \circ d\iota_p$ dönüşümü $T_pS^1$ üzerinde bir doğrusal formdur; alıştırmadaki kovektör budur. @ex:tgt-circle-bundle gereğince $d\iota(\partial_\theta|_p) = (-\sin\theta, \cos\theta)$ olur, dolayısıyla $\omega_p(\partial_\theta|_p) = \sin^2\theta + \cos^2\theta = 1$ bulunur. Bir $\theta$ açı haritası için $d\theta_p(\partial_\theta|_p) = 1$ de sağlanır ve $T^*_pS^1$'in boyutu $1$'dir. Dolayısıyla $p$ noktasındaki her açı haritası için $\omega_p = d\theta_p$ olur. Bir açı haritasının doğal haritasında $S^1 \times \mathbb{R} \to T^*S^1$, $(p, t) \mapsto (p, t\omega_p)$ dönüşümünün temsilcisi $(\theta, t) \mapsto (\theta, t)$ olur. Dolayısıyla bu bir difeomorfizmadır. $\omega$ kovektör alanı $S^1$'in tamamında tanımlıdır, ama hiçbir $\theta$ fonksiyonu tamamında tanımlı değildir; Bölüm 10 bunu kesinleştirir.
:::

::: solution exr:tgt-hadamard-star
1. $\mathbf{x} \in U$ için $\mathbf{a} + t(\mathbf{x} - \mathbf{a})$, $0 \le t \le 1$, doğru parçası $U$ içinde yer alır. Şunu tanımlayın:
$$ g_i(\mathbf{x}) = \int_0^1 \frac{\partial f}{\partial x^i}\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt . $$
İntegrand $(t, \mathbf{x})$ bakımından pürüzsüzdür, dolayısıyla @lem:tech-differentiate-under gereğince $g_i$ pürüzsüzdür ve $g_i(\mathbf{a}) = \partial f/\partial x^i(\mathbf{a})$ olur. Analizin temel teoremi ve zincir kuralı ile $f(\mathbf{x}) - f(\mathbf{a}) = \int_0^1 \frac{d}{dt} f\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt = \sum_i (x^i - a^i) g_i(\mathbf{x})$ bulunur.
2. $n = 1$ ve $x \ne a$ için $g(x) = (f(x) - f(a))/(x - a)$ zorunludur ve $g(a)$ süreklilikle belirlenir. $f(x, y) = xy$ için hem $(g_1, g_2) = (y, 0)$ hem $(g_1, g_2) = (0, x)$ işe yarar. 1. maddedeki integral üçüncü bir ikili verir: $(y/2, x/2)$.
3. $x\lvert x \rvert = x g(x)$ ise $x \ne 0$ için $g(x) = \lvert x \rvert$ olur ve süreklilik $g(0) = 0$ verir. Dolayısıyla $g = \lvert x \rvert$ olur ve bunun $0$ noktasında türevi yoktur. $f$ fonksiyonu $C^1$'dir ama $C^2$ değildir, bu yüzden lemma uygulanmaz.
:::

::: solution exr:tgt-curve-classes
1. $\psi$, $p$ noktasında ikinci bir harita ve $\tau = \psi \circ \varphi^{-1}$, $\varphi(p)$ yakınında olsun. $\mathbb{R}^n$'de zincir kuralı gereğince $(\psi \circ \gamma)'(0) = D\tau\big( \varphi(p) \big) (\varphi \circ \gamma)'(0)$ olur ve $\sigma$ için de aynısı geçerlidir. Dolayısıyla $\varphi$ haritasında eşit olan türevler, $\psi$ haritasında da eşittir.
2. @prop:tgt-velocity-derivation gereğince $\gamma'(0)$'ın $\partial/\partial x^i|_p$ tabanındaki bileşenleri $(\varphi \circ \gamma)'(0)$'ın bileşenleridir. Dolayısıyla denk eğrilerin hız vektörü aynıdır ve dönüşüm iyi tanımlıdır. Aynı nedenle birebirdir. $v = \sum_i v^i \, \partial/\partial x^i|_p$ için, küçük $\lvert t \rvert$ değerlerinde $\gamma(t) = \varphi^{-1}\big( \varphi(p) + t\mathbf{v} \big)$ eğrisinin hız vektörü $v$ olur. Dolayısıyla dönüşüm örtendir.
3. $\varphi$ haritasında toplam, küçük $\lvert t \rvert$ için $t \mapsto \varphi^{-1}\big( \varphi(\gamma(t)) + \varphi(\sigma(t)) - \varphi(p) \big)$ eğrisinin sınıfıdır. Haritadaki türevi iki türevin toplamıdır.
:::

::: solution exr:tgt-product
$(U, \varphi)$ ve $(V, \psi)$, $p$ ve $q$ noktalarında haritalar olsun. O zaman $\varphi \times \psi$, $(x^1, \dots, x^m, y^1, \dots, y^n)$ koordinatlarıyla $(p, q)$ noktasında bir haritadır. Bu haritalarda $\pi_1$ ve $\pi_2$'nin temsilcileri $(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{x}$ ve $(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{y}$ olur. Jacobi matrisleri $(I_m \ 0)$ ve $(0 \ I_n)$ olur. Dolayısıyla alıştırmadaki dönüşümün koordinat vektörleri tabanlarındaki matrisi $I_{m+n}$ birim matrisidir ve dönüşüm bir izomorfizmadır.

Simit için $T_{(p, q)}(S^1 \times S^1) \cong T_pS^1 \oplus T_qS^1$ olur ve iki açının $\partial_\theta|_p$, $\partial_\phi|_q$ tabanı vardır. Aynı harita hesabı, $T(M \times N) \to TM \times TN$, $v \mapsto (d\pi_1(v), d\pi_2(v))$ dönüşümünün doğal haritalardaki temsilcisinin $(\mathbf{x}, \mathbf{y}, \mathbf{v}, \mathbf{w}) \mapsto (\mathbf{x}, \mathbf{v}, \mathbf{y}, \mathbf{w})$ olduğunu gösterir. Dolayısıyla bu bir difeomorfizmadır. @ex:tgt-circle-bundle ile $T(S^1 \times S^1) \cong (S^1 \times \mathbb{R}) \times (S^1 \times \mathbb{R}) \cong S^1 \times S^1 \times \mathbb{R}^2$ bulunur.
:::

::: solution exr:tgt-boundary-diffeo
$p \in \operatorname{Int} M$ olsun ve $\varphi$, $p$'nin bir komşuluğunu $\{ x^m > 0 \}$ içine gönderen bir harita olsun. $F(p) \in \partial N$ olduğunu ve $\psi(F(p)) \in \partial\mathbb{H}^n$ olacak şekilde bir $\psi$ haritası bulunduğunu varsayın. $\tau = \psi \circ F \circ \varphi^{-1}$, $\varphi(p)$ yakınında, $\sigma = \varphi \circ F^{-1} \circ \psi^{-1}$ ise $\psi(F(p))$ yakınında tanımlı olsun. İkisi de pürüzsüzdür ve $\sigma$, $\mathbb{R}^n$'nin bir açık kümesinde pürüzsüz bir $\tilde{\sigma}$ dönüşümüne genişler. $\tilde{\sigma} \circ \tau = \mathrm{id}$ ve $\tau \circ \sigma = \mathrm{id}$ eşitliklerinden zincir kuralı, iki noktada $D\tilde{\sigma} \, D\tau = I_m$ ve $D\tau \, D\tilde{\sigma} = I_n$ verir. Dolayısıyla $m = n$ olur ve $D\tau(\varphi(p))$ tersinirdir. @thm:tgt-invariance teoreminin 2. maddesinin ispatı şimdi kelimesi kelimesine uygulanır. $\tau$ dönüşümü, $\varphi(p)$'nin bir komşuluğunu $\mathbb{R}^n$'nin, $\partial\mathbb{H}^n$'in bir noktasını içeren bir açık kümesi üzerine gönderir, ama değerleri $\mathbb{H}^n$ içindedir.

Dolayısıyla $F(\operatorname{Int} M) \subseteq \operatorname{Int} N$ olur ve $F^{-1}$ için aynı argüman $F^{-1}(\operatorname{Int} N) \subseteq \operatorname{Int} M$ verir. Böylece $F(\operatorname{Int} M) = \operatorname{Int} N$ olur. @thm:tgt-invariance gereğince $\partial M$ ve $\partial N$ tümleyenlerdir, dolayısıyla $F(\partial M) = \partial N$ bulunur. @ex:smf-closed-ball gereğince $\bar B^n$'in sınırı $S^{n-1}$'dir, dolayısıyla $\bar B^n$'in her difeomorfizması $S^{n-1}$'i kendi üzerine gönderir.
:::

::: solution exr:tgt-sphere-bundle
1. @prop:tgt-level-set gereğince $d\iota_p$ birebirdir ve görüntüsü $\mathbf{p}^\perp$ olur. Dolayısıyla $\Phi$, $T_pS^2$ lifini $E$'nin $(\mathbf{p}, \mathbf{v})$ elemanlarının kümesi üzerine birebir gönderir ve $\Phi$ birebir örten bir dönüşümdür.
2. $\varphi_N$'nin $E$'ye taşınan doğal haritasının tersi $(\mathbf{u}, \mathbf{w}) \mapsto \big( \varphi_N^{-1}(\mathbf{u}), \, D\varphi_N^{-1}(\mathbf{u}) \mathbf{w} \big)$ olur ve bu ters, $\mathbb{R}^6$'ya giden pürüzsüz bir dönüşümdür. $\varphi_N$ haritası, $z < 1$ üzerinde pürüzsüz olan $\Phi_N(x, y, z) = (x, y)/(1 - z)$ dönüşümünün kısıtlamasıdır. $\Phi_N \circ \varphi_N^{-1} = \mathrm{id}$ olduğundan $\mathbf{w} = D\Phi_N(\mathbf{p}) \mathbf{v}$ olur. Dolayısıyla taşınan harita, $\{ z < 1 \} \times \mathbb{R}^3$ üzerinde pürüzsüz olan $(\mathbf{p}, \mathbf{v}) \mapsto \big( \Phi_N(\mathbf{p}), D\Phi_N(\mathbf{p})\mathbf{v} \big)$ dönüşümünün kısıtlamasıdır. $\varphi_S$ haritası için $z$ yerine $-z$ yazılır.
3. Geçiş dönüşümü, @eq:smf-inversion gereğince $s = \lVert \mathbf{u} \rVert^2$ olmak üzere $\tau(\mathbf{u}) = \mathbf{u}/s$ olur. Kısmi türevleri $\partial(u^i/s)/\partial u^j = \delta_{ij}/s - 2u^i u^j/s^2$ olur. Dolayısıyla @eq:tgt-bundle-transition şöyle yazılır:
$$ (\mathbf{u}, \mathbf{v}) \mapsto \Big( \frac{\mathbf{u}}{s}, \ \frac{1}{s}\Big( \mathbf{v} - \frac{2(\mathbf{u} \cdot \mathbf{v})}{s} \mathbf{u} \Big) \Big) , \qquad \mathbf{u} \ne \mathbf{0} . $$
Vektör kısmı, $\mathbf{v}$'nin $\mathbf{u}$'ya ortogonal doğruya göre yansımasının $1/s$ ile ölçeklenmiş hâlidir.
:::

::: solution exr:tgt-milnor
Milnor, $SO(4)$ grubuyla $S^4$ üzerindeki $3$-küre demetlerini alır; bunlar $(h, j)$ tam sayı ikilileriyle sınıflandırılır. $h + j = 1$ için $k = h - j$ olmak üzere $M_k$ toplam uzayı, ikisi de dejenere olmayan tam iki kritik noktası olan pürüzsüz bir fonksiyon taşır. Reeb'in bir teoremi gereğince $M_k$ o zaman $S^7$'ye homeomorftur. Bu türden her kapalı pürüzsüz $7$-manifold $M$, pürüzsüz bir $8$-manifold $W$'nin sınırıdır. Değişmez, $p_1$ birinci Pontryagin sınıfı ve $\sigma$ imza olmak üzere $\lambda(M) \equiv 2p_1^2[W] - \sigma(W) \pmod 7$ ifadesidir. Hirzebruch'un imza teoremi $\lambda$'nın $W$'ye bağlı olmadığını gösterir ve $\lambda(S^7) = 0$ olur. $M_k$ için $\lambda(M_k) \equiv k^2 - 1 \pmod 7$ bulunur. Dolayısıyla örneğin $M_3$, $S^7$'ye homeomorftur ama difeomorf değildir.
:::

::: solution exr:tgt-kervaire
Kervaire kapalı $10$ boyutlu bir manifold kurar. $S^5$'in teğet demetinin disk demetinin iki kopyasını plumbing ile birleştirir; bu, sınırı bir homotopi $9$-küresi olan pürüzsüz bir manifold verir. Sonra sınır üzerine bir koni koyarak onu kapatır. Sonucun kombinatoryal bir üçgenlemesi vardır ama pürüzsüz bir yapısı yoktur; üstelik hiçbir pürüzsüz manifolda homotopi denk bile değildir. Değişmez, her kapalı $4$-bağlantılı $10$-manifold için $H^5(M; \mathbb{Z}/2)$ üzerindeki bir kuadratik formdan tanımlanan $\Phi(M) \in \mathbb{Z}/2$ değeridir. Onun manifoldunda $\Phi = 1$ olur. Pürüzsüzlük gerektiren adım, bu türden her pürüzsüz manifold için $\Phi(M) = 0$ olduğunun ispatıdır. Bu ispat $M$'nin teğet demetini ve onun karakteristik sınıflarını kullanır; oysa bir topolojik manifoldun bu anlamda bir teğet demeti olmayabilir.
:::

::: solution exr:tgt-compute
1. $c = 2/(s - 1)$ ve $\partial s/\partial u^j = 2u^j$ ile şu eşitlik vardır:
$$ \frac{\partial}{\partial u^j} \frac{2u^i}{s - 1} = \frac{2\delta_{ij}}{s - 1} - \frac{4u^i u^j}{(s - 1)^2} , $$
ve bu, verilen matristir. $2 \times 2$ bir matris için $\det(I - a\mathbf{u}\mathbf{u}^{\mathsf T}) = 1 - as$ olduğundan determinant $\frac{4}{(s - 1)^2}\big( 1 - \frac{2s}{s - 1} \big) = -\frac{4(s + 1)}{(s - 1)^3}$ eder ve bu, @eq:tgt-double-cover-det eşitliğidir.
2. `TestQuotient` testi, ikisini $[-3, 3]^2$ içinde $1000$ rastgele noktada karşılaştırır; elemanlar için bağıl tolerans $10^{-5}$, determinant için $10^{-4}$ alınır. $\mathbf{u} = (2, 0)$ noktasında $s = 4$ olur ve determinant $-20/27 \approx -0.740741$ eder. $\mathbf{u} = (0.5, 0)$ noktasında $s = 1/4$ olur ve $320/27 \approx 11.851852$ eder. Zıt işaretler iki yarım küreden gelir: $s > 1$ üst yarım küre, $s < 1$ alt yarım küredir.
3. $\mathbf{u} = (2, 0)$ noktasında matris $\frac{2}{3}\begin{pmatrix} 1 - 8/3 & 0 \\ 0 & 1 \end{pmatrix}$ olur, dolayısıyla $d\pi(\partial/\partial u^1)$, $\varphi_3$ haritasının ilk koordinat vektörünün $-10/9$ katıdır. Test bunu `Pushforward` ile kontrol eder. Dönüşüm, $(2, 0)$ noktasını ve $\mathbf{e}_1$ vektörünü sabit bırakan $u^2 \mapsto -u^2$ yansımasıyla değişmelidir. Dolayısıyla $\mathbf{e}_1$'in görüntüsü de yansıma altında sabittir ve ikinci bileşeni $0$ olur.
:::

::: solution exr:tgt-lean
Mathlib'deki `mfderiv_id` lemması, birim dönüşümün her noktadaki diferansiyelinin birim dönüşüm olduğunu söyler.

```lean
open Manifold in
example : mfderiv 𝓘(ℝ, ℝ) 𝓘(ℝ, ℝ) (id : ℝ → ℝ) 0 = ContinuousLinearMap.id ℝ ℝ :=
  mfderiv_id
```

Bu, @thm:tgt-chain-rule için $F = \mathrm{id}$ durumudur. Mathlib'de $\mathbb{R}$'nin $0$ noktasındaki teğet uzayı $\mathbb{R}$'nin kendisidir, dolayısıyla iki tarafın tipi aynıdır.
:::
