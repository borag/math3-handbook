---
title: "Çözümler"
source: content/C6-signal-processing/06-time-frequency/solutions.md
source_hash: "8ae4bd85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tfrq-opening
1. $r(t) = f(-t)$ için $\hat r(\xi) = \hat f(-\xi)$'dir. Demek ki modüller yalnızca $|\hat f(-\xi)| = |\hat f(\xi)|$ ise aynıdır. Bu, gerçek $f$ için geçerlidir, ama bazı karmaşık $f$'ler için geçerli değildir.
2. İkinci sinyalin dönüşümü birincininkinin $(-1)^k$ katıdır, dolayısıyla modüller eşittir.
3. $\frac{1}{\sqrt{4000}} = 0.0158$ s, yaklaşık $16$ ms.
:::

::: answer chk:tfrq-stft
1. $\lVert f \rVert^2 \lVert g \rVert^2 = 4$.
2. Ortogonal, yani $\langle g, h \rangle = 0$ olan iki pencere; örneğin çift fonksiyon olan bir pencere ile tek fonksiyon olan bir pencere.
3. $\frac{1}{4\pi \cdot 0.005} = 15.9$ Hz.
:::

::: answer chk:tfrq-discrete
1. Her birinde $4$ sayı olan $8$ parça, yani $32$.
2. Evet, $C = 1$ ile. Ama parçalar örtüşmez, dolayısıyla tablodaki bir değişiklik parçaların sınırlarında sıçramalar verir.
3. $\Phi(-x) = -\Phi x$'in modülleri $\Phi x$'inkilerle aynıdır.
:::

::: answer chk:tfrq-frames
1. Evet. Karelerin toplamı $2x^2 + y^2$'dir, dolayısıyla en iyi sınırlar $1$ ve $2$'dir ve çatı sıkı değildir.
2. $\tilde\varphi_n = \frac12 \varphi_n$.
3. Çarpan $\frac{11 - 9}{11 + 9} = \frac{1}{10}$'dur, dolayısıyla $6$ adım.
:::

::: answer chk:tfrq-gabor
1. Her yerde üç taşınmış pencere örtüşür, dolayısıyla $G = 3$'tür. Çatı $A = \frac3b$ ile sıkıdır.
2. $200$ zaman ve $2$ frekans, dolayısıyla yaklaşık $400$. Burada $ab = \frac12$'dir ve kutunun alanı $200$'dür.
3. Bir Gauss fonksiyonu hiçbir sınırlı aralığın dışında $0$ değildir.
:::

::: answer chk:tfrq-balian-low
1. $\sin 200\pi = 0$ olduğundan $\frac{100}{\pi^2} = 10.13$.
2. Orada $ab = \frac12$'dir ve sistem bir sıkı çatıdır, ama bir ortonormal taban değildir.
3. $\langle u, v \rangle$ için Parseval özdeşliğinde.
:::

::: answer chk:tfrq-mdct
1. $w[0] = w[1]$ ve $2w[0]^2 = 1$'dir, dolayısıyla $w[0] = \pm\frac{1}{\sqrt2}$.
2. $(M + 1) N$. $N$ kadarlık fazlalık iki uçtan gelir.
3. Atılan enerji $478 - 7.072^2 - 20.038^2 = 26.5$'tir, dolayısıyla norm $5.14$'tür.
:::

::: answer chk:tfrq-chirp
1. $f = \frac12 \cos(2\pi \cdot 105 t) + \frac12 \cos(2\pi \cdot 95 t)$'dir, dolayısıyla $f_+ = \cos(10\pi t) \, e^{200\pi i t}$'dir. Anlık frekans, $\cos(10\pi t) \ne 0$ olan her yerde $100$ Hz'dir.
2. $\sigma = \frac{1}{\sqrt{400\pi}} = 28.2$ ms olan Gauss penceresi için.
3. $u$ için integralin içindeki çarpım, $f$'nin $x - x_0$'daki çarpımının $e^{2\pi i \xi_0 s}$ katıdır. Çarpan $\xi$'yi $\xi - \xi_0$'a taşır.
:::

## Çözümler

::: solution exr:tfrq-count
$m$ numaralı parça $64m + 255$ numaralı örnekte biter ve bu en çok $7999$ olmalıdır. Demek ki $m \le 121$'dir ve $122$ parça vardır. Frekansların arası $\frac{8000}{256} = 31.25$ Hz'dir.
:::

::: solution exr:tfrq-tone-window
Burada $d = 10$ Hz'dir, dolayısıyla @eq:tfrq-tones, $\sigma > \frac{1}{20\pi} = 15.9$ ms gerektirir. Bu sınırda frekanstaki yayılım $\frac{1}{4\pi\sigma} = 5$ Hz'dir, yani tonların arasındaki uzaklığın yarısıdır. Kutunun yarı kenarları $15.9$ ms ve $5$ Hz'dir.
:::

::: solution exr:tfrq-mercedes
$f = (x, y)$'nin katsayıları $x$ ve $-\frac x2 \pm \frac{\sqrt3}{2} y$'dir. Son ikisinin karelerinin toplamı $\frac{x^2}{2} + \frac{3y^2}{2}$'dir, dolayısıyla üçünün toplamı $\frac32 (x^2 + y^2)$'dir. $f = (2, 1)$ için katsayılar $2$ ve $-1 \pm \frac{\sqrt3}{2}$'dir ve @eq:tfrq-tight gereğince şu geçerlidir:
$$ (2, 1) = \frac43 \varphi_1 + \frac{\sqrt3 - 2}{3} \varphi_2 - \frac{\sqrt3 + 2}{3} \varphi_3 . $$
Kontrol: birinci bileşen $\frac43 + \frac{2}{3} = 2$, ikincisi $\frac{\sqrt3}{2} \cdot \frac{2\sqrt3}{3} = 1$'dir.
:::

::: solution exr:tfrq-overlap-add
Ters ayrık dönüşüm $0 \le j < N$ için $x_m[j] = x[j + mH] \, w[j]$ verir ve öbür $j$'ler için iki taraf da $0$'dır. $j = n - mH$ ile şu geçerlidir:
$$ \sum_{m} v[n - mH] \, x_m[n - mH] = \sum_{m} v[n - mH] \, w[n - mH] \, x[n] = C \, x[n] . $$
$H > N$ için bazı $n$'ler hiçbir parçada değildir. O zaman @eq:tfrq-cola toplamı orada $0$'dır, dolayısıyla $C \ne 0$ ile koşul zaten $H \le N$'yi zorunlu kılar.
:::

::: solution exr:tfrq-hann-third
Her yerde, açıları $j = 0, 1, 2$ için $\alpha_j = \theta + \frac{2\pi j}{3}$ olan üç pencere örtüşür. $\cos \alpha_j$'lerin ve $\cos 2\alpha_j$'lerin toplamları $0$'dır, çünkü $e^{2\pi i j/3}$'lerin ve $e^{4\pi i j/3}$'lerin toplamları $0$'dır. Demek ki pencerelerin toplamı $3 \cdot \frac12 = \frac32$'dir ve @eq:tfrq-hann-square gereğince karelerin toplamı $3 \cdot \frac38 = \frac98$'dir. $H = \frac N2$ için açılar $\theta$ ve $\theta + \pi$'dir. Pencerelerin toplamı hâlâ sabittir ve $1$'e eşittir, ama $\cos 2\alpha_j$ terimleri birbirini götürmez ve karelerin toplamı $\frac34 + \frac14 \cos 2\theta$'dır.
:::

::: solution exr:tfrq-three-vectors
Karelerin toplamı $x^2 + (x + y)^2 + (x - y)^2 = 3x^2 + 2y^2$'dir. Demek ki $\Phi^* \Phi$, elemanları $3$ ve $2$ olan köşegen bir matristir. En iyi sınırlar $2$ ve $3$'tür, dual çatı ise $(\frac13, 0)$, $(\frac13, \frac12)$, $(\frac13, -\frac12)$'dir.
:::

::: solution exr:tfrq-triangle-window
Desteğin uzunluğu $2 = \frac1b$'dir. $0 \le t \le 1$ için $0$ ve $1$'deki pencereler sıfırdan farklıdır, dolayısıyla $1$ periyoduyla devam ettirilmek üzere $G(t) = (1 - t)^2 + t^2$'dir. Bu, $\frac12$ ($t = \frac12$'de) ile $1$ arasındadır. Demek ki en iyi sınırlar $A = \frac{1}{2b} = 1$ ve $B = \frac1b = 2$'dir. Dual pencere $\tilde g = \frac{g}{2G}$, yani $|t| \le 1$ için $\frac{1 - |t|}{2(1 - |t|)^2 + 2t^2}$'dir.
:::

::: solution exr:tfrq-density
Tonelli teoremi gereğince $\int_0^a G(t) \, dt = \sum_n \int_0^a |g(t - na)|^2 \, dt = \lVert g \rVert^2$'dir. Teorem hemen her yerde $bA \le G \le bB$ verir ve $[0, a]$ üzerinde integral almak $abA \le \lVert g \rVert^2 \le abB$ verir. Bir ortonormal taban için $A = B = 1$ ve $\lVert g \rVert = 1$'dir, dolayısıyla $ab = 1$'dir.
:::

::: solution exr:tfrq-envelope
$\hat f(\xi) = \frac12 \hat u(\xi - \nu) + \frac12 \hat u(\xi + \nu)$'dür. $\xi > 0$ için ikinci terim $0$'dır, çünkü $\xi + \nu > \nu$'dür. $\xi < 0$ için birincisi $0$'dır. Demek ki $f_+$'nın, $\xi > 0$ için $2\hat f(\xi)$ ve $\xi < 0$ için $0$ olan dönüşümü hemen her yerde $\hat u(\xi - \nu)$'dür. Bu, $u(t) e^{2\pi i \nu t}$'nin dönüşümüdür. $u$ gerçek ve pürüzsüz olduğundan @eq:tfrq-instantaneous, $u(t) \ne 0$ olan her yerde $\nu_f(t) = \nu$ verir.
:::

::: solution exr:tfrq-sine-window
$\alpha_n = \frac{\pi(n + 1/2)}{2N}$ ile $\alpha_{2N-1-n} = \pi - \alpha_n$'dir, dolayısıyla $w[2N - 1 - n] = w[n]$'dir. Ayrıca $\alpha_{n+N} = \alpha_n + \frac\pi2$'dir, dolayısıyla $w[n + N] = \cos \alpha_n$'dir ve karelerin toplamı $1$'dir.

Genel durum için $0 \le n < N$ olmak üzere $w[n] = \sin \beta[n]$ alın ve bunu simetriyle devam ettirin. O zaman $w[n + N] = w[N - 1 - n] = \sin \beta[N - 1 - n]$'dir. $\beta$ üzerindeki koşul gereğince bu, $\cos \beta[n]$'dir ve karelerin toplamı $1$'dir. $\beta[n] = \alpha_n$ sayıları sinüs penceresini verir.
:::

::: solution exr:tfrq-frame-algorithm
$T = \Phi^* \Phi$, $R = I - \frac{2}{A + B} T$ ve $\rho = \frac{B - A}{B + A}$ olsun. $h = Tu$ olduğundan bir adım $u - u_{k+1} = u - u_k - \frac{2}{A + B} T(u - u_k) = R (u - u_k)$ verir. @eq:tfrq-frame gereğince $\langle f, Rf \rangle$, $(1 - \frac{2B}{A + B}) \lVert f \rVert^2 = -\rho \lVert f \rVert^2$ ile $\rho \lVert f \rVert^2$ arasındadır. $R$ operatörü öz-eşleniktir, dolayısıyla @prop:sptr-numerical-norm gereğince $\lVert R \rVert \le \rho$'dur. $u_0 = 0$ ile $\lVert u - u_K \rVert = \lVert R^K u \rVert \le \rho^K \lVert u \rVert$ elde ederiz. $A = B$ olan bir sıkı çatı için $\rho = 0$'dır ve bir adım çözümü tam olarak verir. Bir adım her $h$ için çözümü tam olarak veriyorsa $R = 0$'dır, dolayısıyla $T = \frac{A + B}{2} I$'dır ve çatı sıkıdır.
:::

::: solution exr:tfrq-chirp
@eq:tfrq-chirp-stft gereğince, $\eta = \xi - cx$ ile, $k(s) = e^{-\pi z s^2}$ ve $z = \frac{1}{4\pi\sigma^2} - ic$ için $|V_{g_\sigma} f| = (2\pi\sigma^2)^{-1/4} |\hat k(\eta)|$'dir. @exr:tdis-chirp gereğince $\hat k(\eta) = z^{-1/2} e^{-\pi \eta^2/z}$'dir, dolayısıyla $|\hat k(\eta)|^2$, $e^{-2\pi \eta^2 \operatorname{Re}(1/z)}$'nin bir katıdır. $p = \frac{1}{4\pi\sigma^2}$ ile $\operatorname{Re} \frac1z = \frac{p}{p^2 + c^2}$'dir. Bu, varyansı şu olan bir normal dağılım biçimidir:
$$ \frac{1}{4\pi \operatorname{Re}(1/z)} = \frac{p}{4\pi} + \frac{c^2}{4\pi p} = \frac{1}{16\pi^2\sigma^2} + c^2 \sigma^2 . $$
$\eta$ üzerinden integrali Plancherel teoremi gereğince $\int |g_\sigma|^2 = 1$'dir, dolayısıyla yoğunluğun kendisidir.

Sabit tutulan bir $\xi$'de $\eta = \xi - cx$ değişkeninin $x$'e göre eğimi $-c$'dir. Demek ki $x$'teki standart sapma, sırtınkinin $|c|$'ye bölümüdür, yani $\frac{1}{16\pi^2 c^2 \sigma^2} + \sigma^2$'nin köküdür. Aynı $\sigma^2 = \frac{1}{4\pi|c|}$ için, $\frac{1}{\sqrt{2\pi|c|}}$ değeriyle, en küçüktür.
:::

::: solution exr:tfrq-marginals
$x$'i sabit tutalım. $k(s) = f(x + \frac s2) \overline{f(x - \frac s2)}$ fonksiyonu $\mathcal{S}(\mathbb{R})$'dedir ve $W_f(x, \cdot) = \hat k$'dir. Ters çevirme teoremi (@thm:ftr-inversion) gereğince $\int \hat k(\eta) \, d\eta = k(0) = |f(x)|^2$'dir.

İkinci marjinal için $y$ ve $s$ üzerinden iki katlı integralde $u = y + \frac s2$, $v = y - \frac s2$ yerine koymasını yapın. Determinantın mutlak değeri $1$'dir ve $s = u - v$'dir. $|f(u)| |f(v)|$'nin integrali sonludur, dolayısıyla Fubini teoremi gereğince şu geçerlidir:
$$ \int_{\mathbb{R}} W_f(y, \xi) \, dy = \iint f(u) \, \overline{f(v)} \, e^{-2\pi i (u - v) \xi} \, du \, dv = \hat f(\xi) \, \overline{\hat f(\xi)} . $$
Birinci marjinalin $x$ üzerinden integrali $\lVert f \rVert^2$ verir.
:::

::: solution exr:tfrq-unit-tight
$e_1, \dots, e_d$ standart taban olsun. Her $e_i$ için çatı formülü $Ad = \sum_i \sum_j |\langle \varphi_j, e_i \rangle|^2 = \sum_j \lVert \varphi_j \rVert^2 = n$ verir. $f = \varphi_i$ için $\sum_j |\langle \varphi_j, \varphi_i \rangle|^2 = \frac nd$ verir ve $i$ üzerinden toplam $\frac{n^2}{d}$'dir.

Genel olarak $T = \Phi^* \Phi$'nin özdeğerleri $\lambda_1, \dots, \lambda_d \ge 0$ olsun. O zaman $\sum_i \lambda_i = \operatorname{tr} T = \operatorname{tr} \Phi\Phi^* = n$ ve $\sum_{i, j} |\langle \varphi_i, \varphi_j \rangle|^2 = \operatorname{tr} (\Phi\Phi^*)^2 = \operatorname{tr} T^2 = \sum_i \lambda_i^2$'dir. Cauchy-Schwarz eşitsizliği gereğince bu, en az $\frac1d \big( \sum_i \lambda_i \big)^2 = \frac{n^2}{d}$'dir. Eşitlik ancak ve ancak bütün $\lambda_i$'ler eşitse, yani sıkı çatılar için sağlanır.
:::

::: hint exr:tfrq-painless-report
$t \le a$ için $g(t) = \sin \big( \frac\pi2 \nu(\frac t\lambda) \big)$, $t \ge a$ için $g(t) = \cos \big( \frac\pi2 \nu(\frac{t - a}{\lambda}) \big)$ alın. $\lambda \le a$ olduğundan her yerde en çok iki taşınmış pencere örtüşür ve orada kareler aynı açının $\sin^2$'si ve $\cos^2$'sidir. Demek ki $G = 1$ ve $A = \frac1b$'dir. $t = \lambda$ yakınında ve $t = a$ yakınında pencere sabittir, çünkü $\nu$ sabittir; dolayısıyla parçalar pürüzsüzce birleşir. $ab \to 1$ iken $\lambda \to 0$ olur, yanlar dikleşir ve pencere bir kutuya yakınsar.
:::

::: hint exr:tfrq-hudson
1. Bu $g$ için $W_g$ fonksiyonu her yerde pozitiftir. $W_f \ge 0$ ise ve $W_f$'nin hemen her yerde $0$ olduğu doğru değilse @eq:tfrq-smoothing eşitliğinin sağ tarafı pozitiftir.
2. Kareye tamamlayın: $V_g f(x, \xi) = e^{-\pi x^2} F(x - i\xi)$. Cauchy-Schwarz eşitsizliğiyle bu, $|F(z)| \le C e^{\pi (\operatorname{Re} z)^2}$ verir, dolayısıyla mertebe en çok $2$'dir.
3. Sıfırı olmayan ve mertebesi en çok $2$ olan bir tam fonksiyon, derecesi en çok $2$ olan bir $q$ polinomuyla $e^q$'dur. Sanal eksen üzerinde $F(-i\xi)$, $f(t) e^{-\pi t^2}$'nin dönüşümüdür, dolayısıyla $|\xi| \to \infty$ iken $0$'a yakınsar. Demek ki $q(-i\xi)$'nin, gerçek kısmı negatif olan bir ikinci dereceden parçası vardır. Ters dönüşüm $f(t) e^{-\pi t^2}$'nin bir Gauss fonksiyonu olduğunu gösterir ve $f \in L^2(\mathbb{R})$, $\operatorname{Re} \alpha > 0$ verir.
:::

::: solution exr:tfrq-compute
Sonuç rastgele sayılara bağlıdır. $s \leftarrow 1\,664\,525 s + 1\,013\,904\,223 \bmod 2^{32}$ üreteci, $\frac{s}{2^{31}} - 1$ değerleri ve $1, \dots, 10$ tohumlarıyla `timefreq` paketinin testleri şunu verir:
$$ 0.0062, \ 0.1357, \ 0.1831, \ 0.0014, \ 0.1600, \ 0.2531, \ 0.1978, \ 0.2511, \ 0.2336, \ 0.0017 . $$
$1$, $4$ ve $10$ tohumlu çalıştırmalar $\pm x$'e yaklaşır, öbür yedisi yanlış bir kayıtta durur. Hiçbir çalıştırmada hata yükselmez.
:::

::: solution exr:tfrq-lean
$\sqrt3$'ün karesi $3$'tür, gerisi bir polinom özdeşliğidir.

```lean
import Mathlib.Analysis.Real.Sqrt
import Mathlib.Tactic.LinearCombination

example (x y : ℝ) :
    x ^ 2 + (-x / 2 + √3 / 2 * y) ^ 2 + (-x / 2 - √3 / 2 * y) ^ 2
      = 3 / 2 * (x ^ 2 + y ^ 2) := by
  have h : √3 ^ 2 = (3 : ℝ) := Real.sq_sqrt (by norm_num)
  linear_combination y ^ 2 / 2 * h
```
:::
