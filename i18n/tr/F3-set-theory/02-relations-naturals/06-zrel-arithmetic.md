---
title: Omega üzerinde aritmetik ve sıralama
source: content/F3-set-theory/02-relations-naturals/06-zrel-arithmetic.md
source_hash: "a04bd95b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Özyineleme teoremiyle $\omega$ üzerinde toplama ve çarpmayı, F1, Bölüm 11'in bir Peano sistemi üzerinde yaptığı gibi tanımlarız. Böylece F1'in Peano aksiyomlarından ispatladığı aritmetik kuralları, aynı ispatlarla $\omega$ içinde de geçerlidir. Bu kısımdaki yeni olgu sıralamayla ilgilidir: von Neumann doğal sayıları için $m < n$, $m \in n$ demektir.

## Toplama ve çarpma

$m \in \omega$ seçin. Özyineleme teoremi, $X = \omega$, $a = m$ ve $g = s$ ile şu özelliği sağlayan $n \mapsto m + n$ fonksiyonunu verir:
$$ m + 0 = m, \qquad m + S(n) = S(m + n) . $$
Teoremin $a = 0$ ve $g(x) = x + m$ ile ikinci kez kullanımı, şu özelliği sağlayan $n \mapsto m \cdot n$ fonksiyonunu verir:
$$ m \cdot 0 = 0, \qquad m \cdot S(n) = m \cdot n + m . $$
Teoremi her $m$ için bir kez kullanmak, her $m$ için bir fonksiyon verir. Toplamayı $\omega \times \omega \to \omega$ biçiminde tek bir fonksiyon olarak elde etmek için bu fonksiyonları bir araya toplarız. $\{((m, n), m + n) : m, n \in \omega\}$ kümesi, “$m$ için, $n$'deki değeri $k$ olan bir yaklaşım vardır” formülüyle, ayırma ile $(\omega \times \omega) \times \omega$ kümesinden ayrılır.

::: example ex:zrel-two-plus-two (Küme olarak 2 + 2 = 4)
$1 = S(0)$ ve $2 = S(1)$ olduğundan:
$$ 2 + 2 = 2 + S(1) = S(2 + 1) = S(2 + S(0)) = S(S(2 + 0)) = S(S(2)) = S(3) = 4 . $$
Her adım toplamanın iki kuralından biridir. Küme olarak $S(S(2)) = \{0, 1, 2, 3\}$ olur. Bu, @fig:zrel-opening içindeki kümedir.
:::

F1, toplama ve çarpmanın birleşme ve değişme özelliklerine sahip olduğunu, çarpmanın toplama üzerine dağıldığını ve sadeleştirmenin geçerli olduğunu Peano aksiyomlarından ispatladı (@prop:nat-add-comm, @prop:nq-add-cancel, @prop:nq-mul-rules). Bu ispatlar yalnızca Peano aksiyomlarını ve iki özyinelemeyi kullanır, bu yüzden @thm:zrel-omega-peano gereğince $\omega$ hakkında birer ispattır. Bunları yinelemiyoruz.

## Sıralama elemanlık bağıntısıdır

F1, $m \le n$ ifadesini bir $k$ için $n = m + k$ olması, $m < n$ ifadesini ise $m \le n$ ve $m \ne n$ olması olarak tanımladı (@def:nq-nat-order). von Neumann doğal sayıları için daha kısa bir tanım vardır.

::: proposition prop:zrel-order-membership (Sıralama ve elemanlık)
Her $m, n \in \omega$ için:

1. $m < n$ ancak ve ancak $m \in n$ ise;
2. $m \in n$ ise $m \subsetneq n$ olur.

Yani her doğal sayı, kendisinden küçük doğal sayıların kümesidir: $n = \{m \in \omega : m < n\}$.
:::

::: proof
Önce şunu gösterelim: $m < S(n)$ ancak ve ancak $m < n$ ya da $m = n$ ise. $m < S(n)$ ise $k \ne 0$ olmak üzere $S(n) = m + k$ olur. @ex:zrel-zero-or-successor gereğince bir $j$ için $k = S(j)$ olur, dolayısıyla $S(n) = m + S(j) = S(m + j)$ ve $s$ birebir olduğundan $n = m + j$ olur. Yani $m \le n$. Tersine, $m \le n$ ise $n = m + j$ ve $S(n) = m + S(j)$ olur, dolayısıyla $m \le S(n)$. Ayrıca $m \ne S(n)$ olur, çünkü $m = m + S(j)$ olsaydı sadeleştirmeyle $S(j) = 0$ çıkardı.

Şimdi madde 1'i $n$ üzerinde tümevarımla ispatlayalım. $A$, şu koşulu sağlayan $n \in \omega$ elemanlarının kümesi olsun: her $m \in \omega$ için, $m < n$ ancak ve ancak $m \in n$ ise. O zaman $0 \in A$ olur: hiçbir $m$ için $m < 0$ değildir ve hiçbir $m$, $0 = \emptyset$ kümesinde değildir. $n \in A$ ve $m \in \omega$ olsun. O zaman
$$ m < S(n) \iff m < n \text{ veya } m = n \iff m \in n \text{ veya } m = n \iff m \in S(n) . $$
Yani $S(n) \in A$ olur ve @thm:zrel-omega-induction gereğince $A = \omega$ olur.

Madde 2 için $m \in n$ olsun. $n$ geçişken olduğundan $m \subseteq n$ olur. Ayrıca $m \ne n$ olur, çünkü $m \in m$ yanlıştır (@thm:zfc-no-self-member). Yani $m \subsetneq n$.
:::

::: lean prop:zrel-order-membership
:::

Madde 2'nin karşıtı da geçerlidir: doğal sayılar için $m \subsetneq n$ ise $m \in n$ olur. İspatı daha fazla özen ister ve @exr:zrel-subset-member bunu sorar. Bununla birlikte $m < n$, $m \in n$ ve $m \subsetneq n$ bağıntıları $\omega$ üzerinde birbiriyle örtüşür. Böylece sıralamayı kümelerden okuyabiliriz: $3 = \{0, 1, 2\}$ olduğundan $1 \in 3$ olur ve $\{0\} \subsetneq \{0, 1, 2\}$ olur.

## Omega iyi sıralıdır

F1, doğal sayıların boş olmayan her kümesinin bir en küçük elemanı olduğunu ispatladı (@thm:well-ordering). $\omega$ için temel aksiyomu kısa bir ispat verir.

::: proposition prop:zrel-omega-well-ordered (Omega elemanlık bağıntısıyla iyi sıralıdır)
$\omega$ kümesinin boş olmayan her $X$ alt kümesinin bir en küçük elemanı vardır: her $k \in X$ için $m \le k$ olan bir $m \in X$.
:::

::: proof
Temel aksiyomu (@def:zfc-foundation) gereğince $X$ kümesinin $m \cap X = \emptyset$ olan bir $m$ elemanı vardır. $k \in X$ olsun. $k < m$ ise @prop:zrel-order-membership gereğince $k \in m$ olur, dolayısıyla $k \in m \cap X$ olur, ama bu küme boştur. Yani $k < m$ yanlıştır ve $\omega$ üzerindeki sıralama tam olduğundan $m \le k$ olur (F1, @prop:nq-nat-order).
:::

::: lean prop:zrel-omega-well-ordered
:::

Böylece $\in$ ile birlikte $\omega$ bir iyi sıralı kümedir: boş olmayan her alt kümesinin bir en küçük elemanı olan bir tam sıralama. Bölüm 3, $\in$ ile iyi sıralanan geçişken bir kümeye ordinal der. O zaman her doğal sayı ve $\omega$'nın kendisi birer ordinaldir. Bunlar ilk ordinallerdir ve $\omega$, doğal sayı olmayan en küçük ordinaldir.

::: check chk:zrel-arithmetic
1. $2 \cdot 2$ işlemini çarpmanın iki kuralıyla adım adım hesaplayın.
2. $2 \in 4$ ve $4 \in 2$ olup olmadığına karar vermek için @prop:zrel-order-membership sonucunu kullanın.
3. @prop:zrel-omega-well-ordered ispatında, temel aksiyomu $X = \{2, 3, 5\}$ kümesinin hangi elemanını verir?
:::
