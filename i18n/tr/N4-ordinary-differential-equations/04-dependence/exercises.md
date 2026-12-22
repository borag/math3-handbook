---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/04-dependence/exercises.md
source_hash: "5e46b41c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dep-gronwall-2u {level=1}
$u$, $[0, 1]$ aralığında sürekli olsun ve $u(t) \le 1 + \int_0^t 2u(s) \, ds$ koşulunu sağlasın. $u(t) \le e^{2t}$ olduğunu gösterin. Eşitliğin sağlandığı bir fonksiyon ve varsayımı sağlayan, $u(1) = 0$ olan bir $u \ge 0$ fonksiyonu bulun.
:::

::: exercise exr:dep-variational-square {level=1}
$x' = x^2$ denkleminin $x(0) = \xi$ olan çözümü boyunca varyasyonel denklemini yazın, çözün ve sonucu $\varphi_t(\xi) = \xi/(1 - t\xi)$ fonksiyonunun $\xi$'ye göre türeviyle karşılaştırın.
:::

::: exercise exr:dep-divergence {level=1}
Her alanın diverjansını hesaplayın ve akışının alanı koruyup korumadığına karar verin.

1. $x' = y$, $y' = -x^3$.
2. $x' = x - xy$, $y' = -y + xy$.
3. $x' = -x + y^2$, $y' = -2y$.
:::

::: exercise exr:dep-linear-lambda {level=2}
$(x, y)(0) = (\xi, \eta)$ olmak üzere $x' = -x$, $y' = \lambda y$ sistemini ele alın. Çözümü, çözümün $(\xi, \eta)$'ye göre türevini ve $\lambda$'ya göre türevini bulun. $\lambda$'ya göre türevin @eq:dep-parameter-variational denklemini çözdüğünü kontrol edin.
:::

::: exercise exr:dep-initial-time {level=2}
$\mathbf{f}$, $C^1$ sınıfından olsun ve $\mathbf{x}(t; t_0, \boldsymbol{\xi})$, $\mathbf{x}(t_0) = \boldsymbol{\xi}$ olan çözüm olsun. $\partial \mathbf{x} / \partial t_0 = -X(t)\, \mathbf{f}(t_0, \boldsymbol{\xi})$ olduğunu ispatlayın. Burada $X$, $X(t_0) = I$ koşuluyla varyasyonel denklemi çözer. Formülü $x' = tx$ için kontrol edin.
:::

::: exercise exr:dep-volume-rate {level=2}
$\mathbf{f}$, $W$ üzerinde $C^1$ sınıfından olsun ve $D$, @prop:dep-volume içindeki gibi olsun. $\frac{d}{dt} \operatorname{vol} \varphi_t(D) = \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$ olduğunu ispatlayın.
:::

::: exercise exr:dep-rk4-lipschitz {level=2}
$\mathbf{f}$, $\mathbf{y}$'ye göre $L$ sabitiyle bir Lipschitz koşulunu sağlasın. Klasik Runge-Kutta yönteminin artım fonksiyonunun, $\Lambda = L\big(1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3\big)$ sabitiyle bir Lipschitz koşulunu sağladığını gösterin.
:::

::: exercise exr:dep-euler-local {level=2}
$y' = y$, $y(0) = 1$ üzerinde Euler yöntemi için yerel hata $\tau(t, h)$'yi kesin olarak bulun. $h = 1/N$ ile $t = 1$ noktasındaki global hatanın $e - (1 + h)^{1/h}$ olduğunu ve küçük $h$ için yaklaşık $\tfrac12 e h$ olduğunu gösterin. Sonucu @thm:dep-global-error ile karşılaştırın.
:::

::: exercise exr:dep-heun-global {level=2}
$[0, 1]$ aralığında $y' = -y$, $y(0) = 1$ üzerinde Heun yöntemi için şunları yapın: $\boldsymbol{\Phi}$ ve $\Lambda$'yı bulun, yerel hatanın en çok $\tfrac16 h^3$ olduğunu gösterin ve $h = 0.1$ için @thm:dep-global-error sınırını yazın. $h = 0.1$ için $t = 1$ noktasındaki gerçek hatayı hesaplayın.
:::

::: exercise exr:dep-damped {level=2}
$(x, x')$ için bir sistem olarak yazılan $x'' + cx' + kx = 0$ denklemi için $\det D\varphi_t$'yi bulun. Alanı $1$ olan bir başlangıç durumları diski, $c = 0.5$ olan akışla taşınıyor. $t = 4$ anında alanı nedir? Cevap $k$'ye bağlı mıdır?
:::

::: exercise exr:dep-second-variation {level=2}
$f$, $\mathbb{R}$ üzerinde $C^2$ sınıfından olsun, $x(t; \xi)$, $x' = f(x)$, $x(0) = \xi$ problemini çözsün ve $X = \partial x/\partial \xi$ olsun. $Y = \partial^2 x/\partial \xi^2$ fonksiyonunun $Y(0) = 0$ ile $Y' = f'(x) Y + f''(x) X^2$ denklemini çözdüğünü gösterin. Bunu $f(x) = x^2$ için @exr:dep-variational-square ile kontrol edin.
:::

::: exercise exr:dep-order-compute {level=2 compute=true}
@alg:dep-order (`Order` fonksiyonu) ile, sarkacın $[0, 10]$ aralığında $(1, 0)$ noktasından başlayan çözümü için klasik Runge-Kutta yönteminin mertebesini $n = 50, 100, 200, 400$ için ölçün. Sonra aynı yöntemin mertebesini $[0, 1]$ aralığında $y' = \sqrt{t}$, $y(0) = 0$ için ölçün ve sonucu açıklayın.
:::

::: exercise exr:dep-lean {level=2 lean=true}
Lean'de Mathlib ile şunu ispatlayın: $[0, b]$ üzerinde $\lVert f(0) \rVert \le 1$ ve $\lVert f'(x) \rVert \le 2 \lVert f(x) \rVert$ koşullarını sağlayan bir $f$ fonksiyonu için $\lVert f(x) \rVert \le e^{2x}$ olur. Bunun için `norm_le_gronwallBound_of_norm_deriv_right_le` teoremini kullanın. Sonra `discrete_gronwall` teoreminden, $u_0 = 0$ olmak üzere $u_{n+1} \le (1 + h) u_n + C$ eşitsizliğinin $u_n \le nCe^{nh}$ verdiğini ispatlayın.
:::

::: lean exr:dep-lean
:::

::: exercise exr:dep-gronwall-zero {level=3}
$u \ge 0$, $[a, b]$ üzerinde sürekli olsun ve $u(t) \le \int_a^t \beta(s) u(s) \, ds$ koşulunu sağlasın. Burada $\beta \ge 0$ süreklidir. $u = 0$ olduğunu gösterin. Bunu kullanarak, yerel Lipschitz olan bir $\mathbf{f}$ için $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ çözümlerinin tekliğinin, büzülme ilkesini kullanmayan bir ispatını verin.
:::

::: exercise exr:dep-abel {level=3}
$y_1$ ve $y_2$, $p$ ve $q$ sürekli olmak üzere $y'' + p(t) y' + q(t) y = 0$ denklemini çözsün. @lem:dep-det yardımıyla $w = y_1 y_2' - y_1' y_2$ Wronskiyeninin $w(t) = w(t_0) \exp\big(-\int_{t_0}^t p\big)$ eşitliğini sağladığını gösterin. $w$'nin ya hiçbir zaman $0$ olmadığını ya da her zaman $0$ olduğunu çıkarın.
:::

::: exercise exr:dep-variable-steps {level=3}
@thm:dep-global-error içindeki $C$ ve $\Lambda$ sabitlerine sahip $p$ mertebeli bir yöntem, $h_k = t_{k+1} - t_k \le h$ olan değişken adımlarla ve kesin bir başlangıçla kullanılsın. $\lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert \le (C h^p / \Lambda)\big(e^{\Lambda(t_k - t_0)} - 1\big)$ olduğunu ispatlayın.
:::

::: exercise exr:dep-gronwall-paper {level=4 source=gronwall1919}
Grönwall'ın notu [@gronwall1919] şu lemmayı kullanır. $z$, $[x_0, x_0 + h]$ üzerinde sürekli ise ve $M, A \ge 0$ sabitleri için $0 \le z(x) \le \int_{x_0}^x \big( M z(s) + A \big) \, ds$ ise $0 \le z(x) \le A h e^{Mh}$ olur. Lemmayı @cor:dep-gronwall-affine sonucundan türetin ve bu sonucun daha iyi bir sınır verdiğini gösterin. Sonra böyle bir lemmanın, notun incelediği $\big(\mathbf{x}(t; \mu + \Delta\mu) - \mathbf{x}(t; \mu)\big)/\Delta\mu$ fark bölümünü nasıl sınırladığını açıklayın.
:::

::: exercise exr:dep-order-three {level=4 source=hairer1993}
Üç eğimli bir yöntemde $c = (0, \tfrac13, \tfrac23)$, $a_{21} = \tfrac13$, $a_{31} = 0$, $a_{32} = \tfrac23$ ve $b = (\tfrac14, 0, \tfrac34)$ olsun. @prop:dep-rk4-order önermesindeki koşulları ve [@hairer1993, Kısım II.2] kaynağını kullanarak yöntemin mertebesinin $3$ olduğunu, $4$ olmadığını gösterin. Sonra yöntemi $y' = \lambda y$ denklemine uygulayın ve $R(z)$'yi $e^z$'nin Taylor polinomuyla karşılaştırın.
:::
