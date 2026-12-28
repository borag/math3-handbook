---
title: Çözümler
source: content/C7-combinatorial-optimization/08-matroids/solutions.md
source_hash: "5a2da140"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mati-opening
1. Zincir $i, d, f, a, e, b, h$'dir. $i, f, e, h$ ayrıtları girer, $d, a, b$ çıkar. Sonuç $\{c, e, f, h, i\}$'dir.
2. Evet. $i$ ve $h$'yi alır, $g$'yi reddeder (4 rengi kullanılmıştır), $f$ ve $e$'yi alır, $d$'yi reddeder (4 rengi), $c$'yi alır ve o zaman $\{c, e, f, h, i\}$ ağacı tamamdır.
3. Örneğin $\{a, c, d, g, h\}$. Renkler 1, 3, 4, 4, 5'tir ve ayrıtlar altı köyün hepsini birbirine bağlar.
4. Bir kapsayan ağacın beş ayrıtı vardır, dolayısıyla beş renk gerekir. $k = 4$ alın: bütün ayrıtları çıkarmak geriye $6 > 4 + 1$ parça bırakır.
:::

::: answer chk:mati-rank
1. $r(S) = \min \{\lvert S \rvert, k\}$. Devreler, $k + 1$ elemanlı bütün kümelerdir. $k = n$ için devre yoktur.
2. Devre $\{a, c, d, f\}$, yani $1, 2, 3, 5$ döngüsüdür. Ormanlar $I - a + f$, $I - c + f$ ve $I - d + f$'dir.
3. $e \notin T$ ise $S + e$ ve $T$ için alt modülerlik gereğince $r(T + e) + r(S) \le r(S + e) + r(T)$'dir. Demek ki $r(T + e) \le r(T)$'dir.
4. Her bağımlı küme bir devre içerir. Demek ki $E$'nin bütün alt kümeleri bağımsızdır.
:::

::: answer chk:mati-dual
1. $k$ elemanlı kümelerin tümleyenleri $n - k$ elemanlı kümelerdir. Demek ki dual $U_{n-k,n}$'dir.
2. $r^*(\{b, h\}) = 2 + r(E \setminus \{b, h\}) - r(E) = 2 + 4 - 5 = 1$. Demek ki $\{b, h\}$, dual matroidin bir devresidir. Bunlar 4 köşesindeki iki ayrıttır ve her kapsayan ağaç bunların en az birini içerir.
3. Bir $I$ kümesi, $I + a$ bir ormansa $M / a$'da bağımsızdır. Tabanlar $\{b\}$ ve $\{c\}$'dir. Demek ki, $a$'nın uçları birleştirildikten sonraki çizgede olduğu gibi, $b$ ve $c$ paraleldir.
4. @eq:mati-dual-rank gereğince $r^*(E) = \lvert E \rvert + r(\emptyset) - r(E)$'dir ve $r(\emptyset) = 0$'dır. $n$ köşeli, $m$ ayrıtlı ve $f$ yüzlü bir düzlem çizgesi için bu, $(n - 1) + (f - 1) = m$, yani Euler formülüdür.
:::

::: answer chk:mati-polytope
1. $y_{\{a\}} = 0$, $y_{\{a, b\}} = 3$, $y_{\{a, b, c\}} = 1$. Değer $3 \cdot 2 + 1 \cdot 2 = 8 = 4 + 4$'tür. $\{a, b\}$ ve $\{a, b, c\}$ dışındaki bütün kümelerin sayısı 0'dır.
2. Evet. $S$, ağırlığı en az $t$ olan bütün elemanların kümesi olsun. Daha küçük ağırlıklı bir eleman varsa sınırdaki $y_S$ çarpanı pozitiftir ve her en ağır $B$ tabanı için $\lvert B \cap S \rvert = r(S)$'dir. Demek ki $B$'nin ağırlığı en az $t$ olan elemanlarının sayısı bütün en ağır tabanlar için aynıdır.
3. $0 \le x_e \le 1$ ve $x(E_i) \le d_i$ eşitsizlikleri yeter. @eq:mati-partition-rank gereğince bir $S$ kümesinin eşitsizliği, her sınıf için bir ya da daha çok olmak üzere böyle eşitsizliklerin toplamıdır.
4. $x = \tfrac13 (1, 1, 0) + \tfrac13 (1, 0, 1) + \tfrac13 (0, 1, 1)$.
:::

::: answer chk:mati-intersection
1. $S = E$, $r_1(E) + r_2(\emptyset) = 5$ verir. Beş renk olduğundan $S = \emptyset$ de işler.
2. Maksimum $r(E)$'dir ve minimuma $S = E$ ve $S = \emptyset$ için ulaşılır. Öbür kümeler için $r(S) + r(E \setminus S) \ge r(E)$ alt modülerliktir.
3. Bir ortak $B$ tabanı $M_1$'in bir tabanıdır ve $M_1^*$'ın bir tabanı olarak bir tabanın tümleyenidir. Demek ki $B$ ve $E \setminus B$'nin ikisi de $M_1$'in tabanlarıdır.
4. 4 rengiyle $k = 1$: çıkarma geriye $3 > 2$ parça bırakır.
:::

::: answer chk:mati-algorithm
1. $i, d, f, a, e, b, h$ yolu. $\{c, e, f, h, i\}$ kümesini verir.
2. Başlangıçlar ve bitişler aynı elemanlardır. Demek ki her yolun yalnızca bir elemanı vardır ve algoritma, ağırlıksız açgözlü seçimdir.
3. Birinci matroidden hiçbiri, çünkü $I - y + x$, $M_1$'de hiçbir zaman bağımsız değildir. İkinci matroidin yayları $I$'nın dışındaki elemanlara girmez. Demek ki $x$'e hiçbir yay girmez ve $x$ bir başlangıç değildir.
4. Sonuncusu dışında her arama bir eleman ekler ve $I$'nın en çok $\lvert E \rvert$ elemanı vardır.
:::

::: answer chk:mati-union
1. Birleşimin bağımsız kümeleri en çok $1 + 2 = 3$ elemanlı kümelerdir. Bu $U_{3,4}$'tür.
2. Tek köşeli dört sınıfa bölüntü. $6$ ayrıt vardır ve üç ağaç $3 \cdot 3 = 9$ ayrıt gerektirir.
3. 7 köşeli bir ormanın en çok 6 ayrıtı vardır ve $13 > 12$'dir.
4. Bir ilmek hiçbir ormanda değildir, dolayısıyla hiçbir sayıda orman onu örtmez. Bir ilmek hiçbir kapsayan ağaçta da değildir ve hiçbir zaman iki sınıfı birleştirmez. Demek ki ilmekler @thm:mati-tree-packing teoreminin iki tarafında da hiçbir şeyi değiştirmez.
:::

::: answer chk:mati-weighted
1. Bir kapsayan ağacın üç ayrıtı vardır. Yalnızca $a, b, c$ için $w_1 = 1$'dir ve bunlar bir üçgen oluşturur, dolayısıyla hiçbir ağacın ağırlığı 2'den büyük değildir. Bölüntü matroidinin bir tabanının her renkten bir ayrıtı vardır. $w_2$'nin en iyi değerleri 3 rengi için 0, 1 rengi için 5 ve 2 rengi için 1'dir. Toplam 6'dır. $\{a, b, d\}$ kümesinin ağırlıkları $1 + 1 + 0 = 2$ ve $0 + 5 + 1 = 6$'dır.
2. $y^1_S = 1$ ile $S = \{a, b, c\}$ için ve bütün öbür kümeler için sıfırlarla.
3. Örneğin $\{a, b, d\}$ ve $\{a, c, e\}$ vektörlerinin orta noktası, yani $(1, \tfrac12, \tfrac12, \tfrac12, \tfrac12)$. Hiçbir çözümün değeri 8'den büyük değildir. @thm:mati-intersection-polytope gereğince her çözüm ortak bağımsız kümelerin bir ortalamasıdır ve bunların hiçbirinin ağırlığı 8'in üstünde değildir.
4. $w_1 = w$ ve $w_2 = 0$.
:::

::: answer chk:mati-computing
1. $S$'nin elemanlarını sayın ve en çok $k$ tane varsa evet cevabını verin. Bu en çok $\lvert S \rvert$ adım gerektirir.
2. $I$ kümesi $n$ köşe üzerinde bir ormandır. Ayrıca yalnızca $n - 1$ renk vardır.
3. Algoritma ilk iki matroid için bir tane en büyük küme döndürür. Aynı büyüklükte başka bir küme iyi olduğu hâlde ya da doğru cevap daha küçük bir küme olduğu hâlde bu küme üçüncüsü için başarısız olabilir. İki matroidin bütün ortak bağımsız kümelerini denemek üstel zaman alabilir.
4. Elemanlar, bir ayrıt ile uçlarından birinin altı $(e, u)$ ikilisidir. Her köşe en çok bir kez geçiyorsa bir küme bağımsızdır. İkililer $\{(e, u), (e, v)\}$'dir. Bir üçgenin herhangi iki ayrıtının ortak bir köşesi vardır, dolayısıyla cevap bir ikilidir.
:::

## Alıştırmalar

::: solution exr:mati-double-edge-ranks
$\{a, b\}$ dışında her küme için rank $\min \{\lvert S \rvert, 2\}$'dir ve $r(\{a, b\}) = 1$'dir. Devreler $\{a, b\}$, $\{a, c, d\}$ ve $\{b, c, d\}$'dir. Tabanlar, $\{a, b\}$ dışında bütün ikililerdir: bunlardan beş tane vardır.
:::

::: solution exr:mati-cycle-dual
$M$'nin tabanları $n - 1$ ayrıtlı kümelerdir. Demek ki $M^*$'ın tabanları bir elemanlı kümelerdir, $S \neq \emptyset$ için $r^*(S) = 1$'dir ve $M^*$'ın devreleri bütün ikililerdir. Bu, iki köşeli ve $n$ paralel ayrıtlı bir çizgenin matroididir. Bu aynı zamanda döngünün dual çizgesidir: döngünün iki yüzü vardır ve her ayrıt bunların arasındadır.
:::

::: solution exr:mati-not-a-matroid
Eşlemeler $\emptyset$, $\{a\}$, $\{b\}$, $\{c\}$ ve $\{a, c\}$'dir. $\{b\}$'ye ne $a$ ne de $c$ eklenebilir, dolayısıyla değiştirme aksiyomu $\{b\}$ ve $\{a, c\}$ için geçerli değildir. $2, 3, 2$ ağırlıklarıyla açgözlü algoritma $b$'yi alır ve 3 değeriyle durur, ama $\{a, c\}$'nin değeri 4'tür. Yol, bir tarafta $1, 3$, öbür tarafta $2, 4$ köşeleri olmak üzere iki parçalıdır. Birinci bölüntü matroidinde $b$ ve $c$'nin ortak ucu 3 köşesidir ve bunlar bir sınıftadır, $a$ öbür sınıftadır. İkincisinde $a$ ve $b$'nin ortak ucu 2 köşesidir ve bunlar bir sınıftadır. Bütün sınırlar 1'dir.
:::

::: solution exr:mati-arboricity-k7
7 köşeli bir ormanın en çok 6 ayrıtı vardır, $K_7$'nin 21 ayrıtı vardır. $21 > 3 \cdot 6$ olduğundan en az 4 orman gerekir. Genel olarak $u$ köşeli bir $U$ kümesi $\binom{u}{2} / (u - 1) = u / 2$ verir. Demek ki @thm:mati-arboricity gereğince $n \ge 2$ için $K_n$'nin ağaçsallığı $\lceil n / 2 \rceil$'dir.

$K_7$ için $0, \dots, 6$ köşelerini alın. Şu dört orman bütün ayrıtları örter:

- $0, 1$ ayrıtı ve $2, 6, 3, 5, 4$ yolu;
- $1, 2, 0, 3$ ve $4, 6, 5$ yolları;
- $2, 3, 1, 4, 0, 5$ yolu;
- $3, 4, 2, 5, 1, 6, 0$ yolu.

Bunların $5 + 5 + 5 + 6 = 21$ ayrıtı vardır. $K_8$'deki dört zikzak yoldan, 7 köşesi çıkarıldıktan sonra gelirler. Birinci zikzak yol $0, 1, 7, 2, 6, 3, 5, 4$'tür ve öbürlerini 8 modülüne göre $1$, $2$ ve $3$ ekleyerek elde ederiz.
:::

::: solution exr:mati-circuit-elimination
1. $J = (C_1 \cup C_2) - e$'nin bağımsız olduğunu varsayın. O zaman @lem:mati-unique-circuit gereğince $J + e$ tam olarak bir devre içerir. Ama $C_1$ ve $C_2$'yi içerir ve bu bir çelişkidir.
2. $W = C_1 \cup C_2$ olsun. $f$ elemanı $C_1 - f$'nin rankını yükseltmez, dolayısıyla $W - f$'nin rankını da yükseltmez. Demek ki $r(W - f) = r(W)$'dir. $e$ elemanı $C_2 \subseteq W - f$'dedir ve $C_2 - e$'nin rankını yükseltmez. Demek ki $S = W - e - f$ kümesinin rankı $r(S) = r(W - f) = r(W)$'dir. Dolayısıyla $f$, $S$'nin rankını yükseltmez. $K$, $S$'nin maksimal bir bağımsız alt kümesi olsun. $K + f$ kümesi bağımlıdır ve devresi $f$'yi içerir, $e$'yi içermez.
:::

::: solution exr:mati-rank-to-independent
*Küçük adımlar.* Birinci özellik gereğince $r(\emptyset) = 0$'dır. Üçüncüsü, $e \notin S$ olmak üzere $S$ ve $\{e\}$ için $r(S + e) \le r(S) + r(\{e\}) \le r(S) + 1$ verir.

*Kazanç yok.* Her $e \in T$ için $r(S + e) = r(S)$ olsun. $T$'nin elemanlarını birer birer $S$'ye ekliyoruz. $S'$, bir andaki, $r(S') = r(S)$ olan küme olsun ve $e \in T \setminus S'$ olsun. $S'$ ve $S + e$ için üçüncü özellik $r(S' + e) + r(S) \le r(S') + r(S + e)$ verir. Demek ki $r(S' + e) \le r(S)$'dir ve ikinci özellik gereğince eşitlik vardır.

*Aksiyomlar.* Boş küme bağımsızdır. $r(S) = \lvert S \rvert$ ve $e \in S$ olsun. Küçük adımlar gereğince $r(S - e) \ge \lvert S \rvert - 1$'dir, dolayısıyla $S - e$ bağımsızdır. Yineleyerek $S$'nin her alt kümesi bağımsızdır. Şimdi $I$ ve $J$, $\lvert I \rvert < \lvert J \rvert$ olan bağımsız kümeler olsun ve her $e \in J \setminus I$ için $I + e$'nin bağımlı olduğunu varsayın. O zaman bu $e$'ler için $r(I + e) = \lvert I \rvert = r(I)$'dır. Kazanç olmadığından $r(I \cup J) = \lvert I \rvert < \lvert J \rvert = r(J)$'dir. Bu, ikinci özellikle çelişir.

*Rank.* $K$, $S$'nin maksimal bir bağımsız alt kümesi olsun. O zaman her $e \in S \setminus K$ için $r(K + e) = r(K)$'dir, dolayısıyla $r(S) = r(K) = \lvert K \rvert$'dir. Demek ki $r$ bu matroidin rank fonksiyonudur.
:::

::: solution exr:mati-common-representatives
1. $M$, bir kümenin, elemanları farklı $B_j$ kümelerini temsil ediyorsa bağımsız olduğu transversal matroid olsun. $X = E$ ve $Y = \{1, \dots, n\}$ ile @exr:mati-transversal gereğince rank fonksiyonu, $T \subseteq S$ üzerinden $\lvert S \setminus T \rvert + \lvert N(T) \rvert$'nin minimumudur; burada $N(T)$, $B_j$'si $T$ ile kesişen $j$'lerin kümesidir. $J$ öbür $j$'lerin kümesi olsun. Sabit bir $J$ için en iyi $T$, $S \setminus B(J)$'dir. Demek ki
$$ r(S) = \min_J \big( \lvert S \cap B(J) \rvert + n - \lvert J \rvert \big) . $$
@prop:mati-rado gereğince elemanlar ancak ve ancak her $I$ için $r(A(I)) \ge \lvert I \rvert$ ise vardır. Bu, bütün $I$ ve $J$ için $\lvert A(I) \cap B(J) \rvert + n - \lvert J \rvert \ge \lvert I \rvert$ koşuludur.
2. Burada $\lvert A(I) \rvert = d \lvert I \rvert$ ve $\lvert B(J) \rvert = d \lvert J \rvert$'dir ve $nd$ çocuk vardır. Demek ki $\lvert A(I) \cap B(J) \rvert \ge d(\lvert I \rvert + \lvert J \rvert - n)$'dir. Parantezdeki sayı pozitifse bu en az $\lvert I \rvert + \lvert J \rvert - n$'dir. Değilse koşul zaten sağlanır.
:::

::: solution exr:mati-arborescence
$M_1$, yönleri unuttuğumuzda elde ettiğimiz çizgenin matroidi olsun. $M_2$'de her $v \neq r$ köşesine en çok bir yay girebilir ve $r$'ye hiçbir yay giremez. Bu, sınırları 1 ve bir sınırı 0 olan bir bölüntü matroididir. İkisinde de bağımsız olan $n - 1$ yaylı bir kümenin döngüsü yoktur ve her $v \ne r$'ye tam olarak bir yay girer. Demek ki bu, $r$ köklü bir yönlü ağaçtır: $v$'den, giren yaylar boyunca geri gidin. Döngü olmadığından yol $r$'de biter. Tersine, $r$ köklü her yönlü ağaç ikisinde de bağımsızdır.

Her köşeye $r$'den ulaşılabilsin. O zaman $r_1(E) = r_2(E) = n - 1$'dir. $S$ bir yaylar kümesi ve $c$, $(V, S)$ çizgesinin bileşen sayısı olsun. $r$'yi içermeyen her bileşene dışarıdan bir yay girer, çünkü köşelerine $r$'den ulaşılabilir. Bu yay $S$'de değildir. Demek ki $E \setminus S$'nin yayları $r$'den başka en az $c - 1$ farklı köşeye girer ve $r_1(S) + r_2(E \setminus S) \ge (n - c) + (c - 1) = n - 1$'dir. @cor:mati-common-base gereğince bir ortak taban vardır.
:::

::: solution exr:mati-greedy-half
$e_1, \dots, e_m$ sıra, $w(e_{m+1}) = 0$ ve $S_i = \{e_1, \dots, e_i\}$ olsun. $I$ sonuç, $J$ en ağır bir ortak bağımsız küme olsun. Bir $x \in S_i \setminus I$ elemanı reddedilmiştir, dolayısıyla $(I \cap S_i) + x$, $M_1$'de ya da $M_2$'de bağımlıdır. $A$ birinci türden olanların kümesi, $B$ de $S_i \setminus I$'nın geri kalanı olsun. O zaman $I \cap S_i$, $M_1$'de $(I \cap S_i) \cup A$'nın maksimal bir bağımsız alt kümesidir. Demek ki $J$'nin orada en çok $\lvert I \cap S_i \rvert$ elemanı, aynı biçimde $B$'de de en çok $\lvert I \cap S_i \rvert$ elemanı vardır. Dolayısıyla $\lvert J \cap S_i \rvert \le 2 \lvert I \cap S_i \rvert$'dir ve şu geçerlidir:
$$ w(J) = \sum_{i=1}^{m} (w(e_i) - w(e_{i+1})) \lvert J \cap S_i \rvert \le 2 \sum_{i=1}^{m} (w(e_i) - w(e_{i+1})) \lvert I \cap S_i \rvert = 2 w(I) . $$
@exr:mati-not-a-matroid alıştırmasının yolu için $1, 1 + \varepsilon, 1$ ağırlıklarıyla açgözlü seçim $1 + \varepsilon$ verir ve optimum 2'dir. Üç matroid için aynı ispatta üç $A, B, C$ kümesi vardır ve ispat üçte bir verir.
:::

::: solution exr:mati-red-edges
$T$'nin $p$, $T'$'nün $q$ kırmızı ayrıtı olsun. $T \neq T'$ ise bir $e \in T' \setminus T$ ayrıtı alın. $T + e$'deki döngü bir $f \notin T'$ ayrıtı içerir ve $T + e - f$, $T'$'nün bir ayrıtını daha içeren bir kapsayan ağaçtır (@prop:tree-exchange). Bunu $T'$'ye ulaşana kadar yineleriz. Her adımda kırmızı ayrıtların sayısı en çok 1 değişir. Demek ki $p$ ile $q$ arasındaki her sayı ortaya çıkar.

$R$ kırmızı ayrıtların kümesi olsun. Kırmızı ayrıtlardan oluşan en büyük bir orman bir kapsayan ağaca genişletilebilir, dolayısıyla $q = r(R)$'dir. Mavi ayrıtlardan oluşan en büyük bir orman da genişletilebilir, dolayısıyla $p = r(E) - r(E \setminus R)$'dir.
:::

::: solution exr:mati-dual-minors
Birinci denklemdeki iki matroidin de temel kümesi $E \setminus S$'dir. $T \subseteq E \setminus S$ olsun. $M \setminus S$ için @eq:mati-dual-rank gereğince birincisinin rankı şudur:
$$ \lvert T \rvert + r(E \setminus (S \cup T)) - r(E \setminus S) . $$
@eq:mati-contraction-rank gereğince ikincisinin rankı $r^*(T \cup S) - r^*(S)$'dir. Bu,
$$ \big( \lvert T \rvert + \lvert S \rvert + r(E \setminus (S \cup T)) - r(E) \big) - \big( \lvert S \rvert + r(E \setminus S) - r(E) \big) , $$
olur ve bu aynı sayıdır. Demek ki matroidler eşittir. Bunu $M$'nin yerine $M^*$ için kullanın: $(M^* \setminus S)^* = M / S$. İki tarafın duali ikinci denklemdir.

$e$ ayrıtı olan bağlantılı bir düzlem çizgesi için: $e$'yi $G$'de silersek $e^*$'ı $G^*$'da daraltırız, çünkü $e$'deki iki yüz bir yüz olur. $e$'yi $G$'de daraltırsak $e^*$'ı $G^*$'da sileriz.
:::

::: solution exr:mati-edge-connected
$p \ge 2$ sınıfa bir bölüntü alın. Her sınıftan en az $2k$ ayrıt çıkar ve sınıflar arasındaki her ayrıt iki sınıfta sayılır. Demek ki sınıflar arasında en az $\tfrac12 \cdot 2k p = kp$ ayrıt vardır. Bu, $k(p - 1)$'den çoktur. Herhangi $k$ ayrıtın çıkarılmasından sonra bunların en az $kp - k = k(p - 1)$ tanesi kalır. $p = 1$ için hiçbir şey gerekmez. Demek ki @thm:mati-tree-packing iki durumda da ağaçları verir.

$k \ge 2$ için her tarafında $2k - 1$ köşe olan tam iki parçalı çizgeyi alın. Bu çizge $(2k - 1)$-ayrıt-bağlantılıdır. $(2k - 1)^2 = 4k^2 - 4k + 1$ ayrıtı vardır ve $k$ ağaç $k(4k - 3) = 4k^2 - 3k$ ayrıt gerektirir, bu daha çoktur. $k = 2$ için bu, 9 ayrıtlı $K_{3,3}$'tür ve iki ağaç 10 ayrıt gerektirir.
:::

::: solution exr:mati-shannon
*Birleştiren kazanır.* Birleştiren'in her hamlesinden sonra sabitlenen ayrıtları daraltın; böylece sabitlenen bir ayrıtın uçları bir köşe olur. Şunu gösteriyoruz: Kesen'in bir hamlesinden önce çizgenin ortak ayrıtı olmayan iki $T_1, T_2$ kapsayan ağacı varsa Birleştiren bunu yeniden sağlayabilir. Çizge küçülür ve sonunda bir köşesi kalır. O zaman sabitlenen ayrıtlar bir kapsayan ağaç içerir.

Kesen $e$'yi çıkarsın. $e \in T_1$ ise $T_1 - e$'nin iki parçası vardır ve $T_2$ bunların arasında bir $f$ ayrıtı içerir. Birleştiren $f$'yi sabitler. $f$'nin daraltılmasından sonra $T_1 - e$ ve $T_2 - f$'nin ikisi de kapsayan ağaçtır ve ortak ayrıtları yoktur. $e \in T_2$ ise adları değiştirin. $e$ iki ağacın hiçbirinde değilse Birleştiren bir $f \in T_1$ ayrıtını sabitler. Daraltmadan sonra $T_1 - f$ bir kapsayan ağaçtır. $T_2$'nin ayrıtları hâlâ bütün köşeleri birleştirir ve daraltmanın $T_2$'de oluşturduğu döngünün bir ayrıtını çıkarırız.

*Kesen kazanır.* Böyle iki ağaç yoksa @thm:mati-tree-packing gereğince, sınıfları arasında en çok $2(p - 1) - 1 = 2p - 3$ ayrıt olan, $p$ sınıfa bir bölüntü vardır. Burada $p \ge 2$'dir. Kesen her zaman, sınıflar arasında sabitlenmemiş bir ayrıtı çıkarır. Kesen başlar, dolayısıyla Birleştiren bu ayrıtların en çok $p - 2$ tanesini sabitler. Ama bir kapsayan ağaç bunların en az $p - 1$ tanesini gerektirir.

Lehman böyle oyunları matroidler üzerinde inceledi [@lehman1964].
:::

::: solution exr:mati-base-exchange-edges
1. $C$, $B' + x$'teki devre olsun. Her $y \in C \setminus B$ için $B - x + y$'nin bağımlı olduğunu varsayın. O zaman $C - x$'in hiçbir elemanı $B - x$'in rankını yükseltmez, dolayısıyla $(B - x) \cup (C - x)$'in rankı $\lvert B \rvert - 1$'dir (@lem:mati-no-gain). $x$ elemanı $C - x$'in rankını yükseltmez. Demek ki $(B - x) \cup C$'nin rankı da $\lvert B \rvert - 1$'dir, ama bu küme $B$'yi içerir. Bu bir çelişkidir. Demek ki $B - x + y$'nin bir taban olduğu bir $y \in C \setminus B$ vardır. O zaman $y \in B'$'dür ve @lem:mati-unique-circuit gereğince $B' - y + x$ bir tabandır.
2. $B' = B - x + y$ olsun. $B \cap B'$'nün elemanlarına 2, $x$ ve $y$ elemanlarına 1, bütün öbürlerine 0 ağırlığını verin. $r$ bir tabanın büyüklüğü olsun. $B$ ve $B'$ tabanlarının ağırlığı $2r - 1$'dir. $B \cap B'$'nün tamamını içermeyen bir tabanın ağırlığı en çok $2(r - 2) + 2 = 2r - 2$'dir. $B \cap B'$'yü içeren ve $B$ ya da $B'$ olmayan bir tabanınki $2r - 2$'dir. Demek ki politopun en büyük ağırlıklı noktaları $\chi^B$'den $\chi^{B'}$'ye giden doğru parçasıdır (@prop:pldy-linear-over-hull) ve bu bir ayrıttır.

   Şimdi $\lvert B \setminus B' \rvert \ge 2$ olsun. 1. maddeden $x$ ve $y$'yi alın ve $B_1 = B - x + y$ ve $B_2 = B' - y + x$ olsun. O zaman $\chi^{B_1} + \chi^{B_2} = \chi^B + \chi^{B'}$'dür. $B_1$ ve $B_2$ tabanları $B$ ve $B'$'den farklıdır. Doğru parçası bir ayrıt olsaydı, $\chi^{B_1}$ ile $\chi^{B_2}$'nin orta noktasını içeren bir yüz olurdu. Politopun iki noktasının orta noktasını içeren bir yüz iki noktayı da içerir. Ama politopun bu doğru parçasındaki tek köşeleri $\chi^B$ ve $\chi^{B'}$'dür.
:::

::: solution exr:mati-transversal
$y \in Y$ için $M_y$, $X$ üzerinde, bağımsız kümeleri $\emptyset$ ve $xy \in E(G)$ olan $\{x\}$ kümeleri olan matroid olsun. Bu, rankı en çok 1 olan bir matroiddir. Bir $I$ kümesi, ancak ve ancak her $x \in I$'ya kendi $y$ komşusunu verebiliyorsak, $I_y$'si $M_y$'de bağımsız olan $I_y$ kümelerinin bir birleşimidir. Bu, $I$'yı örten bir eşlemedir. Demek ki @thm:mati-union gereğince aile bir matroiddir.

$r_y(T)$ rankı, $y$'nin $T$'de bir komşusu varsa 1, aksi hâlde 0'dır. Bütün $y$'ler üzerinden toplam $\lvert N(T) \rvert$'dir. Demek ki
$$ r(S) = \min_{T \subseteq S} \big( \lvert S \setminus T \rvert + \lvert N(T) \rvert \big) . $$
Bir eşleme $X$'i ancak ve ancak $r(X) = \lvert X \rvert$, yani her $T \subseteq X$ için $\lvert N(T) \rvert \ge \lvert T \rvert$ ise örter. Bu, Hall teoremidir.
:::

::: solution exr:mati-weighted-algorithm
1. Bir $y \to x$ yayı için $I - y + x$ kümesi $M_1$'de bağımsızdır ve $k$ elemanı vardır. Demek ki $w_1(I) - w_1(y) + w_1(x) \le w_1(I)$'dır ve uzunluk negatif değildir. Aynısı $M_2$ için de geçerlidir. $x_0, y_1, \dots, y_m, x_m$ yolu üzerinde yayların toplamı şudur:
$$ \sum_{i=1}^{m} \big( w_2(y_i) - w_2(x_{i-1}) \big) + \sum_{i=1}^{m} \big( w_1(y_i) - w_1(x_i) \big) = \sum_{i=1}^{m} w(y_i) - \sum_{i=0}^{m} w(x_i) + w_1(x_0) + w_2(x_m) . $$
2. $y \to x$ yayı varsa $d(x) \le d(y) + w_1(y) - w_1(x)$'tir. Bu, $w_1'(x) \le w_1'(y)$ olduğunu söyler. $x \to y$ yayı varsa $d(y) \le d(x) + w_2(y) - w_2(x)$'tir ve bu, $w_2'(x) \le w_2'(y)$ olduğunu söyler. Yayın ilk elemanına ulaşılamıyorsa onun $d$'si büyük sayıdır ve eşitsizlik yine geçerlidir. Bir en kısa yolun başı, elemanlarının her birine bir en kısa yoldur, dolayısıyla yol üzerinde eşitlik vardır.
3. Bir $x$ başlangıcı için tek elemanı $x$ olan yol $d(x) \le -w_1(x)$ verir, dolayısıyla $w_1'(x) \le 0$'dır. Yolun ilk elemanı $x_0$ için eşitlik vardır. $y \in I$ olsun. $I + x_0$, $M_1$'de bağımsız olduğundan $y \to x_0$ yayı vardır ve $w_1'(y) \ge w_1'(x_0) = 0$'dır.

   $J$, $M_1$'de bağımsız olsun. $t > 0$ için $E_t$, $w_1' \ge t$ olan elemanların kümesi olsun. Hiçbir başlangıç içermez. $x \in E_t \setminus I$ için $I + x$ kümesinin bir devresi vardır ve ondaki her $y \neq x$ için $y \to x$ yayı vardır. Demek ki $w_1'(y) \ge t$'dir ve devre $(I \cap E_t) + x$'in içindedir. Demek ki $I \cap E_t$, $E_t$'nin maksimal bir bağımsız alt kümesidir ve $\lvert J \cap E_t \rvert \le \lvert I \cap E_t \rvert$'dir. $t_1 > \dots > t_s > 0$, $w_1'$'nün pozitif değerleri ve $t_{s+1} = 0$ olsun. O zaman
$$ w_1'(J) \le \sum_{j=1}^{s} (t_j - t_{j+1}) \lvert J \cap E_{t_j} \rvert \le \sum_{j=1}^{s} (t_j - t_{j+1}) \lvert I \cap E_{t_j} \rvert = w_1'(I) . $$
Son eşitlik, $I$ üzerinde $w_1' \ge 0$ olduğundan geçerlidir.

   $M_2$ için $\lambda$, bir başlangıçtan bir bitişe giden bir yolun en küçük uzunluğu olsun. Bir $x$ bitişi için $w_2'(x) = -(d(x) - w_2(x)) \le -\lambda$'dır ve $x_m$ için eşitlik vardır. $y \in I$ için $x_m \to y$ yayı vardır, dolayısıyla $w_2'(y) \ge -\lambda$'dır. $w_2' + \lambda$ ağırlıkları için aynı ispat, $M_2$'nin hiçbir bağımsız kümesinin $w_2' + \lambda$ ağırlığının $I$'nınkinden büyük olmadığını gösterir.
4. *Birinci matroid.* $i, j \ge 1$ için $y_i \to x_j$ yayı varsa $y_i$ ile $x_j$'yi birleştirin. $y_i, x_i$ ikilileri, $w_1'(y_i) = w_1'(x_i)$ olan bir mükemmel eşlemedir. İkinci bir mükemmel eşleme olduğunu varsayın. Onun ikilileri üzerinden $w_1'(y) - w_1'(x)$'in toplamı da 0'dır ve hiçbir terim negatif değildir. Demek ki her ikilide eşitlik vardır. $j > i$ olan bir $y_i, x_j$ ikilisi vardır. $y_i$'den doğrudan $x_j$'ye giden yolun uzunluğu aynı, yayları daha azdır. Bu, seçimle çelişir. Demek ki mükemmel eşleme tektir ve $I' - x_0$, $M_1$'de bağımsızdır (@lem:mati-exchange).

   $i \ge 1$ olan hiçbir $x_i$ bir başlangıç değildir. Aksi hâlde 3. madde gereğince $w_1'(x_i) \le 0$ ve ayrıca $w_1'(x_i) = w_1'(y_i) \ge 0$ olurdu. Demek ki $d(x_i) = -w_1(x_i)$ olurdu ve $x_i$'de başlayan yolun uzunluğu aynı, yayları daha az olurdu. Şimdi @lem:mati-path lemmasının ispatındaki son adım, $I'$'nün $M_1$'de bağımsız olduğunu gösterir. $M_2$ için aynı biçimde $x_{i-1}, y_i$ ikililerini ve $w_2' + \lambda$ ağırlıklarını kullanırız.
5. Yol üzerinde $y_i$ ve $x_i$'nin $w_1'$ ağırlıkları eşittir ve $w_1'(x_0) = 0$'dır. Demek ki $w_1'(I') = w_1'(I)$'dır ve $M_1$'in hiçbir bağımsız kümesi daha ağır değildir. Ayrıca $w_2' + \lambda$'nın $I'$ ve $I$ üzerindeki toplamı aynıdır. Demek ki $I'$, $M_2$'nin bütün bağımsız kümeleri arasında en büyük $w_2' + \lambda$ ağırlığını, $k + 1$ elemanlı olanlar arasında da en büyük $w_2'$ ağırlığını taşır. $k + 1$ elemanlı her ortak bağımsız $J$ kümesi için $w(J) = w_1'(J) + w_2'(J) \le w_1'(I') + w_2'(I') = w(I')$ elde ederiz. Demek ki $I'$ en ağır olanlardan biridir ve $w = w_1' + w_2'$ bir sonraki adım için bir bölmedir.
:::

::: solution exr:mati-random-rainbow
`examples/C7/matroid` paketindeki `Try` fonksiyonu, her satırda 1000 çizge için şunları verir:

| $m$ | Bağlantılı, 9 renkli | Bütün renkleri içeren bir ağacı olan | Açgözlü seçimin bulduğu |
| ---: | ---: | ---: | ---: |
| 15 | 104 | 92 | 18 |
| 20 | 359 | 343 | 74 |
| 25 | 554 | 552 | 178 |
| 30 | 766 | 766 | 250 |
| 40 | 918 | 918 | 447 |

Çizge bağlantılıysa ve bütün renkleri taşıyorsa hemen hemen her durumda bütün renkleri içeren bir ağaç vardır. Ama açgözlü seçim onu bulduğundan daha sık kaçırır. Rastgele sayılara bağlı olduklarından sizin sayılarınız farklı olacaktır.
:::

::: solution exr:mati-lean-bound
$I$'yı $I \cap S$ ve $I \setminus S$ olarak ayırın. İki parça da bağımsızdır ve bir kümenin bağımsız bir alt kümesinin en çok o kümenin rankı kadar elemanı vardır. Büyüklükler ve ranklar $\mathbb{N} \cup \{\infty\}$'dadır, dolayısıyla $E$ sonsuz olabilir.

```lean
import Mathlib

/-- The easy half of the matroid intersection theorem. -/
theorem encard_le_eRk_add_eRk {α : Type*} {M₁ M₂ : Matroid α} {E I : Set α}
    (hE : M₂.E = E) (h₁ : M₁.Indep I) (h₂ : M₂.Indep I) (S : Set α) :
    I.encard ≤ M₁.eRk S + M₂.eRk (E \ S) := by
  have hI : I ⊆ E := hE ▸ h₂.subset_ground
  have hS : (I ∩ S).encard ≤ M₁.eRk S :=
    (h₁.subset Set.inter_subset_left).encard_le_eRk_of_subset Set.inter_subset_right
  have hT : (I \ S).encard ≤ M₂.eRk (E \ S) :=
    (h₂.subset Set.sdiff_subset).encard_le_eRk_of_subset (Set.sdiff_subset_sdiff_left hI)
  calc I.encard = (I \ S).encard + (I ∩ S).encard := (Set.encard_sdiff_add_encard_inter I S).symm
    _ ≤ M₂.eRk (E \ S) + M₁.eRk S := add_le_add hT hS
    _ = M₁.eRk S + M₂.eRk (E \ S) := add_comm _ _
```
:::
