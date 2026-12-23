---
title: Çok-bir indirgemeler
source: content/F5-computability/07-reductions/01-rice-reductions.md
source_hash: "ed8f28fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, her “$e \in K$ mi?” sorusunu aynı cevaba sahip “$\pi(e, e) \in K_0$ mı?” sorusuna çevirerek $K_0$ kümesinin karar verilebilir olmadığını gösterdi (@prop:halt-pairs). Bu kısım, bu türden dönüşümlere bir ad verir.

::: definition def:rice-many-one (Çok-bir ve bir-bir indirgeme)
$A, B \subseteq \mathbb{N}$ olsun.

1. $A$'dan $B$'ye bir **çok-bir indirgeme** (many-one reduction), her $x$ için $x \in A \iff f(x) \in B$ olan tam hesaplanabilir bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonudur. Böyle bir fonksiyon varsa $A$, $B$'ye *m-indirgenebilir* denir ve $A \le_m B$ yazılır.
2. **Bir-bir indirgeme** (one-one reduction), birebir olan bir çok-bir indirgemedir. Böyle bir indirgeme varsa $A \le_1 B$ yazarız.
:::

::: lean def:rice-many-one
:::

Çok-bir adı, $f$'nin birçok soruyu tek bir soruya gönderebileceğini söyler. Bir-bir indirgeme aynı zamanda bir çok-bir indirgemedir, yani $A \le_1 B$ ise $A \le_m B$ olur. @fig:rice-reduction içindeki resim bir indirgemeyi iki kutu olarak çizer: önce $f$ dönüşümü, sonra $B$ için bir karar verici gelir. Kelime kümeleri ya da ikili kümeleri de kodları aracılığıyla aynı biçimde indirgenir.

::: figure fig:rice-reduction {fig=f5-rice-reduction width=0.9}
$A$'dan $B$'ye bir çok-bir indirgeme $f$. Solda $f$, $A$'yı $B$'ye, $\mathbb{N}$'nin geri kalanını da $B$'nin dışına gönderir. Sağda $f$ ile $B$ için bir karar vericiden kurulan $A$ için bir karar verici var: $f(x)$ için alınan cevap $x$ için de cevaptır.
:::

::: proposition prop:rice-transitive (İndirgemeler bileşke altında kapalıdır)
Her $A$, $B$ ve $C$ kümesi için:

1. $A \le_m A$; ayrıca $A \le_m B$ ve $B \le_m C$ ise $A \le_m C$;
2. Ancak ve ancak $\mathbb{N} \setminus A \le_m \mathbb{N} \setminus B$ ise $A \le_m B$ olur.

Aynısı $\le_1$ için de geçerlidir.
:::

::: proof
1. Birim fonksiyon $A$'yı $A$'ya indirger. $f$, $A$'yı $B$'ye ve $g$, $B$'yi $C$'ye indirgiyorsa $g \circ f$ tam ve hesaplanabilirdir ve $x \in A \iff f(x) \in B \iff g(f(x)) \in C$ olur. $f$ ve $g$ birebir ise birim fonksiyon ve $g \circ f$ de birebirdir.
2. $x \in A \iff f(x) \in B$ ifadesi $x \notin A \iff f(x) \notin B$ ile aynı şeyi söyler, bu yüzden aynı $f$ işe yarar.
:::

::: lean prop:rice-transitive
:::

::: proposition prop:rice-down (Karar verilebilirlik aşağı taşınır)
$A \le_m B$ olsun. $B$ karar verilebilir ise $A$ da karar verilebilirdir. Yani $A$ karar verilebilir değilse $B$ de değildir.
:::

::: proof
$f$, $A$'yı $B$'ye indirgesin. O zaman $\chi_A = \chi_B \circ f$ olur ve bu, tam hesaplanabilir fonksiyonların bileşkesidir (@def:rgm-decidable).
:::

::: lean prop:rice-down
:::

@prop:rice-down önermesinin ikinci cümlesi, bölümün geri kalanında indirgemelerin nasıl kullanıldığını gösterir. $B$'nin karar verilebilir olmadığını ispatlamak için, karar verilebilir olmadığı bilinen bir kümeyi, çoğunlukla $K$'yı, *$B$'ye* indirgeyin. Yön önemlidir. $B$'nin $K$'ya indirgenmesi yalnızca $B$'nin $K$'dan daha zor olmadığını söyler ve her karar verilebilir küme için böyle bir indirgeme vardır (@exr:rice-decidable-reduces).

## $K$ ve $K_0$

$e \mapsto \pi(e, e)$ dönüşümü birebirdir, bu yüzden @prop:halt-pairs ispatı $K \le_1 K_0$ sonucunu verir. İki küme diğer yönde de s-m-n teoremiyle indirgenir.

::: proposition prop:rice-k-k0 ($K$ ve $K_0$ denktir)
$K \le_1 K_0$ ve $K_0 \le_1 K$.
:::

::: proof
Birincisi yukarıda gösterildi. İkincisi için $P_c$, $(z, y)$ girdisinde $y$'yi yok sayan, $z = \pi(e, x)$ olacak şekilde $e$ ve $x$'i hesaplayan ve $\Phi(e, x)$'i çalıştıran iki girdili program olsun. Bu, @thm:halt-universal ve @thm:rgm-pairing-computable gereğince bir programdır. $f(z) = s^1_1(c, z)$ olsun. Her $y$ girdisi için $P_{f(z)}$, $y$ üzerinde $P_c$'nin $(z, y)$ üzerinde yaptığını yapar. Böylece
$$ f(z) \in K \iff \varphi_{f(z)}(f(z)) \downarrow \iff \Phi(e, x) \downarrow \iff z \in K_0. $$
$f$ fonksiyonu @thm:halt-smn gereğince ilkel özyinelemelidir ve @exr:halt-smn-length gereğince birebirdir.
:::

::: lean prop:rice-k-k0
:::

İspat, bu bölümde tekrar eden örüntüyü gösterir. $K$'dan bir $B$ kümesi hakkında sorular üretmek için, $e$'den, davranışı $P_e$'nin $e$ üzerinde durup durmadığına bağlı olan bir program kurun ve numarasını s-m-n teoremiyle hesaplayın. $P_{f(z)}$ programının kendi girdisine ihtiyacı yoktur ve cevabı yalnızca durup durmaması taşır.

Mathlib, kodlaması olan her tipteki kümeler için her iki bağıntıyı da `ManyOneReducible` ve `OneOneReducible` olarak, `≤₀` ve `≤₁` gösterimleriyle tanımlar. `ManyOneReducible.trans`, `manyOneReducible_refl` ve `OneOneReducible.to_many_one` lemmaları @prop:rice-transitive önermesinin parçalarıdır ve `ComputablePred.computable_of_manyOneReducible` ise @prop:rice-down önermesidir.

::: check chk:rice-reductions
1. Çift sayılar kümesi $\{ 0 \}$ kümesine m-indirgenebilir mi? $\{ 0 \}$ kümesi $\emptyset$ kümesine m-indirgenebilir mi?
2. $A \le_m B$ olsun ve $B$ sonlu olsun. $A$ sonlu olmak zorunda mı?
3. $e \mapsto \pi(e, e)$ dönüşümü neden yalnızca bir çok-bir indirgeme değil, bir bir-bir indirgemedir?
:::
