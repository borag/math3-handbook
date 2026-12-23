---
title: "Operatör neyi hatırlar"
source: content/N16-ergodic-theory/07-spectral-theory/02-kpm-koopman.md
source_hash: "4a3825ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sistemin $U f = f \circ T$ operatörü $L^2(\mu)$'nün bir izometrisidir ve $T$ tersinirse üniterdir (@prop:mps-koopman). Sistemin hangi özelliklerini Hilbert uzayından ve operatörden bulabilirsiniz?

::: definition def:kpm-spectral-isomorphism (Spektral izomorfizma)
$(X, \mathcal{B}, \mu, T)$ ve $(Y, \mathcal{C}, \nu, S)$ sistemleri arasında bir **spektral izomorfizma** (spectral isomorphism), $W U_S = U_T W$ olan üniter bir $W : L^2(\nu) \to L^2(\mu)$ dönüşümüdür. Böyle bir dönüşüm varsa iki sisteme *spektral olarak izomorf* denir.
:::

Bu, aynı sistem olmaktan daha zayıftır. Ölçüsü $1$ olan, $TX' \subseteq X'$ ve $SY' \subseteq Y'$ koşullarını sağlayan ölçülebilir $X' \subseteq X$ ve $Y' \subseteq Y$ kümeleri ile iki yönde de ölçülebilir, birebir örten ve şu koşulu sağlayan bir $\varphi : X' \to Y'$ dönüşümü varsa iki sisteme *sıfır ölçülü kümeler farkıyla izomorf* deyin:
$$ \varphi_*\mu = \nu , \qquad \varphi(Tx) = S\varphi(x) \quad \text{şunlar için: } x \in X' . $$ {#eq:kpm-isomorphic}
Bölüm 9 bu bağıntıyı inceler. Bu bağıntı $Wg = g \circ \varphi$ ile bir spektral izomorfizma verir. Bu $W$ üniterdir, çünkü $\varphi_*\mu = \nu$ ve $f = (f \circ \varphi^{-1}) \circ \varphi$'dir; ayrıca $W U_S g = g \circ S \circ \varphi = g \circ \varphi \circ T = U_T W g$'dir.

$\alpha$ kadar ve $-\alpha$ kadar dönmeler $\varphi(x) = -x$ ile izomorftur. İkiye katlama dönüşümü ile ağırlıkları $(\frac12, \frac12)$ olan tek yönlü Bernoulli kaydırması ikili basamaklar yoluyla izomorftur (@prop:mps-digits).

::: proposition prop:kpm-spectral-properties (Spektral özellikler)
Tersinir olsun ya da olmasın, standart olsun ya da olmasın, iki sistem spektral olarak izomorf olsun. Bunlardan biri ergodik, zayıf karıştırıcı ya da karıştırıcı ise öteki de öyledir. Özdeğerleri aynıdır ve özfonksiyonların uzaylarının boyutları aynıdır.
:::

::: proof
$W$, @def:kpm-spectral-isomorphism tanımındaki gibi olsun. $U_S g = \lambda g$ ise $U_T W g = W U_S g = \lambda W g$ olur ve aynısı $W^{-1}$ için de geçerlidir. Demek ki $W$, $S$'nin $\lambda$ özdeğerli özfonksiyonlarını $T$'ninkilerin üzerine götürür. Bu, son iddiadır.

@thm:mps-ergodic-forms gereğince bir sistem, ancak ve ancak $L^2$ içindeki değişmez fonksiyonlarının uzayının boyutu $1$ ise ergodiktir. @thm:wmx-eigenfunctions gereğince bir sistem, ancak ve ancak özfonksiyonları yalnızca sabitler ise, yani ergodikse ve $1$'den başka özdeğeri yoksa zayıf karıştırıcıdır.

$S$ karıştırıcı olsun. O zaman iki sistem de ergodiktir, dolayısıyla $W$ sabitleri sabitlere, onların ortogonal tümleyenini de $L^2(\mu)$ içindeki sabitlerinkine götürür. @prop:wmx-dense-family gereğince bir sistem, ancak ve ancak bu tümleyendeki bütün $f, h$ için $\langle U^n f, h \rangle \to 0$ ise karıştırıcıdır. $W$ dönüşümü bu koşulu korur.
:::

Spektral izomorfizmalardan geçen bir özelliğe spektral özellik denir. İrrasyonel bir dönmenin $e^{2\pi i\alpha}$ özdeğeri vardır, kedi dönüşümünün ise yalnızca $1$ özdeğeri vardır; demek ki bunlar spektral olarak izomorf değildir. İkiye katlama dönüşümü de kedi dönüşümüne spektral olarak izomorf değildir: $U$ yalnızca kedi dönüşümü için üniterdir.

::: pitfall pit:kpm-spectral
Bir spektral izomorfizma fonksiyonların bir dönüşümüdür ve noktaların bir dönüşümünden gelmeyebilir. $U_T$ operatörü $U_T(fg) = U_T f \cdot U_T g$ eşitliğini sağlar, ama $W$ çarpımları korumayabilir. @sec:kpm-lebesgue kısmı, ağırlıkları $(\frac12, \frac12)$ ve $(\frac13, \frac13, \frac13)$ olan iki yönlü Bernoulli kaydırmalarının spektral olarak izomorf olduğunu gösterir. Bunlar sıfır ölçülü kümeler farkıyla izomorf değildir, çünkü entropileri farklıdır (Bölüm 8).
:::

$W$ sınırlı fonksiyonların çarpımlarını koruyorsa ve uzaylar standartsa, $W$ gerçekten bir izomorfizmadan gelir (@exr:kpm-multiplicative).

::: check chk:kpm-koopman
1. $\frac14$ kadar ve $\frac34$ kadar dönmeler neden izomorftur?
2. Çemberin $\frac14$ kadar dönmesi, $\{0, 1, 2, 3\}$ üzerinde eşit ağırlıklı $x \mapsto x + 1$ devirli sistemine spektral olarak izomorf mudur?
3. $U_T$'nin üniter olması bir spektral özellik midir? $T$'nin tersinir olması bir spektral özellik midir?
:::
