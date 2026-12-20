---
title: Küme cebirinin yasaları
source: content/F1-proofs/04-sets/04-set-algebra.md
source_hash: "67a8f449"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayılar $a + b = b + a$ ve $a(b + c) = ab + ac$ gibi yasalara uyar. Kümeler de $\cup$, $\cap$ ve tümleyen için aynı türden yasalara uyar. Kümelerin her yasası bir mantık yasasından gelir, çünkü $\cup$ “veya”ya, $\cap$ “ve”ye, tümleyen de “değil”e dayanır. İspat yöntemi, @prop:extensionality ile eleman izlemedir.

::: proposition prop:sets-basic-laws (Birleşim ve kesişimin ilk yasaları)
$A$, $B$ ve $C$ birer küme olsun. O zaman:

1. $A \cup B = B \cup A$ ve $A \cap B = B \cap A$;
2. $(A \cup B) \cup C = A \cup (B \cup C)$ ve $(A \cap B) \cap C = A \cap (B \cap C)$;
3. $A \cup A = A$ ve $A \cap A = A$;
4. $A \cup \varnothing = A$ ve $A \cap \varnothing = \varnothing$;
5. $A \cap B \subseteq A \subseteq A \cup B$.
:::

::: proof
Madde 2'nin ilk yasasını ispatlayalım. Diğerleri, mantığın karşılık gelen yasalarından aynı biçimde çıkar. Her $x$ için
$$ x \in (A \cup B) \cup C \iff (x \in A \text{ veya } x \in B) \text{ veya } x \in C \iff x \in A \text{ veya } (x \in B \text{ veya } x \in C) \iff x \in A \cup (B \cup C) . $$
İlk ve son adım, iki kez kullanılan birleşim tanımıdır. Ortadaki adım, Bölüm 1'deki $(P \lor Q) \lor R \iff P \lor (Q \lor R)$ yasasıdır. Demek ki iki kümenin elemanları aynıdır ve kümeler eşittir.
:::

Bu ispat bir iki yönlü koşullu önerme zinciridir ve iki kapsamayı birden ispatlar. Her adım bir mantık yasasıysa bu türden bir zincir en kısa ispattır. Bir adım daha fazla düşünmeyi gerektirdiğinde, iki ayrı kapsama daha açıktır. Sıradaki ispat iki biçimi de gösterir.

::: proposition prop:distributive-sets (Dağılma yasaları)
$A$, $B$ ve $C$ birer küme olsun. O zaman
$$ A \cap (B \cup C) = (A \cap B) \cup (A \cap C) \quad\text{ve}\quad A \cup (B \cap C) = (A \cup B) \cap (A \cup C) . $$
:::

::: proof
İlk yasayı iki kapsamayla ispatlayalım.

$x \in A \cap (B \cup C)$ olsun. O zaman $x \in A$ ve ($x \in B$ veya $x \in C$) olur. İki duruma bakalım. $x \in B$ ise $x \in A$ ve $x \in B$ olur, yani $x \in A \cap B$. $x \in C$ ise aynı biçimde $x \in A \cap C$ olur. Her iki durumda da $x \in (A \cap B) \cup (A \cap C)$.

Şimdi $x \in (A \cap B) \cup (A \cap C)$ olsun. O zaman $x \in A \cap B$ veya $x \in A \cap C$ olur. İlk durumda $x \in A$ ve $x \in B$ olur. O zaman $x \in B \cup C$ olur, yani $x \in A \cap (B \cup C)$. İkinci durum, $B$ yerine $C$ konarak aynıdır. Demek ki iki küme eşittir.

İkinci yasa için bir zincir kullanalım. Her $x$ için
$$ x \in A \cup (B \cap C) \iff P \lor (Q \land R) \iff (P \lor Q) \land (P \lor R) \iff x \in (A \cup B) \cap (A \cup C), $$
burada $P$, $Q$ ve $R$ sırasıyla $x \in A$, $x \in B$ ve $x \in C$ önermeleridir. Ortadaki adım, Bölüm 1'deki “veya”nın “ve” üzerine dağılma yasasıdır.
:::

İki kapsamayla yapılan ispat durumlara ayırarak ispat kullandı: “$x \in B$ veya $x \in C$” ifadesi akıl yürütmeyi iki parçaya böler. Birleşimlerle ilgili ispatların çoğu bu biçimde durumlara ayırmayı gerektirir.

Bir Venn şeması bir yasayı tahmin etmenize ve kontrol etmenize yardım eder. @fig:venn-three içindeki resimde $B \cup C$, 2 ile 7 arasındaki bölgelerin kümesidir, bu yüzden $A \cap (B \cup C)$ 4, 5 ve 7. bölgelerden oluşur. Sağ tarafta $A \cap B$ 4 ve 7. bölgelerden, $A \cap C$ 5 ve 7. bölgelerden oluşur, dolayısıyla birleşimleri 4, 5 ve 7. bölgelerden oluşur. İki taraf uyuşur. Bu kontrol aslında bir ispattır, çünkü sekiz bölge, üyeliğin sekiz örüntüsünün hepsini kapsar. Sekiz satırlı bir doğruluk tablosu gibi işler. Dört ya da daha fazla küme için daireler bütün örüntüleri gösteremez ve o zaman yukarıdaki ispatın mantığı bir resimden daha güvenlidir.

## De Morgan yasaları

Bölüm 1, “($P$ veya $Q$) değil” önermesinin “($P$ değil) ve ($Q$ değil)” anlamına geldiğini ve “($P$ ve $Q$) değil” önermesinin “($P$ değil) veya ($Q$ değil)” anlamına geldiğini gösterdi. Bunlar önermeler için De Morgan yasalarıdır. Kümeler için bu yasalar, tümleyenin birleşimlere ve kesişimlere nasıl etki ettiğini söyler.

::: theorem thm:de-morgan-sets (Kümeler için De Morgan yasaları)
$A$ ve $B$, bir $U$ evrensel kümesinin alt kümeleri olsun. O zaman
$$ (A \cup B)^{c} = A^{c} \cap B^{c} \quad\text{ve}\quad (A \cap B)^{c} = A^{c} \cup B^{c} . $$
:::

::: proof
Her $x \in U$ için
$$ x \in (A \cup B)^{c} \iff \text{değil } (x \in A \text{ veya } x \in B) \iff x \notin A \text{ ve } x \notin B \iff x \in A^{c} \cap B^{c} . $$
Ortadaki adım, önermeler için De Morgan yasasıdır. İkinci yasanın ispatı, “ve” ile “veya” yer değiştirerek aynıdır.
:::

::: lean thm:de-morgan-sets
:::

@fig:de-morgan-sets içindeki resim ilk yasayı gösterir. Sözle: bir eleman, iki kümenin de dışındaysa birleşimin dışındadır. Aynı ispat, $U$ yerine herhangi bir $C$ kümesiyle de yasaları verir, örneğin $C \setminus (A \cup B) = (C \setminus A) \cap (C \setminus B)$.

::: figure fig:de-morgan-sets {fig=f1-de-morgan-sets width=1.0}
De Morgan yasası $(A \cup B)^{c} = A^{c} \cap B^{c}$. (a) $A$ ile $B$'nin birleşimi. (b) Birleşimin $U$ içindeki tümleyeni. (c) $A$'nın ve $B$'nin tümleyenleri, her biri açık bir tonda. İki ton, (b)'nin bölgesi olan koyu bölgede örtüşür.
:::

## Kapsamalı yasalar

Kümelerle ilgili bazı olgular kapsamalar hakkındaki önermelerdir. İşte yararlı bir tanesi.

::: proposition prop:sets-subset-intersection (Kapsama ve kesişim)
$A$ ve $B$ kümeleri için ancak ve ancak $A \cap B = A$ ise $A \subseteq B$ olur.
:::

::: proof
$A \subseteq B$ olsun. @prop:sets-basic-laws önermesindeki madde 5'ten $A \cap B \subseteq A$ olur. Öbür kapsama için $x \in A$ alalım. $A \subseteq B$ olduğundan $x \in B$ olur, yani $x \in A \cap B$. Böylece $A \cap B = A$.

Tersine, $A \cap B = A$ olsun ve $x \in A$ alalım. O zaman $x \in A \cap B$ olur, yani $x \in B$. Böylece $A \subseteq B$.
:::

Aynı olgu birleşim için de geçerlidir: ancak ve ancak $A \cup B = B$ ise $A \subseteq B$ olur. Bunu @exr:sets-union-subset alıştırmasında ispatlarsınız.

## Yanlış bir yasa

Doğru görünen her formül bir yasa değildir. $(A \cup B) \setminus B = A$ eşitliği bütün kümeler için doğru mu? $A = B = \{1\}$ deneyin. Sol taraf $\{1\} \setminus \{1\} = \varnothing$, sağ taraf $\{1\}$'dir. Demek ki formül yanlıştır ve bunu tek bir karşı örnek ispatlar. Doğru yasa $(A \cup B) \setminus B = A \setminus B$ yasasıdır: $B$'yi çıkarmak, $A$'nın $B$ içindeki parçasını da çıkarır. Bir Venn şeması bu tür hataları hemen gösterir ve bir yasayı ispatlamaya çalışmadan önce bir şema çizmek iyi bir alışkanlıktır.

::: check chk:sets-laws
1. $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$ eşitliğini kontrol etmek için @fig:venn-three içindeki resmin bölgelerini kullanın.
2. $U$'nun $A$ ve $B$ alt kümeleri için $A \setminus B = A \cap B^{c}$ eşitliğini bir iki yönlü koşullu önerme zinciriyle ispatlayın.
3. $A \setminus (B \setminus C) = (A \setminus B) \setminus C$ eşitliği bütün kümeler için doğru mu? $A = B = C = \{1\}$ ile deneyin.
:::
