---
title: Kesim köşeleri ve bloklar
source: content/D3-graph-theory/01-graph-connectivity/02-kcon-blocks.md
source_hash: "fead2a42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çıkarılınca çizgeyi bağlantısız yapan köşeler, çizgeyi daha iyi bağlantılı parçalara ayırır ve bu parçalar bir ağaç biçiminde birbirine oturur. Tek bir derinlik öncelikli arama hepsini bulur.

## Kesim köşeleri ve bloklar

::: definition def:kcon-cut-vertex (Kesim köşesi)
$G - v$ çizgesinin bileşen sayısı $G$'ninkinden fazlaysa $G$ çizgesinin $v$ köşesine bir **kesim köşesi** (cut vertex) denir.
:::

::: lean def:kcon-cut-vertex
:::

Kesim köşesi, [[bridge|köprü]]nün (@def:bridge) köşe biçimidir. $uv$ bir köprüyse ve $\deg u \ge 2$ ise $u$ bir kesim köşesidir. Ancak bir köşeyi ortak kullanan iki üçgenin bir kesim köşesi vardır ve hiç köprüsü yoktur.

::: definition def:kcon-block (Blok)
$G$ çizgesinin, kendi kesim köşesi olmayan maksimal bağlantılı bir $B$ alt çizgesine $G$'nin bir **blok**u (block) denir. Maksimal demek, $G$'nin kesim köşesi olmayan ve $B$'yi içeren daha büyük bir bağlantılı alt çizgesi yoktur demektir.
:::

::: lean def:kcon-block
:::

En az üç köşeli bir blok 2-bağlantılıdır, iki köşeli bir blok bir köprüdür, tek köşeli bir blok da yalıtılmış bir köşedir. @fig:kcon-blocks beş bloklu bir çizgeyi gösteriyor.

::: figure fig:kcon-blocks {fig=d3-kcon-blocks width=0.9}
On iki köşeli ve beş bloklu bir çizge: $B_1$ üçgeni, $c, d, e, f$ üzerindeki 2-bağlantılı $B_2$ bloku, $B_3 = eg$ köprüsü, $B_4$ 4-döngüsü ve $B_5$ üçgeni. Kesim köşeleri $c$, $e$ ve $g$ içi boş çizilmiştir.
:::

Her ayrıt bir blokta bulunur ve sıradaki önerme bu blokun tek olduğunu gösterir.

::: proposition prop:kcon-blocks-meet (İki blok en çok bir köşede kesişir) {lean="none: Mathlib has no blocks of a graph; a block library over subgraphs is a long proof"}
$G$'nin farklı iki bloku $B_1$ ve $B_2$ en çok bir köşeyi ortak kullanır. Bir $v$ köşesini ortak kullanıyorlarsa $v$, $G$'nin bir kesim köşesidir. Tersine, $G$'nin her kesim köşesi en az iki blokta bulunur.
:::

::: proof
Önce bir not. $H_1$ ve $H_2$ kesim köşesi olmayan bağlantılı alt çizgeler olsun. En az iki köşeyi ortak kullanıyorlarsa $H_1 \cup H_2$ bağlantılıdır ve kesim köşesi yoktur. Gerçekten, her $w$ köşesi için $H_1 - w$ ve $H_2 - w$ bağlantılıdır ve bir köşeyi ortak kullanır.

$B_1$ ve $B_2$ iki köşeyi ortak kullanıyorsa nota göre $B_1 \cup B_2$ bağlantılıdır ve kesim köşesi yoktur. Maksimallik gereğince $B_1 = B_1 \cup B_2 = B_2$ olur, bu bir çelişkidir.

Şimdi $B_1$ ve $B_2$ bloklarının $v$ köşesini ortak kullandığını varsayalım. Bu iki bloktan hiçbiri yalnızca $v$ köşesinden oluşmaz, çünkü yalıtılmış bir köşe başka bir blokta bulunmaz. Bu yüzden $B_1 - v$ ve $B_2 - v$ boş değildir. $G - v$ çizgesinde $B_1 - v$ ile $B_2 - v$ arasında bir $P$ yolu olduğunu varsayalım. O zaman $B_1 \cup B_2 \cup P$ çizgesinin kesim köşesi yoktur: $v$ çıkarılınca $P$ aracılığıyla bağlantılı kalır, başka bir köşe çıkarılınca da iki blok $v$'de birleşik kalır ve $P$'nin parçaları bunlara bağlı olur. Bu, $B_1$'in maksimal olmasıyla çelişir. Demek ki böyle bir yol yoktur ve $v$ bir kesim köşesidir.

Karşıtı için $v$ bir kesim köşesi olsun ve $x$ ile $y$, $v$'nin $G - v$ çizgesinin farklı bileşenlerindeki komşuları olsun. $vx$ ve $vy$ ayrıtları ortak bir döngü üzerinde bulunmaz, çünkü böyle bir döngünün geri kalanı $G - v$ içinde $x$ ile $y$'yi birleştirirdi. İkisi de aynı $B$ blokunda bulunsaydı $B$'nin en az üç köşesi olurdu, yani 2-bağlantılı olurdu ve $B - v$, $x$ ile $y$'yi birleştirirdi. Demek ki $vx$ ve $vy$ farklı bloklarda bulunur ve ikisi de $v$'yi içerir.
:::

## Blok-kesim köşesi ağacı

::: definition def:kcon-block-graph (Blok-kesim köşesi ağacı)
$G$ çizgesinin **blok-kesim köşesi ağacı** (block-cutvertex tree), $G$'nin blokları ile kesim köşeleri üzerindeki iki parçalı çizgedir. Bir $B$ bloku ile bir $c$ kesim köşesi arasında, $c \in B$ olduğunda bir ayrıt vardır.
:::

::: lean def:kcon-block-graph
:::

::: theorem thm:kcon-block-tree (Bloklar bir ağaç oluşturur) {lean="none: Mathlib has no blocks and no block-cutvertex graph; the tree proof is long"}
$G$ bağlantılıysa blok-kesim köşesi çizgesi bir [[tree|ağaç]]tır.
:::

::: proof
Çizge bağlantılıdır. $B$ ile $B'$ iki blok, $x \in B$ ve $y \in B'$ olsun ve $G$'de $x$'ten $y$'ye bir yol alalım. Yolun her ayrıtı tek bir blokta bulunur. Yol bir bloktan başka bir bloka geçerken iki blok geçiş köşesini ortak kullanır. Bu köşe, @prop:kcon-blocks-meet gereğince bir kesim köşesidir ve iki bloka da komşudur. Böylece yol boyunca sıralanan bloklar ve bu kesim köşeleri, $B$'den $B'$'ye bir yürüyüş oluşturur. Çizgenin döngüsü olmadığı @exr:kcon-block-tree alıştırmasında ispatlanır.
:::

@fig:kcon-block-tree, @fig:kcon-blocks içindeki çizgenin ağacını gösteriyor. @prop:kcon-blocks-meet gereğince bir kesim köşesinin ağaçtaki derecesi en az 2'dir, dolayısıyla ağacın yaprakları bloklardır. Bir [yaprak blok]{.idx} tek bir kesim köşesi içerir. En az iki köşesi olan bir [[tree|ağaç]]ın en az iki [[leaf|yaprağı]] vardır (@prop:tree-two-leaves). Bu yüzden kesim köşesi olan bağlantılı bir çizgenin en az iki yaprak bloku vardır.

::: figure fig:kcon-block-tree {fig=d3-kcon-block-tree width=0.75}
@fig:kcon-blocks içindeki çizgenin blok-kesim köşesi ağacı. Bloklar kutu, kesim köşeleri nokta olarak çizilmiştir. $B_1$, $B_4$ ve $B_5$ yaprakları yaprak bloklardır.
:::

## Düşük noktalar blokları bulur

D1, köprüleri tek bir [[depth-first-search|derinlik öncelikli arama]] ile bulmuştu (@alg:dfs). Aynı arama blokları da bulur. Arama köşelere ulaşma sırasına göre $1, 2, \dots$ numaralarını versin ve $v$'nin numarasını $\mathrm{pre}(v)$ ile yazalım. Ağaçta olmayan her ayrıt bir köşeyi atalarından birine bağlar (@prop:conn-dfs-ancestor). Buna alt uçtan üst uca giden bir [geri ayrıt]{.idx} diyoruz. $v$'nin $\mathrm{low}(v)$ [düşük nokta]{.idx} değeri, $\mathrm{pre}(v)$ ile, $v$'nin soyundan gelen bir köşeden bir geri ayrıtla ulaşılan $w$ köşelerinin $\mathrm{pre}(w)$ numaralarının en küçüğüdür. Burada $v$ kendi soyundan sayılır. Düşük nokta şu eşitliği sağlar:
$$ \mathrm{low}(u) = \min\bigl( \{\mathrm{pre}(u)\} \cup \{\mathrm{pre}(w) : uw \text{ yukarı giden bir geri ayrıt}\} \cup \{\mathrm{low}(v) : v \text{ şunun bir çocuğu: } u\} \bigr) , $$ {#eq:kcon-low}
bu yüzden arama onu $u$'nun ziyareti biterken hesaplar.

::: proposition prop:kcon-lowpoint (Düşük nokta testi) {lean="none: a statement about a run of depth-first search, and Mathlib has no model of this algorithm"}
Bağlantılı bir çizgede kök $r$'den derinlik öncelikli arama çalıştırın. O zaman:

1. $r$ kökü, ancak ve ancak en az iki çocuğu varsa bir kesim köşesidir;
2. $u \ne r$ köşesi, ancak ve ancak $\mathrm{low}(v) \ge \mathrm{pre}(u)$ olan bir $v$ çocuğu varsa bir kesim köşesidir.
:::

::: proof
Bir $v$ köşesi için $T_v$, $v$'nin soyundan gelen köşelerin kümesi olsun. @prop:conn-dfs-ancestor gereğince $T_v$'den dışarıya giden her ayrıt $v$'nin bir atasına gider: ya ebeveyne giden ağaç ayrıtıdır ya da bir geri ayrıttır.

1. $r$'nin tek bir çocuğu varsa $G - r$, ağacın kökü çıkarılmış hâlini içerir, dolayısıyla bağlantılıdır. $r$'nin $v$ ve $v'$ gibi iki çocuğu varsa $T_v$'den dışarıya giden bir ayrıt $v$'nin bir atasına çıkar ve bu ata yalnızca $r$'dir. Böylece $T_v$, $G - r$ çizgesinin bir bileşenidir ve $r$ bir kesim köşesidir.
2. $u$'nun $\mathrm{low}(v) \ge \mathrm{pre}(u)$ olan bir $v$ çocuğu olsun. O zaman $T_v$'den çıkan hiçbir geri ayrıt $u$'nun üstüne çıkmaz, yani $T_v$'den dışarıya giden her ayrıt $u$'da biter. $G - u$ içinde $T_v$ kökten kopar ve $u$ bir kesim köşesidir. Tersine, her $v$ çocuğu için $\mathrm{low}(v) < \mathrm{pre}(u)$ ise her $T_v$'nin $u$'nun bir öz atasına giden bir geri ayrıtı vardır. Bu yüzden $G - u$ içinde her $T_v$ köke bağlıdır, geri kalan da ağaç aracılığıyla bağlıdır.
:::

Blokların kendisini bulmak için arama bir ayrıt yığını tutar. Bir ağaç ayrıtından aşağı inerken onu, bir geri ayrıtı da ilk gördüğünde yığına koyar. $u$'nun bir $v$ çocuğunun ziyareti $\mathrm{low}(v) \ge \mathrm{pre}(u)$ ile biterse yığında $uv$'nin üstündeki ayrıtlar ve $uv$ bir blok oluşturur ve arama bunları çeker. @fig:kcon-lowpoint, @fig:kcon-blocks içindeki çizge için numaraları gösteriyor.

::: algorithm alg:kcon-blocks (Düşük noktalarla bloklar)
1. $t = 1$ olsun; $\mathrm{visit}(r, \text{yok})$ çağırın. $\mathrm{visit}(u, p)$ şunu yapar:
2. $\quad$ $\mathrm{pre}(u) = \mathrm{low}(u) = t$ olsun; $t$'ye 1 ekleyin
3. $\quad$ $u$'nun her $v$ komşusu için:
4. $\quad\quad$ $v$ numaralanmamışsa: $uv$'yi yığına koyun, $\mathrm{visit}(v, u)$ çağırın ve $\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{low}(v))$ olsun
5. $\quad\quad\quad$ $\mathrm{low}(v) \ge \mathrm{pre}(u)$ ise: $uv$'ye kadar olan ayrıtları yığından çekin; bunlar bir blok oluşturur
6. $\quad\quad$ değilse, $v \ne p$ ve $\mathrm{pre}(v) < \mathrm{pre}(u)$ ise: $uv$'yi yığına koyun; $\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{pre}(v))$ olsun
:::

```go file=examples/D3/connectivity/connectivity.go region=blocks
var visit func(u, p int)
visit = func(u, p int) {
    pre[u], low[u] = t, t
    t++
    children := 0
    for _, v := range g.Neighbors(u) {
        switch {
        case pre[v] == -1: // a tree edge from u down to v
            stack = append(stack, [2]int{u, v})
            children++
            visit(v, u)
            low[u] = min(low[u], low[v])
            if low[v] >= pre[u] { // nothing below v climbs above u: a block ends at u
                if p != -1 || children > 1 {
                    isCut[u] = true
                }
                blocks = append(blocks, pop(&stack, [2]int{u, v}))
            }
        case v != p && pre[v] < pre[u]: // a back edge from u up to v
            stack = append(stack, [2]int{u, v})
            low[u] = min(low[u], pre[v])
        }
    }
}
```

`examples/D3/connectivity` içindeki `Blocks` fonksiyonu bu ziyareti henüz numaralanmamış her köşeden çalıştırır. Bir $u$ köşesi için 5. satır çalışırsa $u$ bir kesim köşesidir. Kök bunun dışındadır, kökün iki çocuğu olması gerekir. Her ayrıt bir kez yığına konur ve bir kez çekilir, bu yüzden süre $n + m$ ile orantılıdır. Bu, Tarjan'ın yöntemidir [@tarjan1972].

::: figure fig:kcon-lowpoint {fig=d3-kcon-lowpoint width=0.9}
@fig:kcon-blocks içindeki çizgenin $a$'dan derinlik öncelikli ağacı; geri ayrıtlar kesikli çizilmiştir. Her köşede $\mathrm{pre}$ ve $\mathrm{low}$ değerleri görünür. $d$, $g$, $k$ ve $h$ çocuklarının $\mathrm{low}$ değeri, ebeveynleri $c$, $e$, $e$ ve $g$'nin $\mathrm{pre}$ değerinden küçük değildir, bu yüzden bunlar kesim köşeleridir.
:::

::: example
@fig:kcon-lowpoint içinde $ec$ ve $fc$ geri ayrıtları $\mathrm{low}(d) = 3 = \mathrm{pre}(c)$ verir, bu yüzden $c$ bir kesim köşesidir ve $cd$'den sonra yığına konan ayrıtlar $B_2$ blokunu oluşturur. $e$'nin $g$ çocuğu için $\mathrm{low}(g) = 7 > 5 = \mathrm{pre}(e)$ olur, bu yüzden $eg$ bir köprüdür. Bu, D1'in kuralıdır.
:::

::: check chk:kcon-blocks
1. $P_5$ yolunun ve bir köşeyi ortak kullanan iki üçgenin oluşturduğu çizgenin bloklarını ve kesim köşelerini bulun.
2. @fig:kcon-opening içindeki ağın blok-kesim köşesi ağacını çizin.
3. @fig:kcon-lowpoint içinde $B_5$ blokunu hangi $u$ köşesi ve $v$ çocuğu verir? $a$ neden bir kesim köşesi değildir?
:::
