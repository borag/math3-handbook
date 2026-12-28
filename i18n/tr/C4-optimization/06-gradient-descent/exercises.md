---
title: Alıştırmalar
source: content/C4-optimization/06-gradient-descent/exercises.md
source_hash: "e1aae940"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gdes-one-step {level=1}
$f(x, y) = x^2 + 4y^2$ olsun. $(1, 1)$ noktasından $t = 0.1$ ile bir gradyan adımı atın, $f$ değerini öncesinde ve sonrasında hesaplayın ve @prop:gdes-one-step ile verilen sınırı kontrol edin. Sonra $(1, 1)$ noktasından kesin doğru araması adımını ve bu adımın ulaştığı $f$ değerini bulun.
:::

::: exercise exr:gdes-largest-step {level=1}
@eq:gdes-valley üzerinde $\kappa = 10$ için, sabit $t$ adımıyla gradyan inişinin yinelemelerini kapalı formda yazın. Hangi $t$ değerleri için yinelemeler her başlangıç noktasından yakınsar? $t = 0.2$ için ve $y_0 = 0$ olan bir başlangıç için ne olur?
:::

::: exercise exr:gdes-ls-constant {level=1}
$f(x) = \frac12 \lVert Ax - b \rVert^2$ olsun ve
$$ A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} . $$
$f$ fonksiyonunun $L$, $\mu$ ve $\kappa$ değerlerini $\varphi$ altın oranıyla bulun ve $\kappa = \kappa(A)^2$ olduğunu kontrol edin.
:::

::: exercise exr:gdes-quadratic-steps {level=2}
$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ olsun; burada $A$ simetrik pozitif tanımlıdır, $\mu$ ve $L$ de $A$'nın en küçük ve en büyük özdeğeridir. Sabit $t$ adımının $x_k - x^* = (I - tA)^k (x_0 - x^*)$ verdiğini gösterin. Buradan yöntemin ancak ve ancak $0 < t < 2/L$ ise her başlangıç noktasından yakınsadığını çıkarın. $t > 2/L$ için, $x_0 - x^*$ vektörünün $L$ özdeğerine ait bir özvektör yönünde bileşeni varsa yöntemin ıraksadığını gösterin.
:::

::: exercise exr:gdes-optimal-step {level=2}
@exr:gdes-quadratic-steps alıştırmasındaki kuadratik fonksiyon için bir adımın en kötü çarpanı @eq:gdes-contraction-factor eşitliğindeki gibi $q(t) = \max(\lvert 1 - t\mu \rvert, \lvert 1 - tL \rvert)$ ifadesidir.

1. $q$ fonksiyonunun en küçük değerini $t = 2/(\mu + L)$ noktasında aldığını ve bu değerin $(\kappa - 1)/(\kappa + 1)$ olduğunu gösterin.
2. Bu adımla $f(x_k) - f^* \le \bigl( (\kappa - 1)/(\kappa + 1) \bigr)^{2k} \bigl( f(x_0) - f^* \bigr)$ olduğunu gösterin.
3. $1/L$ adımının $f$ için en kötü çarpanı $(1 - 1/\kappa)^2$ değeridir. İki adımın adım sayılarının oranının $\kappa \to \infty$ iken $2$'ye yakınsadığını gösterin. Sonucu @sec:gdes-strong kısmındaki $52$ ve $28$ sayılarıyla karşılaştırın.
:::

::: exercise exr:gdes-exact-worst {level=2}
@eq:gdes-valley üzerinde kesin doğru aramasını $(\kappa, 1)$ noktasından başlatın. $x_1 = \frac{\kappa - 1}{\kappa + 1} (\kappa, -1)$ olduğunu gösterin ve buradan @prop:gdes-exact-line-search ile verilen sınırın her adımda eşitlikle sağlandığını çıkarın. $(1, 0)$ ya da $(0, 1)$ noktasından yöntemin tek adımda bittiğini gösterin.
:::

::: exercise exr:gdes-box-two-steps {level=2}
$f(x, y) = \frac12 (x - 2)^2 + 2 (y + \frac12)^2$ fonksiyonunu $C = [0, 1]^2$ kutusu üzerinde, $(0, 1)$ noktasından başlayan ve $t = 1/L$ kullanan izdüşümlü gradyan yöntemiyle minimize edin. @alg:cvxs-project-box-ball algoritmasıyla iki adımı elle yapın ve her noktada $f$ değerini verin. Üçüncü adımın $x^* = (1, 0)$ noktasına ulaştığını gösterin ve $G_t(x^*) = 0$ olduğunu kontrol edin.
:::

::: exercise exr:gdes-mapping-zero {level=2}
$f$ dışbükey ve türevlenebilir olsun, $C$ kapalı, dışbükey ve boş olmayan bir küme olsun, $t > 0$ ve $x \in C$ olsun.

1. @thm:cvxs-projection ve @thm:kkt-variational yardımıyla, ancak ve ancak $x$ noktası $f$ fonksiyonunu $C$ üzerinde minimize ediyorsa $G_t(x) = 0$ olduğunu gösterin.
2. $\lVert G_t(x) \rVert \le \lVert \nabla f(x) \rVert$ olduğunu gösterin.
:::

::: exercise exr:gdes-pl-nonconvex {level=2}
$\mathbb{R}$ üzerinde $f(x) = x^2 + 3 \sin^2 x$ olsun.

1. $f$ fonksiyonunun dışbükey olmadığını, $8$-pürüzsüz olduğunu ve tek kritik noktasının $0$ olduğunu gösterin.
2. @eq:cvxf-pl eşitsizliğinin bir $\mu > 0$ için sağlandığını gösterin ve en iyi $\mu$ değerini sayısal olarak tahmin edin.
3. @thm:gdes-strong-rate teoreminin ispatından, $1/8$ adımının her başlangıç noktasından doğrusal olarak yakınsadığını çıkarın [@polyak1963].
:::

::: exercise exr:gdes-convex-rate-proof {level=3}
@thm:gdes-convex-rate teoremini her sabit $t \in (0, 1/L]$ adımı için şu biçimde ispatlayın:
$$ f(x_k) - f^* \le \frac{\lVert x_0 - x^* \rVert^2}{2tk} . $$
Önce $f(x_{j+1}) - f^*$ değerini $\frac{1}{2t} \bigl( \lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2 \bigr)$ ile sınırlayın.
:::

::: exercise exr:gdes-strong-rate-proof {level=3}
$f$ fonksiyonu $\mu$-kuvvetli dışbükey ve $L$-pürüzsüz olsun. Şu eşitsizliği kullanabilirsiniz:
$$ \langle \nabla f(x) - \nabla f(y), x - y \rangle \ge \frac{\mu L}{\mu + L} \lVert x - y \rVert^2 + \frac{1}{\mu + L} \lVert \nabla f(x) - \nabla f(y) \rVert^2 . $$
$2/(\mu + L)$ adımının, ikinci türevler kullanılmadan, $\lVert x_k - x^* \rVert \le \bigl( (\kappa - 1)/(\kappa + 1) \bigr)^k \lVert x_0 - x^* \rVert$ verdiğini ispatlayın.
:::

::: exercise exr:gdes-backtracking-proof {level=3}
$f$ dışbükey ve $L$-pürüzsüz olsun, @alg:gdes-backtracking algoritmasını $c = \frac12$ ile çalıştırın ve $t_{\min} = \min(t_0, \beta/L)$ olsun. Şunu ispatlayın:
$$ f(x_k) - f^* \le \frac{\lVert x_0 - x^* \rVert^2}{2 t_{\min} k} . $$
Teleskopik toplamın değişen adımlarla neden hâlâ işlediğini açıklayın.
:::

::: exercise exr:gdes-projected-rate-proof {level=3}
$f$ fonksiyonu $\mu$-kuvvetli dışbükey ve $L$-pürüzsüz olsun, $C$ kapalı, dışbükey ve boş olmayan bir küme olsun. $x \in C$, $t = 1/L$, $x^+ = P_C(x - t \nabla f(x))$ ve $G = (x - x^+)/t$ olsun.

1. Her $z \in C$ için şu eşitsizliğin geçerli olduğunu gösterin:
$$ f(x^+) \le f(z) + \langle G, x - z \rangle - \frac{t}{2} \lVert G \rVert^2 - \frac{\mu}{2} \lVert x - z \rVert^2 . $$
2. Buradan @thm:gdes-projected-rate teoremindeki $\lVert x_{k+1} - x^* \rVert^2 \le (1 - \mu/L) \lVert x_k - x^* \rVert^2$ hızını çıkarın.
:::

::: exercise exr:gdes-cauchy {level=4 source=cauchy1847}
A. Cauchy, 1847'de $F_1(x) = \dots = F_m(x) = 0$ denklemlerini çözmek için gradyan inişini önerdi. $u = F_1^2 + \dots + F_m^2$ olmak üzere $-\nabla u$ yönünde ilerledi. $\theta$ adımı için doğrusal kısım olan $u(x) - \theta \lVert \nabla u(x) \rVert^2$ ifadesini sıfıra eşitledi ya da $u$ fonksiyonunu doğru boyunca minimize etti.

1. Bu $\theta$ değerini bulun. Bu seçim $u > 0$ olan bir noktada başarısız olabilir mi? Bir örnek verin.
2. $x^2 - 2 = 0$ için adımın Newton adımının yarısı olduğunu ve her $x_0 > 0$ başlangıç noktasından $\sqrt2$ sayısına, $\frac12$ çarpanıyla doğrusal olarak yakınsadığını gösterin.
3. $M$ tersinir olmak üzere $Mx = c$ için $u$ fonksiyonunun $L$, $\mu$ ve $\kappa$ değerlerini bulun. @thm:gdes-strong-rate teoremi bu problemde kesin doğru araması hakkında ne söyler?
:::

::: exercise exr:gdes-armijo-rule {level=4 source=armijo1966}
L. Armijo, 1966'da adımları yarıya bölerek seçti. $f$ alttan sınırlı ve $L$-pürüzsüz olsun. Kural, $x_k$ noktasında $t_0, t_0/2, t_0/4, \dots$ değerlerini dener ve $f(x_k - t g_k) \le f(x_k) - \frac12 t \lVert g_k \rVert^2$ koşulunu sağlayan ilk $t$ değerini kabul eder; burada $g_k = \nabla f(x_k)$'dır.

1. Kuralın $t_k \ge \min(t_0, 1/(2L))$ olan bir $t_k$ değerini kabul ettiğini gösterin.
2. $\sum_k \lVert g_k \rVert^2 < \infty$ olduğunu ve dolayısıyla $(x_k)$ dizisinin her yığılma noktasının bir kritik nokta olduğunu gösterin.
3. $f$ dışbükey ise, tek bir $x^*$ minimum noktası varsa ve $\{ f \le f(x_0) \}$ kümesi sınırlıysa, $x_k \to x^*$ olduğunu gösterin.
:::

::: exercise exr:gdes-step-counts {level=2 compute=true}
@eq:gdes-valley üzerinde $(1, 1)$ noktasından başlayarak, $\kappa = 10$, $100$ ve $1000$ için, $1/L$ ve $2/(\mu + L)$ adımlarıyla $f$ değerini $10^{-6}$'nın altına indirmek için gereken adım sayılarını bulun. Bu sayıları @cor:gdes-iteration-count sonucundaki $\kappa \log \bigl( (f(x_0) - f^*)/\varepsilon \bigr)$ sınırıyla karşılaştırın ve aradaki farkı açıklayın.
:::

::: exercise exr:gdes-hilbert {level=2 compute=true}
$H$ mertebesi $10$ olan Hilbert matrisi olsun, $\bar x = (1, \dots, 1)$ ve $b = H \bar x + e$ olsun; burada $i = 1, \dots, 10$ için $e_i = 0.01 \, (-1)^{i + 1} \lVert H \bar x \rVert / \sqrt{10}$'dur. $\frac12 \lVert Hx - b \rVert^2$ fonksiyonuna $0$ noktasından başlayarak $t = 1/L$ ile gradyan inişini uygulayın ve @eq:gdes-filter ile birlikte $k \le 10^6$ için $\lVert x_k - \bar x \rVert$ değerini $\log_{10} k$ değerine karşı çizin. En küçük hatayı bulun ve onu $H^{-1} b$ çözümünün hatasıyla karşılaştırın.
:::

::: exercise exr:gdes-lean-step {level=2 lean=true}
$g$ eğimine karşı atılan $g/L$ adımı, @prop:gdes-one-step önermesindeki kuadratik üst sınırı $g^2/(2L)$ kadar düşürür. Bunu Lean'de `field_simp` ve `ring` ile ispatlayın.

```lean
import Mathlib

theorem descent_step (f g L : ℝ) (hL : 0 < L) :
    f - g * (g / L) + L / 2 * (g / L) ^ 2 = f - g ^ 2 / (2 * L) := by
  sorry
```
:::

::: lean exr:gdes-lean-step
:::
