---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/01-examples-classification/exercises.md
source_hash: "f6c32e1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pcl-six-equations {level=1}
Her denklemin mertebesini bulun ve doğrusal mı, yarı doğrusal mı, kuazi doğrusal mı, yoksa tümüyle doğrusal olmayan bir denklem mi olduğunu söyleyin. En küçük sınıfı alın.

1. $u_t + x u_x = u$
2. $u_{xx} + u_{yy} = \sin u$
3. $u_t + u_{xxx} = 0$
4. $(1 + u_y^2) u_{xx} - 2 u_x u_y u_{xy} + (1 + u_x^2) u_{yy} = 0$
5. $u_{xx} u_{yy} - u_{xy}^2 = 1$
6. $u_x^2 + u_y^2 = u$
:::

::: exercise exr:pcl-type-constant {level=1}
$u_{xx} + 4u_{xy} + u_{yy} = 0$ denkleminin tipini ve karakteristiklerini bulun. Sonra düzlemdeki $C^2$ sınıfından bütün çözümlerini yazın.
:::

::: exercise exr:pcl-mixed-derivative {level=1}
$u_{xy} = 0$ olan bütün $u \in C^2(\mathbb{R}^2)$ fonksiyonlarını bulun. Sonra, $C^2$ sınıfından ve $f(0) = g(0)$ olan $f$ ve $g$ için $u(x, 0) = f(x)$ ve $u(0, y) = g(y)$ olan çözümü bulun.
:::

::: exercise exr:pcl-heat-solution {level=1}
$u(x, t) = e^{-t} \sin x$'in $u_t = u_{xx}$ ısı denklemini çözdüğünü gösterin. Hangi gerçek $a$ ve $b$ için $e^{at} \cos bx$ onu çözer?
:::

::: exercise exr:pcl-parabolic-form {level=2}
1. $\eta = x$ ile, $u_{xx} - 2u_{xy} + u_{yy} = u_x$ denkleminin kanonik biçimini bulun.
2. Sonuçta $v = e^{\eta/2 - \xi/4} w$ koyun ve $w$'nin $w_\xi = w_{\eta\eta}$ ısı denklemini çözdüğünü gösterin.
:::

::: exercise exr:pcl-hyperbolic-form {level=2}
$x > 0$ için $u_{xx} - x^2 u_{yy} = 0$ denkleminin karakteristiklerini ve kanonik biçimini bulun. Düşük mertebeli terimlerin katsayılarını $\xi$ ve $\eta$'nın fonksiyonları olarak yazın.
:::

::: exercise exr:pcl-invariant {level=2}
1. @prop:pcl-invariant önermesinin $B^2 - AC = (\xi_x \eta_y - \xi_y \eta_x)^2 (b^2 - ac)$ formülünü matrissiz ispatlayın: sol tarafı açın ve $a^2$, $ab$, $ac$, $b^2$, $bc$ ve $c^2$'li terimleri toplayın.
2. @eq:pcl-second-order denkleminin bir noktada ancak ve ancak $Q(p, q) = 0$'ın $(0, 0)$'dan başka gerçek çözümü yoksa eliptik olduğunu gösterin. Bir değişken değiştirmenin eliptik bir denklemi eliptik bıraktığını buradan bir kez daha çıkarın.
:::

::: exercise exr:pcl-variable-conduction {level=2}
Bir çubukta Fourier yasasının $\lambda$ katsayısı yere bağlıdır: $\lambda = \lambda(x) > 0$, $C^1$ sınıfındandır ve $\kappa > 0$ sabittir.

1. $\kappa u_t = (\lambda u_x)_x$ denklemini denge yasasından türetin. Tipi nedir?
2. $[0, 1]$ üzerinde $t$'ye bağlı olmayan ve $u(0) = 0$, $u(1) = 1$ olan çözümü bulun. Onu $\lambda(x) = 1 + x$ için hesaplayın.
:::

::: exercise exr:pcl-backward-heat {level=2}
$T > 0$ olsun. $x \in \mathbb{R}$ ve $0 < t < T$ için, sondaki $u(x, T) = g(x)$ sıcaklığı verilmiş olarak $u_t = u_{xx}$'i ele alın.

1. $g_n(x) = \frac1n \sin nx$ için bir $u_n$ çözümü ve $T = 1$, $n = 10$ için $u_n(\cdot, 0)$'ın büyüklüğünü bulun.
2. Problemin, verilerin ve çözümün supremum normları için iyi konulmuş olmadığını ispatlayın.
3. Bütün türevleri $0$'a düzgün yakınsayan ve aynı sonucu veren $g_n$ verileri bulun.
:::

::: exercise exr:pcl-cauchy-data {level=3}
@prop:pcl-cauchy-data önermesini, $\varphi \in C^2$ ve $\nabla \varphi \ne 0$ olan eğri bir $S = \{ \varphi = 0 \}$ yüzeyi için ispatlayın.

1. 1\. madde için $z = u - w$ ve $H$, $z$'nin $P$'deki ikinci türevlerinin matrisi olsun. $P$'de $S$'ye teğet olan her $\tau$ vektörü için $H\tau = 0$ olduğunu ve bir $\mu$ sayısı için $H = \mu \nu \nu^{\mathsf T}$ olduğunu gösterin.
2. 2\. madde için $z = \varphi^2$'yi kullanın.
:::

::: exercise exr:pcl-light-cone {level=3}
$\mathbb{R}^n \times \mathbb{R}$'de $u_{tt} = c^2 \Delta u$ dalga denklemini ele alın.

1. $c = 1$ olsun. Bir yüzeyin ancak ve ancak her noktasında teğet düzlemi $t$ ekseniyle $45$ derecelik bir açı yapıyorsa karakteristik olduğunu gösterin. Genel $c$ için açı nedir?
2. Bir $t = \psi(x)$ yüzeyinin ancak ve ancak $|\nabla \psi| = \frac1c$ ise karakteristik olduğunu gösterin. $x \ne 0$ için, yalnızca $|x|$'e bağlı olan $\psi$ çözümlerini bulun.
:::

::: exercise exr:pcl-shift-series {level=3}
$u_0$, $\mathbb{C}$'de $|x| < R$ için holomorf ve sınırlı olsun ve $u_t = u_x$, $u(0, x) = u_0(x)$ problemini ele alın.

1. @eq:pcl-exponential-series serisini yazın, toplamını ve yakınsamak zorunda olduğu $t$ değerlerini bulun.
2. $u_0(x) = \frac{1}{1 - x}$ için, $|x| < 1$ olmak üzere, serinin $x$'te yakınsadığı bütün $t \in \mathbb{C}$'leri bulun.
3. @thm:pcl-kovalevskaya teoreminin $T$ sayısıyla karşılaştırın. $e$ çarpanı ispatın hangi adımında kaybedilir ve bu denklem için bu kayıptan nasıl kaçınılabilir?
:::

::: exercise exr:pcl-heat-diverges {level=3}
@prop:pcl-heat-diverges önermesini her gerçek $x$'te ispatlayın.

1. $\frac{1}{1 + x^2} = \operatorname{Im} \frac{1}{x - i}$ olduğunu gösterin ve $x + i = \rho e^{i\theta}$, $0 < \theta < \pi$ ile şunu çıkarın:
$$ u_0^{(2k)}(x) = (2k)! \, \rho^{-2k - 1} \sin \big( (2k + 1) \theta \big) . $$
2. $k \to \infty$ iken $\sin((2k + 1)\theta)$'nın $0$'a yakınsamadığını gösterin.
3. Her $t \ne 0$ için @eq:pcl-heat-series serisinin terimlerinin sınırsız olduğu sonucuna varın.
:::

::: exercise exr:pcl-ultrahyperbolic {level=3}
$\mathbb{R}^4$'te $u_{x_1 x_1} + u_{x_2 x_2} - u_{y_1 y_1} - u_{y_2 y_2} = 0$ denklemini ele alın.

1. @def:pcl-types-n tanımının hangi durumu geçerlidir? Karakteristik bir düzlem ve karakteristik olmayan bir düzlem bulun.
2. $y_2 = 0$ düzlemi üzerindeki $u$ ve $u_{y_2}$ verileriyle Cauchy probleminin, @prop:pcl-hadamard önermesindeki anlamda iyi konulmuş olmadığını gösterin.
3. Bu bölümün hangi sonuçları denkleme uygulanır ve bölüm, denklem hakkında hangi soruyu açık bırakır?
:::

::: exercise exr:pcl-majorants {level=4 source=kovalevskaya1875}
Kovalevskaya teoremini majorant serilerle ispatladı. Kuvvet serileri için, bütün $j$ ve $k$'ler için $|c_{jk}| \le C_{jk}$ ise $\sum c_{jk} t^j x^k \ll \sum C_{jk} t^j x^k$ yazın. $a$, $b$, $u_0$, $|x| < \rho_0$ için holomorf olmak üzere $u_t = a(x) u_x + b(x) u$, $u(0, x) = u_0(x)$ problemini ele alın ve $0 < \rho < \rho_0$ olsun.

1. $a, b, u_0 \ll \frac{M}{1 - x/\rho}$ olan bir $M$ bulunduğunu gösterin.
2. Problemi çözen tek bir $u = \sum c_{jk} t^j x^k$ formal kuvvet serisi bulunduğunu ve her $c_{jk}$'nin, $a$, $b$ ve $u_0$'ın katsayılarının, katsayıları negatif olmayan bir polinomu olduğunu gösterin. $V$, $V_t = \frac{M}{1 - x/\rho} (V_x + V)$, $V(0, x) = \frac{M}{1 - x/\rho}$ problemini çözüyorsa $u \ll V$ olduğunu çıkarın.
3. $V = e^{-x} W$ ve $s = x - \frac{x^2}{2\rho} + Mt$ koyun. $V$'yi $x$ ve $s$'nin açık bir fonksiyonu olarak bulun ve $(0, 0)$ yakınında holomorf olduğunu gösterin. $u$'nun serisinin $(0, 0)$ yakınında yakınsadığı sonucuna varın.
:::

::: exercise exr:pcl-hadamard-lectures {level=4 source=hadamard1923}
Hadamard'ın derslerine göre @eq:pcl-hadamard-problem probleminin çoğu veri için çözümü yoktur. $D^+ = \{ (x, y) : x^2 + y^2 < r^2, \ y > 0 \}$ ve $I = (-r, r)$ olsun. $u$, $D^+$'da harmonik olsun. Mertebesi en çok $2$ olan türevlerinin $D^+ \cup I$'ya sürekli olarak genişlediğini ve $I$ üzerinde $u(x, 0) = 0$ ve $u_y(x, 0) = g(x)$ olduğunu varsayın.

1. $h = u_y + i u_x$'in $D^+$'da $z = x + iy$'nin holomorf bir fonksiyonu olduğunu gösterin.
2. $g$'nin $I$ üzerinde gerçek analitik olduğunu göstermek için yansıma ilkesini (@thm:harm-schwarz-reflection) kullanın.
3. $g(x) = |x|^3$ için, doğrunun hiçbir yanında çözüm olmadığı sonucuna varın. Bu, $g$'ye yakın polinomlar için çözümlerin varlığıyla neden çelişmez?
:::

::: exercise exr:pcl-mach {level=2 compute=true}
Mach sayısı $M \ge 0$ olan bir gazın az bozulmuş durağan akışının, $(1 - M^2) u_{xx} + u_{yy} = 0$'ı sağlayan bir potansiyeli vardır. $M = 0, 0.2, \dots, 2$ ızgarasında tipi bulmak için @alg:pcl-type algoritmasını kullanın. Denklemin hiperbolik olduğu yerde, karakteristiklerin $\pm m$ eğimlerini ve $x$ ekseniyle yaptıkları açıyı bulun. $M \to 1$ (yukarıdan) iken ve $M \to \infty$ iken açıya ne olur?
:::

::: exercise exr:pcl-lean-heat {level=2 lean=true}
Mathlib ile Lean'de, $u(x, t) = e^{-t} \sin x$'in $u_t = u_{xx}$'i sağladığını ispatlayın. $u_t$, $u_x$ ve $(u_x)_x$'i `HasDerivAt` ile ifade edin.
:::

## Konuşalım

- Isı denklemi $t = 0$'da bir fonksiyon, dalga denklemi ise iki fonksiyon gerektirir. Karakteristik yüzeyler bunu nasıl açıklar? $u_{ttt} = \Delta u$ denklemi için hangi verileri istersiniz?
- Tıptan ya da jeolojiden, iyi konulmuş olmayan ama yine de çözülmesi gereken bir problem bulun. İnsanlar hangi ek bilgiyi kullanır?
- Üç tipi, yalnızca konik kesitleri ve ikinci türevi bilen birine öğretin. @fig:pcl-conics içindeki resmi kullanın.
- Proje: @eq:pcl-hadamard-problem problemini, $g = 0$ ve bir noktada $10^{-16}$'lık bir hatayla, bir ızgarada $y$ yönünde adım adım çözün. $y = 1$'deki en büyük değeri $h$ adımına göre çizin ve Kısım 1.8 ile karşılaştırın.
