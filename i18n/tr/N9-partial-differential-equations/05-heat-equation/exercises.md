---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/05-heat-equation/exercises.md
source_hash: "d9c36046"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pht-kernel-solves {level=1}
$n = 1$ olsun. $\partial_t K_t(x)$ ve $\partial_x^2 K_t(x)$'i @eq:pht-kernel formülünden hesaplayın ve eşit olduklarını kontrol edin. $x$'teki sıcaklık $t$ anında hangi $x$'ler için yükselir?
:::

::: exercise exr:pht-polynomial {level=1}
$n = 1$ için, $x^2$, $x^3$ ve $x^4$ verileriyle, $x$ ve $t$'ye göre polinom olan çözümleri bulun. @cor:pht-well-posed neden bunların her birinin @eq:pht-solution çözümüne eşit olduğunu söyler?
:::

::: exercise exr:pht-gaussian-width {level=1}
$\mathbb{R}^3$ üzerinde $g(x) = e^{-|x|^2}$ olsun. $u$'yu @lem:pht-gaussian-data ile bulun. En büyük değer hangi anda $\frac18$'e düşmüştür? $\mathbb{R}^3$ üzerindeki integralin aynı kaldığını kontrol edin.
:::

::: exercise exr:pht-half-time {level=1}
@eq:pht-layer ile verilen sıcak tabakada, merkezdeki sıcaklığın $\frac12$ olduğu anı bulun. $\operatorname{erf}(0.47694) = 0.5$'i kullanın. Tabaka $|x| < b$ ise bu zaman nasıl değişir?
:::

::: exercise exr:pht-semigroup {level=2}
$K_s * K_t = K_{s+t}$'yi Fourier dönüşümü kullanmadan ispatlayın. $-\frac{|x - y|^2}{4s} - \frac{|y|^2}{4t}$ üssünü $y$'ye göre kareye tamamlayın.
:::

::: exercise exr:pht-decay {level=2}
@prop:pht-decay önermesini ispatlayın. 3\. madde için $t^{n/2}(u - mK_t)$'yi $y$ üzerinden bir integral olarak yazın ve $e^{-|z|^2/4}$'ün gradyanının sınırlı olduğunu kullanın.
:::

::: exercise exr:pht-reaction {level=2}
$c$ bir gerçek sayı olsun.

1. $\mathbb{R}$ üzerinde $u_t = u_{xx} + cu$ denkleminin sınırlı sürekli $g$ verileriyle çözümünü, $t$'ye bağlı bir çarpanla bulun.
2. Bakteriler bir $0 < x < L$ aralığında $c > 0$ hızıyla çoğalır, $1$ difüzyon katsayısıyla yayılır ve uçlarda ölür. $e^{\mu t} \sin \frac{\pi x}{L}$ nüfusu hangi $L$'ler için büyür?
:::

::: exercise exr:pht-drift {level=2}
$\mathbb{R}$ üzerinde $u_t = u_{xx} + bu_x$ denklemini, sınırlı sürekli verilerle, hareketli bir çerçeveyle, yani $u(x, t) = v(x + bt, t)$ ile çözün. $g(x) = e^{-x^2}$ ise $t$ anında en büyük değer nerededir?
:::

::: exercise exr:pht-odd {level=2}
$g$, $\mathbb{R}$ üzerinde sınırlı ve sürekli ve $u = K_t * g$ olsun.

1. $g$ tek fonksiyonsa $u(\cdot, t)$'nin tek fonksiyon, $g$ çift fonksiyonsa çift fonksiyon olduğunu gösterin.
2. Ucu yalıtılmış, yani $u_x(0, t) = 0$ olan yarı doğru için @eq:pht-half-line gibi bir formül bulun ve onu ispatlayın.
3. Ucu yalıtılmış bir $x > 0$ yarı doğrusunun başlangıcı $x < 1$ için $1$, $x > 1$ için $0$'dır. Uçtaki sıcaklığı bulun.
:::

::: exercise exr:pht-explicit {level=3}
@prop:pht-explicit önermesini ispatlayın.

1. Madde 1'i ispatlayın. Sonra $E_0^k = E_N^k = 0$ ve $E_j^{k+1} = \lambda E_{j-1}^k + (1 - 2\lambda)E_j^k + \lambda E_{j+1}^k + r_j^k$, $|r_j^k| \le r$ olan $E_j^k$ sayıları için $\max_j |E_j^k| \le \max_j |E_j^0| + kr$ olduğunu gösterin.
2. Kesin çözümü şemaya koyun ve bir adımın hatasını Taylor formülüyle sınırlayın. Buradan 2. maddeyi çıkarın.
3. Madde 3'ü ispatlayın.
:::

::: exercise exr:pht-ancient {level=3}
$u$, $\mathbb{R} \times (-\infty, 0]$ üzerinde $u_t = u_{xx}$'in, sürekli $u_t, u_x, u_{xx}$ türevleri olan sınırlı bir çözümü olsun.

1. @thm:pht-growth teoremini kullanarak $u(\cdot, t)$'yi her $\tau > 0$ için $K_\tau * u(\cdot, t - \tau)$ olarak yazın.
2. $u$'nun sabit olduğunu gösterin.
3. $\mathbb{R} \times (-\infty, 0]$ üzerinde pozitif olan ve sabit olmayan bir çözüm bulun.
:::

::: exercise exr:pht-periodic {level=3}
$g$, $\mathbb{R}$ üzerinde sürekli, periyodu $1$ olan bir fonksiyon, $m = \int_0^1 g \, dy$ ve $u = K_t * g$ olsun. Şunu gösterin:
$$ |u(x, t) - m| \le \frac{1}{\sqrt{\pi t}} \max |g| . $$
$u$'yu, $\sum_{j \in \mathbb{Z}} K_t(x - y + j)$ çekirdeğiyle bir periyot üzerinden bir integral olarak yazın ve bu toplamı $\int_{\mathbb{R}} K_t = 1$ ile karşılaştırın. Sınır büyük $t$ için keskin midir?
:::

::: exercise exr:pht-mean-value {level=3}
$u$, $\mathbb{R}^n \times \mathbb{R}$'nin orijininin yakınında $u_t = \Delta u$'nun pürüzsüz bir çözümü olsun. $s < 0$ için $k(y, s) = K_{-s}(y)$ olsun ve küçük $r > 0$ için $E(r)$, $s < 0$ ve $k(y, s) > r^{-n}$ olan bütün $(y, s)$'lerin kümesi olsun. Şunu ispatlayın:
$$ u(0, 0) = \frac{1}{4r^n} \iint_{E(r)} u(y, s) \, \frac{|y|^2}{s^2} \, dy \, ds . $$ {#eq:pht-mean-value}

1. $E(r)$'yi betimleyin ve $-\frac{r^2}{4\pi} < s < 0$ içinde kaldığını gösterin.
2. $w = \log k$ ve $\psi = w + n\log r$ olsun. $w_s + \Delta w = -|\nabla w|^2$ ve $|\nabla w|^2 = \frac{|y|^2}{4s^2}$ olduğunu gösterin.
3. $I(r) = \iint_{E(r)} u |\nabla w|^2 \, dy \, ds$ olsun. $y$'ye ve $s$'ye göre kısmi integrasyon yaparak $I(r) = \iint_{E(r)} u \, \psi \, |\nabla w|^2 \, dy \, ds$ olduğunu gösterin.
4. Buradan $I'(r) = \frac nr I(r)$ olduğunu çıkarın ve ispatı bitirin.
:::

::: exercise exr:pht-slow {level=3}
$\mathbb{R}$ üzerinde $g(x) = \cos \sqrt{\log(1 + x^2)}$ ve $u = K_t * g$ olsun.

1. $u(0, t) = \int_{\mathbb{R}} K_1(y) \, g(\sqrt t \, y) \, dy$ olduğunu gösterin.
2. $t \to \infty$ iken $u(0, t) - g(\sqrt t) \to 0$ olduğunu gösterin. $u(0, t)$'nin limiti olmadığı sonucuna varın.
3. Bu neden @prop:pht-decay ile ya da @exr:pht-periodic ile çelişmez?
:::

::: exercise exr:pht-widder {level=4 source=widder1944}
Widder'ın 1944 tarihli makalesi, hiçbir zaman negatif olmayan bir sıcaklığı başlangıcının belirlediğini gösterir. $u \ge 0$, $\mathbb{R} \times [0, T]$ üzerinde sürekli olsun ve $0 < t \le T$ için $u_t = u_{xx}$ olsun, $u_t, u_x, u_{xx}$ türevleri de sürekli olsun.

1. $0 \le t < t + s \le T$ olsun. $\int_{\mathbb{R}} K_s(x - y) u(y, t) \, dy \le u(x, t + s)$ olduğunu gösterin. Önce $u(\cdot, t)$'yi büyük bir aralığın dışında kesin ve uzun bir silindir üzerinde karşılaştırın.
2. Buradan $u - K_t * u(\cdot, 0)$'ın, başlangıcı $0$ olan bir $\ge 0$ çözüm olduğunu çıkarın. Demek ki şunu göstermek yeter: $u(\cdot, 0) = 0$ ise $u = 0$'dır.
3. $u(\cdot, 0) = 0$ ve $w(x, t) = \int_0^t u(x, s) \, ds$ olsun. $w_t = w_{xx} = u$ olduğunu, dolayısıyla $w$'nin $x$'e göre dışbükey olduğunu gösterin.
4. $t \le T - s$ için $w(x, t)$'yi $Ce^{(|x| + 1)^2/(4s)}$ ile sınırlamak için $w$ için 1. maddeyi ve dışbükeyliği kullanın. $u = 0$ sonucuna varın.
5. Tychonoff'un çözümünün başlangıcı $0$'dır ve kendisi $0$ değildir. Teorem onun hakkında ne söyler?
:::

::: exercise exr:pht-tychonoff-1935 {level=4 source=tychonoff1935b}
Tychonoff'un 1935 tarihli makalesi, çözümün biricik olduğu en geniş fonksiyon sınıfını arar. $p > 1$, $t > 0$ için $\varphi_p(t) = e^{-1/t^p}$ ve $t \le 0$ için $\varphi_p(t) = 0$ olsun.

1. $|\varphi_p^{(k)}(t)| \le k! (\theta t)^{-k} e^{-1/(2t^p)}$ eşitsizliğini bütün $k \ge 0$ ve $t > 0$ için sağlayan bir $\theta \in (0, 1)$ sayısının var olduğunu gösterin.
2. $\varphi_p$ ile @eq:pht-tychonoff serisinin, $\mathbb{R}^2$ üzerinde $|u(x, t)| \le \exp\big( C|x|^{2p/(p-1)} \big)$ olan bir çözüm olduğunu gösterin.
3. $\varepsilon > 0$ olsun. $|u| \le Be^{b|x|^{2 + \varepsilon}}$ olan çözümler sınıfında tekliğin bozulduğunu gösterin.
4. Makale yarı doğruyu da ele alır. $u$, $x > 0$, $0 < t \le T$ için, $u_t$ ve $u_{xx}$ orada sürekli olmak üzere bir çözüm olsun; $x \ge 0$, $0 \le t \le T$ için sürekli olsun ve $u(x, 0) = 0$, $u(0, t) = 0$ ve $|u| \le Ae^{ax^2}$ olsun. $u = 0$ olduğunu gösterin.
:::

::: exercise exr:pht-orders {level=2 compute=true}
@alg:pht-schemes algoritmasını $(0, 1)$ üzerinde $N = 16, 32, 64, 128$ ile $t = \frac18$ anına kadar kullanın. $\sum_m b_m \sin m\pi x$ başlangıcının kesin çözümü $\sum_m b_m e^{-m^2 \pi^2 t} \sin m\pi x$'tir.

1. $x(1 - x)$ başlangıcını alın. $\lambda = 0.4$ ve $\lambda = \frac16$ ile açık şemanın ve $\lambda = 0.4$ ile ve $\tau = h$ ile kapalı şemanın $h$'ye göre mertebesini bulun.
2. $\frac14 \le x \le \frac34$ için $1$, başka yerlerde $0$ olan başlangıcı, sıçramalardaki iki ızgara noktasında önce $1$ değeriyle, sonra $\frac12$ değeriyle alın. $\lambda = 0.4$ ve $\lambda = \frac16$ için mertebeye ne olur?
:::

::: exercise exr:pht-lean-mass {level=1 lean=true}
Lean'de Mathlib ile, bir boyuttaki ısı çekirdeğinin integralinin her $t > 0$ için $1$ olduğunu ispatlayın. `integral_gaussian`'ı kullanın.
:::

## Konuşalım

- Kelvin'in aritmetiği doğruydu ve cevabı neredeyse $50$ olan bir çarpanla yanlıştı. Varsayımlarının hangisi 1862'de test edilebilirdi?
- Bir arkadaşınıza, iki kat kalın bir duvarın neden dört kat zaman gerektirdiğini açıklayın. Her yöndeki uzunluğu yarısı kadar olan bir rosto bir saat gerektiriyorsa, bir rosto ne kadar zaman gerektirir?
- Tychonoff'un çubuğu hiçbir neden yokken ısınır. Bu, ısı hakkında mı, yoksa denklem hakkında mı bir olgudur?
- Proje: içinde kum bulunan bir kapta sıcaklığı, bir lamba her on dakikada bir yanıp sönerken, yüzeyde ve iki derinlikte ölçün. Kumun difüzyon katsayısını sönümden, sonra bir de gecikmeden bulun.
