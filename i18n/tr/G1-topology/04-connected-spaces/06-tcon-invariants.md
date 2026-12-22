---
title: Bağlantılılık bir değişmez olarak
source: content/G1-topology/04-connected-spaces/06-tcon-invariants.md
source_hash: "21f12aa6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Homeomorfizma, açık kümelerle tanımlanan her özelliği korur. Bu yüzden bağlantılılık, yol bağlantılılık, bileşen sayısı ve yerel bağlantılılık topolojik özelliklerdir. Uzayları birbirinden ayırırlar ve çoğu zaman bunu bir nokta çıkarıldıktan sonra yaparlar.

N3, bağlantılı bir $X$ metrik uzayının kesim noktasını, $X \setminus \{ p \}$ kümesinin bağlantılı olmadığı bir $p$ noktası olarak tanımlar (@def:mcon-cut-point). Bu tanım ve @prop:mcon-cut-points, her topolojik uzayda aynı ispatla geçerlidir, çünkü ispat yalnızca homeomorfizmaları ve bağlantılı kümelerin görüntülerini kullanır. Bir $h \colon X \to Y$ homeomorfizması, $X \setminus \{ p \}$ kümesinden $Y \setminus \{ h(p) \}$ kümesi üzerine bir homeomorfizmaya kısıtlanır ve bu iki uzayın bileşen sayısı aynıdır.

N3 bu yolla $\mathbb{R}$ ile $\mathbb{R}^2$'nin homeomorf olmadığını gösterir (@ex:mcon-line-plane). Aynı fikir bir noktanın yakınında kullanılırsa daha fazlasını verir.

::: proposition prop:tcon-r-r2 (Doğrunun ve düzlemin açık kümeleri)
$n \ge 2$ olsun. $\mathbb{R}$'nin boş olmayan hiçbir açık alt kümesi, $\mathbb{R}^n$'nin bir açık alt kümesine homeomorf değildir.
:::

::: proof
$U \subseteq \mathbb{R}$ açık ve boş olmayan bir küme olsun ve $h \colon U \to V$, $\mathbb{R}^n$'nin açık bir $V$ kümesi üzerine bir homeomorfizma olsun. $p \in U$ alın. $V$ kümesi, $h(p)$ çevresinde açık bir $B$ yuvarı içerir. $W = h^{-1}(B)$ kümesi $U$ içinde açıktır, dolayısıyla $\mathbb{R}$ içinde de açıktır. Ayrıca $B$'nin sürekli $h^{-1}$ dönüşümü altındaki görüntüsü olduğu için bağlantılıdır. Demek ki $W$, $p$ çevresinde açık bir aralıktır ve $W \setminus \{ p \}$ bağlantılı değildir. $h$ dönüşümü, $W \setminus \{ p \}$ kümesinden $B \setminus \{ h(p) \}$ kümesi üzerine bir homeomorfizmaya kısıtlanır. Bu küme @ex:mcon-line-plane içindeki akıl yürütmeyle yol bağlantılıdır, dolayısıyla bağlantılıdır; bu ise yanlıştır.
:::

Demek ki bir uzayın bir noktanın yakınındaki boyutu, en azından $1$ ile $n \ge 2$ arasındaki fark, bağlantılılıkla görülebilir. $2$ ile $3$ arasında bu araç yetmez: bir nokta ya da sonlu sayıda nokta çıkarmak $\mathbb{R}^2$ ve $\mathbb{R}^3$'ü bağlantılı bırakır. G5'teki temel grup bunları ayırır: düzlemde çıkarılan noktanın çevresindeki bir ilmek bir noktaya büzülemez, uzayda ise büzülebilir.

Yaylardan oluşan uzaylarda sayım yapabiliriz. Her $k$ için, $X \setminus \{ p \}$ kümesinin tam olarak $k$ bileşeni olduğu $p$ noktalarını sayın. Homeomorfizma bu sayıların her birini korur. @fig:tcon-cut-points içindeki resim böyle dört uzayın noktalarını işaretler. Doğru parçasında $k = 1$ olan iki nokta vardır, öteki bütün noktalarda $k = 2$'dir. Y harfinde $k = 3$ olan tek bir nokta vardır. Sekiz rakamında $k = 2$ olan tek bir nokta vardır ve teta eğrisinde hiç kesim noktası yoktur. Dolayısıyla bu dört uzaydan hiçbir ikisi homeomorf değildir.

::: figure fig:tcon-cut-points {fig=g1-tcon-cut-points width=1}
Yaylardan oluşan dört uzay ve işaretli bir nokta çıkarıldığında kalan bileşen sayısı: (a) bir doğru parçası, (b) Y harfi, (c) sekiz rakamı, (d) teta eğrisi. (b), (c) ve (d) uzaylarında bir yayın işaretsiz bir noktasında bu sayı sırasıyla $2$, $1$ ve $1$'dir.
:::

Teta eğrisinin de çemberin de kesim noktası yoktur. İki nokta çıkarın: bazı çiftler teta eğrisini bağlantılı bırakır, her çift ise çemberi ikiye ayırır (@exr:tcon-interval-square).

::: check chk:tcon-invariants
1. $[0, 1)$ ile $(0, 1)$'in homeomorf olmadığını gösterin.
2. L ve O harflerinin homeomorf olmadığını gösterin.
3. $\mathbb{R}$ ile $[0, 1]$'in homeomorf olmadığını gösterin.
:::
