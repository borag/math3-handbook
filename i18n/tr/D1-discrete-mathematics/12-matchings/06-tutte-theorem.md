---
title: Tutte teoremi
source: content/D1-discrete-mathematics/12-matchings/06-tutte-theorem.md
source_hash: "dc8c296b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hall teoremi iki parçalı çizgelerle ilgilidir. Genel bir çizgede mükemmel eşlemenin önündeki engeller tek bileşenlerden, yani tek sayıda köşesi olan bileşenlerden gelir. Bir $H$ çizgesi için $\operatorname{odd}(H)$, $H$'nin tek sayıda köşesi olan bileşenlerinin sayısı olsun. $G$'nin köşelerinden oluşan bir $S$ kümesi için $G - S$ çizgesi, $S$'nin köşeleri ve bu köşelerin ayrıtları çıkarılmış $G$'dir.

## Tutte koşulu

$G$'nin bir $M$ mükemmel eşlemesi olsun ve $S$ bir köşe kümesi olsun. $G - S$'nin tek sayıda köşesi olan bir $H$ bileşeni, yalnızca $H$ içindeki ayrıtlarla örtülemez. Bu yüzden $H$'nin bir köşesinin eşi $H$'nin dışındadır. $G - S$'nin iki bileşenini birleştiren hiçbir ayrıt olmadığından bu eş $S$ içindedir. Tek sayıda köşesi olan farklı bileşenler $S$'nin farklı köşelerini kullanır. Böylece
$$ \operatorname{odd}(G - S) \le \lvert S \rvert \quad \text{şu çizgenin her } S \text{ köşe kümesi için: } G . $$ {#eq:match-tutte-condition}
$S = \emptyset$ için koşul, $G$'nin her bileşeninin köşe sayısının çift olduğunu söyler. Tutte 1947'de koşulun yeterli de olduğunu ispatladı [@tutte1947].

::: theorem thm:tutte (Tutte teoremi)
Bir $G$ çizgesinin, ancak ve ancak @eq:match-tutte-condition sağlanıyorsa bir mükemmel eşlemesi vardır.
:::

::: lean thm:tutte
:::

Koşulun gerekli olduğunu yukarıda ispatladık. Yeterli olduğunun ispatı daha uzundur ve onu bu bölümün notlarında anılan kitaplara bırakıyoruz. İki parçalı bir çizge için @thm:hall daha kısa bir yol verir (@exr:match-tutte-hall).

@fig:tutte-odd içindeki resim teoremin bir kullanımını gösteriyor. Çizgenin 16 köşesi var ve her köşenin derecesi 3. Merkez $s$ olmak üzere $S = \{s\}$ olsun. O zaman $G - S$'nin her biri 5 köşeli üç bileşeni vardır, yani $\operatorname{odd}(G - S) = 3 > 1 = \lvert S \rvert$. Demek ki çizgenin mükemmel eşlemesi yoktur. $s$ köşesindeki üç ayrıtın her biri bir [köprü]{.idx}dür: çıkarılınca çizge bağlantısız kalır (@def:bridge).

::: figure fig:tutte-odd {fig=d1-tutte-odd width=0.45}
Her köşesinin derecesi 3 olan ve mükemmel eşlemesi bulunmayan bir çizge. Merkez $s$ çıkarılınca her biri 5 köşeli üç bileşen kalır. Bunların en çok biri $s$ ile eşlenebilir.
:::

::: pitfall pit:match-even-not-enough (Çift sayıda köşe yetmez)
Köşe sayısı çift olan bağlantılı bir çizge $S = \emptyset$ için koşulu sağlar, ama başka kümeler için yine de sağlamayabilir. $K_{1,3}$ yıldızının dört köşesi vardır ve merkez çıkarılınca her biri tek köşeli üç bileşen kalır. Bu yüzden $K_{1,3}$'ün mükemmel eşlemesi yoktur. Aynı biçimde @fig:tutte-odd içindeki resim, düzenli bir çizgenin mükemmel eşlemesi olmak zorunda olmadığını gösterir; oysa düzenli bir iki parçalı çizgenin mükemmel eşlemesi vardır (@cor:match-regular).
:::

## Petersen teoremi

@fig:tutte-odd içindeki çizgenin köprüleri vardır. Petersen 1891'de köprü olmadığında bunun olamayacağını ispatladı [@petersen1891].

::: theorem thm:match-petersen (Petersen teoremi) {lean="none: Mathlib has Tutte's theorem, but the parity count of the edges from each odd component is a proof of about 200 lines"}
Her köşesinin derecesi 3 olan ve hiçbir ayrıtı köprü olmayan her çizgenin mükemmel eşlemesi vardır.
:::

::: proof
@eq:match-tutte-condition koşulunu kontrol eder ve @thm:tutte teoremini kullanırız. $S$ bir köşe kümesi olsun ve $H$, $G - S$'nin tek sayıda köşesi olan bileşenlerinden biri olsun; $H$'nin $k$ köşesi ve $S$'ye giden $m_H$ ayrıtı olsun. $H$'nin köşelerinin dereceleri toplamı $3k$'dır. $H$ içindeki her ayrıt bu toplama 2, $H$'den $S$'ye giden her ayrıt 1 ekler. Böylece $3k = 2 e + m_H$ olur; burada $e$, $H$ içindeki ayrıtların sayısıdır. $k$ tek sayı olduğundan $m_H$ da tek sayıdır, yani $m_H \ge 1$. $m_H = 1$ ise bu ayrıt bir köprüdür, çünkü $H$, $G$'nin geri kalanına yalnızca bu ayrıtla değer. Bu yüzden $m_H \ge 3$.

$S$'nin her köşesi en çok 3 ayrıtın ucudur, bu yüzden $S$'de en çok $3 \lvert S \rvert$ ayrıt biter. Tek sayıda köşesi olan bileşenlerden $S$'ye giden ayrıtlar bunların arasındadır, dolayısıyla
$$ 3 \operatorname{odd}(G - S) \le \sum_{H} m_H \le 3 \lvert S \rvert . $$
Böylece $\operatorname{odd}(G - S) \le \lvert S \rvert$ bulunur.
:::

Petersen çizgesinin (@def:graph-petersen) köprüsü yoktur, bu yüzden mükemmel eşlemesi vardır. Dış döngüyü iç yıldıza bağlayan beş ayrıt bir mükemmel eşleme oluşturur.

@thm:tutte teoreminin dışarıda bırakılan ispatı $\nu(G)$ için bir formül de verir. Buna [Tutte-Berge formülü]{.idx} denir: bir en büyük eşleme tam olarak $\max_S \bigl( \operatorname{odd}(G - S) - \lvert S \rvert \bigr)$ köşeyi serbest bırakır. Edmonds algoritması (@pit:match-odd-cycles) bir en büyük eşleme ile bu maksimuma ulaşan bir $S$ kümesi bulur.

::: check chk:match-tutte
1. @eq:match-tutte-condition koşulunu kullanarak $K_{1,5}$ yıldızının ve $P_5$ yolunun mükemmel eşlemesi olmadığını gösterin.
2. Petersen çizgesinde $S$, dış döngünün beş köşesi olsun. $\operatorname{odd}(G - S)$ değerini bulun.
3. $G$, köşe sayısı çift olan bağlantılı bir çizge ve $v$ bir köşe olsun. $\operatorname{odd}(G - v)$ değerinin tek sayı olduğunu gösterin.
:::
