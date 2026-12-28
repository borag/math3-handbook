---
title: "Alıştırmalar"
source: content/N7-functional-analysis/02-hilbert-spaces/exercises.md
source_hash: "95eb9376"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hilb-dist-x2 {level=1}
$L^2[0, 1]$ içinde:

1. $x^2$'nin sabitler üzerine izdüşümünü ve $x^2$'nin sabitlere uzaklığını bulun.
2. @sec:hilb-projection kısmındaki normal denklemlerle $x^2$'nin $a + b x$ doğruları üzerine izdüşümünü ve $x^2$'nin doğrulara uzaklığını bulun.
:::

::: exercise exr:hilb-exp-line {level=1}
$L^2[0, 1]$ içinde $e^x$'in $a + b x$ doğruları üzerine $p$ izdüşümünü ve $\lVert e^x - p \rVert$ değerini bulun. $0$'daki Taylor polinomunun $\lVert e^x - (1 + x) \rVert$ hatasıyla karşılaştırın.
:::

::: exercise exr:hilb-riesz-x {level=1}
1. $L^2[0, 1]$ üzerinde $\ell(f) = \int_0^1 f(x) \, x \, dx$ olsun. $\ell$'nin @thm:hilb-riesz-frechet anlamındaki $g$ vektörünü ve $\lVert \ell \rVert$ değerini bulun.
2. $H_0^1$ üzerinde $\ell(v) = \int_0^1 x v(x) \, dx$ olsun. $\ell$'nin $u$ vektörünü ve $\lVert \ell \rVert$ değerini bulun. @sec:hilb-riesz kısmındaki çekirdekle, $f(t) = t$ için $u = K f$ olduğunu kontrol edin.
:::

::: exercise exr:hilb-legendre-p3 {level=1}
@alg:hilb-gram-schmidt algoritmasının bir adımını daha $v_0 = 1$, $v_1 = x$ ve $v_2 = x^2 - \frac13$ ile yürütün ve $v_3$ ile $\lVert v_3 \rVert^2$ değerini bulun. Sonra $P_3 = v_3 / v_3(1)$ polinomunu bulun.
:::

::: exercise exr:hilb-dense-perp {level=2}
1. $p(0) = 0$ olan $p$ polinomlarının $L^2[0, 1]$ içinde yoğun olduğunu gösterin. @prop:hilb-perp-perp önermesini ve $[0, 1]$ aralığına taşınmış @prop:hilb-legendre önermesini kullanın.
2. Bunların sup normlu $C[0, 1]$ içinde yoğun olmadığını gösterin.
:::

::: exercise exr:hilb-basel-four {level=2}
@thm:hilb-trig-complete teoremindeki iç çarpımla, $[-\pi, \pi]$ üzerinde $x^2$'nin Fourier katsayılarını bulun. Parseval özdeşliğiyle $\sum_{n \ge 1} 1/n^4 = \pi^4/90$ olduğunu gösterin.
:::

::: exercise exr:hilb-even-odd {level=2}
$L^2[-1, 1]$ içinde $E$ çift fonksiyonlar ve $O$ tek fonksiyonlar olsun.

1. $E$'nin kapalı olduğunu ve $E^\perp = O$ olduğunu gösterin.
2. $P_E f(x) = \frac12 \big( f(x) + f(-x) \big)$ olduğunu gösterin.
3. $e^x$'in $E$'ye uzaklığını bulun.
:::

::: exercise exr:hilb-weak-minus {level=2}
$-u'' = f$, $u(0) = u(1) = 0$ probleminin $u \in H_0^1$ zayıf çözümü, her $v \in H_0^1$ için $\langle u, v \rangle = \int_0^1 f v$ olan $u$'dur.

1. $f = 1$ olsun. $u$ zayıf çözümünü ve $u(\frac12)$ değerini bulun.
2. $f = \mathbf{1}_{[0, 1/2]}$ olsun. $u$ zayıf çözümünü ve $u(\frac12)$ değerini bulun. $u$'nun $\frac12$ noktasında ikinci türevi var mıdır?
:::

::: exercise exr:hilb-projection-char {level=2}
1. $Q$, bir $H$ Hilbert uzayı üzerinde $Q^2 = Q$ ve her $x, y$ için $\langle Q x, y \rangle = \langle x, Q y \rangle$ koşullarını sağlayan sınırlı bir doğrusal dönüşüm olsun. $Q$'nun $M$ görüntü kümesinin kapalı olduğunu ve $Q = P_M$ olduğunu gösterin.
2. $\mathbb{R}^2$ üzerinde $Q(a, b) = (a + b, 0)$ olsun. $Q^2 = Q$ olduğunu gösterin, $Q$'nun normunu bulun ve $Q$'nun bir ortogonal izdüşüm olmadığını gösterin.
:::

::: exercise exr:hilb-perp-perp {level=2}
@prop:hilb-perp-perp önermesini ispatlayın. @thm:hilb-decomposition teoremini $M$'nin $N$ kapanışına uygulayın ve önce $N^\perp = M^\perp$ olduğunu gösterin.
:::

::: exercise exr:hilb-galerkin-two {level=2}
$-u'' + u = 1$, $u(0) = u(1) = 0$ problemini $n = 2$ ile @alg:hilb-galerkin kullanarak elle çözün. Düğümlerdeki değerleri $u(\frac13) \approx 0.100836$ ile karşılaştırın.
:::

::: exercise exr:hilb-cosine {level=3}
1. $1$ ile $n \ge 1$ için $\sqrt2 \cos n \pi x$ fonksiyonlarının $L^2[0, 1]$ uzayının bir tam ortonormal sistemini oluşturduğunu gösterin. $f$'yi $[-1, 1]$ üzerinde çift bir fonksiyona genişletin ve @thm:hilb-trig-complete teoremini kullanın.
2. Aynı biçimde, $n \ge 1$ için $\sqrt2 \sin n \pi x$ fonksiyonlarının $L^2[0, 1]$ uzayının bir tam ortonormal sistemini oluşturduğunu gösterin.
:::

::: exercise exr:hilb-separable-converse {level=3}
1. Ayrılabilir bir Hilbert uzayındaki her ortonormal ailenin sayılabilir olduğunu gösterin.
2. $n \ge 1$ için $s_n(x) = \sqrt2 \sin(n \pi x) / (n \pi)$ fonksiyonlarının $H_0^1$ uzayının bir tam ortonormal sistemini oluşturduğunu gösterin. @exr:hilb-cosine alıştırmasını kullanın.
:::

::: exercise exr:hilb-lax-milgram-second {level=3}
1. @exr:hilb-separable-converse alıştırmasını kullanarak $u \in H_0^1$ için $\int_0^1 u^2 \le \pi^{-2} \lVert u \rVert^2$ olduğunu ve $u = \sin \pi x$ için eşitliğin sağlandığını gösterin.
2. $c < \pi^2$ olsun. $a_c(u, v) = \int_0^1 (u' v' - c u v)$ formunun $H_0^1$ üzerinde bir koersif çift doğrusal form olduğunu ve her $f \in L^2[0, 1]$ için $-u'' - c u = f$, $u(0) = u(1) = 0$ probleminin tek bir zayıf çözümü olduğunu gösterin.
:::

::: exercise exr:hilb-lax-milgram-proof {level=3}
@thm:hilb-lax-milgram teoremini eksiksiz ispatlayın. $A$'nın $\lVert A u \rVert \le C \lVert u \rVert$ koşulunu sağlayan doğrusal bir dönüşüm olduğunu gösterin ve $\lVert z - \rho A z \rVert^2$ ifadesini açın.
:::

::: exercise exr:hilb-separable {level=3}
@thm:hilb-separable teoremini ispatlayın.
:::

::: exercise exr:hilb-trig-complete {level=3}
@thm:hilb-trig-complete teoremini, metindeki taslağı izleyerek eksiksiz ispatlayın.
:::

::: exercise exr:hilb-haar-complete {level=3}
@prop:hilb-haar-complete önermesini ispatlayın. Önce $P_{V_n} f$'nin, $f$'nin ortalama değerlerini aldığını, sonra $V_n$'lerin birleşiminin yoğun olduğunu gösterin.
:::

::: exercise exr:hilb-haar-step {level=3}
$0 < a < 1$ ve $L^2[0, 1]$ içinde $f = \mathbf{1}_{[0, a)}$ olsun.

1. $P_{V_n}$, @prop:hilb-haar-complete önermesindeki gibi olmak üzere $\lVert f - P_{V_n} f \rVert^2 \le 2^{-n}/4$ olduğunu gösterin.
2. $f$'nin sıfırdan farklı Haar katsayılarının sayısının ancak ve ancak $a$ bir $m/2^n$ dyadik sayısı ise sonlu olduğunu gösterin. $a = \frac13$ için $j$ düzeyindeki katsayıları bulun.
:::

::: exercise exr:hilb-hilbert-forms {level=4 source=hilbert1906}
Hilbert [@hilbert1906] sonsuz çoklukta değişkenli çift doğrusal formları inceledi. $(b_{jk})_{j, k \ge 1}$ gerçek sayılar ve $M \ge 0$ olsun ve şu koşul sağlansın:
$$ \Big| \sum_{j, k \le n} b_{jk} x_j y_k \Big| \le M \lVert x \rVert \lVert y \rVert \qquad \text{şunların her biri için: } n \text{ ve } x, y \in \ell^2 . $$

1. Her $(b_{jk})_{k \ge 1}$ satırının $\ell^2$ içinde olduğunu ve normunun en çok $M$ olduğunu gösterin.
2. Her $x, y \in \ell^2$ için $B(x, y) = \lim_n \sum_{j, k \le n} b_{jk} x_j y_k$ limitinin var olduğunu ve $|B(x, y)| \le M \lVert x \rVert \lVert y \rVert$ olduğunu gösterin.
3. $\ell^2$ üzerinde $B(x, y) = \langle A x, y \rangle$ olan tek bir sınırlı doğrusal $A$ dönüşümü olduğunu ve $(A x)_k = \sum_j b_{jk} x_j$ olduğunu gösterin.
:::

::: exercise exr:hilb-gram-determinants {level=4 source=schmidt1908}
Gram [@gram1883], fonksiyonlar için en küçük kareler yöntemini determinantlarla yazdı. Schmidt [@schmidt1908] aynı uzaklıkları, sonsuz çoklukta vektörün germesinin kapalı olmak zorunda olmadığı $\ell^2$'nin geometrisi için kullandı. $\Gamma(u_1, \dots, u_n)$, bir iç çarpım uzayındaki $u_1, \dots, u_n$ vektörlerinin Gram matrisinin determinantı olsun.

1. Doğrusal bağımsız $u_1, \dots, u_n$ için $\operatorname{dist}(x, \operatorname{span}\{u_1, \dots, u_n\})^2 = \Gamma(u_1, \dots, u_n, x) / \Gamma(u_1, \dots, u_n)$ olduğunu gösterin.
2. Bölme yapılmayan Gram-Schmidt yönteminin $v_n$ vektörleri için $\lVert v_n \rVert^2 = \Gamma(u_1, \dots, u_n) / \Gamma(u_1, \dots, u_{n-1})$ olduğunu çıkarın.
3. Madde 2'yi $L^2[-1, 1]$ içinde $1, x, x^2$ için kontrol edin.
4. $u_1, u_2, \dots$, bir $H$ Hilbert uzayında doğrusal bağımsız olsun ve $M$ onların germesinin kapanışı olsun. $x \in H$ için $p_n$, $x$'in $\operatorname{span}\{u_1, \dots, u_n\}$ üzerine izdüşümü ve $d_n = \lVert x - p_n \rVert$ olsun. $m > n$ için $\lVert p_m - p_n \rVert^2 = d_n^2 - d_m^2$ olduğunu gösterin. Buradan $p_n \to P_M x$ olduğunu ve $d_n^2 = \Gamma(u_1, \dots, u_n, x) / \Gamma(u_1, \dots, u_n)$ değerinin azalarak $\operatorname{dist}(x, M)^2$'ye yakınsadığını çıkarın.
:::

::: exercise exr:hilb-legendre-errors {level=2 compute=true}
@alg:hilb-best ve @alg:hilb-gram-schmidt algoritmalarının paketini ya da kesin hesap yapan kendi kodunuzu kullanın.

1. $L^2[-1, 1]$ içinde $1, x, \dots, x^{10}$ üzerinde Gram-Schmidt yöntemini kesin kesirlerle çalıştırın ve $n \le 10$ için $P_n = v_n / v_n(1)$ Legendre polinomlarını bulun. $256 P_{10}$'un katsayılarının tam sayı olduğunu ve $P_{10}$'un $x^8$'e ortogonal olduğunu kontrol edin.
2. $|x|$'in $P_n$ üzerindeki $a_n$ katsayılarını ve $n = 0, 2, \dots, 20$ için $\lVert |x| - p_n \rVert^2$ hatalarını kesin kesirler olarak bulun. $n = 10$ için hatayı @alg:hilb-best algoritmasının testiyle karşılaştırarak kontrol edin. Hatalar ne kadar hızlı azalır?
:::

::: exercise exr:hilb-lean {level=1 lean=true}
Lean'de Mathlib ile `E` gerçek bir iç çarpım uzayı olsun. `x y : E` için `‖x + y‖ ^ 2 + ‖x - y‖ ^ 2 = 2 * (‖x‖ ^ 2 + ‖y‖ ^ 2)` paralelkenar yasasını ispatlayın.
:::

::: lean exr:hilb-lean
:::
