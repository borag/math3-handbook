---
title: "Alıştırmalar"
source: content/C4-optimization/11-stochastic-gradient/exercises.md
source_hash: "328dd822"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sgd-mean-step {level=1}
$0, 1, 5$ sayılarıyla ortalama örneğini ve $x = 4$ noktasını alın. SGD'nin $\alpha = \frac12$ ile adımını üç indisin her biri için hesaplayın. Üç yeni noktanın ortalamasının aynı $\alpha$ ile gradyan inişinin adımı olduğunu ve varyanslarının $\alpha^2 \sigma^2$ olduğunu gösterin.
:::

::: exercise exr:sgd-row-unbiased {level=1}
$a_1 = (1, 0)$, $a_2 = (0, 1)$, $a_3 = (1, 1)$ satırları ve $b = (1, 1, 3)$ ile $f(x) = \frac{1}{2n} \lVert Ax - b \rVert^2$ olsun. $x = 0$ noktasında üç stokastik gradyanı ve $\nabla f$'yi hesaplayın ve @prop:sgd-unbiased önermesini kontrol edin. $x^*$ minimum noktasını ve $\sigma^2(x^*)$ değerini bulun. $\sigma^2(x^*)$ neden $0$ değildir?
:::

::: exercise exr:sgd-robbins-monro-steps {level=1}
Şu adımlardan hangileri @eq:sgd-robbins-monro Robbins-Monro koşullarını sağlar: $1/(k + 1)$, $1/\sqrt{k + 1}$, $(k + 1)^{-0.6}$, $1/\big((k + 1) \log(k + 2)\big)$, $0.01$ sabiti ve $1/(k + 1)^2$?
:::

::: exercise exr:sgd-running-means {level=2}
Ortalama örneğinde SGD'yi $\alpha_k = 2/(k + 2)$ adımlarıyla çalıştırın.

1. $k \ge 1$ için, toplamları $1$ olan $w_j = 2(j + 1)/\big(k(k + 1)\big)$ ağırlıklarıyla $x_k = \sum_{j=0}^{k-1} w_j a_{i_j}$ olduğunu gösterin.
2. $\mathbb{E}(x_k - \bar a)^2 = \frac{2(2k + 1)}{3k(k + 1)} \sigma^2$ olduğunu gösterin ve @prop:sgd-mean-example önermesindeki $1/(k + 1)$ adımlarıyla karşılaştırın.
3. Sonraki sayılar daha büyük ağırlıklar alır. Bu ne zaman yararlı olabilir?
:::

::: exercise exr:sgd-minibatch-small {level=2}
$0, 1, 5$ sayılarıyla ortalama örneğini ve $b = 2$ alın. İadeli bütün mini yığınları ve iadesiz bütün mini yığınları, $x = \bar a$ noktasındaki gradyanlarıyla birlikte yazın ve mini yığın gradyanının varyansını her durumda hesaplayın. @prop:sgd-minibatch-variance ile karşılaştırın.
:::

::: exercise exr:sgd-logistic {level=2}
@eq:sgd-logistic ile verilen lojistik regresyonu ele alın.

1. $\lVert \nabla f_i(x) \rVert \le \lVert a_i \rVert + \lambda \lVert x \rVert$ olduğunu gösterin.
2. $\lambda = 0$ olsun ve bir $w$ her örneğe pozitif bir $y_i \langle a_i, w \rangle > 0$ marjini versin. $t \to \infty$ iken $f(tw) \to 0$ olduğunu ve $f$'nin minimum noktası olmadığını gösterin.
3. $\lambda > 0$ olsun. Minimum noktasının $\lVert x^* \rVert^2 \le 2 \log 2 / \lambda$ eşitsizliğini sağladığını gösterin. Sınırı $\lambda = 10^{-3}$ için hesaplayın ve @fig:sgd-svrg içindeki problemin $\lVert x^* \rVert = 9.91$ değeriyle karşılaştırın.
:::

::: exercise exr:sgd-floor {level=2}
@eq:sgd-mean-floor içinde başlangıçtan gelen kısım, $(1 - \alpha)^{2k} e_0 = F$ olduğunda tabana ulaşır.

1. $k$'yi çözün ve küçük $\alpha$ için $k \approx \frac{1}{2\alpha} \log(e_0/F)$ olduğunu gösterin.
2. $k$'yi @fig:sgd-mean verileri, yani $\sigma^2 = 0.328754$ ve $e_0 = 9.21870$ için ve $\alpha = 0.1$, $0.01$ ve $0.001$ için hesaplayın.
3. On kat küçük bir adım yaklaşık on kat alçak bir taban verir. Ona ulaşmak ne kadar daha uzun sürer?
:::

::: exercise exr:sgd-svrg-unbiased {level=2}
@eq:sgd-svrg-gradient tanımından $\mathbb{E}\, v = \nabla f(x)$ olduğunu gösterin. Sonra ortalama örneğinde her indis için $v = x - \bar a$ olduğunu, dolayısıyla SVRG'nin gradyan inişinin adımlarını attığını gösterin. En küçük kareler için, $H = A^{\mathsf T} A / n$ olmak üzere $v - \nabla f(x) = (a_i a_i^{\mathsf T} - H)(x - \tilde x)$ olduğunu gösterin.
:::

::: exercise exr:sgd-fragile-steps {level=2}
$\mu = 1$ olan ortalama örneğinde SGD'yi, bir $0 < \theta < \frac12$ sayısı için $\alpha_k = \theta/(k + 1)$ adımlarıyla çalıştırın.

1. $\mathbb{E}(x_k - \bar a)^2 \ge e_0 \prod_{j=0}^{k-1} \big( 1 - \frac{\theta}{j + 1} \big)^2$ olduğunu gösterin.
2. $0 \le u \le \frac12$ için $\log(1 - u) \ge -u - u^2$ eşitsizliğini kullanarak bunun, yalnızca $\theta$'ya bağlı bir $c > 0$ sayısı için en az $c\, e_0 k^{-2\theta}$ olduğunu gösterin.
3. $\theta = 0.1$ için başlangıçtan gelen kısmı $100$ kat küçültmek yaklaşık kaç adım ister? $\theta = 1$ ile karşılaştırın.
:::

::: exercise exr:sgd-convex-rate-proof {level=3}
@thm:sgd-convex-rate teoremini ispatlayın.
:::

::: exercise exr:sgd-strong-rate-proof {level=3}
@thm:sgd-strong-rate teoremini ispatlayın.
:::

::: exercise exr:sgd-constant-step-proof {level=3}
@thm:sgd-constant-step teoremini ispatlayın.
:::

::: exercise exr:sgd-svrg-rate-proof {level=3}
@thm:sgd-svrg-rate teoremini ispatlayın.
:::

::: exercise exr:sgd-robbins-monro-paper {level=4 source=robbins1951}
H. Robbins ve S. Monro, artan bir $M$ fonksiyonunun verilen bir $c$ değerini aldığı $\theta$ noktasını, $M$ yalnızca gürültüyle ölçülebildiğinde aradı [@robbins1951]. Yöntemleri $x_{k+1} = x_k + a_k (c - y_k)$ adımını atar; burada $y_k$, ortalaması $M(x_k)$ olan bir ölçümdür.

1. Ortalama örneğindeki SGD'nin, $M(x) = x - \bar a$, $c = 0$ ve $a_k = \alpha_k$ için onların yöntemi olduğunu gösterin.
2. $0 \le \alpha_k \le 1$ adımları @eq:sgd-robbins-monro koşullarını sağlasın ve $u_k = \mathbb{E}(x_k - \bar a)^2$ olsun. $u_{k+1} \le (1 - \alpha_k) u_k + \alpha_k^2 \sigma^2$ olduğunu gösterin ve $u_k \to 0$ sonucunu çıkarın.
3. $\sum_k \alpha_k < \infty$ ve bütün $\alpha_k < 1$ ise, $e_0 > 0$ olduğunda $u_k$'nin $0$'a yakınsamadığını gösterin.
:::

::: exercise exr:sgd-polyak-paper {level=4 source=polyak1992}
B. Polyak ve A. Juditsky, ortalama almanın SGD'yi optimal yaptığını ispatladı [@polyak1992]. Kuadratik bir fonksiyonda sonuç sabit bir adımla da geçerlidir. Ortalama örneğini $0 < \alpha < 1$ sabit adımıyla alın, $d_0 = x_0 - \bar a$ ve $z_s = a_{i_s} - \bar a$ olsun ve $\bar x_k$, @eq:sgd-average ortalaması olsun.

1. $x_j - \bar a = (1 - \alpha)^j d_0 + \alpha \sum_{s=0}^{j-1} (1 - \alpha)^{j-1-s} z_s$ olduğunu gösterin.
2. $\bar x_k - \bar a = \frac1k \sum_{j=1}^k (1 - \alpha)^j d_0 + \frac1k \sum_{s=0}^{k-1} \big( 1 - (1 - \alpha)^{k-s} \big) z_s$ olduğunu gösterin.
3. $\mathbb{E}(\bar x_k - \bar a)^2 \le \Big( \frac{(1 - \alpha) \lvert d_0 \rvert}{\alpha k} \Big)^2 + \frac{\sigma^2}{k}$ olduğunu ve $k \to \infty$ iken iki tarafın oranının $1$'e yakınsadığını çıkarın. Son yinelemenin $F$ tabanıyla karşılaştırın.
:::

::: exercise exr:sgd-compute-passes {level=2 compute=true}
$\mathbb{R}^{10}$ içinde $n = 10\,000$ örnek ve $\lambda = 10^{-3}$ ile lojistik regresyonu, `examples/C4/stochastic/` içindeki `RandomLogistic` fonksiyonuyla, `Scales(10)` sütun ölçekleri, $w^\circ = (1, \dots, 1)$, $0.5$ gürültüsü ve $5$ tohumuyla kurun. $L$, $L_{\max}$ ve $f^*$ değerlerini hesaplayın. $x_0 = 0$ noktasından $1/L$ adımlı gradyan inişinin ve $\eta = 1/(10 L_{\max})$ ve $m = 2n$ ile SVRG'nin $10^{-4}$ ve $10^{-8}$ farklarına ulaşmak için gerektirdiği geçişleri sayın. SGD'yi $0.1$ ve $0.01$ sabit adımlarıyla $50$ geçiş çalıştırın. $n = 1000$ olan @fig:sgd-svrg ile karşılaştırın. Hangi sayılar $n$'ye bağlıdır?
:::

::: exercise exr:sgd-compute-floor {level=2 compute=true}
@fig:sgd-mean içindeki, `examples/C4/stochastic/` içinde `MeanData(1000, 1)` ile üretilen $1000$ sayıyı alın. SGD'yi $\alpha = 0.2$, $0.1$, $0.05$, $0.02$ ve $0.01$ sabit adımlarıyla $200\,000$ adım çalıştırın ve $(x_k - \bar a)^2$'nin bir çalıştırmanın $20\,000 \le k \le 200\,000$ adımları üzerinden ortalamasını hesaplayın. @eq:sgd-mean-floor içindeki $F$ tabanıyla karşılaştırın. Burada uzun bir çalıştırma neden birçok kısa çalıştırmanın yerini tutabilir?
:::

::: exercise exr:sgd-lean-mean {level=2 lean=true}
Stokastik gradyanların ortalaması, her biri $1/n$ ağırlığını taşıyan gradyanların toplamıdır. Bunu Lean'de `Finset.mul_sum` ile ispatlayın.
```lean
import Mathlib
theorem sgd_mean_sum (n : ℕ) (g : Fin n → ℝ) :
    (1 / (n : ℝ)) * ∑ i, g i = ∑ i, (1 / (n : ℝ)) * g i := by
  sorry
```
:::

::: lean exr:sgd-lean-mean
:::
