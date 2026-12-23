---
title: "Tamlama düzdür"
source: content/A7-commutative-algebra/12-flatness/07-flt-completion.md
source_hash: "2d80440f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\hat{A}$, bir $A$ halkasının $I$-adik tamlaması olsun (@def:acmp-completion). Bir Noether halkası üzerindeki sonlu üreteçli bir $M$ modülü için Bölüm 8 iki olgu ispatladı. Tamlama, sonlu üreteçli modüllerin kısa tam dizilerini tam bırakır (@thm:acmp-exact) ve $\alpha_M : \hat{A} \otimes_A M \to \hat{M}$ bir izomorfizmadır (@prop:acmp-tensor). Bu olguların hiçbiri bütün modüllere genişlemez. Örneğin $A = \mathbb{Z}$ ve $I = (p)$ alın. O zaman $\hat{A} \otimes \mathbb{Q} = \mathbb{Z}_p \otimes \mathbb{Q} \ne 0$'dır, oysa $p^n\mathbb{Q} = \mathbb{Q}$ olduğundan $\hat{\mathbb{Q}} = 0$'dır. Yine de $\hat{A} \otimes_A -$ bütün modüller üzerinde tamdır, çünkü düzlüğün yalnızca idealler üzerinde test edilmesi gerekir.

::: proposition prop:flt-completion (Tamlama düzdür)
$A$ bir Noether halkası, $I$ bir ideal ve $\hat{A}$, $A$'nın $I$-adik tamlaması olsun.

1. $\hat{A}$, $A$ üzerinde düzdür.
2. $\hat{A}$, $A$ üzerinde ancak ve ancak $I$, $A$'nın Jacobson radikalinin, yani her maksimal idealin içinde ise sadık düzdür.
:::

::: proof
1. $J$, $A$'nın bir ideali olsun. $A$ bir Noether halkası olduğundan $J$ sonlu üreteçlidir. @thm:acmp-exact teoreminin 2. maddesi gereğince, $0 \to J \to A \to A/J \to 0$ için, $\hat{J} \to \hat{A}$ dönüşümü birebirdir. Şu kare
$$ \begin{array}{ccc} \hat{A} \otimes_A J & \longrightarrow & \hat{A} \otimes_A A \\ \downarrow & & \downarrow \\ \hat{J} & \longrightarrow & \hat{A} \end{array} $$ {#eq:flt-completion-square}
değişmelidir ve $\alpha_J$ ile $\alpha_A$ düşey dönüşümleri @prop:acmp-tensor gereğince izomorfizmadır. Demek ki $\hat{A} \otimes_A J \to \hat{A}$ birebirdir ve @thm:flt-ideal-criterion gereğince $\hat{A}$ düzdür.
2. $\mathfrak{m}$ bir maksimal ideal olsun. A6'nın @thm:tnsm-quotient teoremi ve @prop:acmp-tensor gereğince $\hat{A}/\mathfrak{m}\hat{A}$, $A/\mathfrak{m}$'nin $I$-adik tamlamasıdır. $I \subseteq \mathfrak{m}$ ise $n \ge 1$ için $I^n(A/\mathfrak{m}) = 0$'dır ve tamlama $A/\mathfrak{m} \neq 0$'dır. $I \not\subseteq \mathfrak{m}$ ise $I(A/\mathfrak{m}) = A/\mathfrak{m}$'dir ve tamlama $0$'dır. Demek ki $\mathfrak{m}\hat{A} \ne \hat{A}$, bütün $\mathfrak{m}$'ler için ancak ve ancak $I$ bunların hepsinin içinde ise geçerlidir. @thm:flt-faithful teoremini uygulayın.
:::

::: lean prop:flt-completion
:::

$A = \mathbb{Z}$ ve $I = (p)$ için iki madde şöyle görünür. $p$-adik tam sayıların $\mathbb{Z}_p$ halkası $\mathbb{Z}$ üzerinde düzdür; bu, burulmasının olmamasından da çıkar. Her $\ell \neq p$ asalı için $\ell\mathbb{Z}_p = \mathbb{Z}_p$ olduğundan sadık düz değildir. $\mathbb{Z}_{(p)} \to \mathbb{Z}_p$ homomorfizması sadık düzdür. Demek ki $\mathbb{Z}_{(p)}$ üzerindeki, $\mathbb{Z}_p$ içinde bir çözümü olan bir doğrusal sistemin, @eq:flt-contract eşitliğinden sonraki açıklama gereğince, $\mathbb{Z}_{(p)}$ içinde de bir çözümü vardır. Doğrusal olmayan denklemler farklı davranır: $x^2 = 2$'nin, Hensel lemması gereğince $\mathbb{Z}_7$ içinde bir çözümü vardır, $\mathbb{Z}_{(7)}$ içinde ise yoktur. Aynı biçimde, $(x)$-adik tamlama için $k[x] \to k[[x]]$ düzdür ve $k[x]_{(x)} \to k[[x]]$ sadık düzdür.

$(A, \mathfrak{m})$ bir yerel Noether halkası ve $\hat{A}$ onun $\mathfrak{m}$-adik tamlaması olsun. Bu, maksimal ideali $\mathfrak{m}\hat{A}$ olan bir yerel Noether halkasıdır (@thm:acmp-noetherian, @prop:acmp-local). Demek ki $A \to \hat{A}$ düz bir yerel homomorfizmadır ve $\hat{A}/\mathfrak{m}\hat{A}$ lif halkası bir cisimdir. O hâlde @eq:flt-dimension, Bölüm 9'un Hilbert-Samuel fonksiyonlarıyla ispatladığı $\dim \hat{A} = \dim A$ eşitliğini verir (@cor:hsam-completion). @eq:flt-contract de her $J$ ideali için $J\hat{A} \cap A = J$'yi yeniden verir (@cor:acmp-embeds).

İspat, Artin-Rees lemmasına dayanan @thm:acmp-exact için ve @prop:acmp-tensor için bir Noether halkasına ihtiyaç duyar.

::: check chk:flt-completion
1. $A = \mathbb{Z}/6$ ve $I = (2)$ olsun. $\hat{A}$'yı bulun ve @prop:flt-completion önermesinin iki maddesini de kontrol edin.
2. $k[x, y] \to k[[x, y]]$ sadık düz müdür?
3. $\hat{\mathbb{Q}} = 0$ olması neden $\mathbb{Z}_p$'nin $\mathbb{Z}$ üzerinde düz olmasıyla çelişmez?
:::
