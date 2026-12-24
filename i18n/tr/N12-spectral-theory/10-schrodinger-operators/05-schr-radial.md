---
title: "Radyal indirgeme"
source: content/N12-spectral-theory/10-schrodinger-operators/05-schr-radial.md
source_hash: "01599bff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$'te bir $V(x) = v(|x|)$ potansiyeli dönmelerle değişmez, $-\Delta + V$ de öyle. $L^2(\mathbb{R}^3)$'ün, dönmelerin koruduğu her parçasında $-\Delta + V$, yarı doğru üzerinde bir operatöre dönüşür. $r = |x|$ ve $\omega \in S^2$ ile $x = r\omega$ yazalım ve $\sigma$, kutupsal koordinatların (@thm:cvar-polar) yüzey ölçüsü olsun, dolayısıyla $\int_{\mathbb{R}^3} f \, dx = \int_0^\infty \int_{S^2} f(r\omega) \, d\sigma(\omega) \, r^2 \, dr$'dir.

$P_\ell$, $x_1, x_2, x_3$'ün $\ell$. dereceden homojen, karmaşık katsayılı polinomlarının uzayı olsun, $P_{-1} = P_{-2} = 0$ olsun ve $h_\ell = \{ p \in P_\ell : \Delta p = 0 \}$ olsun. $\ell$ dereceli küresel harmoniklerin $\mathcal{H}_\ell$ uzayı, $p \in h_\ell$ olmak üzere $Y = p|_{S^2}$ kısıtlamalarından oluşur; o zaman $p(x) = r^\ell Y(\omega)$'dır. Tek terimlileri sayınca $\dim P_\ell = \binom{\ell + 2}{2}$'dir. $p \in h_\ell$ ve $g \in C^2(0, \infty)$ için Euler'in $x \cdot \nabla p = \ell p$ bağıntısı, $\nabla g(r) = g'(r) x/r$ ve $\Delta g(r) = g'' + 2g'/r$, $\mathbb{R}^3 \setminus \{0\}$ üzerinde şunu verir:
$$ \Delta \big( g(r) p(x) \big) = (\Delta g) p + 2 \nabla g \cdot \nabla p + g \Delta p = \Big( g'' + \frac{2\ell + 2}{r} g' \Big) p . $$ {#eq:schr-product}

::: theorem thm:schr-spherical-harmonics (Küresel harmonikler)
1. $P_\ell = h_\ell \oplus |x|^2 P_{\ell - 2}$ ve $\dim \mathcal{H}_\ell = 2\ell + 1$'dir.
2. $\ell \ne m$ için $\mathcal{H}_\ell$ ve $\mathcal{H}_m$, $L^2(S^2)$'de ortogonaldir.
3. $L^2(S^2)$, $\ell \ge 0$ olmak üzere $\mathcal{H}_\ell$'lerin ortogonal toplamıdır.
:::

::: proof
*Madde 1.* $p \in P_\ell$ için $\bar p(\partial)$, $x_j$ yerine $\partial_j$ ve katsayılar yerine eşlenikleri konarak elde edilen operatör olsun ve $p, q \in P_\ell$ için $[p, q] = \bar p(\partial) q$ olsun; bu bir sayıdır. Tek terimliler için, $|\alpha| = |\beta|$ olduğunda $\partial^\alpha x^\beta = \alpha! \, \delta_{\alpha\beta}$'dır, dolayısıyla $[\cdot, \cdot]$, $P_\ell$ üzerinde bir iç çarpımdır. $p \in P_{\ell - 2}$ ve $q \in P_\ell$ için $[|x|^2 p, q] = \bar p(\partial) \Delta q = [p, \Delta q]$'dur. Demek ki $|x|^2 P_{\ell - 2}$'nin $P_\ell$'deki ortogonal tümleyeni, $\Delta : P_\ell \to P_{\ell - 2}$'nin çekirdeğidir, bu da $h_\ell$'dir. O hâlde $\dim h_\ell = \binom{\ell + 2}{2} - \binom{\ell}{2} = 2\ell + 1$'dir. $p(x) = r^\ell p(\omega)$ olduğundan $S^2$'ye kısıtlama $P_\ell$ üzerinde birebirdir.

*Madde 2.* $p \in h_\ell$, $q \in h_m$ olsun ve $\chi \in C_c^\infty(0, \infty)$ gerçek ve $0$'dan farklı olsun. $f = \chi(r) p$ ve $g = \chi(r) q$ fonksiyonları $C_c^\infty(\mathbb{R}^3 \setminus \{0\})$'dadır ve iki kısmi integrasyon $\int (\Delta f) \bar g \, dx = \int f \Delta \bar g \, dx$ verir. Ayrıca $\bar q \in h_m$'dir. $D_\ell \chi = \chi'' + (2\ell + 2) \chi'/r$ ve $I = \int_{S^2} p \bar q \, d\sigma$ olsun. $p(r\omega) \overline{q(r\omega)} = r^{\ell + m} p(\omega) \overline{q(\omega)}$ olduğundan, @eq:schr-product ve kutupsal koordinatlar gereğince
$$ I \int_0^\infty (D_\ell \chi) \chi \, r^{\ell + m + 2} \, dr = I \int_0^\infty \chi (D_m \chi) \, r^{\ell + m + 2} \, dr . $$
İki integralin farkı, $(\chi^2)'$'nün kısmi integrasyonuyla, şudur:
$$ (2\ell - 2m) \int_0^\infty \chi \chi' r^{\ell + m + 1} \, dr = -(\ell - m)(\ell + m + 1) \int_0^\infty \chi^2 r^{\ell + m} \, dr , $$
ve $\ell \ne m$ için bu $0$ değildir, dolayısıyla $I = 0$'dır.

*Madde 3.* 1. maddeyi tekrar tekrar uygulayınca $P_\ell = h_\ell \oplus |x|^2 h_{\ell - 2} \oplus |x|^4 h_{\ell - 4} \oplus \cdots$ olur. $S^2$ üzerinde $|x| = 1$ olduğundan her polinomun kısıtlaması $\mathcal{H}_\ell$'lerin sonlu bir toplamındadır. Bu kısıtlamalar, $S^2$ üzerindeki sürekli fonksiyonların, sabitleri içeren, noktaları ayıran ve eşlenik alma altında kapalı olan bir cebirini oluşturur. @thm:sw-stone-weierstrass gereğince bu cebir, supremum normu için, dolayısıyla $L^2(S^2)$ normu için de, $C(S^2)$'de yoğundur. Son olarak $C(S^2)$, $L^2(S^2)$'de yoğundur. $g \in L^2(S^2)$ için, $1 < |x| < 2$ için $G(x) = g(x/|x|)$, başka yerlerde $G = 0$ olsun. @prop:ftr-schwartz-dense gereğince, $L^2(\mathbb{R}^3)$'te $F_k \to G$ olan $F_k \in C_c^\infty(\mathbb{R}^3)$'ler vardır ve kutupsal koordinatlar gereğince $\int_1^2 \lVert F_k(r \cdot) - g \rVert_{L^2(S^2)}^2 r^2 \, dr \to 0$'dır. Demek ki bazı $r_k$'ler için sürekli $F_k(r_k \cdot)$ fonksiyonları $g$'ye yakınsar. 2. maddeyle birlikte, $\mathcal{H}_\ell$'ler ortogonaldir ve toplamları yoğundur.
:::

Örneğin $h_1$'i $x_1, x_2, x_3$, $h_2$'yi $x_1 x_2, x_1 x_3, x_2 x_3, x_1^2 - x_2^2, x_1^2 + x_2^2 - 2x_3^2$ gerer (@fig:schr-harmonics). 1. madde @ex:schr-degeneracy-three örneğini de açıklar: @eq:schr-hermite gereğince $\mathbb{R}^3$'teki salınıcının $2N + 3$ için özvektörleri, $p$'nin en yüksek dereceli homojen kısmı $P_N$'yi dolaşmak üzere, $p \, e^{-|x|^2/2}$'lerdir ve $P_N = h_N \oplus |x|^2 h_{N-2} \oplus \cdots$ katlılığı parçalar: $\binom{N+2}{2} = (2N + 1) + (2N - 3) + \cdots$.

::: figure fig:schr-harmonics {fig=n12-schr-harmonics width=0.95}
Birim küre üzerinde gerçek küresel harmonikler: koyu boyalı yerlerde pozitif, açık yerlerde negatif; düğüm çizgileri sıfır oldukları yerlerdir. (a) $0$. derece: sabit. (b) $1$. derece: düğüm çizgisi ekvator olan $x_3$. (c) $2$. derece: iki enlem çemberiyle $x_1^2 + x_2^2 - 2x_3^2$. (d) $2$. derece: kutuplardan geçen iki büyük çemberle $x_1 x_2$.
:::

::: proposition prop:schr-radial-reduction (Radyal indirgeme)
Her $\ell$ için $Y_{\ell m}$, $-\ell \le m \le \ell$, $\mathcal{H}_\ell$'nin bir ortonormal tabanı olsun ve $v : (0, \infty) \to \mathbb{R}$ sürekli olsun, $V(x) = v(|x|)$ ile.

1. $\bigoplus_{\ell, m} L^2(0, \infty)$'daki bir $(u_{\ell m})$ ailesini $\sum_{\ell, m} r^{-1} u_{\ell m}(r) Y_{\ell m}(\omega)$'ya gönderen $W$ dönüşümü üniterdir ve $L^2(\mathbb{R}^3)$ üzerine örtendir. Tersi $\psi$'yi şuna gönderir:
$$ u_{\ell m}(r) = r \int_{S^2} \overline{Y_{\ell m}(\omega)} \, \psi(r\omega) \, d\sigma(\omega) . $$ {#eq:schr-radial-coefficient}
2. $u \in C^2(0, \infty)$ ve $Y \in \mathcal{H}_\ell$ ise $f(x) = r^{-1} u(r) Y(\omega)$, $\mathbb{R}^3 \setminus \{0\}$ üzerinde $C^2$ sınıfındandır ve orada
$$ (-\Delta + V) f = r^{-1} (\tau_\ell u)(r) \, Y(\omega) , \qquad \tau_\ell = -\frac{d^2}{dr^2} + \frac{\ell(\ell + 1)}{r^2} + v(r) . $$ {#eq:schr-radial}

Demek ki yalnızca sonlu sayıda $u_{\ell m} \ne 0$ olan, bunların hepsi $C_c^\infty(0, \infty)$'da olan $W(u_{\ell m})$ fonksiyonları üzerinde $-\Delta + V$, her biri $2\ell + 1$ kez alınan $\tau_\ell$'lerin ortogonal toplamı olarak etki eder.
:::

::: proof
*Madde 1.* Sonlu bir aile için kutupsal koordinatlar ve $Y_{\ell m}$'lerin ortonormalliği $\lVert \sum r^{-1} u_{\ell m} Y_{\ell m} \rVert^2 = \int_0^\infty \int_{S^2} |\sum u_{\ell m}(r) Y_{\ell m}(\omega)|^2 \, d\sigma \, dr = \sum \lVert u_{\ell m} \rVert^2$ verir. Demek ki $W$ bir izometriye genişler. $\psi \in L^2(\mathbb{R}^3)$ olsun. Kutupsal koordinatlar ve Fubini teoremi gereğince hemen her $r$ için $\psi(r \cdot) \in L^2(S^2)$'dir ve @thm:schr-spherical-harmonics teoreminin 3. maddesi gereğince $\psi(r \cdot)$, $L^2(S^2)$'de $\sum_{\ell, m} r^{-1} u_{\ell m}(r) Y_{\ell m}$'dir; burada $u_{\ell m}$, @eq:schr-radial-coefficient içindeki gibidir ve $\int_{S^2} |\psi(r\omega)|^2 \, d\sigma = r^{-2} \sum |u_{\ell m}(r)|^2$'dir. $r^2 \, dr$'ye göre integral almak $\sum \lVert u_{\ell m} \rVert^2 = \lVert \psi \rVert^2$ ve $\psi = W(u_{\ell m})$ verir. Demek ki $W$ örtendir.

*Madde 2.* $p \in h_\ell$ ile $Y(\omega) = r^{-\ell} p(x)$ yazalım, dolayısıyla $0$'dan uzakta $C^2$ olan $g = u \, r^{-\ell - 1}$ ile $f = g(r) p(x)$'tir. $g' = u' r^{-\ell - 1} - (\ell + 1) u r^{-\ell - 2}$ ve $g'' = u'' r^{-\ell - 1} - 2(\ell + 1) u' r^{-\ell - 2} + (\ell + 1)(\ell + 2) u r^{-\ell - 3}$ eşitliklerinden
$$ g'' + \frac{2\ell + 2}{r} g' = u'' r^{-\ell - 1} - \ell(\ell + 1) u \, r^{-\ell - 3} . $$
@eq:schr-product gereğince $\Delta f = r^{-1} \big( u'' - \ell(\ell + 1) u / r^2 \big) Y$'dir ve $V f = r^{-1} v u Y$'yi eklemek @eq:schr-radial eşitliğini verir.
:::

Radyal fonksiyon $u = r f$'dir ve açısal hareketin bedeli $\ell(\ell + 1)/r^2$ merkezkaç terimidir. Hidrojen için $v(r) = -1/r$'dir ve $-1/r + \ell(\ell + 1)/r^2$ etkin potansiyeli, $\ell$ büyüdükçe parçacığı $0$'dan uzağa iter (@fig:schr-radial).

::: figure fig:schr-radial {fig=n12-schr-radial width=0.95}
(a) $\ell = 0, 1, 2$ için $-\frac1r + \frac{\ell(\ell + 1)}{r^2}$ etkin potansiyelleri; $n = 1, 2, 3$ için $-1/(4n^2)$ düzeyleri kesiklidir; $n$ düzeyi, $\ell < n$ olan potansiyellere aittir. $\ell \ge 1$ için minimum, $r = 2\ell(\ell + 1)$'de $-1/(4\ell(\ell + 1))$'dir. (b) $n \le 4$ için $-1/(4n^2)$ düzeyleri, $\ell$'ye göre ayrılmış: $n$ düzeyi $\ell = 0, \ldots, n - 1$ için, her biri $2\ell + 1$ kez, ortaya çıkar.
:::

::: check chk:schr-radial
1. $(x_1 + i x_2)^\ell$'nin $h_\ell$'de olduğunu gösterin.
2. $u(r) = r e^{-r/2}$ ve $v(r) = -1/r$ olsun. $\tau_0 u$'yu hesaplayın ve $\mathbb{R}^3 \setminus \{0\}$ üzerinde $(-\Delta - 1/|x|) e^{-|x|/2} = -\frac14 e^{-|x|/2}$ olduğunu çıkarın.
:::
