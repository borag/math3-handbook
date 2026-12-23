---
title: "Kruzkov'un entropi çözümleri"
source: content/N9-partial-differential-equations/10-conservation-laws/04-pcs-entropy.md
source_hash: "2511a498"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:pcs-down koşulu pürüzsüz eğriler boyunca sıçramalardan söz eder. Her sınırlı ölçülebilir $u$ için anlamlı olan bir koşula ihtiyacımız var. Bu koşul, yasanın dışarıda bıraktığı küçük bir etkiden gelir.

## Kaynak: küçük bir viskozite

Gerçek akışkanlarda sürtünme vardır; sürücüler de ileriye bakar ve yoğunluğun değişmesine tepki verir. Bu türün en basit terimi, küçük bir $\varepsilon > 0$ ile $\varepsilon u_{xx}$'tir:
$$ u_t + f(u)_x = \varepsilon u_{xx} . $$ {#eq:pcs-viscous-law}
Bu, fazladan bir terimi olan bir ısı denklemidir ve sıçramalar hemen pürüzsüzleşir. $u^\varepsilon$'un $t > 0$ için $C^2$ sınıfından bir çözüm olduğunu, bütün $\varepsilon$'lar için $|u^\varepsilon| \le B$ olduğunu ve $\varepsilon \to 0$ iken hemen her yerde $u^\varepsilon \to u$ olduğunu varsayın.

$\eta \in C^2(\mathbb{R})$ dışbükey olsun ve $q$, $q' = \eta'f'$ olan bir fonksiyon olsun. @eq:pcs-viscous-law denklemini $\eta'(u^\varepsilon)$ ile çarparız. Zincir kuralı gereğince şu elde edilir:
$$ \eta(u^\varepsilon)_t + q(u^\varepsilon)_x = \varepsilon \eta(u^\varepsilon)_{xx} - \varepsilon \eta''(u^\varepsilon) (u^\varepsilon_x)^2 \le \varepsilon \eta(u^\varepsilon)_{xx} . $$ {#eq:pcs-entropy-viscous}
$\varepsilon (u^\varepsilon_x)^2$'nin $0$'a yakınsadığını bilmiyoruz ve bir şokta yakınsamaz. Ama işaretini biliyoruz. $t > 0$ üzerinde $C^2$ sınıfından bir $\psi \ge 0$ test fonksiyonuyla çarpın ve kısmi integrasyon yapın:
$$ \iint \big( \eta(u^\varepsilon)\psi_t + q(u^\varepsilon)\psi_x \big) \, dx \, dt \ge -\varepsilon \iint \eta(u^\varepsilon)\psi_{xx} \, dx \, dt . $$
$\varepsilon \to 0$ iken sağ taraf $0$'a yakınsar. Sol tarafta baskın yakınsaklık $u$ için olan integrali verir, dolayısıyla bu integral $\ge 0$'dır. $\eta$ dışbükey ve $q' = \eta'f'$ olan bir $(\eta, q)$ ikilisine, akısıyla birlikte bir entropi denir.

Kruzkov, $k$ sabitleriyle $\eta(u) = |u - k|$ fonksiyonlarının yettiğini gördü. Burada, $\operatorname{sgn} 0 = 0$ olmak üzere, $\eta' = \operatorname{sgn}(u - k)$'dir ve akı şudur:
$$ Q(u, k) = \operatorname{sgn}(u - k) \, \big( f(u) - f(k) \big) . $$ {#eq:pcs-kruzkov-flux}
Bu ikiliyi pürüzsüz ikililerden elde ederiz. $\eta_\delta(u) = \sqrt{(u - k)^2 + \delta^2}$ ve $q_\delta(u) = \int_k^u \eta_\delta'(w)f'(w) \, dw$ olsun. $\delta \to 0$ iken $\eta_\delta(u) \to |u - k|$ ve $\eta_\delta'(w) \to \operatorname{sgn}(w - k)$ olur. Demek ki, $|\eta_\delta'| \le 1$ olduğundan, baskın yakınsaklık gereğince $q_\delta(u) \to Q(u, k)$ olur.

::: definition def:pcs-entropy-solution (Entropi çözümü)
$f \in C^1(\mathbb{R})$ olsun ve $g$, $\mathbb{R}$ üzerinde sınırlı ve ölçülebilir olsun. $\mathbb{R} \times (0, \infty)$ üzerinde sınırlı ve ölçülebilir bir $u$ fonksiyonuna, şunlar sağlanıyorsa, @eq:pcs-law denkleminin bir **entropi çözümü** (entropy solution) denir:

1. her $k \in \mathbb{R}$ ve $\mathbb{R} \times (0, \infty)$ üzerindeki her $\psi \ge 0$ test fonksiyonu için
$$ \iint \big( |u - k| \, \psi_t + Q(u, k) \, \psi_x \big) \, dx \, dt \ge 0 ; $$ {#eq:pcs-entropy}
2. her $R > 0$ için, hemen her $t$ için, $t \to 0$ iken $\int_{-R}^R |u(x, t) - g(x)| \, dx \to 0$.
:::

::: lean def:pcs-entropy-solution
:::

2\. madde verilerin hangi anlamda alındığını söyler. 1. madde denklemi içerir. $|u| \le B$ ve $k = B$ ise $|u - k| = B - u$ ve $Q(u, k) = f(B) - f(u)$'dur. Sabitlerin integrali $0$'dır ve @eq:pcs-entropy, $\iint (u\psi_t + f(u)\psi_x) \le 0$ olur. $k = -B$ için $\ge 0$ elde ederiz. Demek ki $\psi \ge 0$ için eşitlik sağlanır. Her test fonksiyonu böyle iki fonksiyonun farkıdır: $0 \le \omega \in C^1$ kompakt destekli ve $\omega \ge |\psi|$ ise $\psi = (\psi + \omega) - \omega$'dır. @lem:pcs-start gereğince her entropi çözümü bir integral çözümüdür.

Sabitler, kısmi integrasyon gereğince, entropi çözümüdür. İki kısa formül işe yarayacak. İki sayının $\max$ ve $\min$'i ile şunlar geçerlidir:
$$ |u - k| = \max(u, k) - \min(u, k) , \qquad Q(u, k) = f(\max(u, k)) - f(\min(u, k)) . $$ {#eq:pcs-max-min}
Özel olarak $Q$ simetriktir. $|u|, |k| \le B$ ise, @eq:pcs-speed-bound içindeki $M$ sayısıyla $|Q(u, k)| \le M|u - k|$'dir ve $Q$ her değişkende $M$ sabitiyle Lipschitz'dir.

## Hangi sıçramalar entropi çözümüdür

::: proposition prop:pcs-entropy-jump (Bir entropi çözümündeki sıçramalar) {lean="none: needs the divergence theorem on the two sides of a C1 curve in the plane, which Mathlib does not have"}
$f \in C^1(\mathbb{R})$ olsun ve $u$'nun $D$'de $x = \sigma(t)$ eğrisi boyunca bir sıçraması olsun. O zaman @eq:pcs-entropy, bütün $k$'ler ve $D$ üzerindeki bütün $\psi \ge 0$ test fonksiyonları için ancak ve ancak eğrinin $D$'deki her noktasında iki koşul sağlanıyorsa geçerlidir. Birincisi Rankine-Hugoniot koşuludur. İkincisi, $u_-$ ile $u_+$ arasındaki her $k$ için şudur:
$$ f(k) \le f(u_-) + \sigma'(k - u_-) \ \text{ eğer } u_- > u_+ , \qquad f(k) \ge f(u_-) + \sigma'(k - u_-) \ \text{ eğer } u_- < u_+ . $$ {#eq:pcs-chord}
:::

Sözle: aşağı bir sıçrama için $f$'nin grafiği iki değer arasındaki kirişin altında, yukarı bir sıçrama için kirişin üstünde kalır. Genel bir $f$ akısı için entropi koşulu budur ve onu sağlayan bir sıçrama bir şoktur.

::: proof
$D_-$ ve $D_+$'da $u$ fonksiyonu bir $C^1$ çözümdür, dolayısıyla orada $\eta_\delta(u)_t + q_\delta(u)_x = 0$'dır. @thm:pcs-rankine-hugoniot teoreminin ispatı yalnızca, $u$ ve $f(u)$'nun eğrinin dışında $u_t + f(u)_x = 0$ ile $C^1$ sınıfından olmasını kullandı. Onların yerine $\eta_\delta(u)$ ve $q_\delta(u)$ konduğunda da işler. O zaman $\delta \to 0$, baskın yakınsaklık gereğince, şunu verir:
$$ \iint \big( |u - k| \, \psi_t + Q(u, k) \, \psi_x \big) \, dx \, dt = \int_I E_k(t) \, \psi(\sigma(t), t) \, dt , $$
$$ E_k = Q(u_-, k) - Q(u_+, k) - \sigma' \big( |u_- - k| - |u_+ - k| \big) . $$
Burada $E_k$, $t$'ye göre süreklidir. Demek ki eşitsizlik bütün $\psi \ge 0$ için ancak ve ancak eğrinin her noktasında $E_k \ge 0$ ise sağlanır.

$\ell(k) = f(k) - \sigma'k$ olsun. $k$, $u_-$ ve $u_+$'nın ikisinden de küçük değilse $E_k = \ell(u_+) - \ell(u_-)$'dir. $k$ ikisinden de büyük değilse $E_k = \ell(u_-) - \ell(u_+)$'dır. Demek ki bu $k$'ler birlikte $\ell(u_-) = \ell(u_+)$ verir; bu, Rankine-Hugoniot koşuludur. Sağlandığını varsayın. $u_+ < k < u_-$ için $E_k = \ell(u_-) + \ell(u_+) - 2\ell(k) = 2(\ell(u_-) - \ell(k))$ elde ederiz ve $E_k \ge 0$, @eq:pcs-chord koşulunun birinci parçasıdır. $u_- < k < u_+$ için bütün işaretler değişir ve ikinci parçayı elde ederiz.
:::

Kesin dışbükey $f$ için grafik her kirişin altındadır. Demek ki aşağı bir sıçramaya izin verilir, yukarı bir sıçramaya izin verilmez. Bu, @eq:pcs-down koşuludur. Kesin içbükey $f$ için, trafikten beklediğimiz gibi, durum tersinedir. $f(u) = u^3$ için $-1$ ile $1$ arasındaki sıçramaların ikisine de izin verilmez, çünkü grafik kirişi keser (@exr:pcs-cubic).

::: example ex:pcs-entropy-loss (Bir şokta kaybolan)
$f(u) = \frac12 u^2$ ile, $x < \frac t2$ için $u = 1$ ve $x > \frac t2$ için $u = 0$ olsun. $0 < k < 1$ için $E_k = \frac12 (1 - k^2) - \frac12 k^2 - \frac12 (1 - 2k) = k(1 - k) > 0$ elde ederiz. $|u - k|$'nin şokun çevresindeki bir aralıktaki miktarı, uçlardan geçen akının öngördüğünden, birim zamanda $k(1 - k)$ kadar daha yavaş büyür. Yukarı sıçrama için bütün işaretler değişir ve yasanın bu miktarı yaratması gerekirdi.
:::

::: check chk:pcs-entropy
1. $f(u) = \frac12 u^2$ ve $k = 0$ için $Q(u, k)$'yi hesaplayın.
2. $f(u) = bu$ için hangi integral çözümleri entropi çözümüdür? @prop:pfo-integrated önermesini kullanın.
3. @eq:pcs-chord ile, $f(u) = u(1 - u)$ için $0$'dan yukarıya, $1$'e bir sıçramaya izin verildiğini gösterin. Hızı nedir?
:::
