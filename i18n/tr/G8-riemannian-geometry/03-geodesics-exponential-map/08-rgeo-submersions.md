---
title: "Batırmaların jeodezikleri"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/08-rgeo-submersions.md
source_hash: "12c621c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\pi \colon M \to B$ bir Riemann batırması olsun (@def:rmet-submersion). $M$'nin bir vektörü, life ortogonalse yataydır. Yatay $v$ için $|d\pi v| = |v|$, her $v$ için $|d\pi v| \le |v|$'dir, dolayısıyla $d(\pi(p), \pi(q)) \le d(p, q)$'dur.

::: proposition prop:rgeo-horizontal (Yatay jeodezikler)
$\gamma \colon I \to M$, bir $t_0 \in I$ için $\gamma'(t_0)$'ı yatay olan bir jeodezik olsun. O zaman her $t \in I$ için $\gamma'(t)$ yataydır ve $\pi \circ \gamma$, $B$'nin aynı hızda bir jeodeziğidir.
:::

::: proof
Bunu önce $t_0 = 0$'ın yakınında ispatlıyoruz. $p = \gamma(0)$ ve $v = \gamma'(0)$ olsun. $v = 0$ ise gösterilecek bir şey yoktur. $\alpha$, $B$'nin $\alpha'(0) = d\pi_p v \ne 0$ olan jeodeziği olsun. Küçük $|t|$ için $\alpha$ eğrisi gömülüdür ve $\alpha'$, $B$'nin bir açık kümesi üzerinde pürüzsüz bir $Y$ alanına genişler. $\bar{Y}$ yatay yükseltmesi $M$ üzerinde pürüzsüz bir alandır. $\bar{\alpha}$, bunun $\bar{\alpha}(0) = p$ olan integral eğrisi olsun. O zaman $\bar{\alpha}'$ yataydır, $\bar{\alpha}'(0) = v$'dir ve $\pi \circ \bar{\alpha}$, $Y$'nin $\pi(p)$'den çıkan integral eğrisidir; bu da $\alpha$'dır.

@cor:rgeo-shortest-is-geodesic gereğince $\alpha$, $0$'a yakın $t_1 < t_2$ için $\alpha(t_1)$ ile $\alpha(t_2)$ arasında en kısadır. Dolayısıyla
$$ L\big(\bar{\alpha}|_{[t_1, t_2]}\big) = L\big(\alpha|_{[t_1, t_2]}\big) = d\big(\alpha(t_1), \alpha(t_2)\big) \le d\big(\bar{\alpha}(t_1), \bar{\alpha}(t_2)\big) . $$ {#eq:rgeo-lift}
Demek ki $\bar{\alpha}$ orada bir en kısa eğridir. Hızı sabittir, dolayısıyla aynı sonuç gereğince bir jeodeziktir. Başlangıcı $\gamma$'nınkiyle aynıdır. Dolayısıyla $0$'ın yakınında $\gamma = \bar{\alpha}$'dır ve iddia $0$'ın yakınında geçerlidir.

$\gamma'(t)$'nin yatay olduğu bütün $t \in I$ değerlerinin kümesi $I$ içinde kapalıdır. Birinci kısım gereğince açıktır da ve $t_0$'ı içerir. Dolayısıyla $I$'nın tamamıdır. Yine birinci kısım gereğince $\pi \circ \gamma$, her $t \in I$'nın yakınında bir jeodeziktir.
:::

Demek ki $B$'nin jeodezikleri $M$'nin yatay jeodeziklerinden gelir: hız vektörünün bir yatay yükseltmesiyle başlayın ve izdüşümünü alın. $M$'nin yatay olmayan bir jeodeziğinin görüntüsü, jeodezik olmayan bir eğri olabilir. Hopf dönüşümü altında $S^3$'ün büyük çemberleri noktalara, büyük çemberlere ve daha küçük çemberlere de gider. @fig:rgeo-horizontal yatay olan birini gösteriyor.

::: example ex:rgeo-cpn ($\mathbb{CP}^n$'nin jeodezikleri)
$\pi \colon S^{2n+1} \to \mathbb{CP}^n$, Fubini-Study metriğiyle (@def:rmet-fubini-study), birim karmaşık sayılara göre $\pi(z) = [z]$ bölüm dönüşümü olsun. $z$'den geçen lifin teğet vektörü $iz$'dir. Dolayısıyla $z$'deki bir $w$ vektörü, $\langle z, w \rangle_{\mathbb{C}}$ Hermitsel çarpımı $0$ ise yataydır. @prop:rgeo-horizontal gereğince birim hızlı jeodezikler şunlardır:
$$ \gamma(t) = [\cos t \, z + \sin t \, w] , \qquad |z| = |w| = 1 , \quad \langle z, w \rangle_{\mathbb{C}} = 0 . $$ {#eq:rgeo-cpn}
Kürenin noktası yalnızca işaret değiştirdiğinden $\gamma(t + \pi) = \gamma(t)$'dir. $0 < t < \pi$ için $\sin t \ne 0$, dolayısıyla $\gamma(t) \ne [z]$'dir. Demek ki $\mathbb{CP}^n$'nin bütün jeodezikleri kapalıdır ve uzunlukları $\pi$'dir.

$n = 1$ için $\mathbb{CP}^1$, yarıçapı $\frac12$ olan küredir ve büyük çemberlerinin uzunluğu $2\pi \cdot \frac12 = \pi$'dir.

*İnjektiflik yarıçapı $\frac{\pi}{2}$'dir.* $w$ ile $w'$'nün $z$'de yatay ve $|w|, |w'| < \frac{\pi}{2}$ olduğunu ve $\exp_{[z]}$'nin ikisini de aynı $[\zeta]$ noktasına götürdüğünü varsayalım. $\langle z, \zeta \rangle_{\mathbb{C}}$ sayısı $0$ değildir. Dolayısıyla doğru üzerinde $\langle z, \zeta \rangle_{\mathbb{C}} > 0$ olan yalnız bir $\zeta$ birim vektörü vardır. Bu vektör $|w| = \arccos \langle z, \zeta \rangle_{\mathbb{C}}$ değerini ve $w$'nin yönünü geri verir; bu yön, $\zeta - \cos|w| \, z$'nin yönüdür. Demek ki $w = w'$'dür. Ters dönüşüm pürüzsüzdür, çünkü $\zeta$ noktaya pürüzsüz olarak bağlıdır ve $\zeta \mapsto w$, küre üzerindeki $\exp_z$'nin bir tersidir. $|w| = \frac{\pi}{2}$ için $w$ ve $-w$ vektörleri aynı $[w]$ noktasını verir.
:::

::: figure fig:rgeo-horizontal {fig=g8-rgeo-horizontal width=1.0}
$S^3$'ün yatay bir jeodeziği. (a) Stereografik izdüşümle $\mathbb{R}^3$'te: $\cos t \, z + \sin t \, w$ yatay büyük çemberi (kalın, simidin gizlediği yerde kesikli) ve sekiz lifin görünen parçaları. Çember bu liflerin her birini dik açıyla ve iki kez keser. Noktalar, çemberin $t = \frac{k\pi}{8}$'deki görünen noktalarıdır. (b) Yarıçapı $\frac12$ olan küre üzerindeki görüntüsü bir büyük çemberdir ve onu iki kez dolanır.
:::

::: check chk:rgeo-submersions
1. $M = B \times F$, $B$'ye izdüşümle birlikte bir çarpım olsun. Hangi jeodezikler yataydır?
2. @eq:rgeo-cpn jeodeziğinin, $S^{2n+1}$ içinde kapanan $2\pi$ uzunluğunda bir yükseltmesi vardır. Bu neden $\pi$ uzunluğuyla çelişmez?
3. Herhangi iki noktanın bir en kısa jeodezikle birleştirildiği verildiğine göre, $\mathbb{CP}^n$'nin iki noktası arasındaki en büyük uzaklığı bulun.
:::
