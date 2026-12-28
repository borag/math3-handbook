---
title: Alıştırmalar
source: content/C4-optimization/08-newton-quasi-newton/exercises.md
source_hash: "6e3e9401"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:qnwt-one-step {level=1}
$f(x) = x^4 - 3x$ olsun. $x_0 = 1$ noktasından bir Newton adımı atın ve $x_1$ değerini $x^* = (3/4)^{1/3}$ minimum noktasıyla karşılaştırın. $f(x_1) < f(x_0)$ mıdır? $x_0 = 0$ noktasından başlarsak ne ters gider? $x_0 = -1$ noktasından başlayarak ilk yinelemeleri izleyin.
:::

::: exercise exr:qnwt-quadratic-one-step {level=1}
$A$ simetrik pozitif tanımlı olmak üzere $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ olsun. Herhangi bir $x_0$ noktasından atılan tek bir Newton adımının $x^* = A^{-1} b$ noktasına vardığını gösterin. Bu durum Bölüm 7'deki alt sınırlarla neden çelişmez?
:::

::: exercise exr:qnwt-decrement-quadratic {level=1}
@exr:qnwt-quadratic-one-step alıştırmasındaki $f$ için Newton azalmasının $\lambda(x) = \lVert Ax - b \rVert_{A^{-1}}$ olduğunu ve $\lambda(x)^2/2 = f(x) - f^*$ eşitliğinin sağlandığını gösterin; burada $\lVert v \rVert_{A^{-1}}^2 = v^{\mathsf T} A^{-1} v$'dir.
:::

::: exercise exr:qnwt-sqrt-diverge {level=2}
$f(x) = \sqrt{1 + x^2}$ olsun. Newton yönteminin $x_{k+1} = -x_k^3$ verdiğini gösterin. Hangi $x_0$ değerleri için yöntem yakınsar, ıraksar ya da bir döngüye girer? Yakınsama mertebesi nedir? @alg:qnwt-damped-newton içindeki sönümlü Newton yöntemi, $\alpha = 1/4$ ve $\beta = 1/2$ ile $x_0 = 2$ noktasından başlayınca ne yapar?
:::

::: exercise exr:qnwt-bfgs-positive-b {level=2}
$B_k$ simetrik pozitif tanımlı ve $s_k^{\mathsf T} y_k > 0$ olsun. Ters biçimi kullanmadan, @eq:qnwt-bfgs-b eşitliğinden $B_{k+1}$ matrisinin pozitif tanımlı olduğunu gösterin. $u^{\mathsf T} B_k v$ iç çarpımı için Cauchy-Schwarz eşitsizliğini kullanın. Ayrıca $B_{k+1} s_k = y_k$ koşulunu sağlayan herhangi bir pozitif tanımlı $B_{k+1}$ için $s_k^{\mathsf T} y_k > 0$ koşulunun gerekli olduğunu gösterin.
:::

::: exercise exr:qnwt-secant-one-dim {level=2}
Tek değişkenli durumda, birim adımlı ve @eq:qnwt-secant kiriş denklemini kullanan bir yarı Newton yönteminin, $f'$ fonksiyonuna uygulanan kiriş yöntemi (@def:nle-secant) olduğunu gösterin. $f$ üzerinde hangi koşullar altında @thm:nle-secant-order teoremi $(1 + \sqrt5)/2$ mertebesini verir?
:::

::: exercise exr:qnwt-sr1 {level=2}
Simetrik rank-bir güncellemesi, $v = y_k - B_k s_k$ ve $v^{\mathsf T} s_k \ne 0$ olmak üzere $B_{k+1} = B_k + \dfrac{v v^{\mathsf T}}{v^{\mathsf T} s_k}$ biçimindedir.

1. Bu güncellemenin @eq:qnwt-secant kiriş denklemini sağladığını gösterin.
2. $B_k + c\, u u^{\mathsf T}$ biçimindeki güncellemeler arasında kiriş denklemini sağlayan tek güncellemenin bu olduğunu gösterin.
3. $b_k > 0$ ve $s_k y_k > 0$ iken $b_{k+1} = y_k/s_k$ veren tek değişkenli bir örnek bulun. Ayrıca $B_k = I$ ve $s_k^{\mathsf T} y_k > 0$ iken $B_{k+1}$ matrisinin pozitif tanımlı olmadığı iki değişkenli bir örnek bulun.
:::

::: exercise exr:qnwt-gn-exp {level=2}
@sec:qnwt-gauss-newton kısmındaki $x_1 e^{x_2 t}$ modeli için $J(x)$ matrisini yazın. $(1, 0)$ noktasından atılan Gauss-Newton adımının, $y_i$ değerlerinin $t_i$ değerlerine göre regresyon doğrusunu uydurduğunu gösterin. `TestExpFit` verisiyle $J^{\mathsf T} J$, $J^{\mathsf T} r$ ve $x_1$ değerlerini bulun. $(1, -1)$ noktasından başlayınca doğrusal model veriyi neden bu kadar kötü tahmin eder?
:::

::: exercise exr:qnwt-affine-decrement {level=2}
@prop:qnwt-affine-invariance önermesindeki gibi $A$ tersinir olmak üzere $g(y) = f(Ay + b)$ olsun ve $x = Ay + b$ alın.

1. Newton azalmasının değişmez olduğunu gösterin: $\lambda_g(y) = \lambda_f(x)$.
2. @alg:qnwt-damped-newton içindeki doğru aramasının, $g$ için $y$ noktasında $f$ için $x$ noktasındakiyle aynı $t$ adımını seçtiğini gösterin. Böylece sönümlü Newton yöntemi de afin değişmezdir.
3. $\lVert \nabla f(x) \rVert \le \varepsilon$ durma testi değişmez midir? Hangi $A$ matrisleri için her $f$ ile $\lVert \nabla g(y) \rVert = \lVert \nabla f(x) \rVert$ olur?
:::

::: exercise exr:qnwt-local-quadratic-proof {level=3}
@thm:qnwt-local-quadratic teoremini ispatlayın.
:::

::: exercise exr:qnwt-damped-proof {level=3}
@thm:qnwt-damped teoremini ispatlayın.
:::

::: exercise exr:qnwt-wolfe-exists-proof {level=3}
@thm:qnwt-wolfe-exists teoremini ispatlayın.
:::

::: exercise exr:qnwt-two-loop-proof {level=3}
@prop:qnwt-two-loop önermesini ispatlayın.
:::

::: exercise exr:qnwt-four-papers {level=4 source=broyden1970}
1970 yılında C. Broyden, R. Fletcher, D. Goldfarb ve D. Shanno, @eq:qnwt-bfgs-h güncellemesini birbirinden ayrı olarak yayımladı [@broyden1970; @fletcher1970; @goldfarb1970; @shanno1970].

1. Goldfarb bu güncellemeyi bir varyasyonel argümanla elde etti. Çözümü $H_{k+1}$ olan en küçük değişim problemini yazın ve @eq:qnwt-bfgs-h eşitliğinin $H_{k+1} y_k = s_k$ koşulunu sağladığını kontrol edin.
2. Broyden ve Fletcher rankı iki olan güncelleme ailelerini inceledi. Her $\phi$ için $\phi B^{\mathrm{DFP}} + (1 - \phi) B^{\mathrm{BFGS}}$ matrisinin kiriş denklemini sağladığını gösterin. Burada
$$ B^{\mathrm{DFP}} = (I - \sigma_k y_k s_k^{\mathsf T}) B_k (I - \sigma_k s_k y_k^{\mathsf T}) + \sigma_k y_k y_k^{\mathsf T} , \qquad \sigma_k = \frac{1}{y_k^{\mathsf T} s_k} , $$
Davidon, Fletcher ve Powell güncellemesidir. $\phi$ hangi değeri alınca bu iki güncellemenin her biri elde edilir?
3. Shanno güncellemeyi matrislerin koşullanmasına göre seçti. İyi koşullanmış bir $H_k$ neden istenir?
:::

::: exercise exr:qnwt-levenberg {level=4 source=levenberg1944}
K. Levenberg [@levenberg1944] Gauss-Newton adımını sönümledi ve D. Marquardt [@marquardt1963] sönümlemeyi değiştirmek için bir kural verdi.

1. @eq:qnwt-lm adımı için $\lVert J d(\lambda) + r \rVert$ değerinin $\lambda$ arttıkça arttığını gösterin.
2. $\lambda$ büyüdükçe $d(\lambda)$ ile $-\nabla f$ arasındaki açının, Gauss-Newton adımının açısından $0$'a doğru azaldığını gösterin.
3. Marquardt, $I$ yerine $D = \operatorname{diag}(J^{\mathsf T} J)$ koydu. $S$ köşegen ve tersinir olmak üzere $x = S z$ ile değişkenler ölçeklendiğinde, $D$ ile elde edilen adımın değişmediğini gösterin.
:::

::: exercise exr:qnwt-rosenbrock-counts {level=2 compute=true}
Rosenbrock fonksiyonu @eq:kkt-rosenbrock üzerinde $(-1.2, 1)$ noktasından başlayarak $\lVert \nabla f \rVert < 10^{-8}$ değerine ulaşmak için gereken adımları şu yöntemlerle sayın:

1. $t_0 = 1$, $\beta = 1/2$ ve $c = 10^{-4}$ ile geri izlemeli gradyan inişi (@alg:gdes-backtracking);
2. $c_1 = 10^{-4}$ ve $c_2 = 0.9$ Wolfe sabitleriyle BFGS (@alg:qnwt-bfgs);
3. $\alpha = 10^{-4}$ ve $\beta = 1/2$ ile sönümlü Newton (@alg:qnwt-damped-newton);
4. $\Delta_0 = 1$, $\Delta_{\max} = 10$ ve $\eta = 0.1$ ile güven bölgesi yöntemi (@alg:qnwt-trust-region).

BFGS ve sönümlü Newton için $f$ değerlerinin sayısını da sayın. Makinenizde süre bakımından en hızlı yöntem hangisidir ve cevap adım sayılarının sırasından neden farklı olabilir?
:::

::: exercise exr:qnwt-lbfgs-memory {level=2 compute=true}
L-BFGS (@alg:qnwt-lbfgs) yöntemini $m = 3$, $10$ ve $30$ bellek değerleriyle, @sec:qnwt-lbfgs kısmındaki lojistik regresyon üzerinde $w = 0$ noktasından $\lVert \nabla f \rVert < 10^{-6}$ değerine kadar çalıştırın. Problemde $N = 2000$ örnek, her örnekte $20$ sıfırdan farklı elemanı olan $10\,000$ özellik ve $\lambda = 10^{-3}$ vardır. Adımları, $f$ değerlerini ve süreyi kaydedin. Sonucu geri izlemeli gradyan inişiyle karşılaştırın ve daha büyük belleğin neden adım tasarrufu sağladığını ama süreyi her zaman kısaltmadığını açıklayın.
:::

::: exercise exr:qnwt-lean-newton-linear {level=2 lean=true}
$a \ne 0$ olmak üzere $f(x) = ax - b$ için, $f(x) = 0$ denklemine uygulanan tek bir Newton adımı her $x$ noktasından $b/a$ köküne varır. Bunu Lean'de `field_simp` ve `ring` ile ispatlayın.
```lean
import Mathlib
theorem qnwt_newton_linear (a b x : ℝ) (ha : a ≠ 0) :
    x - (a * x - b) / a = b / a := by
  sorry
```
:::

::: lean exr:qnwt-lean-newton-linear
:::
