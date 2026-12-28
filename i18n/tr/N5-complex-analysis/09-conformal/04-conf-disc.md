---
title: Disk ve yarı düzlem
source: content/N5-complex-analysis/09-conformal/04-conf-disc.md
source_hash: "b99dcf57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{D} = \{ z : |z| < 1 \}$ birim disk ve $\mathbb{H} = \{ z : \operatorname{Im} z > 0 \}$ üst yarı düzlem olsun. İkisi de $\hat{\mathbb{C}}$ içinde bir çemberle sınırlıdır ve bir Möbius dönüşümü birini ötekinin üzerine taşır. Bu kısım bu dönüşümü ve iki bölgenin otomorfizmalarını anlatır.

## Cayley dönüşümü

::: definition def:conf-cayley (Cayley dönüşümü)
**Cayley dönüşümü** (Cayley transform) şu Möbius dönüşümüdür:
$$ C(z) = \frac{z - i}{z + i} , \qquad C^{-1}(w) = i \, \frac{1 + w}{1 - w} . $$ {#eq:conf-cayley}
:::

::: lean def:conf-cayley
:::

::: proposition prop:conf-cayley (Yarı düzlemden diske) {lean="none: this library has only that the half plane goes into the disc, not that the map is onto"}
Cayley dönüşümü $\mathbb{H}$'yi $\mathbb{D}$'nin üzerine, $\mathbb{R} \cup \{\infty\}$'yi de birim çemberin üzerine taşır. Ayrıca $C(i) = 0$, $C(0) = -1$, $C(1) = -i$ ve $C(\infty) = 1$'dir.
:::

::: proof
$|C(z)| = \frac{|z - i|}{|z + i|}$ sayısı, ancak ve ancak $z$, $i$'ye $-i$'den daha yakın ise, yani $\operatorname{Im} z > 0$ ise $1$'den küçüktür. Ancak ve ancak $z$ gerçek ise $1$'e eşittir. $C$, $\hat{\mathbb{C}}$'nin birebir örten bir dönüşümüdür ve $C^{-1}$ aynı hesapla $\mathbb{D}$'yi $\mathbb{H}$'nin içine taşır. Bu yüzden $C$, $\mathbb{H}$'yi $\mathbb{D}$'nin üzerine taşır.
:::

@fig:conf-cayley, $\mathbb{H}$ içindeki bir ızgaranın görüntüsünü gösteriyor. $\operatorname{Im} z = t$ yatay doğruları, $\mathbb{D}$ içinde birim çembere $1 = C(\infty)$ noktasında değen çemberlere gider. Düşey doğrular, birim çemberi dik açıyla kesen yaylara gider, çünkü bunlar $\mathbb{R}$'yi dik açıyla kesen doğruların parçalarıdır.

::: figure fig:conf-cayley {fig=n5-conf-cayley width=0.66 panels=2}
(a) $\mathbb{H}$ içinde $\operatorname{Re} z = k/2$, $-4 \le k \le 4$, ve $\operatorname{Im} z = 0.25, 0.5, 1, 2$ doğruları. (b) Bunların Cayley dönüşümü altındaki görüntüleri. $\operatorname{Im} z = t$ doğrusu, merkezi $\frac{t}{1 + t}$ ve yarıçapı $\frac{1}{1 + t}$ olan, birim çembere $1$ noktasında değen çembere gider. $i$ noktası $0$'a gider.
:::

## Diskin otomorfizmaları

$a \in \mathbb{D}$ için şu dönüşümü tanımlayın:
$$ \varphi_a(z) = \frac{z - a}{1 - \bar a z} . $$ {#eq:conf-phi}
Kutbu $\frac{1}{\bar a}$ kapalı diskin dışındadır ve $\varphi_a(a) = 0$'dır. Doğrudan bir hesap şu özdeşliği verir:
$$ 1 - |\varphi_a(z)|^2 = \frac{(1 - |a|^2)(1 - |z|^2)}{|1 - \bar a z|^2} , $$ {#eq:conf-phi-identity}
çünkü $|1 - \bar a z|^2 - |z - a|^2 = 1 + |a|^2 |z|^2 - |z|^2 - |a|^2 = (1 - |a|^2)(1 - |z|^2)$ olur.

::: proposition prop:conf-phi ($\varphi_a$ dönüşümleri) {lean="none: this library has only that the disc goes into itself, not that the map is conformal and onto"}
$a \in \mathbb{D}$ olsun. $\varphi_a$, $\mathbb{D}$'yi $\mathbb{D}$'nin üzerine taşıyan bir konform dönüşümdür, $\varphi_a(a) = 0$'dır ve $\varphi_a^{-1} = \varphi_{-a}$'dır. Birim çemberi kendi üzerine taşır ve şu eşitlikler sağlanır:
$$ \varphi_a'(0) = 1 - |a|^2 , \qquad \varphi_a'(a) = \frac{1}{1 - |a|^2} . $$ {#eq:conf-phi-derivative}
:::

::: proof
@eq:conf-phi-identity gereğince, $|z| < 1$ iken $|\varphi_a(z)| < 1$ ve $|z| = 1$ iken $|\varphi_a(z)| = 1$'dir. Bir hesap $\varphi_{-a}(\varphi_a(z)) = z$ olduğunu gösterir. Yani $\varphi_{-a}$, $\varphi_a$'nın tersidir ve aynı nedenle $\mathbb{D}$'yi $\mathbb{D}$'nin içine taşır. Böylece $\varphi_a$, $\mathbb{D}$'nin birebir örten bir dönüşümüdür. @eq:conf-mobius-derivative gereğince $\varphi_a'(z) = \frac{1 - |a|^2}{(1 - \bar a z)^2}$'dir. Bu, @eq:conf-phi-derivative eşitliğini verir ve hiçbir zaman $0$ olmaz.
:::

::: definition def:conf-disc-automorphism (Diskin otomorfizmaları)
$\mathbb{D}$'yi $\mathbb{D}$'nin üzerine taşıyan bir konform dönüşüme **diskin otomorfizması** (automorphism of the disc) denir. $z \mapsto e^{i\theta} z$ dönmeleri, $\varphi_a$ dönüşümleri ve bunların bileşkeleri diskin otomorfizmalarıdır.
:::

::: lean def:conf-disc-automorphism
:::

Sonraki kısım, diskin her otomorfizmasının bir $\theta$ ve $a$ için $e^{i\theta} \varphi_a$ olduğunu ispatlar (@thm:conf-disc-automorphisms). Yani herhangi bir noktayı herhangi bir başka noktaya taşıyan bir otomorfizma vardır: $\varphi_{-b} \circ \varphi_a$, $a$'yı $b$'ye gönderir. @fig:conf-disc-automorphism, $\varphi_a$'nın diski nasıl hareket ettirdiğini gösteriyor. $a$'ya yakın noktalar $0$'a gider ve yayılır, öbür taraftaki noktalar ise çembere yaklaşır.

::: figure fig:conf-disc-automorphism {fig=n5-conf-disc-automorphism width=0.66 panels=2}
(a) $\mathbb{D}$ içinde $|z| = 0.2, 0.4, 0.6, 0.8$ çemberleri ve on iki yarıçap. (b) Bunların $a = 0.5$ için $\varphi_a$ altındaki görüntüleri. Çemberler çemberlere, yarıçaplar ise $\varphi_a(0) = -0.5$ ve $\varphi_a(\infty) = -\frac{1}{\bar a} = -2$ noktalarından geçen çember yaylarına gider.
:::

## Yarı düzlemin otomorfizmaları

Gerçek matrisli bir $T$ Möbius dönüşümü için kısa bir hesap şunu verir:
$$ \operatorname{Im} T(z) = \frac{(ad - bc) \operatorname{Im} z}{|cz + d|^2} . $$ {#eq:conf-im}

::: proposition prop:conf-half-plane-automorphisms (Yarı düzlemin otomorfizmaları) {lean="none: this library has only that these maps are automorphisms, not that there are no others"}
$a, b, c, d$ gerçek ve $ad - bc = 1$ olsun. O zaman $T(z) = \frac{az + b}{cz + d}$, $\mathbb{H}$'nin bir otomorfizmasıdır. $\mathbb{H}$'nin her otomorfizması bu biçimdedir ve $M$ ile $-M$ matrisleri aynı dönüşümü verir.
:::

::: proof
@eq:conf-im gereğince $T$, $\mathbb{H}$'yi $\mathbb{H}$'nin içine taşır. Tersi de öyledir, çünkü tersinin gerçek matrisi $\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$'dir ve determinantı $1$'dir. Tersine, $F$, $\mathbb{H}$'nin bir otomorfizması olsun. O zaman $C \circ F \circ C^{-1}$, $\mathbb{D}$'nin bir otomorfizmasıdır. Dolayısıyla @thm:conf-disc-automorphisms gereğince bir Möbius dönüşümüdür ve $F$ de bir Möbius dönüşümüdür. $F$, $\mathbb{H}$'yi $\mathbb{H}$'nin üzerine taşır, bu yüzden süreklilikle $\mathbb{R} \cup \{\infty\}$ sınırını kendi üzerine taşır. Bu durumda $F$, $0, 1, \infty$ noktalarını $\mathbb{R} \cup \{\infty\}$ içindeki üç noktaya gönderir ve @alg:conf-three-points matrisi gerçektir. @eq:conf-im gereğince, $F(i) \in \mathbb{H}$ olduğundan determinantı $\delta$ pozitiftir ve matris $\sqrt\delta$'ya bölününce determinantı $1$ olur. Son iddia, @thm:conf-mobius-group teoreminin 3. maddesidir.
:::

Demek ki $\mathbb{H}$'nin otomorfizmaları, $M$ ile $-M$ özdeş sayılarak, determinantı $1$ olan gerçek $2 \times 2$ matrislere karşılık gelir. $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ matrisli $S(z) = -\frac{1}{z}$ dönüşümünün ve $z \mapsto z + 1$ ötelemesinin matrisleri tam sayılıdır. Determinantı $1$ olan tam sayılı matrislerle verilen dönüşümler, sayı teorisinin modüler dönüşümleridir.

::: check chk:conf-disc
1. $\frac12$'yi $-\frac{i}{2}$'ye gönderen bir $\mathbb{D}$ otomorfizması bulun.
2. $i$'yi $2 + 3i$'ye gönderen bir $\mathbb{H}$ otomorfizması bulun.
3. $z \mapsto \frac{2z + 1}{z + 1}$ dönüşümünün $\mathbb{H}$'yi $\mathbb{H}$'nin üzerine taşıdığını gösterin.
:::
