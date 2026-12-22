---
title: "Çözümler"
source: content/N8-fourier-analysis/05-fourier-transform/solutions.md
source_hash: "36293315"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ftr-examples
1. $\int_0^1 e^{-2\pi i x \xi} \, dx = \frac{1 - e^{-2\pi i \xi}}{2\pi i \xi} = e^{-\pi i \xi} \, \frac{\sin \pi \xi}{\pi \xi}$ olur; $\xi = 0$'daki değer $1$, yani $[0, 1]$'in uzunluğudur.
2. @prop:res-gaussian-fourier, $\int e^{-x^2} e^{i\eta x} \, dx = \sqrt\pi \, e^{-\eta^2/4}$ verir. $\eta = -2\pi\xi$ ile dönüşüm $\sqrt\pi \, e^{-\pi^2 \xi^2}$'dir. $0$'daki değeri $\sqrt\pi = \int e^{-x^2} \, dx$'tir.
3. $n$ tek sayıysa çarpan $1 + e^{-2} = 1.1353$'tür. Noktalar, $n$ çift sayıyken eğrinin $0.8647$ katı, $n$ tek sayıyken $1.1353$ katıdır, dolayısıyla sırayla eğrinin altında ve üstünde yer alırlar.
:::

::: answer chk:ftr-l1
1. $\mathbf{1}_{[0,1]}(x) = \chi(x - \frac12)$'dir, dolayısıyla dönüşüm $e^{-\pi i \xi} \frac{\sin \pi \xi}{\pi \xi}$'dir.
2. $e^{-|x|} \cos 2\pi x = \frac12 (e^{2\pi i x} + e^{-2\pi i x}) e^{-|x|}$'in dönüşümü $\frac{1}{1 + 4\pi^2 (\xi - 1)^2} + \frac{1}{1 + 4\pi^2 (\xi + 1)^2}$'dir.
3. Koordinatların yerini değiştiren $A$ matrisi ortogonal ve simetriktir, dolayısıyla @prop:ftr-rules önermesinin 3. maddesi $\hat f(\xi_1, \xi_2) = \hat f(\xi_2, \xi_1)$ verir.
:::

::: answer chk:ftr-convolution
1. Evrişim $\Lambda(x) = \max(1 - |x|, 0)$, yani iki aralığın örtüştüğü kısmın uzunluğudur. Dönüşümü $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$'dir.
2. İki kez kullanılan 2. madde $\hat f\,''(0) = -4\pi^2 \int x^2 f$ verir. $\frac{2}{1 + 4\pi^2 \xi^2} = 2 - 8\pi^2 \xi^2 + \cdots$ olduğundan $\hat f\,''(0) = -16\pi^2$ ve $\int x^2 e^{-|x|} \, dx = 4$ olur.
3. Kutu sürekli değildir, dolayısıyla $C^1$ değildir ve integrallenebilir bir türevi yoktur. Dönüşümü yalnızca $\frac{1}{\pi|\xi|}$ gibi azalır.
:::

::: answer chk:ftr-gaussian
1. $e^{-\pi y^2/4}$, $\delta = \frac14$ ile $e^{-\pi \delta y^2}$'dir ve dönüşümü $2 e^{-4\pi \xi^2}$'dir. $1$ kadar öteleme bunu $e^{-2\pi i \xi}$ ile çarpar, dolayısıyla dönüşüm $2 e^{-2\pi i \xi} e^{-4\pi \xi^2}$'dir.
2. $M_2 = \frac{1}{2\pi} M_0 = \frac{1}{2\pi}$ ve $M_4 = \frac{3}{2\pi} M_2 = \frac{3}{4\pi^2}$ olur. Formül $\frac{2!}{1! \cdot 4\pi}$ ve $\frac{4!}{2! \cdot 16\pi^2}$, yani aynı değerleri verir.
3. $A = \operatorname{diag}(1, 4)$ ve $\sqrt{\det A} = 2$'dir, dolayısıyla dönüşüm $\frac12 e^{-\pi (\xi_1^2 + \xi_2^2/4)}$'tür.
:::

::: answer chk:ftr-schwartz
1. Birincisi evet: bir polinom ile Gauss fonksiyonunun çarpımıdır. İkincisi hayır: $\sin(e^{x^2})$'nin $k$-inci türevi $(2x)^k e^{k x^2} \sin^{(k)}(e^{x^2})$ terimini içerir ve $k = 4 > \pi$ için bunun $e^{-\pi x^2}$ ile çarpımı sınırsızdır.
2. $x e^{-\pi x^2}$'nin maksimumu $x = (2\pi)^{-1/2}$ noktasındadır ve değeri $(2\pi)^{-1/2} e^{-1/2} = 0.24197$'dir.
3. $\alpha = (1, 0)$ ve $\beta = (0, 1)$ alın. Sabit $\frac{-2\pi i}{2\pi i} = -1$'dir ve $g = \partial_1 (x_2 f) = x_2 \, \partial_1 f$ olur. Demek ki $\xi_1 \, \partial_2 \hat f = -\widehat{x_2 \, \partial_1 f}$'dir.
:::

::: answer chk:ftr-inversion
1. İki taraf da $\int e^{-2\pi y^2} \, dy = \frac{1}{\sqrt2}$'dir.
2. $\check g(x) = \int e^{-\pi \xi^2} e^{2\pi i (x + 1) \xi} \, d\xi = e^{-\pi (x + 1)^2}$.
3. @ex:ftr-four örneğinin Cauchy satırı gereğince $f(x) = \frac{1}{\pi (1 + x^2)}$'dir. Böyle başka her $f$, @cor:ftr-injective gereğince bununla hemen her yerde çakışır.
:::

::: answer chk:ftr-table
1. $C(x) = \frac{1}{\pi(1 + x^2)}$ olmak üzere $\frac{1}{a^2 + x^2} = \frac{\pi}{a^2} \, C(\frac{x}{a})$'dır. @prop:ftr-rules önermesinin 3. maddesi $\frac{\pi}{a} e^{-2\pi a |\xi|}$ dönüşümünü verir.
2. Bu, $\int \hat \Lambda(\xi) e^{2\pi i \xi / 2} \, d\xi = \Lambda(\frac12) = \frac12$'nin gerçek kısmıdır.
3. Serinin ilk terimi, $\Gamma(\frac52) = \frac{3\sqrt\pi}{4}$ olmak üzere $\frac{(z/2)^{3/2}}{\Gamma(5/2)}$'dir. Demek ki dönüşümün $0$'daki değeri $\frac{\pi^{3/2}}{\Gamma(5/2)} = \frac{4\pi}{3}$'tür.
:::

::: answer chk:ftr-link-p3
1. $\varphi(t) = \hat\chi(-\frac{t}{2\pi}) = \frac{\sin(t/2)}{t/2}$.
2. Bir dağılımın yoğunluğu olmak zorunda değildir; örneğin bir nokta kütlesinin ya da Cantor dağılımının yoğunluğu yoktur. @cor:ftr-injective, $L^1$'deki fonksiyonlarla ilgilidir, dolayısıyla yalnızca yoğunluğu olan dağılımları kapsar.
3. $\hat f(\xi) = \int_0^\infty e^{-(1 + 2\pi i \xi) x} \, dx = \frac{1}{1 + 2\pi i \xi}$ ve $\varphi(t) = \frac{1}{1 - it}$ olur. O zaman $|\varphi(t)| = (1 + t^2)^{-1/2}$'dir ve bu integrallenebilir değildir. Olamaz da, çünkü yoğunluğun $0$'da bir sıçraması vardır ve @prop:chf-density onu sürekli yapardı.
:::

## Çözümler

::: solution exr:ftr-exp-scaled
Doğrudan hesap $\int e^{-a|x|} e^{-2\pi i x \xi} \, dx = 2 \operatorname{Re} \int_0^\infty e^{-(a + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{a + 2\pi i \xi} = \frac{2a}{a^2 + 4\pi^2 \xi^2}$ verir. $\delta = a$ ile @prop:ftr-rules önermesinin 3. maddesi gereğince dönüşüm $\frac1a \cdot \frac{2}{1 + 4\pi^2 \xi^2 / a^2}$, yani aynı fonksiyondur. $\xi = 0$'da değeri $\frac2a = \int e^{-a|x|} \, dx$'tir.
:::

::: solution exr:ftr-gaussian-scaled
$\delta = a$ ile @thm:ftr-gaussian teoreminin 2. maddesi $a^{-1/2} e^{-\pi \xi^2 / a}$ verir. $a = \frac{1}{2\pi}$ ile $e^{-x^2/2}$'nin dönüşümü $\sqrt{2\pi} \, e^{-2\pi^2 \xi^2}$'dir. Dönüşüm, ancak ve ancak $a^{-1/2} = 1$ ve $\frac1a = a$, yani $a = 1$ ise fonksiyona eşittir.
:::

::: solution exr:ftr-interval
$\int_a^b e^{-2\pi i x \xi} \, dx = \frac{e^{-2\pi i a \xi} - e^{-2\pi i b \xi}}{2\pi i \xi} = e^{-\pi i (a + b) \xi} \, \frac{\sin \pi (b - a) \xi}{\pi \xi}$. $c = \frac{a + b}{2}$ ve $\ell = b - a$ ile, iki uç nokta dışında, $\mathbf{1}_{[a,b]}(x) = \chi(\frac{x - c}{\ell})$'dir. @prop:ftr-rules önermesinin 3 ve 1. maddeleri $\ell \, \hat\chi(\ell \xi) \, e^{-2\pi i c \xi}$, yani aynı fonksiyonu verir. $|\sin t| \le |t|$ olduğundan modül en çok $\ell$'dir; ayrıca en çok $\frac{1}{\pi |\xi|}$'dir ve bu $0$'a yakınsar.
:::

::: solution exr:ftr-modulated
$\cos 2\pi a x = \frac12 (e^{2\pi i a x} + e^{-2\pi i a x})$'tir, dolayısıyla dönüşüm $\frac12 \big( e^{-\pi (\xi - a)^2} + e^{-\pi (\xi + a)^2} \big)$'dir. $a = 2$ için $\pm 2$ merkezli, yükseklikleri $\frac12$'ye yakın iki tümseği vardır ve $0$'ın yakınında kütlesi azdır. $a$ frekanslı salınım, dönüşümün kütlesini $\pm a$'ya taşır.
:::

::: solution exr:ftr-triangle
1. $\Lambda$ çift fonksiyondur, dolayısıyla $k = 2\pi\xi$ ile $\hat \Lambda(\xi) = 2 \int_0^1 (1 - x) \cos kx \, dx$ olur. Kısmi integrasyon $\int_0^1 (1 - x) \cos kx \, dx = \frac{1 - \cos k}{k^2}$ verir. Demek ki, Kısım 5.7'deki gibi, $\hat\Lambda(\xi) = \frac{2 (1 - \cos 2\pi\xi)}{4\pi^2 \xi^2} = \frac{\sin^2 \pi \xi}{\pi^2 \xi^2}$'dir.
2. @thm:ftr-convolution gereğince $\Lambda * \Lambda$'nın dönüşümü $\hat\Lambda^2$'dir ve bu integrallenebilirdir. $\Lambda * \Lambda$ süreklidir, dolayısıyla @thm:ftr-inversion teoreminin 2. maddesi $0$'da $\int \hat\Lambda^2 = (\Lambda * \Lambda)(0) = \int \Lambda(y) \Lambda(-y) \, dy = 2 \int_0^1 (1 - x)^2 \, dx = \frac23$ verir.
:::

::: solution exr:ftr-derivative-gaussian
1. @prop:ftr-derivative önermesinin 2. maddesi $\hat g\,' = \widehat{-2\pi i x g}$ verir. $\hat g\,'(\xi) = -2\pi \xi e^{-\pi\xi^2}$ olduğundan $\widehat{xg}(\xi) = \frac{-2\pi\xi}{-2\pi i} e^{-\pi\xi^2} = -i\xi e^{-\pi\xi^2}$ olur.
2. 2\. maddeyi iki kez uygulayınca $\hat g\,'' = \widehat{(-2\pi i x)^2 g} = -4\pi^2 \widehat{x^2 g}$ olur. $\hat g\,''(\xi) = (4\pi^2 \xi^2 - 2\pi) e^{-\pi\xi^2}$ olduğundan $\widehat{x^2 g}(\xi) = (\frac{1}{2\pi} - \xi^2) e^{-\pi\xi^2}$ olur.
3. $\hat h(\xi) = (\frac{1}{2\pi} - \xi^2 - \frac{1}{4\pi}) e^{-\pi\xi^2} = -(\xi^2 - \frac{1}{4\pi}) e^{-\pi\xi^2} = -h(\xi)$. 1\. madde, $\widehat{xg}$'nin $\xi \mapsto \xi g(\xi)$ fonksiyonunun $-i$ katı olduğunu söyler. Bunlar Bölüm 6'nın $-1$ ve $-i$ özdeğerleridir.
:::

::: solution exr:ftr-slow-decay
1. $0$'ın yakınında $x^{a-1}$, $a > 0$ olduğundan integrallenebilirdir; $e^{-x}$ de kuyruğu integrallenebilir yapar. Gerçek $s > 0$ için $y = sx$ değişken değişikliği $\int_0^\infty x^{a-1} e^{-sx} \, dx = \Gamma(a) s^{-a}$ verir. İki taraf da $\operatorname{Re} s > 0$ üzerinde holomorftur: sol taraf, $\operatorname{Re} s \ge \sigma > 0$ üzerinde $x^{a-1}(1 + x) e^{-\sigma x}$ baskın fonksiyonuyla, integral altında türev almayla. Özdeşlik teoremi gereğince orada çakışırlar. $s = 1 + 2\pi i \xi$ koyun.
2. $|\hat f_a(\xi)| = \Gamma(a) (1 + 4\pi^2 \xi^2)^{-a/2}$'dir ve bu, $\Gamma(a) (2\pi |\xi|)^{-a}$ gibi davranır. $a \le 1$ için bu integrallenebilir değildir. Verilen $p > 0$ için, $a = \min(p, 1)/2$ ile $f_a$'nın dönüşümü $O(|\xi|^{-p})$ değildir.
:::

::: solution exr:ftr-radial-plane
1. @prop:ftr-radial gereğince $\rho = |\xi|$ ile $\xi = (\rho, 0)$ alabiliriz. $x = (r \cos\theta, r\sin\theta)$ kutupsal koordinatlarında, @thm:cvar-polar ve @thm:fub-fubini gereğince $\hat f(\xi) = \int_0^\infty g(r) \big( \int_0^{2\pi} e^{-2\pi i \rho r \cos\theta} \, d\theta \big) r \, dr = 2\pi \int_0^\infty g(r) J_0(2\pi\rho r) \, r \, dr$ olur.
2. Gauss fonksiyonu $\int_0^\infty e^{-\pi r^2} J_0(2\pi\rho r) \, r \, dr = \frac{1}{2\pi} e^{-\pi\rho^2}$ verir. $e^{-|x|}$ için, $n = 2$ ile @eq:ftr-exp-rn $\frac{2\pi}{(1 + 4\pi^2\rho^2)^{3/2}}$'dir, dolayısıyla $\int_0^\infty e^{-r} J_0(2\pi\rho r) \, r \, dr = (1 + 4\pi^2\rho^2)^{-3/2}$ olur.
:::

::: solution exr:ftr-multiplication-check
@eq:ftr-multiplication eşitliğinin sol tarafı $\int_{-1/2}^{1/2} \frac{2}{1 + 4\pi^2 y^2} \, dy$'dir. $u = 2\pi y$ ile bu, $\frac{2}{\pi} \int_0^\pi \frac{du}{1 + u^2} = \frac2\pi \arctan \pi$'ye eşittir. Sağ taraf $\int e^{-|x|} \hat\chi(x) \, dx$, yani ifadedeki integraldir.
:::

::: solution exr:ftr-heat
1. Sabit $t$ için $x$'e göre dönüşüm alın. @eq:ftr-decay gereğince $\widehat{\partial_x^2 u} = -4\pi^2 \xi^2 \hat u$'dur, dolayısıyla her $\xi$ için $\partial_t \hat u(t, \xi) = -4\pi^2 \xi^2 \hat u(t, \xi)$ olur. $t \to 0$ iken $\hat u(t, \xi) \to \hat f(\xi)$ olduğundan çözüm $\hat u(t, \xi) = e^{-4\pi^2 t\xi^2} \hat f(\xi)$'dir.
2. $\delta = 4\pi t$ ile $K_t = G_\delta$'dır, dolayısıyla @eq:ftr-gauss-kernel gereğince $\hat K_t(\xi) = e^{-4\pi^2 t \xi^2}$ olur. @thm:ftr-convolution gereğince $K_t * f$'nin dönüşümü $\hat u(t, \cdot)$'dir ve @cor:ftr-injective $u(t, \cdot) = K_t * f$ verir. $t$ süresince ısı akışı, $\delta = 4\pi t$ ile @eq:ftr-gauss-means Gauss ortalamasıdır.
:::

::: solution exr:ftr-lean
Mathlib'deki integral, integrallenebilir olmayan bir fonksiyon için $0$ olan Bochner integralidir. $f$ integrallenebilir değilse, hiçbir $\xi$ için $x \mapsto e^{-2\pi i x \xi} f(x)$ de integrallenebilir değildir, çünkü ikisinin modülü aynıdır. Demek ki `𝓕 f = 0` olur ve limit hemen geçerlidir. Üçüncü örnek bunu, integrandın ancak ve ancak `f` integrallenebilirse integrallenebilir olduğunu söyleyen `Real.fourierIntegral_convergent_iff` ile ispatlar. İkinci örnek $|\hat f(\xi)| \le \lVert f \rVert_1$ sınırıdır.

```lean
import Mathlib

open Filter MeasureTheory
open scoped Topology FourierTransform RealInnerProductSpace

example (f : ℝ → ℂ) : Tendsto (𝓕 f) (cocompact ℝ) (𝓝 0) :=
  Real.zero_at_infty_fourier f

example (f : ℝ → ℂ) (ξ : ℝ) : ‖𝓕 f ξ‖ ≤ ∫ x, ‖f x‖ :=
  Real.norm_fourier_le_integral_norm f ξ

example (f : ℝ → ℂ) (hf : ¬ Integrable f) : 𝓕 f = 0 := by
  ext ξ
  rw [Real.fourier_eq, Pi.zero_apply]
  exact integral_undef fun h => hf ((Real.fourierIntegral_convergent_iff ξ).1 h)
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:ftr-trapezoid
Paketin `TestTrapezoidError` testi, on noktanın hepsinde hatanın en çok $2 \cdot 10^{-8}$ farkla $\frac{h^2}{6} = 1.6667 \cdot 10^{-5}$ olduğunu ve $[-40, 40]$ üzerindeki toplamın kapalı biçimle en çok $10^{-12}$ farkla uyuştuğunu kontrol eder. $\theta = 2\pi h \xi$ ile $w = q e^{-i\theta}$ olsun. $h\mathbb{Z}$ üzerindeki toplam $h \big( 1 + \frac{w}{1 - w} + \frac{\overline w}{1 - \overline w} \big) = h \, \frac{1 - |w|^2}{|1 - w|^2} = \frac{h(1 - q^2)}{1 - 2q\cos\theta + q^2}$'dir. $\xi = 0$'da bu, testin $2.0000167$ olarak verdiği $h \frac{1 + q}{1 - q} = h \coth \frac h2$'dir. $\coth y = \frac1y + \frac y3 + O(y^3)$ olduğundan $h \coth \frac h2 = 2 + \frac{h^2}{6} + O(h^4)$ olur. Öbür $\xi$'lerde, sabit $\xi$ için kapalı biçimi $h$'ye göre açın: hata $\frac{h^2}{6} + O(h^4)$'tür. Bölüm 7 bu hatayı $\sum_{k \ne 0} \hat f(\xi + \frac kh) \approx \sum_{k \ne 0} \frac{h^2}{2\pi^2 k^2} = \frac{h^2}{6}$ olarak açıklar.
:::

::: hint exr:ftr-rl-translation
$x \mapsto x - h$ değişken değişikliği $\hat f(\xi) = e^{2\pi i h \cdot \xi} \int f(x - h) e^{-2\pi i x \cdot \xi} \, dx$ verir. $\hat f(\xi)$ için iki formülün ortalamasını alın. $|\xi| \to \infty$ iken $|h| = \frac{1}{2|\xi|} \to 0$ olur.
:::

::: hint exr:ftr-schwartz-bounds
1\. madde için $\int |f| \le \int \frac{dx}{1 + x^2} \cdot \sup (1 + x^2)|f|$'dir. 2\. madde için, $\alpha = \beta = 1$ ile @eq:ftr-schwartz-rule eşitliğinin çarpanının modülü $1$'dir ve $g = (xf)' = f + x f'$'dür; 1. maddeyi $g$'ye uygulayın. 3\. madde için $\hat f = f$ ve $\lVert f \rVert_{1,1} = 2\pi \sup x^2 e^{-\pi x^2} = \frac2e$'dir. Sağ taraf $\pi \big( 1 + \frac2e + \frac{1}{\pi e} + \frac{8}{\pi e^2} \big)$'dir.
:::

::: hint exr:ftr-abel-inversion
$C$ Cauchy yoğunluğuyla $P_t(x) = \frac1t C(\frac xt)$'dir, dolayısıyla @prop:ftr-rules önermesinin 3. maddesi ve Cauchy satırı $\hat P_t$'yi verir. 2\. madde için @thm:ftr-multiplication teoremini, @ex:ftr-four örneğinin 2. maddesi ve @prop:ftr-rules önermesinin 3. maddesi gereğince dönüşümü $P_t(y - x)$ olan $g(\xi) = e^{2\pi i x \xi} e^{-2\pi t|\xi|}$ ile uygulayın. $\int_{|x| > \eta} P_t = 1 - \frac2\pi \arctan \frac\eta t$ kuyrukları $0$'a yakınsar.
:::

::: hint exr:ftr-gaussian-ode
@prop:ftr-derivative önermesinin 2. maddesi gereğince $\hat g\,'$, $-2\pi i x g = i g'$ fonksiyonunun dönüşümüdür ve 1. madde gereğince bu, $i \cdot 2\pi i \xi \hat g = -2\pi \xi \hat g$'dir. O zaman $(e^{\pi\xi^2} \hat g)' = 0$ ve $\hat g(0) = \int e^{-\pi x^2} \, dx = 1$ olur. 3\. madde için $e^{-\pi|x|^2}$, tek değişkenli fonksiyonların çarpımıdır ve Fubini teoremi dönüşümünü bir çarpıma ayırır.
:::

::: hint exr:ftr-fourier-integral
$F$ çift fonksiyon olduğunda $\hat F(\xi) = 2 \int_0^\infty F(\alpha) \cos 2\pi \xi \alpha \, d\alpha$ ve $F(x) = 2 \int_0^\infty \hat F(\xi) \cos 2\pi x \xi \, d\xi$ olur; $q = 2\pi\xi$ koyun. Tek kısım bir sinüs formülü verir ve ikisini toplamak $\pi F(x) = \int_0^\infty dq \int F(\alpha) \cos q(x - \alpha) \, d\alpha$ verir. Fourier, $q$ üzerinden integrali $q = k \, dq$ noktaları üzerinden bir toplam, yani $\frac{2\pi}{dq}$ periyotlu bir kosinüs serisi olarak ele alır, $Q$'yu bu serinin katsayılarından bulur ve $dq \to 0$ alır. Bu, bir limit ile sonsuz bir toplamın yerini değiştirir. Kutu için @prop:ftr-dirichlet-integral her noktada limiti, sıçramalarda $\frac12$ değeriyle, verir.
:::

::: hint exr:ftr-schwartz-book
1\. madde için, her $x^\alpha \partial^\beta f$ sınırlıysa $|x|^2 = \sum_j x_j^2$ eşitliği $|x^\alpha \partial^\beta f(x)| \le |x|^{-2} \sum_j \lVert f \rVert_{\alpha + 2e_j, \beta}$ verir ve bu, azalmayı gösterir; yarı normları $(1 + |x|^2)^N$ ağırlıklarıyla karşılaştırın. 2\. madde için $\lVert g \rVert_p^p \le \lVert g \rVert_\infty^{p-1} \lVert g \rVert_1$'dir ve $\lVert g \rVert_1 \le C \sup (1 + |x|^2)^n |g(x)|$, $g = f_k - f$'nin yarı normlarının sonlu bir toplamından büyük değildir. 3\. madde için $T(\hat\varphi)$ tanımlı olmalıdır, bu da $\hat\varphi \in \mathcal{S}$ olmasını gerektirir; @thm:ftr-multiplication ise $T$, $f \in L^1$ ile çarpıp integral alma olduğunda bunun $\hat f$ ile uyuştuğunu gösterir.
:::
