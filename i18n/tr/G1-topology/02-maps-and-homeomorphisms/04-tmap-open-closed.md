---
title: Açık ve kapalı dönüşümler
source: content/G1-topology/02-maps-and-homeomorphisms/04-tmap-open-closed.md
source_hash: "1182fe28"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürekli bir dönüşüm açık kümeleri açık kümelere geri çeker. Açık kümeleri ileri taşıyan dönüşümler ikinci bir sınıf oluşturur ve bu sınıf ilkiyle aynı değildir.

::: definition def:tmap-open-map (Açık dönüşüm)
$X$'in her $U$ açık kümesi için $f(U)$, $Y$'de açık olduğunda bir $f \colon X \to Y$ dönüşümüne **açık dönüşüm** (open map) denir.
:::

::: lean def:tmap-open-map
:::

::: definition def:tmap-closed-map (Kapalı dönüşüm)
$X$'in her $F$ kapalı kümesi için $f(F)$, $Y$'de kapalı olduğunda bir $f \colon X \to Y$ dönüşümüne **kapalı dönüşüm** (closed map) denir.
:::

::: lean def:tmap-closed-map
:::

Görüntüler birleşimleri korur: $f(\bigcup_i U_i) = \bigcup_i f(U_i)$. Bu yüzden $X$'in bir tabanındaki her $B$ için $f(B)$ açıksa $f$ açıktır. Görüntüler kesişimleri ya da tümleyenleri korumaz; ters görüntülerde iki kavram örtüştüğü hâlde açık ve kapalı dönüşümlerin farklı olmasının nedeni budur.

::: proposition prop:tmap-open-bijection (Açık birebir örten dönüşümler)
Sürekli bir birebir örten $f \colon X \to Y$ dönüşümü için şunlar denktir: $f$ bir homeomorfizmadır; $f$ açıktır; $f$ kapalıdır.
:::

::: proof
$g = f^{-1}$ tersi için her $U \subseteq X$ için $g^{-1}(U) = f(U)$ olur. Bu yüzden $g$, ancak ve ancak her açık $U$ için $f(U)$ açık ise, yani $f$ açık ise süreklidir. @thm:tmap-equivalent-forms içindeki (2) gereğince $g$, ancak ve ancak her kapalı $F$ için $f(F)$ kapalı ise, yani $f$ kapalı ise süreklidir.
:::

::: lean prop:tmap-open-bijection
:::

::: example ex:tmap-projection (Düzlemin izdüşümü)
$p(x, y) = x$ ile tanımlanan $\mathbb{R}^2 \to \mathbb{R}$ dönüşümünü alın. $(a, b) \times (c, d)$ açık dikdörtgenleri $\mathbb{R}^2$'nin bir tabanını oluşturur ve $p$ bunların her birini $(a, b)$ açık aralığı üzerine gönderir. Bu yüzden $p$ açıktır. $H = \{ (x, y) : xy = 1 \}$ hiperbolü, $\{ 1 \}$ kapalı kümesinin $xy$ sürekli dönüşümü altındaki ters görüntüsü olduğundan kapalıdır. @fig:tmap-projection içindeki resimde olduğu gibi, görüntüsü olan $p(H) = \mathbb{R} \setminus \{ 0 \}$ kapalı değildir. Dolayısıyla $p$ kapalı değildir.
:::

::: figure fig:tmap-projection {fig=g1-tmap-projection width=0.45}
$xy = 1$ hiperbolü düzlemde kapalıdır. $x$ eksenine izdüşümü ise kapalı olmayan $\mathbb{R} \setminus \{ 0 \}$ kümesidir. $0$ noktası görüntünün bir limitidir ama görüntünün içinde değildir.
:::

Bu üç özellik birbirinden bağımsızdır. $\mathbb{R}$ üzerinde $x \mapsto x^2$ dönüşümü süreklidir ve kapalıdır (@exr:tmap-open-closed-examples), ama $\mathbb{R}$'yi $[0, \infty)$ üzerine gönderdiği için açık değildir. $[0, 1]$'in $\mathbb{R}$ içine içerme dönüşümü sürekli ve kapalıdır, açık değildir. Olağan topolojisiyle $\mathbb{R}$'den ayrık topolojisiyle $\mathbb{R}$'ye birim dönüşüm açık ve kapalıdır, çünkü değer kümesinin her kümesi hem açık hem kapalıdır. Sürekli değildir, çünkü $\{ 0 \}$ değer kümesinde açıktır, tanım kümesinde açık değildir.

::: check chk:tmap-open-closed
1. $\mathbb{R} \to \mathbb{R}$ üstel dönüşümünün açık olduğunu ve kapalı olmadığını gösterin.
2. $f \colon X \to Y$ herhangi bir dönüşüm olsun ve $Y$ ayrık topolojiye sahip olsun. $f$'nin açık ve kapalı olduğunu gösterin.
3. İki açık dönüşümün bileşkesinin açık olduğunu gösterin.
:::
