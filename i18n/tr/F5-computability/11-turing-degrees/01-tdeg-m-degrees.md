---
title: m-dereceleri
source: content/F5-computability/11-turing-degrees/01-tdeg-m-degrees.md
source_hash: "0fa729be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir indirgeme iki kümeyi karşılaştırır. Birbirine indirgenen kümeler eşit derecede zordur ve onları tek bir sınıfta toplarız.

::: definition def:tdeg-m-degree (m-derecesi)
$A, B \subseteq \mathbb{N}$ kümeleri için $A \le_m B$ ve $B \le_m A$ ise bu kümelere *m-denk* denir ve $A \equiv_m B$ yazılır. $A$'nın **m-derecesi** (m-degree) şu sınıftır: $\deg_m(A) = \{ B : B \equiv_m A \}$. $A \le_m B$ ise $\deg_m(A) \le \deg_m(B)$ yazarız. Aynı biçimde $\le_1$ ilişkisi $A \equiv_1 B$ denkliğini ve $1$-derecelerini verir.
:::

::: lean def:tdeg-m-degree
:::

@prop:rice-transitive gereğince $\equiv_m$ yansıyan ve geçişkendir, biçiminden dolayı da simetriktir. Yani bir denklik bağıntısıdır. Sıralama iyi tanımlıdır: $A \equiv_m A'$, $B \equiv_m B'$ ve $A \le_m B$ ise $A' \le_m A \le_m B \le_m B'$ olur. Örneğin @prop:rice-k-k0 gereğince $K \equiv_1 K_0$ olduğundan $\deg_m(K) = \deg_m(K_0)$ olur.

$A$ ile $B$'nin *birleşimi* (join) $A \oplus B = \{ 2x : x \in A \} \cup \{ 2x + 1 : x \in B \}$ kümesidir. Çift sayılarda $A$'nın bir kopyasını, tek sayılarda $B$'nin bir kopyasını taşır.

::: proposition prop:tdeg-m-order (m-derecelerinin sıralaması)
1. $\le$ ilişkisi m-dereceleri üzerinde bir kısmi sıralamadır.
2. $\deg_m(A \oplus B)$, $\deg_m(A)$ ile $\deg_m(B)$'nin en küçük üst sınırıdır.
3. $\deg_m(\emptyset) = \{ \emptyset \}$ ve $\deg_m(\mathbb{N}) = \{ \mathbb{N} \}$. $A$ karar verilebilir ve $B \ne \emptyset, \mathbb{N}$ ise $A \le_m B$ olur.
4. H.s. bir kümeye m-denk olan küme de h.s.'dir. H.s. kümelerin m-dereceleri arasında en büyüğü $\deg_m(K)$'dır.
:::

::: proof
1. Yansıma ve geçişkenlik @prop:rice-transitive önermesinden gelir. $\deg_m(A) \le \deg_m(B) \le \deg_m(A)$ ise $A \equiv_m B$ olur, dolayısıyla iki derece eşittir.
2. $x \mapsto 2x$ ve $x \mapsto 2x + 1$ dönüşümleri $A$ ile $B$'yi $A \oplus B$'ye indirger. $f$, $A$'yı $C$'ye ve $g$, $B$'yi $C$'ye indirgesin. $h(2x) = f(x)$ ve $h(2x + 1) = g(x)$ olsun. O zaman $h$ tam ve hesaplanabilirdir ve $h$, $A \oplus B$'yi $C$'ye indirger.
3. $f$, $B$'yi $\emptyset$'ye indirgiyorsa $x \in B \iff f(x) \in \emptyset$ olur, yani $B = \emptyset$ olur. $\mathbb{N}$ durumu aynıdır. Şimdi $b \in B$ ve $c \notin B$ olsun. $x \in A$ için $f(x) = b$ ve $x \notin A$ için $f(x) = c$ dönüşümü, $A$ karar verilebilir olduğundan hesaplanabilirdir ve $A$'yı $B$'ye indirger.
4. İlk iddia @prop:cenum-union önermesidir. @exr:rice-k-complete gereğince her h.s. küme için $\le_1 K$ olur ve $K$ h.s.'dir (@prop:cenum-k-ce).
:::

::: lean prop:tdeg-m-order
:::

Buna göre karar verilebilir kümelerin m-dereceleri $\{ \emptyset \}$, $\{ \mathbb{N} \}$ ve geri kalan hepsi için tek bir derecedir. Bu son derece, ilk ikisi dışındaki her derecenin altında yer alır. @fig:tdeg-m-degrees içindeki resim ciltteki bazı dereceleri gösterir. $K$ ile $\overline{K}$ karşılaştırılamaz. $K \le_m \overline{K}$ olsaydı @prop:rice-transitive gereğince $\overline{K} \le_m K$ olurdu. Bu durumda @prop:cenum-union gereğince $\overline{K}$ h.s. olurdu ve bu @prop:cenum-k-ce ile çelişirdi. $\overline{K} \le_m K$ durumu da aynıdır.

::: figure fig:tdeg-m-degrees {fig=f5-tdeg-m-degrees width=0.85}
Bazı m-dereceleri. $A \le_m B$ ise $\deg_m(A)$'dan $\deg_m(B)$'ye yukarı doğru bir ok çizilmiştir. Geçişkenlikle başka oklardan çıkan oklar çizilmemiştir. $\emptyset$ ve $\mathbb{N}$ dereceleri en altta yer alır ve karşılaştırılamaz. Çift sayılar diğer karar verilebilir kümeleri temsil eder. $K$ ile $\overline{K}$ karşılaştırılamaz, $K \oplus \overline{K}$ bunların birleşimidir ve $\mathrm{Tot}$, @thm:ahier-tot gereğince hepsinin üstünde yer alır.
:::

::: check chk:tdeg-m-degrees
1. $\{ 0 \}$ kümesi çift sayılar kümesine m-denk midir?
2. $K \oplus \overline{K}$ h.s. midir?
3. @prop:tdeg-m-order önermesinin 3. maddesi neden $B \ne \emptyset, \mathbb{N}$ koşulunu ister?
:::
