---
title: Gallai-Edmonds yapı teoremi
source: content/D3-graph-theory/02-general-matchings/05-gmat-gallai-edmonds.md
source_hash: "d53d5bae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizgenin birçok en büyük eşlemesi ve birçok engeli olabilir. Gallai ve Edmonds, köşelerin, bütün en büyük eşlemelerin uyduğu bir bölüntüsünü ve bundan çıkan bir engeli buldu.

## D, A ve C kümeleri

::: definition def:gmat-gallai-edmonds-sets (Gallai-Edmonds kümeleri)
$G$ bir çizge olsun. $D(G)$ kümesi, $G$'nin en az bir en büyük eşlemesinin dışarıda bıraktığı köşeleri içerir. $A(G)$ kümesi, $D(G)$ dışında olup $D(G)$ içinde komşusu bulunan köşeleri içerir. $C(G)$ kümesi geri kalan bütün köşeleri içerir. $D(G), A(G), C(G)$ bölüntüsüne $G$'nin **Gallai-Edmonds ayrışımı** (Gallai-Edmonds decomposition) denir.
:::

::: lean def:gmat-gallai-edmonds-sets
:::

Çizge belli olduğunda $D$, $A$ ve $C$ yazarız. $G[D]$'nin bileşen sayısına $c(D)$ deriz. $G$'nin mükemmel eşlemesi varsa $D = A = \emptyset$ ve $C = V(G)$ olur. $G$ faktör-kritik ise $D = V(G)$ olur. $A$ ya da $C$ içindeki bir köşe, her en büyük eşleme tarafından örtülür. @fig:gmat-gallai-edmonds üç kümeyi gösteriyor.

::: figure fig:gmat-gallai-edmonds {fig=d3-gmat-gallai-edmonds width=0.65}
On bir köşeli bir çizgenin Gallai-Edmonds kümeleri. $D$ kümesi $d_1 d_2 d_3$ üçgenini ve tek başına duran $d_4$ ile $d_5$ köşelerini içerir. $A$ kümesi $\{a_1, a_2\}$'dir ve $C$, $c_1 c_2 c_3 c_4$ 4-döngüsüdür.
:::

::: theorem thm:gmat-gallai-edmonds (Gallai-Edmonds yapı teoremi) {lean="none: rests on Gallai's lemma and the Tutte-Berge formula; the proof is long"}
$G$, $n$ köşeli bir çizge ve $D$, $A$, $C$ onun Gallai-Edmonds kümeleri olsun.

1. $G[D]$'nin her bileşeni faktör-kritiktir.
2. $G[C]$ çizgesinin bir mükemmel eşlemesi vardır.
3. $G - A$'nın tek bileşenleri $G[D]$'nin bileşenleridir ve $A$ bir engeldir. Dolayısıyla $\nu(G) = \bigl( n - c(D) + \lvert A \rvert \bigr)/2$.
4. $G$'nin her en büyük eşlemesi; $G[D]$'nin her bileşeninin bir yakın mükemmel eşlemesinden, $G[C]$'nin bir mükemmel eşlemesinden ve $A$'nın her köşesindeki bir ayrıttan oluşur. Bu ayrıtlar $D$'ye gider ve $G[D]$'nin farklı bileşenlerine girer.
:::

Burada tek sayıda köşeli bir çizgenin yakın mükemmel eşlemesi, bir köşe dışında bütün köşeleri örter. İspat, $A$'nın köşelerini tek tek çıkarır. Sonraki lemma, bunun ne $D$'yi ne de $C$'yi değiştirdiğini söyler.

::: lemma lem:gmat-stability (Kararlılık lemması) {lean="none: needs the Gallai-Edmonds sets D, A and C, which are not in Mathlib"}
$a \in A(G)$ olsun. O zaman $\nu(G - a) = \nu(G) - 1$ olur ve
$$ D(G - a) = D(G), \qquad A(G - a) = A(G) - a, \qquad C(G - a) = C(G) . $$
:::

İspat @exr:gmat-stability ile verilir.

::: proof (@thm:gmat-gallai-edmonds ispatı)
@lem:gmat-stability lemmasını $A$'nın köşelerine tek tek uygulayın. $G' = G - A$ çizgesi için $D(G') = D$, $A(G') = \emptyset$, $C(G') = C$ ve $\nu(G') = \nu(G) - \lvert A \rvert$ olur. $A(G')$ boş olduğundan $G'$'nin hiçbir ayrıtı $D$ ile $C$'yi birleştirmez. Bu yüzden $G'$'nin her bileşeni ya $D$ içinde ya da $C$ içinde kalır.

$G'$'nin bir en büyük eşlemesi, bileşenlerinin en büyük eşlemelerinden oluşur. $K$, $G'$'nin $D$ içindeki bir bileşeni olsun. $K$'nin her köşesi $G'$'nin bir en büyük eşlemesi tarafından dışarıda bırakılır, dolayısıyla $K$'nin bir en büyük eşlemesi tarafından da dışarıda bırakılır. @lem:gmat-gallai gereğince $K$ faktör-kritiktir. Yani $G[D]$'nin bileşenleri, $G'$'nin $D$ içindeki bileşenleridir ve faktör-kritiktirler. Bu, 1. maddedir. $G'$'nin bir en büyük eşlemesi $C$'nin her köşesini örter, bu yüzden $G'$'nin $C$ içindeki bileşenlerinin mükemmel eşlemeleri vardır. Bu, 2. maddedir.

Ayrıtları sayın: $\nu(G') = \bigl( \lvert D \rvert - c(D) + \lvert C \rvert \bigr)/2 = \bigl( n - \lvert A \rvert - c(D) \bigr)/2$. Buradan $\nu(G) = \bigl( n + \lvert A \rvert - c(D) \bigr)/2$ bulunur. $G - A$'nın tek bileşenleri, $G[D]$'nin $c(D)$ bileşenidir, dolayısıyla $2\nu(G) = n - \operatorname{odd}(G - A) + \lvert A \rvert$ olur. @cor:gmat-barrier-maximum gereğince $A$ bir engeldir. Bu, 3. maddedir. O sonucun $A$ engeli için 2. maddesi de 4. maddeyi verir.
:::

::: example
@fig:gmat-gallai-edmonds içinde $\nu = (11 - 3 + 2)/2 = 5$ olur. $\{a_1 d_4, a_2 d_5, d_2 d_3, c_1 c_2, c_3 c_4\}$ eşlemesi $d_1$'i dışarıda bırakır, $\{a_1 d_1, a_2 d_4, d_2 d_3, c_1 c_2, c_3 c_4\}$ eşlemesi ise $d_5$'i dışarıda bırakır. $a_1 c_1$ ve $a_2 c_4$ ayrıtları, 4. madde gereğince hiçbir en büyük eşlemede yer almaz.
:::

Teorem, @thm:gmat-tutte-berge teoremini bir resme dönüştürür. $A$ kümesi kanonik bir engeldir: $A$'nın her köşesi tek bileşenlerden birini kullanmak zorundadır ve tek sayıda köşesi olup artan her bileşen bir serbest köşeye mal olur. @sec:gmat-blossom, bir en büyük eşlemeden $D$, $A$ ve $C$ kümelerini hesaplar.

::: check chk:gmat-gallai-edmonds
1. $K_{1,3}$ yıldızı ve $P_4$ yol çizgesi için $D$, $A$ ve $C$ kümelerini bulun.
2. Bir çizgede $D$ iki üçgenden oluşuyor, $A = \{a\}$ ve $C$ tek bir ayrıttır. Teoremin 3. maddesiyle $\nu$ değerini bulun.
3. @fig:gmat-gallai-edmonds içinde $d_2$'yi dışarıda bırakan bir en büyük eşleme bulun.
:::
