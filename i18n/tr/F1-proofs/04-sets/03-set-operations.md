---
title: Birleşim, kesişim ve fark
source: content/F1-proofs/04-sets/03-set-operations.md
source_hash: "f889e586"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki kümeden yeni kümeler yapabiliriz, tıpkı iki sayıdan toplama ve çarpma ile yeni sayılar yaptığımız gibi. @fig:sets-opening içindeki resimde verilen 12'nin ve 18'in bölenlerini yeniden alalım:
$$ A = \{1, 2, 3, 4, 6, 12\}, \qquad B = \{1, 2, 3, 6, 9, 18\} . $$
İki kümeden en az birinde olan sayıları, iki kümede de olan sayıları ya da $A$'da olup $B$'de olmayan sayıları toplayabiliriz. Bu üç yeni kümenin her biri, Bölüm 1'deki bir bağlaca karşılık gelir: “veya”, “ve” ve “ve değil”.

::: definition def:union (Birleşim)
İki $A$ ve $B$ kümesinin **birleşim** (union) kümesi, $A$'da veya $B$'de olan nesnelerin kümesidir:
$$ A \cup B = \{x \mid x \in A \text{ veya } x \in B\} . $$
:::

::: definition def:intersection (Kesişim)
İki $A$ ve $B$ kümesinin **kesişim** (intersection) kümesi, hem $A$'da hem $B$'de olan nesnelerin kümesidir:
$$ A \cap B = \{x \mid x \in A \text{ ve } x \in B\} . $$
İki küme, ortak hiçbir elemanları olmadığında, yani $A \cap B = \varnothing$ olduğunda **ayrık** (disjoint) kümelerdir.
:::

::: definition def:set-difference (Fark)
İki $A$ ve $B$ kümesinin **fark** (difference) kümesi, $A$'nın $B$'de olmayan elemanlarının kümesidir:
$$ A \setminus B = \{x \in A \mid x \notin B\} . $$
:::

$A \cup B$ ifadesini “$A$ birleşim $B$”, $A \cap B$ ifadesini “$A$ kesişim $B$”, $A \setminus B$ ifadesini “$A$ fark $B$” diye okuyun. 12'nin ve 18'in bölenleri için
$$ A \cup B = \{1, 2, 3, 4, 6, 9, 12, 18\}, \quad A \cap B = \{1, 2, 3, 6\}, \quad A \setminus B = \{4, 12\}, \quad B \setminus A = \{9, 18\} . $$
$A \setminus B$ kümesi $B \setminus A$ kümesi değildir, bu yüzden fark için iki kümenin sırası önemlidir. Birleşim ve kesişim için önemli değildir: $A \cup B = B \cup A$ ve $A \cap B = B \cap A$.

::: pitfall pit:sets-inclusive-or
Matematikte “veya” her zaman “ikisi de” durumunu içerir. Bu yüzden $A \cup B$, $A \cap B$'nin elemanlarını da içerir: yukarıdaki örnekte 6, $A \cup B$ içindedir ve bir kez yazılmıştır. Günlük konuşmada “çay mı kahve mi?” çoğunlukla “ikisinden biri, ikisi birden değil” demektir. Matematik bu dışlayan anlamı yalnızca açıkça söylediğinde kullanır, örneğin “ikisinden tek biri” dediğinde.
:::

::: example ex:sets-interval-operations (Aralıklarda işlemler)
$I = [0, 2]$ ve $J = [1, 3]$ olsun. Bir $x$ sayısı, $0 \leq x \leq 2$ veya $1 \leq x \leq 3$ olduğunda $I \cup J$ içindedir ve bu, ancak ve ancak $0 \leq x \leq 3$ ise olur. Yani $I \cup J = [0, 3]$. Aynı biçimde $I \cap J = [1, 2]$, $I \setminus J = [0, 1)$ ve $J \setminus I = (2, 3]$. $I \setminus J$ içinde 1 uç noktası dışarıda kalır, çünkü $1 \in J$. $[0, 1)$ ve $[1, 2]$ aralıkları ayrıktır ve birleşimleri $[0, 2]$'dir.
:::

## Venn şemaları ve tümleyen

Birçok problemde bütün kümeler tek bir sabit kümenin alt kümeleridir. Tam sayılarla ilgili bir problemde bu küme $\mathbb{Z}$, düzlemin noktalarıyla ilgili bir problemde düzlemin kendisidir. Bu sabit kümeye evrensel küme deriz ve onu $U$ ile gösteririz.

::: definition def:complement (Tümleyen)
$U$ bir küme, yani problemin **evrensel küme**si (universal set) olsun ve $A \subseteq U$ olsun. $A$'nın **tümleyen**i (complement), $U$'nun $A$'da olmayan elemanlarının kümesidir:
$$ A^{c} = U \setminus A = \{x \in U \mid x \notin A\} . $$
:::

::: lean def:complement
:::

Venn şeması $U$'yu bir dikdörtgen, kümeleri de onun içindeki daireler olarak çizer. Resimdeki bir nokta olası bir elemanı, boyalı bir bölge de oluşturduğumuz kümeyi gösterir. @fig:venn-two içindeki resim dört işlemi gösterir.

::: figure fig:venn-two {fig=f1-venn-two width=1.0}
$U$ evrensel kümesi içinde iki $A$ ve $B$ kümesi üzerindeki işlemler. (a) Birleşim. (b) Kesişim. (c) $A \setminus B$ farkı: $A$'nın $B$ dışında kalan kısmı. (d) $A$'nın tümleyeni: $U$'nun $A$ dışında kalan kısmı.
:::

Tümleyen, evrensel kümeye bağlıdır. $U = \mathbb{Z}$ ile $\mathbb{N}$'nin tümleyeni, negatif tam sayıların kümesi $\{-1, -2, -3, \dots\}$'tir. $U = \mathbb{R}$ ile $\mathbb{N}$'nin tümleyeni $\tfrac12$'yi, $\pi$'yi ve doğal sayı olmayan bütün öbür gerçek sayıları da içerir. Bu yüzden $U$'nun ne olduğunu her zaman söyleriz. Her $A \subseteq U$ için iki olgu geçerlidir: $(A^{c})^{c} = A$, çünkü “$A$'da olmayanda olmayan” ifadesi “$A$'da olan” demektir; ayrıca $B \subseteq U$ ise $A \setminus B = A \cap B^{c}$.

## Üç küme

$A$, $B$ ve $C$ gibi üç kümede, $U$'nun her elemanı için sekiz olası durum vardır: $A$'da olmak ya da olmamak, $B$'de olmak ya da olmamak, $C$'de olmak ya da olmamak ve $2 \cdot 2 \cdot 2 = 8$. Üç daireli bir Venn şeması, @fig:venn-three içindeki resimde görüldüğü gibi, $U$'yu her durum için bir tane olmak üzere sekiz bölgeye ayırır. $A$, $B$ ve $C$'den işlemlerle kurduğumuz her küme, sekiz bölgenin bazılarının birleşimidir.

::: figure fig:venn-three {fig=f1-venn-three width=0.5}
Bir $U$ evrensel kümesindeki üç küme onu sekiz bölgeye ayırır: 1, 2, 3 tek bir kümede, 4, 5, 6 yalnızca iki kümede, 7 üç kümede de (boyalı) ve 8 hiçbirinde değildir.
:::

Örneğin $A \cap B$, 4 ve 7 numaralı bölgelerden oluşur, $(A \cap B) \setminus C$ ise 4 numaralı bölgedir. $A \cup B \cup C$ kümesi 1'den 7'ye kadar olan bölgelerden oluşur ve tümleyeni 8 numaralı bölgedir. Burada $A \cup B \cup C$ ifadesini parantezsiz yazdık. Sonraki kısım $(A \cup B) \cup C = A \cup (B \cup C)$ olduğunu gösterir, bu yüzden parantezler önemli değildir.

::: check chk:sets-operations
1. $U = \{1, 2, \dots, 10\}$, $A = \{1, 2, 3, 4, 5\}$ ve $B = \{2, 4, 6, 8, 10\}$ olsun. $A \cup B$, $A \cap B$, $A \setminus B$, $B \setminus A$ ve $A^{c}$ kümelerini bulun.
2. $(0, 5) \cap [3, 8)$ ve $(0, 5) \setminus [3, 8)$ kümelerini bulun.
3. @fig:venn-three içindeki resimde hangi bölgeler $A \setminus (B \cup C)$ kümesini oluşturur? Hangileri $(A \cup B) \cap C$ kümesini oluşturur?
:::
