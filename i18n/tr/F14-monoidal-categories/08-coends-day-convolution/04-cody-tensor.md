---
title: Funktörlerin tensör çarpımı
source: content/F14-monoidal-categories/08-coends-day-convolution/04-cody-tensor.md
source_hash: "c79a9094"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sağ modül ile bir sol modülün bir tensör çarpımı vardır. Bir ön demet ile bir funktörün de var mıdır?

## Tanım ve örnekler

::: definition def:cody-tensor (Funktörlerin tensör çarpımı)
$\mathcal{C}$ küçük bir kategori, $W \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ bir ön demet, $F \colon \mathcal{C} \to \mathcal{E}$ de kotam bir kategoriye bir funktör olsun. $W$ ve $F$ için **funktörlerin tensör çarpımı** (tensor product of functors) şu nesnedir:
$$ W \otimes_{\mathcal{C}} F = \int^c W(c) \cdot F(c) \quad \text{şu kategoride: } \mathcal{E} . $$ {#eq:cody-tensor}
:::

$\mathcal{E} = \mathsf{Set}$ için $(w, x)$ ikilisinin sınıfını $w \otimes x$ ile yazarız. O zaman @eq:cody-functor-gluing, $w f \otimes x = w \otimes f x$ kuralıdır.

::: example ex:cody-tensors (Beş tensör çarpımı)
1. $\mathcal{C} = \mathsf{B}G$ ve $\mathcal{E} = \mathsf{Set}$ için bu, $X \times_G Y$ kümesidir. @fig:cody-gluing $1 \otimes a = 2 \otimes b$, $1 \otimes b = 2 \otimes a$ ve $3 \otimes a = 3 \otimes b$ olduğunu gösterir.
2. $W = \mathcal{C}(-, a)$ için $h \otimes x \mapsto h x$ ile $\mathcal{C}(-, a) \otimes_{\mathcal{C}} F \cong F(a)$ olur (@thm:cody-co-yoneda). Aynı biçimde $W \otimes_{\mathcal{C}} \mathcal{C}(a, -) \cong W(a)$ olur. $R \otimes_R N \cong N$ ve $M \otimes_R R \cong M$ ile karşılaştırın.
3. $W(c) = \{\ast\}$ için kural $x \sim f x$ olur, dolayısıyla $W \otimes_{\mathcal{C}} F = \operatorname{colim} F$'dir.
4. $\mathcal{C}$'nin, endomorfizma halkası $R$ olan tek nesnesi olsun; kümelerin yerine değişmeli grupları, $\times$ yerine $\otimes_{\mathbb{Z}}$'yi, funktörlerin yerine toplamsal funktörleri koyun. O zaman $W$ bir sağ modül, $F$ bir sol modüldür ve kouç $M \otimes_R N$'dir. @exr:cody-ring-tensor ayrıntıları sorar.
5. $F = \mathsf{y} \colon \mathcal{C} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ için, her nesnede @eq:cody-co-yoneda-presheaf gereğince, $W \otimes_{\mathcal{C}} \mathsf{y} \cong W$ elde ederiz.
:::

::: proposition prop:cody-tensor-hom (Tensör ve Hom)
$\mathcal{C}$ küçük, $\mathcal{E}$ kotam ve yerel olarak küçük olsun. Bir $W$ ön demeti, bir $F \colon \mathcal{C} \to \mathcal{E}$ funktörü ve bir $Z$ nesnesi için, $W$'ye ve $Z$'ye göre doğal olan şu birebir örten fonksiyon vardır:
$$ \mathcal{E}(W \otimes_{\mathcal{C}} F, Z) \cong \operatorname{Nat}\bigl( W, \mathcal{E}(F(-), Z) \bigr) , $$ {#eq:cody-tensor-hom}
Demek ki $- \otimes_{\mathcal{C}} F$, $Z \mapsto \mathcal{E}(F(-), Z)$'nin sol eşleniğidir ve kolimitleri korur.
:::

::: proof
@prop:cody-hom ve @eq:cody-copower gereğince sol taraf $\int_c \mathcal{E}(W(c) \cdot F(c), Z) \cong \int_c \mathsf{Set}( W(c), \mathcal{E}(F(c), Z) )$'dir. @prop:kan-end-nat gereğince bu uç sağ taraftır. Bütün adımlar $W$'ye ve $Z$'ye göre doğaldır. Sol eşlenikler kolimitleri korur (@thm:adj-preserves-limits).
:::

Örnek 2 gereğince $- \otimes_{\mathcal{C}} F$ funktörü $\mathsf{y}(a)$'yı $F(a)$'ya gönderir. Bu, @thm:kan-yoneda-extension içindeki $\operatorname{Lan}_{\mathsf{y}} F$ genişlemesidir.

## Bir kouç olarak iz

Bir hom-funktörü iki değişkenli bir funktördür, dolayısıyla bir koucu vardır. Vektör uzayları için bu nedir? Bir kokama, $V$'nin endomorfizmaları üzerinde, $f \colon V \to V'$ ve $g \colon V' \to V$ için $v_V(g \circ f) = v_{V'}(f \circ g)$ olan bir $v_V$ dönüşümleri ailesidir. Bir tanesini biliyorsunuz: iz. Sayılarla bir kontrol için şunları alın:
$$ f = \begin{pmatrix} 1 & 2 \\ 0 & 1 \\ 3 & 0 \end{pmatrix} \colon K^2 \to K^3 , \qquad g = \begin{pmatrix} 1 & 0 & 2 \\ 1 & 1 & 0 \end{pmatrix} \colon K^3 \to K^2 . $$
$g f$ matrisinin köşegeni $7, 3$, $f g$'ninki $3, 1, 6$'dır. Her iki iz de $10$'dur.

$n \ge 0$ için $K^n$ uzayları, sonlu boyutlu uzayların, her izomorfizma sınıfı için bir nesnesi olan küçük bir $\mathcal{M}$ tam alt kategorisini oluşturur. Koucu vektör uzaylarında alırız, dolayısıyla $v_V$ dönüşümleri doğrusaldır.

::: proposition prop:cody-trace (İz evrensel bir kokamadır)
$K$ bir cisim, $T \colon \mathcal{M}^{\mathrm{op}} \times \mathcal{M} \to \mathsf{Vect}_K$ de $T(V', V) = \operatorname{Hom}_K(V', V)$ funktörü olsun. O zaman
$$ \int^{V} \operatorname{Hom}_K(V, V) \cong K , $$ {#eq:cody-trace}
olur ve evrensel kokama, $\operatorname{tr}_V \colon \operatorname{Hom}_K(V, V) \to K$ izlerinin ailesidir.
:::

::: proof
$f \colon V \to V'$ ve $g \in T(V', V)$ için $T(f, V)(g) = g \circ f$ ve $T(V', f)(g) = f \circ g$ olur. Demek ki kokama koşulu şudur:
$$ v_V(g \circ f) = v_{V'}(f \circ g) . $$ {#eq:cody-trace-cowedge}
İzler doğrusaldır ve bunu sağlar, çünkü her iki taraf $\sum_{i, j} g_{ij} f_{ji}$'dir.

$v_V \colon \operatorname{Hom}_K(V, V) \to Z$, @eq:cody-trace-cowedge koşulunu sağlayan doğrusal dönüşümler olsun. Bütün $V$'ler için $u \circ \operatorname{tr}_V = v_V$ olan bir $u \colon K \to Z$ doğrusal dönüşümü $u(1) = v_K(1)$ eşitliğini sağlamalıdır, çünkü $\operatorname{tr}_K$, $K$'nin birim dönüşümüdür. Demek ki $u$ tektir. $z = v_K(1)$ ve $u(t) = t z$ alın. $V = K^n$ için $v_V(h) = \operatorname{tr}(h) z$ olduğunu göstermeliyiz. Her iki taraf $h$'ye göre doğrusaldır, dolayısıyla $h$ olarak $E_{ij}$ matris birimini alabiliriz.

Bu, $K$ üzerinden çarpanlara ayrılır: $\iota_i \colon K \to K^n$, $t \mapsto t e_i$ ve $j$. koordinat $\pi_j \colon K^n \to K$ olmak üzere $E_{ij} = \iota_i \circ \pi_j$'dir. @eq:cody-trace-cowedge gereğince
$$ v_V(E_{ij}) = v_V(\iota_i \circ \pi_j) = v_K(\pi_j \circ \iota_i) = v_K(\delta_{ij}) = \delta_{ij} \, z = \operatorname{tr}(E_{ij}) \, z . $$
$n = 0$ için gösterilecek bir şey yoktur, çünkü $\operatorname{Hom}_K(0, 0) = 0$'dır.
:::

Tek bir $n$ için @prop:dual-trace-unique ile karşılaştırın. $\mathsf{Set}$ içinde izler aynı funktörün evrensel bir kokaması değildir. $h \mapsto \det(1 + h)$ dönüşümleri de @eq:cody-trace-cowedge koşulunu sağlar: satırları $(1, -f)$ ve $(g, 1)$ olan blok matrisin determinantı, bloklardan birinin ya da öbürünün yok edilmesiyle, hem $\det(1 + g f)$ hem $\det(1 + f g)$'dir. Ama $h = 0$ ve $h = \operatorname{diag}(1, -1)$'in izi $0$'dır ve burada değerler $1$ ve $0$'dır. Demek ki bu dönüşümler iz üzerinden çarpanlara ayrılmaz.

::: check chk:cody-tensor
1. $\mathcal{C}$, tek $f \colon 0 \to 1$ oklu kategori olsun. Kümeler için $W \otimes_{\mathcal{C}} F$'yi, $W(0) \times F(0) \amalg W(1) \times F(1)$'in bir bölüm kümesi olarak betimleyin.
2. $f = (1, 2)^{\top} \colon K \to K^2$ ve $g = (3, 4) \colon K^2 \to K$ için $\operatorname{tr}(gf)$ ve $\operatorname{tr}(fg)$'yi hesaplayın.
3. @prop:cody-trace ispatı, $v_V$'nin doğrusal olmasını nerede kullanır?
:::
