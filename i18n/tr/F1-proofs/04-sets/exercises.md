---
title: Alıştırmalar
source: content/F1-proofs/04-sets/exercises.md
source_hash: "5dc64429"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sets-list-elements {level=1}
Her kümenin elemanlarını sıralayın.

1. $\{x \in \mathbb{Z} \mid \lvert x \rvert \leq 2\}$.
2. $\{x \in \mathbb{R} \mid x^2 = 2x\}$.
3. $\{3k + 1 \mid k \in \{0, 1, 2, 3\}\}$.
4. $\{n \in \mathbb{N} \mid n \text{ 30'u böler ve } n \text{ tektir}\}$.
5. $\{x \in \mathbb{N} \mid x + 5 = 2\}$.
:::

::: exercise exr:sets-member-or-subset {level=1}
$A = \{1, \{1\}, \{2, 3\}\}$ olsun. Doğru mu, yanlış mı?

1. $1 \in A$.
2. $\{1\} \in A$ ve $\{1\} \subseteq A$.
3. $2 \in A$.
4. $\{2, 3\} \subseteq A$.
5. $\varnothing \in A$ ve $\varnothing \subseteq A$.
6. $\lvert A \rvert = 3$.
:::

::: exercise exr:sets-operations-compute {level=1}
$U = \{1, 2, \dots, 12\}$, $A = \{n \in U \mid n \text{ çifttir}\}$, $B = \{n \in U \mid n \text{ 12'yi böler}\}$ ve $C = \{n \in U \mid n \geq 8\}$ olsun. $A \cap B$, $A \cup C$, $B \setminus A$, $C^{c}$, $(A \cup B)^{c}$ ve $A \cap B \cap C$ kümelerini bulun.
:::

::: exercise exr:sets-intervals {level=1}
Her kümeyi bir aralık ya da aralıkların birleşimi olarak yazın.

1. $[-1, 4) \cap (2, 6]$.
2. $[-1, 4) \cup (2, 6]$.
3. $[-1, 4) \setminus (2, 6]$.
4. $(0, 1]$ aralığının $\mathbb{R}$ içindeki tümleyeni.
5. $\{x \in \mathbb{R} \mid x^2 > 4\}$.
:::

::: exercise exr:sets-power-set-compute {level=1}
1. $\mathcal{P}(\{a, b, c\})$ kümesinin elemanlarını sıralayın.
2. $\mathcal{P}(\varnothing)$ ve $\mathcal{P}(\mathcal{P}(\varnothing))$ kümelerinin elemanlarını sıralayın.
3. $\mathcal{P}(\{1, 2, 3, 4, 5\})$ ve $\mathcal{P}(\mathcal{P}(\{1, 2\}))$ kümelerinin kaç elemanı vardır?
:::

::: exercise exr:sets-product-compute {level=1}
$A = \{1, 2\}$ ve $B = \{x, y, z\}$ olsun.

1. $A \times B$ ve $B \times A$ kümelerinin elemanlarını sıralayın.
2. $A \times A$ kümesinin elemanlarını sıralayın ve $\lvert A \times B \times A \rvert$ değerini bulun.
3. $(A \times B) \cap (B \times A)$ kümesini bulun.
:::

::: exercise exr:sets-union-subset {level=2}
$A$ ve $B$ birer küme olsun. Ancak ve ancak $A \cup B = B$ ise $A \subseteq B$ olduğunu ispatlayın.
:::

::: exercise exr:sets-difference-laws {level=2}
$A$, $B$ ve $C$ birer küme olsun. Eleman izleyerek ispatlayın:

1. $A \setminus (B \cup C) = (A \setminus B) \cap (A \setminus C)$;
2. $A \setminus (B \cap C) = (A \setminus B) \cup (A \setminus C)$;
3. $A \setminus (A \setminus B) = A \cap B$.
:::

::: exercise exr:sets-false-laws {level=2}
Her formül bazı kümeler için yanlıştır. Bunu gösteren kümeler bulun ve hatayı açıklayan bir Venn şeması çizin.

1. $(A \setminus B) \cup B = A$.
2. $A \cup (B \cap C) = (A \cup B) \cap C$.
3. $A \setminus (B \setminus C) = (A \setminus B) \setminus C$.
4. $A \cup C = B \cup C$ ise $A = B$ olur.
:::

::: exercise exr:sets-power-set-laws {level=2}
$A$ ve $B$ birer küme olsun.

1. Ancak ve ancak $\mathcal{P}(A) \subseteq \mathcal{P}(B)$ ise $A \subseteq B$ olduğunu ispatlayın.
2. $\mathcal{P}(A \cap B) = \mathcal{P}(A) \cap \mathcal{P}(B)$ eşitliğini ispatlayın.
3. $\mathcal{P}(A) \cup \mathcal{P}(B) \subseteq \mathcal{P}(A \cup B)$ olduğunu ispatlayın ve iki kümenin farklı olabileceğini bir örnekle gösterin.
:::

::: exercise exr:sets-product-laws {level=2}
$A$, $B$ ve $C$ birer küme olsun. $A \times (B \cup C) = (A \times B) \cup (A \times C)$ ve $A \times (B \cap C) = (A \times B) \cap (A \times C)$ eşitliklerini ispatlayın. İlk yasayı @fig:product-grid içindeki resimde olduğu gibi bir ızgarayla çizin.
:::

::: exercise exr:sets-lean-laws {level=2 lean=true}
Mathlib'li Lean'de `A : Set α` kümesi, `α` tipindeki nesnelerin bir özelliğidir ve `x ∈ A` bu özelliğin `x` için geçerli olmasıdır. İki küme, aynı elemanlara sahipse eşittir: bu, `Set.ext` lemmasıdır ve @prop:extensionality ile verilen kuraldır.

1. `A B C : Set α` kümeleri için @prop:distributive-sets önermesindeki ilk dağılma yasasını ispatlayın. Eşitliği tek bir `x` elemanı için bir `↔` önermesine indirgemek üzere `ext x` ile başlayın.
2. @thm:de-morgan-sets teoremindeki De Morgan yasalarından ilkini ispatlayın. Lean, `A` kümesinin tümleyenini `Aᶜ` diye yazar.
:::

::: exercise exr:sets-symmetric-difference {level=3}
İki kümenin simetrik farkı $A \mathbin{\triangle} B = (A \setminus B) \cup (B \setminus A)$ kümesidir. Bu, $A$ ve $B$ kümelerinden yalnızca birinde bulunan elemanların kümesidir.

1. $\{1, 2, 3, 4\} \mathbin{\triangle} \{3, 4, 5\}$ kümesini hesaplayın ve bir Venn şemasında $A \mathbin{\triangle} B$ bölgesini boyayın.
2. $A \mathbin{\triangle} B = (A \cup B) \setminus (A \cap B)$, $A \mathbin{\triangle} \varnothing = A$ ve $A \mathbin{\triangle} A = \varnothing$ eşitliklerini ispatlayın.
3. $(A \mathbin{\triangle} B) \mathbin{\triangle} C = A \mathbin{\triangle} (B \mathbin{\triangle} C)$ eşitliğini ispatlayın.
4. Verilen $A$ ve $B$ kümeleri için $A \mathbin{\triangle} X = B$ denkleminin tek bir $X$ çözümü olduğunu gösterin.
:::

::: exercise exr:sets-interval-families {level=3}
Her birleşimi ya da kesişimi bulun ve cevabınızı iki kapsamayla ispatlayın.

1. $\bigcup_{n=1}^{\infty} [\tfrac1n, 2 - \tfrac1n]$.
2. $\bigcap_{n=1}^{\infty} (-\tfrac1n, \tfrac1n)$.
3. $\bigcap_{n=1}^{\infty} [n, \infty)$.
4. $\bigcup_{n=1}^{\infty} [-n, n]$ ve $\bigcap_{n=1}^{\infty} (1 - \tfrac1n, 1 + \tfrac1n)$.
:::

::: exercise exr:sets-kuratowski {level=3}
$(a, b) = \{\{a\}, \{a, b\}\}$ olarak tanımlayın, tıpkı @rem:sets-kuratowski içinde olduğu gibi. $\{\{a\}, \{a, b\}\} = \{\{c\}, \{c, d\}\}$ eşitliğinin ancak ve ancak $a = c$ ve $b = d$ ise geçerli olduğunu ispatlayın. $a = b$ ve $a \neq b$ durumlarını ayrı ayrı ele alın. Sonra daha basit olan $\{a, \{b\}\}$ seçiminin işe yaramadığını gösterin: $\{a, \{b\}\} = \{c, \{d\}\}$ olduğu hâlde $(a, b) \neq (c, d)$ olacak şekilde $a$, $b$, $c$, $d$ bulun.
:::

::: exercise exr:sets-count-union {level=3}
Sonlu kümeler için $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ olur.

1. Bu kuralı ispatlayın. $A \cup B$ kümesini, ayrık $A \setminus B$, $A \cap B$ ve $B \setminus A$ kümelerinin birleşimi olarak yazın.
2. @fig:venn-three içindeki resmin bölgelerini kullanarak $\lvert A \cup B \cup C \rvert$ için kuralı bulun.
3. 1 ile 1000 arasındaki tam sayılardan kaçı 2'ye, 3'e ya da 5'e bölünür?
:::

::: exercise exr:sets-power-set-induction {level=3 lean=true}
@prop:sets-power-set-size önermesini ikinci bir yolla ispatlayın. $A$ kümesinin $n + 1$ elemanı olsun ve bir $a \in A$ elemanı seçin. $A$ kümesinin alt kümelerini $a$ elemanını içerenler ve içermeyenler diye ikiye ayırın. Her grubun, $\mathcal{P}(A \setminus \{a\})$ kümesi kadar üyesi olduğunu gösterin. $\lvert \mathcal{P}(A) \rvert = 2 \lvert \mathcal{P}(A \setminus \{a\}) \rvert$ sonucuna varın. Bölüm 7 bu adımı bir tümevarımla ispata dönüştürür. Mathlib'li Lean'de sonlu bir `s : Finset α` kümesi için sonuç `Finset.card_powerset` lemmasıdır. Onu bulun ve ifadesini okuyun.
:::

::: exercise exr:sets-no-universal-set {level=4 source=vanheijenoort1967}
Russell'in 1902 tarihli Frege'ye mektubu [@vanheijenoort1967, s. 124 ile 125], Frege'nin kuralının bir çelişkiye götürdüğünü gösterir. @sec:russell-paradox kısmındaki ayırma aksiyomunu kullanın: her $A$ kümesi ve her $P$ özelliği için $\{x \in A \mid P(x)\}$ bir kümedir.

1. $A$ bir küme olsun ve $R_A = \{x \in A \mid x \notin x\}$ olsun. $R_A \notin A$ olduğunu ispatlayın.
2. Hiçbir kümenin, her kümeyi eleman olarak içermediği sonucuna varın.
3. Her $A$ kümesi için, $A$ kümesinin elemanı olmayan bir küme bulunduğunu ispatlayın ve $A = \{\varnothing\}$ olduğunda böyle bir küme bulun.
4. Tek elemanlı bütün kümelerin topluluğunun neden bir küme olmadığını açıklayın. (Bu topluluktan, kümeler kümesinin birleşimini kullanarak bütün kümelerin kümesini kurabileceğinizi gösterin.)
:::

## Konuşalım

- Bir arkadaşınızla $\{1, 2\} = \{2, 1\}$ olduğu hâlde $(1, 2) \neq (2, 1)$ olmasının nedenini konuşun. Günlük hayattan, sıranın önemli olduğu üç şey ve önemli olmadığı üç şey bulun.
- Bir arkadaşınıza $\in$ ile $\subseteq$ arasındaki farkı, kutular içinde kutularla açıklayın. Sonra ona $\varnothing \in \varnothing$ ve $\varnothing \subseteq \varnothing$ olup olmadığını sorun.
- Üç daireli bir Venn şemasının neden üç kümeyle ilgili bir yasayı ispatladığını ve dört dairenin neden dört küme için yetmediğini konuşun. On altı bölgenin hepsini içeren dört küme çizmeyi deneyin.
- $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ eşitliğinin iki kapsamayla ispatını birine öğretin. Her adımda hangi mantık yasasını ya da hangi tanımı kullandığını söylemesini isteyin.
- Küçük proje: bir kütüphanenin ya da bir dükkânın kullandığı küme ailelerini arayın, örneğin her raftaki kitapları ya da her listedeki ürünleri. Bunların bazı birleşimlerini ve kesişimlerini yazın ve ayrık olan iki tanesini bulun.
