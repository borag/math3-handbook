---
title: Çözümler
source: content/F1-proofs/04-sets/solutions.md
source_hash: "6b48e6e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sets-elements
1. $\{-2, -1, 0, 1, 2\}$ ve $\{0, 1, 4\}$: beş sayının kareleri $4, 1, 0, 1, 4$'tür ve bir küme bunların her birini bir kez yazar.
2. İki, bir ve iki. $\{\{1, 2\}\}$ kümesinin tek bir elemanı vardır: $\{1, 2\}$ kümesi. $\{\varnothing, \{\varnothing\}\}$ kümesinin iki farklı elemanı vardır: $\varnothing$ ve $\{\varnothing\}$.
3. Hayır: elemanlar $\{1\}$ ve $2$'dir ve 1 sayısı bunlardan hiçbiri değildir. Evet: $\{1\}$ bir elemandır.
:::

::: answer chk:sets-subsets
1. Doğru, yanlış, yanlış, doğru, yanlış. $\{2\}$ kümesi $\{1, \{2\}\}$ kümesinin bir alt kümesi değildir, çünkü $2$ onun bir elemanı değildir. $[0, 1]$ aralığı 0'ı içerir ve $0 \notin (0, 2)$.
2. $n = 4k$ olsun, $k \in \mathbb{Z}$. O zaman $n = 2(2k)$ ve $2k \in \mathbb{Z}$, yani $n$ çifttir. Kapsama özdür: $2$ çifttir ama $4k = 2$ denkleminin tam sayı çözümü $k$ yoktur.
3. $\varnothing$, $\{a\}$, $\{b\}$ ve $\{a, b\}$.
:::

::: answer chk:sets-operations
1. $A \cup B = \{1, 2, 3, 4, 5, 6, 8, 10\}$, $A \cap B = \{2, 4\}$, $A \setminus B = \{1, 3, 5\}$, $B \setminus A = \{6, 8, 10\}$ ve $A^{c} = \{6, 7, 8, 9, 10\}$.
2. $(0, 5) \cap [3, 8) = [3, 5)$ ve $(0, 5) \setminus [3, 8) = (0, 3)$.
3. $A \setminus (B \cup C)$ kümesi 1. bölgedir. $(A \cup B) \cap C$ kümesi 5, 6 ve 7. bölgelerden oluşur.
:::

::: answer chk:sets-laws
1. $B \cap C$ kümesi 6 ve 7. bölgelerden oluşur, yani sol taraf 1, 4, 5, 6, 7. bölgelerden oluşur. $A \cup B$ kümesi 1, 2, 4, 5, 6, 7. bölgelerden, $A \cup C$ kümesi 1, 3, 4, 5, 6, 7. bölgelerden oluşur. Ortak bölgeleri 1, 4, 5, 6, 7'dir. İki taraf aynıdır.
2. $x \in U$ için: $x \in A \setminus B \iff (x \in A \text{ ve } x \notin B) \iff (x \in A \text{ ve } x \in B^{c}) \iff x \in A \cap B^{c}$.
3. Hayır. $A = B = C = \{1\}$ alırsak sol taraf $\{1\} \setminus \varnothing = \{1\}$, sağ taraf $\varnothing \setminus \{1\} = \varnothing$ olur.
:::

::: answer chk:sets-families
1. Birleşim $\mathbb{N}$'dir, çünkü her $n$ sayısı $A_n$ içindedir. $A_3 \cap A_4 = \{3, 4\} \cap \{4, 5\} = \{4\}$.
2. $\bigcup_{n=1}^{\infty} [0, n] = [0, \infty)$, çünkü $x \geq 0$ olan her $x$ için $x \leq n$ olan bir $n$ tam sayısı vardır. $\bigcap_{n=1}^{\infty} [0, \tfrac1n] = \{0\}$: 0 sayısı her aralıktadır ve $x > 0$ olan her $x$, $\tfrac1n < x$ olur olmaz aralıktan çıkar.
3. $[0, \tfrac1n]$ aralıkları kapalıdır, bu yüzden hepsi 0'ı içerir. $(0, \tfrac1n)$ aralıkları 0'ı dışarıda bırakır ve her pozitif sayı bir $n$ değerinde bu aralıklardan çıkar.
:::

::: answer chk:sets-power-products
1. $\{a, b\}$, $\{a, c\}$ ve $\{b, c\}$. $\mathcal{P}(\{1\})$ kümesinin 2 elemanı vardır, bu yüzden $\mathcal{P}(\mathcal{P}(\{1\}))$ kümesinin $2^2 = 4$ elemanı vardır.
2. $\{(0, 0), (0, 1), (1, 0), (1, 1)\}$. $\{0, 1\}^3$ kümesinin $2^3 = 8$ elemanı vardır.
3. Evet: $1 \in \{1, 2\}$ ve $\{2\} \in \mathcal{P}(\{2\})$.
:::

::: answer chk:sets-russell
1. Evet, $s_2$ satırı ve $s_2$ sütunundaki eleman 1'dir. Yani $s_2$, $x \notin x$ özelliğine sahip değildir ve $s_2$, $R$ içinde değildir: $R$'nin $s_2$ satırındaki elemanı 0'dır.
2. $\varnothing \notin \varnothing$ ve $\{\varnothing\} \notin \{\varnothing\}$, bu yüzden küme $\{\varnothing, \{\varnothing\}\} = A$'dır. Bu küme $A$'nın bir elemanı değildir: iki elemanı vardır, oysa $\varnothing$'ın hiç, $\{\varnothing\}$'in ise bir elemanı vardır.
3. Kural yalnızca erkeklerden söz eder, bu yüzden berberin kendisi hakkında bir şey söylemez. Kendini tıraş edebilir de etmeyebilir de ve hiçbir önerme kendi değillemesine götürmez.
:::

## Alıştırmalar

::: solution exr:sets-list-elements
1. $\{-2, -1, 0, 1, 2\}$.
2. $x^2 = 2x$ demek $x(x - 2) = 0$ demektir, yani küme $\{0, 2\}$'dir.
3. $\{1, 4, 7, 10\}$.
4. 30'un bölenleri 1, 2, 3, 5, 6, 10, 15, 30'dur ve tek sayı olanlar $\{1, 3, 5, 15\}$ kümesini oluşturur.
5. $x + 5 = 2$ denkleminden $x = -3$ bulunur ve bu sayı $\mathbb{N}$ içinde değildir. Küme $\varnothing$'dir.
:::

::: solution exr:sets-member-or-subset
1. Doğru.
2. İkisi de doğru: $\{1\}$, $A$'nın bir elemanıdır ve onun tek elemanı olan 1, $A$ içindedir.
3. Yanlış: 2, $\{2, 3\}$ elemanının elemanıdır, $A$'nın değil.
4. Yanlış, çünkü $2 \notin A$. (Ama $\{2, 3\} \in A$ doğrudur.)
5. $\varnothing \in A$ yanlıştır. $\varnothing \subseteq A$ her küme için olduğu gibi doğrudur.
6. Doğru: elemanlar $1$, $\{1\}$ ve $\{2, 3\}$'tür.
:::

::: solution exr:sets-operations-compute
Burada $A = \{2, 4, 6, 8, 10, 12\}$, $B = \{1, 2, 3, 4, 6, 12\}$ ve $C = \{8, 9, 10, 11, 12\}$'dir. O zaman $A \cap B = \{2, 4, 6, 12\}$, $A \cup C = \{2, 4, 6, 8, 9, 10, 11, 12\}$, $B \setminus A = \{1, 3\}$, $C^{c} = \{1, 2, \dots, 7\}$, $(A \cup B)^{c} = \{5, 7, 9, 11\}$ ve $A \cap B \cap C = \{12\}$ olur.
:::

::: solution exr:sets-intervals
1. $(2, 4)$.
2. $[-1, 6]$.
3. $[-1, 2]$: $-1$'den 2'ye kadar olan sayılar kalır ve 2 kalır, çünkü $(2, 6]$ aralığı onu dışarıda bırakır.
4. $\{x \in \mathbb{R} \mid x \leq 0\} \cup (1, \infty)$, bunu $(-\infty, 0] \cup (1, \infty)$ diye de yazarız.
5. $x^2 > 4$, $x > 2$ veya $x < -2$ olduğunda doğrudur, yani küme $(-\infty, -2) \cup (2, \infty)$'dur.
:::

::: solution exr:sets-power-set-compute
1. $\varnothing$, $\{a\}$, $\{b\}$, $\{c\}$, $\{a, b\}$, $\{a, c\}$, $\{b, c\}$, $\{a, b, c\}$.
2. $\mathcal{P}(\varnothing) = \{\varnothing\}$ ve $\mathcal{P}(\mathcal{P}(\varnothing)) = \mathcal{P}(\{\varnothing\}) = \{\varnothing, \{\varnothing\}\}$.
3. $2^5 = 32$. $\mathcal{P}(\{1, 2\})$ kümesinin 4 elemanı vardır, bu yüzden kuvvet kümesinin $2^4 = 16$ elemanı vardır.
:::

::: solution exr:sets-product-compute
1. $A \times B = \{(1, x), (1, y), (1, z), (2, x), (2, y), (2, z)\}$ ve
   $$ B \times A = \{(x, 1), (y, 1), (z, 1), (x, 2), (y, 2), (z, 2)\} . $$
2. $A \times A = \{(1, 1), (1, 2), (2, 1), (2, 2)\}$ ve $\lvert A \times B \times A \rvert = 2 \cdot 3 \cdot 2 = 12$.
3. Her iki kümede de bulunan bir ikilinin birinci bileşeni hem $A$'da hem $B$'dedir. $A \cap B = \varnothing$ olduğundan böyle bir ikili yoktur ve kesişim $\varnothing$'dir.
:::

::: solution exr:sets-union-subset
$A \subseteq B$ olsun. @prop:sets-basic-laws önermesindeki madde 5'e göre $B \subseteq A \cup B$. Öbür kapsama için $x \in A \cup B$ alalım. O zaman $x \in A$ veya $x \in B$. Birinci durumda $A \subseteq B$ olduğundan $x \in B$, ikinci durumda doğrudan $x \in B$. Böylece $A \cup B \subseteq B$ ve $A \cup B = B$.

Tersine, $A \cup B = B$ olsun ve $x \in A$ alalım. O zaman $x \in A \cup B$ ve $A \cup B = B$, yani $x \in B$. Böylece $A \subseteq B$.
:::

::: solution exr:sets-difference-laws
1. Her $x$ için: $x \in A \setminus (B \cup C)$ demek, $x \in A$ ve ($x \in B$ veya $x \in C$) değil demektir. De Morgan yasasına göre bu, $x \in A$ ve $x \notin B$ ve $x \notin C$ demektir. Bu da ($x \in A$ ve $x \notin B$) ve ($x \in A$ ve $x \notin C$) ile aynıdır, yani $x \in (A \setminus B) \cap (A \setminus C)$.
2. Aynı biçimde: $x \in A$ ve ($x \in B$ ve $x \in C$) değil demek, $x \in A$ ve ($x \notin B$ veya $x \notin C$) demektir. Dağılma yasasına göre bu, ($x \in A$ ve $x \notin B$) veya ($x \in A$ ve $x \notin C$) demektir, yani $x \in (A \setminus B) \cup (A \setminus C)$.
3. $x \in A \setminus (A \setminus B)$ demek, $x \in A$ ve ($x \in A$ ve $x \notin B$) değil demektir, yani $x \in A$ ve ($x \notin A$ veya $x \in B$). $x \in A$ ise $x \notin A$ durumu olanaksızdır, bu yüzden bu, $x \in A$ ve $x \in B$ demektir, yani $x \in A \cap B$.
:::

::: solution exr:sets-false-laws
1. $A = \varnothing$ ve $B = \{1\}$: sol taraf $\{1\}$, sağ taraf $\varnothing$. Genel olarak $(A \setminus B) \cup B = A \cup B$.
2. $A = \{1\}$ ve $B = C = \varnothing$: sol taraf $\{1\}$, sağ taraf $\varnothing$. Sol taraf $A$'nın tamamını içerir, sağ taraf yalnızca $A$'nın $C$ içindeki kısmını.
3. $A = B = C = \{1\}$: sol taraf $\{1\}$, sağ taraf $\varnothing$. Sol taraf $A$'nın $B \cap C$ içindeki kısmını tutar, sağ taraf tutmaz.
4. $A = \{1\}$, $B = \varnothing$, $C = \{1\}$: iki birleşim de $\{1\}$'dir ama $A \neq B$. Birleşim, $A$'nın $C$ içindeki kısmını göremez.
:::

::: solution exr:sets-power-set-laws
1. $A \subseteq B$ olsun ve $S \in \mathcal{P}(A)$ alalım. O zaman $S \subseteq A$ ve $A \subseteq B$, yani @prop:sets-subset-basics önermesine göre $S \subseteq B$ ve $S \in \mathcal{P}(B)$. Tersine, $\mathcal{P}(A) \subseteq \mathcal{P}(B)$ olsun. $A \in \mathcal{P}(A)$ olduğundan $A \in \mathcal{P}(B)$ de olur, yani $A \subseteq B$.
2. $S \in \mathcal{P}(A \cap B)$ olsun. $A \cap B \subseteq A$ ve $A \cap B \subseteq B$ olduğundan $S \subseteq A$ ve $S \subseteq B$ elde ederiz, yani $S \in \mathcal{P}(A) \cap \mathcal{P}(B)$. Tersine, $S \subseteq A$ ve $S \subseteq B$ olsun. O zaman $S$'nin her elemanı $A$'da ve $B$'dedir, yani $S \subseteq A \cap B$.
3. $S \subseteq A$ ise $S \subseteq A \cup B$ olur ve aynısı $S \subseteq B$ için de geçerlidir. $A = \{1\}$ ve $B = \{2\}$ için $\{1, 2\}$ kümesi $\mathcal{P}(A \cup B)$ içindedir ama $\mathcal{P}(A) \cup \mathcal{P}(B)$ içinde değildir.
:::

::: solution exr:sets-product-laws
Her iki tarafın elemanları sıralı ikililerdir. Bir $(x, y)$ ikilisi için:
$$ \begin{aligned} (x, y) \in A \times (B \cup C) &\iff x \in A \text{ ve } (y \in B \text{ veya } y \in C) \\ &\iff (x \in A \text{ ve } y \in B) \text{ veya } (x \in A \text{ ve } y \in C), \end{aligned} $$
ve son önerme $(x, y) \in (A \times B) \cup (A \times C)$ demektir. Ortadaki adım, “ve” işleminin “veya” üzerine dağılma yasasıdır. İkinci yasanın ispatı “veya” yerine “ve” konarak aynı biçimde yapılır. Bir ızgarada $A \times (B \cup C)$ kümesi, $B \cup C$ elemanlarının satırlarından oluşur ve $B$'nin satırları ile $C$'nin satırlarının birleşimidir.
:::

::: solution exr:sets-lean-laws
1. `ext x` işleminden sonra hedef `x ∈ A ∩ (B ∪ C) ↔ x ∈ A ∩ B ∪ A ∩ C` olur. `simp only [Set.mem_inter_iff, Set.mem_union]` taktiği her üyeliği, `∧` ve `∨` ile bağlanmış `x ∈ A`, `x ∈ B` ve `x ∈ C` önermelerine çevirir. Hedef artık bir mantık yasasıdır ve `tauto` taktiği onu ispatlar. Mathlib bu yasayı `Set.inter_union_distrib_left` olarak içerir.
2. `ext x` işleminden sonra `simp only [Set.mem_compl_iff, Set.mem_union, Set.mem_inter_iff]` taktiği `¬(x ∈ A ∨ x ∈ B) ↔ x ∉ A ∧ x ∉ B` hedefini verir. Bu, önermeler için De Morgan yasasıdır ve `tauto` onu ispatlar. Mathlib bu yasayı `Set.compl_union` olarak içerir.
:::

::: hint exr:sets-symmetric-difference
1. $\{1, 2, 5\}$. Madde 2 için: bir eleman, birleşimde olup kesişimde olmadığında iki kümenin yalnızca birinde bulunur. Madde 3 için, iki tarafın da $A$, $B$, $C$ kümelerinden tek sayıda olanında yer alan elemanların kümesi olduğunu gösterin, yani yalnızca birinde veya üçünde de bulunan elemanlar. @fig:venn-three içindeki resimde iki taraf da 1, 2, 3 ve 7. bölgelerden oluşur. Madde 4 için $X = A \mathbin{\triangle} B$ deneyin ve madde 2 ve 3'ü kullanarak her çözümün buna eşit olduğunu gösterin.
:::

::: hint exr:sets-interval-families
1. $(0, 2)$. $0 < x < 2$ olan her $x$, Arşimet özelliğine göre büyük $n$ için $\tfrac1n \leq x \leq 2 - \tfrac1n$ eşitsizliğini sağlar; 0 ve 2 hiçbir aralıkta yoktur.
2. $\{0\}$, @ex:sets-intersection-intervals örneğindeki gibi.
3. $\varnothing$: her gerçek $x$ sayısı, $n > x$ olan bir $n$ tam sayısı için $[n, \infty)$ içinde değildir.
4. $\mathbb{R}$ ve $\{1\}$.
:::

::: hint exr:sets-kuratowski
$a = b$ ise $\{\{a\}, \{a, b\}\}$ kümesi, bir elemanlı $\{\{a\}\}$ kümesidir. Yani iki kümenin eleman sayıları aynıdır ve ancak ve ancak $c = d$ ise $a = b$ olur. $a \neq b$ durumunda, bir elemanlı $\{a\}$ kümesi bir elemanlı $\{c\}$ kümesine eşit olmalıdır ve sonra $\{a, b\} = \{c, d\}$ eşitliğinden $b = d$ çıkar. Daha basit seçim için $a = \{1\}$, $b = 2$, $c = \{2\}$ ve $d = 1$ deneyin.
:::

::: hint exr:sets-count-union
1. Üç küme ayrıktır, $\lvert A \rvert = \lvert A \setminus B \rvert + \lvert A \cap B \rvert$ ve aynısı $B$ için de geçerlidir.
2. $\lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert$. 1'den 7'ye kadar her bölgenin sağ tarafta kaç kez sayıldığını kontrol edin.
3. $500 + 333 + 200 - 166 - 100 - 66 + 33 = 734$.
:::

::: hint exr:sets-power-set-induction
$a$'yı içermeyen alt kümeler, $A \setminus \{a\}$ kümesinin alt kümeleridir. $a$'yı içeren $S$ alt kümeleri, $A \setminus \{a\}$ kümesinin $S \setminus \{a\}$ alt kümeleriyle eşleşir ve $a$'yı geri eklemek bunu geri alır. Böylece $\mathcal{P}(A)$, her biri $\lvert \mathcal{P}(A \setminus \{a\}) \rvert$ alt küme içeren iki ayrık grubun birleşimidir. Mathlib lemması, `s.powerset` kümesinin eleman sayısının `2 ^ s.card` olduğunu söyler.
:::

::: hint exr:sets-no-universal-set
1. $R_A \in A$ ise $x = R_A$ için tanım, @thm:russell teoremindeki gibi, $R_A \in R_A$ olması ile $R_A \notin R_A$ olmasının denk olduğunu verir.
2. Bir $V$ kümesi her kümeyi içerseydi $R_V$ bir küme olurdu ve madde 1, $R_V \notin V$ verir.
3. Madde 1, $R_A$ kümesini verir. $A = \{\varnothing\}$ için $R_A = \{\varnothing\}$ ve $\{\varnothing\} \notin \{\varnothing\}$.
4. $W$, $\{x\}$ biçimindeki bütün kümelerin kümesi olsaydı $W$'nin elemanlarının birleşimi her $x$ kümesini içerirdi ve bu, madde 2'ye aykırı olurdu.
:::
