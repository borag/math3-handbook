---
title: Kurallar, çarpımlar ve limitler
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/03-lopc-rules.md
source_hash: "14d5bed9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kurallar tablosu

N4'ün kuralları bütün yerel integrallenebilir fonksiyonlar için geçerlidir, ama artık koşullara dikkat etmek gerekir. Tabloda $f$, yakınsaklık apsisi $\sigma_c < \infty$ olan yerel integrallenebilir bir fonksiyondur ve $F$ onun dönüşümüdür.

| Fonksiyon | Dönüşüm | Geçerli olduğu yer |
| --- | --- | --- |
| $e^{at} f(t)$, $a \in \mathbb{C}$ ile | $F(s - a)$ | $\operatorname{Re} s > \sigma_c + \operatorname{Re} a$ |
| $f(ct)$, $c > 0$ ile | $\frac1c F\big(\frac sc\big)$ | $\operatorname{Re} s > c \sigma_c$ |
| $t \ge a$ için $f(t - a)$ ve $t < a$ için 0, $a > 0$ ile | $e^{-as} F(s)$ | $\operatorname{Re} s > \sigma_c$ |
| $t^n f(t)$, $n = 1, 2, \dots$ ile | $(-1)^n F^{(n)}(s)$ | $\operatorname{Re} s > \sigma_c$ |
| $\int_0^t f(u) \, du$ | $\frac{F(s)}{s}$ | $\operatorname{Re} s > \max(0, \sigma_c)$ |

İlk üç satır $[0, T]$ üzerindeki integralde değişken değiştirmesidir. Dördüncü satır @eq:lopc-derivative eşitliğidir. Son satır için $f_1(t) = \int_0^t f(u) \, du$ olsun ve gerçek bir $s_0 > \max(0, \sigma_c)$ alalım. @eq:lopc-phi içindeki $\Phi$ ile kısmi integrasyon şunu verir:
$$ f_1(t) = \int_0^t e^{s_0 u} \Phi'(u) \, du = e^{s_0 t} \Phi(t) - s_0 \int_0^t e^{s_0 u} \Phi(u) \, du . $$
$\Phi$ fonksiyonu sınırlıdır, dolayısıyla
$$ |f_1(t)| \le 2 e^{s_0 t} \sup_{u \ge 0} |\Phi(u)| . $$ {#eq:lopc-primitive-bound}
$\operatorname{Re} s > s_0$ için $f_1$'in dönüşümü mutlak yakınsar.
$$ \int_0^T e^{-st} f(t) \, dt = e^{-sT} f_1(T) + s \int_0^T e^{-st} f_1(t) \, dt $$
eşitliğinde sağdaki birinci terim $T \to \infty$ iken 0'a yakınsar. Kural budur ve $s_0$, $\max(0, \sigma_c)$'nin üstündeki herhangi bir sayı olabilir.

Bir türev için kural, öteki yönde okunan son satırdır. $f$ her $[0, T]$ aralığında mutlak sürekli olsun ve $f'$'nin dönüşümünün yakınsaklık apsisi $\sigma < \infty$ olsun. O zaman $f(t) = f(0) + \int_0^t f'(u) \, du$'dur ve
$$ \mathcal{L}\{f'\}(s) = s F(s) - f(0) \qquad (\operatorname{Re} s > \max(0, \sigma)) . $$ {#eq:lopc-derivative-rule}
Burada $f$'nin dönüşümünün yakınsaması bir sonuçtur ve $f$ için hiçbir sınır varsayılmaz. Ters yön yanlıştır: $f$'nin bir dönüşümü olabilir, $f'$'nin apsisi ise daha büyük olabilir. $f(t) = \sin(e^t)$ için $f$'nin dönüşümü $\operatorname{Re} s > -1$ olan her $s$'de yakınsar, oysa $f'(t) = e^t \cos(e^t)$, @ex:lopc-abscissa gereğince $\operatorname{Re} s > 0$ gerektirir.

## Bir Bessel fonksiyonunun dönüşümü

::: example ex:lopc-bessel ($J_0$'ın dönüşümü)
$J_0(t) = \sum_{m \ge 0} \frac{(-1)^m}{(m!)^2} \big( \frac t2 \big)^{2m}$ [[bessel-function]] için dönüşümü istiyoruz (@def:frob-bessel). $s > 1$ olsun. $4^m (m!)^2 \ge (2m)!$ olduğundan terimlerin modüllerinin toplamı en çok $\sum_m \frac{t^{2m}}{(2m)!} \le e^t$'dir. Demek ki terim terim integral alabiliriz (kısmi toplamlar için @thm:mct-dominated). $\mathcal{L}\{t^{2m}\} = (2m)! \, s^{-2m-1}$ ile
$$ \mathcal{L}J_0(s) = \sum_{m=0}^{\infty} \frac{(-1)^m (2m)!}{4^m (m!)^2} \, s^{-2m-1} = \frac1s \sum_{m=0}^\infty \binom{-1/2}{m} s^{-2m} = \frac1s \Big( 1 + \frac{1}{s^2} \Big)^{-1/2} = \frac{1}{\sqrt{s^2 + 1}} , $$
binom serisi (@prop:cps-binomial) gereğince.

Bu, $s > 1$ için geçerlidir, ama daha fazlası doğrudur. $J_0'' + \frac1t J_0' + J_0 = 0$'dan, $t > 0$ için $\big( J_0^2 + (J_0')^2 \big)' = -\frac2t (J_0')^2 \le 0$ elde ederiz. Demek ki $J_0^2 + (J_0')^2$ en çok $t = 0$'daki değeri olan 1'dir ve $|J_0| \le 1$'dir. Demek ki dönüşüm $\operatorname{Re} s > 0$ için mutlak yakınsar ve orada holomorftur. $s^2 + 1$ sayısı yalnızca sanal $s$ için $(-\infty, 0]$'dadır. Demek ki esas kök ile $\frac{1}{\sqrt{s^2 + 1}}$ de $\operatorname{Re} s > 0$ için holomorftur. [[identity-theorem]] (@thm:cif-identity) gereğince
$$ \mathcal{L}J_0(s) = \frac{1}{\sqrt{s^2 + 1}} \qquad (\operatorname{Re} s > 0) . $$ {#eq:lopc-bessel}
:::

Yöntem tipiktir. Büyük gerçek $s$ için bir hesap formülü verir ve özdeşlik teoremi onu yarı düzleme taşır.

## Evrişim

$[0, \infty)$ üzerinde yerel integrallenebilir $f$ ve $g$ için şöyle olsun:
$$ (f * g)(t) = \int_0^t f(t - u) \, g(u) \, du . $$ {#eq:lopc-convolution}
$f$ ve $g$'yi negatif eksene 0 ile genişletirsek bu, N6'daki evrişimdir (@def:fub-convolution). Tekillikleri olan iki fonksiyon için integral bazı noktalarda sonsuz olabilir. Örneğin $f(t) = t^{-1/2}$ ve $g(t) = |t - 1|^{-1/2}$ olsun. O zaman $(f * g)(1) = \int_0^1 (1 - u)^{-1/2} (1 - u)^{-1/2} \, du = \infty$'dur.

::: theorem thm:lopc-convolution (Bir evrişimin dönüşümü) {lean="none: Mathlib has the convolution as MeasureTheory.convolution and no theorem on its Laplace transform"}
$f$ ve $g$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun.

1. @eq:lopc-convolution integrali hemen hemen her $t \ge 0$ için mutlak yakınsar. $f * g$ fonksiyonu yerel integrallenebilirdir ve hemen hemen her yerde $f * g = g * f$'dir.
2. $f$ ve $g$'nin dönüşümleri $s \in \mathbb{C}$'de mutlak yakınsıyorsa $f * g$'nin dönüşümü de orada mutlak yakınsar ve
$$ \mathcal{L}\{f * g\}(s) = F(s) \, G(s) . $$ {#eq:lopc-product}
:::

::: proof
*Madde 1.* $T > 0$'ı sabitleyelim. $f_T$ ve $g_T$, $[0, T]$ üzerinde $f$ ve $g$'ye eşit ve $\mathbb{R}$'nin geri kalanında 0 olsun. $\mathbb{R}$ üzerinde integrallenebilirdirler. @prop:fub-convolution-l1 gereğince $\int f_T(t - u) \, g_T(u) \, du$ integrali hemen hemen her $t$ için mutlak yakınsar ve $t$'nin integrallenebilir bir fonksiyonudur. $0 \le t \le T$ için integrand, $0 \le u \le t$ olmadıkça 0'dır ve orada $f_T$ ve $g_T$, $f$ ve $g$'ye eşittir. Demek ki hemen hemen her $t \in [0, T]$ için integral $(f * g)(t)$'dir ve $\int_0^T |f * g| \, dt < \infty$'dur. $T$ sayısı keyfîdir. $u \to t - u$ değişken değiştirmesi, integralin yakınsadığı her yerde $f * g = g * f$ verir.

*Madde 2.* $t \ge 0$ için $f_s(t) = e^{-st} f(t)$ ve $g_s(t) = e^{-st} g(t)$, $t < 0$ için 0 olsun. Varsayım gereğince ikisi de $\mathbb{R}$ üzerinde integrallenebilirdir. $e^{-s(t - u)} e^{-su} = e^{-st}$ olduğundan hemen hemen her $t \ge 0$ için $(f_s * g_s)(t) = e^{-st} (f * g)(t)$'dir. @prop:fub-convolution-l1 gereğince bu fonksiyon integrallenebilirdir ve integrali, $f_s$ ve $g_s$'nin integrallerinin çarpımıdır. Bu, @eq:lopc-product eşitliğidir.
:::

::: example ex:lopc-bessel-convolution (Hesapsız bir integral)
@eq:lopc-bessel ve teorem gereğince $J_0 * J_0$'ın dönüşümü $\operatorname{Re} s > 0$ için $\frac{1}{s^2 + 1}$'dir. Bu, $\sin t$'nin dönüşümüdür. İki fonksiyon da süreklidir, dolayısıyla @cor:lopc-unique gereğince
$$ \int_0^t J_0(t - u) \, J_0(u) \, du = \sin t \qquad (t \ge 0) . $$
$t = 2$ için iki taraf da altı basamağa kadar $0.909297$'dir.
:::

Teorem iki fonksiyon için de mutlak yakınsaklık gerektirir. @ex:lopc-abscissa örneğinde, $F$ $\operatorname{Re} s > 0$ için yakınsadığı hâlde, bu $\operatorname{Re} s > 1$ demektir.

## İki uç

Büyük $t$ ile küçük $s$ birbirine aittir, küçük $t$ ile büyük $s$ de öyle. Bunun nedeni, $e^{-st}$'nin $\frac1s$'den çok daha küçük $t$ için 1'e, çok daha büyük $t$ için 0'a yakın olmasıdır.

::: proposition prop:lopc-limits (İki uçtaki limitler) {lean="none: Mathlib has no statement on the limits of a Laplace transform"}
$f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun ve $s$ gerçek olsun.

1. $t \to \infty$ iken $f(t) \to L$ ise dönüşüm $s > 0$ için mutlak yakınsar ve $s \to 0+$ iken $s F(s) \to L$'dir.
2. Dönüşüm en az bir noktada yakınsıyorsa ve $t \to 0+$ iken $f(t) \to A$ ise $s \to +\infty$ iken $s F(s) \to A$'dır.
:::

::: proof
*Madde 1.* $\varepsilon > 0$ olsun ve $t \ge T$ için $|f(t) - L| \le \varepsilon$ olan bir $T$ alalım. O zaman $f$, $[T, \infty)$ üzerinde sınırlı ve $[0, T]$ üzerinde integrallenebilirdir, dolayısıyla dönüşüm $s > 0$ için mutlak yakınsar. $s \int_0^\infty e^{-st} \, dt = 1$ olduğundan
$$ |s F(s) - L| = \Big| s \int_0^\infty e^{-st} \big( f(t) - L \big) \, dt \Big| \le s \int_0^T |f(t) - L| \, dt + \varepsilon . $$
Birinci terim $s \to 0+$ iken 0'a yakınsar. Demek ki $|s F(s) - L|$'nin üst limiti her $\varepsilon > 0$ için en çok $\varepsilon$'dur.

*Madde 2.* @thm:lopc-abscissa gereğince dönüşümün yakınsadığı gerçek bir $s_0$ vardır. $\varepsilon > 0$ olsun ve $0 < t \le \delta$ için $|f(t) - A| \le \varepsilon$ olan bir $\delta > 0$ alalım. $s > \max(0, s_0)$ için
$$ s F(s) - A = s \int_0^\delta e^{-st} \big( f(t) - A \big) \, dt - A e^{-s\delta} + s \int_\delta^\infty e^{-st} f(t) \, dt . $$
Birinci terim modülce en çok $\varepsilon$'dur ve ikincisi $s \to \infty$ iken 0'a yakınsar. Üçüncü integral yalnızca koşullu yakınsayabilir. @eq:lopc-rest içindeki $\rho$, $R = \sup_{t \ge 0} |\rho(t)|$ ve $w = s - s_0 > 0$ ile, $T = \delta$ ve $T' \to \infty$ için @eq:lopc-parts şunu verir:
$$ \Big| \int_\delta^\infty e^{-st} f(t) \, dt \Big| \le e^{-w\delta} R + w \int_\delta^\infty e^{-wt} R \, dt = 2 R e^{-(s - s_0) \delta} . $$ {#eq:lopc-tail}
Bunun $s$ katı $s \to \infty$ iken 0'a yakınsar. Demek ki $|s F(s) - A|$'nın üst limiti en çok $\varepsilon$'dur.
:::

Birinci madde Abel tipi bir teoremdir: fonksiyonun bir limiti vardır, dolayısıyla onun bir ortalamasının limiti de aynıdır. $s F(s)$ sayısı, $s e^{-st}$ yoğunluğuyla $f$'nin bir ortalamasıdır. Karşıtı, @exr:lopc-no-converse alıştırmasının gösterdiği gibi, yanlıştır. Bölüm 4'teki gibi, $f$ üzerine bir Tauber koşuluyla doğru olur.

::: check chk:lopc-rules
1. $\operatorname{Re} s > -1$ için $t e^{-t} J_0(t)$'nin dönüşümünü bulun.
2. $0 \le t < 1$ için $f(t) = 1$ ve $t \ge 1$ için $f(t) = 0$ olsun. $f * f$'yi ve dönüşümünü bulun.
3. $F(s) = \frac{s}{s + 1}$ fonksiyonu $\operatorname{Re} s > -1$ için holomorftur. Yerel integrallenebilir bir fonksiyonun dönüşümü olmadığını gösterin. @prop:lopc-limits önermesini @eq:lopc-by-parts içindeki $\Phi$ fonksiyonuna uygulayın.
:::
