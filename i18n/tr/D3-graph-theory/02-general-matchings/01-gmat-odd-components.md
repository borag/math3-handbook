---
title: Uzunluğu tek sayı olan döngüler ve tek bileşenler
source: content/D3-graph-theory/02-general-matchings/01-gmat-odd-components.md
source_hash: "a2d12261"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1'in eşlemeleri her çizgede vardır ama D1'in artırıcı yol araması iki parçalı bir çizge ister. Uzunluğu tek sayı olan döngüler aramayı bozar, köşe sayısı tek sayı olan bileşenler ise mükemmel eşlemeleri engeller.

## En büyük eşlemeler

$G$ çizgesinin bir $M$ [[matching|eşleme]]sinin, ortak ucu olmayan ayrıtlardan oluşan bir küme olduğunu hatırlayın (@def:matching). Bir köşe, $M$'nin bir ayrıtının ucuysa $M$ tarafından örtülür, değilse serbesttir. En çok ayrıtı olan eşlemeye $G$'nin bir **en büyük eşleme**si (maximum matching) denir. Bu eşlemenin ayrıt sayısına **eşleme sayısı** (matching number) denir ve $\nu(G)$ ile gösterilir. En büyük eşleme tek olmak zorunda değildir ve kendisine hiçbir ayrıt eklenemeyen bir eşleme en büyük olmak zorunda değildir.

Berge teoremi (@thm:berge) her çizgede geçerlidir: bir $M$ eşlemesi ancak ve ancak $G$'de $M$ için bir [[augmenting-path|artırıcı yol]] yoksa en büyüktür. En büyük eşlemeyi bulmak için artırıcı yolları bulmak yeterlidir. İki parçalı bir çizgede @alg:bipartite-matching algoritmasının araması bunları bulur. Genel bir çizgede ise, @fig:gmat-odd-cycle içindeki resmin gösterdiği gibi, arama başarısız olabilir.

::: figure fig:gmat-odd-cycle {fig=d3-gmat-odd-cycle width=0.5}
D1'in araması; $r\,a\,b\,c\,d$ 5-döngüsü, ek $f$ köşesi ve $M = \{ab, cd\}$ üzerinde. Oklar aramanın sırasını gösterir. Arama $d$'ye en son ulaşır ve durur, oysa $r\,d\,c\,b\,a\,f$ bir artırıcı yoldur.
:::

@fig:gmat-odd-cycle, @pit:match-odd-cycles örneğini yineler. $r$'den başlayan arama her köşeyi bir kez ziyaret eder. $a$'ya $M$ dışındaki bir ayrıtla ulaşır, bu yüzden $a$'dan yalnızca $M$'nin $ab$ ayrıtı boyunca ayrılabilir. Artırıcı yol ise $a$'ya $M$'nin $ba$ ayrıtıyla ulaşır ve $af$ boyunca ayrılır. İki parçalı bir çizgede her köşe, $r$'den başlayan bütün alterne yollarda ya hep çift sırada ya da hep tek sırada yer alır. $r$'den geçen, uzunluğu tek sayı olan bir döngü, köşelerinin her birine iki tür sıra da verir. @sec:gmat-blossom, uzunluğu tek sayı olan döngüleri daraltarak aramayı onarır.

## Tek bileşenler ve eksiklik

$H$ çizgesinin tek sayıda köşesi olan bir [[connected-component|bileşen]]ine $H$'nin bir **tek bileşen**i (odd component) denir. $\operatorname{odd}(H)$, $H$'nin tek bileşenlerinin sayısıdır. D1, mükemmel eşlemesi olan bir çizge için Tutte koşulunu @eq:match-tutte-condition ispatladı: $G - S$'nin tek sayıda köşesi olan her bileşeni, $S$ içindeki kendi eşine bir köşe gönderir. Aynı sayım her eşlemeyi sınırlar.

::: definition def:gmat-deficiency (Eksiklik)
$G$ çizgesinin bir $S$ köşe kümesi için $\operatorname{def}_G(S) = \operatorname{odd}(G - S) - \lvert S \rvert$ olsun. $G$'nin **eksiklik** (deficiency) değeri şudur:
$$ \operatorname{def}(G) = \max_{S \subseteq V(G)} \bigl( \operatorname{odd}(G - S) - \lvert S \rvert \bigr) , $$
burada $S$, boş küme dâhil bütün köşe kümelerini dolaşır.
:::

::: lean def:gmat-deficiency
:::

Boş küme $\operatorname{def}(G) \ge \operatorname{odd}(G) \ge 0$ verir. Tutte koşulu $\operatorname{def}(G) = 0$ olduğunu söyler.

::: proposition prop:gmat-deficiency-parity (Eksiklik sınırı)
$G$'nin $n$ köşesi olsun ve $S$ bir köşe kümesi olsun.

1. $\operatorname{odd}(G - S) - \lvert S \rvert \equiv n \pmod 2$.
2. $G$'nin her eşlemesi en az $\operatorname{odd}(G - S) - \lvert S \rvert$ köşeyi serbest bırakır. Yani $\nu(G) \le \bigl( n - \operatorname{def}(G) \bigr)/2$.
:::

::: proof
Köşe sayısı, $G - S$'nin $K$ bileşenleri üzerinden toplanarak $n = \lvert S \rvert + \sum_K \lvert K \rvert$ olur. 2 modülünde bu toplam $\operatorname{odd}(G - S)$'ye denktir ve $\lvert S \rvert \equiv -\lvert S \rvert$ olur. Bu, 1. maddeyi verir.

$M$ bir eşleme olsun. Tek sayıda köşesi olan bir $K$ bileşeni $K$ içindeki $M$ ayrıtlarıyla örtülürse $\lvert K \rvert$ çift olur. Bu yüzden tek sayıda köşesi olan her bileşenin ya serbest olan ya da $K$ dışındaki bir köşeyle eşleşen bir köşesi vardır. $G - S$'nin iki bileşenini birleştiren ayrıt olmadığından $K$ dışındaki bu köşe $S$ içindedir. Tek sayıda köşesi olan en çok $\lvert S \rvert$ bileşen $S$ içinde bir eş bulur, bu yüzden en az $\operatorname{odd}(G - S) - \lvert S \rvert$ tanesi serbest bir köşe içerir. Bir eşleme $2\lvert M \rvert$ köşeyi örter, bu yüzden her $S$ için $2\lvert M \rvert \le n - \operatorname{def}_G(S)$ olur.
:::

::: lean prop:gmat-deficiency-parity
:::

::: example
@fig:gmat-opening içinde $S = \{s, t\}$ kümesi $\operatorname{odd}(G - S) - \lvert S \rvert = 4 - 2 = 2$ verir. Yani her eşleme en az iki öğrenciyi serbest bırakır ve $\nu(G) \le 5$ olur. $\{sa, bc, de, tf, hi\}$ eşlemesinin beş ayrıtı vardır, bu yüzden $\nu(G) = 5$ ve $\operatorname{def}(G) = 2$ olur.
:::

@sec:gmat-tutte-berge, önermedeki sınıra her zaman ulaşıldığını ispatlar: bir $S$ kümesi sayımı kesin yapar.

::: check chk:gmat-odd-components
1. $K_{1,3}$ yıldızının ve $P_5$ yolunun $\nu$ ve $\operatorname{def}$ değerlerini bulun.
2. @fig:gmat-odd-cycle içinde $r\,d\,c\,b\,a\,f$ yolu boyunca yapılan değişim hangi eşlemeyi verir?
3. $n$ çift olsun. Her $S$ kümesi için $\operatorname{odd}(G - S)$ ile $\lvert S \rvert$ sayılarının paritesinin aynı olduğunu gösterin.
:::
