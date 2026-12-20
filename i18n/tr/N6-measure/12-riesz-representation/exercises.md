---
title: Alıştırmalar
source: content/N6-measure/12-riesz-representation/exercises.md
source_hash: "a0cd85d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rmk-which-radon {level=1}
$\mathbb{R}$ üzerindeki şu Borel ölçülerinden hangileri Radon ölçüsüdür? (a) $\delta_0 + m$. (b) $\mu(E)$, $E$ içindeki tam sayıların sayısıdır. (c) $\mu(E) = \int_{E \setminus \{0\}} x^{-2} \, dx$.
:::

::: exercise exr:rmk-urysohn-explicit {level=1}
$K = [0, 1]$ ve $V = (-\frac12, 2)$ olsun. $f(x) = d(x, \mathbb{R} \setminus V)/(d(x, \mathbb{R} \setminus V) + d(x, K))$ fonksiyonunu $\mathbb{R}$'nin her parçası üzerinde hesaplayın ve $K \prec f \prec (-1, 3)$ olduğunu kontrol edin.
:::

::: exercise exr:rmk-not-positive {level=1}
$C_c(\mathbb{R})$ üzerindeki şu doğrusal fonksiyonellerden hangileri pozitiftir? (a) $f(0) + f(1)$. (b) $\int_{-1}^{1} x f(x) \, dx$. (c) $\int_{\mathbb{R}} f \, dx - f(0)$.
:::

::: exercise exr:rmk-sum-measure {level=2}
$\Lambda_1$ ve $\Lambda_2$, $C_c(X)$ üzerinde Radon ölçüleri $\mu_1$ ve $\mu_2$ olan pozitif fonksiyoneller olsun ve $c \ge 0$ olsun. $\Lambda_1 + c \Lambda_2$ fonksiyonelinin Radon ölçüsünün $\mu_1 + c \mu_2$ olduğunu gösterin.
:::

::: exercise exr:rmk-compact-space {level=2}
$X$ kompakt bir Hausdorff uzayı ve $\Lambda$, $C_c(X)$ üzerinde pozitif bir fonksiyonel olsun. Düzgün norm için $\lVert \Lambda \rVert = \Lambda 1$ olduğunu ve $\Lambda$'nın ölçüsü için $\mu(X) = \Lambda 1$ olduğunu gösterin.
:::

::: exercise exr:rmk-haar-positive-reals {level=2}
$f \in C_c((0, \infty))$ ve $c > 0$ olsun. $x = e^t$ değişken değiştirmesiyle $\int_0^\infty f(cx) \, dx/x = \int_0^\infty f(x) \, dx/x$ olduğunu gösterin. $(0, \infty)$ üzerindeki Lebesgue ölçüsünün, çarpma altında $(0, \infty)$ grubunun bir Haar ölçüsü olmadığını gösterin.
:::

::: exercise exr:rmk-weak-riemann {level=2}
$[0, 1]$ üzerinde $\nu_n = \frac1n \sum_{k=0}^{n-1} \delta_{k/n}$ ve $\rho_n = \frac1n \sum_{k=1}^{n} \delta_{(k - 1/2)/n}$ olsun. İkisinin de $[0, 1]$ üzerindeki Lebesgue ölçüsüne zayıf yakınsadığını gösterin. $f(x) = x^2$ için $|\int f \, d\nu_n - \frac13|$ ve $|\int f \, d\rho_n - \frac13|$ hatalarını hesaplayın.
:::

::: exercise exr:rmk-dirac-limit {level=2}
Her $n$ için $\delta_{1/n}((0, \infty)) = 1$ olduğu hâlde $\delta_{1/n}$ ölçülerinin $\mathbb{R}$ üzerinde $\delta_0$'a zayıf yakınsadığını gösterin. Her $f \in C_c(\mathbb{R})$ için $\int f \, d\delta_n \to 0$ olduğunu, ama $\delta_n$ ölçülerinin hiçbir sonlu Radon ölçüsüne zayıf yakınsamadığını gösterin.
:::

::: exercise exr:rmk-cc-dense-l1 {level=2}
$\mathbb{R}$ üzerinde $\mu = \delta_0 + m$ ve $f = \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$ olsun. $\varepsilon > 0$ için $\int |f - g| \, d\mu < \varepsilon$ olacak şekilde bir $g \in C_c(\mathbb{R})$ bulun.
:::

::: exercise exr:rmk-cc-not-dense-linf {level=2}
Her sürekli $g : \mathbb{R} \to \mathbb{R}$ için $L^\infty(m)$ içinde $\lVert \mathbf{1}_{[0, \infty)} - g \rVert_\infty \ge \frac12$ olduğunu gösterin. Demek ki $C_c(\mathbb{R})$, $L^\infty(m)$ içinde yoğun değildir.
:::

::: exercise exr:rmk-dual-signed {level=2}
$C_0(\mathbb{R})$ üzerinde $\Lambda f = f(0) - f(1)$ olsun. @thm:rmk-dual teoremindeki $\nu$ işaretli ölçüsünü, toplam değişimi $|\nu|$'yü ve $\lVert \Lambda \rVert$ değerini bulun.
:::

::: exercise exr:rmk-support {level=3}
$\mu$, $X$ üzerinde bir Radon ölçüsü olsun. $S$, kendisini içeren her açık kümenin ölçüsü pozitif olan $x$ noktalarının kümesi olsun. $S$'nin kapalı olduğunu ve $\mu(X \setminus S) = 0$ olduğunu gösterin. $m$, $\delta_x$ ve @prop:rmk-riemann-sums önermesindeki $\mu_n$ ölçüleri için $S$'yi bulun.
:::

::: exercise exr:rmk-lusin {level=3}
@prop:rmk-lusin önermesini ispatlayın. Önce, kompakt bir kümenin dışında sıfır olan $0 \le f < 1$ alın ve $f = \sum_{k \ge 1} 2^{-k} \mathbf{1}_{T_k}$ yazın; burada $T_k$ Borel kümeleridir.
:::

::: exercise exr:rmk-weak-cdf {level=3}
$\mu_n$ ve $\mu$, $\mathbb{R}$ üzerinde Borel olasılık ölçüleri olsun ve $F_n(x) = \mu_n((-\infty, x])$, $F(x) = \mu((-\infty, x])$ olsun. $\mu_n$ ölçüleri $\mu$'ye zayıf yakınsıyorsa, $F$'nin sürekli olduğu her $x$ noktasında $F_n(x) \to F(x)$ olduğunu gösterin.
:::

::: exercise exr:rmk-riesz1909 {level=4 source=riesz1909}
Riesz, $C[a, b]$ üzerindeki fonksiyonelleri Stieltjes integralleri olarak yazdı. $\Lambda$, $C[a, b]$ üzerinde pozitif bir fonksiyonel olsun, $\alpha$ onun @prop:bv-riesz-positive önermesindeki artan fonksiyonu olsun ve $\mu$ onun @thm:rmk-riesz teoremindeki Radon ölçüsü olsun. $a < t < b$ için $\alpha(t) = \mu([a, t])$ ve $\alpha(b) = \mu([a, b])$ olduğunu gösterin. $\alpha$, $a$ noktasındaki bir nokta kütlesini nasıl gösterir?
:::

::: exercise exr:rmk-haar1933 {level=4 source=haar1933}
Haar ötelemeleri saydı. Kompakt bir $K \subseteq \mathbb{R}$ ve $V_N = (0, 1/N)$ için $(K : V_N)$, $K$'yi örten $x + V_N$ ötelemelerinin en az sayısı olsun. $a > 0$ için $([0, a] : V_N) = \lfloor aN \rfloor + 1$ olduğunu gösterin. $K$, sonlu sayıda ayrık kapalı aralığın birleşimi olduğunda $(K : V_N)/([0, 1] : V_N) \to m(K)$ olduğunu gösterin.
:::

::: exercise exr:rmk-compute {level=2 compute=true}
@alg:rmk-measure algoritmasını, $[a, b] = [1, 2]$ üzerinde $\Lambda f = \int_0^3 x f(x) \, dx + f(1)$ için $h = 2^{-k}$, $k = 2, \dots, 12$ değerleriyle çalıştırın. Sınırların limitlerini bulun ve açıklayın. Algoritma $\Lambda f = f(1)$ için ne verir?
:::

::: exercise exr:rmk-lean {level=2 lean=true}
Mathlib'de `RealRMK.rieszMeasure`, @thm:rmk-riesz teoreminin ölçüsüdür. @def:rmk-radon tanımının ilk koşulu olan, bir Dirac ölçüsünün kompakt kümelerde sonlu olduğunu Lean ile kontrol edin.
:::
