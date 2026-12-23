---
title: "Altmanifoldlar"
source: content/G8-riemannian-geometry/04-curvature/06-rcur-submanifolds.md
source_hash: "923d3e66"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir altmanifoldun eğriliğinin iki kaynağı vardır: çevresindeki uzayın eğriliği ve altmanifoldun orada bükülme biçimi.

## İkinci temel form

$N$, koneksiyonu $\bar{\nabla}$ olan bir Riemann manifoldu olsun ve $M \subseteq N$, indüklenmiş metrikle bir altmanifold olsun. $p \in M$'de $T_pN = T_pM \oplus T_pM^\perp$ ayrışımını yapın ve $v = v^\top + v^\perp$ yazın. Bir $\nu$ normal alanı için $\nu(p) \in T_pM^\perp$'dir.

::: definition def:rcur-second-form (İkinci temel form)
$M$'nin $X, Y$ teğet alanları için $\mathrm{II}(X, Y) = (\bar{\nabla}_X Y)^\perp$ formuna **altmanifoldun ikinci temel formu** (second fundamental form of a submanifold) denir. Dolayısıyla
$$ \bar{\nabla}_X Y = \nabla_X Y + \mathrm{II}(X, Y) . $$ {#eq:rcur-second-form}
$T_pM$'nin ortonormal bir tabanında bunun izi olan $\vec{H} = \sum_i \mathrm{II}(e_i, e_i)$'ye **ortalama eğrilik vektörü** (mean curvature vector) denir. Bir $\nu$ normal alanı için $S_\nu X = -(\bar{\nabla}_X \nu)^\top$ olsun.
:::

@prop:lcc-submanifold gereğince @eq:rcur-second-form içindeki teğet bileşen, $M$'nin $\nabla$ Levi-Civita koneksiyonudur. $\mathrm{II}$ formu simetrik bir tensördür. Gerçekten de $\mathrm{II}(X, Y) - \mathrm{II}(Y, X)$, $\bar{\nabla}_X Y - \bar{\nabla}_Y X = [X, Y]$'nin normal bileşenidir ve bu alan $M$'ye teğettir. $p$'deki değer yalnızca $X_p$'ye, simetri gereğince de yalnızca $Y_p$'ye bağlıdır. $X \langle Y, \nu \rangle = 0$'dan şunu elde ederiz:
$$ \langle S_\nu X, Y \rangle = \langle \mathrm{II}(X, Y), \nu \rangle . $$ {#eq:rcur-shape}
Demek ki $S_\nu$, $T_pM$'nin simetrik bir doğrusal dönüşümüdür ve yalnızca $\nu(p)$'ye bağlıdır. @fig:rcur-second-form bir türevin iki bileşenini de gösteriyor.

::: figure fig:rcur-second-form {fig=g8-rcur-second-form width=1.0}
$\mathbb{R}^3$'te $z = \frac{1}{2}(x^2 + y^2)$ paraboloidi ve $y = 0$ eğrisi boyunca $\partial_x + x \partial_z$ alanı. (a) Bir noktada $\bar{\nabla}_X X$ türevi (vurgu rengiyle), $\nabla_X X$ teğet bileşeni ve $\mathrm{II}(X, X)$ normal bileşeniyle. (b) Aynı eğri boyunca $\nu$ birim normali. Normal döner ve $S_\nu X = -\bar{\nabla}_X \nu$ teğet vektörü bu dönmeyi ölçer. (b)'deki oklar daha kısa çizilmiştir.
:::

$\mathbb{R}^3$'teki, birim normali $\nu$ olan bir yüzey için $\langle \mathrm{II}(X, Y), \nu \rangle$ sayısı G3'ün [[second-fundamental-form|ikinci temel formu]]dur. @def:gcv-mean-curvature tanımındaki ortalama eğrilik $\frac{1}{2} \langle \vec{H}, \nu \rangle$'dür, çünkü o bir ortalamadır, $\vec{H}$ ise bir toplamdır.

$M$'deki bir $\gamma$ eğrisi için $\bar{D}_t \gamma' = D_t \gamma' + \mathrm{II}(\gamma', \gamma')$'dür. $\mathrm{II} = 0$ ise $M$'nin jeodezikleri $N$'nin jeodezikleridir, dolayısıyla $M$ [[totally-geodesic-submanifold|tamamen jeodeziktir]]. Tersine, $M$ tamamen jeodezik ve $v \in T_pM$ olsun. $N$'nin $\gamma'(0) = v$ olan $\gamma$ jeodeziği kısa bir süre $M$'de kalır ve $\bar{D}_t \gamma' = 0$'dır. Dolayısıyla iki bileşen de $0$'dır ve her $v$ için $\mathrm{II}(v, v) = 0$'dır. Simetri gereğince $\mathrm{II} = 0$'dır.

## Gauss ve Codazzi denklemleri

Bir $\nu$ normal alanı için $\nabla^\perp_X \nu = (\bar{\nabla}_X \nu)^\perp$ olsun. $(\nabla_X \mathrm{II})(Y, Z)$, $\nabla^\perp_X (\mathrm{II}(Y, Z)) - \mathrm{II}(\nabla_X Y, Z) - \mathrm{II}(Y, \nabla_X Z)$ olsun.

::: theorem thm:rcur-gauss-codazzi (Gauss ve Codazzi denklemleri)
$\bar{R}$, $N$'nin eğrilik tensörü olsun. Bir noktada $M$'ye teğet olan $X, Y, Z, W$ vektörleri için
$$ R(X, Y, Z, W) = \bar{R}(X, Y, Z, W) + \langle \mathrm{II}(X, W), \mathrm{II}(Y, Z) \rangle - \langle \mathrm{II}(X, Z), \mathrm{II}(Y, W) \rangle , $$ {#eq:rcur-gauss}
$$ \big( \bar{R}(X, Y) Z \big)^\perp = (\nabla_X \mathrm{II})(Y, Z) - (\nabla_Y \mathrm{II})(X, Z) . $$ {#eq:rcur-codazzi}
Özel olarak, ortonormal $u, v \in T_pM$ için
$$ K_M(u, v) = K_N(u, v) + \langle \mathrm{II}(u, u), \mathrm{II}(v, v) \rangle - |\mathrm{II}(u, v)|^2 . $$ {#eq:rcur-gauss-sectional}
:::

::: proof
@eq:rcur-second-form formülünü teğet alanlara iki kez uygulayın ve $\mathrm{II}(Y, Z)$ normal alanının türevini bileşenlerine ayırın:
$$ \bar{\nabla}_X \bar{\nabla}_Y Z = \nabla_X \nabla_Y Z + \mathrm{II}(X, \nabla_Y Z) + \nabla^\perp_X \big( \mathrm{II}(Y, Z) \big) - S_{\mathrm{II}(Y, Z)} X . $$
Aynı formülü $X$ ile $Y$'nin yerini değiştirerek çıkarın ve $\bar{\nabla}_{[X, Y]} Z = \nabla_{[X, Y]} Z + \mathrm{II}([X, Y], Z)$'yi çıkarın. $\bar{R}(X, Y) Z$'nin teğet bileşeni $R(X, Y) Z - S_{\mathrm{II}(Y, Z)} X + S_{\mathrm{II}(X, Z)} Y$'dir. $W$ ile çarpım ve @eq:rcur-shape, @eq:rcur-gauss formülünü verir. $[X, Y] = \nabla_X Y - \nabla_Y X$ ile normal bileşen @eq:rcur-codazzi formülünün sağ tarafıdır. Son formül için @eq:rcur-gauss içinde $X = W = u$ ve $Y = Z = v$ koyun.
:::

$\mathbb{R}^3$'teki bir yüzey için bunlar G3'ün denklemleridir (@thm:egr-gauss-equation, @thm:egr-codazzi) ve @eq:rcur-gauss-sectional, $K$'nin, teğet düzlemin ortonormal bir tabanında ikinci temel formun determinantı olduğunu söyler.

::: example ex:rcur-hypersurface ($\mathbb{R}^{n+1}$'in hiperyüzeyleri)
$M$'nin boyutu $n$ olsun ve $\nu$ bir birim normal alanı olsun; $e_1, \dots, e_n$, $S_\nu$'nün, özdeğerleri $\kappa_1, \dots, \kappa_n$ olan özvektörlerinden oluşan ortonormal bir taban olsun. O zaman $\mathrm{II}(e_i, e_j) = \kappa_i \delta_{ij} \nu$'dür ve
$$ K(e_i, e_j) = \kappa_i \kappa_j \quad (i \ne j) , \qquad \operatorname{scal} = \Big( \sum_i \kappa_i \Big)^2 - \sum_i \kappa_i^2 . $$ {#eq:rcur-hypersurface}
$\nu = x/r$ ile $r$ yarıçaplı küre için $\bar{\nabla}_X \nu = X/r$'dir. Dolayısıyla $\mathrm{II}(X, Y) = -\frac{1}{r} \langle X, Y \rangle \nu$, bütün $\kappa_i = -\frac{1}{r}$ ve yine $K = \frac{1}{r^2}$'dir. Ortalama eğrilik vektörü $\vec{H} = -\frac{n}{r} \nu$'dür ve merkeze yönelir.
:::

$\kappa_1 \kappa_2$, $\kappa_2 \kappa_3$ ve $\kappa_1 \kappa_3$ çarpımlarının üçü birden negatif olamaz. Dolayısıyla $\mathbb{R}^4$'ün, bir noktadaki bütün düzlemler için $K < 0$ olan hiçbir hiperyüzeyi yoktur.

## Tek bir düzlemin anlamı

Riemann eğriliği, jeodeziklerden oluşan yüzeylerle betimledi [@riemann1868]. Bir $\sigma \subseteq T_pM$ düzlemi alın ve $\sigma$'da $0$ çevresindeki küçük bir $D$ diski için $S = \exp_p(D)$ olsun. Bu gömülü yüzey, yönleri $\sigma$'da olan kısa jeodeziklerden oluşur.

::: corollary cor:rcur-riemann-meaning (Riemann'ın tanımı)
$K(\sigma)$ kesit eğriliği, indüklenmiş metrikle $S = \exp_p(D)$ yüzeyinin $p$'deki Gauss eğriliğidir.
:::

::: proof
$d(\exp_p)_0$ birim dönüşüm olduğundan (@prop:rgeo-exp-local) $T_pS = \sigma$'dır. $v \in \sigma$ için $\gamma(t) = \exp_p(tv)$ eğrisi $M$'nin bir jeodeziğidir ve $S$'nin içindedir. Yukarıdaki gibi $\mathrm{II}(v, v) = 0$'dır. Demek ki $p$'de $\mathrm{II} = 0$'dır ve @eq:rcur-gauss-sectional, $K_S(p) = K(\sigma)$ verir.
:::

::: example ex:rcur-heisenberg-discs (Heisenberg grubunda iki disk)
$\mathbb{R}^3$ üzerinde $dx^2 + dy^2 + \big( dz - \frac{1}{2}(x \, dy - y \, dx) \big)^2$ metriğini alın. $z = 0$ düzleminde $0$'dan geçen doğrular jeodeziktir (@exr:rcur-heisenberg). Dolayısıyla $\partial_x$ ile $\partial_y$'nin $0$'daki $\sigma$ düzlemi, $z = 0$ düzleminde bir disk verir. Kutupsal koordinatlarda $x \, dy - y \, dx = r^2 d\theta$'dır ve indüklenmiş metrik $dr^2 + \big( r^2 + \frac{1}{4} r^4 \big) d\theta^2$'dir. $f = r \sqrt{1 + \frac{1}{4} r^2} = r + \frac{1}{8} r^3 + \dots$ ile $-f''/f$'nin $r = 0$'daki limiti $-\frac{3}{4}$'tür. Demek ki $K(\sigma) = -\frac{3}{4}$'tür. $\partial_x$ ile $\partial_z$'nin düzlemi için $K = +\frac{1}{4}$'tür. Çemberlerin uzunlukları iki işareti gösterir (@fig:rcur-exp-surface).
:::

::: figure fig:rcur-exp-surface {fig=g8-rcur-exp-surface width=1.0}
Heisenberg grubunda jeodeziklerden oluşan diskler. (a) $\partial_x$ ile $\partial_z$'nin düzlemi için $\exp_0(D)$ yüzeyi, $0$'dan çıkan jeodezikleri ve çemberleriyle. Yüzey, kesikli çemberin düzleminden burularak çıkar. (b) Bu düzlem için ve $\partial_x$ ile $\partial_y$'nin düzlemi için, $r$ yarıçaplı çemberin uzunluğunun $2\pi r$'ye bölünmüş hâli. Kesikli paraboller $1 - \frac{1}{6} K r^2$'dir.
:::

::: check chk:rcur-submanifolds
1. $\mathbb{R}^3$'teki $x^2 + y^2 = 1$ silindirinin $\mathrm{II}$'sini hesaplayın ve ondan $K$'yi bulun.
2. $S^3$'teki bir yüzey tamamen jeodeziktir. Gauss eğriliği nedir?
3. $M \subseteq \mathbb{R}^m$, $\vec{H} = 0$ olan bir yüzey olsun. $K \le 0$ olduğunu gösterin.
:::
