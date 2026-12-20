---
title: Alıştırmalar
source: content/T4-elliptic-curves/04-mordell/exercises.md
source_hash: "458c7c2a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mord-two-heights {level=1}
$-\tfrac32$ ve $\tfrac{129}{100}$ için $H$ ve $h$ değerlerini hesaplayın.
:::

::: exercise exr:mord-count-three {level=1}
$H(x) \leq 3$ olan $x$ rasyonel sayılarını listeleyin. Kaç tane vardır ve bu sayı @prop:mord-finite-height ispatındaki sınırla nasıl karşılaştırılır?
:::

::: exercise exr:mord-rank-x3-plus-1 {level=1}
Euler, $y^2 = x^3 + 1$ için @prop:glaw-e1-z6 içindeki altı noktanın $E(\mathbb{Q})$ grubunun tamamı olduğunu gösterdi. Rankı ve burulma alt grubunu bulun ve $[E(\mathbb{Q}) : 2E(\mathbb{Q})] = 2^r\,|E(\mathbb{Q})[2]|$ eşitliğini kontrol edin.
:::

::: exercise exr:mord-model-heights {level=1}
$X = 4x$, $Y = 8y + 4$ dönüşümü $y^2 + y = x^3 - x$ denklemini $Y^2 = X^3 - 16X + 16$ denklemine götürür. $5P = (\tfrac14, -\tfrac58)$ ve $7P = (-\tfrac59, \tfrac{8}{27})$ için $H(x)$ ve $H(X)$ değerlerini hesaplayın. Sonra her rasyonel $x$ için $H(x)/4 \leq H(4x) \leq 4H(x)$ eşitsizliğini ispatlayın.
:::

::: exercise exr:mord-torsion-height-zero {level=1}
$y^2 = x^3 + 1$ eğrisinde $P = (2, 3)$ olsun. $n = 0, 1, 2, 3$ için $h(2^nP)/4^n$ değerlerini hesaplayın ve limiti @prop:mord-canonical-quadratic ile açıklayın.
:::

::: exercise exr:mord-lean-doubling {level=1 lean=true}
$y^2 = x^3 - 2$ üzerinde $P = (3, 5)$ noktasındaki teğetin eğimi $3x^2/(2y)$ ifadesidir. Lean'de, $\mathbb{Q}$ üzerinde `norm_num` ile bu eğimin $\tfrac{27}{10}$ olduğunu, $(\tfrac{27}{10})^2 - 2 \cdot 3 = \tfrac{129}{100}$ olduğunu ve $(\tfrac{129}{100}, -\tfrac{383}{1000})$ noktasının eğri üzerinde bulunduğunu ispatlayın.
:::

::: exercise exr:mord-alpha-x3-minus-x {level=2}
$y^2 = x^3 - x$ üzerinde $\alpha$'nın görüntüsünü bulun. @prop:mord-alpha-image içindeki adaylardan hangileri ortaya çıkar?
:::

::: exercise exr:mord-double-three-five {level=2}
$y^2 = x^3 - 2$ üzerinde $P = (3, 5)$ olsun. @ex:mord-double-three-five içindeki $\Phi$ ve $\Psi$ ile $h(2P) - 4h(P)$ ve $h(4P) - 4h(2P)$ değerlerini hesaplayın ve bunları $\kappa'' = \log 17$ ile karşılaştırın.
:::

::: exercise exr:mord-x3-plus-1-mod-2 {level=2}
$y^2 = x^3 + 1$ için $E(\mathbb{Q})/2E(\mathbb{Q})$ grubunu Euler teoremini kullanmadan, 2-izojeni ile hesaplayın. (a) $(-1, 0)$ noktasını $(0, 0)$ noktasına taşıyın ve $a$, $b$ ile $\bar{E}$ eğrisini bulun. (b) $\alpha(\Gamma) = \{1, 3\}$ olduğunu gösterin. (c) $\bar{\alpha}(\bar{\Gamma}) = \{1, -3\}$ olduğunu gösterin. $-1$ sınıfı için @eq:mord-quartic denklemini 3 modülünde indirgeyin. (d) $[\Gamma : 2\Gamma]$ ve $r$ değerlerini bulun.
:::

::: exercise exr:mord-x3-minus-x-rank {level=2}
@prop:mord-index-formula ile $y^2 = x^3 - x$ eğrisinin rankının 0 olduğunu gösterin ve $[\Gamma : 2\Gamma]$ değerini bulun.
:::

::: exercise exr:mord-x3-plus-x-rank {level=2}
$y^2 = x^3 + x$ eğrisinin rankının 0 olduğunu gösterin. Burada $\alpha$'nın görüntüsü küçüktür, $\bar{\alpha}$'nınki ise olabildiğince büyüktür.
:::

::: exercise exr:mord-canonical-37a {level=2 compute=true}
$y^2 + y = x^3 - x$ üzerinde $P = (0, 0)$ için @alg:mord-canonical algoritmasını $n \leq 12$ ile çalıştırın. $\hat{h}(P)$ değerini dört basamakla verin ve ilk dört basamağın hangi $n$ değerinden sonra artık değişmediğini söyleyin.
:::

::: exercise exr:mord-descent-m {level=3}
$m \geq 2$ olsun ve @thm:mord-descent içindeki (c) ve (d) koşullarını şunlarla değiştirin: her $P$ için $h(mP) \geq m^2h(P) - \kappa$ ve $\Gamma/m\Gamma$ sonludur. $\Gamma$ grubunun yine de sonlu üreteçli olduğunu ispatlayın.
:::

::: exercise exr:mord-second-lemma {level=3}
@eq:mord-integral içindeki $f$ polinomunun diskriminantı $D$ olsun ve şunları tanımlayın:
$$ f_1 = -12X^2Z - 8aXZ^2 + (4a^2 - 16b)Z^3 , \qquad g_1 = 3X^3 - aX^2Z - 5bXZ^2 + (2ab - 27c)Z^3 . $$
(a) $f_1\Phi + g_1\Psi = 4DZ^7$ olduğunu kontrol edin. (b) $\gcd(\Phi(m, e^2), \Psi(m, e^2))$ değerinin $4D$'yi böldüğünü gösterin. (c) @thm:mord-height-lemmas teoreminin (b) maddesini bu özdeşlikle ve açık bir $C$ ile, resültant kullanmadan ispatlayın: uygun bir $A$ için $|m| \geq Ae^2$ ve $|m| < Ae^2$ durumlarını ayrı ayrı ele alın.
:::

::: exercise exr:mord-alpha-hom {level=3}
@prop:mord-alpha-hom sonrasındaki iddiayı ispatlayın: $\bar{\alpha}$ bir homomorfizmadır ve çekirdeği $\phi(\Gamma)$'dir. Çekirdek için, $w \neq 0$ olmak üzere $\bar{x} = w^2$ olan noktanın ters görüntüsünün $x = (w^2 - a + \bar{y}/w)/2$, $y = wx$ olduğunu gösterin.
:::

::: exercise exr:mord-index-formula {level=3}
(a) $E$ ve $\bar{E}$ eğrilerinin aynı ranka sahip olduğunu gösterin. (b) $\bar{E}$ eğrisinin eşi $y^2 = x^3 + 4ax^2 + 16bx$ eğrisidir. @prop:mord-index-formula önermesinin $\bar{E}$ için de $E$ ile aynı $2^r$ değerini verdiğini gösterin. (c) $\varepsilon\,[\Gamma : 2\Gamma] = \bar{\varepsilon}\,[\bar{\Gamma} : 2\bar{\Gamma}]$ olduğunu gösterin. Burada $\bar{\varepsilon}$, $b$ kare ise 1, değilse 2'dir.
:::

::: exercise exr:mord-mordell1922 {level=4 source=mordell1922}
Mordell'in inişi, @thm:mord-descent ispatının 3. adımının yaptığı gibi noktaları yarıya böler. $E$, @eq:mord-integral eğrisi ve $P = (x_1, y_1)$, $2P \neq O$ olan bir nokta olsun. (a) $2Q = P$ olan $Q \in E(\mathbb{C})$ noktalarının $x$-koordinatlarının $\Phi(X, 1) - x_1\Psi(X, 1)$ polinomunun kökleri olduğunu gösterin. (b) Bu türden dört $Q$ olduğunu ve $x$-koordinatlarının birbirinden farklı olduğunu gösterin. (c) $y^2 = x^3 - 2$ üzerinde $P = (\tfrac{129}{100}, -\tfrac{383}{1000})$ alın. Dördüncü dereceden polinomu, rasyonel köklerini ve $2Q = P$ olan her rasyonel $Q$ noktasını bulun.
:::

::: exercise exr:mord-weil1929 {level=4 source=weil1929}
Weil, teoremi her sayı cismi üzerinde ispatladı. $K = \mathbb{Q}(i)$, $E : y^2 = x^3 - 2x$ ve $P = (-1, 1)$ alın. (a) $[i](x, y) = (-x, iy)$ dönüşümünün $E$'den kendisine izin verilebilir bir değişken dönüşümü olduğunu, dolayısıyla $E(K)$ grubunun bir otomorfizması olduğunu ve $[i]^2 = -1$ olduğunu gösterin. (b) $2P$ noktasına uygulanan @thm:tors-nagell-lutz ile $P$ noktasının sonsuz mertebeli olduğunu gösterin. (c) $P$ ve $[i]P$ noktalarının $E(K)$ içinde rankı 2 olan bir alt grup ürettiğini gösterin; böylece $E$ eğrisinin $K$ üzerindeki rankı en az 2'dir.
:::
