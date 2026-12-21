---
title: Çarpımlar
source: content/G1-topology/03-subspaces-products-quotients/02-spq-products.md
source_hash: "4f409d68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlem $\mathbb{R} \times \mathbb{R}$ çarpımıdır ve açık kümeleri açık dikdörtgenlerin birleşimleridir. Genel olarak, $X$ ve $Y$ uzayları için $U$ kümesi $X$'te açık, $V$ kümesi $Y$'de açık olmak üzere $U \times V$ kümeleri, @thm:tsp-basis-criterion gereğince $X \times Y$ üzerinde bir taban oluşturur. Çünkü bu kümeler $X \times Y$'yi örter ve
$$ (U \times V) \cap (U' \times V') = (U \cap U') \times (V \cap V') . $$
Bu kümelerin ürettiği topoloji, $X \times Y$'nin çarpım topolojisidir. Çarpanlardan oluşan bir aile için bu topolojiyi izdüşümlerle tanımlarız.

::: definition def:spq-product (Çarpım topolojisi)
$(X_i)_{i \in I}$ topolojik uzayların bir ailesi olsun. $\prod_{i \in I} X_i$, her $i$ için $x_i \in X_i$ olan $x = (x_i)_{i \in I}$ ailelerinin kümesi olsun ve $p_j(x) = x_j$ izdüşümler olsun. $p_j$ izdüşümlerinin başlangıç topolojisine **çarpım topolojisi** (product topology) denir. Alt tabanı, $U_j$ kümesi $X_j$'de açık olmak üzere $p_j^{-1}(U_j)$ kümelerinin ailesidir.
:::

::: lean def:spq-product
:::

Alt taban kümelerinin sonlu bir kesişimi, her $U_i$'nin açık olduğu ve sonlu sayıda $i$ dışında $U_i = X_i$ olduğu bir $\prod_i U_i$ kümesidir. Bu kümeler bir taban oluşturur. Yani @fig:spq-product-basis içindeki (b) resminde olduğu gibi, bir temel açık küme sonlu sayıda koordinatı kısıtlar ve ötekileri serbest bırakır. İki çarpan için taban, $U \times V$ kümelerinin ailesidir, bu yüzden tanım yukarıdakiyle uyuşur.

::: figure fig:spq-product-basis {fig=g1-spq-product-basis width=0.95}
(a) Düzlemde $p$ çevresindeki açık bir $U \times V$ dikdörtgeni, $p$ çevresindeki bir dairenin içinde kalır ve daha küçük bir daire içerir. Bu yüzden dikdörtgenler ve daireler aynı açık kümeleri verir. (b) $\mathbb{R}^\omega$ içindeki bir $x$ noktası, $\mathbb{R}$'nin her kopyası üzerinde bir nokta olarak çizilmiştir. $x$ çevresindeki bir temel açık küme, $1$, $2$ ve $4$ koordinatlarını aralıklarla kısıtlar, ötekileri serbest bırakır.
:::

Metrik uzaylarda çarpım topolojisi, çarpım metriğinin topolojisidir. $X \times Y$ içinde $d_\infty$ metriğinin yuvarı (@def:ms-product-metric) iki yuvarın çarpımıdır: $B(x, r) \times B(y, r)$. Bu yüzden $d_\infty$'nin her açık kümesi $U \times V$ temel kümelerinin birleşimidir. Tersine, her $U \times V$ kümesi $d_\infty$ için açıktır. Böylece olağan topolojisiyle $\mathbb{R}^n$, $\mathbb{R}$'nin $n$ kopyasının çarpımıdır.

İzdüşümler tanım gereği süreklidir ve başlangıç topolojisi @thm:tmap-initial-universal içindeki evrensel özelliğe sahiptir.

::: theorem thm:spq-product-universal (Çarpıma giden dönüşümler)
Bir $f \colon Z \to \prod_i X_i$ dönüşümü, ancak ve ancak her $f_i = p_i \circ f$ koordinatı sürekli ise süreklidir.
:::

::: lean thm:spq-product-universal
:::

Yani $\mathbb{R}^n$'ye giden bir dönüşüm, $n$ koordinatı sürekliyse süreklidir. $f \colon Z \to X$ ve $g \colon Z \to Y$ sürekliyse $z \mapsto (f(z), g(z))$ de süreklidir. $f \colon X \to X'$ ve $g \colon Y \to Y'$ sürekliyse $f \times g \colon (x, y) \mapsto (f(x), g(y))$ de süreklidir, çünkü koordinatları $f \circ p_1$ ve $g \circ p_2$'dir. $X \to X \times X$, $x \mapsto (x, x)$ köşegen dönüşümü bir gömmedir: görüntü üzerindeki tersi $p_1$'in kısıtlamasıdır.

Kapanışlar ve izdüşümler de iyi davranır.

::: proposition prop:spq-product-closure (Çarpımda kapanışlar)
$A_i \subseteq X_i$ alt kümeleri için $\prod_i A_i$ kümesinin çarpımdaki kapanışı $\prod_i \overline{A_i}$ kümesidir. Özel olarak, kapalı kümelerin çarpımı kapalıdır.
:::

::: lean prop:spq-product-closure
:::

@exr:spq-product-closure alıştırması bunu ispatlar. İzdüşümler açık kümeleri açık kümelere gönderir.

::: proposition prop:spq-projection-open (İzdüşümler açıktır)
Her $p_j \colon \prod_i X_i \to X_j$ izdüşümü bir açık dönüşümdür.
:::

::: proof
Görüntüler birleşimleri korur, bu yüzden bir $W = \prod_i U_i$ temel açık kümesini almak yeter. Bir $U_i$ boşsa $W$ boştur. Aksi hâlde $p_j(W) = U_j$ olur ve bu açıktır.
:::

::: lean prop:spq-projection-open
:::

İzdüşümlerin kapalı dönüşüm olması gerekmez: düzlemdeki $\{ xy = 1 \}$ kapalı kümesinin izdüşümü $\mathbb{R} \setminus \{ 0 \}$ kümesidir (@ex:tmap-projection). Bir çarpım üzerinde ikinci bir topoloji de doğaldır.

::: definition def:spq-box (Kutu topolojisi)
$\prod_i X_i$ üzerinde **kutu topolojisi** (box topology), her $U_i$ kümesi $X_i$'de açık olmak üzere tüm $\prod_i U_i$ kümelerinin oluşturduğu tabana sahip topolojidir.
:::

::: lean def:spq-box
:::

Kutu topolojisi çarpım topolojisinden daha incedir ve $I$ sonluysa ikisi aynıdır. Sonsuz çarpımlarda kutu topolojisinin çok fazla açık kümesi vardır ve evrensel özellik bozulur. $\mathbb{R}^\omega$, $\mathbb{R}$'nin sayılabilir sonsuz sayıda kopyasının çarpımı, yani gerçek sayı dizilerinin kümesi olsun.

::: proposition prop:spq-box-fails (Köşegen dönüşüm ve kutu topolojisi)
$d \colon \mathbb{R} \to \mathbb{R}^\omega$, $d(t) = (t, t, t, \dots)$ dönüşümü çarpım topolojisi için süreklidir, kutu topolojisi için sürekli değildir.
:::

::: proof
$d$'nin her koordinatı birim dönüşümdür, bu yüzden $d$, @thm:spq-product-universal gereğince çarpım topolojisi için süreklidir. $B = \prod_{n \ge 1} (-1/n, 1/n)$ kutusu kutu topolojisinde açıktır ve $d(0)$ noktasını içerir. $t \ne 0$ için $n > 1/|t|$ alın. O zaman $t \notin (-1/n, 1/n)$ olur, dolayısıyla @fig:spq-box içindeki resimde olduğu gibi $d(t) \notin B$ olur. Böylece $d^{-1}(B) = \{ 0 \}$ olur ve bu küme $\mathbb{R}$'de açık değildir.
:::

::: figure fig:spq-box {fig=g1-spq-box width=0.95}
$\mathbb{R}^\omega$ içindeki $\prod_n (-1/n, 1/n)$ kutusu, her $n$ koordinatı için bir aralık. $d(0.3) = (0.3, 0.3, \dots)$ noktası ilk üç aralıkta yer alır ve $n = 4$'te kutudan çıkar. $t \ne 0$ olan her $d(t)$ bir $n$'de kutudan çıkar.
:::

$d$'nin koordinatları süreklidir, bu yüzden kutu topolojisi evrensel özelliğe sahip değildir. Kutu topolojisi daha basit görünse de doğru topolojinin çarpım topolojisi olmasının nedeni budur. Bölüm 9 ikinci bir neden ekler: kompakt uzayların çarpımları çarpım topolojisinde kompakttır.

::: check chk:spq-products
1. Açık kümeleri $\varnothing$, $\{ 1 \}$ ve $\{ 0, 1 \}$ olan Sierpiński uzayı $S$ için $S \times S$ çarpımının temel açık kümelerini betimleyin.
2. $\mathbb{R} \times \mathbb{R} \to \mathbb{R}$ toplama dönüşümünün çarpım topolojisi için sürekli olduğunu gösterin.
3. $\{ (x_n) \in \mathbb{R}^\omega : |x_n| < 1 \text{ her } n \text{ için} \}$ kümesi çarpım topolojisinde açık mıdır? Kutu topolojisinde?
:::
