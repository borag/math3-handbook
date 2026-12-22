---
title: Kapsayan ağaçlar
source: content/D1-discrete-mathematics/11-trees/03-spanning-trees.md
source_hash: "154b7fa4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağlantılı her çizgenin içinde, bütün köşelerine ulaşan bir ağaç vardır. Bu kısım bunu iki yolla ispatlar ve böyle bir ağacın başka bir ağaca nasıl dönüştürüleceğini gösterir.

::: definition def:spanning-tree (Kapsayan ağaç)
$G$'nin bir alt çizgesi olan, ağaç olan ve $G$'nin bütün köşelerini içeren çizgeye $G$ çizgesinin bir **kapsayan ağaç**ı (spanning tree) denir.
:::

::: lean def:spanning-tree
:::

::: theorem thm:spanning-tree-exists (Kapsayan ağaçlar vardır)
Bir çizgenin ancak ve ancak çizge bağlantılıysa kapsayan ağacı vardır.
:::

::: proof
Kapsayan ağaç bağlantılıdır ve bütün köşeleri içerir, bu yüzden ağaçtaki iki köşe arasındaki bir yürüyüş $G$'de de bir yürüyüştür. Yani kapsayan ağacı olan bir çizge bağlantılıdır.

$G$ bağlantılı olsun. Çizgede bir döngü olduğu sürece, bir döngünün bir ayrıtını çıkarın. Çıkarılan ayrıt bir köprü değildir (@prop:conn-bridge-cycle), bu yüzden çizge bağlantılı kalır. Yalnızca $m$ ayrıt olduğu için süreç durur ve bütün köşeleri içeren, döngüsü olmayan bağlantılı bir çizgeyle biter.
:::

::: lean thm:spanning-tree-exists
:::

İkinci bir ispat ağacı doğrudan kurar. Bir $s$ köşesinden genişlik öncelikli arama çalıştırın (@alg:bfs). $v \ne s$ olan her köşenin bir ebeveyni olur ve köşelerden ebeveynlerine giden $n - 1$ ayrıt bir $T$ alt çizgesi oluşturur. $v$'den başlayıp ebeveynleri izlemek $s$'ye götürür, çünkü her adım uzaklığı 1 azaltır. Böylece $T$ bağlantılıdır, $n$ köşesi ve $n - 1$ ayrıtı vardır ve @thm:tree-characterizations gereğince bir ağaçtır. Derinlik öncelikli arama da aynı şekilde bir kapsayan ağaç verir. @fig:spanning-tree içindeki resim bu iki ağacın farklı olabileceğini gösterir.

::: figure fig:spanning-tree {fig=d1-spanning-tree width=0.75}
$Q_3$ küpünün renkli gösterilen iki kapsayan ağacı; öbür ayrıtlar gridir. Solda: $s$'den genişlik öncelikli aramanın ağacı. Sağda: $s$'den derinlik öncelikli aramanın ağacı; bu, sekiz köşenin hepsinden geçen bir yoldur.
:::

Bağlantılı olmayan bir çizge için aynı ispat bir [kapsayan orman]{.idx} verir: her bileşende bir kapsayan ağaç. `examples/D1/bfs` içindeki `Components` araması bir tane bulur.

## Ayrıt değiştirme

Bir çizgenin genellikle birçok kapsayan ağacı vardır. Sıradaki önerme, birinden ötekine her seferinde bir ayrıt değiştirerek nasıl geçileceğini gösterir ve sonraki kısmın aracıdır.

::: proposition prop:tree-exchange (Ayrıt değişimi)
$T$, $G$'nin bir kapsayan ağacı olsun ve $e = uv$, $G$'nin $T$'de olmayan bir ayrıtı olsun. O zaman $T + e$'nin tek bir döngüsü vardır; bu döngüyü $e$ ve $T$'deki $u$'dan $v$'ye giden yol oluşturur. Bu döngü üzerindeki her $f$ ayrıtı için $T + e - f$, $G$'nin bir kapsayan ağacıdır.
:::

::: proof
$T + e$'nin bir döngüsü $e$'yi kullanmak zorundadır, çünkü $T$'nin döngüsü yoktur. Döngünün geri kalanı $T$'de $v$'den $u$'ya giden bir yoldur ve @thm:tree-characterizations gereğince bunun yalnızca bir tane vardır. $f$ bu döngünün bir ayrıtı olsun. O zaman $f$, $T + e$'nin bir köprüsü değildir (@prop:conn-bridge-cycle), bu yüzden $T + e - f$ bağlantılıdır. $n$ köşesi ve $n - 1$ ayrıtı vardır, dolayısıyla bir ağaçtır.
:::

::: lean prop:tree-exchange
:::

## Kaç tane?

$G$'nin kapsayan ağaç sayısı $\tau(G)$ ile gösterilir. Bir ağacın tek bir kapsayan ağacı vardır, o da kendisidir. $C_n$'de kapsayan ağaçlar, bir ayrıtı çıkarılmış $C_n$'dir, bu yüzden $\tau(C_n) = n$. @sec:cayley-formula, $\tau(K_n) = n^{n-2}$ olduğunu ispatlar.

::: example ex:tree-count-small (Küçük bir çizgenin kapsayan ağaçları)
$G$, bir $xy$ ayrıtı çıkarılmış $K_4$ olsun. Bir kapsayan ağaç 5 ayrıttan 3'ünü içerir ve 3 ayrıtlık $\binom{5}{3} = 10$ küme vardır. Bir küme, ancak ve ancak bir üçgen içeriyorsa başarısız olur. $G$'nin iki üçgeni vardır ve her biri 3 ayrıtlık bir kümedir. Böylece $\tau(G) = 10 - 2 = 8$.
:::

::: check chk:tree-spanning
1. $K_{1,n}$ çizgesinin kaç kapsayan ağacı vardır? Ortak bir köşesi olan iki üçgenden oluşan çizgenin kaç kapsayan ağacı vardır?
2. Bağlantılı bir çizgenin 10 köşesi ve 14 ayrıtı vardır. Bir kapsayan ağaç elde etmek için kaç ayrıt çıkarılmalıdır?
3. @fig:spanning-tree içinde, soldaki ağacın dışında bir $e$ ayrıtı ve onun kapattığı döngüyü bulun. Karşılığında hangi $f$ ayrıtları çıkarılabilir?
:::
