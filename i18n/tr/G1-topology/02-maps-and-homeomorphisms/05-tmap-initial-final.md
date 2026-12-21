---
title: Başlangıç ve varış topolojileri
source: content/G1-topology/02-maps-and-homeomorphisms/05-tmap-initial-final.md
source_hash: "53c0cc94"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu zaman bir $X$ kümesinin henüz bir topolojisi yoktur ve $X$'ten uzaylara giden $f_i \colon X \to Y_i$ dönüşümleri vardır. Bütün $f_i$ dönüşümlerini sürekli yapmak için, $V$, $Y_i$ içinde açık olmak üzere her $f_i^{-1}(V)$ kümesi açık olmalıdır. $X$ üzerindeki ayrık topoloji bunu sağlar ve en ince topolojidir. Yararlı seçim ise en kaba olandır.

::: definition def:tmap-initial (Başlangıç topolojisi)
$X$ bir küme olsun ve $f_i \colon X \to Y_i$, $i \in I$, topolojik uzaylara giden dönüşümler olsun. $X$ üzerindeki **başlangıç topolojisi** (initial topology), $i \in I$ ve $V$, $Y_i$ içinde açık olmak üzere $f_i^{-1}(V)$ kümelerinin alt tabanının ürettiği topolojidir.
:::

::: lean def:tmap-initial
:::

Her $f_i$ bu topoloji için süreklidir. Bütün $f_i$ dönüşümlerinin sürekli olduğu bir topoloji bu alt tabanı içerir, dolayısıyla alt tabanın ürettiği topolojiyi de içerir (@prop:tsp-subbasis-generates). Yani başlangıç topolojisi, bütün $f_i$ dönüşümlerinin sürekli olduğu $X$ üzerindeki en kaba topolojidir. Ayrıca, @fig:tmap-initial-final içindeki (a) resminde olduğu gibi, $X$'e giden dönüşümlerin sürekliliğini de test eder.

::: theorem thm:tmap-initial-universal (Başlangıç topolojisine giden dönüşümler)
$X$, $f_i \colon X \to Y_i$ dönüşümlerinin başlangıç topolojisine sahip olsun. Bir $g \colon Z \to X$ dönüşümü, ancak ve ancak her $f_i \circ g$ bileşkesi sürekli olduğunda süreklidir.
:::

::: lean thm:tmap-initial-universal
:::

@exr:tmap-initial-proof alıştırması bu teoremi alt taban testiyle ispatlar ve başlangıç topolojisinin $X$ üzerinde bu özelliğe sahip tek topoloji olduğunu gösterir. Ters durumda bir kümeye giden dönüşümler vardır.

::: definition def:tmap-final (Varış topolojisi)
$Y$ bir küme olsun ve $g_i \colon X_i \to Y$, $i \in I$, topolojik uzaylardan gelen dönüşümler olsun. $Y$ üzerindeki **varış topolojisi** (final topology), her $i$ için $g_i^{-1}(V)$ kümesinin $X_i$ içinde açık olduğu $V \subseteq Y$ kümelerini açık küme olarak alır.
:::

::: lean def:tmap-final
:::

Bu kümeler bir topoloji oluşturur, çünkü ters görüntüler birleşimleri ve sonlu kesişimleri korur, ayrıca $g_i^{-1}(\varnothing) = \varnothing$ ve $g_i^{-1}(Y) = X_i$ olur. Her $g_i$ süreklidir. Bütün $g_i$ dönüşümleri $Y$ üzerindeki bir $\mathcal{T}$ topolojisi için sürekliyse, her $V \in \mathcal{T}$ kümesinin ters görüntüleri açıktır, dolayısıyla $V$ varış topolojisinde açıktır. Yani varış topolojisi, bütün $g_i$ dönüşümlerinin sürekli olduğu $Y$ üzerindeki en ince topolojidir.

::: theorem thm:tmap-final-universal (Varış topolojisinden çıkan dönüşümler)
$Y$, $g_i \colon X_i \to Y$ dönüşümlerinin varış topolojisine sahip olsun. Bir $h \colon Y \to Z$ dönüşümü, ancak ve ancak her $h \circ g_i$ bileşkesi sürekli olduğunda süreklidir.
:::

::: proof
$h$ sürekliyse, her $h \circ g_i$, @prop:tmap-composition gereğince süreklidir. Tersine, her $h \circ g_i$ sürekli olsun ve $W$, $Z$ içinde açık olsun. O zaman her $i$ için $g_i^{-1}(h^{-1}(W)) = (h \circ g_i)^{-1}(W)$ kümesi $X_i$ içinde açıktır. Varış topolojisinin tanımına göre $h^{-1}(W)$, $Y$ içinde açıktır.
:::

::: lean thm:tmap-final-universal
:::

::: figure fig:tmap-initial-final {fig=g1-tmap-initial-final width=0.85}
(a) $X$, $f_i$ dönüşümlerinin başlangıç topolojisine sahiptir ve her kesikli $f_i \circ g$ bileşkesi sürekli olduğunda $g$ süreklidir. (b) $Y$, $g_i$ dönüşümlerinin varış topolojisine sahiptir ve her kesikli $h \circ g_i$ bileşkesi sürekli olduğunda $h$ süreklidir.
:::

Bölüm 3 yeni uzayları bu yolla kurar. $A \subseteq X$ için, $A \to X$ içerme dönüşümünün başlangıç topolojisinin açık kümeleri $U \cap A$ kümeleridir. Bu, @sec:tmap-building kısmındaki alt uzay topolojisidir. $X_i$ uzaylarının çarpımı, çarpanlara izdüşümlerin başlangıç topolojisini alır. $X$'in bir denklik bağıntısına göre bir bölüm uzayı, her noktayı sınıfına gönderen dönüşümün varış topolojisini alır.

::: check chk:tmap-initial-final
1. $X$ kümesi üzerinde bir $f \colon X \to \mathbb{R}$ dönüşümü olsun. $f$'nin başlangıç topolojisinin açık kümelerini betimleyin.
2. $f \colon \mathbb{R} \to \{ 0, 1 \}$, $x < 0$ için $f(x) = 0$ ve $x \ge 0$ için $f(x) = 1$ olan dönüşüm olsun. $f$'nin $\{ 0, 1 \}$ üzerindeki varış topolojisini bulun.
3. $X$ üzerinde boş bir dönüşüm ailesinin başlangıç topolojisi nedir? Boş bir ailenin varış topolojisi nedir?
:::
