---
title: Profunktörler
source: content/F14-monoidal-categories/08-coends-day-convolution/05-cody-profunctors.md
source_hash: "130a5842"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $A$ kümesinden bir $B$ kümesine bir bağıntı, doğruluk değerlerinden oluşan bir tablodur ve bağıntıların bileşkesi alınabilir. $A$ ve $B$ kategori, elemanlar da küme ise ne elde ederiz?

## Ortadan geçerek bileşke

::: definition def:cody-profunctor (Profunktör)
$\mathcal{A}$ ve $\mathcal{B}$ kategori olsun. $\mathcal{A}$'dan $\mathcal{B}$'ye bir $P$ **profunktör**ü (profunctor), bir $P \colon \mathcal{B}^{\mathrm{op}} \times \mathcal{A} \to \mathsf{Set}$ funktörüdür. Profunktörlerin bir morfizması bir doğal dönüşümdür. $Q$, $\mathcal{B}$'den $\mathcal{C}$'ye bir profunktör olsun ve $\mathcal{B}$ küçük olsun. $Q \circ P$ bileşkesi, $\mathcal{A}$'dan $\mathcal{C}$'ye şu profunktördür:
$$ (Q \circ P)(c, a) = \int^b Q(c, b) \times P(b, a) . $$ {#eq:cody-profunctor}
Yerel olarak küçük bir $\mathcal{A}$ için $\mathcal{A}$'dan $\mathcal{A}$'ya $H_{\mathcal{A}}(a', a) = \mathcal{A}(a', a)$ profunktörü birimdir.
:::

$p \in P(b, a)$'yı $b$'den $a$'ya bir ok olarak düşünün. $g \colon b' \to b$ ve $f \colon a \to a'$ için $p g \in P(b', a)$ ve $f p \in P(b, a')$ vardır. Bir bileşkenin elemanları $q \otimes p$'lerdir: $b$'de buluşan iki $q \in Q(c, b)$ ve $p \in P(b, a)$ oku. Kural şudur:
$$ g q \otimes p = q \otimes p g \qquad \text{şunlar için: } g \colon b \to b' , \; q \in Q(c, b) , \; p \in P(b', a) . $$ {#eq:cody-profunctor-rule}
Demek ki $\mathcal{B}$'nin ortadaki bir morfizması iki yandan herhangi birine geçebilir (@fig:cody-profunctor). Ortadaki kategori küçük olmalıdır, çünkü kümelerin büyük bir ailesinin koucu bir küme olmayabilir.

::: figure fig:cody-profunctor {fig=f14-cody-profunctor width=0.9}
İki profunktörün bileşkesi. Bir $g \colon b \to b'$ morfizması $q$ ile $p$'yi bağlar. $b$ üzerinden giden yol ile $b'$ üzerinden giden yol, bileşkenin aynı elemanıdır.
:::

::: example ex:cody-relations (Bağıntılar ve matrisler)
$A = \{1, 2\}$, $B = \{u, v, w\}$ ve $C = \{x, y\}$, yalnızca birim morfizmaları olan kategoriler olarak görülen kümeler olsun. $P$ ve $Q$'nun kümelerinin büyüklükleri şunlar olsun:
$$ P = \begin{pmatrix} 1 & 0 \\ 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{matrix} u \\ v \\ w \end{matrix} \, , \qquad Q = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} \begin{matrix} x \\ y \end{matrix} \, , $$
Burada $P$'nin sütunları $1, 2$, $Q$'nun sütunları $u, v, w$'dir. Ortadaki kategoride yapıştırma yapacak morfizma yoktur, dolayısıyla @eq:cody-profunctor $b$ üzerinden bir ayrık birleşimdir ve büyüklükler matrisler olarak çarpılır. $Q P$ çarpımının satırları $2, 1$ ve $0, 1$'dir. $2$ elemanı, $x$'ten $1$'e giden yolları sayar: $u$ üzerinden ve $v$ üzerinden.

Bir bağıntı yalnızca bir yol olup olmadığını bilir. Kümelerin yerine doğruluk değerleri, çarpımın yerine “ve”, koçarpımın yerine “ya da” konulunca kouç $\bigvee_b ( Q(c, b) \wedge P(b, a) )$, yani bağıntıların alışılmış bileşkesi olur. Burada satırları $1, 1$ ve $0, 1$'dir.
:::

Çift modüller bunun toplamsal biçimidir. Tek nesneli kategoriler olarak görülen $R$ ve $S$ halkaları için $R$'den $S$'ye toplamsal bir profunktör, $R$'nin soldan ve $S$'nin sağdan etki ettiği, etkileri birbiriyle değişmeli olan bir gruptur. Bileşke, ortadaki halka üzerinde tensör çarpımıdır.

::: proposition prop:cody-composition (Profunktörlerin bileşkesi)
$\mathcal{A}$, $\mathcal{B}$, $\mathcal{C}$ ve $\mathcal{D}$ küçük, $P$, $Q$, $R$ de sırasıyla $\mathcal{A}$'dan $\mathcal{B}$'ye, $\mathcal{B}$'den $\mathcal{C}$'ye ve $\mathcal{C}$'den $\mathcal{D}$'ye profunktörler olsun. $(r \otimes q) \otimes p \mapsto r \otimes (q \otimes p)$, $g \otimes p \mapsto p g$ ve $p \otimes f \mapsto f p$ kuralları, $P$, $Q$ ve $R$'ye göre doğal olan $\alpha \colon (R \circ Q) \circ P \to R \circ (Q \circ P)$, $\lambda \colon H_{\mathcal{B}} \circ P \to P$ ve $\rho \colon P \circ H_{\mathcal{A}} \to P$ izomorfizmalarını tanımlar. Bunlar beşgeni ve üçgeni sağlar. Özel olarak, $\mathcal{A}$'dan $\mathcal{A}$'ya profunktörler, $\circ$ çarpımı ve $H_{\mathcal{A}}$ birimiyle bir monoidal kategori oluşturur.
:::

::: proof
@eq:cody-product-rule ve @thm:cody-fubini teoreminin duali gereğince, hem $((R \circ Q) \circ P)(d, a)$ hem $(R \circ (Q \circ P))(d, a)$, $\mathcal{C} \times \mathcal{B}$ üzerinde $R(d, c) \times Q(c, b) \times P(b, a)$'nın koucudur; $(r, q, p)$ üçlüsünün sınıfları $(r \otimes q) \otimes p$ ve $r \otimes (q \otimes p)$'dir. Bu, $\alpha$'yı verir. $\lambda$ ve $\rho$ dönüşümleri, @eq:cody-co-yoneda-presheaf ve @eq:cody-co-yoneda izomorfizmalarıdır.

Dört profunktörün bir bileşkesinin her elemanı $((s \otimes r) \otimes q) \otimes p$ biçimindedir. Beşgenin her iki yolu da onu $s \otimes (r \otimes (q \otimes p))$'ye gönderir. Üçgen için $(q \otimes g) \otimes p \in (Q \circ H_{\mathcal{B}}) \circ P$ alın. $\rho$ dönüşümü $g q \otimes p$ verir. $\alpha$ ve ardından $\lambda$ dönüşümü $q \otimes p g$ verir. @eq:cody-profunctor-rule gereğince ikisi eşittir.
:::

## Profunktör olarak funktörler

Kümeler arasındaki bir dönüşüm nasıl özel bir bağıntı ise, bir $F \colon \mathcal{A} \to \mathcal{B}$ funktörü de $\mathcal{A}$'dan $\mathcal{B}$'ye bir $F_*(b, a) = \mathcal{B}(b, F(a))$ profunktörü ve geriye giden bir $F^*(a, b) = \mathcal{B}(F(a), b)$ profunktörü verir.

$\mathcal{A}$'dan $\mathcal{B}$'ye bir $L$ profunktörüne, aşağıdaki bileşkeler birim morfizma olacak şekilde $\eta \colon H_{\mathcal{A}} \to R \circ L$ ve $\varepsilon \colon L \circ R \to H_{\mathcal{B}}$ morfizmaları varsa, $\mathcal{B}$'den $\mathcal{A}$'ya bir $R$ profunktörünün *sol eşleniği* denir:
$$ L \to L \circ (R \circ L) \to (L \circ R) \circ L \to L , \qquad R \to (R \circ L) \circ R \to R \circ (L \circ R) \to R $$ {#eq:cody-profunctor-triangles}
Birinci bileşke $\lambda \circ (\varepsilon \circ 1) \circ \alpha^{-1} \circ (1 \circ \eta) \circ \rho^{-1}$, ikincisi $\rho \circ (1 \circ \varepsilon) \circ \alpha \circ (\eta \circ 1) \circ \lambda^{-1}$'dir. @def:adj-unit-counit ile karşılaştırın.

::: proposition prop:cody-representable (Bir funktörün eşlenik çifti)
$F \colon \mathcal{A} \to \mathcal{B}$ küçük kategoriler arasında bir funktör olsun. O zaman $F_*$, $F^*$'ın sol eşleniğidir. Küçük bir kategoriye giden bir $G \colon \mathcal{B} \to \mathcal{C}$ funktörü için $G_* \circ F_* \cong (G \circ F)_*$ olur.
:::

::: proof
Ko-Yoneda lemması $(F^* \circ F_*)(a', a) = \int^b \mathcal{B}(F(a'), b) \times \mathcal{B}(b, F(a)) \cong \mathcal{B}(F(a'), F(a))$ verir. Burada $q \otimes p$, $p \circ q$'ya gider. $\eta$, $f \in \mathcal{A}(a', a)$'yı $F(f)$'ye, yani $F(f) \otimes 1$'e göndersin. $\varepsilon$, $p \in \mathcal{B}(b', F(a))$ ve $q \in \mathcal{B}(F(a), b)$ olmak üzere $p \otimes q$'yu $q \circ p \in \mathcal{B}(b', b)$'ye göndersin. Bu iyi tanımlıdır, çünkü $(q \circ F(f)) \circ p = q \circ (F(f) \circ p)$ olur.

$p \in F_*(b, a)$ olsun. Birinci bileşke onu sırasıyla $p \otimes 1_a$'ya, $p \otimes (1_{F(a)} \otimes 1_{F(a)})$'ya, $(p \otimes 1_{F(a)}) \otimes 1_{F(a)}$'ya, $p \otimes 1_{F(a)}$'ya ve $p$'ye gönderir. $q \in F^*(a, b)$ için ikinci bileşke $1_a \otimes q$, sonra $(1_{F(a)} \otimes 1_{F(a)}) \otimes q$, $1_{F(a)} \otimes (1_{F(a)} \otimes q)$, $1_{F(a)} \otimes q$ ve $q$ verir.

Son iddia için, $\mathcal{C}(c, G(-))$ funktörüne uygulanan @thm:cody-co-yoneda gereğince $\int^b \mathcal{C}(c, G(b)) \times \mathcal{B}(b, F(a)) \cong \mathcal{C}(c, G(F(a)))$ olur.
:::

Kümeler için $F_*$, $F$ dönüşümünün grafiğidir, $F^*$ ise tersten okunan grafiktir. Sağ eşleniği olan her profunktör $F_*$ biçiminde midir? Bu, idempotentlere bağlıdır (@sec:cody-karoubi).

::: check chk:cody-profunctors
1. Bir nesnesi ve bir morfizması olan $\mathsf{1}$ kategorisinden $\mathcal{C}$'ye bir profunktör nedir? $\mathcal{C}$'den $\mathsf{1}$'e bir profunktör nedir ve ikisinin $\mathsf{1}$'den $\mathsf{1}$'e bileşkesi nedir?
2. $G$ ve $H$ grup olsun. $\mathsf{B}G$'den $\mathsf{B}H$'ye bir profunktör nedir?
3. @ex:cody-relations içinde $B$'ye bir $u \to v$ morfizması ekleyin. Bu morfizmanın $Q(x, u)$'nun elemanını $Q(x, v)$'ninkine, $P(v, 1)$'in elemanını da $P(u, 1)$'inkine gönderdiğini varsayın. $(Q \circ P)(x, 1)$'in büyüklüğü şimdi nedir?
:::
