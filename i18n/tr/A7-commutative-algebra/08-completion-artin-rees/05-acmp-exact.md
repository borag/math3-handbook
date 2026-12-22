---
title: "Tamlamanın tam dizileri koruması"
source: content/A7-commutative-algebra/08-completion-artin-rees/05-acmp-exact.md
source_hash: "5c7a0c27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$-doğrusal bir $f : M \to L$ dönüşümü $I^nM$'yi $I^nL$'nin içine gönderir. Demek ki $M/I^nM \to L/I^nL$ dönüşümlerini ve tamlamalar arasında bir $\hat f : \hat{M} \to \hat{L}$ dönüşümünü indükler. Tamlama tam dizileri korur mu? Örten dönüşümlerin bir limiti örten olmayabilir, dolayısıyla önce ters limitlere bakarız.

::: lemma lem:acmp-limit (Kulelerin tam dizileri)
Her $n \ge 0$ için $0 \to P_n \to Q_n \to R_n \to 0$, değişmeli grupların bir tam dizisi olsun. Üç aile, dönüşümleri dizilerin dönüşümleriyle değişmeli olan ters sistemler olsun. Her $P_{n+1} \to P_n$ dönüşümü örten ise
$$ 0 \to \varprojlim P_n \to \varprojlim Q_n \to \varprojlim R_n \to 0 $$
dizisi tamdır.
:::

::: proof
$P_n \subseteq Q_n$ alabiliriz. $\varprojlim Q_n \to \varprojlim R_n$'nin çekirdeği, her $n$ için $q_n \in P_n$ olan $(q_n)$ dizilerinden oluşur, dolayısıyla $\varprojlim P_n$'dir. Örtenlik için $(r_n) \in \varprojlim R_n$ olsun. $r_n$'nin üstünde bulunan $q_n \in Q_n$ elemanlarını adım adım kurarız. $r_0$'ın üstünde herhangi bir $q_0$ alın. $q_n$ verildiğinde, $r_{n+1}$'in üstünde herhangi bir $q' \in Q_{n+1}$ seçin. Bunun $Q_n$ içindeki görüntüsü $r_n$'nin üstünde bulunur, dolayısıyla $q_n$'den bir $p \in P_n$ elemanı kadar farklıdır. $p$'yi bir $p' \in P_{n+1}$'e kaldırın ve $q'$'yü $p'$ ile düzeltin. Yeni $q_{n+1}$ elemanı $r_{n+1}$'in üstünde bulunur ve $q_n$'ye gider.
:::

::: lean lem:acmp-limit
:::

::: theorem thm:acmp-exact (Tamlama tam dizileri korur)
$I$, bir $A$ halkasının bir ideali ve $0 \to N \to M \to L \to 0$, $A$-modüllerinin bir tam dizisi olsun.

1. $\hat{M} \to \hat{L}$ dönüşümü örtendir.
2. $A$ Noether halkası ve $M$ sonlu üreteçli ise $0 \to \hat{N} \to \hat{M} \to \hat{L} \to 0$ dizisi tamdır.
:::

::: proof
$N \subseteq M$ ve $L = M/N$ alabiliriz. O zaman $I^nL = (I^nM + N)/N$ olur ve $M/I^nM \to L/I^nL$ örten dönüşümünün çekirdeği $(I^nM + N)/I^nM \cong N/(N \cap I^nM)$'dir. Demek ki her $n$ için
$$ 0 \to N/(N \cap I^nM) \to M/I^nM \to L/I^nL \to 0 $$ {#eq:acmp-level-n}
dizisi tamdır. $N/(N \cap I^{n+1}M) \to N/(N \cap I^nM)$ dönüşümleri örtendir, dolayısıyla @lem:acmp-limit uygulanır. Son dönüşümü $\hat{M} \to \hat{L}$'dir; bu, 1. maddeyi ispatlar. Bu dönüşümün çekirdeği $\varprojlim N/(N \cap I^nM)$'dir.

2\. madde için, @thm:acmp-artin-rees gereğince $N$'nin $(N \cap I^nM)$ filtrasyonu kararlıdır. @prop:acmp-same-topology gereğince $(I^nN)$'den sınırlı bir kaymayla farklıdır, dolayısıyla @lem:acmp-compare gereğince $\hat{N} \to \varprojlim N/(N \cap I^nM)$ doğal dönüşümü bir izomorfizmadır.
:::

::: lean thm:acmp-exact
:::

Bir Noether halkası üzerindeki sonlu üreteçli modüllerin bir $N \to M \to L$ tam dizisi de tam kalır. Onu, $N$'nin $M$ içindeki görüntüsünde ve $M$'nin $L$ içindeki görüntüsünde kısa tam dizilere bölün.

2\. madde sonlu üreteçliliğe ihtiyaç duyar. $\mathbb{Z} \subset \mathbb{Q}$ ve $I = (p)$ için $\mathbb{Z}$'nin tamlaması $\mathbb{Z}_p$'dir, ama $p^n\mathbb{Q} = \mathbb{Q}$, $\mathbb{Q}$ için $0$ tamlamasını verir. Demek ki tamlamalar arasındaki $\mathbb{Z}_p \to 0$ dönüşümü birebir değildir.

## Bir tensör çarpımı olarak tamlama

$\hat{M}$ modülü $\hat{A}$ üzerinde bir modüldür. $\iota : M \to \hat{M}$ doğal dönüşüm olmak üzere $(a, m) \mapsto a \cdot \iota(m)$ bilineer dönüşümü, doğal bir $\hat{A}$-doğrusal dönüşüm verir:
$$ \alpha_M : \hat{A} \otimes_A M \to \hat{M} . $$ {#eq:acmp-tensor-map}

::: proposition prop:acmp-tensor (Bir tensör çarpımı olarak tamlama)
$I$, bir $A$ halkasının bir ideali ve $M$ sonlu üreteçli bir $A$-modülü olsun. O zaman $\alpha_M$ örtendir. $A$ Noether halkası ise $\alpha_M$ bir izomorfizmadır, dolayısıyla $\hat{M} \cong \hat{A} \otimes_A M$ olur.
:::

::: proof
@eq:acmp-tensor-map dönüşümünün iki tarafı da sonlu direkt toplamlarla değişmelidir ve $\alpha_A$, $\hat{A} \otimes_A A \cong \hat{A}$ izomorfizmasıdır. Demek ki $F = A^r$ için $\alpha_F$ bir izomorfizmadır. Çekirdeği $K$ olan bir $F \to M$ örten dönüşümü seçin ve düşey dönüşümleri $\alpha_K$, $\alpha_F$ ve $\alpha_M$ olan şu diyagramı ele alın:
$$ \begin{array}{ccccccc} \hat{A} \otimes K & \to & \hat{A} \otimes F & \to & \hat{A} \otimes M & \to & 0 \\ \downarrow & & \downarrow & & \downarrow & & \\ \hat{K} & \to & \hat{F} & \to & \hat{M} & \to & 0 \end{array} $$
$\alpha$ doğal olduğundan diyagram değişmelidir. $\hat{F} \to \hat{M}$ dönüşümü @thm:acmp-exact teoreminin 1. maddesi gereğince örtendir, $\alpha_F$ de örtendir. Demek ki $\alpha_M$ örtendir.

$A$ Noether halkası olsun. O zaman $K$ sonlu üreteçlidir, dolayısıyla ispatın birinci adımı gereğince $\alpha_K$ örtendir. Üst satır A6, @thm:tnsm-right-exact gereğince, alt satır @thm:acmp-exact gereğince tamdır. $z \in \hat{A} \otimes M$, $\alpha_M(z) = 0$ olan bir eleman olsun ve $z$'yi $w \in \hat{A} \otimes F$'ye kaldırın. O zaman $\alpha_F(w)$, $\hat{M}$ içinde $0$'a gider, dolayısıyla $\hat{K}$'nin bir elemanının görüntüsüdür. Bu eleman, bir $u \in \hat{A} \otimes K$ için $\alpha_K(u)$'dur. $u$'nun $\hat{A} \otimes F$ içindeki $w'$ görüntüsü için $\alpha_F(w') = \alpha_F(w)$, dolayısıyla $w' = w$ olur. O zaman $z$, $u$'nun bir tam dizinin iki dönüşümü altındaki görüntüsüdür ve $z = 0$ olur.
:::

::: lean prop:acmp-tensor
:::

::: example ex:acmp-quotient (Bir bölüm halkasını tamlamak)
$A$ Noether halkası ve $J$, $A$'nın bir ideali olsun. $M = A/J$ ile önerme, A6, @thm:tnsm-quotient gereğince $\widehat{A/J} \cong \hat{A} \otimes_A A/J \cong \hat{A}/J\hat{A}$ verir. $A = k[x, y]$, $I = (x, y)$ ve $J = (y^2 - x^2(1 + x))$, yani düğümü alın. @prop:acmp-power-series gereğince orijindeki tamlaması $k[[x, y]]/(y^2 - x^2(1 + x))$'tir. $k$ içinde $2 \neq 0$ olsun. @sec:acmp-hensel gereğince $k[[x]]$ halkası, $w^2 = 1 + x$ olan ve sabit terimi $1$ olan bir $w$ kuvvet serisi içerir. Demek ki $k[[x, y]]$ içinde
$$ y^2 - x^2(1 + x) = (y - xw)(y + xw) $$
eşitliği geçerlidir. Çarpanların hiçbiri idealin içinde değildir, çünkü her birinin mertebesi $1$'dir ve idealin sıfırdan farklı elemanlarının mertebesi en az $2$'dir. Düğüm tek bir eğridir ve $k[x, y]/J$ bir tamlık bölgesidir. Tamlaması bir tamlık bölgesi değildir, çünkü orijindeki iki kolu görür.
:::

$A$ Noether halkası ve $N \to M$, sonlu üreteçli modüllerin birebir bir dönüşümü olsun. @thm:acmp-exact ve @prop:acmp-tensor gereğince $\hat{A} \otimes_A N \to \hat{A} \otimes_A M$ dönüşümü birebirdir. Bölüm 12 bunu bütün modüllere genişletir: $\hat{A}$, A6, @def:injf-flat anlamında düz bir $A$-modülüdür.

::: check chk:acmp-exact
1. $\mathbb{Z}/12$'nin $I = (2)$'deki tamlamasını bulun ve $\mathbb{Z}_2 \otimes \mathbb{Z}/12$ ile kontrol edin.
2. $0 \to \mathbb{Z} \xrightarrow{\ 5\ } \mathbb{Z} \to \mathbb{Z}/5 \to 0$ dizisini $(5)$'te ve $(3)$'te tamlayın.
3. @thm:acmp-exact teoreminin 2. maddesinin ispatı, $A$'nın Noether halkası olduğunu nerede kullanır?
:::
