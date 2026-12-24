---
title: "Ayrık ve esas spektrum"
source: content/N12-spectral-theory/08-essential-spectrum/02-essp-parts.md
source_hash: "89fa7ad0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $A$, $\mathcal{H}$'de, izdüşüm değerli ölçüsü $E$ olan öz-eşlenik bir operatördür ve $\lambda$ gerçektir.

::: definition def:essp-discrete (Ayrık spektrum)
$\sigma(A)$'nın, sonlu katlı özdeğer olan yalıtılmış noktalarının $\sigma_d(A)$ kümesine **ayrık spektrum** (discrete spectrum) denir.
:::

::: definition def:essp-essential (Esas spektrum)
$\sigma_{ess}(A) = \sigma(A) \setminus \sigma_d(A)$ kümesine $A$'nın **esas spektrum**u (essential spectrum) denir.
:::

Demek ki $\lambda$, spektrumun başka noktalarının bir limitiyse ya da sonsuz katlı yalıtılmış bir özdeğerse $\lambda \in \sigma_{ess}(A)$'dır. Hangi durumun geçerli olduğunu spektral izdüşümler belirler.

::: proposition prop:essp-characterization (Esas spektrum ve spektral izdüşümler)
1. $\lambda \in \sigma_d(A)$, ancak ve ancak $\lambda \in \sigma(A)$ ise ve bir $\varepsilon > 0$ için $E((\lambda - \varepsilon, \lambda + \varepsilon))$ sonlu ranklı ise geçerlidir.
2. $\lambda \in \sigma_{ess}(A)$, ancak ve ancak her $\varepsilon > 0$ için $E((\lambda - \varepsilon, \lambda + \varepsilon))$ sonsuz ranklı ise geçerlidir.
3. $\sigma_{ess}(A)$ kapalıdır ve $\sigma_d(A)$'nın her yığılma noktası $\sigma_{ess}(A)$'da yatar.
:::

İspat @exr:essp-characterization alıştırmasıdır. @prop:spub-spectrum-support önermesinin, $\lambda \notin \sigma(A)$ olmasının ancak ve ancak bir $\varepsilon > 0$ için $E((\lambda - \varepsilon, \lambda + \varepsilon)) = 0$ ise doğru olduğunu söyleyen 1. maddesini ve $E(\{\lambda\})$'nın $\ker(A - \lambda)$ üzerine izdüşüm olduğunu söyleyen 2. maddesini kullanır. Bu önermenin 2. maddesi, $\dim \mathcal{H} < \infty$ olduğunda $\sigma_{ess}(A) = \emptyset$ olduğunu ve üniter olarak denk operatörlerin esas spektrumlarının aynı olduğunu gösterir.

::: example ex:essp-parts (Üç spektrum)
*Köşegen operatörler.* $\ell^2$'nin bir $(e_n)$ ortonormal tabanı ve sınırlı bir gerçek $(\lambda_n)$ dizisi için $A e_n = \lambda_n e_n$ olsun. O zaman $E(\Omega)$, $\lambda_n \in \Omega$ olan $e_n$'lerin gergisi üzerine izdüşümdür (@ex:spub-diagonal). $\lambda_n = 1/n$ için $0$ çevresindeki her aralık sonsuz sayıda $\lambda_n$ içerir ve $\varepsilon < \frac1n - \frac{1}{n + 1}$ ile $(\frac1n - \varepsilon, \frac1n + \varepsilon)$ aralığı yalnızca $\lambda_n$'yi içerir. Demek ki $0$ bir özdeğer olmadığı hâlde $\sigma_d(A) = \{ 1/n : n \ge 1 \}$ ve $\sigma_{ess}(A) = \{0\}$'dır.

*Laplasyen.* $\sigma(H_0) = [0, \infty)$'un yalıtılmış noktası yoktur, dolayısıyla $\sigma_{ess}(H_0) = [0, \infty)$ ve $\sigma_d(H_0) = \emptyset$'dir.

*Salınıcı.* $-\frac{d^2}{dx^2} + x^2$'nin basit $2n + 1$ özdeğerleri vardır, bunların dışında spektrumu yoktur (@ex:sadj-oscillator). Bunlar yalıtılmıştır, dolayısıyla $\sigma_d$ spektrumun tümüdür ve $\sigma_{ess} = \emptyset$'dir.
:::

@fig:essp-parts bütün durumların görüldüğü bir spektrumu gösterir. Spektrumun bir aralığının içindeki bir özdeğer, basit olsa bile, $\sigma_{ess}$'dedir.

::: figure fig:essp-parts {fig=n12-essp-parts width=0.95}
$A = A_1 \oplus A_2 \oplus A_3$'ün gerçek eksen üzerindeki spektrumu. $A_1$, özdeğerleri $-3$, $-2$ ve $n \ge 2$ için $-\frac1n$ olan köşegen operatördür; $L^2(1, 2)$ üzerinde $A_2 = M_x$'tir; $A_3$, $\ell^2$ üzerindeki birim dönüşümün $3 I$ katıdır. Noktalar $\sigma_d(A)$'yı, yani $-3$, $-2$ ve $-\frac1n$ noktalarını gösterir. Kalın işaretler $\sigma_{ess}(A) = \{0\} \cup [1, 2] \cup \{3\}$'ü gösterir: bir yığılma noktası, bir aralık ve sonsuz katlı bir özdeğer.
:::

::: check chk:essp-parts
1. $-2$ özdeğerinin katlılığı $5$ olduğunda $A_1$'in $\sigma_d$ ve $\sigma_{ess}$ kümelerini bulun.
2. $A$'nın rezolventi kompakt olsun ve $\dim \mathcal{H} = \infty$ olsun. $\sigma_{ess}(A) = \emptyset$ olduğunu göstermek için @thm:spub-compact-resolvent teoremini kullanın.
:::
