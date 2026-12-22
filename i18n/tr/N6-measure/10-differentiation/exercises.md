---
title: Alıştırmalar
source: content/N6-measure/10-differentiation/exercises.md
source_hash: "a38efe11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ldiff-indicator-maximal {level=1}
$\mathbb{R}$ üzerinde $f = \mathbf{1}_{[0, 1]}$ olsun. Her $x$ için $Mf(x)$ değerini bulun. $Mf$ fonksiyonunun alttan yarı sürekli olduğunu ve $Mf$ fonksiyonunun integrallenebilir olmadığını kontrol edin.
:::

::: exercise exr:ldiff-step-points {level=1}
$f = \sum_{i=1}^{k} c_i \mathbf{1}_{[t_{i-1}, t_i)}$, $t_0 < t_1 < \dots < t_k$ olacak şekilde bir basamak fonksiyonu olsun. $f$ fonksiyonunun bütün Lebesgue noktalarını bulun.
:::

::: exercise exr:ldiff-square-corner {level=1}
$\mathbb{R}^2$ içinde $E = [0, 1]^2$ olsun. $r \to 0$ iken $m(E \cap B(x, r)) / m(B(x, r))$ oranının limitini, $x = (0, 0)$ köşesinde ve bir kenar üzerindeki $x = (\frac12, 0)$ noktasında bulun.
:::

::: exercise exr:ldiff-sqrt {level=1}
$F(x) = \sqrt{x}$ fonksiyonunun $[0, 1]$ üzerinde mutlak sürekli olduğunu ama orada Lipschitz olmadığını gösterin.
:::

::: exercise exr:ldiff-maximal-log {level=2}
$0 < x < \frac12$ için $f(x) = \frac{1}{x \log^2 x}$ olsun ve başka yerlerde $f = 0$ olsun. $f \in L^1(\mathbb{R})$ olduğunu ve $0 < x < \frac14$ için $Mf(x) \ge \frac{1}{2x \lvert \log x \rvert}$ olduğunu gösterin. Buradan $Mf$ fonksiyonunun yerel integrallenebilir olmadığını çıkarın.
:::

::: exercise exr:ldiff-two-indicators {level=2}
$f = \mathbf{1}_{[0, 1]} + \mathbf{1}_{[2, 3]}$ olsun. $Mf(\frac32)$ değerini ve $x \ge 3$ için $Mf(x)$ değerini bulun. $0 < \alpha \le \frac14$ için $m\{Mf > \alpha\}$ değerini bulun ve onu @thm:ldiff-maximal-inequality ile verilen sınırla karşılaştırın.
:::

::: exercise exr:ldiff-window-average {level=2}
$\mathbb{R}$ üzerinde $\varphi = \frac12 \mathbf{1}_{[-1, 1]}$ ve $\varphi_\varepsilon(x) = \varepsilon^{-1} \varphi(x / \varepsilon)$ olsun. $f * \varphi_\varepsilon(x) = A_\varepsilon f(x)$ olduğunu gösterin. $f = \mathbf{1}_{[0, 1]}$ için $\varepsilon \to 0$ iken $f * \varphi_\varepsilon(0)$ değerinin limitini bulun.
:::

::: exercise exr:ldiff-ac-bv {level=2}
$[a, b]$ üzerinde mutlak sürekli bir fonksiyonun sınırlı değişimli olduğunu gösterin. Sonra $[0, 1]$ üzerinde sınırlı değişimli olan ama mutlak sürekli olmayan bir fonksiyon bulun.
:::

::: exercise exr:ldiff-half-density {level=2}
$E \subseteq \mathbb{R}$ ölçülebilir olsun ve her sınırlı açık $I$ aralığı için $\frac{m(E \cap I)}{m(I)} \le \frac12$ olsun. $m(E) = 0$ olduğunu gösterin.
:::

::: exercise exr:ldiff-jump-derivative {level=2}
$J(x) = \sum_{k} d_k \mathbf{1}_{[x_k, \infty)}(x)$ olsun; burada $d_k > 0$, $\sum_k d_k < \infty$ ve $x_k$ noktaları birbirinden farklıdır. @prop:ldiff-measure-derivative önermesini kullanarak hemen her yerde $J' = 0$ olduğunu gösterin.
:::

::: exercise exr:ldiff-vitali-proof {level=3}
@thm:ldiff-vitali-lemma teoreminin 2. maddesini ispatlayın. $R < \infty$, yarıçapların supremumu olsun. Yuvarları, yarıçapları $(2^{-j-1} R, 2^{-j} R]$ aralığında olan sınıflara ayırın. Her sınıftan sırayla maksimal bir ayrık alt aile seçin ve her $B$ yuvarının, $B \subseteq 5B'$ koşulunu sağlayan, seçilmiş bir $B'$ yuvarıyla kesiştiğini gösterin.
:::

::: exercise exr:ldiff-dyadic-maximal {level=3}
$f \in L^1(\mathbb{R})$ için $M_d f(x)$, $x$ noktasını içeren ve $k \in \mathbb{Z}$ olmak üzere $[j 2^{-k}, (j + 1) 2^{-k})$ biçiminde olan dyadik aralıklar üzerinde $\lvert f \rvert$ fonksiyonunun ortalamalarının supremumu olsun. $m\{M_d f > \alpha\} \le \frac{1}{\alpha} \lVert f \rVert_1$ olduğunu gösterin. Ortalaması $\alpha$ sayısından büyük olan maksimal dyadik aralıkları kullanın.
:::

::: exercise exr:ldiff-lp-points {level=3}
$1 \le p < \infty$ olsun ve $f$, $\lvert f \rvert^p \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ olacak şekilde ölçülebilir olsun. Hemen her $x$ için $r \to 0$ iken $A_r(\lvert f - f(x) \rvert^p)(x) \to 0$ olduğunu gösterin. @thm:ldiff-lebesgue-differentiation teoremini her rasyonel $q$ için $\lvert f - q \rvert^p$ fonksiyonuna uygulayın.
:::

::: exercise exr:ldiff-ftc-proof {level=3}
$F$, $[a, b]$ üzerinde mutlak sürekli olsun. $V_a^b(F) = \int_a^b \lvert F' \rvert$ olduğunu gösterin; bu, @eq:bv-variation-integral eşitliğini genişletir. @thm:ldiff-ftc ispatındaki $v$ değişim fonksiyonunu kullanın.
:::

::: exercise exr:ldiff-hardylittlewood1930 {level=4 source=hardylittlewood1930}
Hardy ve Littlewood [@hardylittlewood1930], bir ucu $x$ noktasında olan aralıklar üzerinden ortalamalar aldı. $M^+ f(x) = \sup_{h > 0} \frac1h \int_x^{x + h} \lvert f \rvert$ olsun. $f \in L^1(\mathbb{R})$ ve $\alpha > 0$ için $m\{M^+ f > \alpha\} \le \frac{1}{\alpha} \lVert f \rVert_1$ olduğunu, yani eşitsizliğin $1$ sabitiyle sağlandığını gösterin. $G(x) = \int_0^x \lvert f \rvert - \alpha x$ fonksiyonuna F. Riesz'in doğan güneş lemmasını uygulayın.
:::

::: exercise exr:ldiff-vitali1908 {level=4 source=vitali1908}
Vitali [@vitali1908], bir Vitali örtüsü için bir örtü teoremi ispatladı: $\mathcal{V}$, her $x \in E$ noktasının istenildiği kadar küçük uzunlukta $\mathcal{V}$ aralıkları içinde bulunduğu, pozitif uzunluklu kapalı aralıklardan oluşan bir ailedir. $E \subseteq \mathbb{R}$ sınırlı olsun. $\mathcal{V}$ içinde, $m(E \setminus \bigcup_k I_k) = 0$ olacak şekilde ayrık $I_1, I_2, \dots$ aralıkları olduğunu gösterin. $I_{k+1}$ aralığını, hâlâ mümkün olan en büyük uzunluğun yarısından büyük uzunlukta seçin ve $5 I_k$ aralıklarını kullanın.
:::

::: exercise exr:ldiff-compute {level=2 compute=true}
@alg:ldiff-maximal algoritmasını uygulayan Go paketi `maximal` ile, sıfırlardan ve birlerden oluşan `Sparse(1000, 0.01, 1)` dizisini alın. $\alpha = 0.05$, $0.1$, $0.25$ ve $0.5$ için $Ma > \alpha$ olan noktaları sayın. Sayıları $\frac{3}{\alpha} \sum_j \lvert a_j \rvert$ kesikli sınırıyla karşılaştırın.
:::

::: exercise exr:ldiff-lean {level=2 lean=true}
Mathlib kütüphanesiyle Lean'de, $\mathbb{R}$ içinde $r > 0$ olan bir $B(x, r)$ yuvarı üzerinde bir sabitin ortalamasının o sabit olduğunu ispatlayın. Sonra bir Vitali ailesi için @thm:ldiff-lebesgue-differentiation teoreminin ifadesini bulun.
:::
