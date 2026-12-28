---
title: Matroid kesişimi teoremi
source: content/C7-combinatorial-optimization/08-matroids/05-mati-intersection.md
source_hash: "be971904"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$ bisiklet yolunun rengi 4 olmak üzere dokuz bisiklet yoluna geri dönün. Program yalnızca dört bisiklet yolunun sığdığını söyler. Ayrıtları $S = \{a, b, c, e, h\}$ ve geri kalan $T = \{d, f, g, i\}$ olarak ayırın. $S$ yalnızca dört köyü birleştirdiğinden, döngüsü olmayan bir kümenin $S$'de en çok $r_1(S) = 3$ ayrıtı vardır. Renkleri farklı bir kümenin $T$'de en çok $r_2(T) = 1$ ayrıtı vardır. Demek ki ikisi için de iyi olan bir kümenin en çok $3 + 1 = 4$ ayrıtı vardır. Bu küçük toplam maksimumu ispatlar ve @fig:mati-certificate onu gösterir.

## Her zaman ulaşılan bir sınır

$M_1$ ve $M_2$, aynı $E$ kümesi üzerinde, rank fonksiyonları $r_1$ ve $r_2$ olan iki matroid olsun. İkisinde de bağımsız olan en büyük bir küme bulma problemine **matroid kesişimi** (matroid intersection) denir. Böyle kümelere *ortak bağımsız kümeler* deriz. Bunların her biri, örneğin $I$, ve her $S \subseteq E$ için şu geçerlidir:
$$ \lvert I \rvert = \lvert I \cap S \rvert + \lvert I \setminus S \rvert \le r_1(S) + r_2(E \setminus S) . $$ {#eq:mati-weak}

::: theorem thm:mati-intersection (Edmonds: matroid kesişimi) {lean="none: not in Mathlib; checked by the Go tests, the easy half in exr:mati-lean-bound"}
$M_1$ ve $M_2$, $E$ üzerinde, rank fonksiyonları $r_1$ ve $r_2$ olan matroidler olsun. O zaman
$$ \max \{ \lvert I \rvert : I \text{, şunlarda bağımsız: } M_1 \text{ ve } M_2 \} = \min_{S \subseteq E} \big( r_1(S) + r_2(E \setminus S) \big) . $$
:::

::: figure fig:mati-certificate {fig=c7-mati-certificate width=0.72}
Bir sertifika. Düz çizgili ayrıtlar $S = \{a, b, c, e, h\}$, kesikli ayrıtlar rengi 4 olan bütün ayrıtlardır. Düz çizgili ayrıtlar geriye üç parça bırakır, dolayısıyla $r_1(S) = 6 - 3 = 3$'tür. Kesikli ayrıtların bir rengi vardır, dolayısıyla $r_2(E \setminus S) = 1$'dir. Renkleri farklı bir ağaç yoktur ve maksimum dört ayrıttır.
:::

İspat bir elemanı iki yolla, silmeyle ve daraltmayla çıkarır ve iki sonucu alt modülerlikle birleştirir.

::: proof
$\le$ eşitsizliği @eq:mati-weak eşitsizliğidir. $\lvert E \rvert$ üzerinden tümevarımla, bir ortak bağımsız küme ile bir $S$ için sayıların aynı olduğunu gösteririz. $E = \emptyset$ için iki sayı da 0'dır.

Önce her elemanın $M_1$'de ya da $M_2$'de bir ilmek olduğunu varsayın. $S$, $M_1$'in ilmeklerinin kümesi olsun. O zaman $r_1(S) = 0$'dır ve $E \setminus S$'nin elemanları $M_2$'nin ilmekleridir, dolayısıyla $r_2(E \setminus S) = 0$'dır. Boş kümenin büyüklüğü 0'dır.

Şimdi $e$ iki matroidin hiçbirinde ilmek olmasın. $k$, bütün $S \subseteq E$ üzerinde $r_1(S) + r_2(E \setminus S)$'nin minimumu olsun. Hiçbir ortak bağımsız kümenin $k$ elemanı olmadığını varsayın. Bir çelişki arıyoruz. $E' = E - e$ olsun.

*Silme.* $M_1 \setminus e$ ve $M_2 \setminus e$ matroidlerinin $k$ elemanlı bir ortak bağımsız kümesi yoktur. Tümevarımla şunu sağlayan bir $S \subseteq E'$ kümesi vardır:
$$ r_1(S) + r_2(E' \setminus S) \le k - 1 . $$

*Daraltma.* $I$, $M_1 / e$ ve $M_2 / e$'nin bir ortak bağımsız kümesiyse $I + e$, $M_1$ ve $M_2$'nin bir ortak bağımsız kümesidir. Demek ki $\lvert I \rvert \le k - 2$'dir. Tümevarımla ve $r_i(\{e\}) = 1$ olmak üzere @eq:mati-contraction-rank rank formülüyle, şunu sağlayan bir $T \subseteq E'$ kümesi vardır:
$$ \big( r_1(T + e) - 1 \big) + \big( r_2((E' \setminus T) + e) - 1 \big) \le k - 2 . $$
$(E' \setminus T) + e = E \setminus T$ olduğundan bu, $r_1(T + e) + r_2(E \setminus T) \le k$ der.

*Birlikte.* İki sonucu toplayın. $r_1$ için $S$ ve $T + e$ kümeleriyle, $r_2$ için $E' \setminus S$ ve $E \setminus T$ kümeleriyle alt modülerlik şunu verir:
$$ \big[ r_1(S \cap T) + r_2(E \setminus (S \cap T)) \big] + \big[ r_1((S \cup T) + e) + r_2(E \setminus ((S \cup T) + e)) \big] \le 2k - 1 . $$
Gerçekten, $S \cap (T + e) = S \cap T$ ve $S \cup (T + e) = (S \cup T) + e$'dir. $E' \setminus S$ ile $E \setminus T$'nin birleşimi $E \setminus (S \cap T)$, kesişimi $E' \setminus (S \cup T)$'dir. Ama $k$'nin seçimi gereğince iki köşeli parantezin her biri en az $k$'dir. Bu bir çelişkidir.
:::

İspat bize kümeyi nasıl bulacağımızı söylemez. Bir sonraki kısım söyler ve ikinci bir ispat verir.

::: corollary cor:mati-common-base (Ortak bir taban) {lean="none: a case of the theorem"}
$r_1(E) = r_2(E) = r$ olsun. İki matroidin ancak ve ancak her $S \subseteq E$ için $r_1(S) + r_2(E \setminus S) \ge r$ ise ortak bir tabanı vardır.
:::

## Açılış sorusunun cevabı

::: corollary cor:mati-rainbow (Renkleri farklı ağaçlar) {lean="none: checked by the Go tests"}
$G$, ayrıtları renkli bağlantılı bir çizge olsun. $G$'nin, hiçbir rengin iki kez gelmediği bir kapsayan ağacı ancak ve ancak şu durumda vardır: her $k \ge 0$ için, herhangi $k$ rengin bütün ayrıtlarını çıkarmak geriye en çok $k + 1$ bileşen bırakır.
:::

::: proof
$M_1$ çizgenin matroidi, $M_2$ renklerin, sınırları 1 olan bölüntü matroidi olsun. $n$ köşe sayısı olsun. $n - 1$ elemanlı bir ortak bağımsız küme gerekir. @thm:mati-intersection gereğince bu, ancak ve ancak her $S$ için $r_1(S) + r_2(E \setminus S) \ge n - 1$ ise vardır. $k$, $E \setminus S$'deki renklerin sayısı olsun. $S$'den bu $k$ rengin bütün öbür ayrıtlarını çıkarırsak $r_2(E \setminus S)$ yine $k$'dir ve $r_1(S)$ büyümez. Demek ki $k$ rengin bütün ayrıtlarını çıkararak elde ettiğimiz $S$ kümelerine bakmak yeter. Bunlar için koşul $(n - c(S)) + k \ge n - 1$, yani $c(S) \le k + 1$'dir.
:::

Bu, Kısım 8.1'de verilen sözdür: renkleri farklı bir ağaç yoksa bunu bir renk kümesi ispatlar.

## Yeniden Kőnig ve Hall

::: example ex:mati-bipartite (İki bölüntü matroidi)
$G$, tarafları $X$ ve $Y$ olan iki parçalı bir çizge olsun. Ayrıt kümesi üzerinde iki bölüntü matroidimiz vardır. $M_1$'de bir küme $X$'in her köşesini, $M_2$'de $Y$'nin her köşesini en çok bir kez kullanabilir. Ortak bağımsız kümeler tam olarak eşlemelerdir.

$X = \{1, 2, 3\}$, $Y = \{p, q, s\}$ ve $1p, 2p, 3p, 3q, 3s$ ayrıtlarını alın. En büyük eşlemenin iki ayrıtı vardır, örneğin $1p, 3q$. $S = \{3p, 3q, 3s\}$ olsun. Bu ayrıtların $X$'teki ucu aynıdır, 3'tür, dolayısıyla $r_1(S) = 1$'dir. Öbür iki ayrıtın $Y$'deki ucu aynıdır, $p$'dir, dolayısıyla $r_2(E \setminus S) = 1$'dir. Toplam 2'dir ve 3 ve $p$ köşeleri bütün ayrıtları örter.
:::

Bu rastlantı değildir. Genel olarak $X'$, $S$'nin $X$'teki uçlarının, $Y'$ de $E \setminus S$'nin $Y$'deki uçlarının kümesi olsun. O zaman $r_1(S) + r_2(E \setminus S) = \lvert X' \rvert + \lvert Y' \rvert$'dür ve $X' \cup Y'$ her ayrıtla kesişir. Demek ki toplamın en küçük değeri, en küçük bir köşe örtüsünün büyüklüğü olan $\beta(G)$'den küçük değildir. @thm:mati-intersection gereğince bu büyüklükte bir eşleme vardır ve bir eşleme hiçbir zaman bir köşe örtüsünden büyük değildir. Demek ki $\nu(G) = \beta(G)$'dir ve Kőnig teoremini yeniden ispatlamış olduk (@thm:konig). Bu teorem, sınırları 1 olan iki bölüntü matroidi için $S$ kümesinin bir köşeler kümesi olarak okunabileceğini söyler.

Hall teoremi de (@thm:hall) çıkar ve daha çoğunu ispatlayabiliriz. Rado aşağıdaki biçimi 1942'de buldu [@rado1942]. Seçtiğimiz elemanlar yalnızca farklı olmakla kalmamalıdır. Bağımsız bir küme oluşturmalıdır.

::: proposition prop:mati-rado (Rado: bağımsız temsilciler) {lean="none: Mathlib has Hall's theorem, not Rado's"}
$A_1, \dots, A_n$, $E$'nin alt kümeleri ve $M$, $E$ üzerinde, rank fonksiyonu $r$ olan bir matroid olsun. $\{a_1, \dots, a_n\}$ bağımsız olacak biçimde farklı $a_1 \in A_1, \dots, a_n \in A_n$ elemanları ancak ve ancak şu koşul sağlanırsa vardır:
$$ r \Big( \bigcup_{i \in J} A_i \Big) \ge \lvert J \rvert \qquad \text{şunların hepsi için: } J \subseteq \{1, \dots, n\} . $$
:::

::: proof
Elemanlar varsa $J$'nin birleşimi, $i \in J$ olan $a_i$'lerin bağımsız kümesini içerir ve koşul sağlanır.

Karşıtı için $P$, $e \in A_i$ olan bütün $(i, e)$ ikililerinin kümesi olsun. $P$ üzerinde iki matroid alırız. $M_1$'de her $i$ sayısı en çok bir ikilide geçebilir. $M_2$'de bir ikililer kümesi, ikinci bileşenlerinin hepsi farklıysa ve $M$'nin bağımsız bir kümesini oluşturuyorsa bağımsızdır. Bu bir matroiddir: her $e$ elemanının yerine paralel kopyalar koyduk ve bir ikililer kümesinin rankı, ikinci bileşenlerinin kümesinin $r$ değeridir. $n$ ikilisi olan bir ortak bağımsız küme arıyoruz.

$S \subseteq P$ olsun ve $J$, $S$'de geçmeyen $i$ sayılarının kümesi olsun. O zaman $r_1(S) = n - \lvert J \rvert$'dir. $P \setminus S$ kümesi $i \in J$ olan bütün $(i, e)$ ikililerini içerir, dolayısıyla $r_2(P \setminus S) \ge r(\bigcup_{i \in J} A_i) \ge \lvert J \rvert$'dir. Toplam en az $n$'dir ve @thm:mati-intersection, $n$ ikiliyi verir.
:::

$E$'nin bütün alt kümeleri bağımsızsa $r(S) = \lvert S \rvert$'dir ve bu, Hall teoremidir. $M$'nin kendisi bir bölüntü matroidi ya da bir transversal matroidse aynı anda iki aile için koşullar elde ederiz (@exr:mati-common-representatives).

::: check chk:mati-intersection
1. Açılış çizgesinin altı elemanlı bir ortak bağımsız kümesi olmadığını ispatlayan bir $S$ kümesi bulun.
2. $M_1 = M_2$ olsun. Teorem ne söyler ve minimumu hangi $S$ verir?
3. $M_2 = M_1^*$ olsun. Ortak bir tabanın ancak ve ancak $E$, $M_1$'in iki ayrık tabanının birleşimiyse var olduğunu gösterin.
4. @fig:mati-certificate resmindeki çizgede hangi $k$ ve hangi renkler @cor:mati-rainbow koşulunu bozar?
:::
