---
title: "Çözümler"
source: content/N9-partial-differential-equations/10-conservation-laws/solutions.md
source_hash: "14a55c5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pcs-opening
1. Dolu bir kuyruğun değeri $u = 1$, hızı $1 - 2u = -1$'dir. Sinyal, bir arabanın boş bir yolda gittiği kadar hızlı, geriye doğru ilerler.
2. $g' = \frac14 \cos x$'in en büyük değeri $\frac14$'tür. Demek ki $T = \frac{1}{2 \cdot 1/4} = 2$'dir.
3. $w(x, t) = v(x - ct, t) + c$ olsun. O zaman $w_t = v_t - cv_x$ ve $ww_x = (v + c)v_x$'tir. Toplam $v_t + vv_x = 0$'dır.
:::

::: answer chk:pcs-integral
1. $\frac12 u^2$ için hız $\frac{2 - 1}{2} = \frac12$'dir. $u^3$ için $\frac{8 + 1}{2 + 1} = 3$'tür.
2. Bütün $u_-$ ve $u_+$ için yalnızca $s = b$. Sıçrama, @ex:pfo-jump örneğindeki gibi, karakteristiklerle birlikte hareket eder.
3. Evet. $\frac12 = \frac{0 + 1}{2}$ hızı doğrudur ve veriler alınır. Sonraki kısım, bunun istediğimiz çözüm olmadığını gösterir.
:::

::: answer chk:pcs-nonunique
1. $f'(u) = e^u$'dur, dolayısıyla $\varphi(\xi) = \log \xi$ olur. Yelpaze $x \le t$ için $u = 0$, $t \le x \le et$ için $u = \log \frac xt$ ve $x \ge et$ için $u = 1$'dir.
2. Bütün sıçramalara, çünkü $f'(u_-) = s = f'(u_+) = b$'dir. Karakteristikler sıçramaya paraleldir.
3. Yelpaze süreklidir ve denklemi çözer. Kenarının hızı $c < \frac{1 + c}{2}$'dir, dolayısıyla sıçrama onun sağında kalır. Sıçramanın hızı $c$ ile $1$'in ortalamasıdır. $x \le 0$ ve $x \ge t$ için $u = g$ olduğundan veriler alınır.
:::

::: answer chk:pcs-entropy
1. $Q(u, 0) = \operatorname{sgn}(u) \cdot \frac12 u^2 = \frac12 u|u|$.
2. Hepsi. @prop:pfo-integrated gereğince bunlar hemen her yerde $u = g(x - bt)$'dir. Verileri, $g$'ye sınırlı bir aralık üzerinde uygulanan @prop:lsp-translation gereğince, @eq:pcs-data içindeki gibi alırlar. O zaman $|u - k|$, $|g - k|$ verileriyle çözümdür ve $Q(u, k) = b|u - k|$'dir. Demek ki @eq:pcs-entropy eşitlikle sağlanır.
3. $(0, 0)$'dan $(1, 0)$'a kiriş eksendir ve $k(1 - k) \ge 0$'dır. Hız $0$'dır. Bu, kırmızı ışıktaki bir kuyruğun önüdür.
:::

::: answer chk:pcs-contraction
1. Burada $M = 1$'dir. @eq:pcs-contraction gereğince $|x| < 1 - t$, $0 < t < 1$ üçgeninde hemen her yerde eşittirler.
2. Şoklar $\frac t2$ ve $d + \frac t2$'dedir. Demek ki integral bütün zamanlarda $d$'dir ve teoremdeki $1$ sabiti iyileştirilemez.
3. Adım 1'de. Orada $k = v(y, s)$, $v$'nin bütün değerlerini alır.
:::

::: answer chk:pcs-lax-oleinik
1. $A = \frac{(x - y)^2}{2t} + \frac{y^2}{2}$'nin minimum noktası $y = \frac{x}{1 + t}$'dir. Demek ki $u = \frac{x - y}{t} = \frac{x}{1 + t}$ ve $u_x = \frac{1}{1 + t} < \frac1t$'dir. Bu $g$ sınırlı değildir, ama hesap aynıdır.
2. $G(y) = \min(y, 0)$. $y \ge 0$ için en iyi değer, $x \ge 0$ ise, $y = x$'te $0$'dır. $y \le 0$ için, $x \le t$ ise, $y = x - t$'de $x - \frac t2$'dir. Demek ki $U = \min(0, x - \frac t2)$'dir ve $x = \frac t2$ doğrusu üzerinde iki minimum noktası vardır.
3. $f$'nin dışbükeyliği $r_\varepsilon \ge 0$ verir. @eq:pcs-one-sided sınırı, $-r_\varepsilon \eta''(u_\varepsilon)(u_\varepsilon)_x\psi$ teriminde $(u_\varepsilon)_x \le \frac{1}{\theta t_0}$ için kullanılır. $u$'nun düştüğü yerde bu terim pozitiftir ve zararı yoktur.
:::

::: answer chk:pcs-riemann
1. $f' = 4u^3$ kesin artan olduğundan $f(u) = u^4$ bizim anlamımızda kesin dışbükeydir. $1$'den $0$'a, hızı $1$ olan bir şok vardır. $0$'dan $1$'e, $0 \le x \le 4t$ için $u = (\frac{x}{4t})^{1/3}$ yelpazesi vardır.
2. $\sqrt{2/t} = \frac12$, $t = 8$ verir.
3. Şok $\sqrt{16} = 4$'tedir. $0 < x < 4$ için $\frac xt$ değeri $y = 0$'dan, $x > 4$ ve $x < 0$ için değer $y = x$'ten gelir. $g$'nin $(0, 4)$ üzerindeki bütün değerleri kaybolmuştur; $g = 1$ olan aralığın tamamı da bunların arasındadır. Geriye yalnızca $1$ alanı kalır.
:::

::: answer chk:pcs-burgers
1. Hız $0$'dır. $\varepsilon w' = \frac12 (w^2 - 4)$ gerekir, dolayısıyla $w(\xi) = -2\tanh \frac{\xi}{\varepsilon}$'dur. Gerçekten $\varepsilon w' = -2(1 - \tanh^2 \frac\xi\varepsilon) = \frac12 (w^2 - 4)$'tür.
2. $E = e^{(t/4 - x/2)/\varepsilon}$ olsun. O zaman $\phi_x = -\frac{E}{2\varepsilon}$ ve $u^\varepsilon = \frac{E}{1 + E} = \frac{1}{1 + e^{(x - t/2)/(2\varepsilon)}}$ olur; bu, @eq:pcs-traveling ilerleyen dalgasıdır.
3. Küçük $r$ için @eq:pcs-laplace-lower içinde bir $\kappa > 0$ yoktur, çünkü ikinci minimum noktasında $A - A_0 = 0$'dır. İki nokta da ağırlığın bir parçasını korur.
:::

::: answer chk:pcs-godunov
1. $F(1, 1) = \frac12$, $F(1, 0) = \max(\frac12, 0) = \frac12$ ve $F(0, 0) = 0$'dır. Sıçramanın sağındaki hücre $0 - \frac12 (0 - \frac12) = \frac14$ değerini alır ve öteki bütün değerler aynı kalır. Miktar $\frac14 h = \frac12 \tau$ kadar büyümüştür; doğru miktar budur.
2. $F(-1, 1) = f(0) = 0$'dır, çünkü yelpazenin $x = 0$'daki değeri $0$'dır. $F(1, -1) = \frac12$'dir, çünkü şok yerinde durur ve iki yanda da akı $\frac12$'dir.
3. 1\. madde. Veriler $0$ ile $1$ arasındaysa bütün değerler de öyledir. 2. madde bu sınırların arasındaki salınımları da dışlar.
:::

## Çözümler

::: solution exr:pcs-first-shock
Veriler alçalır, dolayısıyla hızı $\frac{3 + 1}{2} = 2$ olan bir şok vardır: $x < 2t$ için $u = 3$ ve $x > 2t$ için $u = 1$. $(1.9, 1)$ noktası $x = 2$'nin solundadır, dolayısıyla $u = 3$'tür.
:::

::: solution exr:pcs-first-fan
Veriler yükselir, dolayısıyla bir yelpaze vardır: $x \le 0$ için $u = 0$, $0 \le x \le 2t$ için $u = \frac xt$ ve $x \ge 2t$ için $u = 2$. $x = 1$'deki değer $t \le \frac12$ için $2$, $t \ge \frac12$ için $\frac1t$'dir.
:::

::: solution exr:pcs-queue
Gelen arabaların yoğunluğu, dolu kuyruğun yoğunluğu birim alındığında, $\alpha = \frac{30}{150} = 0.2$'dir. Kuyruğun sonunun hızı, boş bir yoldaki hız birim alındığında, $-0.2$'dir. Bu, geriye doğru $12$ km/sa'tir. Bir dakika sonra kuyruğun uzunluğu $\frac{12}{60} = 0.2$ km'dir ve içinde $150 \cdot 0.2 = 30$ araba vardır.

Kontrol: arabalar $(1 - 0.2) \cdot 60 = 48$ km/sa hızla gelir, dolayısıyla bir noktadan saatte $30 \cdot 48 = 1440$ araba, yani dakikada $24$ araba geçer. $0.2$ km'nin üzerinde başlangıçta $6$ araba vardı. Toplam $30$'dur.
:::

::: solution exr:pcs-two-fluxes
Dışbükey $\frac12 u^2$ akısı için yukarı sıçramaya izin verilmez ve çözüm, $0 \le x \le t$ için $u = \frac xt$ yelpazesidir. İçbükey akı için yukarı bir sıçrama bir şoktur. Hızı $\frac{f(1) - f(0)}{1} = 0$'dır, dolayısıyla bütün zamanlar için $u = g$'dir. $x > 0$'daki arabalar bir kuyrukta durur ve hareket edemez; arkalarında yol boştur.
:::

::: solution exr:pcs-standing
$\psi$ tanımdaki gibi olsun. Her $x \ne 0$ için $u(x, t) = g(x)$ değeri $t$'ye bağlı değildir, dolayısıyla $\int_0^\infty u\psi_t \, dt = -g(x)\psi(x, 0)$ olur. Bu, verileri içeren integrali götürür. Öteki terim için önce $x$ üzerinden integral alırız:
$$ \iint f(u)\psi_x \, dx \, dt = \int_0^\infty \big( f(u_-)\psi(0, t) - f(u_+)\psi(0, t) \big) \, dt = \big( f(u_-) - f(u_+) \big) \int_0^\infty \psi(0, t) \, dt . $$
Bu, bütün $\psi$'ler için ancak ve ancak $f(u_-) = f(u_+)$ ise $0$'dır.
:::

::: solution exr:pcs-other-law
Korunan nicelik $\frac12 u^2$, akısı $\frac13 u^3$'tür. Sıçramanın iki yanı arasındaki denge $s[\frac12 u^2] = [\frac13 u^3]$'tür, dolayısıyla şu elde edilir:
$$ s = \frac23 \cdot \frac{u_+^3 - u_-^3}{u_+^2 - u_-^2} = \frac23 \cdot \frac{u_-^2 + u_-u_+ + u_+^2}{u_- + u_+} \qquad (u_+ \ne -u_-) . $$
$u_+ = -u_- \ne 0$ için hiçbir hız mümkün değildir. $1$'den $0$'a bu $\frac23$'tür, Burgers denklemi için ise $\frac12$'dir.
:::

::: solution exr:pcs-green-light
Akı kesin içbükeydir ve sıçrama aşağı doğrudur, dolayısıyla @thm:pcs-riemann gereğince bir yelpaze vardır. $u$ değerinin hızı $1 - 2u = \frac xt$'dir. Demek ki $x \le -t$ için $u = 1$, $-t \le x \le t$ için $u = \frac12 (1 - \frac xt)$ ve $x \ge t$ için $u = 0$'dır.

$-d$'deki araba, yelpazenin kenarının vardığı $t = d$ anına kadar durur. Ondan sonra hızı $1 - u$'dur, dolayısıyla şu elde edilir:
$$ x'(t) = \tfrac12 \Big( 1 + \frac{x}{t} \Big) , \qquad x(d) = -d . $$
$x = ty$ olsun. O zaman $ty' = \frac12 (1 - y)$'dir, dolayısıyla $1 - y = Ct^{-1/2}$ olur. $t = d$'de $y = -1$'dir, dolayısıyla $C = 2\sqrt d$ ve $x = t - 2\sqrt{dt}$ olur. Araba ışığı $\sqrt t = 2\sqrt d$ olduğunda, $t = 4d$'de geçer.
:::

::: solution exr:pcs-join
Şoklar $x = \frac{u_1 + u_2}{2} t$ ve $x = d + \frac{u_2 + u_3}{2} t$'dir. $\frac{u_1 - u_3}{2} t = d$ olduğunda buluşurlar, dolayısıyla şu elde edilir:
$$ t_* = \frac{2d}{u_1 - u_3} , \qquad x_* = \frac{(u_1 + u_2) \, d}{u_1 - u_3} . $$
Zaman $u_2$'ye bağlı değildir, yalnızca yer bağlıdır. $t_*$'a kadar şokların arasındaki değerler $u_1$, $u_2$, $u_3$'tür. Ondan sonra $u_1$'den $u_3$'e bir tek şok vardır: $x = x_* + \frac{u_1 + u_3}{2}(t - t_*)$. Bütün sıçramalar aşağı doğrudur, dolayısıyla bu, entropi çözümüdür. $u = 2, 1, 0$ ve $d = 1$ için bu, @ex:pcs-merge örneğidir.
:::

::: solution exr:pcs-four-pieces
Üç sıçrama vardır. $0$'dan $-a$'ya hız $-\frac a2$, $-a$'dan $a$'ya $0$, $a$'dan $0$'a $\frac a2$'dir. Bunlar üç doğrunun hızlarıdır. @thm:pcs-rankine-hugoniot gereğince integral denklemi, $t > 0$ üzerinde her doğrunun yakınındaki test fonksiyonları için, dolayısıyla küçük destekli bütün test fonksiyonları için sağlanır. Her test fonksiyonu böyle fonksiyonların sonlu bir toplamıdır. $\int |u(x, t)| \, dx = a^2t \to 0$ olduğundan veriler alınır. Demek ki $u$, @lem:pcs-start gereğince bir integral çözümüdür. $x = \pm\frac{at}{2}$'deki sıçramalar aşağı doğrudur. $x = 0$'daki sıçrama $-a$'dan $a$'ya yukarı doğrudur ve ona izin verilmez. @cor:pcs-unique gereğince entropi çözümü $0$'dır.
:::

::: solution exr:pcs-energy
1. $|u| \le B$ olsun. Sabit tutulan $u$ için $\int_{-B}^B |u - k| \, dk = \frac12 (u + B)^2 + \frac12 (B - u)^2 = u^2 + B^2$ ve şu elde edilir:
$$ \int_{-B}^B Q(u, k) \, dk = \int_{-B}^u \tfrac12 (u^2 - k^2) \, dk - \int_u^B \tfrac12 (u^2 - k^2) \, dk = \tfrac23 u^3 . $$
@eq:pcs-entropy eşitsizliğinin $k$ üzerinden $-B$'den $B$'ye integralini alır ve integrallerin sırasını değiştiririz. Sonuç $\iint \big( (u^2 + B^2)\psi_t + \frac23 u^3\psi_x \big) \ge 0$'dır. $B^2$ sabitinin katkısı $0$'dır. $2$'ye bölmek iddiayı verir.
2. $\eta = \frac12 u^2$ ve $q = \frac13 u^3$ olsun. @ex:pcs-entropy-loss örneğindeki gibi, birim zamandaki kayıp, $s = \frac12 (u_- + u_+)$ ile, $q(u_-) - q(u_+) - s\big( \eta(u_-) - \eta(u_+) \big)$'dır. Bu şudur:
$$ (u_- - u_+) \Big( \frac{u_-^2 + u_-u_+ + u_+^2}{3} - \frac{(u_- + u_+)^2}{4} \Big) = \frac{(u_- - u_+)^3}{12} . $$
$t > 2$ için @ex:pcs-box içinde enerji $\int_0^{\sqrt{2t}} \frac{x^2}{2t^2} \, dx = \frac{(2t)^{3/2}}{6t^2} = \frac{\sqrt2}{3} t^{-1/2}$'dir. $\frac{\sqrt2}{6} t^{-3/2}$ hızıyla düşer. Sıçrama $\sqrt{2/t}$'dir ve $\frac{1}{12} (2/t)^{3/2} = \frac{\sqrt2}{6} t^{-3/2}$'dir.
:::

::: solution exr:pcs-decay-proof
$t > 0$, $x \notin N_t$ ve $w = u(x, t)$ olsun. $w > 0$ olsun. @eq:pcs-one-sided gereğince $N_t$'nin dışındaki her $y < x$, $u(y, t) \ge w - \frac{x - y}{\theta t}$'yi sağlar. Sağ taraf $x - \theta tw < y < x$ için pozitiftir ve bu aralık üzerindeki integrali $\frac12 \theta tw^2$'dir. Demek ki şu geçerlidir:
$$ \tfrac12 \theta tw^2 \le \int_{-\infty}^\infty |u(y, t)| \, dy . $$
$w < 0$ ise, $x < y < x + \theta t|w|$ için $u(y, t) \le w + \frac{y - x}{\theta t}$'yi kullanır ve aynısını elde ederiz. Hemen her $t$ için, $v = 0$ ve $h = 0$ ile @eq:pcs-l1, integrali $\int |g| \, dy$ ile sınırlar. Bu, hemen her $t$ için @eq:pcs-decay eşitsizliğini ispatlar.

Başka herhangi bir $t$ için, böyle $t_j \to t$ zamanları alırız. $x \notin N_t$ olsun. $x_j \notin N_{t_j}$ ve $u(x_j, t_j) \to u(x, t)$ olan $x_j \to x$ noktalarına ihtiyacımız var. $x_j \to x$ olan herhangi $x_j \notin N_{t_j}$ noktaları işe yarar. $y(x_j, t_j)$ minimum noktaları sınırlıdır (@thm:phj-hopf-lax) ve $A$'nın sürekliliği gereğince bunların her limiti $(x, t)$ için bir minimum noktasıdır. Bunlardan yalnızca bir tane vardır, dolayısıyla $y(x_j, t_j) \to y(x, t)$ olur ve @eq:pcs-lax-oleinik iddiayı verir.
:::

::: solution exr:pcs-cole-hopf-proof
Adım 1, ısı denklemi. $\phi_0 = e^{-G/(2\varepsilon)}$ olsun. $|G(x)| \le B|x|$ olduğundan, her $a > 0$ için $|\phi_0(x)| \le e^{B|x|/(2\varepsilon)} \le A_1e^{ax^2}$ olan bir $A_1$ sayısı vardır. Demek ki @thm:pht-cauchy, $v_t = v_{xx}$'in $\phi_0$ verileriyle $0 < t < T_a$ üzerinde bir $v$ çözümünü verir ve $a \to 0$ iken $T_a \to \infty$ olur. $\phi(x, t) = v(x, \varepsilon t)$ olsun. O zaman $\phi_t = \varepsilon\phi_{xx}$'tir ve şu elde edilir:
$$ \phi(x, t) = \frac{1}{\sqrt{4\pi\varepsilon t}} \int_{-\infty}^\infty e^{-(x - y)^2/(4\varepsilon t)} e^{-G(y)/(2\varepsilon)} \, dy = \frac{1}{\sqrt{4\pi\varepsilon t}} \int_{-\infty}^\infty e^{-A(y; x, t)/(2\varepsilon)} \, dy . $$
Bu, her mertebeden türevleri olan pozitif bir fonksiyondur. $x$'e göre türev integralin altında alınabilir. $-\frac{x - y}{2\varepsilon t}$ çarpanını getirir, dolayısıyla $-2\varepsilon \frac{\phi_x}{\phi}$, @eq:pcs-cole-hopf-solution fonksiyonudur.

Adım 2, denklem. $U = -2\varepsilon \log \phi$ olsun. @eq:pcs-cole-hopf denkleminden önceki hesap $U_t + \frac12 (U_x)^2 = \varepsilon U_{xx}$ olduğunu gösterir. $x$'e göre türev alırız. $u^\varepsilon = U_x$ için bu, @eq:pcs-viscous-burgers denklemidir.

Adım 3, bir ortalama. $e^{-A(y; x, t)/(2\varepsilon)}$ fonksiyonu $y$'ye göre yerel Lipschitz'dir ve $|y| \to \infty$ iken $0$'a yakınsar. Hemen her $y$ için türevi $\frac{1}{2\varepsilon} \big( \frac{x - y}{t} - g(y) \big) e^{-A/(2\varepsilon)}$'dur. Türevin integrali $0$'dır. Demek ki @eq:pcs-cole-hopf-solution içinde $\frac{x - y}{t}$'nin yerine $g(y)$ koyabiliriz. Buradan $u^\varepsilon(x, t)$, $g$'nin bir ortalamasıdır ve $|u^\varepsilon| \le B$'dir.

Adım 4, veriler. $g$, $x_0$'da sürekli olsun. $y = x + \sqrt t \, z$ koyarız. O zaman $A(y; x, t) = \frac{z^2}{2} + G(x + \sqrt t \, z)$'dir ve payı ve paydayı $e^{-G(x)/(2\varepsilon)}$'a böleriz. $t \le 1$ için $z$'nin ağırlığı $e^{-(z^2/2 + B|z|)/(2\varepsilon)}$ ile $e^{-(z^2/2 - B|z|)/(2\varepsilon)}$ arasındadır. Demek ki şu geçerlidir:
$$ |u^\varepsilon(x, t) - g(x_0)| \le C \int_{-\infty}^\infty |g(x + \sqrt t \, z) - g(x_0)| \, e^{-(z^2/2 - B|z|)/(2\varepsilon)} \, dz , $$
burada $\frac1C$, alt sınırın integralidir. $(x, t) \to (x_0, 0)$ iken integrallenen fonksiyon her $z$ için $0$'a yakınsar. İntegrallenebilir bir fonksiyonla sınırlıdır, dolayısıyla integral baskın yakınsaklık gereğince $0$'a yakınsar.
:::

::: solution exr:pcs-cubic
$1$'den $-1$'e bir tek şokun hızı $1$'dir ve kiriş $y = k$'dir. $-1 < k < 0$ için $k^3 > k$'dir, dolayısıyla @eq:pcs-chord sağlanmaz.

$1$'den $w$'ye bir şok için hız $1 + w + w^2$'dir. $2w^2 - w - 1 = 0$ ise, yani $w = -\frac12$ ise, bu $f'(w) = 3w^2$'dir ve hız $\frac34$'tür. @eq:pcs-chord koşulu sağlanır: $k \le 1$ için $k^3 - \frac34 k - \frac14 = (k - 1)(k + \frac12)^2 \le 0$'dır. $-\frac12$'den aşağıya, $-1$'e kadar akı içbükeydir, dolayısıyla $3u^2 = \frac xt$ ve $u < 0$ olan bir yelpaze vardır. Çözüm şudur:
$$ u = 1 \ \Big( \frac xt < \frac34 \Big) , \qquad u = -\sqrt{\frac{x}{3t}} \ \Big( \frac34 < \frac xt < 3 \Big) , \qquad u = -1 \ \Big( \frac xt > 3 \Big) . $$
Yelpazede $u$, $C^1$ sınıfındandır ve $u_t + 3u^2u_x = 0$'ı çözer. $x = 3t$'de süreklidir; bu, yüksekliği $0$ olan bir sıçramadır. Demek ki @prop:pcs-entropy-jump iki doğru üzerinde de uygulanır. $x < 0$ ve $x > 3t$ için $u = g$ olduğundan veriler alınır. Çözüm, birbirine değen bir şok ve bir yelpazedir.
:::

::: solution exr:pcs-l1-scheme
Bir adımı ele almak yeter. $\mu = \frac\tau h$ olsun; $U'$ ve $V'$, $U$ ve $V$'den bir adım sonraki değerler olsun. $W_j = \max(U_j, V_j)$ ve bir adım sonraki değerleri $W'$ olsun. @prop:pcs-godunov önermesinin 1. maddesi gereğince $W_j' \ge U_j'$ ve $W_j' \ge V_j'$'dür. Demek ki $\max(U_j' - V_j', 0) \le W_j' - V_j'$ olur. $|j| \le J$ üzerinden toplarız. İçteki akılar birbirini götürür:
$$ \sum_{|j| \le J} (W_j' - V_j') = \sum_{|j| \le J} (W_j - V_j) - \mu \big( F(W_J, W_{J+1}) - F(V_J, V_{J+1}) \big) + \mu \big( F(W_{-J-1}, W_{-J}) - F(V_{-J-1}, V_{-J}) \big) . $$
$|j| \to \infty$ için $|W_j - V_j| \le |U_j - V_j| \to 0$ olduğundan ve $F$ sınırlı kümeler üzerinde Lipschitz olduğundan, son iki terim $J \to \infty$ iken $0$'a yakınsar. $W_j - V_j = \max(U_j - V_j, 0)$ olduğundan şu elde edilir:
$$ \sum_j \max(U_j' - V_j', 0) \le \sum_j \max(U_j - V_j, 0) . $$
$U$ ile $V$'nin yerlerini değiştirir ve iki eşitsizliği toplarız.
:::

::: solution exr:pcs-lax1957
$G(y) = \int_{-\infty}^y g \, dx$ fonksiyonunu kullanırız. @eq:pcs-action içindekinden bir sabit kadar farklıdır, dolayısıyla minimum noktaları aynıdır. $y \le -R$ için $0$'dır, $y \ge R$ için $m = \int g \, dx$'e eşittir. Ayrıca $\min G = -P$ ve $Q = m + P$'dir. $y = \mp R$ değerleri $P, Q \ge 0$ olduğunu gösterir.

1. $U$, $G$ verileriyle Hopf-Lax çözümü olsun. Sabit tutulan $t$ için çok solda $U(x, t) = 0$ ve çok sağda $U(x, t) = m$'dir, çünkü orada $u = 0$'dır ve $y = x$'ten başka minimum noktası yoktur. Bu, @eq:pcs-contraction içindeki koniden de çıkar. Demek ki $\int_{-\infty}^y u(x, t) \, dx = U(y, t)$'dir. $\min_y U(y, t) = \min_y \min_z \big( \frac{(y - z)^2}{2t} + G(z) \big) = \min G = -P$ elde ederiz. $u(\cdot, t)$'nin $m$ integrali değişmez, dolayısıyla $Q$ da değişmez.

2. $x > R$ ve $x \notin N_t$ olsun. $y \ge R$ için $A$'nın en küçük değeri, $y = x$'te, $m$'dir. $y < -R$ için değer $y = -R$'dekinden büyüktür. $|y| \le R$ için en küçük değer $\frac{(x - R)^2}{2t} - P$ ile $\frac{(x + R)^2}{2t} - P$ arasındadır. $m = Q - P$ ile karşılaştırırız. $x > \sqrt{2Qt} + R$ ise $y(x, t) = x$ ve $u = 0 = N$'dir. $x < \sqrt{2Qt} - R$ ise $|y(x, t)| \le R$ ve $|u - N| = \frac{|y|}{t} \le \frac Rt$'dir. Geriye kalan, uzunluğu en çok $2R$ olan aralıkta $u$ ya $0$'dır ya da $|y| \le R$ ile $\frac{x - y}{t}$'dir, dolayısıyla $|u|$ ve $|N|$ en çok $\sqrt{2Q/t} + \frac{2R}{t}$'dir. $x < -R$ için aynısı $P$ ile geçerlidir. $|x| \le R$ için $|y(x, t)| \le R$'dir, çünkü dışarıdaki her $y$, $[-R, R]$'nin yakın olan ucundan daha kötüdür. Demek ki $|u| \le \frac{2R}{t}$ ve $|N| \le \frac Rt$'dir. Parçaları toplarız:
$$ \int |u - N| \, dx \le \frac Rt \big( \sqrt{2Qt} + \sqrt{2Pt} \big) + 2 \cdot 2R \cdot 2\Big( \sqrt{\frac{2\max(P, Q)}{t}} + \frac{2R}{t} \Big) + 2R \cdot \frac{3R}{t} \le \frac{C}{\sqrt t} . $$
$N$'nin iki üçgeninin alanları $P$ ve $Q$'dur. Demek ki büyük $t$ için, $0$'a yakınsayan bir hata farkıyla, yalnızca bu iki sayı görülebilir.

3. $f$ düzgün dışbükey olsun ve @chk:pcs-opening sorularının 3. maddesindeki gibi bir değişken değiştirmeden sonra $f(0) = f'(0) = 0$ olduğunu varsayın. Büyük $t$ için $u$ değerleri @prop:pcs-decay gereğince küçüktür ve $f(u)$ yaklaşık olarak $\frac12 f''(0)u^2$'dir. Demek ki $-\sqrt{2Pf''(0)t}$ ile $\sqrt{2Qf''(0)t}$ arasında $N = \frac{x}{f''(0)t}$ beklenir. Bunu makalenin metniyle karşılaştırın.
:::

::: solution exr:pcs-oleinik1957
1. @thm:pcs-lax-oleinik teoreminin ispatının 5. adımında $u$ hakkında yalnızca üç olgu kullanıldı. $u$ sınırlıdır, $t > 0$ üzerindeki test fonksiyonları için integral denklemini sağlar ve hemen her nokta için @eq:pcs-one-sided sınırı vardır. $\frac1\theta$'nın yerinde $E$ ile ortalama değerler, $\psi$'nin desteği üzerinde $(u_\varepsilon)_x \le \frac{E}{t_0}$'ı sağlar ve geri kalanı değişmez. Demek ki $u$, @eq:pcs-entropy eşitsizliğini sağlar. Verileri varsayım gereği alır, dolayısıyla bir entropi çözümüdür. @cor:pcs-unique gereğince başka entropi çözümü yoktur ve $u$, @eq:pcs-lax-oleinik ile verilir.
2. Aranacak düşünce, dualite ile bir ispattır. İki $u$ ve $v$ çözümü için, $b = \int_0^1 f'(v + s(u - v)) \, ds$ ile $f(u) - f(v) = b(x, t)(u - v)$ yazılır. Veriler eşitse integral denklemleri $\iint (u - v)(\psi_t + b\psi_x) = 0$ verir. Her $\chi$ test fonksiyonu için $\psi_t + b\psi_x = \chi$ doğrusal taşıma denklemi çözülebilirse $u = v$ olur. $b$ fonksiyonu sürekli değildir, dolayısıyla önce yumuşatılır. Tek yanlı sınır, $b_x$'in üstten sınırlı olduğunu söyler. Demek ki $t$ büyürken $b$'nin karakteristikleri birbirinden çok hızlı uzaklaşmaz ve bu, $\psi_x$ için bir sınır verir.
:::

::: solution exr:pcs-order
`examples/N9/conservation/conservation.go` programı şemayı ve kesin ortalamaları içerir. Hatalar şunlardır:

| $h$ | $t = 1$'deki hata | mertebe | $t = 4$'teki hata | mertebe |
| --- | --- | --- | --- | --- |
| $1/20$ | $0.06024$ | | $0.06240$ | |
| $1/40$ | $0.03494$ | $0.79$ | $0.03638$ | $0.78$ |
| $1/80$ | $0.02000$ | $0.80$ | $0.02083$ | $0.80$ |
| $1/160$ | $0.01130$ | $0.82$ | $0.01175$ | $0.83$ |
| $1/320$ | $0.00631$ | $0.84$ | $0.00655$ | $0.84$ |

Mertebe, iki hatanın oranının $2$ tabanında logaritmasıdır. $1$'den küçüktür ve yavaşça büyür. $t = 1$'de hatanın $h\log\frac1h$'ye oranı $0.40$'tan $0.35$'e düşer. Demek ki hata yaklaşık olarak $h\log\frac1h$ gibi davranır. Şoku olan ve yelpazesi olmayan bir çözüm, $h$ ile orantılı bir hata verirdi, çünkü şema şoku birkaç hücre içinde tutar. Logaritma, yelpazenin verilerin sıçramasındaki başlangıcından gelir; orada yelpazenin $\frac1t$ eğimi büyüktür. Bir aralık üzerinde $0$'dan $1$'e yükselen sürekli veriler, çözümün aynı iki köşesi olduğu hâlde, $h$ ile orantılı bir hata verir.
:::

::: solution exr:pcs-lean
Pay $\frac12 (b - a)(b + a)$'dır ve $b - a \ne 0$'ı sadeleştiririz.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

theorem shock_speed (a b : ℝ) (h : a ≠ b) :
    (b ^ 2 / 2 - a ^ 2 / 2) / (b - a) = (a + b) / 2 := by
  have h' : b - a ≠ 0 := sub_ne_zero.mpr h.symm
  field_simp
  ring
```
:::
