---
title: Çözümler
source: content/N4-ordinary-differential-equations/05-variable-coefficients/solutions.md
source_hash: "a7800224"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lvar-global
1. $y'' + \frac1t y' + y = 0$ biçiminde $\frac1t$ katsayısı $(-\infty, 0)$ aralığında ve $(0, \infty)$ aralığında süreklidir. Teorem bu aralıkların her birinde ve birinin içinde kalan her aralıkta geçerlidir.
2. $x^2$ fonksiyonu $a(t) x + b(t)$ biçiminde değildir. İspat, $\mathbf{x}$ bakımından en çok doğrusal büyüyen $\lVert A(t)\mathbf{x} + \mathbf{b}(t) \rVert \le \lVert A(t) \rVert \lVert \mathbf{x} \rVert + \lVert \mathbf{b}(t) \rVert$ sınırını gerektirir, $x^2$ ise daha hızlı büyür. Gerçekten de $x = 1/(1 - t)$ çözümü $t = 1$ noktasında patlar.
3. Burada $\lVert A(t) \rVert = |\sin t| \le 1$ ve $\mathbf{b} = 0$ olduğundan $|x(t)| \le \exp \big| \int_0^t |\sin s| \, ds \big| \le e^{|t|}$ olur. Kesin çözüm $x = e^{1 - \cos t} \le e^2$ sınırlıdır.
:::

::: answer chk:lvar-solution-space
1. $A\mathbf{x}_1 = (e^t, 0) = \mathbf{x}_1'$ ve $A\mathbf{x}_2 = (t e^t + e^t, e^t) = \mathbf{x}_2'$. $X(t) = \begin{bmatrix} e^t & t e^t \\ 0 & e^t \end{bmatrix}$ matrisinin determinantı $e^{2t} \ne 0$ olur. $X(0) = I$ olduğundan $\Phi(t, 0) = X(t)$ bulunur.
2. İlk çift için evet: $X(t) = \begin{bmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{bmatrix}$ tersinirdir ve $A = X' X^{-1} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ile $X' = AX$ denklemini sağlar. İkinci çift için hayır: değerler her $t$ için bağımlıdır ama fonksiyonlar bağımsızdır ve @thm:lvar-dimension gereğince bu, aynı sistemin çözümleri için olanaksızdır.
3. $X = \Phi(\cdot, 0)$ alınarak @prop:lvar-principal önermesinin 1. maddesinden $\Phi(t, s) = \Phi(t, 0) \Phi(s, 0)^{-1}$ bulunur.
:::

::: answer chk:lvar-wronskian
1. $\begin{bmatrix} 1 & t & t^2 \\ 0 & 1 & 2t \\ 0 & 0 & 2 \end{bmatrix}$ matrisi üçgendir, dolayısıyla $W = 2$.
2. $p = \frac1t$ ile @eq:lvar-abel-two gereğince $W(t) = 2 \exp\big( -\int_1^t \frac{dr}{r} \big) = \frac2t$.
3. Hayır. $W(\sin t, t \sin t) = \sin t (\sin t + t \cos t) - \cos t \cdot t \sin t = \sin^2 t$. Bu, $t = 0$ noktasında $0$ olur ama özdeş olarak $0$ değildir. @prop:lvar-wronskian-zero bunu iki çözüm için dışlar.
:::

::: answer chk:lvar-variation
1. $y_1 = 1$, $y_2 = t$ ve $W = 1$ ile $G(t, s) = t - s$ ve $y = \int_0^t (t - s) g(s) \, ds$ bulunur. İki kez integral almak $\int_0^t \int_0^r g(s) \, ds \, dr$ verir ve integral sırasını değiştirmek bunu aynı formüle dönüştürür.
2. $W(y_1 + y_2, y_2) = W(y_1, y_2) + W(y_2, y_2) = W(y_1, y_2)$ olur ve pay $(y_1 + y_2)(s) y_2(t) - (y_1 + y_2)(t) y_2(s) = y_1(s) y_2(t) - y_1(t) y_2(s)$ olur.
3. $y_1 = \cosh t$, $y_2 = \sinh t$ ve $W = 1$ ile $G(t, s) = \cosh s \sinh t - \cosh t \sinh s = \sinh(t - s)$ olur, dolayısıyla $y(t) = \int_0^t \sinh(t - s) \, g(s) \, ds$.
:::

::: answer chk:lvar-second-order
1. @eq:lvar-indicial denklemi $r^2 + 2r + 1 = 0$ olur ve çift katlı kökü $-1$'dir. Bir temel sistem $\frac1t$, $\frac{\ln t}{t}$ fonksiyonlarıdır.
2. Burada $p = -2$, $w = e^{2t}$ ve $y_1^2 = e^{2t}$ olduğundan $y_2 = e^t \int_0^t 1 \, ds = t e^t$ bulunur.
3. İndis polinomu $(r - 2)(r - 3) = r^2 - 5r + 6 = r(r - 1) + ar + b$ olmalıdır. Buradan $a = -4$ ve $b = 6$ bulunur: yalnızca $t^2 y'' - 4t y' + 6y = 0$.
:::

::: answer chk:lvar-floquet
1. $n = 1$ için $M = \Phi(2\pi) = \exp \int_0^{2\pi} (1 + \cos t) \, dt = e^{2\pi} \approx 535.5$. Tek çarpan budur ve üs, $i$'nin katları farkıyla, $1$'dir.
2. Hayır: $3$ çarpanı, $\lVert \mathbf{x}(kT) \rVert = 3^k \lVert \mathbf{x}(0) \rVert$ olan bir çözüm verir. Evet: @prop:lvar-floquet-solution önermesindeki $\frac12$ çarpanına ait Floquet çözümü $e^{\mu t}\mathbf{p}(t)$ biçimindedir ve $\operatorname{Re} \mu = -\frac{\ln 2}{T} < 0$ olduğundan $\mathbf{0}$'a yakınsar.
3. Başlangıç zamanı $s$ ile monodromi matrisi $\Phi(s, 0) M \Phi(s, 0)^{-1}$ olur ve benzer matrislerin izi aynıdır.
:::

::: answer chk:lvar-hill
1. $\omega = 2$ ve $T = \pi$ ile $\Delta = 2\cos 2\pi = 2$. Burada $M = I$ ve $c_1 \cos 2t + c_2 \sin 2t$ biçimindeki bütün çözümlerin periyodu $\pi$'dir.
2. $\rho^2 - 3\rho + 1 = 0$ denkleminden $\rho = \frac{3 \pm \sqrt5}{2}$ bulunur, yani $2.618$ ve $0.382$. Üslerin gerçek kısımları $\pm \frac1T \ln 2.618 = \pm \frac{0.962}{T}$ olur.
3. $\operatorname{tr} A = 0$ olduğundan @eq:lvar-det-m gereğince çarpımları $\det M = 1$ olur.
:::

## Alıştırmalar

::: solution exr:lvar-check-fundamental
$X' = \begin{bmatrix} 1 & 2t \\ 0 & 2 \end{bmatrix}$ ve $AX = \begin{bmatrix} 1 & 2t \\ -\frac2t + \frac2t & -2 + 4 \end{bmatrix}$ aynıdır. $\det X = 2t^2 - t^2 = t^2 \ne 0$ olduğundan $X$ bir temel matristir. $X(1)^{-1} = \begin{bmatrix} 2 & -1 \\ -1 & 1 \end{bmatrix}$ ile
$$ \Phi(t, 1) = X(t) X(1)^{-1} = \begin{bmatrix} 2t - t^2 & t^2 - t \\ 2 - 2t & 2t - 1 \end{bmatrix} . $$
Abel formülü $\det X(t) = \det X(1) \exp \int_1^t \frac2r \, dr = t^2$ verir ve bu sonuçla uyuşur.
:::

::: solution exr:lvar-wronskian-exp
$W = e^t \cdot 2e^{2t} - e^t \cdot e^{2t} = e^{3t}$. Karakteristik kökler $1$ ve $2$ olmalıdır, bu yüzden denklem $y'' - 3y' + 2y = 0$ ve $p = -3$ olur. Sonra @eq:lvar-abel-two gereğince $W(t) = W(0) e^{3t} = e^{3t}$.
:::

::: solution exr:lvar-euler-cauchy-solve
@eq:lvar-indicial denklemi $r^2 - 4r + 13 = 0$ olur ve kökleri $2 \pm 3i$'dir. @prop:lvar-euler-cauchy gereğince bir temel sistem $t^2 \cos(3 \ln t)$, $t^2 \sin(3 \ln t)$ fonksiyonlarıdır. $y(1) = 0$ koşulu birinci fonksiyonu eler ve $t^2 \sin(3 \ln t)$ fonksiyonunun $t = 1$ noktasındaki türevi $3$'tür. Böylece $y = t^2 \sin(3 \ln t)$ bulunur. Sıfırları $t = e^{-k\pi/3}$, $k = 0, 1, 2, \dots$ noktalarıdır. Bunlar $(0, 1]$ içinde sonsuz tanedir ve limitleri $0$'dır.
:::

::: solution exr:lvar-intervals
1. Standart biçimde $p = -\frac{2t}{1 - t^2}$ ve $q = \frac{6}{1 - t^2}$ olur. Bunlar $(-\infty, -1)$, $(-1, 1)$ ve $(1, \infty)$ aralıklarında süreklidir. $y = 3t^2 - 1$ için $(1 - t^2) \cdot 6 - 2t \cdot 6t + 6(3t^2 - 1) = 0$ bulunur. Yani bu çözüm, teorem söylemese de $\pm 1$ noktalarının ötesine uzanır.
2. $\tan t$ fonksiyonu $(-\frac\pi2 + k\pi, \frac\pi2 + k\pi)$ aralıklarında süreklidir. $\int \tan t \, dt = -\ln |\cos t|$ olduğundan çözümler $x = c / \cos t$ olur. $c \ne 0$ için $t \to \frac\pi2$ iken $|x(t)| \to \infty$.
:::

::: solution exr:lvar-reduction
$y'' - \frac{2}{t^2} y = 0$ biçiminde $p = 0$ ve $w = 1$ olduğundan $t_0 = 1$ ile
$$ y_2 = t^2 \int_1^t s^{-4} \, ds = \frac13 \Big( t^2 - \frac1t \Big) . $$
Demek ki $\frac1t$ ikinci bir çözümdür. @eq:lvar-indicial denklemi $r^2 - r - 2 = 0$ olur ve kökleri $2$ ile $-1$'dir, bu da uyuşur. Zorlanmış denklem için standart biçimde $g = t$, $W(t^2, \frac1t) = -3$ ve $G(t, s) = \frac13 \big( \frac{t^2}{s} - \frac{s^2}{t} \big)$ olur. Sonra
$$ y = \frac13 \int_1^t \Big( t^2 - \frac{s^3}{t} \Big) ds = \frac{t^3}{4} - \frac{t^2}{3} + \frac{1}{12 t} . $$
Bu çözümde $y(1) = 0$ ve $y'(1) = \frac34 - \frac23 - \frac1{12} = 0$ olur.
:::

::: solution exr:lvar-sec
$y_1 = \cos t$, $y_2 = \sin t$ ve $W = 1$ ile @eq:lvar-c-prime gereğince $c_1' = -\tan t$ ve $c_2' = 1$ olur. $c_1(0) = c_2(0) = 0$ ile $c_1 = \ln \cos t$ ve $c_2 = t$ bulunur. Sonra
$$ y = \cos t \ln \cos t + t \sin t . $$
$t \to \frac\pi2$ iken $\cos t \ln \cos t \to 0$ olduğundan $y \to \frac\pi2$ olur. Ama $y' = -\sin t \ln \cos t + t \cos t \to +\infty$. Çözüm, $g$ fonksiyonunun sürekli olmadığı $\frac\pi2$ noktasının ötesine uzanmaz.
:::

::: solution exr:lvar-constant-multipliers
1. $\Phi(t) = e^{tA}$ olduğundan $M = e^{TA}$ olur. Jordan biçimine uygulanan @prop:jor-power gereğince özdeğerleri, $A$'nın $\lambda$ özdeğerleri için $e^{T\lambda}$ olup katlılıkları aynıdır.
2. $\Phi(t) = \exp \int_0^t a$ olduğundan çarpan $M = e^{T\bar a}$ olur. $B = \bar a$ ve $P(t) = \exp\big( \int_0^t a - t \bar a \big)$ alabiliriz. Periyodu $T$'dir, çünkü $\int_0^{t + T} a = \int_0^t a + T\bar a$.
:::

::: solution exr:lvar-step-hill
$Q = \omega^2$ olan bir parçada, parçanın başında $(y, y')$ değerine sahip çözümün parçanın sonundaki değeri $R(y, y')$ olur. Burada
$$ R = \begin{bmatrix} \cos\theta & \frac1\omega \sin\theta \\ -\omega \sin\theta & \cos\theta \end{bmatrix} $$
ve $\theta$, $\omega$ ile parçanın uzunluğunun çarpımıdır. Böylece $M = R_2 R_1$ olur ve iz şudur:
$$ \operatorname{tr} M = \cos\theta_2 \cos\theta_1 - \frac{\omega_1}{\omega_2} \sin\theta_2 \sin\theta_1 - \frac{\omega_2}{\omega_1} \sin\theta_2 \sin\theta_1 + \cos\theta_2 \cos\theta_1 , $$
Bu, istenen formüldür. Her $R_j$ matrisinin determinantı $1$ olduğundan $\det M = 1$ olur ve @thm:lvar-hill ispatı uygulanır. $\omega_1 = 1$, $\omega_2 = 3$ ve $T = \pi$ için $\theta_1 = \frac\pi2$ ve $\theta_2 = \frac{3\pi}2$ olur, dolayısıyla $\Delta = -\frac{10}{3} \cdot 1 \cdot (-1) = \frac{10}3 > 2$. Çarpanlar $3$ ve $\frac13$ olur, yani $|y(k\pi)| + |y'(k\pi)|$ değeri $3^k$ gibi büyüyen bir çözüm vardır.
:::

::: solution exr:lvar-scalar-multiple
1. $B(t) A(t) = \int_s^t A(r) A(t) \, dr = \int_s^t A(t) A(r) \, dr = A(t) B(t)$. Çarpım kuralı gereğince $\frac{d}{dt} B^k = \sum_{j=0}^{k-1} B^j A B^{k-1-j} = k A B^{k-1}$. $\sum_k B^k/k!$ serisi ve türevlerin serisi $\sum_k A B^{k-1}/(k-1)!$ kompakt aralıklarda düzgün yakınsar, dolayısıyla $\frac{d}{dt} e^{B} = A e^{B}$ olur. $e^{B(s)} = I$ olduğundan $e^{B(t)}$ esas matris çözümdür.
2. $a(t) C$ değerleri değişmelidir, dolayısıyla $\Phi(t, s) = \exp\big( (\int_s^t a) \, C \big)$.
:::

::: solution exr:lvar-adjoint
$X X^{-1} = I$ ifadesinden $X' X^{-1} + X (X^{-1})' = 0$ çıkar, yani $(X^{-1})' = -X^{-1} X' X^{-1} = -X^{-1} A$. Sonra $\partial_s \Phi(t, s) = X(t) (X^{-1})'(s) = -\Phi(t, s) A(s)$. $Z = X^{-1}$ ile $Z' = -ZA$ olur ve devriği alınca $(Z^{\mathsf T})' = -A^{\mathsf T} Z^{\mathsf T}$ bulunur. $Z^{\mathsf T}$ matrisi tersinirdir, dolayısıyla bir temel matristir. Son olarak $(\mathbf{y}^{\mathsf T}\mathbf{x})' = -\mathbf{y}^{\mathsf T} A \mathbf{x} + \mathbf{y}^{\mathsf T} A \mathbf{x} = 0$.
:::

::: solution exr:lvar-mathieu-compute
Bir periyot boyunca Runge-Kutta yönteminin $2000$ adımıyla, büyük olan çarpan $|\rho| = \frac12 \big( |\Delta| + \sqrt{\Delta^2 - 4} \big)$ olur:

| $q$ | $\Delta$ | $\frac1\pi \ln \lvert\rho\rvert$ | $q/2$ |
|---|---|---|---|
| $0.05$ | $-2.00617$ | $0.02499$ | $0.025$ |
| $0.1$ | $-2.02467$ | $0.04994$ | $0.05$ |
| $0.2$ | $-2.09858$ | $0.09954$ | $0.1$ |
| $0.3$ | $-2.22149$ | $0.14846$ | $0.15$ |
| $0.5$ | $-2.61242$ | $0.24315$ | $0.25$ |

Küçük $q$ için büyüme hızı $q/2$'ye yakındır. Çarpanlar negatiftir, bu yüzden büyüyen çözüm her periyotta işaret değiştirir. $q = 0.1$ için $\Delta(a) + 2$ üzerinde ikiye bölme yöntemi $a = 0.89877$ ve $a = 1.09873$ değerlerini verir. $a = 1$ noktasındaki dilin genişliği $0.19997$ olup $2q$'ya yakındır.
:::

::: solution exr:lvar-lean
`Matrix.det_fin_two_of` lemması determinantı $e^t \cdot 2e^{2t} - e^{2t} e^t$ biçiminde açar ve `Real.exp_add` $e^{3t}$ ifadesini $e^t e^{2t}$ olarak yazar. Dosya Mathlib ile kontrol edildi.

```lean
open Real

theorem lvar_wronskian_exp (t : ℝ) :
    !![exp t, exp (2 * t); exp t, 2 * exp (2 * t)].det = exp (3 * t) := by
  rw [Matrix.det_fin_two_of]
  have h : exp (3 * t) = exp t * exp (2 * t) := by
    rw [← Real.exp_add]
    ring_nf
  rw [h]
  ring
```
:::

::: solution exr:lvar-normal-form
$w = \exp\big( -\frac12 \int p \big)$ olsun. O zaman $w' = -\frac12 p w$ ve $w'' = \big( \frac{p^2}{4} - \frac{p'}{2} \big) w$ olur. $y = uw$ için
$$ y'' + p y' + q y = w \Big( u'' - p u' + \Big( \frac{p^2}{4} - \frac{p'}{2} \Big) u + p u' - \frac{p^2}{2} u + q u \Big) = w \Big( u'' + \Big( q - \frac{p'}{2} - \frac{p^2}{4} \Big) u \Big) . $$
$w \ne 0$ olduğundan $y$, ancak ve ancak $u$ ikinci denklemi çözüyorsa birinci denklemi çözer. Bessel denklemi için $p = \frac1t$, $q = 1 - \frac{\nu^2}{t^2}$ ve $w = t^{-1/2}$ olur. Yeni denklem şudur:
$$ u'' + \Big( 1 + \frac{\frac14 - \nu^2}{t^2} \Big) u = 0 . $$
$\nu = \frac12$ için bu $u'' + u = 0$ olur, dolayısıyla çözümler $y = t^{-1/2} (c_1 \cos t + c_2 \sin t)$ fonksiyonlarıdır.
:::

::: solution exr:lvar-abel-direct
1. $W' = y_1 y_2'' - y_1'' y_2 = y_1(-p y_2' - q y_2) - (-p y_1' - q y_1) y_2 = -p W$. Böylece $\big( W e^{\int_{t_0}^t p} \big)' = 0$ ve $W = C \exp\big( -\int_{t_0}^t p \big)$.
2. Wronski matrisinin satırları $i = 0, \dots, n-1$ için $\mathbf{r}_i = (y_1^{(i)}, \dots, y_n^{(i)})$ olsun. Determinant her satırda doğrusaldır, dolayısıyla $W'$, bir $\mathbf{r}_i$ satırının $\mathbf{r}_i' = \mathbf{r}_{i+1}$ ile değiştirildiği $n$ determinantın toplamıdır. $i < n - 1$ için bu determinantın iki satırı eşittir ve değeri $0$'dır. $i = n - 1$ için denklem $\mathbf{r}_n = -\sum_{k=0}^{n-1} p_k \mathbf{r}_k$ verir. Son satırdaki doğrusallık gereğince $k < n - 1$ olan her terimin yine iki satırı eşittir ve $k = n - 1$ terimi $-p_{n-1} W$ olur.
:::

::: solution exr:lvar-lyapunov-change
1. Bir çözüm $\mathbf{x} = \Phi(t)\mathbf{c} = P(t) e^{tB} \mathbf{c}$ biçimindedir, dolayısıyla $\mathbf{y} = P^{-1}\mathbf{x} = e^{tB}\mathbf{c}$ ve $\mathbf{y}' = B\mathbf{y}$ olur. $P = \Phi e^{-tB}$ ifadesinden $P' = A\Phi e^{-tB} - \Phi e^{-tB} B = AP - PB$ bulunur.
2. Çözümler $\mathbf{x} = Q(t) e^{tC} \mathbf{c}$ biçimindedir, dolayısıyla $Q(t) e^{tC}$ bir temel matristir ve @prop:lvar-principal gereğince $\Phi(t) = Q(t) e^{tC} Q(0)^{-1}$ olur. $Q(T) = Q(0)$ ile $M = \Phi(T) = Q(0) e^{TC} Q(0)^{-1}$ bulunur.
:::

::: solution exr:lvar-multiplier-product
1. $(y, y')$ sistemi $\begin{bmatrix} 0 & 1 \\ -q & -p \end{bmatrix}$ matrisine sahiptir ve izi $-p$'dir. Dolayısıyla @eq:lvar-det-m gereğince $\det M = \exp\big( -\int_0^T p \big)$ olur. $\int_0^T p < 0$ ise iki çarpanın çarpımı $1$'den büyüktür, yani birinde $|\rho| > 1$ olur ve @prop:lvar-multiplier-stability önermesinin 3. maddesi sınırsız bir çözüm verir.
2. $y = e^{-\gamma t} u$ ile $y' = e^{-\gamma t}(u' - \gamma u)$ ve $y'' = e^{-\gamma t}(u'' - 2\gamma u' + \gamma^2 u)$ olur, dolayısıyla $y'' + 2\gamma y' = e^{-\gamma t}(u'' - \gamma^2 u)$. Yani $y$, ancak ve ancak $u$, $a$ yerine $a - \gamma^2$ alınmış Mathieu denklemini çözüyorsa sönümlü denklemi çözer. $u(t + \pi) = \rho u(t)$ sağlayan bir Floquet çözümü $u$, $y(t + \pi) = e^{-\gamma\pi} \rho \, y(t)$ verir; dolayısıyla çarpanlar $e^{-\gamma\pi}\rho$ olur. İki $\rho$ için de $|\rho| < e^{\gamma\pi}$ ise bütün çözümler $0$'a yakınsar. $\gamma > 0$ için, $\rho_1 \rho_2 = 1$ ve gerçek $\rho$ için $|\Delta| = |\rho| + 1/|\rho|$ olduğundan bu, ancak ve ancak $|\Delta(a - \gamma^2, q)| < 2\cosh \gamma\pi$ ise geçerlidir. Sönüm kararsız dilleri daraltır ve onları $q = 0$ ekseninden yukarı kaldırır.
:::

::: solution exr:lvar-floquet-paper
1. $y_1, \dots, y_n$ bir temel sistem, $Y(t)$ de eşlik sisteminin, sütunları bunlardan gelen matrisi olsun. O zaman @eq:lvar-shift eşitliğindeki gibi, tersinir bir $M$ matrisi için $Y(t + T) = Y(t) M$ olur. $M\mathbf{v} = \rho\mathbf{v}$ ise $y = \sum_k v_k y_k$ çözümü $y(t + T) = \rho\, y(t)$ sağlar. Kökler farklıysa özvektörler $\mathbb{C}^n$ için bir taban oluşturur ve onların verdiği $n$ çözüm bir temel sistem oluşturur.
2. $M\mathbf{v}_1 = \rho \mathbf{v}_1$, $M\mathbf{v}_2 = \rho\mathbf{v}_2 + \mathbf{v}_1$ olan bir Jordan zinciri alın ve $y_1$, $y_2$ bunların verdiği çözümler olsun. O zaman $y_1(t + T) = \rho y_1(t)$ ve $y_2(t + T) = \rho y_2(t) + y_1(t)$ olur. @prop:lvar-floquet-solution gereğince $y_1 = e^{\mu t} p_1$ ve $p_1$'in periyodu $T$'dir. $p_2 = e^{-\mu t} y_2 - \frac{t}{\rho T} p_1$ olsun. O zaman
$$ p_2(t + T) = \frac{1}{\rho} e^{-\mu t} \big( \rho y_2(t) + y_1(t) \big) - \frac{t + T}{\rho T} p_1(t) = e^{-\mu t} y_2(t) - \frac{t}{\rho T} p_1(t) = p_2(t) . $$
Böylece $y_2 = e^{\mu t}\big( p_2 + \frac{t}{\rho T} p_1 \big)$ olur: periyodik bir fonksiyon artı $t$ çarpı periyodik bir fonksiyon, bunun $e^{\mu t}$ ile çarpımı.
:::

::: solution exr:lvar-hill-paper
1. Terim terim $y'' = -\sum_j (c + 2j)^2 b_j e^{i(c + 2j)t}$ olur ve $Qy = \sum_{m, k} \theta_m b_k e^{i(c + 2m + 2k)t}$ ifadesinde $m + k = j$ olan terimler $e^{i(c + 2j)t}$ için $\sum_k \theta_{j-k} b_k$ katsayısını verir. $y'' + Qy = 0$ içinde katsayıları karşılaştırmak sistemi verir.
2. $-2q\cos 2t = -q e^{2it} - q e^{-2it}$ olduğundan katsayılar belirtildiği gibidir. $c = 1$ için yalnızca $b_{-1}$ ve $b_0$ tutulduğunda $j = 0$ ve $j = -1$ denklemleri şunlardır:
$$ b_0 = a b_0 - q b_{-1} , \qquad b_{-1} = -q b_0 + a b_{-1} . $$
Bunların sıfırdan farklı bir çözümü ancak ve ancak $(a - 1)^2 - q^2 = 0$, yani $a = 1 \pm q$ ise vardır. $q = 0.1$ için bu $0.9$ ve $1.1$ verir; hesaplanan değerler $0.89877$ ve $1.09873$'tür ve hata $q^2/8$'e yakındır. $c = 1$ için her $e^{i(1 + 2j)t}$ terimi $t \mapsto t + \pi$ altında işaret değiştirir, dolayısıyla $y(t + \pi) = -y(t)$ olur. O zaman $-1$ bir çarpandır ve $\Delta = -2$ olur; @thm:lvar-hill gereğince kararlılığın değiştiği yer burasıdır.
:::
