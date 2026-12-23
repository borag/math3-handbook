---
title: "Tek değişkende ana terim"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/04-hos-stationary-phase.md
source_hash: "2e9919f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

@cor:hos-localization gereğince yalnızca kritik noktaların küçük bir komşuluğu önemlidir. Orada faz $\varphi(x_0) + \frac12 \varphi''(x_0) (x - x_0)^2$'ye benzer. Bu yüzden önce $x^2$ fazını genel bir genlikle ele alır, sonra değişkeni değiştiririz. Bu, **durağan faz** (stationary phase) yöntemidir. $\lambda > 0$ için şu kesin integral vardır:
$$ \int_{-\infty}^\infty e^{i\lambda x^2 - x^2} \, dx = \Big( \frac{\pi}{1 - i\lambda} \Big)^{1/2} = \Big( \frac\pi\lambda \Big)^{1/2} e^{i\pi/4} \, \Big( 1 + \frac i\lambda \Big)^{-1/2} , $$ {#eq:hos-gauss}
burada köklerin gerçek kısmı pozitiftir. Nedeni şudur: $\int e^{-zx^2} \, dx$ ve $(\pi/z)^{1/2}$, $\operatorname{Re} z > 0$ için holomorftur ve gerçek $z$ için eşittir. $z = 1 - i\lambda = -i\lambda (1 + \frac i\lambda)$ alırız.

::: lemma lem:hos-quadratic-line ($x^2$ fazı) {lean="none: new; Mathlib has the Gaussian integrals but not this expansion"}
$b$, $\mathbb{R}$ üzerinde bir Schwartz fonksiyonu olsun. O zaman öyle bir $C$ sabiti vardır ki
$$ \Big| \int e^{i\lambda x^2} \, b(x) \, dx - \Big( \frac\pi\lambda \Big)^{1/2} e^{i\pi/4} \, b(0) \Big| \le C \lambda^{-3/2} \qquad (\lambda \ge 1) . $$ {#eq:hos-quadratic-line}
:::

::: proof
$b$'den, $0$'daki değeri aynı olan ve integralini bildiğimiz bir fonksiyonu çıkarırız: $b(x) = b(0) \, e^{-x^2} + x \, g(x)$. $g$ fonksiyonu Taylor formülü gereğince $0$'da pürüzsüzdür ve bir Schwartz fonksiyonudur. @eq:hos-gauss gereğince birinci parçanın integrali $(\frac\pi\lambda)^{1/2} e^{i\pi/4} \, b(0) \, (1 + O(\frac1\lambda))$'dır. İkinci parçada $x$ çarpanı kritik noktayı giderir:
$$ \int e^{i\lambda x^2} \, x \, g(x) \, dx = \int \frac{1}{2i\lambda} \, \frac{d}{dx} \big( e^{i\lambda x^2} \big) \, g(x) \, dx = -\frac{1}{2i\lambda} \int e^{i\lambda x^2} \, g'(x) \, dx . $$ {#eq:hos-factor-x}
Son integralin $O(\lambda^{-1/2})$ olduğunu göstermek kalıyor. Aynı şeyi bir kez daha yaparız ve $h$ bir Schwartz fonksiyonu olmak üzere $g'(x) = g'(0) \, e^{-x^2} + x \, h(x)$ yazarız. Birinci parçanın integrali @eq:hos-gauss gereğince $\lambda^{-1/2}$ mertebesindedir, ikincisininki ise, $g$ yerine $h$ ile @eq:hos-factor-x gereğince, $\lambda^{-1}$ mertebesindedir.
:::

::: theorem thm:hos-one-variable (Tek değişkende durağan faz) {lean="none: new; Mathlib has no method of stationary phase"}
$\varphi$, açık bir $J$ aralığı üzerinde gerçek ve pürüzsüz olsun ve $a \in C_c^\infty(J)$ olsun. $x_0$, $\varphi$'nin $\operatorname{supp} a$'daki biricik kritik noktası olsun, $\varphi''(x_0) \ne 0$ olsun ve $s = \pm 1$, $\varphi''(x_0)$'ın işareti olsun. O zaman öyle bir $C$ sabiti vardır ki
$$ \Big| \int e^{i\lambda\varphi(x)} \, a(x) \, dx - e^{i\lambda\varphi(x_0)} \, e^{i\pi s/4} \Big( \frac{2\pi}{\lambda \, |\varphi''(x_0)|} \Big)^{1/2} a(x_0) \Big| \le C \lambda^{-3/2} \qquad (\lambda \ge 1) . $$ {#eq:hos-one-variable}
:::

$\operatorname{supp} a$, hepsinde $\varphi'' \ne 0$ olan birkaç kritik nokta içeriyorsa bunlar sonlu çokluktadır. $a$'yı @eq:hos-partition ile keseriz ve ana terimler toplanır.

::: proof (@thm:hos-one-variable teoreminin ispatı)
$s = -1$ ise $\varphi$ yerine $-\varphi$, $a$ yerine $\bar a$ koyar ve karmaşık eşlenikleri alırız. Demek ki $\varphi''(x_0) > 0$ olsun.

*Değişken değiştirme.* Kalanı integral olan Taylor formülü $q(x) = \int_0^1 (1 - t) \, \varphi''(x_0 + t(x - x_0)) \, dt$ ile $\varphi(x) = \varphi(x_0) + (x - x_0)^2 \, q(x)$ verir. Burada $q$ pürüzsüzdür ve $q(x_0) = \frac12 \varphi''(x_0) > 0$'dır. Demek ki $x_0$'ın yakınında $y(x) = (x - x_0) \sqrt{q(x)}$ fonksiyonu pürüzsüzdür ve $y'(x_0) = \sqrt{q(x_0)} > 0$'dır. @thm:inverse-function ve @rem:inv-ck gereğince, üzerinde $y$'nin pürüzsüz bir $x(y)$ tersi olan açık bir $V \ni x_0$ aralığı vardır. $V$ üzerinde $\varphi = \varphi(x_0) + y^2$'dir.

*İki parça.* $\eta \in C_c^\infty(V)$, $x_0$'ın yakınında $1$ olsun. $(1 - \eta) a$'nın desteğinde kritik nokta yoktur, dolayısıyla genliğin bu parçası en çok $C\lambda^{-2}$ verir. $\eta a$ parçası için $x = x(y)$ koyarız ve şunu elde ederiz:
$$ \int e^{i\lambda\varphi} \, \eta a \, dx = e^{i\lambda\varphi(x_0)} \int e^{i\lambda y^2} \, b(y) \, dy , \qquad b(y) = (\eta a)(x(y)) \, x'(y) . $$
$b$ fonksiyonu $C_c^\infty(\mathbb{R})$'dedir ve $b(0) = \frac{a(x_0)}{y'(x_0)} = a(x_0) \, \big( \frac{2}{\varphi''(x_0)} \big)^{1/2}$'dir. Şimdi @eq:hos-quadratic-line, @eq:hos-one-variable eşitsizliğini verir.
:::

## Airy fonksiyonu

::: example ex:hos-airy ($\operatorname{Ai}$'nin ana terimi)
$r > 0$ ile $x = -r$ olsun. @eq:hos-airy içinde $t = \sqrt r \, u$ koyarız. $\lambda = r^{3/2}$ ve $\varphi(u) = \frac{u^3}{3} - u$ ile
$$ \operatorname{Ai}(-r) = \frac{\sqrt r}{2\pi} \int_{-\infty}^\infty e^{i\lambda\varphi(u)} \, du . $$ {#eq:hos-airy-scaled}
Kritik noktalar $u = \pm 1$'dir; $\varphi(\pm 1) = \mp \frac23$ ve $\varphi''(\pm 1) = \pm 2$'dir. @eq:hos-one-variable içindeki iki ana terim birbirinin karmaşık eşleniğidir ve
$$ \operatorname{Ai}(-r) = \pi^{-1/2} \, r^{-1/4} \cos\big( \tfrac23 r^{3/2} - \tfrac\pi4 \big) + O(r^{-7/4}) \qquad (r \ge 1) . $$ {#eq:hos-airy-main}
Hata için $\sqrt r \, \lambda^{-3/2} = r^{1/2 - 9/4}$ eşitliğini kullandık. $r = 5$ için değer $0.35076$, ana terim $0.34968$'dir. $r = 2$ için bunlar $0.22741$ ve $0.21510$'dur (@fig:hos-airy).
:::

::: figure fig:hos-airy {fig=n13-hos-airy width=0.9}
$[-15, 3]$ üzerinde Airy fonksiyonu (düz çizgi) ve $x \le -0.4$ için @eq:hos-airy-main içindeki ana terim (kesikli). $x = -5$'te ikisinin farkı $0.0011$'dir. $x = 0$ yakınında iki kritik nokta buluşur.
:::

@eq:hos-airy-scaled içindeki integral has olmayan bir integraldir ve teorem kompakt bir destek gerektirir. Demek ki kritik noktalardan uzaktaki parçayı sınırlamalıyız. $\eta \in C_c^\infty(\mathbb{R})$, $[-2, 2]$ üzerinde $1$ olsun. Teorem ve bir ayrışım, $e^{i\lambda\varphi} \eta$'nın integralini verir. Geri kalanı için $v > 0$ o kadar büyük olsun ki $(-v, v)$'nin dışında $\eta = 0$ olsun. $1 - \eta$'nın desteği üzerinde $\varphi' = u^2 - 1 \ge 3$ olan $[-v, v]$ üzerinde kısmi integrasyon yaparız:
$$ \int_{-v}^v e^{i\lambda\varphi} (1 - \eta) \, du = \Big[ \frac{e^{i\lambda\varphi}}{i\lambda\varphi'} \Big]_{-v}^v - \frac{1}{i\lambda} \int_{-v}^v e^{i\lambda\varphi} \Big( \frac{1 - \eta}{\varphi'} \Big)' \, du . $$
Önce, $\lambda$ sabit tutulurken, $v \to \infty$ yaparız. $\varphi'(\pm v) \to \infty$ olduğundan sınır terimleri $0$'a yakınsar. $g_1 = \big( \frac{1 - \eta}{\varphi'} \big)'$ fonksiyonu $O(|u|^{-3})$'tür, dolayısıyla son integral $\mathbb{R}$ üzerinde mutlak yakınsaktır. Şimdi $\frac{1 - \eta}{\varphi'}$ yerine $\frac{g_1}{\varphi'}$ ile ikinci bir kısmi integrasyon bir $\frac1\lambda$ çarpanı daha verir. Demek ki uçların katkısı en çok $C\lambda^{-2}$'dir ve @eq:hos-airy-main geçerlidir.

::: example ex:hos-bessel ($J_0$ Bessel fonksiyonu)
$J_0(r) = \frac{1}{2\pi} \int_0^{2\pi} e^{ir\sin\theta} \, d\theta$ olsun. $\sin\theta$ fazının kritik noktaları $\frac\pi2$ ve $\frac{3\pi}{2}$'dir ve @exr:hos-bessel şunu çıkarır:
$$ J_0(r) = \Big( \frac{2}{\pi r} \Big)^{1/2} \cos\big( r - \tfrac\pi4 \big) + O(r^{-3/2}) \qquad (r \ge 1) . $$ {#eq:hos-bessel}
$r = 10$ için değer $-0.24594$, ana terim $-0.24676$'dır. $r = 100$ için bunlar $0.019986$ ve $0.020083$'tür.
:::

## İntegrali hesaplamak

Simpson kuralı her dalga için birkaç nokta gerektirir, dolayısıyla maliyeti $\lambda$ gibi büyür. Filon yöntemi daha az nokta gerektirir. Orta noktası $m$ ve yarı uzunluğu $h$ olan kısa bir aralıkta $x = m + ht$ koyarız ve fazın doğrusal kısmını ayırırız:
$$ e^{i\lambda\varphi(x)} \, a(x) = e^{i\lambda\varphi(m)} \, e^{i\theta t} \, G(t) , \qquad \theta = \lambda h \varphi'(m) . $$ {#eq:hos-filon}
$\lambda h^2 |\varphi''|$ küçükse $G$ fonksiyonu salınmaz. Demek ki derecesi $2$ olan bir polinom $G$'ye yakındır ve onun $e^{i\theta t}$ ile çarpımının integrali kesin olarak alınabilir.

::: algorithm alg:hos-filon (Filon yöntemi)
Girdi: $[\alpha, \beta]$ üzerinde $a$, $\varphi$ ve $\varphi'$ fonksiyonları, $\lambda$ parametresi ve parça sayısı.

1. $[\alpha, \beta]$'yı uzunluğu $2h$ olan eşit parçalara bölün. Her parçada @eq:hos-filon eşitliğinden $G(-1)$, $G(0)$ ve $G(1)$'i hesaplayın; $p_0 + p_1 t + p_2 t^2$ değerleri bunlar olan polinom olsun.
2. $j = 0, 1, 2$ için $M_j = \int_{-1}^1 t^j e^{i\theta t} \, dt$'yi kesin formüllerden ya da $|\theta| < 1$ ise kuvvet serisinden hesaplayın.
3. Toplama $h \, e^{i\lambda\varphi(m)} (p_0 M_0 + p_1 M_1 + p_2 M_2)$'yi ekleyin.
:::

Kod `examples/N13/oscillatory` içindedir. $\lambda h^2 |\varphi''|$'nin sabit tutulan küçük bir değeri yalnızca yaklaşık $C\sqrt\lambda$ parça gerektirir. $\lambda = 10^5$ ile $\int_0^1 e^{i\lambda x^2} \, dx$ için $[0, 1]$'de yaklaşık $16000$ dalga vardır. $4000$ parçayla hata $2 \cdot 10^{-10}$'dur.

::: check chk:hos-stationary-phase
1. $a \in C_c^\infty((-1, 1))$ için $\int e^{i\lambda\cos x} \, a(x) \, dx$'in ana terimini bulun.
2. @lem:hos-quadratic-line lemmasının ispatında tek bir kısmi integrasyon neden $O(\lambda^{-3/2})$ sınırını hemen vermez?
3. Airy integralinde neden $\lambda \to \infty$'dan önce $v \to \infty$ yaparız?
:::
