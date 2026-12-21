---
title: Alıştırmalar
source: content/T4-elliptic-curves/09-isogenies/exercises.md
source_hash: "76dd5c76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:isog-two-kernel {level=1}
$\phi$, @fig:isog-opening içindeki 2-izojeni olsun. (a) $\ker \phi = \{O, (0, 0)\}$ olduğunu gösterin. (b) $\phi$'nin $(1, 0)$ ve $(-1, 0)$ noktalarını $(0, 0)$'a götürdüğünü gösterin. (c) $\phi$'nin bir $P$ noktasından geçen lifinin $\{P, P + (0, 0)\}$ olduğunu gösterin.
:::

::: exercise exr:isog-deg-three {level=1}
Bölüm 3'teki bölme polinomlarını kullanarak $\deg[3] = 9$ olduğunu gösterin. $p \neq 3$ olduğunda $\#E[3] = 9$ olduğunu ve bu durumda $\psi_3$'ün 4 farklı kökü olduğunu çıkarın.
:::

::: exercise exr:isog-negation {level=1}
$(x, y) \mapsto (x, -y)$ dönüşümünün $[-1]$ izojenisi olduğunu gösterin. Derecesini ve $c_{[-1]}$ sabitini bulun ve $[-1]$'in kendisinin duali olduğunu gösterin.
:::

::: exercise exr:isog-frobenius-degrees {level=1}
$E$, $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisi olsun ve $a = -3$ olsun. (a) $\varphi - 1$, $\varphi + 1$ ve $\varphi + 3$ dönüşümlerinin derecelerini bulun. (b) Bunların ayrılabilir olduğunu gösterin ve çekirdeklerinin büyüklüklerini verin. (c) $\varphi + 3$ dönüşümünün çekirdeğinin $E(\mathbb{F}_5)$ ile yalnızca $O$'da kesiştiğini gösterin.
:::

::: exercise exr:isog-lean-partner {level=1 lean=true}
@prop:isog-two-isogeny ile verilen 2-izojeni, $y^2 = x^3 + ax^2 + bx$ eğrisini $a' = -2a$ ve $b' = a^2 - 4b$ olmak üzere $y^2 = x^3 + a'x^2 + b'x$ eğrisine götürür. $a'^2 - 4b' = 16b$ olduğunu Lean'de ispatlayın. Görüntü eğrisinin tekil olmadığını çıkarın.
:::

::: exercise exr:isog-image-x3-x2-x {level=2}
$E$, $y^2 = x^3 + x^2 + x$ eğrisi olsun. (a) Çekirdeği $\{O, (0, 0)\}$ olan 2-izojeninin görüntüsünü @prop:isog-two-isogeny ile ve Vélu formülleriyle bulun ve cevapları eşleştirin. (b) İki j-değişmezini de hesaplayın ve iki eğrinin $\overline{\mathbb{Q}}$ üzerinde izomorf olmadığını gösterin.
:::

::: exercise exr:isog-i-squared {level=2}
$E$, $y^2 = x^3 - x$ eğrisi olsun. (a) $[i](x, y) = (-x, iy)$ dönüşümünün $E$'yi kendisine götürdüğünü ve $[i]^2 = [-1]$ olduğunu gösterin. (b) $\deg[i]$ ve $c_{[i]}$ değerlerini bulun. (c) $\widehat{[i]} = [-i] = [i]^3$ olduğunu gösterin.
:::

::: exercise exr:isog-three-isogenous {level=2}
$y^2 = x^3 + 1$ üzerinde Kısım 9.3, $\psi_3$'ün $x_Q = 0$ kökünü kullandı. (a) Mertebesi 3 olan diğer üç alt grup için $x_0^3 = -4$ olduğunu ve hiçbirinin $\mathbb{Q}$ üzerinde tanımlı olmadığını gösterin. (b) Vélu formüllerinin bunların her biri için $y^2 = x^3 - 30x_0^2x + 253$ verdiğini gösterin. (c) Üç görüntünün de $j = -12288000$ değerine sahip olduğunu gösterin.
:::

::: exercise exr:isog-weil-two {level=2}
$E$, $y^2 = (x - e_1)(x - e_2)(x - e_3)$ eğrisi olsun ve $T_i = (e_i, 0)$ olsun. (a) $f_{2,T_i} = x - e_i$ olduğunu gösterin. (b) $i \neq j$ için $e_2(T_i, T_j) = -1$ olduğunu gösterin. (c) $e_2(T_1 + T_2, T_1) = e_2(T_1, T_1)\,e_2(T_2, T_1)$ eşitliğini kontrol edin.
:::

::: exercise exr:isog-velu-compute {level=2 compute=true}
$E$, $\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisi olsun. Eğrinin 105 noktası ve $j = 34$ değeri vardır. (a) $\psi_3$'ün $\mathbb{F}_{101}$ içindeki köklerini bulun. (b) Her kök için görüntü eğrisini `Velu` ile, onun j-değişmezini ve nokta sayısını hesaplayın. (c) İki izojeninin her biri için çekirdekteki $E(\mathbb{F}_{101})$ noktalarının sayısını ve $E(\mathbb{F}_{101})$'in görüntüsünün büyüklüğünü bulun. (d) `TwoGraph`'ı $y^2 = x^3 + 2x + 3$ üzerinde çalıştırın ve bileşeni anlatın: köşe sayısını, döngüsünü ve yapraklarını.
:::

::: exercise exr:isog-isogenous-count {level=2}
(a) $\phi : E \to E'$, katsayıları $\mathbb{F}_q$ içinde olan, $\mathbb{F}_q$ üzerindeki eğriler arasında bir izojeni olsun. $\varphi_{E'}\phi = \phi\varphi_E$ olduğunu gösterin ve $\#E(\mathbb{F}_q) = \#E'(\mathbb{F}_q)$ sonucunu çıkarın. (b) $\mathbb{F}_{101}$ üzerinde, $y^2 = x^3 + 2x + 3$ eğrisinin çekirdeği $\{O, (100, 0)\}$ olan 2-izojenisinin görüntüsünü bulun ve iki eğrinin de 96 noktası olduğunu kontrol edin.
:::

::: exercise exr:isog-homomorphism-tori {level=3}
$E$ ve $E'$, $\mathbb{C}$ üzerinde, kafesleri $\Lambda$ ve $\Lambda'$ olan eğriler olsun ve $\phi$, simitlerin holomorf bir dönüşümünden gelsin. (a) @thm:ctor-maps kullanarak $\phi$'nin bir homomorfizma olduğunu gösterin. (b) $c\Lambda \subseteq \Lambda'$ olacak şekilde bir $c \neq 0$ için $\ker \phi \cong c^{-1}\Lambda'/\Lambda$ olduğunu gösterin; böylece $\#\ker \phi$, $c\Lambda$'nın $\Lambda'$ içindeki indeksidir. (c) $[n]$ için $c$ nedir ve $\#\ker[n]$ nedir?
:::

::: exercise exr:isog-deg-quadratic {level=3}
@prop:isog-deg-quadratic önermesini, @lem:ecff-quadratic lemmasının ispatını izleyerek ispatlayın. Bölüm 6'nın ispatsız kabul ettiği olgular için @thm:isog-dual teoremini kullanın.
:::

::: exercise exr:isog-roots-of-unity {level=3}
@prop:isog-roots-of-unity önermesini ispatlayın. (a) @thm:isog-weil-properties teoreminin 3. ve 4. maddelerini kullanarak $\mu_n \subseteq K$ olduğunu gösterin. (b) $n \geq 3$ için $E[n] \not\subseteq E(\mathbb{Q})$ olduğunu çıkarın. (c) $p \nmid n$ olduğunda $\mu_n$'nin $n$ elemanı olduğunu gösterin ve $\mathbb{F}_q$ üzerinde $n \mid q - 1$ olduğunu çıkarın. (d) $\mathbb{F}_{19}$ üzerindeki bir $E$ eğrisi için $E[5] \subseteq E(\mathbb{F}_{19})$ olabilir mi?
:::

::: exercise exr:isog-no-zero-divisors {level=3}
(a) $\operatorname{End}(E)$'nin sıfır bölen içermediğini gösterin. (b) $n \neq 0$ iken $n\phi = 0$ olmasının $\operatorname{Hom}(E, E')$ içinde $\phi = 0$ olmasını gerektirdiğini gösterin. (c) $\operatorname{End}(E)$'nin tersinir elemanlarının derecesi 1 olan endomorfizmalar olduğunu gösterin ve $y^2 = x^3 - x$ için $\operatorname{End}(E)$'nin dört tersinir elemanını bulun.
:::

::: exercise exr:isog-dual-frobenius {level=3}
$E$, $\mathbb{F}_p$ üzerinde izi $a$ olan bir eğri olsun. (a) $\hat{\varphi} = a - \varphi$ ve $c_{\hat{\varphi}} = a$ olduğunu gösterin. (b) $[p] = \hat{\varphi}\varphi$ eşitliğini kullanarak $p \nmid a$ olduğunda $E[p] \cong \mathbb{Z}/p$ olduğunu ve $p \mid a$ olduğunda $E[p]$'nin aşikâr olduğunu gösterin. (c) Bölüm 6'daki süpertekil eğri tanımıyla karşılaştırın.
:::

::: exercise exr:isog-velu1971 {level=4 source=velu1971}
Vélu formüllerini öteleme dönüşümlerinden kurdu [@velu1971]. $T = (e, 0)$, $y^2 = f(x)$ üzerinde mertebesi 2 olan bir nokta olsun. (a) $P = (x, y) \neq O, T$ için $x(P + T) = e + f'(e)/(x - e)$ olduğunu gösterin. (b) $X = x(P) + (x(P + T) - e)$ eşitliğinden $G = \{O, T\}$ için @eq:isog-velu-map eşitliğini çıkarın. (c) $X(P + T) = X(P)$ olduğunu gösterin. (d) $f = x^3 + ax^2 + bx$ ve $e = 0$ için Vélu eğrisinin, $x \mapsto x - a$ dönüşümünden sonra @prop:isog-two-isogeny önermesindeki eğri olduğunu gösterin.
:::

::: exercise exr:isog-deuring1941 {level=4 source=deuring1941}
Deuring, süpertekil eğrilerin kuaterniyon cebirlerini buldu [@deuring1941]. $E$, $p \equiv 3 \pmod 4$ olmak üzere $\mathbb{F}_p$ üzerinde $y^2 = x^3 - x$ eğrisi olsun; $\beta = [i]$ ve $\gamma = \varphi$ olsun. $a, b, c, d$ tam sayıları için $\alpha = a + b\beta + c\gamma + d\beta\gamma$ olsun. (a) $\hat{\alpha}$'yı bulun. (b) $\deg \alpha = a^2 + b^2 + p(c^2 + d^2)$ olduğunu gösterin. (c) $1, \beta, \gamma, \beta\gamma$'nın $\mathbb{Z}$ üzerinde bağımsız olduğunu çıkarın. (d) @thm:isog-endomorphism-classification teoreminin 1. maddesindeki $t$ ve $\deg$ değerlerini $\beta\gamma$ ve $1 + \gamma$ için bulun.
:::

## Konuşalım

1. Bölüm 4, bir 2-izojeniyi ve eşini elle yazdı. Vélu formülleri ve dual bunlar hakkında neyi açıklıyor?
2. Frobenius, $\#\ker \phi = \deg \phi$ sayımını neden bozar ve yine de sonlu bir cisim üzerinde neden işe yarar?
3. Öğretin: $y^2 = x^3 - x$ için $\operatorname{End}(E)$'nin neden $\mathbb{Z}$'den büyük olduğunu @fig:isog-i-action ile açıklayın.
4. Proje: `TwoGraph` ile $\mathbb{F}_{101}$ üzerindeki birkaç eğrinin 2-izojeni bileşenlerini çizin ve biçimlerini izle ilişkilendirin.
