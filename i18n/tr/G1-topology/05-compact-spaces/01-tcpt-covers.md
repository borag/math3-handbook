---
title: Kompakt uzaylar
source: content/G1-topology/05-compact-spaces/01-tcpt-covers.md
source_hash: "43d7328c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:cpt-open-cover tanımındaki gibi, bir $X$ topolojik uzayının açık örtüsü, birleşimi $X$ olan açık kümelerden oluşan bir ailedir. Alt örtü, ailenin hâlâ örtü olan bir parçasıdır.

::: definition def:tcpt-compact (Kompakt uzay)
Bir $X$ topolojik uzayının her açık örtüsünün sonlu bir alt örtüsü varsa $X$ uzayına **kompakt** (compact) denir. $X$'in bir $K$ alt kümesi, alt uzay olarak kompakt ise kompakttır.
:::

::: lean def:tcpt-compact
:::

Metrik uzay için bu, @def:cpt-compact tanımıdır. $X$'in bir $K$ alt kümesi ancak ve ancak şu durumda kompakttır: $X$'in açık kümelerinden oluşan ve birleşimi $K$'yi içeren her ailenin, birleşimi $K$'yi içeren sonlu bir parçası vardır. Gerçekten de $K$ alt uzayının açık kümeleri, $X$'te açık olan $U$ için $U \cap K$ kümeleridir (@def:spq-subspace). Bu yüzden, @prop:cpt-intrinsic önermesindeki gibi, bir alt kümenin kompaktlığı onu çevreleyen uzaya bağlı değildir.

Bazı örnekler:

- Sonlu bir uzay kompakttır, çünkü yalnızca sonlu sayıda açık kümesi vardır. Aşikâr topolojili bir uzay gibi yalnızca sonlu sayıda açık kümesi olan her uzay da kompakttır.
- Ayrık bir uzay ancak ve ancak sonlu ise kompakttır: noktalar bir açık örtü oluşturur ve bu örtünün hiçbir öz parçası örtü değildir.
- Sonlu tümleyenler topolojisinde her $A$ alt kümesi kompakttır. $A$'nın bir açık örtüsünü ve bu örtünün $A$ ile kesişen bir $U$ kümesini alın. O zaman $A \setminus U$ sonludur ve örtünün sonlu sayıda başka kümesi onu kapsar.
- $[0, 1]$ aralığı @thm:cpt-heine-borel gereğince kompakttır, $\mathbb{R}$ ise kompakt değildir: $(-n, n)$ aralıkları onu örter ve bunların sonlu tanesi yalnızca sınırlı bir küme örter.
- Sorgenfrey doğrusunda $[0, 1]$ kümesi kompakt değildir. $n \ge 2$ için $[0, 1 - 1/n)$ kümeleri ve $[1, 2)$ kümesi açıktır ve $[0, 1]$ kümesini örter. $1$ noktası yalnızca $[1, 2)$ içindedir ve diğer kümelerin sonlu tanesi bir $(1 - 1/m, 1)$ aralığının hiçbir noktasını örtmez.

Tümleyenleri aldığımızda açık kümelerle yapılan örtüler kapalı kümelerden oluşan ailelere dönüşür. Bir kümeler ailesinin her sonlu parçasının kesişimi boş değilse ailenin sonlu kesişim özelliği vardır (@def:cpt-fip). @fig:tcpt-fip böyle bir aileyi gösteriyor.

::: figure fig:tcpt-fip {fig=g1-tcpt-fip width=0.75}
Bir diskin dört kapalı kümesi $F_1, \dots, F_4$. Bunların herhangi ikisi ve herhangi üçü kesişir, dördünün ortak noktası da boyalı noktadır. Kompakt bir uzayda, sonlu kesişim özelliği olan bir aile için bu her zaman olur.
:::

::: theorem thm:tcpt-fip (Kapalı kümelerle kompaktlık)
Bir $X$ topolojik uzayı ancak ve ancak şu durumda kompakttır: $X$'in kapalı kümelerinden oluşan ve sonlu kesişim özelliği olan her ailenin kesişimi boş değildir.
:::

::: proof
$\mathcal{F}$ kapalı kümelerden oluşan bir aile, $\mathcal{U}$ da bu kümelerin tümleyenlerinden oluşan aile olsun; tümleyenler açıktır. De Morgan kurallarına göre ancak ve ancak $\mathcal{U}$, $X$'i örterse $\bigcap \mathcal{F} = \varnothing$ olur. $\mathcal{F}$'nin sonlu bir parçasının kesişimi ancak ve ancak $\mathcal{U}$'nun karşılık gelen parçası $X$'i örterse boştur. Yani “her açık örtünün sonlu bir alt örtüsü vardır” önermesi, kesişimi boş olan her kapalı kümeler ailesinin kesişimi boş olan sonlu bir parçası olduğunu söyler. Bu, teoremin önermesinin karşıt tersidir.
:::

::: lean thm:tcpt-fip
:::

Örnek olarak, $\mathbb{R}$'nin $[n, \infty)$ kapalı kümelerinin sonlu kesişim özelliği vardır ve kesişimleri boştur. Bu, $\mathbb{R}$'nin kompakt olmadığının bir ispatı daha.

::: check chk:tcpt-covers
1. Sierpiński uzayı kompakt mıdır? Sonlu tümleyenler topolojili $\mathbb{N}$ kompakt mıdır?
2. $\mathbb{R}$'nin alt uzayı olarak $\mathbb{Z}$'nin kompakt olmadığını gösterin.
3. @thm:tcpt-fip teoremini kullanarak kompakt bir uzayda boş olmayan kapalı kümelerin her azalan $F_1 \supseteq F_2 \supseteq \cdots$ dizisinin kesişiminin boş olmadığını gösterin.
:::
