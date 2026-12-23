---
title: "Çözümler"
source: content/N9-partial-differential-equations/11-fourier-fundamental/solutions.md
source_hash: "f1a64725"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pfs-opening
1. Sembol $4\pi^2|\xi|^2 + q$'dur. Ancak ve ancak $q > 0$ ise gerçek sıfırı yoktur. $q = 0$ için $0$'da, $q < 0$ için bir küre üzerinde sıfırdır.
2. $u(x) = \int_0^\pi \sin(x - y) \, dy = \cos(x - \pi) - \cos x = -2\cos x$.
3. $\frac13 E$ ve yansıtılmış $E(-x)$ distribüsyonu.
:::

::: answer chk:pfs-heat
1. $t > 0$ için $E(x, t) = K_{\kappa t}(x)$, $t \le 0$ için $0$. $x$'e göre dönüşüm $e^{-4\pi^2\kappa t|\xi|^2}$'dir.
2. $E(x, -t)$, çünkü $t$'ye göre yansıma $\partial_t$'yi $-\partial_t$'ye değiştirir.
3. Yalnızca $(0, 0)$'da. $x \ne 0$ olan $(x, 0)$ yakınında $K_t(x)$ değerleri $t \to 0$ iken $0$'a yakınsar. $(0, 0)$'da $K_t(0) \to \infty$ olur.
:::

::: answer chk:pfs-wave
1. Yalnızca $n = 1$ için. $n = 2$ için yoğunluk kenarda sınırlı değildir, $n = 3$ için bir yoğunluk yoktur.
2. $\int_{\mathbb{R}^3} \frac{\varphi(x - y)}{4\pi|y|} \, dy = (\Phi * \varphi)(x)$. Bu, Newton potansiyelidir, yani $-\Delta u = \varphi$'nin durağan çözümüdür.
3. $F = \mathbf{1}_{(0, \infty)}$ ile $D = F(x - t)$'dir. $p = x - t$ ve $q = x + t$ değişkenleriyle $\Box\varphi = -4\varphi_{pq}$'dur ve her $p$ için $\varphi_{pq}$'nun $q$ üzerinden integrali $0$'dır. Demek ki $\Box D = 0$'dır. Ama $D$, $\{ t < 0 \}$ üzerinde $0$ değildir ve önerme uygulanmaz.
:::

::: answer chk:pfs-helmholtz
1. İşaret. $\Phi$ fonksiyonu $-\Delta$'ya aittir, dolayısıyla $\Delta\Phi = -\delta$'dır.
2. $E_k$ ile $\overline{E_k}$'nin ortalamasıdır, dolayısıyla $-\Delta u - k^2 u = \delta$'dır. Dışa giden değildir, çünkü içe gelen $\overline{E_k}$ dalgasını içerir.
3. $k = 0$ için $J$ integrali artık $I$'yı sınırlamaz. Koşul $r\partial_r u \to 0$'dır. $r\partial_r u = x \cdot \nabla u$ fonksiyonu da harmoniktir, dolayısıyla maksimum ilkesi gereğince $0$'dır ve $u$ sabittir. Bütün sabitler koşulu sağlar.
:::

::: answer chk:pfs-malgrange
1. Burada $a_0 = 1$ boş çarpımdır ve oran, $T_0 = \frac{\bar c}{c} \delta$ ile, $\bar c/c$ sabitidir. Demek ki $E = \frac{1}{\bar c} \cdot \frac{\bar c}{c} \, \delta = \frac1c \delta$ olur.
2. Hayır. En üst dereceli parça $P_2(z, z_{n+1}) = z_{n+1}^2 - \sum_l z_l^2$'dir ve $P_2(e_1, 1) = 0$'dır. $\eta = (0, 1)$ alabiliriz.
3. Sembolde: $x$'e bağlı katsayılar için dönüşüm $P$'yi bir çarpıma çevirmez. Ayrıca $\overline P(2\lambda\eta - \partial)\delta$'nın $x$'e bağlı katsayıları olurdu.
:::

::: answer chk:pfs-regularity
1. Evet. $H(x) \sin x$, $0$'dan uzakta pürüzsüz olan bir temel çözümdür. $0$'da pürüzsüz değildir, ama orada sağ taraf olan $\delta$ da pürüzsüz değildir.
2. Evet. $E_k$, $-\Delta - k^2$'nin bir temel çözümüdür ve $0$'dan uzakta pürüzsüzdür.
3. Hayır. $t = 0$ ile kesişen bir açık küme üzerinde $u_t - \Delta u$ distribüsyonu $0$ değildir: $\varphi \mapsto \int \varphi(x, 0) \, dx$'tir.
:::

::: answer chk:pfs-dispersion
1. $(-i\omega)^2 + (ik)^4 = 0$'dır, dolayısıyla $\omega = \pm k^2$ olur. Faz hızı $\pm k$, grup hızı $\pm 2k$'dir.
2. $1 - 3k^2 < 0$ için, yani $|k| > \frac{1}{\sqrt3}$ için.
3. $k \to 0$ iken $\frac{k}{\omega} \to 0$ ve $|k| \to \infty$ iken $\big| \frac k\omega \big| \to 1$ olur. Kısa dalgalar neredeyse ışık gibi hareket eder.
:::

::: answer chk:pfs-computing
1. $\alpha = e^{-ickt}$ ve $\beta = 0$. Çarpan karmaşık bir sayıdır, programın çarpanları ise gerçektir.
2. $\ell \ge 20 + 1 + 3 = 24$.
3. $t$'de bir adım yapmaz. Her katsayı $t$ zamanı için kesin çarpanla çarpılır, dolayısıyla birikebilecek bir şey yoktur.
:::

## Alıştırmalar

::: solution exr:pfs-symbols
$\frac{d}{dx} + 2$'nin sembolü $2\pi i\xi + 2$'dir ve gerçek sıfırı yoktur. $\Delta^2$'ninki, sıfırı $0$ olan $16\pi^4|\xi|^4$'tür. $\partial_x\partial_y$'ninki $-4\pi^2\xi_1\xi_2$'dir ve iki eksen üzerinde sıfırdır. $\partial_x + i\partial_y$'ninki, sıfırı $0$ olan $2\pi i(\xi_1 + i\xi_2)$'dir. $i\partial_t + \Delta$'nınki $-2\pi\tau - 4\pi^2|\xi|^2$'dir ve $\tau = -2\pi|\xi|^2$ paraboloidi üzerinde sıfırdır. $\partial_t^2 - \Delta + \mu^2$'ninki $-4\pi^2\tau^2 + 4\pi^2|\xi|^2 + \mu^2$'dir ve $\tau^2 = |\xi|^2 + \frac{\mu^2}{4\pi^2}$ hiperboloidi üzerinde sıfırdır.
:::

::: solution exr:pfs-first-order
$E = H(x)e^{-ax}$ olsun. $e^0 = 1$ olduğundan $E' = \delta - aE$'dir. Ötekisi $E - e^{-ax} = -H(-x)e^{-ax}$'tir. Birincisi ancak ve ancak $a \ge 0$ ise, ikincisi ancak ve ancak $a \le 0$ ise ılımlıdır.
:::

::: solution exr:pfs-third-order
$-i\omega + (ik)^3 = 0$, $\omega = -k^3$ verir. Faz hızı $-k^2$, grup hızı $-3k^2$'dir. Bütün paketler sola doğru hareket eder ve kısa dalgalar daha hızlı hareket eder.
:::

::: solution exr:pfs-heat-semigroup
@thm:ftr-gaussian gereğince $\hat K_t(\xi) = e^{-4\pi^2 t|\xi|^2}$'dir. $\xi = 0$'da bu, $\int K_t \, dx = 1$'dir. $K_s * K_t$'nin dönüşümü $\hat K_s \hat K_t = e^{-4\pi^2(s + t)|\xi|^2} = \hat K_{s+t}$'dir (@thm:ftr-convolution). İki fonksiyon da integrallenebilir ve süreklidir, dolayısıyla ters çevirme gereğince eşittirler.
:::

::: solution exr:pfs-exponential
$E = -\frac{1}{2a} e^{-a|x|}$ için $x > 0$ iken $E' = \frac12 e^{-a|x|}$ ve $x < 0$ iken $E' = -\frac12 e^{-a|x|}$'tir. $E'$'nün $0$'daki sıçraması $1$'dir, dolayısıyla $E'' = \delta - \frac a2 e^{-a|x|} = \delta + a^2 E$ olur. Ötekisi, $0+$'da değeri $0$ ve eğimi $1$ olan $H(x) \frac{\sinh ax}{a}$'dır. İkincisi eksi birincisi, $0$'ın iki yanında da $\frac{e^{ax}}{2a}$'dır. Bu, $u'' = a^2 u$'yu çözer.

İki uçta da $0$'a yakınsayan başka çözüm yoktur, çünkü $c_1 e^{ax} + c_2 e^{-ax}$ bunu yalnızca $c_1 = c_2 = 0$ için yapar.
:::

::: solution exr:pfs-heat-proof
$\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ olsun ve $\hat\varphi(\xi, t)$ onun $x$'e göre dönüşümü olsun. $t$'ye göre türeviyle birlikte, $t$'ye göre düzgün olarak, $|\xi|$'nin her kuvvetinden hızlı azalır. $\varphi$'yi ters çevirme formülüyle yazar ve $\hat K_t(-\xi) = \hat K_t(\xi)$'yi kullanırız. Bu, $t > 0$ için $\int K_t(x) \varphi(x, t) \, dx = \int e^{-4\pi^2 t|\xi|^2} \hat\varphi(\xi, t) \, d\xi$ verir. $-\varphi_t - \Delta\varphi$ fonksiyonunun dönüşümü $-\hat\varphi_t + 4\pi^2|\xi|^2 \hat\varphi$'dir. Fubini teoremi gereğince şu geçerlidir:
$$ \langle E, -\varphi_t - \Delta\varphi \rangle = \int_{\mathbb{R}^n} \int_0^\infty e^{-4\pi^2 t|\xi|^2} \big( -\hat\varphi_t + 4\pi^2|\xi|^2 \hat\varphi \big) \, dt \, d\xi . $$
İçte integrallenen fonksiyon $-\frac{\partial}{\partial t} \big( e^{-4\pi^2 t|\xi|^2} \hat\varphi \big)$'dir ve büyük $t$ için $\hat\varphi = 0$'dır. Demek ki içteki integral $\hat\varphi(\xi, 0)$'dır ve sonuç $\int \hat\varphi(\xi, 0) \, d\xi = \varphi(0, 0)$'dır.
:::

::: solution exr:pfs-complex
$|E| = \frac{1}{2\pi r}$ olduğundan $E$ yerel integrallenebilirdir. $\varphi$ bir test fonksiyonu olsun. $L = \partial_x + i\partial_y$'nin devriği $-L$'dir. Kutupsal koordinatlarda $x + iy = re^{i\theta}$ ve $L = e^{i\theta} \big( \partial_r + \frac ir \partial_\theta \big)$'dır. Demek ki şu elde edilir:
$$ \langle LE, \varphi \rangle = -\lim_{\varepsilon \to 0} \int_\varepsilon^\infty \int_0^{2\pi} \frac{e^{-i\theta}}{2\pi r} \, e^{i\theta} \Big( \varphi_r + \frac ir \varphi_\theta \Big) r \, d\theta \, dr . $$
$\varphi_\theta$'nın bir çember üzerindeki integrali $0$'dır. $\varphi_r$'nin $r > \varepsilon$ üzerindeki integrali, $\varepsilon$ yarıçapındaki $-\varphi$'dir. Demek ki $\varphi$'nin $\varepsilon$ yarıçaplı çember üzerindeki ortalamasını elde ederiz ve bu $\varphi(0)$'a yakınsar.
:::

::: solution exr:pfs-difference
1. $P(\partial)(E_1 - E_2) = \delta - \delta = 0$'dır ve $P(\partial)u = 0$ ise $P(\partial)(E + u) = \delta$'dır. $xH(x)$ fonksiyonu, türevi $H$ olduğundan, $\frac{d^2}{dx^2}$'nin bir temel çözümüdür. $u'' = 0$ olan bir distribüsyon $a + bx$'tir. Demek ki hepsi $xH(x) + a + bx$'tir ve $\frac12|x|$, $a = 0$, $b = -\frac12$ olanıdır.
2. $D$, iki ılımlı ileri temel çözümün farkı olsun. O zaman $(2\pi i\tau + 4\pi^2|\xi|^2)\hat D = 0$'dır. Çarpan pürüzsüzdür ve yalnızca $(0, 0)$'da sıfırdır. Desteği $(0, 0)$'dan uzakta olan bir $\chi$ test fonksiyonu, bu çarpan ile başka bir test fonksiyonunun çarpımıdır, dolayısıyla $\hat D(\chi) = 0$'dır. Demek ki $\hat D$'nin desteği boştur ya da orijindir. @prop:lcvx-point-support gereğince $\hat D$, $\delta$'nın türevlerinin sonlu bir toplamıdır ve $D$ bir polinomdur. $t < 0$ için $D = 0$ olduğundan $D$ sıfır polinomudur.
:::

::: solution exr:pfs-tensor
$E_1(x)E_2(y)$ yerel integrallenebilirdir. Bir $\varphi(x, y)$ test fonksiyonu ve sabit tutulan $x$ için $y \mapsto P_1(-\partial_x)\varphi(x, y)$ fonksiyonu bir test fonksiyonudur. Demek ki şu elde edilir:
$$ \int E_1(x) \int E_2(y) \, P_2(-\partial_y) P_1(-\partial_x) \varphi(x, y) \, dy \, dx = \int E_1(x) \, (P_1(-\partial_x)\varphi)(x, 0) \, dx = \varphi(0, 0) . $$
$\partial_x\partial_y$ için $H(x)H(y)$'yi, yani bir çeyrek düzlemin gösterge fonksiyonunu elde ederiz.
:::

::: solution exr:pfs-laplace-proof
$n \ge 3$ ve $\varphi$ bir test fonksiyonu olsun. $t > 0$ için $m(t) = \int K_t\varphi \, dx$ olsun; bu, $K_t * \varphi$'nin $0$'daki değeridir ($K_t$ çift fonksiyondur). @thm:pht-cauchy gereğince $t \to 0$ iken $m(t) \to \varphi(0)$ olur. $K_t \le (4\pi t)^{-n/2}$ olduğundan $t \to \infty$ iken $m(t) \to 0$ da olur. $\partial_t K_t = \Delta K_t$ olduğundan iki kısmi integrasyon $m'(t) = \int K_t \, \Delta\varphi \, dx$ verir.

1\. madde ve Tonelli teoremi gereğince $\int_0^\infty \int K_t|\Delta\varphi| \, dx \, dt = \int \Phi|\Delta\varphi| \, dx$'tir. $\Phi$ yerel integrallenebilir olduğundan bu sonludur. Demek ki Fubini teoremi gereğince şu geçerlidir:
$$ \langle -\Delta\Phi, \varphi \rangle = -\int \Phi \, \Delta\varphi \, dx = -\int_0^\infty m'(t) \, dt = \varphi(0) . $$
:::

::: solution exr:pfs-bilaplacian
$\mathbb{R}^n$'de $r = |x| > 0$ için $\Delta r^p = p(p + n - 2) r^{p - 2}$'dir. $n = 3$ için bu, $\Delta r = \frac2r$ verir. Bu, distribüsyonlar anlamında da geçerlidir. Bir $\varphi$ test fonksiyonu için Green formülünü $\int_{|x| > \varepsilon} r\Delta\varphi \, dx$'e uygularız. $|x| = \varepsilon$ küresi üzerindeki terimler $r$'yi ve $\partial_r r = 1$'i içerir, alan ise $4\pi\varepsilon^2$'dir, dolayısıyla $0$'a yakınsarlar. Demek ki $\Delta^2\big( -\frac{r}{8\pi} \big) = -\Delta \frac{1}{4\pi r} = -\Delta\Phi = \delta$ olur.

$n = 5$ için $\Delta r^{-1} = -2r^{-3}$'tür; küre üzerindeki terimlerin büyüklüğü $\varepsilon^4 \cdot \varepsilon^{-2}$ olduğundan yine $0$'da bir terim yoktur. @eq:pfs-laplace gereğince $\Phi = \frac{\Gamma(3/2)}{4\pi^{5/2}} r^{-3} = \frac{1}{8\pi^2} r^{-3}$'tür. Demek ki $\Delta^2(cr^{-1}) = -2c\Delta r^{-3} = 16\pi^2 c \, \delta$ ve $c = \frac{1}{16\pi^2}$ olur.
:::

::: solution exr:pfs-three-weights
1. $D = (\lambda_0 - \lambda_1)(\lambda_0 - \lambda_2)(\lambda_1 - \lambda_2)$ olsun. O zaman $a_0 = \frac{\lambda_1 - \lambda_2}{D}$, $a_1 = -\frac{\lambda_0 - \lambda_2}{D}$ ve $a_2 = \frac{\lambda_0 - \lambda_1}{D}$'dir. Payların toplamı $0$'dır. $\lambda_j$ çarpanlarıyla toplam $\lambda_0\lambda_1 - \lambda_0\lambda_2 - \lambda_1\lambda_0 + \lambda_1\lambda_2 + \lambda_2\lambda_0 - \lambda_2\lambda_1 = 0$'dır. $\lambda_j^2$ çarpanlarıyla $\lambda_0^2(\lambda_1 - \lambda_2) - \lambda_1^2(\lambda_0 - \lambda_2) + \lambda_2^2(\lambda_0 - \lambda_1)$'dir; $D$'yi açtığımızda bunun $D$ olduğu görülür. Her $\lambda_j$, $\sigma_1 = \lambda_0 + \lambda_1 + \lambda_2$ ve öteki $\sigma_2$, $\sigma_3$ simetrik toplamlarıyla, $\lambda^3 = \sigma_1\lambda^2 - \sigma_2\lambda + \sigma_3$'ün bir köküdür. $a_j$ ile çarpar ve toplarız. İlk üç toplam $\sigma_1$ verir.
2. $s = 2\pi i\xi + \lambda$ için oran $\frac{(2\lambda - s)^2}{s^2} = 1 - \frac{4\lambda}{s} + \frac{4\lambda^2}{s^2}$'dir. $\frac1s$ ve $\frac{1}{s^2}$ fonksiyonları $H(x)e^{-\lambda x}$ ve $xH(x)e^{-\lambda x}$'in dönüşümleridir. Demek ki $e^{\lambda x}T = \delta - 4\lambda H(x) + 4\lambda^2 xH(x)$ olur. Ağırlıklar $4xH(x)$'i tutar ve $P_2(2) = 4$'tür. Demek ki $E = xH(x)$'tir.
:::

::: solution exr:pfs-plane-wave
$W_t$'nin yoğunluğu yalnızca $|x|$'e bağlıdır, dolayısıyla $\xi = (|\xi|, 0)$ alabiliriz. $|x_1| < t$ ve $b = \sqrt{t^2 - x_1^2}$ olsun. O zaman şu elde edilir:
$$ \int_{-b}^b \frac{dx_2}{2\pi\sqrt{b^2 - x_2^2}} = \frac{1}{2\pi} \Big[ \arcsin\frac{x_2}{b} \Big]_{-b}^b = \frac12 . $$
Demek ki dönüşüm, ispatın 1. adımı gereğince, $\frac12 \int_{-t}^t e^{-2\pi i x_1|\xi|} \, dx_1 = S_t(\xi)$'dir ve kütle $S_t(0) = t$'dir.

Çözüm için $\hat u = \partial_t S_t \, \hat g + S_t \, \hat h$'dir (@thm:fpde-wave). Demek ki şu elde edilir:
$$ u(x, t) = \frac{\partial}{\partial t} \int_{|y| < t} \frac{g(x - y)}{2\pi\sqrt{t^2 - |y|^2}} \, dy + \int_{|y| < t} \frac{h(x - y)}{2\pi\sqrt{t^2 - |y|^2}} \, dy , $$
bu, @eq:pwv-poisson Poisson formülüdür.
:::

::: solution exr:pfs-liouville
1. $P(2\pi i\xi)\hat u = 0$'dır. $\chi \in C_c^\infty(\mathbb{R}^n \setminus \{ 0 \})$ ise $\chi/P(2\pi i\xi)$ de bir test fonksiyonudur, dolayısıyla $\hat u(\chi) = 0$'dır. Demek ki $\hat u$'nun desteği boştur ya da $\{ 0 \}$'dır ve $\hat u$, $\delta$'nın türevlerinin sonlu bir toplamıdır (@prop:lcvx-point-support). Böyle bir toplamın ters dönüşümü bir polinomdur.
2. $u$, sınırı gereğince ılımlıdır ve $-4\pi^2|\xi|^2$ sembolü yalnızca $0$'da sıfırdır. Demek ki $u$ bir polinomdur: $u_j$, $j$. dereceden homojen olmak üzere, $u = \sum_j u_j$. Sabit tutulan bir $x$ için, $r$'nin $u(rx) = \sum_j r^j u_j(x)$ polinomu en çok $C(1 + r|x|)^N$'dir. Demek ki $j > N$ için $u_j(x) = 0$'dır.

1\. madde ısı operatörüne de uygulanır. $u_t = \Delta u$'nun bütün $\mathbb{R}^n \times \mathbb{R}$ üzerinde ılımlı bir çözümü bir polinomdur; örneğin $|x|^2 + 2nt$.
:::

::: solution exr:pfs-malgrange1956
1. $c_m = a$ ile $p(z) = \sum_q c_q z^q$ ve $p^*(z) = z^m \, \overline{p(1/\bar z)} = \sum_q \overline{c_q} z^{m - q}$ olsun. Bu, $p^*(0) = \bar a$ olan bir polinomdur ve $|z| = 1$ için $|p^*| = |p|$'dir. Ortalama değer özelliği gereğince $\bar aF(0) = \frac{1}{2\pi} \int p^*(e^{i\theta})F(e^{i\theta}) \, d\theta$'dır. Mutlak değeri alın.
2. $p$'de $z^m$'nin katsayısı $P_m(\eta)$'dır ve $F(0) = \hat\varphi(\xi)$'dir. $p(z)F(z)$ çarpımı, bir kısmi integrasyon gereğince, $e^{-z\eta \cdot x} P(\partial)\varphi$'nin $\xi$'deki dönüşümüdür. Demek ki $|P_m(\eta)\hat\varphi(\xi)|$, $z = e^{i\theta}$ ile bu dönüşümlerin mutlak değerlerinin $\theta$ üzerinden ortalamasından büyük değildir. $\xi$ üzerinden $L^2$'deki normu alır, integraller için Minkowski eşitsizliğini ve Plancherel teoremini kullanır ve $|x| \le R$ ve $|z| = 1$ için $|e^{-z\eta \cdot x}| \le e^{|\eta|R}$ olduğuna dikkat ederiz.
3. $P(-\partial)$'nin en üst dereceli parçası $(-1)^m P_m$'dir. Demek ki bütün $\varphi \in C_c^\infty(U)$ için $\lVert\varphi\rVert \le C\lVert P(-\partial)\varphi \rVert$'dir. $L^2(U)$'daki bütün $P(-\partial)\varphi$'lerin alt uzayı üzerinde $P(-\partial)\varphi \mapsto \int f\varphi \, dx$ dönüşümü iyi tanımlıdır, doğrusaldır ve $C\lVert f \rVert$ ile sınırlıdır. Hahn-Banach teoremi ve Riesz teoremi gereğince öyle bir $u \in L^2(U)$ vardır ki bütün $\varphi$'ler için $\int u \, P(-\partial)\varphi \, dx = \int f\varphi \, dx$ olur. Bu, $P(\partial)u = f$'dir.
:::

::: solution exr:pfs-lewy1957
1. Green teoremi gereğince $\int_{|z| = r} u \, dz = i \int_{|z| < r} (u_x + iu_y) \, dx \, dy$'dir. $r$'ye göre türev $i \int_0^{2\pi} (u_x + iu_y) \, r \, d\theta = i \int_0^{2\pi} (\psi' + 2izu_t) \, r \, d\theta = 2\pi ir\psi' - 2r \int_0^{2\pi} zu_t \, d\theta$'dır. Çember üzerinde $dz = iz \, d\theta$'dır, dolayısıyla son integral $-iV_t$'dir. $r$'ye göre türev $2\pi ir\psi' + 2irV_t$ olur. $\frac{ds}{dr} = 2r$'ye böleriz.
2. $U = V + \pi\psi$ olsun. 1. madde gereğince $U_s = i(\pi\psi' + V_t) = iU_t$, yani $U_t + iU_s = 0$'dır. Bu, $t + is$ için Cauchy-Riemann denklemidir. $s \to 0$ iken $V \to 0$ ve $U \to \pi\psi$ olur; bu gerçektir. Schwarz yansıması gereğince $U$, $0$ yakınında holomorf bir fonksiyona genişler ve $\pi\psi$ onun gerçek eksene kısıtlamasıdır.
3. $t > 0$ için $\psi'(t) = e^{-1/t}$ ve $t \le 0$ için $0$ ile $f = \psi'(t)$ alın. Bu, pürüzsüz ve gerçektir. $0$'daki bütün türevler $0$'dır, ama $\psi'$, $0$ yakınında özdeş olarak $0$ değildir. Demek ki $\psi$, $0$ yakınında analitik değildir ve bir $u$ çözümü yoktur.
:::

::: solution exr:pfs-period
1. En büyük hatalar periyodun uçlarındadır.

   | $\ell$ | $8$ | $12$ | $16$ | $20$ |
   | --- | --- | --- | --- | --- |
   | hata | $1.8 \cdot 10^{-2}$ | $3.3 \cdot 10^{-4}$ | $1.2 \cdot 10^{-6}$ | $9.2 \cdot 10^{-10}$ |

   @eq:pfs-period-error formülü aynı basamakları verir.
2. Hata $2.5 \cdot 10^{-6}$'dır. Merkezleri $\pm 8$ olan en yakın iki kopyadan gelir ve $\frac{2}{\sqrt5} e^{-64/5}$ bu sayıdır.
3. $\frac{1}{\sqrt{17}} e^{-\ell^2/68} < 10^{-6}$, yani $\ell > 29.04$ gerekir. $\ell = 30$ ile program $4.3 \cdot 10^{-7}$ verir.
:::

::: solution exr:pfs-lean
Farklar `sub_ne_zero` gereğince $0$ değildir; bundan sonra toplam, polinomların bir özdeşliğidir.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

example (x y z : ℝ) (hxy : x ≠ y) (hxz : x ≠ z) (hyz : y ≠ z) :
    1 / ((x - y) * (x - z)) + 1 / ((y - x) * (y - z))
      + 1 / ((z - x) * (z - y)) = 0 := by
  have h1 := sub_ne_zero.mpr hxy
  have h2 := sub_ne_zero.mpr hxz
  have h3 := sub_ne_zero.mpr hyz
  have h4 := sub_ne_zero.mpr hxy.symm
  have h5 := sub_ne_zero.mpr hxz.symm
  have h6 := sub_ne_zero.mpr hyz.symm
  field_simp
  ring
```
:::
