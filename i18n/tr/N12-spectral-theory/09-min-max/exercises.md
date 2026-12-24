---
title: "Alıştırmalar"
source: content/N12-spectral-theory/09-min-max/exercises.md
source_hash: "88b72c7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mmax-interval-trial {level=1}
$A$, $(0, 1)$'in Dirichlet Laplasyeni olsun; formu $H_0^1(0, 1)$ üzerinde $q(u) = \lVert u' \rVert^2$'dir ve $\mu_1 = \pi^2$'dir. $u(x) = x(1 - x)$'in ve $u(x) = \sin \pi x + b \sin 3\pi x$'in Rayleigh bölümlerini hesaplayın ve ikisinin de neden en az $\pi^2$ olduğunu açıklayın.
:::

::: exercise exr:mmax-two-dimensional {level=1}
$L \subset Q(A)$'nın boyutu $2$ olsun. @eq:mmax-mu eşitliğinden, $\mu_2(A)$'nın en çok $q(u)/\lVert u \rVert^2$'nin $L$ üzerindeki en büyük değeri kadar olduğunu gösterin. $(0, 1)$'in Dirichlet Laplasyeni ve $x(1 - x)$ ile $x(1 - x)(1 - 2x)$'in gerdiği uzay için bu değerin $42$ olduğunu gösterin ve $4\pi^2$ ile karşılaştırın.
:::

::: exercise exr:mmax-intervals {level=1}
$(a, b) \subset (c, d)$ olsun. $0$ ile genişletmenin $H_0^1(a, b)$'yi $H_0^1(c, d)$'nin içine götürdüğünü ve formu koruduğunu gösterin ve @cor:mmax-monotone sonucunun 2. maddesini $\pi^2 k^2 / (b - a)^2$ özdeğerleriyle kontrol edin.
:::

::: exercise exr:mmax-square-count {level=1}
Birim karenin Dirichlet Laplasyeni için $N(\lambda)$'nın, $j^2 + k^2 < \lambda / \pi^2$ olan $j, k \ge 1$ tam sayı çiftlerinin sayısı olduğunu gösterin. $N(100)$ ve $N(200)$'ü hesaplayın ve onları $\lambda / (4\pi)$ ile karşılaştırın.
:::

::: exercise exr:mmax-core {level=2}
@prop:mmax-core yalnızca yoğun bir alt uzay değil, formun bir öz tanım kümesini gerektirir. $A = -\Delta_{(0,1)}^N$, $(0, 1)$'in Neumann Laplasyeni olsun; formu $H^1(0, 1)$ üzerinde $\lVert u' \rVert^2$, özdeğerleri $\pi^2 (k - 1)^2$'dir. $C = C_c^\infty(0, 1)$ olsun; bu, $L^2(0, 1)$'de yoğundur.

1. Bu $C$ ile @prop:mmax-core içindeki sağ tarafın $\pi^2 k^2$ olduğunu, dolayısıyla formülün geçersiz olduğunu gösterin.
2. @prop:mmax-core ispatının geçersiz olan adımını bulun ve $C$'nin $A$'nın formunun bir öz tanım kümesi olmadığını gösterin.
:::

::: exercise exr:mmax-monotone {level=2}
@cor:mmax-monotone sonucunu ispatlayın. 1. madde için, $A'$ için @prop:mmax-core önermesini, $A$ için de $q'$ formunun bir öz tanım kümesinin alt uzaylarında @eq:mmax-mu eşitliğini kullanın. 2. madde için, $0$ ile genişletmenin $Q_U$'yu $Q_V$'nin içine götürdüğünü ve formu koruduğunu gösterin.
:::

::: exercise exr:mmax-ritz {level=2}
@prop:mmax-ritz önermesini ispatlayın. $h$'nin ilk $k$ özvektörünün gerdiği uzayda $A$ için @eq:mmax-mu eşitliğini, $A$'nın $L$'ye ve $L'$'ye sıkıştırmaları için @thm:man-courant-fischer teoremini kullanın.
:::

::: exercise exr:mmax-hydrogen {level=2}
$H = -\Delta - 1/|x|$, $\mathbb{R}^3$ üzerinde olsun.

1. $u_a = e^{-a|x|^2/2}$ için @ex:mmax-gaussian örneğindeki üç integrali kontrol edin.
2. $b > 0$ olmak üzere, $H^1(\mathbb{R}^3) = Q(H)$'de olan $u = e^{-b|x|}$ için $q(u)/\lVert u \rVert^2 = b^2 - b$ olduğunu gösterin. En iyi $b$'yi bulun ve $e^{-|x|/2}$'nin, $H$'nin $-\frac14$ özdeğerli bir özfonksiyonu olduğunu gösterin.
:::

::: exercise exr:mmax-triangle {level=2}
$S = (0, 1)^2$ ve $T = \{ (x, y) \in S : y < x \}$ olsun.

1. Her $k$ için $\mu_k(-\Delta_T) \ge \mu_k(-\Delta_S)$ olduğunu gösterin.
2. $j > k \ge 1$ olmak üzere $\sin \pi j x \sin \pi k y - \sin \pi k x \sin \pi j y$'nin $\partial T$ üzerinde sıfır olduğunu ve $-\Delta_T$'nin bir özfonksiyonu olduğunu gösterin.
3. $u \in Q_T$'yi $u(y, x) = -u(x, y)$ ile $S$'ye genişletin. $Q_S$'nin antisimetrik fonksiyonları üzerinde min-maks ilkesini kullanarak $\mu_1(-\Delta_T) = 5\pi^2$ olduğunu gösterin.
:::

::: exercise exr:mmax-temple {level=3}
@thm:mmax-temple teoreminin bu iki yanlı biçimi Kato'nundur. $A$ öz-eşlenik olsun, $\lVert u \rVert = 1$ olan $u \in D(A)$ için $e = \langle u, A u \rangle$ ve $\delta^2 = \lVert A u \rVert^2 - e^2$ olsun ve $\sigma(A) \cap (\alpha, \beta) = \{ \mu \}$ olmak üzere $\alpha < e < \beta$ olsun.

1. $(t - \alpha)(t - \beta)$'nın $\mu_u$'ya göre integralini alın ve $\delta^2 < (e - \alpha)(\beta - e)$ ise $\mu_u((\alpha, \beta)) > 0$ olduğunu gösterin.
2. $(t - \mu)(t - \beta)$ ve $(t - \mu)(t - \alpha)$'nın integrallerini alın ve $e - \frac{\delta^2}{\beta - e} \le \mu \le e + \frac{\delta^2}{e - \alpha}$ olduğunu gösterin.
3. @thm:mmax-temple teoreminin, soldaki eşitsizliğin $\alpha < \inf \sigma(A)$ durumu olduğunu gösterin.
:::

::: exercise exr:mmax-square-well {level=3}
$\lambda > 0$ olmak üzere $H_\lambda = -\frac{d^2}{dx^2} - \lambda \mathbf{1}_{(-1, 1)}$ olsun.

1. $j \ge 1$ için $\varphi_j(x)$, $(-1, 1)$ üzerinde $\sin(j\pi(x + 1)/2)$, dışında $0$ olsun. @lem:mmax-glazman lemmasını kullanarak $N(0, H_\lambda)$'nın en az, $j\pi/2 < \sqrt\lambda$ olan $j \ge 1$'lerin sayısı kadar olduğunu gösterin.
2. Negatif bir $-\kappa^2$ özdeğerinin, $k^2 + \kappa^2 = \lambda$ ve $0 < k < \sqrt\lambda$ olmak üzere, ya $k \tan k = \kappa$ ile çift fonksiyon olan ya da $-k \cot k = \kappa$ ile tek fonksiyon olan bir özfonksiyonu olduğunu gösterin.
3. $H_\lambda$'nın negatif özdeğerlerinin sayısının, $j\pi/2 < \sqrt\lambda$ olan $j \ge 0$ tam sayılarının sayısına tam olarak eşit olduğunu çıkarın ve 1. maddeyle karşılaştırın.
:::

::: exercise exr:mmax-weak-existence {level=3}
$V$ gerçek ve sınırlı olsun, $\int |V| \, dx < \infty$ ve $c = -\int V \, dx > 0$ olsun; $\int |x| |V| \, dx$ üzerine hiçbir varsayım yoktur. $e^{-\varepsilon |x|}$ deneme fonksiyonunu ve baskın yakınsaklığı kullanarak $H_\lambda = -\frac{d^2}{dx^2} + \lambda V$'nin her $\lambda > 0$ için negatif bir özdeğeri olduğunu ve $\lambda \to 0$ iken $\mu_1(H_\lambda) \le -\frac{\lambda^2 c^2}{4} + o(\lambda^2)$ olduğunu gösterin.
:::

::: exercise exr:mmax-two-dimensions {level=3 source=simon1976}
İki boyutta da zayıf bir kuyu bağlar, ama enerji üstel olarak küçüktür [@simon1976]. $V$ gerçek ve sınırlı, desteği birim diskte olsun ve $c = -\int V \, dx > 0$ olsun; $\lambda > 0$ ile $H = -\Delta + \lambda V$, $H^2(\mathbb{R}^2)$ üzerinde olsun.

1. $\sigma_{ess}(H) = [0, \infty)$ olduğunu gösterin.
2. $R > 1$ için $|x| \le 1$ üzerinde $\varphi = 1$, $1 \le |x| \le R$ üzerinde $\varphi = 1 - \log |x| / \log R$ ve bunların dışında $\varphi = 0$ olsun. $\lVert \nabla \varphi \rVert^2 = 2\pi / \log R$ ile $\varphi \in H^1(\mathbb{R}^2)$ olduğunu ve $\lVert \varphi \rVert^2 \le \pi R^2$ olduğunu gösterin.
3. $R$'yi seçerek $H$'nin bir $E \le -\frac{\lambda c}{2\pi} e^{-8\pi/(\lambda c)}$ negatif özdeğeri olduğunu gösterin.
4. @prop:mmax-weak-coupling önermesinin $e^{-\varepsilon |x|}$ deneme fonksiyonu burada neden işe yaramaz?
:::

::: exercise exr:mmax-weyl-box {level=3}
$R = (0, a) \times (0, b)$ olsun.

1. Bir elipsin dörtte birindeki kafes noktalarını sayarak $N(\lambda, -\Delta_R)$ ve $N(\lambda, -\Delta_R^N)$'nin ikisinin de $\frac{ab}{4\pi} \lambda + O(\sqrt\lambda)$ olduğunu gösterin.
2. $U$, $2^{-j} \mathbb{Z}^2$ ızgarasının, kenarı $2^{-j}$ olan sonlu sayıda kapalı karesinin birleşiminin içi olsun. @thm:mmax-bracketing teoremini kullanarak $\lambda \to \infty$ iken $N(\lambda, -\Delta_U) / \lambda \to |U| / (4\pi)$ olduğunu gösterin.
3. $U$ sınırlı ve açık olsun ve $2^{-j} \mathbb{Z}^2$ ızgarasının $\partial U$ ile kesişen karelerinin toplam alanının $0$'a yakınsadığını varsayalım. $N(\lambda, -\Delta_U) / \lambda \to |U| / (4\pi)$ olduğunu gösterin. Bu, @eq:eei-weyl-two içindeki sonraki terim olmadan, Weyl yasasıdır.
:::

::: exercise exr:mmax-fischer1905 {level=4 source=fischer1905}
Fischer [@fischer1905] ve Courant [@courant1920] ilkenin bir maks-min biçimini de kullandılar. $A$ öz-eşlenik ve alttan sınırlı, formu $q$ olsun.

1. Her $k \ge 1$ için şunu gösterin:
$$ \mu_k(A) = \sup_{y_1, \ldots, y_{k-1} \in \mathcal{H}} \ \inf \Big\{ \frac{q(u)}{\lVert u \rVert^2} : u \in Q(A) , \ u \ne 0 , \ u \perp y_1, \ldots, y_{k-1} \Big\} . $$
“$\ge$” için $k$ boyutlu bir alt uzayı $y_j$'lerin tümleyeniyle kesiştirin. “$\le$” için $y_j$'ler olarak özvektörleri alın ya da bunlar yetmezse $E((-\infty, \mu_k - \varepsilon))$'u kullanın.
2. $\mu_k(A; z_1, \ldots, z_m)$, @eq:mmax-mu eşitliğinin $Q(A) \cap \{ z_1, \ldots, z_m \}^\perp$'in alt uzayları üzerindeki min-maks değeri olsun. $\mu_k(A) \le \mu_k(A; z_1, \ldots, z_m) \le \mu_{k+m}(A)$ olduğunu gösterin.
:::

::: exercise exr:mmax-temple1928 {level=4 source=temple1928}
Temple [@temple1928] kendi sınırının aynı verilerle iyileştirilemeyeceğini fark etti. @thm:mmax-temple teoreminin gösterimini koruyun.

1. $\nu$ bir özdeğer olsun. $u$, $\mu_1$ için bir özvektörle $\nu$ için bir özvektörün gerdiği uzayda olduğunda, @eq:mmax-temple içindeki soldaki eşitsizlikte eşitliğin sağlandığını gösterin.
2. $e < \nu$ ve $s > e^2$ sayıları verilsin. $\{ \mu_1 \} \cup [\nu, \infty)$ üzerinde birinci momenti $e$ ve ikinci momenti $s$ olan bir olasılık ölçüsünün ancak ve ancak $e - (s - e^2)/(\nu - e) \le \mu_1 < e$ ise var olduğunu gösterin.
3. $\mu_1$ için yalnızca $e$'ye, $\lVert A u \rVert^2$'ye ve $\nu$'ye bağlı olan hiçbir alt sınırın Temple'ınkinden daha iyi olmadığını çıkarın.
:::

::: exercise exr:mmax-compute-quartic {level=2 compute=true}
`examples/N12/minmax` içindeki `Quartic` ile $n = 2, 4, \ldots, 30$ Hermite fonksiyonu için $-\frac{d^2}{dx^2} + x^4$'ün Rayleigh-Ritz ve Temple sınırlarını hesaplayın. Alt sınırın pozitif olduğu en küçük $n$'yi ve sınırların en çok $10^{-5}$ hatayla uyuştuğu en küçük $n$'yi bulun. Sonra `Temple`'ı, `Nu` yerine gerçek $\mu_2 = 3.7996730298$ ile kullanın ve alt sınırın ne kadar iyileştiğini ölçün.
:::

::: exercise exr:mmax-lean-top {level=2 lean=true}
`E`, sonlu boyutlu, aşikâr olmayan bir gerçek iç çarpım uzayı ve `T : E →ₗ[ℝ] E`, `T.IsSymmetric` ile, olsun. Bu, @thm:man-courant-fischer teoreminin en büyük özdeğeridir. `⟪T x, x⟫ / ‖x‖ ^ 2`'nin `x ≠ 0` üzerindeki supremumunun `T`'nin bir özdeğeri olduğunu, `LinearMap.IsSymmetric.hasEigenvalue_iSup_of_finiteDimensional` kullanarak, Mathlib ile Lean'de ispatlayın.
:::

## Konuşalım

- Her deneme fonksiyonunun neden bir üst sınır verdiğini, buna karşılık bir alt sınırın neden spektrumun tamamı hakkında bilgi gerektirdiğini açıklayın.
- Gauss fonksiyonu hidrojenin temel durumunu $\%15$, kuartik salınıcınınkini $\%2$ farkla kaçırır. Gerçek özfonksiyonun biçimindeki hangi özellik bunu belirler?
- Zayıf bir kuyu neden bir ve iki boyutta bağlar da üç boyutta bağlamaz? Cevabı Hardy eşitsizliğiyle ilişkilendirin.
- Proje: $3 \cdot 4^j$ kareyle @thm:mmax-bracketing teoremini kullanarak L biçimli bölgenin $N(\lambda, -\Delta_U)$'su için üst ve alt sınırlar hesaplayın ve $N(\lambda)/\lambda$'nın $\frac{3}{4\pi}$'ye ne kadar hızlı yaklaştığını görün.
