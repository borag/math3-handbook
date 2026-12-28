---
title: Kapsayan ağaçların politopu
source: content/C7-combinatorial-optimization/03-paths-trees/05-spst-tree-polytope.md
source_hash: "6491746d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sekiz kasabanın haritacılarının elinde 31 km'lik bir en ucuz ağ var. Algoritma olmadan, bir sayfalık bir ispat istiyorlar. İşte bir tane. B, D, E, G ve H kasabalarının kendi aralarındaki yolları BE, BH, DE, DG ve EH'dir ve her biri 4 km'dir. Bir ağacın beş kasaba arasında en çok dört yolu olur. Öbür bütün yollar en az 5 km'dir. Bir ağacın yedi yolu vardır, dolayısıyla maliyeti en az $7 \cdot 5 - 4 \cdot 1 = 31$'dir.

Bu ispatta bir küme için bir sayı vardır: her yol 5 öder ve BDEGH kümesinin içindeki her yol 1 geri alır. *Her* en ucuz ağacın bu türden bir ispatı olduğunu ve Kruskal algoritmasının onu bulduğunu göreceğiz.

## Eşitsizlikler

Bu kısımda $G = (V, E)$, $n \ge 1$ köşeli bağlantılı bir çizgedir. Paralel ayrıtlara ve ilmeklere izin verilir. $U \subseteq V$ için $E[U]$, iki ucu da $U$'da olan ayrıtların kümesi olsun. $U$ boş değilse bir ormanın $E[U]$'da en çok $\lvert U \rvert - 1$ ayrıtı vardır. Bu, $U$ üzerindeki orman için @prop:tree-forest-edges önermesidir. Demek ki bir $T$ kapsayan ağacının $x = \chi^T$ geliş vektörü şunları sağlar:
$$ x \ge 0, \qquad x(E[U]) \le \lvert U \rvert - 1 \ \ (\emptyset \ne U \subsetneq V), \qquad x(E) = n - 1 . $$ {#eq:spst-tree-system}

::: theorem thm:spst-tree-polytope (Edmonds: kapsayan ağaç politopu) {lean="none: Mathlib has no polytopes of spanning trees; checked by the Go tests"}
$G$ bağlantılı bir çizge olsun. $G$'nin kapsayan ağaçlarının geliş vektörlerinin dışbükey örtüsü, @eq:spst-tree-system sisteminin $x \in \mathbb{R}^E$ çözümlerinin kümesidir. Buna **kapsayan ağaç politopu** (spanning tree polytope) denir.
:::

İspat, @eq:spst-tree-system üzerinde $\min cx$ probleminin dualine bakar. Dualde boş olmayan her $U$ kümesi için bir $z_U$ sayısı vardır. $U \ne V$ için kısıt, bir minimum probleminde $\le$ biçimindedir, dolayısıyla $z_U \le 0$ olur. $z_V$ sayısı serbesttir. Dual program şudur:
$$ \max \sum_U (\lvert U \rvert - 1) z_U \quad \text{kısıtlar:} \quad \sum_{U : \, e \in E[U]} z_U \le c_e \ \ (e \in E), \quad z_U \le 0 \ \ (U \ne V) . $$ {#eq:spst-tree-dual}
Haritacıların ispatında $z_V = 5$ ve $U = \{B, D, E, G, H\}$ için $z_U = -1$'dir. Öbür bütün sayılar 0'dır.

::: proof
$P$ dışbükey örtü ve $Q$ çözümlerin kümesi olsun. $P \subseteq Q$ olduğunu gördük. $n = 1$ ise $x(E) = 0$ ve $x \ge 0$ koşulları $x = 0$ olmasını zorunlu kılar, dolayısıyla $Q = P = \{0\}$ olur. $n \ge 2$ olsun. İki adımda, her gerçek $c$ için $\min \{cx : x \in Q\}$ değerine bir kapsayan ağaçla ulaşıldığını gösteririz. Sonra $Q \subseteq P$ olduğunu ispatlarız.

*Kruskal algoritmasından bir dual çözüm.* Önce $G$'de ilmek olmasın. Algoritma $f_1, \dots, f_{n-1}$ ayrıtlarını bu sırayla alsın; yani $c(f_1) \le \dots \le c(f_{n-1})$. $T$ bu ağaç olsun ve $U_i$, $f_1, \dots, f_i$ ayrıtlarıyla $f_i$'ye bağlanan köşelerin kümesi olsun. Demek ki $U_i$, $f_i$'nin iki küçük bileşeni birleştirerek oluşturduğu bileşendir. Her $U_i \ne V$ daha sonra daha büyük bir bileşenin parçası olur. $p(i)$, $U_i \subseteq U_j$ olan en küçük $j > i$ olsun. Şöyle alın:
$$ z_{U_{n-1}} = z_V = c(f_{n-1}), \qquad z_{U_i} = c(f_i) - c(f_{p(i)}) \ \ (i < n - 1), $$ {#eq:spst-kruskal-dual}
öbür bütün kümeler için de $z_U = 0$ alın. $p(i) > i$ olduğundan $i < n - 1$ için $z_{U_i} \le 0$ olur.

$e$ bir ayrıt ve $U_i$, $e$'nin iki ucunu da içeren ilk küme olsun. $U_i$'yi içeren ve $U_i$'nin kendisi olmayan kümeler $U_{p(i)}, U_{p(p(i))}, \dots, V$'dir. $U_j$ kümelerinden herhangi ikisi iç içe ya da ayrıktır, dolayısıyla başka hiçbir $U_j$, $e$'nin iki ucunu birden içermez. Toplam teleskopiktir:
$$ \sum_{U : \, e \in E[U]} z_U = \bigl( c(f_i) - c(f_{p(i)}) \bigr) + \bigl( c(f_{p(i)}) - c(f_{p(p(i))}) \bigr) + \dots + c(f_{n-1}) = c(f_i) . $$ {#eq:spst-tree-telescope}
$f_i$'li adımdan önce $e$'nin uçları farklı bileşenlerdeydi. Demek ki $e$'ye daha önce bakılmamıştı ya da $e = f_i$'dir. Algoritma ayrıtları maliyetlerinin sırasıyla alır. Dolayısıyla $c(f_i) \le c_e$ olur ve $z$ olurludur. $e = f_i$ için eşitlik vardır. $U_i$, $T$'nin ayrıtlarıyla bağlı olduğundan $T$ ağacının $E[U_i]$'de tam olarak $\lvert U_i \rvert - 1$ ayrıtı vardır. Demek ki
$$ c(T) = \sum_{e \in T} \ \sum_{U : \, e \in E[U]} z_U = \sum_U z_U \lvert T \cap E[U] \rvert = \sum_U (\lvert U \rvert - 1) z_U . $$
Zayıf dualite (@prop:pldy-duality) gereğince $\chi^T$, $Q$'da optimaldir ve $z$ dual programda optimaldir.

*İlmekler.* $e$, $v$'de bir ilmekse @eq:spst-tree-system, $U = \{v\}$ için $x_e = 0$ verir. Demek ki ilmekler $Q$'da hiçbir şeyi değiştirmez ve hiçbiri bir ağaçta değildir. (Dual programda $z_{\{v\}}$ sayısının çarpanı $\lvert U \rvert - 1 = 0$'dır. Bu sayıyı, $v$'deki ilmekler için yeterince negatif alın.)

*$Q \subseteq P$.* $P$ politopu, sonlu sayıda $ax \le \beta$ eşitsizliğinin çözüm kümesidir (@prop:cvxs-minkowski-weyl-bounded). Bunların her biri için, $c = -a$ ile birinci adım gereğince, $ax$'in $Q$ üzerindeki maksimumuna bir kapsayan ağaçla ulaşılır. Kapsayan ağaçlar $P$'dedir, dolayısıyla bu maksimum en çok $\beta$'dır. Demek ki her $x \in Q$, $P$'nin bütün eşitsizliklerini sağlar.
:::

İspat, bir taşla iki kuş vurur. Birincisi, Kruskal algoritmasının doğru olduğunu yeniden, bu kez bir sertifikayla gösterir. @thm:kruskal-correct teoreminin ispatı paralel ayrıtı olmayan çizgeler içindir ve paralel ayrıtlarla da aynıdır. İkincisi, ispatımız eşitsizliklerin tam bir listesini verir. @prop:pldy-linear-over-hull gereğince politopun köşeleri tam olarak $\chi^T$ vektörleridir. Maliyetler tam sayıysa @eq:spst-kruskal-dual sayıları da tam sayıdır. Demek ki @eq:spst-tree-system sistemi tümüyle dual tam sayılıdır (@def:pldy-tdi). Bu, @thm:pldy-edmonds-giles aracılığıyla teoreme giden ikinci bir yoldur.

::: example ex:spst-tree-dual (Harita)
Algoritma yolları BE, BH, DG, DE, AB, BC, CF sırasıyla alsın. Tablodaki kümeleri oluşturur.

| yol | maliyet | yeni küme | sonraki küme | $z_U$ |
| --- | --- | --- | --- | --- |
| BE | 4 | B, E | B, E, H | $4 - 4 = 0$ |
| BH | 4 | B, E, H | B, D, E, G, H | $4 - 4 = 0$ |
| DG | 4 | D, G | B, D, E, G, H | $4 - 4 = 0$ |
| DE | 4 | B, D, E, G, H | A, B, D, E, G, H | $4 - 5 = -1$ |
| AB | 5 | A, B, D, E, G, H | F dışında hepsi | $5 - 5 = 0$ |
| BC | 5 | F dışında hepsi | hepsi | $5 - 5 = 0$ |
| CF | 5 | hepsi | | $5$ |

Değer $4 \cdot (-1) + 7 \cdot 5 = 31$'dir. Bu, haritacıların ispatıdır. @fig:spst-tree-dual kümeleri bir ağaç olarak gösterir.
:::

::: figure fig:spst-tree-dual {fig=c7-spst-tree-dual width=0.95}
Haritada Kruskal algoritması ve dual çözümü. Solda: en ucuz ağacın ayrıtları kalındır ve kapalı eğri BDEGH kümesinin çevresindedir. Sağda: algoritmanın oluşturduğu kümeler, her biri kendisini içine alan kümenin altında ve $z_U$ sayılarıyla birlikte. Yalnızca iki sayı 0 değildir.
:::

Algoritmanın tamamı aşağıdadır. İki bileşeni birleştiren bir ayrıtın iki tarafı, ayrıtın maliyetini geri öder ve yeni küme bu maliyeti alır. Tek bir köşenin çarpanı 0'dır, bu yüzden program onu saklamaz.

```go file=examples/C7/paths/trees.go region=dual
for _, i := range order {
    e := edges[i]
    if &comp[e.U][0] == &comp[e.V][0] {
        continue // both ends are in the same component
    }
    for _, v := range []int{e.U, e.V} { // the two sets below the new one get their final numbers
        if at[v] >= 0 {
            t.Sets[at[v]].Times -= e.Cost
        }
    }
    set := append(append([]int{}, comp[e.U]...), comp[e.V]...)
    sort.Ints(set)
    for _, v := range set {
        comp[v], at[v] = set, len(t.Sets)
    }
    t.Edges, t.Sets = append(t.Edges, i), append(t.Sets, Cut{set, e.Cost})
}
```

::: pitfall pit:spst-tree-box (Tek tek ayrıtlar için sınırlar yetmez)
Yalnızca $0 \le x \le 1$ ve $x(E) = n - 1$ koşullarını kullanmak çekici gelir. Bir üçgen ve üçgenin bir köşesinden dördüncü bir köşeye giden bir ayrıt daha alın. Üçgenin üç ayrıtında $x = 1$, son ayrıtta $x = 0$ olsun. Bu vektör kısa sistemi sağlar ama bir kapsayan ağaç değildir. Üçgen için olan $x(E[U]) \le 2$ eşitsizliği onu dışlar.
:::

Sistemde $U$ kümeleri için $2^n - 2$ eşitsizlik vardır. Hiçbir program bunların hepsini yazmaz. Ama boş olmayan kümeler üzerinde $x(E[U]) - \lvert U \rvert$'nun en büyük değeri kesimlerle bulunabilir, dolayısıyla ayırma probleminin (@def:pldy-separation-problem) hızlı bir cevabı vardır. Eşitsizliklerin birçoğu gerekli değildir. @exr:spst-tree-facets hangilerinin gerekli olduğunu sorar.

::: check chk:spst-tree-polytope
1. $x$ vektörünün değeri BE, BH, EH, DG, AB, BC ve CF üzerinde 1, öbür yollar üzerinde 0'dır. Hangi eşitsizliği bozar?
2. FG yolu artık 4 km. Bir en ucuz ağaç ve iki kümeli bir dual çözüm bulun.
3. @eq:spst-tree-system içinde neden $x_e \le 1$ üst sınırı yoktur?
:::
