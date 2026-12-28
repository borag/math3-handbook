---
title: Rank ve devreler
source: content/C7-combinatorial-optimization/08-matroids/02-mati-rank.md
source_hash: "cc1610b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılış çizgesinin $c, f, g, i, h$ ayrıtlarını alın. Döngü olmadan bunların kaçını tutabiliriz? $f, g, i$ ayrıtları 3, 5, 6 üçgenini oluşturur, öbür ikisi ona tutunur. Demek ki dördünü tutabiliriz. Genel olarak bir $S$ ayrıt kümesi $n$ köşe üzerinde belli sayıda bileşen bırakır ve $S$'deki bir en büyük ormanın ayrıt sayısı $n$ eksi bu sayıdır (@prop:tree-forest-edges). $S = \{c, f, g, h, i\}$ için bileşenler $\{1, 3, 4, 5, 6\}$ ve $\{2\}$'dir ve $6 - 2 = 4$'tür. Böyle bir sayı her matroidde vardır.

## Rank fonksiyonu

$M = (E, \mathcal{I})$ bir matroid olsun. $S \cup \{e\}$ yerine $S + e$, $S \setminus \{e\}$ yerine $S - e$ yazarız. D12, bir $S$ kümesinin bütün maksimal bağımsız alt kümelerinin aynı büyüklükte olduğunu ispatladı (@def:grd-matroid-base tanımından sonra). Bu sayıya, $S$'nin bir fonksiyonu olarak bir ad verilir.

::: definition def:mati-rank (Rank fonksiyonu)
$E$ üzerindeki bir $M$ **matroidin rank fonksiyonu** (rank function of a matroid), her $S \subseteq E$ kümesine $S$'nin bağımsız bir alt kümesinin en büyük büyüklüğü olan $r(S)$'yi atar. Birkaç matroid varsa $r_M$ ya da $r_1$ ve $r_2$ yazarız. $M$'nin rankı $r(E)$'dir.
:::

Demek ki bir $S$ kümesi ancak ve ancak $r(S) = \lvert S \rvert$ ise bağımsızdır. $n$ köşeli bir çizgenin matroidinde $r(S) = n - c(S)$'dir; burada $c(S)$, $(V, S)$ çizgesinin bileşen sayısıdır. Bir matrisin sütunlarının matroidinde $r(S)$, bu sütunlardan oluşan matrisin rankıdır.

Eşit büyüklüklerin bir sonucunu tekrar tekrar kullanırız: *$S$'nin her bağımsız alt kümesi, $S$ içinde $r(S)$ elemanlı bir bağımsız kümeye genişletilebilir*. Başka eleman eklenemeyene kadar $S$'nin elemanlarını ekleyin.

::: lemma lem:mati-no-gain (Kazanç yok) {lean="none: not in Mathlib in this form"}
$S, T \subseteq E$ olsun ve her $e \in T$ için $r(S + e) = r(S)$ olsun. O zaman $r(S \cup T) = r(S)$'dir.
:::

::: proof
$K$, $S$'nin maksimal bir bağımsız alt kümesi olsun. $e \in T \setminus S$ için $K + e$ kümesi bağımlıdır, çünkü $r(S + e) = \lvert K \rvert$'dir. Demek ki $K$, $S \cup T$'de de maksimaldir.
:::

::: theorem thm:mati-rank-axioms (Rankın aksiyomları) {lean="none: Mathlib has the third axiom as Matroid.eRk_inter_add_eRk_union_le"}
$E$ sonlu bir küme ve $r$, $E$'nin alt kümelerinden tam sayılara bir fonksiyon olsun. O zaman $r$, ancak ve ancak bütün $S, T \subseteq E$ için aşağıdakiler geçerliyse $E$ üzerindeki bir matroidin rank fonksiyonudur:

1. $0 \le r(S) \le \lvert S \rvert$;
2. $S \subseteq T$ ise $r(S) \le r(T)$;
3. $r(S \cup T) + r(S \cap T) \le r(S) + r(T)$.

Matroid tektir. Bağımsız kümeleri, $r(S) = \lvert S \rvert$ olan $S$ kümeleridir.
:::

::: proof
$r$ bir matroidin rank fonksiyonu olsun. İlk iki özellik tanımdan açıktır. Üçüncüsü için $K$, $S \cap T$'nin maksimal bir bağımsız alt kümesi olsun ve onu $S \cup T$'nin $r(S \cup T)$ elemanlı bir bağımsız $B$ alt kümesine genişletin. O zaman $K$ maksimal olduğundan $B \cap S \cap T = K$'dir. $B \cap S$ ve $B \cap T$ kümeleri bağımsızdır ve birleşimleri $B$'dir. Demek ki
$$ r(S) + r(T) \ge \lvert B \cap S \rvert + \lvert B \cap T \rvert = \lvert B \rvert + \lvert B \cap S \cap T \rvert = r(S \cup T) + r(S \cap T) . $$
Bağımsız kümelerin, $r(S) = \lvert S \rvert$ olan kümeler olduğunu da gördük. Demek ki rank fonksiyonu bu olan matroid tektir. Karşıtı, yani üç özelliğin bir matroid verdiği, @exr:mati-rank-to-independent alıştırmasıdır. O zamana kadar yalnızca burada ispatlanan yönü kullanırız.
:::

Üçüncü özelliği taşıyan bir fonksiyona *alt modüler* denir. Eşitlik olabilir, kesin eşitsizlik de olabilir. Açılış çizgesinde $S = \{b, c\}$ ve $T = \{b, h\}$ olsun. O zaman $b, c, h$ bir döngü oluşturduğundan $r(S \cup T) + r(S \cap T) = 2 + 1$ ve $r(S) + r(T) = 2 + 2$'dir. İki küme birlikte yeni bir şey kazandırmaz.

::: pitfall pit:mati-maximal (İki matroid için maksimal, en büyük demek değildir)
Bir matroidde $S$'nin her maksimal bağımsız alt kümesi bir en büyük bağımsız alt kümedir. İki matroid için bu yanlıştır. Kısım 8.1'in $\{a, b, c, d\}$ kümesi maksimal bir ortak bağımsız kümedir ve $\{c, e, f, g, h\}$ daha büyüktür.
:::

## Devreler

::: definition def:mati-circuit (Devre)
Her $e \in C$ için $C - e$ bağımsız olacak biçimdeki bağımlı bir $C$ kümesine **matroidin devresi** (circuit of a matroid) denir. $\{e\}$ bir devreyse $e$ elemanına *ilmek* denir. İlmek olmayan iki $e \neq f$ elemanına, $\{e, f\}$ bir devreyse *paralel* denir.
:::

Her bağımlı küme bir devre içerir: küme bağımlı kaldığı sürece eleman çıkarın. Bir çizgenin matroidinde devreler, döngülerin ayrıt kümeleridir. Çizgenin bir ilmeği bir ayrıtlı bir döngüdür ve iki paralel ayrıt iki ayrıtlı bir döngü oluşturur. Sözcükler buradan gelir.

Bir ağaç artı bir ayrıtın tam olarak bir döngüsü vardır ve bu döngünün herhangi bir ayrıtını çıkarabiliriz (@prop:tree-exchange). Aynısı her matroidde geçerlidir. İki matroid için algoritma bu lemma üzerine kurulur.

::: lemma lem:mati-unique-circuit (Tek bir yeni devre) {lean="none: Mathlib has the unique circuit as Matroid.fundCircuit"}
$I$ bağımsız, $I + e$ bağımlı olsun. O zaman $I + e$ tam olarak bir $C$ devresi içerir. Bu devre $e$'yi içerir. $y \in I$ için $I - y + e$ kümesi ancak ve ancak $y \in C$ ise bağımsızdır.
:::

::: proof
$I + e$ bağımlı olduğundan bir devre içerir. $C$, $I + e$'deki herhangi bir devre olsun. $I$'nın bir alt kümesi değildir, dolayısıyla $e \in C$'dir.

$y \in I$ olsun ve $I - y + e$ bağımsız olsun. O zaman $C \not\subseteq I - y + e$'dir, dolayısıyla $y \in C$'dir. Tersine $y \in C$ ve $y \neq e$ olsun. $C - y$ kümesi bağımsızdır. Onu $I + e$ içinde $r(I + e) = \lvert I \rvert$ elemanlı bağımsız bir $J$ kümesine genişletin. $y$ elemanı $J$'de değildir, yoksa $C \subseteq J$ olurdu. Demek ki $J = I + e - y$'dir ve bu küme bağımsızdır.

Demek ki $C$, $e$'den ve $I - y + e$'nin bağımsız olduğu bütün $y \in I$'lardan oluşur. Bu betimleme $C$'nin seçimine bağlı değildir, dolayısıyla yalnızca bir devre vardır.
:::

$e$ bir ilmekse $C = \{e\}$'dir ve hiçbir değiştirme olanaklı değildir.

## Dört tür matroid

@fig:mati-rank, kullandığımız her türden bir matroidi, birer devreyle gösterir.

::: figure fig:mati-rank {fig=c7-mati-rank width=0.98}
Dört matroid ve her birinde renkli bir devre. (a) Bir çizgenin ayrıtları: bir döngü. (b) Düzlemde vektörler: hiçbir ikisi paralel olmayan üç vektör. (c) Beş elemanın, sınırları 2 ve 1 olan iki sınıfa bir bölüntüsü: birinci sınıfın üç elemanı. (d) İki parçalı bir çizge: 1, 2, 3 köşelerinin yalnızca iki komşusu vardır ve bu köşelerin herhangi ikisi eşlenebilir.
:::

*Çizgeler* ve *vektörler* D12'den bilinir. Vektörler için değiştirme aksiyomu, A1'in değiştirme lemmasıdır (@thm:exchange). Kısım 8.1'in renkleri üçüncü türü verir.

::: definition def:mati-partition (Bölüntü matroidi)
$E$, ayrık $E_1, \dots, E_k$ kümelerinin birleşimi ve $d_1, \dots, d_k \ge 0$ tam sayılar olsun. Bağımsız kümeleri şunlar olan matroide, bu sınıflar ve sınırlarla verilen **bölüntü matroidi** (partition matroid) denir:
$$ \mathcal{I} = \{ I \subseteq E : \lvert I \cap E_i \rvert \le d_i \ \text{ şunlar için: } i = 1, \dots, k \} . $$
:::

Bu bir matroiddir. İlk iki aksiyom açıktır. $I, J \in \mathcal{I}$ ve $\lvert I \rvert < \lvert J \rvert$ ise bir sınıf için $\lvert I \cap E_i \rvert < \lvert J \cap E_i \rvert \le d_i$'dir ve $J \setminus I$'nın bu sınıftaki bir elemanı $I$'ya eklenebilir. Rank şudur:
$$ r(S) = \sum_{i=1}^{k} \min \{ \lvert S \cap E_i \rvert, \, d_i \} . $$ {#eq:mati-partition-rank}
Devreler, bir $E_i$ sınıfının $d_i + 1$ elemanlı kümeleridir. Bütün sınırlar 1'e eşitse $r(S)$, $S$'nin kesiştiği sınıfların sayısıdır. Renkli ayrıtlar için bu, $S$'deki renk sayısıdır.

*Eşlemeler.* $G$, tarafları $X$ ve $Y$ olan iki parçalı bir çizge olsun. Bir $I \subseteq X$ kümesine, $I$'nın bütün köşelerini örten bir eşleme varsa bağımsız deyin. Bu kümeler $X$ üzerinde bir matroiddir; bu, $G$'nin [transversal matroidi]{.idx}dir. Değiştirme aksiyomu burada apaçık değildir. Onu @exr:mati-transversal alıştırmasında Kısım 8.7'nin birleşimleriyle ispatlıyoruz ve daha önce kullanmıyoruz. Hall teoremi gereğince (@thm:hall) bir devre, komşularının sayısı $\lvert C \rvert$'den az olan ve böyle bir has alt kümesi olmayan bir $C \subseteq X$ kümesidir.

::: example ex:mati-ranks (Aynı kümelerin iki rankı)
$d, f, g, i$ ayrıtlarının rengi 4 olmak üzere açılış çizgesini alın; $r_1$ çizge için, $r_2$ renkler için rank olsun. $S = \{a, b, c, e, h\}$ için çizgenin bileşenleri $\{1, 2, 4, 5\}$, $\{3\}$, $\{6\}$'dır, dolayısıyla $r_1(S) = 6 - 3 = 3$'tür. $S$'deki renkler 1, 2, 3, 5'tir, dolayısıyla $r_2(S) = 4$'tür. Geri kalan $T = \{d, f, g, i\}$ için, $f, g, i$ bir döngü oluşturduğundan $r_1(T) = 3$ ve $r_2(T) = 1$ elde ederiz. $T$ kümesinin birinci matroidde $\{f, g, i\}$ devresi vardır. İkincisinde elemanlarının her ikilisi bir devredir.
:::

::: check chk:mati-rank
1. $U_{k,n}$ düzgün matroidinin rank fonksiyonu nedir ve devreleri nelerdir?
2. Açılış çizgesinde $I = \{a, b, c, d\}$ olsun. $I + f$'deki devreyi ve orman olan bütün $I - y + f$ kümelerini bulun.
3. $r(S + e) = r(S)$ olsun. Her $T \supseteq S$ için $r(T + e) = r(T)$ olduğunu gösterin.
4. $E$ üzerindeki bir matroidin devresi yoktur. Bu hangi matroiddir?
:::
