---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/exercises.md
source_hash: "e82ca777"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anrh-four-points {level=1}
$\rho$, aşikâr olmayan bir sıfır olsun. $\rho$, $\bar\rho$, $1 - \rho$ ve $1 - \bar\rho$ arasında kaç farklı sayı vardır? Bunlardan hangilerinin yüksekliği aynıdır?
:::

::: exercise exr:anrh-modulus {level=1}
Riemann hipotezinin ancak ve ancak aşikâr olmayan bütün sıfırlar için $|\rho| = |1 - \rho|$ ise doğru olduğunu gösterin.
:::

::: exercise exr:anrh-robin-values {level=1}
$n = 5040$ ve $n = 10\,080$ için @eq:anrh-robin eşitsizliğinin iki tarafını hesaplayın. Bu sayılardan biri hipotezi çürütür mü?
:::

::: exercise exr:anrh-sign-change {level=1}
$0 < a < b$ ve $Z(a) Z(b) < 0$ olsun. $\zeta$'nın, $a < t < b$ olan bir $\frac12 + it$'de mertebesi tek sayı olan bir sıfırı bulunduğunu gösterin. İşaret değişimleri doğrunun üzerindeki hangi sıfırları kaçırır?
:::

::: exercise exr:anrh-lcm {level=2}
@cor:anrh-equivalents içindeki 4. maddenin 2. maddeye denk olduğunu gösterin; bunu daha zayıf hata terimleriyle de gösterin.
:::

::: exercise exr:anrh-liouville {level=2}
$\lambda(n) = (-1)^{\Omega(n)}$ ve $L(x) = \sum_{n \le x} \lambda(n)$ olsun. $L(x) = \sum_{d \le \sqrt x} M(x/d^2)$ olduğunu gösterin ve $M$ için $L$ cinsinden bir formül bulun. Riemann hipotezinin, her $\varepsilon > 0$ için $L(x) = O_\varepsilon(x^{1/2 + \varepsilon})$ olmasına denk olduğu sonucunu çıkarın.
:::

::: exercise exr:anrh-hardy-interval {level=2}
@thm:anrh-hardy ispatının üzerinden $[T, 2T]$ yerine $[T, T + T^a]$ ile gidin. Hangi $a < 1$ için hâlâ bir sıfır verir? $N_0(T)$ için hangi alt sınır çıkar?
:::

::: exercise exr:anrh-few-zeros {level=2}
$0 < \delta < \frac12$ olsun. $N(\frac12 + \delta, T) = O_\delta(T)$ olduğunu, $\zeta$ için @lem:anrh-littlewood ve @thm:anzf-mean-square ile gösterin. @thm:anrh-density teoremini kullanmayın.
:::

::: exercise exr:anrh-density-exponent {level=2}
$A \ge 2$ ve $B$, $\frac12 \le \sigma \le 1$ için $N(\sigma, T) = O(T^{A(1 - \sigma)} \log^B T)$ koşulunu sağlayan sabitler olsun. @eq:anzr-vinogradov-korobov bölgesini varsayın. @eq:anrh-hoheisel sonucunun, sabit tutulan ve $1 - \frac1A < \theta < 1$ olan her $\theta$ için geçerli olduğunu gösterin. $A = \frac{12}{5}$ ne verir?
:::

::: exercise exr:anrh-lindelof-density {level=2}
Lindelöf hipotezini varsayın. @thm:anrh-density ispatında $X = T$ alın. $f$'nin kareler ortalamasını $\sigma = \frac12$ ve $\sigma = 1 + \frac{1}{\log T}$ üzerinde kestirin. Bir kareler ortalamasının logaritması, $\sigma$'nın neredeyse dışbükey bir fonksiyonudur. Yoğunluk hipotezinin bir ispatını ana çizgileriyle yazın [@ingham1937].
:::

::: exercise exr:anrh-least-prime {level=2}
Genelleştirilmiş Riemann hipotezini varsayın. @cor:anxf-grh-progressions ile, öyle bir mutlak $C$ bulunduğunu gösterin ki $q \ge 2$ için $q$ ile aralarında asal her sınıf bir $p \le C \varphi(q)^2 \log^4 q$ asalı içersin.
:::

::: exercise exr:anrh-moments {level=3}
Lindelöf hipotezini varsayın. $\sigma > \frac12$ ve bir $k \ge 1$ tam sayısı sabit tutulsun. Şunu gösterin:
$$ \lim_{T \to \infty} \frac1T \int_1^T |\zeta(\sigma + it)|^{2k} \, dt = \sum_{n = 1}^\infty \frac{d_k(n)^2}{n^{2\sigma}} , $$
burada $d_k(n)$, $n$'yi $k$ çarpanın sıralı bir çarpımı olarak yazmanın yollarının sayısıdır. $\sum d_k(n) n^{-s} e^{-n/N}$ ve $N = T^{1/4}$ ile başlayın.
:::

::: exercise exr:anrh-hardy-theta {level=3}
Bu, Hardy'nin kendi teoremine giden yoludur. $s = \frac12 + it$'de $H(t) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$ ve $\omega(z) = \sum_{n \ge 1} e^{-\pi n^2 z}$ olsun.

1. $|\alpha| < \frac\pi4$ için $\int_0^\infty H(t) \cosh(\alpha t) \, dt = 2\pi e^{i\alpha/2} \big( \frac12 + \omega(e^{2i\alpha}) \big) - 2\pi \cos\frac\alpha2$ olduğunu gösterin.
2. $\frac12 + \omega(i + \delta) = \delta^{-1/2} \big( \omega(\frac{1}{4\delta}) - \omega(\frac1\delta) \big)$ olduğunu gösterin. $\alpha \to \frac\pi4$ için bütün türevlere ne olur?
3. $H$'nin $t \ge T_0$ için işaretinin hep aynı olduğunu varsayın. $\int_0^\infty H(t) \, t^{2n} \cosh\frac{\pi t}{4} \, dt$'yi bulun ve bir çelişki çıkarın.
:::

::: exercise exr:anrh-log-zeta-sharp {level=3}
Riemann hipotezini varsayın ve $\frac12 < \sigma < 1$ olsun. $t \ge 2$ için $\log \zeta(\sigma + it) = O_{\varepsilon, \sigma}\big( (\log t)^{2 - 2\sigma + \varepsilon} \big)$ olduğunu gösterin.
:::

::: exercise exr:anrh-argument {level=3}
Riemann hipotezini varsayın. $t \ge 3$ için $S(t) = O\big( \frac{\log t}{\log\log t} \big)$ olduğunu şu adımlarla gösterin. $y = \sqrt{\log t}$, $\sigma_1 = \frac12 + \frac{2}{\log y}$ ve $f(\sigma) = \sum_\rho \operatorname{Re} \frac{1}{s - \rho}$ olsun.

1. $-\frac{\zeta'}{\zeta}(s + w) \, \frac{y^{2w} - y^w}{w^2 \log y}$'yi $\operatorname{Re} w = 2$ üzerinde integralleyin ve doğruyu sola kaydırın. $n \le y^2$ üzerinden bir toplam ve sıfırlar üzerinden bir toplam bulun.
2. $f(\sigma_1) = O(\log t)$ olduğunu gösterin ve $\sigma \ge \sigma_1$ için $\frac{\zeta'}{\zeta}(s)$'yi sınırlayın.
3. $\sigma = \frac12$'den $\infty$'a integralleyin.
:::

::: exercise exr:anrh-montgomery {level=4 source=montgomery1973}
1. $\frac{4}{4 + u^2} = \int_{-\infty}^\infty e^{-2|v|} e^{iuv} \, dv$ olduğunu gösterin. @eq:anrh-pair içindeki $F(\alpha, T)$'nin gerçek, $\alpha$'ya göre çift fonksiyon olduğu ve hiçbir zaman negatif olmadığı sonucunu çıkarın.
2. Makaleyi okuyun. Riemann hipotezi doğruysa, $|\alpha| < 1$ için olan teorem, sıfırların en az üçte ikisinin basit olmasını nasıl gerektirir?
:::

::: exercise exr:anrh-compute {level=2 compute=true}
@alg:anrh-hardy-z ve @alg:anrh-turing için kendi programınızı yazın. $N(200) = 79$, $N(300) = 138$ ve $N(1000) = 649$ olduğunu ispatlayın. $x_m$, $T$'nin ne kadar üstünde olmalıdır?
:::

::: exercise exr:anrh-lean {level=2 lean=true}
Mathlib, Riemann hipotezini `RiemannHypothesis` olarak ifade eder. Bunun şunu gerektirdiğini Lean'de ispatlayın: $\zeta$'nın $0 < \operatorname{Re} s < 1$ olan her sıfırının gerçek kısmı $\frac12$'dir.
:::

## Konuşalım

- Hipotez için hangi kanıt sizi en çok ikna ediyor: hesaplanan sıfırlar mı, Hardy teoremi mi, yoksa $N(\sigma, T)$ için olan sınırlar mı?
- Birçok makale “Riemann hipotezini varsayalım” diye başlar. Hipotez yanlışsa böyle bir teoremin değeri nedir?
- Proje: daha büyük bir yüksekliğin yakınında @eq:anrh-spacing aralıklarını hesaplayın ve histogramlarını @fig:anrh-spacing ile karşılaştırın.
