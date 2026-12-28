---
title: "Jacobi denklemi"
source: content/G8-riemannian-geometry/05-jacobi-fields/02-jac-equation.md
source_hash: "f74827d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir yüzey boyunca iki türev

$f(s, t)$, düzlemin bir açık kümesinden $M$'ye pürüzsüz bir dönüşüm olsun ve $V(s, t) \in T_{f(s, t)}M$, $s, t$'ye pürüzsüz olarak bağlı olsun. $s \mapsto f(s, t)$ ve $t \mapsto f(s, t)$ eğrileri boyunca kovaryant türevler için $D_s$ ve $D_t$ yazarız. @eq:lcc-symmetry gereğince $D_s \partial_t f = D_t \partial_s f$'dir. İkinci türevlerde sıra önemlidir.

::: lemma lem:jac-commute ($D_s$ ile $D_t$'nin yer değiştirmesi)
$$ D_s D_t V - D_t D_s V = R(\partial_s f, \partial_t f) V . $$ {#eq:jac-commute}
:::

::: proof
$V$, $f^*TM$ demetinin bir kesitidir ve $D_s, D_t$, $f^*\nabla$ koneksiyonunun (@prop:lcc-induced önermesinin 5\. maddesi) $\partial_s, \partial_t$ yönlerindeki türevleridir. $[\partial_s, \partial_t] = 0$ olduğundan sol taraf, $f^*\nabla$'nın $\partial_s, \partial_t$ üzerindeki eğriliğidir. $\omega$, $\nabla$'nın yerel bir çatıdaki koneksiyon formlarının matrisi olsun. O zaman $f^*\nabla$'nın matrisi $f^*\omega$'dır ve @thm:lcc-structure gereğince eğrilik matrisi şudur:
$$ d(f^*\omega) + f^*\omega \wedge f^*\omega = f^*(d\omega + \omega \wedge \omega) = f^*\Omega . $$
Bunun $\partial_s, \partial_t$ üzerindeki değeri $\Omega(\partial_s f, \partial_t f)$'dir; bu, $R(\partial_s f, \partial_t f)$'nin matrisidir.
:::

## Denklem

$\gamma \colon I \to M$ bir jeodezik olsun. $\gamma$ boyunca bir $J$ alanı için $J' = D_t J$ ve $J'' = D_t D_t J$ yazın. Şöyle olsun:
$$ R_\gamma X = R(X, \gamma') \gamma' . $$ {#eq:jac-r-gamma}
Her $t$'de bu, $T_{\gamma(t)}M$'nin $R_\gamma \gamma' = 0$ olan bir doğrusal dönüşümüdür. Simetriktir: @prop:rcur-symmetries önermesinin 3\. ve 1\. maddeleri gereğince
$$ \langle R_\gamma X, Y \rangle = R(X, \gamma', \gamma', Y) = R(\gamma', Y, X, \gamma') = R(Y, \gamma', \gamma', X) = \langle X, R_\gamma Y \rangle . $$ {#eq:jac-symmetric}

::: definition def:jac-field (Jacobi alanı)
$\gamma$ jeodeziği boyunca bir **Jacobi alanı** (Jacobi field), $\gamma$ boyunca şu eşitliği sağlayan pürüzsüz bir $J$ vektör alanıdır:
$$ J'' + R(J, \gamma') \gamma' = 0 . $$ {#eq:jac-equation}
Bu denkleme **Riemann jeodeziği boyunca Jacobi denklemi** (Jacobi equation along a Riemannian geodesic) denir.
:::

*İşaret.* $M$'nin eğriliği sabit ve $k$ olsun, $|\gamma'| = 1$ ve $J \perp \gamma'$ olsun. @eq:rcur-constant gereğince $R(J, \gamma')\gamma' = k \big( \langle \gamma', \gamma' \rangle J - \langle J, \gamma' \rangle \gamma' \big) = kJ$'dir. Denklem $J'' = -kJ$'dir ve birim küre üzerinde çözümleri, @eq:jac-surface içindeki gibi, $\sin$ ve $\cos$'tur.

::: theorem thm:jac-equation (Varyasyon alanları Jacobi alanlarıdır)
$\gamma \colon [a, b] \to M$ bir jeodezik olsun.

1. $f \colon (-\delta, \delta) \times [a, b] \to M$ pürüzsüz ve $f(0, t) = \gamma(t)$ olsun ve her $t \mapsto f(s, t)$ eğrisi bir jeodezik olsun. O zaman $J(t) = \partial_s f(0, t)$ bir Jacobi alanıdır.
2. $u, w \in T_{\gamma(a)}M$ için $J(a) = u$ ve $J'(a) = w$ olan tek bir Jacobi alanı vardır. $\gamma$ boyunca Jacobi alanları, boyutu $2n$ olan bir vektör uzayı oluşturur.
3. $\gamma$ boyunca her Jacobi alanı, 1\. maddedeki gibi bir ailenin $\partial_s f(0, \cdot)$ alanıdır.
:::

::: proof
1\. Türevlerin yerini, önce @eq:lcc-symmetry ile, sonra $V = \partial_t f$ için @eq:jac-commute ile değiştiririz:
$$ D_t D_t \partial_s f = D_t D_s \partial_t f = D_s D_t \partial_t f - R(\partial_s f, \partial_t f) \partial_t f . $$
$t$'ye göre eğriler jeodeziktir, dolayısıyla $D_t \partial_t f = 0$'dır. $s = 0$'da denklem $J'' = -R(J, \gamma')\gamma'$'dür.

2\. $E_1, \dots, E_n$, $\gamma$ boyunca, $a$'da ve dolayısıyla her $t$'de ortonormal olan paralel alanlar olsun. $J = J^i E_i$ yazın. O zaman $J'' = (J^i)'' E_i$'dir ve @eq:jac-equation, $[a, b]$ üzerinde pürüzsüz katsayılı şu doğrusal sistemdir:
$$ (J^i)'' + r_{ij}(t) J^j = 0 , \qquad r_{ij} = \langle R_\gamma E_j, E_i \rangle , $$ {#eq:jac-system}
$(J^i, (J^i)')$ için birinci mertebeden bir sistem olarak doğrusaldır, dolayısıyla $[a, b]$'nin tamamı üzerinde tek bir sabitle Lipschitz'dir. @thm:cmap-picard-lindelof gereğince her başlangıç değerleri ikilisi için $[a, b]$ üzerinde tek bir çözüm vardır. Çözümlerin toplamları ve katları çözümdür. Dolayısıyla $J \mapsto (J(a), J'(a))$, $T_{\gamma(a)}M \times T_{\gamma(a)}M$ üzerine bir doğrusal izomorfizmadır.

3\. $J$ bir Jacobi alanı olsun ve $\sigma(s)$, $\sigma(0) = \gamma(a)$ ve $\sigma'(0) = J(a)$ olan pürüzsüz bir eğri olsun. $W(s) \in T_{\sigma(s)}M$, $\gamma'(a) + s J'(a)$'nın $\sigma$ boyunca $0$'dan $s$'ye paralel taşınmışı olsun. $s$'ye göre pürüzsüzdür ve $W(0) = \gamma'(a)$ ve $D_s W(0) = J'(a)$'dır. @fig:jac-variation içindeki gibi şunu tanımlayın:
$$ f(s, t) = \gamma_{W(s)}(t - a) . $$ {#eq:jac-family}
@thm:rgeo-geodesic-flow teoreminin 2\. maddesi gereğince, $\gamma_v(t)$'nin var olduğu $(t, v)$ ikilileri, üzerinde $\gamma_v(t)$'nin pürüzsüz olduğu bir açık küme oluşturur. Bu küme, $a \le t \le b$ olan bütün $(t - a, W(0))$'ların kompakt kümesini içerir. Dolayısıyla $|s|$ küçükse her $t \in [a, b]$ için $(t - a, W(s))$'yi içerir ve $f$ orada tanımlı ve pürüzsüzdür.

1\. madde gereğince $\partial_s f(0, \cdot)$ bir Jacobi alanıdır. $a$'daki değeri $\sigma'(0) = J(a)$'dır. Oradaki türevi $D_t \partial_s f = D_s \partial_t f = D_s W(0) = J'(a)$'dır. 2\. madde gereğince bu alan $J$'dir.
:::

::: figure fig:jac-variation {fig=g8-jac-variation width=1.0}
$z = \frac{1}{4}(x^2 - y^2)$ yüzeyi üzerinde, @eq:jac-family içindeki gibi bir $\sigma$ eğrisi üzerinde başlayan bir jeodezik ailesi. Kalın eğri $\gamma$'dır. Oklar, $0.4$ ile çarpılmış $J = \partial_s f$'dir.
:::

## Teğet bileşen

Bir Jacobi alanı için $\langle J, \gamma' \rangle'' = \langle J'', \gamma' \rangle = -\langle R_\gamma J, \gamma' \rangle = -\langle J, R_\gamma \gamma' \rangle = 0$'dır. Dolayısıyla
$$ \langle J, \gamma' \rangle = \alpha + \beta t , \qquad \alpha, \beta \in \mathbb{R} . $$ {#eq:jac-tangential}
$|\gamma'| = 1$ için $(\alpha + \beta t)\gamma'$ alanının kendisi bir Jacobi alanıdır, çünkü ikinci türevi ve $R_\gamma \gamma'$ sıfırdır. Geriye kalan $J - (\alpha + \beta t) \gamma'$, $\gamma'$'ye ortogonal bir Jacobi alanıdır. Teğet bileşen, $\gamma(t + s(\alpha + \beta t))$ ailesinden, yani bir kaydırmadan ve hızın bir değişiminden gelir. Eğriliği yalnızca ortogonal bileşen görür.

::: lemma lem:jac-wronskian (İki Jacobi alanı için bir sabit)
$J$ ve $V$ aynı jeodezik boyunca Jacobi alanları ise $\langle J', V \rangle - \langle J, V' \rangle$ sabittir.
:::

Türev $\langle J'', V \rangle - \langle J, V'' \rangle$'dür ve $R_\gamma$ simetrik olduğundan sıfırdır (@exr:jac-wronskian). $n = 2$ için ve paralel bir $E \perp \gamma'$ birim alanıyla $J = xE$, $V = yE$ alanları için bu, $x'y - xy'$ Wronski determinantıdır.

::: check chk:jac-equation
1. Birim küre üzerinde $E$, birim hızlı bir jeodezik boyunca paralel olsun ve $|E| = 1$ ve $E \perp \gamma'$ olsun. $J(0) = E(0)$ ve $J'(0) = 0$ olan Jacobi alanını bulun. Bu alan hangi büyük çember ailesinden gelir?
2. $\gamma$ boyunca hangi Jacobi alanları için $J(a) = 0$ ve $J'(a) = \gamma'(a)$'dır?
3. $R$ için öbür işaret kuralıyla @eq:jac-equation ne olurdu?
:::
