---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/05-variable-coefficients/exercises.md
source_hash: "efb7811d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lvar-check-fundamental {level=1}
$X(t) = \begin{bmatrix} t & t^2 \\ 1 & 2t \end{bmatrix}$ matrisinin, $(0, \infty)$ üzerinde $\mathbf{x}' = \begin{bmatrix} 0 & 1 \\ -2/t^2 & 2/t \end{bmatrix} \mathbf{x}$ sisteminin bir temel matrisi olduğunu gösterin. $\Phi(t, 1)$ matrisini bulun ve $\det X$ için Abel formülünü kontrol edin.
:::

::: exercise exr:lvar-wronskian-exp {level=1}
$W(e^t, e^{2t})$ Wronskiyenini hesaplayın. Bu iki çözüme sahip, sabit katsayılı bir $y'' + p y' + q y = 0$ denklemi bulun ve bu denklem için @eq:lvar-abel-two formülünü kontrol edin.
:::

::: exercise exr:lvar-euler-cauchy-solve {level=1}
$(0, \infty)$ üzerinde $t^2 y'' - 3t y' + 13 y = 0$ denkleminin bir temel sistemini ve $y(1) = 0$, $y'(1) = 3$ koşullarını sağlayan çözümünü bulun. Bu çözümün $(0, 1]$ aralığında kaç sıfırı vardır?
:::

::: exercise exr:lvar-intervals {level=1}
@thm:lvar-global hangi aralıklarda bütün aralık üzerinde çözümler verir?

1. $(1 - t^2) y'' - 2t y' + 6 y = 0$. $y = 3t^2 - 1$ fonksiyonunun bütün $\mathbb{R}$ üzerinde bir çözüm olduğunu gösterin.
2. $x' = (\tan t) \, x$. Bütün çözümleri bulun ve $0$ dışındaki hiçbir çözümün $t = \pi/2$ noktasının ötesine uzanmadığını gösterin.
:::

::: exercise exr:lvar-reduction {level=2}
$y_1 = t^2$ fonksiyonu, $(0, \infty)$ üzerinde $t^2 y'' - 2y = 0$ denklemini çözer. @prop:lvar-reduction ile ikinci bir çözüm bulun ve @prop:lvar-euler-cauchy ile karşılaştırın. Sonra $t^2 y'' - 2y = t^3$ denklemini, $y(1) = y'(1) = 0$ koşuluyla @eq:lvar-green ile çözün.
:::

::: exercise exr:lvar-sec {level=2}
$(-\pi/2, \pi/2)$ üzerinde $y'' + y = \sec t$ denklemini, $y(0) = y'(0) = 0$ koşuluyla sabitlerin değişimi yöntemiyle çözün. $t \to \pi/2$ iken $y$ ve $y'$ fonksiyonlarına ne olur?
:::

::: exercise exr:lvar-constant-multipliers {level=2}
1. Sabit bir $A$ matrisi her $T > 0$ için $T$ periyotludur. $T$ periyodu için monodromi matrisini ve Floquet çarpanlarını bulun.
2. $a \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu $T$ periyotlu ve sürekli olsun ve $\bar a = \frac1T \int_0^T a$ olsun. $x' = a(t) x$ denkleminin Floquet çarpanını ve @thm:lvar-floquet teoremindeki $P(t)$ ile $B$ çarpanlarını bulun.
:::

::: exercise exr:lvar-step-hill {level=2}
$\omega_1, \omega_2 > 0$ olmak üzere $0 \le t < T/2$ için $Q(t) = \omega_1^2$, $T/2 \le t < T$ için $Q(t) = \omega_2^2$ olsun ve $Q$ fonksiyonunu $T$ periyoduyla genişletin. Bu $Q$ sürekli değildir, ama her parçada $y'' + Q y = 0$ denklemini çözen $C^1$ sınıfından $y$ fonksiyonu @sec:lvar-hill kısmındaki gibi davranır. Şunu gösterin:
$$ \Delta = 2 \cos\theta_1 \cos\theta_2 - \Big( \frac{\omega_1}{\omega_2} + \frac{\omega_2}{\omega_1} \Big) \sin\theta_1 \sin\theta_2 , \qquad \theta_j = \frac{\omega_j T}{2} . $$
$\omega_1 = 1$, $\omega_2 = 3$ ve $T = \pi$ alın. Her yerde $Q \ge 1$ olmasına rağmen sınırsız çözümlerin bulunduğunu gösterin.
:::

::: exercise exr:lvar-scalar-multiple {level=2}
Her $s, t \in J$ için $A(t) A(s) = A(s) A(t)$ olsun ve sabit bir $s$ için $B(t) = \int_s^t A(r) \, dr$ olsun.

1. $B(t)$ matrisinin $A(t)$ ile değişmeli olduğunu ve $\frac{d}{dt} e^{B(t)} = A(t) e^{B(t)}$ olduğunu gösterin. $\Phi(t, s) = e^{B(t)}$ sonucunu çıkarın.
2. Bunu, sürekli bir $a$ fonksiyonu ve sabit bir $C$ matrisi için $A(t) = a(t) C$ durumuna uygulayın.
:::

::: exercise exr:lvar-adjoint {level=2}
$\partial_s \Phi(t, s) = -\Phi(t, s) A(s)$ olduğunu gösterin. $X$, @eq:lvar-homogeneous sisteminin bir temel matrisi ise $(X^{-1})^{\mathsf T}$ matrisinin, $\mathbf{y}' = -A(t)^{\mathsf T} \mathbf{y}$ eşlenik sisteminin bir temel matrisi olduğunu ve iki sistemin $\mathbf{x}$ ile $\mathbf{y}$ çözümleri için $\mathbf{y}(t) \cdot \mathbf{x}(t)$ değerinin sabit olduğunu gösterin.
:::

::: exercise exr:lvar-mathieu-compute {level=2 compute=true}
$a = 1$ ve $q = 0.05, 0.1, 0.2, 0.3, 0.5$ için Mathieu denkleminin $\Delta$ değerini `HillTrace` ya da herhangi bir Runge-Kutta çözücüsüyle hesaplayın. Büyük olan $\rho$ çarpanını ve üssünün gerçek kısmı olan $\frac1\pi \ln |\rho|$ değerini bulun ve bunu $q/2$ ile karşılaştırın. Sonra $q = 0.1$ için $\Delta = -2$ koşulunu sağlayan, $1$ yakınındaki iki $a$ değerini ikiye bölme yöntemiyle bulun.
:::

::: exercise exr:lvar-lean {level=2 lean=true}
Her gerçek $t$ için $\det \begin{bmatrix} e^t & e^{2t} \\ e^t & 2e^{2t} \end{bmatrix} = e^{3t}$ olduğunu Lean'de ispatlayın. Bu, @exr:lvar-wronskian-exp alıştırmasındaki Wronskiyendir.
:::

::: lean exr:lvar-lean
:::

::: exercise exr:lvar-normal-form {level=3}
$p$ fonksiyonu $C^1$ sınıfından olsun. $y = u \exp\big(-\frac12 \int p\big)$ yerine koymasının $y'' + p y' + q y = 0$ denklemini şu denkleme dönüştürdüğünü gösterin:
$$ u'' + \Big( q - \frac{p'}{2} - \frac{p^2}{4} \Big) u = 0 . $$
Bunu $(0, \infty)$ üzerinde $t^2 y'' + t y' + (t^2 - \nu^2) y = 0$ Bessel denklemine uygulayın ve $\nu = \frac12$ için bütün çözümleri bulun.
:::

::: exercise exr:lvar-abel-direct {level=3}
1. $y_1$, $y_2$ fonksiyonları $y'' + p y' + q y = 0$ denklemini çözsün. Türev alarak, $W = y_1 y_2' - y_1' y_2$ fonksiyonunun $W' = -pW$ eşitliğini sağladığını gösterin ve @eq:lvar-abel-two formülünü matris kullanmadan çıkarın.
2. $y_1, \dots, y_n$ fonksiyonları $g = 0$ için @eq:lvar-order-n denklemini çözsün. Wronskiyenin türevini satır satır alın ve $W' = -p_{n-1} W$ olduğunu gösterin.
:::

::: exercise exr:lvar-lyapunov-change {level=3}
@thm:lvar-floquet teoremindeki gibi $\Phi(t) = P(t) e^{tB}$ olsun.

1. $\mathbf{y} = P(t)^{-1}\mathbf{x}$ dönüşümünün @eq:lvar-homogeneous sistemini $\mathbf{y}' = B\mathbf{y}$ sistemine çevirdiğini ve $P' = AP - PB$ olduğunu gösterin.
2. Tersine, $Q$ fonksiyonu $T$ periyotlu, $C^1$ sınıfından ve her $t$ için tersinir olsun. $\mathbf{x} = Q(t)\mathbf{y}$ dönüşümü, @eq:lvar-homogeneous sistemini sabit bir $C$ matrisiyle $\mathbf{y}' = C\mathbf{y}$ sistemine çevirsin. $e^{TC}$ matrisinin $M$ matrisine benzer olduğunu gösterin.
:::

::: exercise exr:lvar-multiplier-product {level=3}
$p$ ve $q$ fonksiyonları sürekli ve $T$ periyotlu olsun.

1. $y'' + p y' + q y = 0$ denkleminin Floquet çarpanlarının çarpımının $\exp\big(-\int_0^T p\big)$ olduğunu gösterin. $\int_0^T p < 0$ ise denklemin sınırsız bir çözümü bulunduğu sonucunu çıkarın.
2. $y = e^{-\gamma t} u$ dönüşümünün, sönümlü Mathieu denklemi $y'' + 2\gamma y' + (a - 2q \cos 2t) y = 0$ denklemini, $a$ yerine $a - \gamma^2$ alınmış Mathieu denklemine ($u$ için) çevirdiğini gösterin. Sönümlü denklemin Floquet çarpanlarını Mathieu denkleminin çarpanlarıyla ifade edin ve bütün çözümlerin $0$'a yakınsaması için koşulu bulun.
:::

::: exercise exr:lvar-floquet-paper {level=4 source=floquet1883}
Floquet, katsayıları $T$ periyotlu olan $n$. mertebeden tek bir denklemi ve bir periyodun bir temel çözüm sistemine uyguladığı doğrusal dönüşümü inceledi.

1. $\det(M - \rho I) = 0$ denkleminin her $\rho$ kökü için $y(t + T) = \rho \, y(t)$ koşulunu sağlayan bir çözüm bulunduğunu ve $n$ kök birbirinden farklıysa her çözümün böyle $n$ çözümün toplamı olduğunu gösterin.
2. $\rho = e^{\mu T}$, yalnızca bir özvektörü olan bir çift kök olsun. $y_1(t + T) = \rho y_1(t)$ ve $y_2(t + T) = \rho y_2(t) + y_1(t)$ koşullarını sağlayan $y_1$, $y_2$ çözümlerinin bulunduğunu ve $T$ periyotlu $p_1$, $p_2$ fonksiyonlarıyla $y_1 = e^{\mu t} p_1(t)$ ve $y_2 = e^{\mu t} \big( p_2(t) + \frac{t}{\rho T} p_1(t) \big)$ olduğunu gösterin.
:::

::: exercise exr:lvar-hill-paper {level=4 source=hill1886}
Hill, $y'' + Q y = 0$ denkleminin katsayısını $\theta_{-k} = \theta_k$ olmak üzere $Q(t) = \sum_k \theta_k e^{2kit}$ Fourier serisi olarak yazdı ve $y = \sum_j b_j e^{i(c + 2j)t}$ biçiminde bir çözüm aradı.

1. Biçimsel bir çözümün her $j$ tam sayısı için $(c + 2j)^2 b_j = \sum_k \theta_{j-k} b_k$ koşulunu sağlaması gerektiğini gösterin. Bu sonsuz doğrusal denklem sisteminin sıfırdan farklı bir çözümü yalnızca sonsuz bir determinant sıfır olduğunda vardır.
2. Mathieu denklemi için $\theta_0 = a$, $\theta_{\pm 1} = -q$ ve diğer bütün $\theta_k = 0$ olur. $c = 1$ alın, yalnızca $b_{-1}$ ve $b_0$ bilinmeyenlerini tutun ve kesilmiş sistemin ancak ve ancak $a = 1 \pm q$ ise sıfırdan farklı bir çözümü bulunduğunu gösterin. Bunu @exr:lvar-mathieu-compute alıştırmasının değerleriyle karşılaştırın ve $c = 1$ değerinin neden kararsız dilin sınırına ait olduğunu açıklayın.
:::
