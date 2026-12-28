---
title: "İndüklenmiş homomorfizmalar"
source: content/G5-algebraic-topology/02-fundamental-group/04-fgrp-functor.md
source_hash: "d46d7d92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir dönüşüm ilmekleri ilmeklere, yol homotopilerini yol homotopilerine götürür. Bu yüzden temel grupların bir homomorfizmasını indükler. Bu kısım bu homomorfizmaların kurallarını ispatlar. Bu kurallarla, homotopi denk uzayların grupları izomorftur ve bir çarpımın grubu, grupların çarpımıdır. Bu kısımda $f$ ve $g$ dönüşümler, $\gamma$ ve $\delta$ ilmeklerdir.

## Bir dönüşümün homomorfizması

::: definition def:fgrp-induced (İndüklenmiş homomorfizma)
$f \colon X \to Y$ bir dönüşüm ve $x_0 \in X$ olsun. $f_*[\gamma] = [f \circ \gamma]$ ile verilen $f_* \colon \pi_1(X, x_0) \to \pi_1(Y, f(x_0))$ dönüşümüne **indüklenmiş homomorfizma** (induced homomorphism) denir.
:::

::: lean def:fgrp-induced
:::

Kural iyi tanımlıdır: $H$, $\gamma$'dan $\gamma'$'ye bir yol homotopisi ise $f \circ H$, $f \circ \gamma$'dan $f \circ \gamma'$'ye bir yol homotopisidir. Bir homomorfizmadır, çünkü @eq:fgrp-product gereğince $f \circ (\gamma \cdot \delta) = (f \circ \gamma) \cdot (f \circ \delta)$ olur. $(g \circ f) \circ \gamma = g \circ (f \circ \gamma)$ ve $\mathrm{id} \circ \gamma = \gamma$ eşitliklerinden hemen iki kural çıkar:
$$ (g \circ f)_* = g_* \circ f_* , \qquad (\mathrm{id}_X)_* = \mathrm{id} . $$ {#eq:fgrp-functor}
F6'nın diliyle $\pi_1$, seçilmiş bir noktası olan uzaylardan ve seçilmiş noktayı koruyan dönüşümlerden gruplara giden bir funktördür. Bir $f$ homeomorfizmasının bir $g$ tersi vardır ve @eq:fgrp-functor, $g_* f_* = \mathrm{id}$ ve $f_* g_* = \mathrm{id}$ verir. Demek ki homeomorf uzayların temel grupları izomorftur.

Kurallar şimdiden bazı dönüşümlerin var olmadığını gösterir. $A \subseteq X$ ve $i \colon A \to X$ içerme dönüşümü olsun, $r \colon X \to A$ da bir retraksiyon olsun (@def:htpy-retraction). O zaman $r \circ i = \mathrm{id}_A$ olur, bu yüzden her $a_0 \in A$ için $\pi_1(A, a_0)$ üzerinde $r_* i_* = \mathrm{id}$ olur. Böylece $i_*$ birebirdir ve $r_*$ örtendir. Kısım 2.6 bunu disk ve sınır çemberi için kullanır. Simitte $A = S^1 \times \{ (1, 0) \}$ çemberi, $(z, z') \mapsto (z, (1, 0))$ izdüşümüyle bir retrakttır. Bu yüzden meridyenin içerme dönüşümü birebir bir homomorfizma indükler. Kısım 2.5 bunu doğrular: bu homomorfizma, $\mathbb{Z}$'den $\mathbb{Z}^2$'ye giden $m \mapsto (m, 0)$'dır.

## Homotop dönüşümler

$F$, $f$'den $g \colon X \to Y$'ye bir homotopi ve $x_0 \in X$ olsun. $h(t) = F(x_0, t)$ yolu taban noktasının izlediği yoldur ve $f(x_0)$'dan $g(x_0)$'a gider. $f_*$ ve $g_*$ homomorfizmaları iki farklı noktadaki gruplara gider ve izlenen yol bunları karşılaştırır.

::: theorem thm:fgrp-homotopy-invariance (Homotopi değişmezliği) {lean="none: Mathlib has the equivalence of fundamental groupoids of a homotopy equivalence, but not the isomorphism of the fundamental groups"}
1. $F$, $f$'den $g \colon X \to Y$'ye bir homotopi ve $h(t) = F(x_0, t)$ olsun. O zaman $\pi_1(X, x_0)$'dan $\pi_1(Y, g(x_0))$'a giden homomorfizmalar olarak $g_* = \beta_h \circ f_*$ olur.
2. $f \colon X \to Y$ bir homotopi denkliği ise her $x_0 \in X$ için $f_* \colon \pi_1(X, x_0) \to \pi_1(Y, f(x_0))$ bir izomorfizmadır.
:::

::: proof
1. $\gamma$, $x_0$'da bir ilmek olsun ve $G(s, t) = F(\gamma(s), t)$ alın; bu bir $I \times I \to Y$ dönüşümüdür. Karenin alt kenarını $f \circ \gamma$'ya, üst kenarını $g \circ \gamma$'ya ve iki dikey kenarını $h$'ye gönderir. Dışbükey karede, alt kenar boyunca ve sağ kenardan yukarı giden yol ile sol kenardan yukarı ve üst kenar boyunca giden yolun uçları aynıdır: $(0, 0)$ ve $(1, 1)$. Bu yüzden @def:fgrp-path-homotopy tanımından sonraki açıklama gereğince yol homotopturlar. $G$ ile bileşke alınca $(f \circ \gamma) \cdot h \simeq_p h \cdot (g \circ \gamma)$ elde edilir. Soldan $\bar{h}$ ile çarpın ve @prop:fgrp-path-laws kullanın: $g \circ \gamma \simeq_p \bar{h} \cdot (f \circ \gamma) \cdot h$. Bu, $g_*[\gamma] = \beta_h f_*[\gamma]$ demektir.
2. $g \colon Y \to X$, $g f \simeq \mathrm{id}_X$ ve $f g \simeq \mathrm{id}_Y$ koşullarını sağlasın. $x_1 = g f(x_0)$ olsun. 1. madde ve @eq:fgrp-functor gereğince bir $h$ yolu için $g_* f_* = (g f)_* = \beta_h$ olur; bu, @thm:fgrp-basepoint gereğince bir izomorfizmadır. Burada $f_*$, $x_0$'dan başlar ve $g_*$, $\pi_1(Y, f(x_0))$'dan $\pi_1(X, x_1)$'e gider. Demek ki $g_*$ örtendir. Aynı biçimde, $f_*$ şimdi $x_1$ noktasında olmak üzere $f_* g_* = (f g)_*$ bir izomorfizmadır, dolayısıyla $g_*$ birebirdir. Böylece $g_*$ bir izomorfizmadır ve $f_* = g_*^{-1} \beta_h$ de öyledir.
:::

2\. maddede taban noktalarına dikkat etmek gerekir. $g$ dönüşümü $f(x_0)$'ı $x_0$'a geri göndermek zorunda değildir. Bu yüzden $g_*$ ile $f_*$'ın tersi farklı noktalarda yaşar ve $\beta_h$ onları birbirine bağlar.

::: corollary cor:fgrp-contractible (Büzülebilir uzaylar)
Büzülebilir bir uzay basit bağlantılıdır.
:::

::: proof
$X$ büzülebilir olsun. @def:htpy-contractible gereğince $g f \simeq \mathrm{id}_X$ olan $f \colon X \to \{ * \}$ ve $g \colon \{ * \} \to X$ dönüşümleri vardır. $H$, $\mathrm{id}_X$'ten $g f$'ye bir homotopi olsun. Her $x$ için $t \mapsto H(x, t)$ yolu $x$'i $g(*)$ noktasına bağlar, dolayısıyla $X$ yol bağlantılıdır. @thm:fgrp-homotopy-invariance teoreminin 2. maddesi gereğince $\pi_1(X, x_0)$ bir noktanın grubuna izomorftur ve bu grup aşikârdır.
:::

::: lean cor:fgrp-contractible
:::

Demek ki Bölüm 1'deki her değişmezin artık bir grubu vardır. @prop:htpy-punctured-space gereğince $\pi_1(\mathbb{R}^n \setminus \{ 0 \}) \cong \pi_1(S^{n-1})$ olur. @ex:htpy-mobius gereğince Möbius şeridinin grubu çemberin grubudur ve @ex:htpy-letters gereğince her büyük harfin grubu bir noktanın, çemberin ya da sekiz şeklinin grubudur.

## Çarpımlar

$\mathrm{pr}_X \colon X \times Y \to X$ ve $\mathrm{pr}_Y \colon X \times Y \to Y$ iki izdüşüm olsun.

::: proposition prop:fgrp-product (Bir çarpımın temel grubu) {lean="none: Mathlib has the product of fundamental groupoids, but not the isomorphism of the fundamental groups"}
$x_0 \in X$ ve $y_0 \in Y$ olsun. Şu dönüşüm
$$ \pi_1(X \times Y, (x_0, y_0)) \to \pi_1(X, x_0) \times \pi_1(Y, y_0) , \qquad [\gamma] \mapsto ((\mathrm{pr}_X)_* [\gamma], (\mathrm{pr}_Y)_* [\gamma]) $$
bir izomorfizmadır.
:::

::: proof
İki bileşeni de homomorfizma olduğundan bu bir homomorfizmadır. @thm:spq-product-universal gereğince $X \times Y$'ye giden bir dönüşüm, her çarpana bir tane olmak üzere bir dönüşüm çiftidir. Bu yüzden $(x_0, y_0)$'daki bir $\gamma$ ilmeği, $x_0$'da ve $y_0$'da ilmeklerden oluşan bir $(\alpha, \beta)$ çiftidir ve $X \times Y$'deki bir yol homotopisi, bir yol homotopileri çiftidir. $(\alpha, \beta)$ ilmeği $([\alpha], [\beta])$'ya gider, dolayısıyla dönüşüm örtendir. $H$ ile $\alpha \simeq_p c_{x_0}$ ve $G$ ile $\beta \simeq_p c_{y_0}$ ise $(H, G)$, $(\alpha, \beta)$'dan sabit ilmeğe bir yol homotopisidir. Demek ki çekirdek aşikârdır.
:::

Önerme, $T^2 \cong S^1 \times S^1$ simidini çembere indirger; Kısım 2.5 çemberi ele alır.

::: check chk:fgrp-functor
1. $f \colon X \to Y$ sabit bir dönüşüm olsun. $f_*$ nedir?
2. $i \colon S^1 \to \mathbb{R}^2$ içerme dönüşümü olsun. $i_*$ nedir? Bundan $\pi_1(S^1)$'in aşikâr olduğu sonucunu çıkarabilir misiniz?
3. $F(z, t) = e^{2\pi i t} z$, $S^1 \subseteq \mathbb{C}$ üzerinde $\mathrm{id}$'den $\mathrm{id}$'ye bir homotopi olsun. $1$ taban noktasının izlediği $h$ yolu nedir ve @thm:fgrp-homotopy-invariance teoreminin 1. maddesi burada ne söyler?
:::
