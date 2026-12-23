---
title: Alıştırmalar
source: content/N2-multivariable-calculus/09-lagrange/exercises.md
source_hash: "ed19f425"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lag-practice {level=1}
@sec:lag-theorem kısmındaki yöntemi kullanarak en büyük ve en küçük değeri ve bu değerlerin alındığı noktaları bulun.

1. $x^2 + y^2 = 3$ çemberi üzerinde $f(x, y) = x^2 y$.
2. $x^2 + y^2 + z^2 = 9$ küresi üzerinde $f(x, y, z) = x - 2y + 2z$.
3. $x^4 + y^4 = 1$ eğrisi üzerinde $f(x, y) = x^2 + y^2$. @ex:lag-quartic ile karşılaştırın.
:::

::: exercise exr:lag-ellipse-distance {level=1}
$x^2 + xy + y^2 = 3$ eğrisi bir elipstir. Orijine en yakın ve orijinden en uzak noktalarını ve bu iki uzaklığı bulun.
:::

::: exercise exr:lag-can {level=1}
Kapalı bir konserve kutusu, yarıçapı $r$ ve yüksekliği $h$ olan, üstü ve altı bulunan bir silindirdir. Hacmi sabit bir $V$ sayısıdır. Yüzey alanının $h = 2r$ olduğunda, yani yükseklik çapa eşit olduğunda en küçük olduğunu gösterin. Önce en küçük alanın var olduğunu gösterin.
:::

::: exercise exr:lag-two-constraints-practice {level=1}
$x + y + z = 1$ düzleminin $y^2 + z^2 = 4$ silindiriyle kesiştiği eğri üzerinde $f(x, y, z) = x + 2y$ fonksiyonunun uç değerlerini bulun.
:::

::: exercise exr:lag-weighted-am-gm {level=2}
$w_1, \dots, w_n$, $w_1 + \dots + w_n = 1$ koşulunu sağlayan pozitif sayılar olsun. Bütün pozitif $x_1, \dots, x_n$ için şunu ispatlayın:
$$ x_1^{w_1} x_2^{w_2} \cdots x_n^{w_n} \le w_1 x_1 + w_2 x_2 + \dots + w_n x_n , $$
ve eşitlik yalnızca bütün $x_i$ eşit olduğunda sağlanır. @prop:lag-am-gm önermesinin ispatını izleyin. $w_i = 1/n$ durumu bu önermedir.
:::

::: exercise exr:lag-plane-distance {level=2}
$\mathbb{R}^n$ içinde $\mathbf{a} \ne \mathbf{0}$ olsun, $b$ bir sayı olsun ve $\mathbf{p}$ bir nokta olsun. Bir çarpan kullanarak $\mathbf{a} \cdot \mathbf{x} = b$ hiperdüzleminin $\mathbf{p}$'ye en yakın noktasını bulun ve uzaklığın $|\mathbf{a} \cdot \mathbf{p} - b| / \lVert \mathbf{a} \rVert$ olduğunu gösterin. @prop:rn-distance-hyperplane ile karşılaştırın.
:::

::: exercise exr:lag-snell {level=2}
Işık, $y = 0$ doğrusunun üstündeki $A = (0, a)$ noktasından altındaki $B = (d, -b)$ noktasına gidiyor; burada $a, b, d > 0$'dır. Işığın hızı doğrunun üstünde $v_1$, altında $v_2$'dir ve ışık en kısa süren yolu izler; bu yol her iki yanda düzdür. $\theta_1$ ve $\theta_2$, iki doğrusal parçanın düşeyle yaptığı açılar olsun.

1. $T$ süresini $\theta_1$ ve $\theta_2$'nin fonksiyonu olarak yazın ve yolun $B$'de bitmesi koşulunu $\theta_1$ ile $\theta_2$ üzerinde bir kısıt olarak yazın.
2. Bir çarpan kullanarak, süre en kısayken $\sin\theta_1 / v_1 = \sin\theta_2 / v_2$ olduğunu gösterin. Bu, Snell'in kırılma yasasıdır.
:::

::: exercise exr:lag-entropy {level=2}
$p_1 + \dots + p_n = 1$ koşulunu sağlayan $p_1, \dots, p_n > 0$ için entropi $H(\mathbf{p}) = -\sum_{i} p_i \ln p_i$ ile verilir.

1. $g = p_1 + \dots + p_n$ için $\nabla H = \lambda \nabla g$ olduğu tek noktanın $p_1 = \dots = p_n = 1/n$ olduğunu gösterin ve orada $H$'yi bulun.
2. $0 \ln 0 = 0$ alarak $H$'yi bütün $p_i \ge 0$ olan kapalı kümeye genişletin ve orada sürekli olduğunu gösterin. En büyük değerinin $\ln n$ olduğunu $n$ üzerinden tümevarımla ispatlayın. Tümevarım adımı için, en büyük değerin bir $p_i$'nin 0 olduğu bir noktada alınmadığını gösterin.
:::

::: exercise exr:lag-multiplier-rate {level=2}
Her problem için $c > 0$'ın fonksiyonu olarak en büyük değer $M(c)$'yi bulun, maksimum noktasındaki $\lambda(c)$ çarpanını bulun ve @prop:lag-multiplier-rate önermesini, yani $M'(c) = \lambda(c)$ eşitliğini kontrol edin.

1. $x^2 + y^2 = c$ çemberi üzerinde $f(x, y) = x + y$.
2. $x + y = c$ doğrusu üzerinde $f(x, y) = xy$; burada $x, y > 0$.
:::

::: exercise exr:lag-disc-practice {level=2}
Kapalı birim disk üzerinde $f(x, y) = x^2 - y^2 + y$ fonksiyonunun en büyük ve en küçük değerini bulun. Denklemleri sağlayan her kenar noktasındaki çarpanı verin ve işaretleri @prop:lag-boundary-sign önermesiyle kontrol edin. İçerideki kritik nokta ne tür bir noktadır?
:::

::: exercise exr:lag-second-eigenvalue {level=3}
$A$ gerçek simetrik bir $n \times n$ matris olsun ve $Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$ olsun. @prop:rayleigh-quotient-extremum önermesindeki gibi, $\mathbf{v}_1$, $Q$'nun birim küre üzerindeki en büyük değeri olan $\lambda_1$'i aldığı bir birim vektör olsun.

1. $Q$'nun $\{\lVert \mathbf{x} \rVert = 1, \ \mathbf{x} \cdot \mathbf{v}_1 = 0\}$ kümesi üzerinde bir $\lambda_2$ en büyük değerini aldığını ve iki kısıtın gradyanlarının orada bağımsız olduğunu gösterin.
2. $\mathbf{u}$, $\lambda_2$'nin alındığı bir nokta olsun. $A\mathbf{u} = \lambda_2 \mathbf{u}$ olduğunu gösterin. $\mathbf{v}_1 \cdot A\mathbf{u} = A\mathbf{v}_1 \cdot \mathbf{u}$ eşitliğini kullanın.
3. Şu matris için $\lambda_1$, $\mathbf{v}_1$, $\lambda_2$ ve $\mathbf{u}$'yu bulun:
$$ A = \begin{pmatrix} 4 & 1 & 0 \\ 1 & 4 & 0 \\ 0 & 0 & 2 \end{pmatrix} . $$
:::

::: exercise exr:lag-degenerate {level=3}
$f(x, y) = x^2 + y^2$ ve $g(x, y) = (x - 1)^3 - y^2$ olsun.

1. $f$'nin $g = 0$ eğrisi üzerindeki en küçük değerinin, $(1, 0)$ noktasında alınan 1 olduğunu gösterin.
2. $\nabla f = \lambda \nabla g$, $g = 0$ sisteminin hiçbir çözümü olmadığını gösterin.
3. $(1, 0)$ noktasında, ikisi birden 0 olmayan $\mu$ ve $\lambda$ sayılarının $\mu \nabla f = \lambda \nabla g$ eşitliğini sağladığını gösterin. $\mathbb{R}^n$'nin bir açık kümesinde $C^1$ olan $f$ ve $g$ fonksiyonları için, bu daha zayıf kuralın, $\nabla g$ orada sıfır olsun ya da olmasın, $f$'nin $\{g = c\}$ üzerindeki her yerel ekstremumunda geçerli olduğunu ispatlayın.
:::

::: exercise exr:lag-lean {level=3 lean=true}
Mathlib, Lagrange kuralını @exr:lag-degenerate alıştırmasındaki zayıf biçimde ifade eder. Tek bir kısıt için bu `IsLocalExtrOn.exists_multipliers_of_hasStrictFDerivAt_1d` teoremidir. `f` fonksiyonunun `a` noktasında `{x | g x = g a}` kümesi üzerinde yerel bir ekstremumu olsun ve `f` ile `g` fonksiyonlarının `a` noktasında `f'` ve `g'` türevleri bulunsun. O zaman ikisi birden 0 olmayan `μ` ve `ν` sayıları vardır ve `μ • g' + ν • f' = 0` olur. Burada `f'` ve `g'` gradyan değil, `E` uzayından `ℝ`'ye giden doğrusal dönüşümlerdir; `HasStrictFDerivAt` ise her $C^1$ fonksiyonun sahip olduğu güçlü bir türevlenebilirlik biçimidir. @thm:lagrange-one-constraint teoremindeki biçimi Lean'de ispatlayın: ayrıca `g' ≠ 0` ise bir `c` gerçek sayısı için `f' = c • g'` olur.
:::

::: lean exr:lag-lean
:::

::: exercise exr:lag-second-order {level=3}
$f$ ve $g$, $\mathbb{R}^n$'nin bir açık kümesinde $C^2$ sınıfından olsun, $\mathbf{a}$, $g(\mathbf{a}) = c$ ve $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ olan bir nokta olsun ve $L = f - \lambda (g - c)$ olsun.

1. $\boldsymbol{\gamma}$, değerleri $\{g = c\}$ içinde olan, $\boldsymbol{\gamma}(0) = \mathbf{a}$ ve $\boldsymbol{\gamma}'(0) = \mathbf{v}$ koşullarını sağlayan $C^2$ sınıfından bir eğri olsun. Şunu gösterin:
$$ \frac{d^2}{dt^2} f(\boldsymbol{\gamma}(t)) \Big|_{t=0} = \mathbf{v} \cdot H_L(\mathbf{a}) \, \mathbf{v} , $$
burada $H_L$, $\lambda$ sabit tutulup $L$ bir $\mathbf{x}$ fonksiyonu olarak düşünüldüğünde $L$'nin Hesse matrisidir (@def:hessian). $g(\boldsymbol{\gamma}(t)) = c$ eşitliğinin de iki kez türevini alın.
2. $\mathbf{v} \cdot H_L(\mathbf{a}) \mathbf{v} < 0$ ise $f(\boldsymbol{\gamma}(t))$ fonksiyonunun $t = 0$'da kesin bir yerel maksimumu olduğu sonucuna varın.
3. Madde 1'i $f = xy$ ve $g = x^2 + y^2 = 2$ için $(1, 1)$ noktasında, $\boldsymbol{\gamma}(t) = \big(\sqrt2 \cos(\pi/4 + t), \sqrt2 \sin(\pi/4 + t)\big)$ ile kontrol edin.
:::

::: exercise exr:lag-isoperimetric-polygon {level=4 source=heath1921}
MÖ ikinci yüzyılda yaşamış Yunan geometrici Zenodoros, $n$ kenarlı ve çevresi verilmiş çokgenler arasında en büyük alana sahip olanın düzgün çokgen olduğunu ispatladı. Eseri kayıptır ama İskenderiyeli Theon ve Pappus içeriğini korudu. Bu alıştırma iki durumu çarpanlarla ispatlar. $n \ge 3$ olsun.

1. Birim çembere içten çizilmiş ve merkezi içeren bir çokgenin $\theta_1 + \dots + \theta_n = 2\pi$ koşulunu sağlayan, $[0, \pi]$ aralığında $\theta_1, \dots, \theta_n$ merkez açıları vardır ve alanı $A = \tfrac12 \sum_i \sin\theta_i$ ile verilir. $A$'nın bu açı kümesinde bir en büyük değeri olduğunu, bu değerin bir $\theta_i$'nin 0 ya da $\pi$ olduğu bir noktada alınmadığını ve orada bütün $\theta_i$'nin eşit olduğunu gösterin. Demek ki düzgün $n$-gen en büyük alana sahiptir ve bu alan $\tfrac{n}{2} \sin(2\pi/n)$'dir.
2. Yarıçapı $r$ olan bir iç teğet çemberi bulunan bir çokgenin alanı $A = r^2 \sum_i \tan\alpha_i$, çevresi $p = 2r \sum_i \tan\alpha_i$'dir. Burada $\alpha_i$, $i$. kenarı merkezden gören açının yarısıdır; dolayısıyla $0 < \alpha_i < \pi/2$ ve $\alpha_1 + \dots + \alpha_n = \pi$'dir. $A = p^2 / (4 \sum_i \tan\alpha_i)$ olduğunu gösterin.
3. $F(\boldsymbol{\alpha}) = \sum_i \tan\alpha_i$ fonksiyonunun bu küme üzerinde, bütün $\alpha_i > 0$ olan bir noktada alınan bir en küçük değeri olduğunu ve bu durumda bütün $\alpha_i$'nin eşit olduğunu gösterin. $A \le p^2 / (4n \tan(\pi/n))$ olduğu ve eşitliğin yalnızca düzgün $n$-gen için geçerli olduğu sonucuna varın.
4. $n \tan(\pi/n) > \pi$ olduğunu gösterin; böylece bu tür her çokgenin alanı, aynı çevreye sahip dairenin alanından küçüktür. Ayrıca $n \to \infty$ iken bu sınırın o dairenin $p^2/(4\pi)$ alanına yakınsadığını gösterin.
:::
