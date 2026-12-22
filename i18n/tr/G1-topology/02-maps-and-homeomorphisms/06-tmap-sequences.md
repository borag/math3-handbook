---
title: Diziler ve süreklilik
source: content/G1-topology/02-maps-and-homeomorphisms/06-tmap-sequences.md
source_hash: "6843fa7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayda bir dönüşüm, ancak ve ancak dizilerin limitlerini koruduğunda süreklidir (@prop:mcont-sequential). Bir topolojik uzayda bu önermenin yalnızca bir yarısı geçerli kalır.

::: proposition prop:tmap-sequential (Sürekli dönüşümler limitleri korur)
$f \colon X \to Y$ dönüşümü $x$ noktasında sürekli olsun ve $X$ içinde $x_n \to x$ olsun (@def:tsp-convergence). O zaman $f(x_n) \to f(x)$ olur.
:::

::: proof
$V$, $f(x)$ noktasının bir komşuluğu olsun. $x$ noktasının öyle bir $U$ komşuluğu vardır ki $f(U) \subseteq V$ olur. Öyle bir $N$ vardır ki $n \ge N$ için $x_n \in U$ olur. O zaman $n \ge N$ için $f(x_n) \in V$ olur.
:::

::: lean prop:tmap-sequential
:::

Karşıtı bozulur. Tersin N3'teki ispatı, bir noktanın etrafındaki $1/n$ yarıçaplı yuvarları kullanır. Bunlar, noktaya doğru küçülen sayılabilir bir komşuluk ailesidir. Bazı uzaylarda böyle bir aile yoktur.

::: example ex:tmap-cocountable (Limitleri koruyan ama sürekli olmayan bir dönüşüm)
$\mathbb{R}_c$, sayılabilir tümleyenler topolojisiyle donatılmış $\mathbb{R}$ olsun. $\mathbb{R}_d$ ise ayrık topolojiyle donatılmış $\mathbb{R}$ olsun. @prop:tsp-cocountable-sequences gereğince, bir dizi $\mathbb{R}_c$ içinde ancak ve ancak belli bir yerden sonra bütün $n$ için $x_n = x$ olduğunda $x$ noktasına yakınsar. $\mathbb{R}_d$ içinde de aynısı geçerlidir, çünkü $\{ x \}$, $x$ noktasının bir komşuluğudur. Bu yüzden $\mathbb{R}_c \to \mathbb{R}_d$ birim dönüşümü bütün limitleri korur. Ama sürekli değildir: $\{ 0 \}$ kümesi $\mathbb{R}_d$ içinde açıktır, $\mathbb{R}_c$ içinde ise açık değildir, çünkü tümleyeni sayılabilir değildir.
:::

@fig:tmap-sequential içindeki resim, $x_n = 1/n$ dizisinin $\mathbb{R}_c$ içinde neden $0$'a yakınsamadığını gösterir: $x_n$ noktaları dışındaki bütün noktaların kümesi açıktır, $0$ noktasını içerir ve hiçbir $x_n$ noktasını içermez.

::: figure fig:tmap-sequential {fig=g1-tmap-sequential width=0.95}
Üstte: sayılabilir tümleyenler topolojisindeki doğru. Kalın çizilen $U = \mathbb{R} \setminus \{ x_1, x_2, \dots \}$ kümesi açıktır ve $0$ noktasını içerir, bu yüzden $x_n = 1/n$ dizisi $0$ noktasına yakınsamaz. Altta: $\{ 0 \}$ kümesinin açık olduğu ayrık doğru. Birim dönüşüm limitleri korur ve $\{ 0 \}$ kümesinin ters görüntüsü açık değildir.
:::

Buradan iki yol ilerler. Bölüm 6, bir metrik uzayda olduğu gibi her noktanın yakınsamayı test eden sayılabilir bir komşuluk ailesi olduğunda tersin geçerli olduğunu gösterir. Bölüm 8 dizilerin yerine, herhangi bir yönlendirilmiş kümeyle indekslenen ağları koyar; ağlarla ters her uzayda geçerlidir.

::: check chk:tmap-sequences
1. $X$ ayrık topolojiye sahip olsun. $X$ içindeki hangi diziler yakınsar? $X$'ten herhangi bir uzaya giden her dönüşümün dizilerin limitlerini koruduğunu gösterin.
2. $\mathbb{R}_c$'den herhangi bir uzaya giden her dönüşümün dizilerin limitlerini koruduğunu gösterin.
:::
