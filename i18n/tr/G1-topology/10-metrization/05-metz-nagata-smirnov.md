---
title: Nagata-Smirnov teoremi
source: content/G1-topology/10-metrization/05-metz-nagata-smirnov.md
source_hash: "9cd1a715"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Urysohn teoremi sayılabilir bir taban ister. Bir metrik uzayın, sayılamaz olabilen ama yine de daha zayıf bir anlamda sayılabilir olan bir tabanı vardır: bu taban, sayılabilir sayıda yerel sonlu ailenin birleşimidir.

::: definition def:metz-sigma-locally-finite ($\sigma$-yerel sonlu aile)
Bir uzayın alt kümelerinden oluşan bir aileye, sayılabilir sayıda yerel sonlu ailenin birleşimi olduğunda **σ-yerel sonlu** (σ-locally finite) denir.
:::

::: lean def:metz-sigma-locally-finite
:::

Sayılabilir bir $\{ A_1, A_2, \dots \}$ ailesi σ-yerel sonludur, çünkü tek kümeli her $\{ A_n \}$ ailesi yerel sonludur. Bu yüzden ikinci sayılabilir bir uzayın σ-yerel sonlu bir tabanı vardır.

::: proposition prop:metz-metric-basis (Metrik uzayların tabanları)
Metriklenebilir bir uzayın σ-yerel sonlu bir tabanı vardır.
:::

::: proof
Uyumlu bir metrik seçin. Her $n \ge 1$ için $1/n$ yarıçaplı yuvarlar $X$'i örter ve @thm:metz-stone gereğince bu örtünün yerel sonlu bir $\mathcal{B}_n$ açık inceltmesi vardır. $\mathcal{B}$, $\mathcal{B}_n$ ailelerinin birleşimi olsun. $W$ açık olsun, $x \in W$ alın ve $B(x, 2/n) \subseteq W$ olacak biçimde $n$ seçin. $\mathcal{B}_n$ içinde $x$'i içeren bir $V$ vardır ve bir $y$ için $V \subseteq B(y, 1/n)$ olur. $V$'nin her noktasının $x$'e uzaklığı $2/n$'den küçüktür, dolayısıyla $x \in V \subseteq W$ olur. Demek ki $\mathcal{B}$ bir tabandır.
:::

## Teorem

::: theorem thm:metz-nagata-smirnov (Nagata-Smirnov metriklenebilirlik teoremi)
Bir uzay, ancak ve ancak regülerse ve σ-yerel sonlu bir tabanı varsa metriklenebilirdir.
:::

Bir yön @prop:metz-metric-basis önermesidir; regülerlik @prop:metz-necessary önermesinden gelir. Diğer yön için $X$, her $\mathcal{B}_n$ yerel sonlu olmak üzere bir $\mathcal{B} = \bigcup_n \mathcal{B}_n$ tabanı olan regüler bir uzay olsun. İspat, @thm:metz-urysohn ispatını izler ve üç adımdan oluşur.

1. $X$'in her açık kümesi sayılabilir sayıda kapalı kümenin birleşimidir ve $X$ normaldir. İspat, sayılabilir birleşimler yerine yerel sonlu kapalı küme ailelerinin birleşimleri alınarak @thm:sax-lindelof-normal ispatının aynısıdır. @lem:metz-closure-union bu birleşimlerin kapalı kalmasını sağlar.
2. Her $B \in \mathcal{B}_n$ için, pozitif olduğu noktaların kümesi tam olarak $B$ olan sürekli bir $f_B \colon X \to [0, 1/n]$ vardır.
3. $J = \mathcal{B}$ olsun ve $X$'i $F(x) = (f_B(x))_{B \in J}$ ile $[0, 1]^J$'ye gönderin. $[0, 1]^J$ üzerine $\rho(s, t) = \sup_{B \in J} |s_B - t_B|$ metriğini verin. Yerel sonluluk ve $1/n$ sınırı, $F$'yi $\rho$ için sürekli yapar. @lem:metz-embedding içindeki argüman da onu bir gömme yapar.

$\rho$ metriği, $[0, 1]^J$'ye çarpım topolojisinden daha ince bir topoloji verir. $J$ sayılabilir olduğunda çarpım topolojisi metriklenebilirdir ve 3. adım onu kullanabilir. Ama $J$ sayılamaz olduğunda @prop:metz-uncountable-product gereğince metriklenebilir değildir. Ayrıntıları Munkres, Kısım 40 veriyor.

## Bing teoremi ve Smirnov teoremi

Her noktanın, ailenin en çok bir kümesiyle kesişen bir komşuluğu varsa aileye *ayrık* denir. Rudin'in @thm:metz-stone ispatı, kümeleri birbirinden $2^{-n}$'den fazla uzak olan $\{ V_{\alpha, n} \}_\alpha$ aileleri verir. Böyle bir aile ayrıktır ve @prop:metz-metric-basis ispatıyla birlikte σ-ayrık bir taban verir. Bing 1951'de karşıtını ispatladı.

::: theorem thm:metz-bing (Bing metriklenebilirlik teoremi)
Bir uzay, ancak ve ancak regülerse ve sayılabilir sayıda ayrık ailenin birleşimi olan bir tabanı varsa metriklenebilirdir.
:::

Ayrık bir aile yerel sonludur. Bu yüzden Bing koşulu Nagata ve Smirnov koşulundan daha güçlüdür ve iki teorem aynı uzay sınıfını verir. Üçüncü teorem, yerel metriklerden bir metrik kurar.

::: definition def:metz-locally-metrizable (Yerel metriklenebilir uzay)
Her noktasının, alt uzay olarak metriklenebilir bir açık komşuluğu varsa uzaya *yerel metriklenebilir* denir.
:::

::: lean def:metz-locally-metrizable
:::

::: theorem thm:metz-smirnov (Smirnov metriklenebilirlik teoremi) {lean="none: this library has only one direction, that a metrizable space has these properties, not the converse"}
Parakompakt bir Hausdorff uzayı, ancak ve ancak yerel metriklenebilirse metriklenebilirdir.
:::

::: proof
Metriklenebilir bir uzay yerel metriklenebilirdir. Karşıtı için $X$ parakompakt Hausdorff ve yerel metriklenebilir olsun. Metriklenebilir açık kümeler $X$'i örter. $\mathcal{C}$ yerel sonlu bir açık inceltme olsun. Her $C \in \mathcal{C}$ metriklenebilir bir açık kümede yer alır, dolayısıyla metriklenebilirdir ve bir $d_C$ metriği vardır. $m \ge 1$ için $\mathcal{A}_m$, $C \in \mathcal{C}$ ve $y \in C$ olmak üzere bütün $B_C(y, 1/m)$ yuvarlarından oluşan, $X$'in örtüsü olsun. Bu yuvarlar $C$ içinde açıktır, dolayısıyla $X$ içinde açıktır. $\mathcal{D}_m$, $\mathcal{A}_m$'nin yerel sonlu bir açık inceltmesi ve $\mathcal{D}$ da $\mathcal{D}_m$ ailelerinin birleşimi olsun. O zaman $\mathcal{D}$ σ-yerel sonludur.

$\mathcal{D}$ bir tabandır. $W$ açık olsun ve $x \in W$ alın. $\mathcal{C}$ içinde $x$'i içeren yalnızca sonlu sayıda $C_1, \dots, C_k$ kümesi vardır. Her $l$ için $W \cap C_l$ kümesi $C_l$ içinde açıktır, dolayısıyla $B_{C_l}(x, \varepsilon_l) \subseteq W$ olacak biçimde bir $\varepsilon_l > 0$ vardır. Bütün $l$ için $2/m < \varepsilon_l$ olacak biçimde $m$ seçin. $\mathcal{D}_m$ içinde $x$'i içeren bir $D$ vardır ve bir $C$ ile $y$ için $D \subseteq B_C(y, 1/m)$ olur. O zaman $x \in C$ olur, yani bir $l$ için $C = C_l$ ve $D \subseteq B_{C_l}(x, 2/m) \subseteq W$ elde edilir. @thm:metz-paracompact-normal gereğince $X$ normaldir, dolayısıyla regülerdir ve @thm:metz-nagata-smirnov onun metriklenebilir olduğunu gösterir.
:::

@fig:metz-theorems içindeki resim bu bölümdeki dört metriklenebilirlik teoremini bir araya getiriyor.

::: figure fig:metz-theorems {fig=g1-metz-theorems width=0.95}
Bir metriğe giden dört yol. Urysohn sayılabilir bir taban, Nagata ve Smirnov σ-yerel sonlu bir taban, Bing σ-ayrık bir taban ister ve her biri regülerlik de ister. Smirnov'un yerel teoremi parakompaktlık ve yerel metrikler ister. Son üç koşul her metriklenebilir uzayda da sağlanır.
:::

## Uzun doğru

@thm:metz-smirnov içindeki parakompaktlık gereklidir. $L = [0, \omega_1) \times [0, 1)$ olsun ve sözlük sıralamasını alın: $\alpha < \beta$ ise ya da $\alpha = \beta$ ve $s < t$ ise $(\alpha, s) < (\beta, t)$ olur. Sıralama topolojisiyle $L$ uzayına uzun doğru denir. $L$, her sayılabilir ordinal için bir $[0, 1)$ kopyasının uç uca eklenmesiyle oluşur (@fig:metz-long-line).

::: figure fig:metz-long-line {fig=g1-metz-long-line width=1.0}
Uzun doğru: her sayılabilir ordinal için sırayla bir $[0, 1)$ kopyası. Her nokta bir $(\alpha + 1, 0)$ noktasının altındadır ve $(\alpha + 1, 0)$ altındaki noktalar bir $[0, 1)$ kopyası oluşturur. $(\alpha, 0)$ noktaları $[0, \omega_1)$'in kapalı bir kopyasını oluşturur ve $L$ içinde üst sınırları yoktur.
:::

::: proposition prop:metz-long-line (Uzun doğru)
$L$ uzun doğrusu Hausdorff ve yerel metriklenebilirdir. Metriklenebilir değildir, dolayısıyla parakompakt da değildir.
:::

::: proof
$L$ içinde $p < q$ olsun. Aralarında bir $r$ varsa $r$'nin altındaki ve üstündeki ışınlar $p$ ile $q$'yü ayırır. Yoksa $q$'nün altındaki ve $p$'nin üstündeki ışınlar ayırır. Böylece $L$ Hausdorff'tur. Her nokta, bir $(\alpha + 1, 0)$ noktasının altındaki noktalardan oluşan açık kümede yer alır ve @exr:metz-long-line bu kümenin $[0, 1)$'e homeomorf olduğunu gösterir. Böylece $L$ yerel metriklenebilirdir.

$(\alpha, 0)$ noktalarının $S$ kümesi kapalıdır: tümleyeni, $(\alpha, 0)$ ile $(\alpha + 1, 0)$ arasındaki açık aralıkların birleşimidir. Alt uzay topolojisiyle $S$, $(\alpha, 0) \mapsto \alpha$ dönüşümü ile $[0, \omega_1)$'e homeomorftur. $[0, \omega_1)$ uzayı metriklenebilir değildir (Kısım 1), dolayısıyla $S$ de değildir ve $L$ de değildir. @thm:metz-smirnov gereğince $L$ parakompakt değildir.
:::

Aynı argüman $[0, \omega_1)$'in parakompakt olmadığını gösterir. $\alpha$ sayılabilir olmak üzere her $[0, \alpha]$ aralığı açık, kompakt ve Hausdorff'tur. Sayılabilirdir ve birinci sayılabilirdir (@exr:sax-well-ordered-1c), dolayısıyla noktalarının komşuluk tabanları birlikte sayılabilir bir taban oluşturur ve @exr:metz-compact gereğince metriklenebilirdir. Demek ki $[0, \omega_1)$ yerel metriklenebilirdir ve metriklenebilir değildir. Uzun doğru, her noktasının yakınında $\mathbb{R}$'nin bir aralığına benzeyen ama yine de metriklenebilir olmayan bir uzayın standart örneğidir. Manifold tanımındaki (@def:ury-manifold) ikinci sayılabilirlik koşulu onu dışarıda bırakır.

::: check chk:metz-nagata-smirnov
1. $\mathbb{R}$'nin bütün tek elemanlı kümelerinden oluşan aile ayrık mıdır? $\mathbb{R}$ içinde σ-yerel sonlu mudur?
2. Sayılamaz bir ayrık uzayın σ-yerel sonlu bir tabanını verin.
3. İki orijinli doğruda @thm:metz-smirnov içindeki koşullardan hangisi sağlanmaz?
:::
