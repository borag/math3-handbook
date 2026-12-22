---
title: Çözümler
source: content/N2-multivariable-calculus/09-lagrange/solutions.md
source_hash: "2f391e6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lag-curve
1. $f(\cos t, \sin t) = \cos t + \sin t = \sqrt2 \sin(t + \pi/4)$. En büyük değer $\sqrt2$'dir ve $t = \pi/4$ için, yani $(1, 1)/\sqrt2$ noktasında elde edilir. En küçük değer $-\sqrt2$'dir ve $t = 5\pi/4$ için, yani $-(1, 1)/\sqrt2$ noktasında elde edilir.
2. $\nabla f = (1, 1)$ ve $\nabla g = (2, 0)$. Bunlar aynı doğru üzerinde değildir. $(1, 0)$ noktasındaki teğet yönü $(0, 1)$'dir ve $\nabla f \cdot (0, 1) = 1 > 0$ olduğundan çember üzerinde yukarı, yani saat yönünün tersine gittiğimizde $f$ artar.
:::

::: answer chk:lag-theorem
1. Elips kompakttır ve $\nabla g = (2x, 8y)$ yalnızca orijinde sıfırdır, orijin ise elips üzerinde değildir. Denklemler $1 = 2\lambda x$ ve $2 = 8\lambda y$'dir, buradan $x = 1/(2\lambda)$ ve $y = 1/(4\lambda)$ bulunur. Kısıt $1/(4\lambda^2) + 1/(4\lambda^2) = 8$ verir, yani $\lambda = \pm\tfrac14$. $\lambda = \tfrac14$ için nokta $(2, 1)$'dir ve $f = 4$ olur. $\lambda = -\tfrac14$ için nokta $(-2, -1)$'dir ve $f = -4$ olur. En büyük değer 4, en küçük değer $-4$'tür.
2. Şimdi $1/(2\lambda^2) = c$ olur, yani maksimumda $\lambda = 1/\sqrt{2c}$'dir, nokta $(\sqrt{2c}/2, \sqrt{2c}/4)$'tür ve $M(c) = \sqrt{2c}$'dir. O zaman $M'(c) = 1/\sqrt{2c}$ olur ve bu, $c = 8$ için madde 1'deki çarpan olan $\tfrac14$'tür.
:::

::: answer chk:lag-several
1. Denklemler $(1, 0, 0) = \lambda (2x, 2y, 2z) + \mu (0, 1, 1)$'dir. Son ikisi $2\lambda y = 2\lambda z = -\mu$ verir. $\lambda = 0$ ise birincisi $1 = 0$ verir, bu yüzden $\lambda \ne 0$ ve $y = z$'dir. Düzlem $y = z = \tfrac12$ verir, küre de $x^2 = \tfrac12$ verir. $x$'in en büyük değeri $(1/\sqrt2, \tfrac12, \tfrac12)$ noktasında $1/\sqrt2$'dir, en küçük değeri $-1/\sqrt2$'dir.
2. $(2x, 2y, 2z)$ ve $(0, 1, 1)$ gradyanları yalnızca $x = 0$ ve $y = z$ ise bağımlıdır. O zaman düzlem $y = z = \tfrac12$ verir ve $x^2 + y^2 + z^2 = \tfrac12 \ne 1$ olur. Yani çember üzerinde böyle bir nokta yoktur.
:::

::: answer chk:lag-applications
1. $n = 3$ için @prop:lag-am-gm gereğince $xyz \le \big((x + y + z)/3\big)^3 = 8$ olur ve eşitlik $(2, 2, 2)$ noktasında sağlanır. Yani en büyük değer 8'dir.
2. Matris $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$'dir; özdeğerleri 3 ve 1, özvektörleri $(1, 1)$ ve $(1, -1)$'dir. @prop:rayleigh-quotient-extremum gereğince en büyük değer $\pm(1, 1)/\sqrt2$ noktalarında 3, en küçük değer $\pm(1, -1)/\sqrt2$ noktalarında 1'dir.
:::

::: answer chk:lag-inequality
1. İçeride $\nabla(xy) = (y, x) = \mathbf{0}$ yalnızca orijinde olur ve orada $f = 0$'dır. Orijin bir eyer noktasıdır: $y = x$ doğrusu üzerinde $f > 0$, $y = -x$ doğrusu üzerinde $f < 0$'dır. Kenarda @ex:lag-circle örneği en büyük değeri $\pm(1, 1)$ noktalarında 1, en küçük değeri $\pm(1, -1)$ noktalarında $-1$ olarak verir. Bunlar disk üzerindeki uç değerlerdir.
2. $(1, 1)$ noktasında $(1, 1) = \lambda (2, 2)$ denklemleri, @prop:lag-boundary-sign önermesinin bir maksimumda istediği gibi $\lambda = \tfrac12 \ge 0$ verir. Minimum noktalarında $\lambda = -\tfrac12 \le 0$'dır.
:::

## Alıştırmalar

::: solution exr:lag-practice
1. Denklemler $2xy = 2\lambda x$ ve $x^2 = 2\lambda y$'dir. $x = 0$ ise $y = \pm\sqrt3$ ve $f = 0$ olur. $x \ne 0$ ise $y = \lambda$ ve $x^2 = 2y^2$ olur, yani $3y^2 = 3$, $y = \pm 1$, $x = \pm\sqrt2$ ve $f = 2y$ bulunur. En büyük değer $(\pm\sqrt2, 1)$ noktalarında 2, en küçük değer $(\pm\sqrt2, -1)$ noktalarında $-2$'dir.
2. Denklemler $(1, -2, 2) = 2\lambda (x, y, z)$ der, yani nokta $(1, -2, 2)$'nin bir katıdır ve bu vektörün uzunluğu 3'tür. Kürenin noktaları $\pm(1, -2, 2)$'dir. En büyük değer $f(1, -2, 2) = 9$, en küçük değer $-9$'dur.
3. @ex:lag-quartic örneğindeki gibi: en büyük değer $(\pm 2^{-1/4}, \pm 2^{-1/4})$ noktalarında $\sqrt2$, en küçük değer $(\pm 1, 0)$ ve $(0, \pm 1)$ noktalarında 1'dir.
:::

::: solution exr:lag-ellipse-distance
$f = x^2 + y^2$ fonksiyonunu minimize ve maksimize edin. $x^2 + xy + y^2 = 3$ kümesi kapalıdır ve $x^2 + xy + y^2 \ge \tfrac12 (x^2 + y^2)$ olduğundan sınırlıdır. $(2x + y, x + 2y)$ gradyanı yalnızca orijinde sıfırdır. $2x = \lambda (2x + y)$ ve $2y = \lambda (x + 2y)$ denklemlerinde birincisini $y$ ile, ikincisini $x$ ile çarpıp çıkarırsak $0 = \lambda (y^2 - x^2)$ buluruz. Burada $\lambda \ne 0$'dır, yoksa $x = y = 0$ olurdu. Yani $y = x$ ya da $y = -x$'tir. $y = x$ ise $3x^2 = 3$ olur, noktalar $\pm(1, 1)$'dir ve uzaklık $\sqrt2$'dir. $y = -x$ ise $x^2 = 3$ olur, noktalar $\pm(\sqrt3, -\sqrt3)$'tür ve uzaklık $\sqrt6$'dır. Yani en yakın noktalar $\pm(1, 1)$, en uzak noktalar $\pm(\sqrt3, -\sqrt3)$'tür.
:::

::: solution exr:lag-can
Alan $A = 2\pi r^2 + 2\pi r h$'dir ve kısıt $r, h > 0$ için $\pi r^2 h = V$'dir. Kısıt üzerinde $A \ge 2\pi r h = 2V/r$ ve $A \ge 2\pi r^2$ olur, bu yüzden $r$ küçük ya da büyük olduğunda $A$ büyüktür. Alanı $A_0$ olan bir kutu sabitleyin. $A \le A_0$ olan kutularda $r$, $r_0 > 0$ olmak üzere $[r_0, r_1]$ kapalı aralığındadır ve $h = V/(\pi r^2)$'dir. Bu yüzden bu kutular kompakt bir küme oluşturur ve $A$ orada bir en küçük değer alır. Bu, bütün kutular arasındaki en küçük değerdir.

Denklemler $4\pi r + 2\pi h = \lambda \cdot 2\pi r h$ ve $2\pi r = \lambda \pi r^2$'dir. İkincisi $\lambda = 2/r$ verir, o zaman birincisi $4\pi r + 2\pi h = 4\pi h$ verir, yani $h = 2r$'dir.
:::

::: solution exr:lag-two-constraints-practice
Eğri kapalı ve sınırlıdır ve $(1, 1, 1)$ ile $(0, 2y, 2z)$ gradyanları eğri üzerinde bağımsızdır, çünkü $y = z = 0$ silindir üzerinde değildir. $(1, 2, 0) = \lambda (1, 1, 1) + \mu (0, 2y, 2z)$ denklemleri $\lambda = 1$, $2\mu y = 1$ ve $2\mu z = -1$ verir. Yani $z = -y$ olur ve silindir $y = \pm\sqrt2$ verir. Düzlem $x = 1 - y - z = 1$ verir. En büyük değer $(1, \sqrt2, -\sqrt2)$ noktasında $1 + 2\sqrt2$, en küçük değer $(1, -\sqrt2, \sqrt2)$ noktasında $1 - 2\sqrt2$'dir.
:::

::: solution exr:lag-weighted-am-gm
$s > 0$ sabitleyin ve $x_i \ge 0$ ve $w_1 x_1 + \dots + w_n x_n = s$ olan noktaların kompakt $T$ kümesi üzerinde $P(\mathbf{x}) = x_1^{w_1} \cdots x_n^{w_n}$ olsun. $P$ orada süreklidir, $(s, \dots, s)$ noktasında pozitiftir ve bir $x_i = 0$ olduğunda 0'dır. Bu yüzden en büyük değerini bütün $a_i > 0$ olan bir $\mathbf{a}$ noktasında alır. Orada $\partial_i P = w_i P / x_i$ ve $\nabla g = (w_1, \dots, w_n)$'dir, bu yüzden $w_i P(\mathbf{a})/a_i = \lambda w_i$ olur ve tüm $a_i$ değerleri $P(\mathbf{a})/\lambda$'ya eşittir. Kısıt $a_i = s$ verir ve $P(\mathbf{a}) = s^{w_1 + \dots + w_n} = s$ olur. Yani $T$ üzerinde $P \le s$'dir ve eşitlik yalnızca $\mathbf{a}$ noktasında sağlanır. $s = w_1 x_1 + \dots + w_n x_n$ alın.
:::

::: solution exr:lag-plane-distance
$f(\mathbf{x}) = \lVert \mathbf{x} - \mathbf{p} \rVert^2$ fonksiyonunu hiperdüzlem üzerinde minimize edin. @sec:lag-applications kısmındaki parabolde olduğu gibi bir en küçük değer vardır: hiperdüzlemin, $\mathbf{p}$ merkezli ve hiperdüzlemle kesişen kapalı bir yuvarın içinde kalan noktalarının oluşturduğu kompakt kümeye kısıtlayın. $g = \mathbf{a} \cdot \mathbf{x}$'in gradyanı $\mathbf{a} \ne \mathbf{0}$'dır. $2(\mathbf{x} - \mathbf{p}) = \lambda \mathbf{a}$ denklemi, $t = \lambda/2$ olmak üzere $\mathbf{x} = \mathbf{p} + t\mathbf{a}$ der. Kısıt $\mathbf{a} \cdot \mathbf{p} + t \lVert \mathbf{a} \rVert^2 = b$ verir, yani $t = (b - \mathbf{a} \cdot \mathbf{p}) / \lVert \mathbf{a} \rVert^2$'dir. Tek aday budur ve uzaklık $|t| \lVert \mathbf{a} \rVert = |\mathbf{a} \cdot \mathbf{p} - b| / \lVert \mathbf{a} \rVert$'dir. $\mathbf{p} = \mathbf{0}$ için bu, @prop:rn-distance-hyperplane önermesindeki gibi $|b| / \lVert \mathbf{a} \rVert$'dir.
:::

::: solution exr:lag-snell
1. Doğrunun üstündeki parçanın uzunluğu $a / \cos\theta_1$, altındaki parçanın uzunluğu $b / \cos\theta_2$'dir, bu yüzden $\theta_1, \theta_2 \in (-\pi/2, \pi/2)$ için $T = a/(v_1 \cos\theta_1) + b/(v_2 \cos\theta_2)$ olur. Yol doğruyu $x = a \tan\theta_1$ noktasında keser ve $x = a\tan\theta_1 + b\tan\theta_2$ noktasında biter, yani kısıt $a\tan\theta_1 + b\tan\theta_2 = d$'dir.
2. Denklemler şunlardır:
$$ \frac{a \sin\theta_1}{v_1 \cos^2\theta_1} = \frac{\lambda a}{\cos^2\theta_1} , \qquad \frac{b \sin\theta_2}{v_2 \cos^2\theta_2} = \frac{\lambda b}{\cos^2\theta_2} , $$
yani $\sin\theta_1 / v_1 = \lambda = \sin\theta_2 / v_2$'dir. Kısıtın $(a/\cos^2\theta_1, b/\cos^2\theta_2)$ gradyanı hiçbir zaman sıfır olmaz ve bir açı $\pm\pi/2$'ye yaklaşırken $T$ sonsuza ıraksar; bu yüzden bir en kısa süre vardır ve bu denklemleri sağlar.
:::

::: solution exr:lag-entropy
1. $\partial_i H = -\ln p_i - 1$ ve $\nabla g = (1, \dots, 1)$'dir. Yani tüm $i$ için $-\ln p_i - 1 = \lambda$ olur, tüm $p_i$ eşittir ve $p_i = 1/n$'dir. Orada $H = -n \cdot \tfrac1n \ln \tfrac1n = \ln n$'dir.
2. $t \ln t$ fonksiyonu $t \to 0^+$ iken 0'a yakınsar, bu yüzden genişletilmiş $H$, $p_i \ge 0$ ve $\sum p_i = 1$ olan noktaların kompakt $T_n$ kümesi üzerinde süreklidir ve orada bir en büyük değeri vardır. $n = 1$ için küme tek noktadır ve $H = 0 = \ln 1$'dir. $n \ge 2$ olsun. $p_j = 0$ olan bir noktada $H$, diğer $n - 1$ sayının entropisidir, bu yüzden tümevarımla $H \le \ln(n - 1) < \ln n$'dir. $H(1/n, \dots, 1/n) = \ln n$ olduğundan en büyük değer, tüm $p_i > 0$ olan bir noktada alınır ve orada madde 1 uygulanır. Yani en büyük değer $\ln n$'dir.
:::

::: solution exr:lag-multiplier-rate
1. $(1, 1) = 2\lambda (x, y)$ denklemleri $x = y$ verir, yani maksimumda $x = y = \sqrt{c/2}$, $M(c) = 2\sqrt{c/2} = \sqrt{2c}$ ve $\lambda = 1/(2x) = 1/\sqrt{2c}$'dir. Gerçekten de $M'(c) = 1/\sqrt{2c}$'dir.
2. $(y, x) = \lambda (1, 1)$ denklemleri $x = y = c/2$ verir, yani $M(c) = c^2/4$ ve $\lambda = c/2$'dir. Gerçekten de $M'(c) = c/2$'dir. Maksimum vardır, çünkü $xy$ fonksiyonu $x, y \ge 0$, $x + y = c$ kapalı doğru parçası üzerinde süreklidir ve uçlarında 0'dır.
:::

::: solution exr:lag-disc-practice
İçeride $\nabla f = (2x, 1 - 2y) = \mathbf{0}$ yalnızca $(0, \tfrac12)$ noktasında olur ve orada $f = \tfrac14$'tür. Hesse matrisi $\begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix}$'dir, yani bu bir eyer noktasıdır. Çember üzerinde $2x = 2\lambda x$ ve $1 - 2y = 2\lambda y$'dir.

- $x = 0$ ise $y = \pm 1$'dir. $(0, 1)$ noktasında $f = 0$ ve $\lambda = -\tfrac12$'dir. $(0, -1)$ noktasında $f = -2$ ve $\lambda = -\tfrac32$'dir.
- $\lambda = 1$ ise $1 - 2y = 2y$ olur, yani $y = \tfrac14$ ve $x = \pm\sqrt{15}/4$'tür ve $f = \tfrac{15}{16} - \tfrac{1}{16} + \tfrac14 = \tfrac98$'dir.

En büyük değer $(\pm\sqrt{15}/4, \tfrac14)$ noktalarında $\tfrac98$'dir ve orada $\lambda = 1 \ge 0$'dır. En küçük değer $(0, -1)$ noktasında $-2$'dir ve orada $\lambda = -\tfrac32 \le 0$'dır. $(0, 1)$ noktasında $\lambda < 0$'dır, bu yüzden yalnızca bir minimum adayı olabilir ve değeri 0 en küçük değer değildir.
:::

::: solution exr:lag-second-eigenvalue
1. Küme kapalı ve sınırlıdır, bu yüzden $\lambda_2$ vardır. $\mathbf{x} \cdot \mathbf{x}$ ve $\mathbf{x} \cdot \mathbf{v}_1$ fonksiyonlarının gradyanları $2\mathbf{x}$ ve $\mathbf{v}_1$'dir. Bunlar yalnızca $\mathbf{x}$, $\mathbf{v}_1$'in bir katıysa bağımlıdır ve bu, $\mathbf{v}_1$'e ortogonal bir birim vektör için imkânsızdır.
2. @thm:lagrange-several-constraints gereğince $2A\mathbf{u} = 2\mu \mathbf{u} + \nu \mathbf{v}_1$ olur. @prop:rayleigh-quotient-extremum gereğince $A\mathbf{v}_1 = \lambda_1 \mathbf{v}_1$'dir, bu yüzden $\mathbf{v}_1 \cdot A\mathbf{u} = A\mathbf{v}_1 \cdot \mathbf{u} = \lambda_1 \mathbf{v}_1 \cdot \mathbf{u} = 0$'dır. Denklemin $\mathbf{v}_1$ ile iç çarpımını alın: $0 = 0 + \nu$. Yani $A\mathbf{u} = \mu \mathbf{u}$ ve $\mu = \mathbf{u} \cdot A\mathbf{u} = \lambda_2$'dir.
3. $Q = 4x^2 + 2xy + 4y^2 + 2z^2$'dir. Küre üzerindeki en büyük değer, $\mathbf{v}_1 = (1, 1, 0)/\sqrt2$ noktasında $\lambda_1 = 5$'tir. $x + y = 0$ olan vektörlerde $\mathbf{x} = (t, -t, s)$ yazın, $2t^2 + s^2 = 1$ olur. O zaman $Q = 6t^2 + 2s^2 = 3(2t^2) + 2s^2 \le 3$ olur ve eşitlik $s = 0$ iken sağlanır. Yani $\lambda_2 = 3$'tür ve bu değer $\mathbf{u} = \pm(1, -1, 0)/\sqrt2$ noktasında alınır; gerçekten de $A\mathbf{u} = 3\mathbf{u}$'dur.
:::

::: solution exr:lag-degenerate
1. Eğri üzerinde $(x - 1)^3 = y^2 \ge 0$ olur, yani $x \ge 1$ ve $f \ge x^2 \ge 1$'dir. Eşitlik yalnızca eğri üzerinde olan $(1, 0)$ noktasında sağlanır.
2. Denklemler $2x = 3\lambda (x - 1)^2$ ve $2y = -2\lambda y$'dir. İkincisi $y = 0$ ya da $\lambda = -1$ verir. $y = 0$ ise eğri $x = 1$ verir ve birinci denklem $2 = 0$ olur. $\lambda = -1$ ise birinci denklem $3x^2 - 4x + 3 = 0$ olur ve $16 - 36 < 0$ olduğundan gerçek kökü yoktur.
3. $(1, 0)$ noktasında $\nabla g = \mathbf{0}$'dır, bu yüzden $\mu = 0$ ve $\lambda = 1$ uygundur. Genel olarak: $\nabla g(\mathbf{a}) = \mathbf{0}$ ise $\mu = 0$ ve $\lambda = 1$ alın. Değilse @thm:lagrange-one-constraint teoremi $\nabla f = \lambda \nabla g$ olan bir $\lambda$ verir ve $\mu = 1$ uygundur. Bu biçim Fritz John'a (1948) aittir ve Mathlib'in teoremi ifade ettiği biçimdir.
:::

::: solution exr:lag-lean
Önce `ν ≠ 0` olduğunu gösterin. `ν = 0` ise `μ ≠ 0` olur ve denklem `μ • g' = 0` biçimine gelir, yani `g' = 0` olur ve bu yanlıştır. Sonra `ν`'ye bölün: `ν • f' = -(μ • g')` denkleminden `f' = -(μ / ν) • g'` elde edilir. Bu ispat Mathlib ile denetlendi:

```lean
import Mathlib.Analysis.Calculus.LagrangeMultipliers

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
    {f g : E → ℝ} {a : E} {f' g' : StrongDual ℝ E}
    (hext : IsLocalExtrOn f {x | g x = g a} a)
    (hg : HasStrictFDerivAt g g' a) (hf : HasStrictFDerivAt f f' a) (hg0 : g' ≠ 0) :
    ∃ c : ℝ, f' = c • g' := by
  obtain ⟨μ, ν, hne, h⟩ := hext.exists_multipliers_of_hasStrictFDerivAt_1d hg hf
  have hν : ν ≠ 0 := by
    rintro rfl
    have hμ : μ ≠ 0 := by
      intro hμ
      exact hne (by simp [hμ])
    rw [zero_smul, add_zero] at h
    exact hg0 ((smul_eq_zero.mp h).resolve_left hμ)
  refine ⟨-(μ / ν), ?_⟩
  have h2 : ν • f' = -(μ • g') := eq_neg_of_add_eq_zero_right h
  calc f' = ν⁻¹ • (ν • f') := by rw [smul_smul, inv_mul_cancel₀ hν, one_smul]
    _ = -(μ / ν) • g' := by
      rw [h2, smul_neg, smul_smul, div_eq_inv_mul]
      exact (neg_smul _ _).symm
```

`c = -(μ / ν)` sayısı $\lambda$ çarpanıdır. $\mathbb{R}^n$ içinde `f'` doğrusal dönüşümü $\mathbf{v} \mapsto \nabla f(\mathbf{a}) \cdot \mathbf{v}$'dir, bu yüzden `f' = c • g'` ifadesi $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ demektir.
:::

::: solution exr:lag-second-order
1. $\varphi(t) = f(\boldsymbol{\gamma}(t))$ olsun. Zincir kuralını iki kez uygularsak $\varphi''(0) = \mathbf{v} \cdot H_f(\mathbf{a}) \mathbf{v} + \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}''(0)$ buluruz. Aynı biçimde $g(\boldsymbol{\gamma}(t)) = c$ eşitliğinden $0 = \mathbf{v} \cdot H_g(\mathbf{a}) \mathbf{v} + \nabla g(\mathbf{a}) \cdot \boldsymbol{\gamma}''(0)$ elde edilir. Birinciden ikincinin $\lambda$ katını çıkarın. $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ olduğundan $\boldsymbol{\gamma}''(0)$ içeren terimler sadeleşir ve $H_f - \lambda H_g = H_L$ olur.
2. $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{v} = \lambda \nabla g(\mathbf{a}) \cdot \mathbf{v} = 0$'dır, çünkü $\nabla g(\mathbf{a}) \cdot \mathbf{v}$, $g(\boldsymbol{\gamma}(t)) = c$ eşitliğinin sol tarafının türevidir. Yani $\varphi'(0) = 0$ ve $\varphi''(0) < 0$ olur ve N1'deki ikinci türev testi kesin bir yerel maksimum verir.
3. Burada $\lambda = \tfrac12$, $H_f = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, $H_g = 2I$'dır, bu yüzden $H_L = \begin{pmatrix} -1 & 1 \\ 1 & -1 \end{pmatrix}$'dir. Hız vektörü $\mathbf{v} = (-1, 1)$'dir ve $\mathbf{v} \cdot H_L \mathbf{v} = -4$'tür. Doğrudan hesaplarsak $f(\boldsymbol{\gamma}(t)) = 2\cos(\pi/4 + t)\sin(\pi/4 + t) = \sin(\pi/2 + 2t) = \cos 2t$ olur ve bunun 0'daki ikinci türevi $-4$'tür.
:::

::: solution exr:lag-isoperimetric-polygon
1. Açıların kümesi kompakttır, bu yüzden $A$'nın bir en büyük değeri vardır. Bir $\theta_j = 0$ ise başka bir $\theta_k$ pozitiftir; $\theta_k$'dan $\theta_j$'ye küçük bir $\varepsilon$ miktarı aktarmak $2A$'yı $\cos 0 - \cos\theta_k > 0$ hızıyla değiştirir, bu yüzden $A$ artar. Bir $\theta_j = \pi$ ise $n \ge 3$ olduğundan başka bir $\theta_k$, $\pi$'den küçüktür ve birinci durumla onu pozitif alabiliriz. $\theta_j$'den $\theta_k$'ya $\varepsilon$ aktarmak $2A$'yı $-\cos\pi + \cos\theta_k = 1 + \cos\theta_k > 0$ hızıyla değiştirir. Yani en büyük değer, bütün $\theta_i$ değerlerinin $(0, \pi)$ içinde olduğu bir noktada alınır; böyle noktalar bir açık küme oluşturur ve Lagrange teoremi tüm $i$ için $\tfrac12 \cos\theta_i = \lambda$ verir. Kosinüs $(0, \pi)$ üzerinde birebirdir, bu yüzden tüm $\theta_i$ değerleri $2\pi/n$'ye eşittir.
2. Merkez ve $i$. kenar, yüksekliği $r$ ve tabanı $2r\tan\alpha_i$ olan bir üçgen oluşturur, yani alanı $r^2 \tan\alpha_i$ ve kenarın uzunluğu $2r\tan\alpha_i$'dir. $i$ üzerinden toplayın. O zaman $p^2 = 4r^2 (\sum \tan\alpha_i)^2$ olur, yani $p^2 / (4 \sum \tan\alpha_i) = r^2 \sum \tan\alpha_i = A$'dır.
3. $F_0 = n \tan(\pi/n)$ olsun, bu eşit açılardaki değerdir. Kümenin $F \le F_0$ ve tüm $\alpha_i \ge 0$ olan noktaları kompakt bir küme oluşturur: $F \le F_0$ koşulu her $\alpha_i$'yi en çok $\arctan F_0 < \pi/2$ olacak biçimde sınırlar. Bu yüzden $F$ orada bir en küçük değer alır. Bir $\alpha_j = 0$ ise başka bir $\alpha_k$ pozitiftir ve $\alpha_k$'dan $\alpha_j$'ye $\varepsilon$ aktarmak $F$'yi $1 - 1/\cos^2\alpha_k < 0$ hızıyla değiştirir; yani en küçük değer, tüm $\alpha_i > 0$ olan bir noktada alınır. Lagrange teoremi tüm $i$ için $1/\cos^2\alpha_i = \lambda$ verir ve $1/\cos^2$, $(0, \pi/2)$ üzerinde birebir olduğundan tüm $\alpha_i = \pi/n$'dir ve $F \ge n\tan(\pi/n)$'dir. Madde 2 gereğince $A \le p^2/(4n\tan(\pi/n))$ olur ve eşitlik yalnızca tüm $\alpha_i$ eşit olduğunda, yani düzgün çokgende sağlanır.
4. $0 < x < \pi/2$ için $\tan x > x$'tir, çünkü $\tan x - x$ fonksiyonunun türevi $\tan^2 x > 0$'dır. $x = \pi/n$ ile bu, $n \tan(\pi/n) > \pi$ verir, yani $A < p^2/(4\pi)$ olur; bu da çevresi $p$ olan dairenin alanıdır. Ayrıca $x = \pi/n \to 0$ olmak üzere $n \tan(\pi/n) = \pi \cdot \tan x / x$ olur ve bu ifade $\pi$'ye yakınsar.
:::

::: hint exr:lag-second-eigenvalue
Madde 2 için, iki kısıtlı Lagrange teoremi $2A\mathbf{u} = 2\mu\mathbf{u} + \nu\mathbf{v}_1$ verir. $\nu = 0$ olduğunu göstermek için $\mathbf{v}_1$ ile iç çarpımını alın.
:::

::: hint exr:lag-degenerate
Madde 2 için: ikinci denklem $y = 0$ ya da $\lambda = -1$ olmasını gerektirir; ikisini de deneyin. Madde 3 için $\nabla g(\mathbf{a}) = \mathbf{0}$ ve $\nabla g(\mathbf{a}) \ne \mathbf{0}$ durumlarına ayırın.
:::

::: hint exr:lag-lean
`μ` ve `ν`'yü Mathlib teoreminden `obtain` ile alın. `ν ≠ 0` olduğunu `smul_eq_zero` kullanarak olmayana ergi yoluyla ispatlayın, sonra `c = -(μ / ν)` alın.
:::

::: hint exr:lag-second-order
Zincir kuralı $\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$ verir. Çarpım kuralıyla bir kez daha türev alın; $\nabla f(\boldsymbol{\gamma}(t))$'nin türevi $H_f(\boldsymbol{\gamma}(t)) \boldsymbol{\gamma}'(t)$'dir.
:::

::: hint exr:lag-isoperimetric-polygon
Madde 1 ve 3'te önce, bir açıdan ötekine küçük bir açı aktarıp değişim hızını hesaplayarak uç noktayı açılar kümesinin kenarından uzaklaştırın. İçeride Lagrange denklemleri, $\cos\theta_i$ ya da $1/\cos^2\alpha_i$ değerinin tüm $i$ için aynı olduğunu söyler.
:::
