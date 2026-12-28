---
title: "Evrişim, türevler ve azalma"
source: content/N8-fourier-analysis/05-fourier-transform/03-ftr-convolution.md
source_hash: "47a3b628"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f, g \in L^1(\mathbb{R}^n)$ için $(f * g)(x) = \int_{\mathbb{R}^n} f(x - y) \, g(y) \, dy$ evrişimi hemen her $x$ için mutlak yakınsar ve $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ olur (@def:fub-convolution, @prop:fub-convolution-l1). Çember üzerinde evrişim, katsayıların çarpımına dönüşür (@thm:fser-convolution). $\mathbb{R}^n$ üzerinde ispat, integrallerin aynı biçimde yer değiştirmesidir ve hiçbir çarpan ortaya çıkmaz.

::: theorem thm:ftr-convolution (Evrişim teoremi)
$f, g \in L^1(\mathbb{R}^n)$ olsun. O zaman her $\xi \in \mathbb{R}^n$ için $\widehat{f * g}(\xi) = \hat f(\xi) \, \hat g(\xi)$ olur.
:::

::: proof
$(x, y) \mapsto f(x - y) g(y) e^{-2\pi i x \cdot \xi}$ fonksiyonu $\mathbb{R}^n \times \mathbb{R}^n$ üzerinde integrallenebilirdir, çünkü Tonelli teoremi (@thm:fub-tonelli) gereğince modülünün integrali $\lVert f \rVert_1 \lVert g \rVert_1$'dir. @thm:fub-fubini gereğince önce $x$'e göre integral alabiliriz. $e^{-2\pi i x \cdot \xi} = e^{-2\pi i (x - y) \cdot \xi} e^{-2\pi i y \cdot \xi}$ yazıp $x = z + y$ koyunca şu elde edilir:
$$ \widehat{f * g}(\xi) = \int_{\mathbb{R}^n} g(y) \, e^{-2\pi i y \cdot \xi} \Big( \int_{\mathbb{R}^n} f(z) \, e^{-2\pi i z \cdot \xi} \, dz \Big) dy = \hat f(\xi) \, \hat g(\xi) . $$
:::

::: lean thm:ftr-convolution
:::

$L^1(\mathbb{R}^n)$'de evrişimin birim elemanı yoktur. Her $f$ için $f * u = f$ ise $\hat f \hat u = \hat f$ olur ve dönüşümünün hiç sıfırı olmayan $f(x) = e^{-\pi |x|^2}$ ile bu, $\hat u = 1$ olmasını gerektirir. Bu, @thm:ftr-riemann-lebesgue ile çelişir. Kısım 5.6, Bölüm 2'nin birim yerine iyi çekirdekler koyması gibi, birimin yerine bir Gauss fonksiyonları ailesi koyar.

$x$'e göre türev alma $2\pi i \xi_j$ ile çarpmaya, $x_j$ ile çarpma da $\xi$'ye göre türev almaya dönüşür. $\frac{\partial}{\partial x_j}$ yerine $\partial_j$ yazarız.

::: proposition prop:ftr-derivative (Türevler ve momentler) {lean="none: this library has it only in one variable, not in every dimension"}
$f \in L^1(\mathbb{R}^n)$ ve $1 \le j \le n$ olsun.

1. $f$, $C^1$ ise ve $\partial_j f \in L^1(\mathbb{R}^n)$ ise $\widehat{\partial_j f}(\xi) = 2\pi i \xi_j \, \hat f(\xi)$ olur.
2. $x_j f \in L^1(\mathbb{R}^n)$ ise $\hat f$'nin $\xi_j$'ye göre sürekli bir kısmi türevi vardır ve $g(x) = -2\pi i x_j f(x)$ olmak üzere $\frac{\partial \hat f}{\partial \xi_j}(\xi) = \widehat{g}(\xi)$ olur.
:::

::: proof
Madde 1. $j = 1$ alın ve $t \in \mathbb{R}$ olmak üzere $x = (t, x')$ yazın. @thm:fub-fubini gereğince hemen her $x'$ için hem $f(\cdot, x')$ hem $\partial_1 f(\cdot, x')$, $\mathbb{R}$ üzerinde integrallenebilirdir. Böyle bir $x'$ için $f(t, x') = f(0, x') + \int_0^t \partial_1 f(s, x') \, ds$ fonksiyonunun $t \to \pm \infty$ iken limitleri vardır ve $f(\cdot, x')$ integrallenebilir olduğundan bu limitler $0$'dır. $[-R, R]$ üzerinde kısmi integrasyon, $R \to \infty$ iken şunu verir:
$$ \int_{\mathbb{R}} \partial_1 f(t, x') \, e^{-2\pi i t \xi_1} \, dt = 2\pi i \xi_1 \int_{\mathbb{R}} f(t, x') \, e^{-2\pi i t \xi_1} \, dt . $$
$e^{-2\pi i x' \cdot \xi'}$ ile çarpın ve $x'$ üzerinden integral alın.

Madde 2. $f(x) e^{-2\pi i x \cdot \xi}$ ifadesinin $\xi_j$'ye göre türevi $-2\pi i x_j f(x) e^{-2\pi i x \cdot \xi}$'dir; modülü $2\pi |x_j f(x)|$'tir ve bu, $\xi$'ye bağlı olmayan integrallenebilir bir sınırdır. @thm:mct-parameter-derivative gereğince integral işareti altında türev alabiliriz. Türev $\hat g$'dir ve @thm:ftr-riemann-lebesgue gereğince süreklidir.
:::

İki maddeyi yinelemek, çoklu indisler için kuralları verir. $\alpha = (\alpha_1, \dots, \alpha_n)$ için $x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$, $\partial^\alpha = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n}$ ve $|\alpha| = \alpha_1 + \dots + \alpha_n$ yazın. $f$, $C^k$ ise ve $|\alpha| \le k$ için $\partial^\alpha f \in L^1$ ise şu geçerlidir:
$$ \widehat{\partial^\alpha f}(\xi) = (2\pi i \xi)^\alpha \hat f(\xi) , \qquad |\xi^\alpha| \, |\hat f(\xi)| \le (2\pi)^{-|\alpha|} \lVert \partial^\alpha f \rVert_1 . $$ {#eq:ftr-decay}
$\alpha = 0$ ve $|\alpha| = k$ olan $\alpha$'lar üzerinden toplam almak $|\hat f(\xi)| \le C (1 + |\xi|)^{-k}$ verir. $\partial^\alpha f$'ye uygulanan @thm:ftr-riemann-lebesgue bunu $|\xi|^k \hat f(\xi) \to 0$ biçiminde keskinleştirir. $|\alpha| \le k$ için $x^\alpha f \in L^1$ ise $\hat f$, $C^k$ olur. Bu, Kısım 1.4'ün sözlüğüdür (@prop:fser-decay): $f$'nin pürüzsüzlüğü $\hat f$'nin azalmasını, $f$'nin azalması $\hat f$'nin pürüzsüzlüğünü verir.

Kısım 5.1'in çiftleri iki yanı da gösterir. $e^{-|x|}$ fonksiyonu $0$'da türevlenebilir değildir, ama integrallenebilir $-\operatorname{sign}(x) e^{-|x|}$ fonksiyonunun integralidir. 1\. madde böyle fonksiyonlar için de aynı kısmi integrasyonla geçerlidir, dolayısıyla $|\xi \hat f(\xi)|$ sınırlıdır. Dönüşümü ise $\xi^{-2}$ gibi, yani sınırdan bir kuvvet daha hızlı azalır. Nedeni şudur: türev $0$'da $-2$ kadar sıçrar ve bir sıçrama, gösterge fonksiyonundaki gibi, $\frac{1}{\xi}$ çarpanı getirir. @fig:ftr-smoothness içindeki resim onu logaritmik ölçekte Gauss fonksiyonuyla karşılaştırıyor. Gauss fonksiyonunun bütün türevleri integrallenebilirdir ve dönüşümü her kuvvetten hızlı azalır. Öbür yönde, $e^{-|x|}$ hızlı azalır, dolayısıyla dönüşümü pürüzsüzdür. Gösterge fonksiyonunun $\frac{\sin \pi \xi}{\pi \xi}$ dönüşümü ise analitiktir bile, çünkü gösterge fonksiyonunun desteği kompakttır.

::: figure fig:ftr-smoothness {fig=n8-ftr-smoothness width=0.95}
(a) $0$'da bir köşesi olan $e^{-|x|}$ ve pürüzsüz $e^{-\pi x^2}$. (b) $[0, 3]$ üzerinde logaritmik ölçekte dönüşümleri $\frac{2}{1 + 4\pi^2 \xi^2}$ (düz çizgi) ve $e^{-\pi \xi^2}$ (kesikli çizgi). $\xi = 3$ noktasında birincisi $0.0056$'dır, yani $\xi^{-2}$ mertebesindedir; ikincisi $5.3 \cdot 10^{-13}$'tür ve çerçevenin altında kalır.
:::

@thm:ftr-convolution ile birlikte bu kurallar, sabit katsayılı diferansiyel denklemleri cebire dönüştürür. Örneğin $\mathbb{R}$ üzerinde $u - u'' = f$ denklemi $(1 + 4\pi^2 \xi^2) \hat u = \hat f$ olur, dolayısıyla $\hat u = \frac12 \cdot \frac{2}{1 + 4\pi^2 \xi^2} \hat f$'dir. @ex:ftr-four örneğinin 2. maddesi gereğince bu, $\frac12 e^{-|x|} * f$ fonksiyonunun dönüşümüdür. Kısım 5.6 dönüşümün birebir olduğunu gösterince, sürekli ve integrallenebilir bir $f$ için $u = \frac12 e^{-|x|} * f$, $u$, $u'$ ve $u''$ fonksiyonları integrallenebilir olan biricik $C^2$ çözümüdür. Bölüm 8 aynı çekirdeği $\mathbb{R}^3$'te $\frac{e^{-|x|}}{4\pi |x|}$ olarak bulur.

::: check chk:ftr-convolution
1. $\mathbf{1}_{[-1/2, 1/2]} * \mathbf{1}_{[-1/2, 1/2]}$ evrişimini hesaplayın ve dönüşümünü @thm:ftr-convolution ile bulun.
2. @prop:ftr-derivative önermesinin 2. maddesini kullanarak $\int x^2 e^{-|x|} \, dx$ integralini $\frac{2}{1 + 4\pi^2 \xi^2}$ fonksiyonunun $0$'daki ikinci türevinden hesaplayın.
3. @eq:ftr-decay, $k = 1$ ile $\mathbf{1}_{[-1/2, 1/2]}$'ye neden uygulanamaz?
:::
