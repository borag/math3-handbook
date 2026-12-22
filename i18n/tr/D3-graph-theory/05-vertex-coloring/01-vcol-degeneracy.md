---
title: Sınırlar ve dejenerelik
source: content/D3-graph-theory/05-vertex-coloring/01-vcol-degeneracy.md
source_hash: "f1799e2c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1'in sınırlarını hatırlayalım. $n$ köşeli her $G$ çizgesi için
$$ \omega(G) \le \chi(G) \qquad \text{ve} \qquad \frac{n}{\alpha(G)} \le \chi(G) \le \Delta(G) + 1 . $$ {#eq:vcol-bounds}
Alt sınırlar @prop:col-lower-bounds ile gelir. Üst sınır ise herhangi bir sırayla yapılan açgözlü boyamadan gelir (@thm:greedy-bound). Üst sınır en büyük dereceyi kullanır, bu yüzden derecesi yüksek tek bir köşe onu zayıflatır. $K_{1,n}$ yıldızında $\Delta = n$ ve $\chi = 2$'dir. Daha iyi bir sınır, açgözlü algoritmanın köşeleri hangi sırayla boyadığına bakar.

## Dejenerelik

Açgözlü algoritma her köşeye, kendinden önceki komşularının kullanmadığı en küçük rengi verir. Kendinden önce en çok $d$ komşusu olan bir köşe, en çok $d + 1$ numaralı bir renk alır. Her köşenin kendinden önce az sayıda komşusu olduğu bir sıra istiyoruz.

::: definition def:vcol-degenerate (Dejenere çizge ve boyama sayısı)
$d \ge 0$ olsun. $G$ çizgesinin en az bir köşeli her alt çizgesinin derecesi en çok $d$ olan bir köşesi varsa $G$ çizgesi $d$-dejeneredir. Bu çizgeye $d$ sınırlı **dejenere çizge** (degenerate graph) denir. $G$'nin [dejenerelik]{.idx} değeri, $G$'nin $d$-dejenere olduğu en küçük $d$ sayısıdır. **Boyama sayısı** (coloring number) $\operatorname{col}(G)$, $G$'nin köşeleri için her köşenin kendinden önce $k$'den az komşusunun olduğu bir sıranın bulunduğu en küçük $k$ sayısıdır.
:::

::: lean def:vcol-degenerate
:::

Bir orman 1-dejeneredir, çünkü ayrıtı olan her ormanda bir yaprak vardır. $d$-düzenli bir çizge $(d-1)$-dejenere değildir, çünkü bütün çizgenin en küçük derecesi $d$'dir. Tanımda yalnızca [[induced-subgraph|üretilmiş alt çizgeleri]] test etmek yeter: bir $H$ alt çizgesinin dereceleri, $G[V(H)]$'nin derecelerine eşittir ya da onlardan küçüktür. Yani dejenerelik, $G$'nin üretilmiş alt çizgeleri $H$ üzerinde $\delta(H)$'nin en büyük değeridir.

Boyama sayısının istediği sıra sondan kurulur. Derecesi en küçük olan bir köşeyi alın ve onu en sona koyun. Onu çıkarın, geriye kalanda derecesi en küçük olan bir köşeyi alın ve onu sondakinin hemen önüne koyun. Hiç köşe kalmayana kadar böyle sürdürün.

::: algorithm alg:vcol-smallest-last (En küçük en sonda sırası)
1. $H = G$ ve $i = n$ olsun
2. $H$'nin bir köşesi olduğu sürece: $H$'de derecesi en küçük olan bir $v$ köşesi seçin, $v_i = v$ koyun, $v$'yi $H$'den çıkarın ve $i$'yi 1 azaltın
3. $v_1, \dots, v_n$ sırasını ve seçilen bir köşenin seçildiği anda sahip olduğu en büyük dereceyi döndürün
:::

`examples/D3/coloring` içindeki `Degeneracy` programı bu adımları izler. Geriye kalan çizgedeki dereceleri tutar ve her çıkarmadan sonra komşuların derecelerini günceller.

```go file=examples/D3/coloring/coloring.go region=degeneracy
n := g.N()
deg := g.Degrees()
gone := make([]bool, n)
order = make([]int, n)
for i := n - 1; i >= 0; i-- {
    v := -1 // a vertex of least degree among those left
    for u := 0; u < n; u++ {
        if !gone[u] && (v < 0 || deg[u] < deg[v]) {
            v = u
        }
    }
    d = max(d, deg[v])
    gone[v] = true
    order[i] = v
    for _, w := range g.Neighbors(v) {
        if !gone[w] {
            deg[w]--
        }
    }
}
return order, d
```

$v$ için arama $n$ adım sürer, bu yüzden program $O(n^2 + m)$ zamanda çalışır. Köşeleri dereceye göre kovalara ayırmak $O(n + m)$ zaman verir.

::: theorem thm:vcol-szekeres-wilf (Szekeres ve Wilf) {lean="none: the smallest-last order is an algorithm, and its link to induced subgraphs is a long proof"}
$G$'nin en az bir köşesi olsun ve $d$, @alg:vcol-smallest-last algoritmasının bir köşeyi seçtiği anda o köşenin sahip olduğu en büyük derece olsun. O zaman $d = \max_H \delta(H)$ olur; burada $H$, $G$'nin üretilmiş alt çizgeleri üzerinde değişir. Her köşenin sırada kendinden önce en çok $d$ komşusu vardır ve
$$ \chi(G) \le \operatorname{col}(G) = 1 + \max_{H} \delta(H) . $$ {#eq:vcol-szekeres-wilf}
:::

::: proof
$d_v$, algoritmanın $v$'yi seçtiği andaki $v$'nin derecesi olsun ve $d$, $d_v$ değerlerinin en büyüğü olsun. O anda geriye kalan köşeler $v$ ve sırada $v$'den önce gelen köşelerdir. Yani $d_v$, $v$'nin $v$'den önceki komşularının sayısıdır. Her köşenin kendinden önce en çok $d$ komşusu olduğundan $\operatorname{col}(G) \le d + 1$ olur.

$v$ seçildiği anda geriye kalan köşe kümesi, $\delta(H) = d_v$ olan bir $H$ alt çizgesini üretir, çünkü $v$, $H$'de en küçük dereceye sahiptir. Yani $d \le \max_H \delta(H)$.

Şimdi herhangi bir sırayı ve üretilmiş herhangi bir $H$ alt çizgesini alın. $u$, $H$'nin köşelerinden sırada en son gelen olsun. $u$'nun $H$'deki $\deg_H(u) \ge \delta(H)$ komşusunun hepsi $u$'dan önce gelir. Yani her sırada, kendinden önce en az $\max_H \delta(H)$ komşusu olan bir köşe vardır ve $\operatorname{col}(G) \ge 1 + \max_H \delta(H) \ge d + 1$ olur. Üç sayı eşittir. Son olarak, her köşede kendinden önce $k$'den az komşunun bulunduğu bir sırayla yapılan açgözlü boyama en çok $k$ renk kullanır, bu yüzden $\chi(G) \le \operatorname{col}(G)$.
:::

@fig:vcol-degeneracy küçük bir çizge için sırayı gösteriyor. Çizgenin en küçük derecesi 2 olan bir alt çizgesi, yani bir üçgen vardır ve en küçük derecesi 3 olan bir alt çizgesi yoktur. Yani çizge 2-dejeneredir ve bu sırayla yapılan açgözlü boyama üç renk kullanır.

::: figure fig:vcol-degeneracy {fig=d3-vcol-degeneracy width=1.0}
Yedi köşeli 2-dejenere bir çizgenin en küçük en sonda sırası. (a) Her köşenin indisi onun sıradaki yerini verir ve disklerdeki sayılar açgözlü renklerdir. (b) Köşeler sırayla dizilmiş, her ayrıt bir yay olarak çizilmiştir. Hiçbir köşenin solunda ikiden çok yay yoktur.
:::

Bu sınır açgözlü sınırdan hiçbir zaman daha kötü değildir, çünkü $\delta(H) \le \Delta(G)$. Bir yıldız için sınır 2'dir ve bu kesin değerdir. Düzlemsel çizgeler 5-dejeneredir, çünkü her düzlemsel çizgenin derecesi en çok 5 olan bir köşesi vardır, dolayısıyla bunlar için $\chi \le 6$ olur. Bu, D1'in @prop:col-six-colors önermesidir.

::: example ex:vcol-degeneracy-values (Bazı dejenerelikler)
1. En az iki köşeli bir ağacın dejenerelik değeri 1'dir, bu yüzden $\operatorname{col} = 2 = \chi$.
2. $Q_3$ küpü 3-düzenlidir, bu yüzden dejenerelik değeri 3'tür ve $\operatorname{col}(Q_3) = 4$ olur, oysa $\chi(Q_3) = 2$'dir.
3. $m \le n$ olmak üzere $K_{m,n}$ tam iki parçalı çizgesinin dejenerelik değeri $m$'dir. Küçük tarafta $a$, büyük tarafta $b$ köşesi olan bir alt çizgenin en küçük derecesi en çok $\min(a, b) \le m$'dir.
:::

Yani $\operatorname{col}(G)$, $\chi(G)$'den çok uzak olabilir ama hesaplaması kolaydır.

## Aralık çizgeleri

Bazı çizgeler için iyi bir sıra kromatik sayının kesin değerini verir. İlk örnek, çizelgelemeden gelir.

::: definition def:vcol-interval (Aralık çizgesi)
**Aralık çizgesi** (interval graph), köşeleri gerçek doğrunun $[a_v, b_v]$ kapalı aralıkları olan ve iki aralığı kesiştiğinde komşu sayılan çizgedir.
:::

::: lean def:vcol-interval
:::

Zaman bakımından çakışan iki ders farklı salonlar ister, bu yüzden gereken en az salon sayısı aralık çizgesinin kromatik sayısıdır.

::: proposition prop:vcol-interval (Aralık çizgeleri $\omega$ renk ister) {lean="none: Mathlib has no interval graphs and no greedy coloring in a given order"}
Bir $G$ aralık çizgesinin aralıklarını sol uçlarına göre sıralayın. Bu sırayla yapılan açgözlü boyama $\omega(G)$ renk kullanır, dolayısıyla $\chi(G) = \omega(G)$.
:::

::: proof
$I = [a, b]$ bir aralık olsun ve $J = [a', b']$ onun önceki bir komşusu olsun. O zaman $a' \le a$ olur ve $J$, $I$ ile kesiştiği için $b' \ge a$ olur. Yani $J$, $a$ noktasını içerir. $I$'nın önceki bütün komşuları $a$ noktasını içerir, $I$ de içerir. Bir noktayı paylaşan aralıklar ikişer ikişer komşudur, bu yüzden $I$ ve onun önceki komşuları bir klik oluşturur. Bunlar en çok $\omega(G)$ köşedir, dolayısıyla $I$'nın önceki komşularının sayısı en çok $\omega(G) - 1$'dir ve $I$, en çok $\omega(G)$ numaralı bir renk alır. @eq:vcol-bounds ile $\chi(G) = \omega(G)$ olur.
:::

Bir aralık çizgesinin üretilmiş alt çizgeleri de aralık çizgeleridir, bu yüzden onlar da tam olarak $\omega$ renk ister. Kısım 5.7 bu özelliğe ad verir.

::: check chk:vcol-degeneracy
1. $K_n$, $W_n$ tekerleği ve Petersen çizgesinin dejenerelik değeri ve boyama sayısı nedir?
2. Bir çizgenin $n$ köşesi var ve çizge $d$-dejeneredir. Neden en çok $dn$ ayrıtı vardır?
3. Beş ders $[1, 4]$, $[2, 6]$, $[3, 5]$, $[5, 8]$ ve $[7, 9]$ saatlerinde yapılıyor. Kaç salon gerekir?
:::
