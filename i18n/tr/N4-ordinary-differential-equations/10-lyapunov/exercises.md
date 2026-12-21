---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/10-lyapunov/exercises.md
source_hash: "23ba5cf1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lyap-scalar {level=1}
Her denklem için $V = x^2$ olmak üzere $\dot V$ değerini hesaplayın. $0$ civarında, $V$'nin kesin Lyapunov fonksiyonu olduğu bir aralık bulun ve @thm:lyap-asymptotic ile @prop:lyap-sublevel sonuçlarının ne verdiğini söyleyin.

1. $x' = -x^3$.
2. $x' = -x + x^3$.
3. $x' = -\sin x$.
:::

::: exercise exr:lyap-vdot {level=1}
Her alan boyunca $V = x_1^2 + x_2^2$ için $\dot V$ değerini hesaplayın ve Kısım 10.2 ve 10.3'teki teoremlerin orijin hakkında ne söylediğine karar verin.

1. $x_1' = -x_1 + x_2$, $x_2' = -x_1 - x_2$.
2. $x_1' = x_2$, $x_2' = -x_1$.
3. $x_1' = -x_1^3 + x_2$, $x_2' = -x_1 - x_2^3$.
:::

::: exercise exr:lyap-equation-practice {level=1}
$A = \begin{pmatrix} -1 & 1 \\ 0 & -2 \end{pmatrix}$ olsun.

1. Elemanları karşılaştırarak simetrik bir $P$ için $A^{\mathsf T} P + PA = -I$ denklemini çözün.
2. $P$'nin pozitif tanımlı olduğunu kontrol edin.
3. $\mathbf{x}' = A\mathbf{x}$ boyunca $V = \mathbf{x}^{\mathsf T} P \mathbf{x}$ için $\dot V$ değerini hesaplayın ve $-\lVert \mathbf{x} \rVert^2$ değerine eşit olduğunu kontrol edin.
:::

::: exercise exr:lyap-gradient-check {level=1}
$\mathbb{R}^2$ üzerinde $C^1$ sınıfından bir $(f_1, f_2)$ alanı, ancak ve ancak $\partial f_1 / \partial x_2 = \partial f_2 / \partial x_1$ olduğunda bir gradyan alanıdır.

1. $x_1' = -2 x_1 - x_2$, $x_2' = -x_1 - 2 x_2$ sisteminin bir gradyan sistemi olduğunu gösterin ve $V$ fonksiyonunu bulun.
2. $x_1' = -x_1 + x_2$, $x_2' = -x_1 - x_2$ sisteminin bir gradyan sistemi olmadığını gösterin.
3. $x_1' = x_1$, $x_2' = -x_2$ eyeri için bir $H$ Hamiltoniyeni bulun. @prop:lyap-hamiltonian neden orijini kararlı yapmaz?
:::

::: exercise exr:lyap-cubic-friction {level=2}
@ex:lyap-center-cubic içindeki $x_1' = x_2$, $x_2' = -x_1 - x_2^3$ sistemini $V = x_1^2 + x_2^2$ ve $\dot V = -2 x_2^4$ ile ele alın.

1. $\mathbf{0}$'ın asimptotik kararlı olduğunu göstermek için @cor:lyap-lasalle-asymptotic sonucunu kullanın.
2. Her çözümün $\mathbf{0}$'a yakınsadığını göstermek için @thm:lyap-lasalle teoremini $V \le c$ daireleriyle birlikte kullanın.
3. Aynısını $V = \frac12 x_1^4 + x_2^2$ ile $x_1' = x_2$, $x_2' = -x_1^3 - x_2$ için yapın.
:::

::: exercise exr:lyap-basin-open {level=2}
$\mathbf{p}$ asimptotik kararlı olsun ve $B_\eta$'dan başlayan her çözüm $\mathbf{p}$'ye yakınsasın.

1. $\boldsymbol{\xi} \in \mathcal{A}(\mathbf{p})$ olsun. Bir $T \ge 0$ için $\varphi_T(\boldsymbol{\xi}) \in B_\eta$ olduğunu gösterin ve $\boldsymbol{\xi}$ civarındaki bir yuvarın $\mathcal{A}(\mathbf{p})$ içinde kaldığını göstermek için @prop:dep-flow-continuous sonucunu kullanın.
2. $\mathcal{A}(\mathbf{p})$'nin yol bağlantılı olduğunu gösterin.
3. $x' = x - x^3$ ve $\mathbf{p} = 1$ için $\mathcal{A}(\mathbf{p})$'nin $\mathbb{R}$'nin tamamı olmadığını gösterin ve onu bulun.
:::

::: exercise exr:lyap-exponential {level=2}
@cor:lyap-linearization içindeki durumda, $0 < \mu \le \nu$ sayıları $P$'nin en küçük ve en büyük özdeğeri olsun; böylece $\mu \lVert \mathbf{y} \rVert^2 \le V \le \nu \lVert \mathbf{y} \rVert^2$ olur.

1. $\{ V \le c \} \subseteq B_\rho$ olacak şekilde bir $c > 0$ seçin. $\{ V \le c \}$ içinde başlayan bir çözümün orada kaldığını gösterin.
2. $V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) e^{-t / (2\nu)}$ olduğunu göstermek için $\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2$ eşitsizliğini kullanın.
3. $\lVert \mathbf{x}(t) - \mathbf{p} \rVert \le \sqrt{\nu / \mu} \, \lVert \boldsymbol{\xi} - \mathbf{p} \rVert \, e^{-t / (4\nu)}$ sonucunu çıkarın.
4. @ex:lyap-pendulum-quadratic içindeki sarkaç için $1/(4\nu)$ hızını hesaplayın ve özdeğerlerin gerçek kısmıyla karşılaştırın.
:::

::: exercise exr:lyap-pendulum-level {level=2}
@ex:lyap-pendulum-quadratic hesabının bir kısmını ispatlayın. $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{g}(\mathbf{x})$ ve $\mathbf{g}(\mathbf{x}) = (0, x_1 - \sin x_1)$ yazın.

1. $\dot V = -\lVert \mathbf{x} \rVert^2 + (x_1 + 4 x_2)(x_1 - \sin x_1)$ olduğunu gösterin.
2. $\dot V \le -\lVert \mathbf{x} \rVert^2 \big( 1 - \frac56 \lVert \mathbf{x} \rVert^2 \big)$ olduğunu göstermek için $|x_1 - \sin x_1| \le |x_1|^3 / 6$ eşitsizliğini kullanın.
3. $P$'nin küçük özdeğeri yaklaşık $1.6096$'dır. $c < 1.93$ olan her $V \le c$ elipsinin $\mathbf{0}$'ın çekim havzasında kaldığını gösterin.
:::

::: exercise exr:lyap-circle-outside {level=2}
@ex:lyap-lasalle-circle örneğini, $r^2 = \xi_1^2 + \xi_2^2 \ge 2$ olan bir $\boldsymbol{\xi}$ noktası için tamamlayın.

1. $r^2$'nin çözüm boyunca artmadığını ve en az $1$ kaldığını gösterin.
2. $c = V(\boldsymbol{\xi})$ olsun. $\Omega = \{ V \le c \}$ kümesinin kapalı bir daire olduğunu gösterin ve bunun için $E$ ile $M$'yi bulun.
3. Çözümün birim çembere yakınsadığı sonucuna varın.
:::

::: exercise exr:lyap-source {level=2}
$\mathbf{p}$ bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$ matrisinin her özdeğerinin gerçek kısmı pozitif olsun.

1. $A^{\mathsf T} P + PA = I$ olacak şekilde pozitif tanımlı bir $P$ bulmak için @thm:lyap-equation teoremini $-A$'ya uygulayın.
2. @cor:lyap-linearization ispatındaki gibi, $V = (\mathbf{x} - \mathbf{p})^{\mathsf T} P (\mathbf{x} - \mathbf{p})$ fonksiyonunun $\mathbf{p}$ civarındaki bir yuvarda $\dot V \ge \frac12 \lVert \mathbf{x} - \mathbf{p} \rVert^2$ sağladığını gösterin.
3. @thm:lyap-chetaev ile $\mathbf{p}$'nin kararsız olduğu sonucuna varın.
4. Bunu $x_1' = x_2$, $x_2' = -x_1 + (1 - x_1^2) x_2$ van der Pol denkleminin orijinine uygulayın.
:::

::: exercise exr:lyap-compute {level=2 compute=true}
Ters çevrilmiş van der Pol sistemi $x_1' = -x_2$, $x_2' = x_1 + (x_1^2 - 1) x_2$ sistemidir. Go paketi `lyapunov`'u ya da kendi programlarınızı kullanın.

1. $\mathbf{0}$ noktasındaki doğrusallaştırmanın Lyapunov denklemini $Q = I$ ile çözün.
2. $0 < c' < c$ için $V = c'$ elipsleri üzerinde $\dot V < 0$ olacak şekilde en büyük $c$ düzeyini bulun ve $V \le c$ elipsinin alanını hesaplayın.
3. @alg:lyap-basin ile $\mathbf{0}$'ın çekim havzasını, $[-3, 3]^2$ içinde $121 \times 121$ noktalık bir ızgarada tahmin edin ve alanını tahmin edin.
4. Izgaranın çekilen noktalarını çizin. Havzanın kenarı nasıl görünüyor?
:::

::: exercise exr:lyap-lean {level=2 lean=true}
$x, y \colon \mathbb{R} \to \mathbb{R}$, her `t` için `HasDerivAt x (-x t) t` ve `HasDerivAt y (-y t) t` olarak verilen $x' = -x$, $y' = -y$ denklemlerini çözsün. $V(t) = x(t)^2 + y(t)^2$ fonksiyonunun türevinin $-2 V(t)$ olduğunu ve $V$'nin antiton olduğunu Lean'de ispatlayın.
:::

::: lean exr:lyap-lean
:::

::: exercise exr:lyap-basin-exact {level=3}
@ex:lyap-basin içindeki @eq:lyap-basin-system sistemini, $x_1' = -x_1 + x_1^2 x_2$, $x_2' = -x_2$ sistemini ele alın.

1. $\xi_1 \ne 0$ olsun. $x_1 \ne 0$ olduğu sürece $u = 1/x_1$ fonksiyonunun $u' = u - \xi_2 e^{-t}$ denklemini çözdüğünü ve $C = 1/\xi_1 - \frac12 \xi_2$ olmak üzere $u(t) = C e^t + \frac12 \xi_2 e^{-t}$ olduğunu gösterin.
2. $\xi_1 \xi_2 < 2$ olduğunda $x_1(t) \to 0$ olduğunu gösterin.
3. $\xi_1 \xi_2 > 2$ olsun. $x_1$'in $\frac12 \ln \frac{\xi_1 \xi_2}{\xi_1 \xi_2 - 2}$ anında patladığını gösterin.
4. $\xi_1 \xi_2 = 2$ olsun. Çözümü bulun ve $x_1 x_2 = 2$ hiperbolünün iki yörüngeden oluştuğunu gösterin.
5. $\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$ sonucuna varın ve @ex:lyap-basin içindeki $\Omega_{c^*}$ bölgesinin bunun içinde kaldığını kontrol edin.
:::

::: exercise exr:lyap-sylvester {level=3}
$n \times n$ matrisler üzerinde $L(P) = A^{\mathsf T} P + PA$ olsun.

1. $A = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ için simetrik bir $P$'nin $L(P)$ değerini hesaplayın. $L(P) = 0$ eşitliğinin ancak ve ancak $P$, $I$'nın bir katı ise sağlandığını ve $L(P) = -I$ denkleminin çözümü olmadığını gösterin.
2. $A^{\mathsf T} \mathbf{u} = \lambda \mathbf{u}$ ve $A^{\mathsf T} \mathbf{w} = \mu \mathbf{w}$ olsun; burada $\mathbf{u}, \mathbf{w} \ne \mathbf{0}$ karmaşık vektörlerdir. $L(\mathbf{u} \mathbf{w}^{\mathsf T}) = (\lambda + \mu) \mathbf{u} \mathbf{w}^{\mathsf T}$ olduğunu gösterin.
3. $A$'nın toplamı $0$ olan iki özdeğeri olduğunda, örneğin $\pm i\omega$ ya da $\pm 1$ için, $L$'nin tersinir olmadığı sonucunu çıkarın.
4. $A$ köşegenleştirilebilir olsun. $L$'nin özdeğerlerinin $A$'nın özdeğerlerinin $\lambda_i + \lambda_j$ toplamları olduğunu ve böyle bir toplam $0$ olmadığında $L$'nin tersinir olduğunu gösterin.
:::

::: exercise exr:lyap-cubic-blowup {level=3}
@ex:lyap-cubic-unstable içindeki $x_1' = -x_2 + x_1^3$, $x_2' = x_1 + x_2^3$ sistemini $V = x_1^2 + x_2^2$ ve $V(\boldsymbol{\xi}) = v_0 > 0$ ile ele alın.

1. $V^2 \le 2(x_1^4 + x_2^4) \le 2V^2$ olduğunu gösterin; böylece çözümler boyunca $V^2 \le \dot V \le 2 V^2$ olur.
2. $\frac{d}{dt} \frac{1}{V} \le -1$ olduğunu gösterin ve çözümün $t \ge 1/v_0$ için var olamayacağı sonucunu çıkarın.
3. Aynı biçimde çözümün $0 \le t < 1/(2 v_0)$ için var olduğunu gösterin.
4. @thm:exu-blowup ile $\lVert \mathbf{x}(t) \rVert \to \infty$ olduğu anın $1/(2 v_0)$ ile $1/v_0$ arasında olduğu sonucuna varın.
:::

::: exercise exr:lyap-krasovskii {level=3}
$\mathbf{f}$, $\mathbb{R}^n$ üzerinde $C^1$ sınıfından olsun, $\mathbf{f}(\mathbf{0}) = \mathbf{0}$ olsun ve her $\mathbf{x}$ için $D\mathbf{f}(\mathbf{x}) + D\mathbf{f}(\mathbf{x})^{\mathsf T} + I$ matrisi negatif yarı tanımlı olsun.

1. $\mathbf{x}^{\mathsf T} \mathbf{f}(\mathbf{x}) = \int_0^1 \mathbf{x}^{\mathsf T} D\mathbf{f}(s\mathbf{x}) \mathbf{x} \, ds \le -\frac12 \lVert \mathbf{x} \rVert^2$ olduğunu gösterin ve $\lVert \mathbf{f}(\mathbf{x}) \rVert \ge \frac12 \lVert \mathbf{x} \rVert$ sonucunu çıkarın.
2. $V = \lVert \mathbf{f} \rVert^2$ olsun. $\dot V = \mathbf{f}^{\mathsf T} \big( D\mathbf{f} + D\mathbf{f}^{\mathsf T} \big) \mathbf{f} \le -V$ olduğunu gösterin.
3. $\mathbf{0}$'ın global olarak asimptotik kararlı olduğunu göstermek için @prop:lyap-sublevel sonucunu kullanın.
4. Koşulu $x_1' = -2 x_1 + x_2 - x_1^3$, $x_2' = x_1 - 2 x_2 - x_2^3$ için kontrol edin.
:::

::: exercise exr:lyap-lyapunov-paper {level=4 source=lyapunov1992}
Lyapunov'un tezi [@lyapunov1992] iki yöntem içerir. İkinci yöntem, bir hareketten sapmalar olan $x_1, \dots, x_n$ değişkenlerinin $V$ fonksiyonlarını kullanır.

1. Onun kararlı hareket tanımını bulun ve @def:lyap-stable ile karşılaştırın. $\mathbf{p}$'nin rolünü ne oynuyor ve onun “bozulmuş hareketi” nedir?
2. Türevi ters işaretli olan ya da sıfır olan bir $V$ fonksiyonuyla kararlılık teoremini ve asimptotik kararlılık teoremini bulun. Varsayımlarını @thm:lyap-stability ve @thm:lyap-asymptotic ile karşılaştırın.
3. Kararsızlık üzerine ilk teoremini bulun ve @thm:lyap-chetaev teoreminin en basit durumuyla karşılaştırın.
4. Sabit katsayılı doğrusal sistemler ve kuadratik bir $V$ formu üzerine sonucunu bulun. Bunu @thm:lyap-equation ile karşılaştırın.
:::

::: exercise exr:lyap-lasalle-paper {level=4 source=lasalle1960}
LaSalle [@lasalle1960], boyunca $V$'nin artmadığı sınırlı bir çözümün, $\dot V = 0$ olan kümedeki en büyük değişmez kümeye yakınsadığını ispatlar.

1. Bu teoremi bulun ve varsayımlarını @thm:lyap-lasalle içindeki gösterimle yazın.
2. $\boldsymbol{\xi}$ noktasından geçen çözüm, $t \ge 0$ için $\dot V \le 0$ olan kompakt bir $K \subseteq U$ kümesinde kalsın. $\{ \varphi_t(\boldsymbol{\xi}) : t \ge 0 \}$ kümesinin kapanışı $\Omega$'nın kompakt ve pozitif değişmez olduğunu gösterin ve LaSalle'in sonucunu @thm:lyap-lasalle ile çıkarın.
3. Onun bir çekim bölgesini tahmin etmek için teoremi nasıl kullandığını açıklayın ve @prop:lyap-sublevel ile karşılaştırın.
4. $E = \frac12 x_2^2 + \frac12 x_1^2 - \frac14 x_1^4$ olmak üzere $x_1' = x_2$, $x_2' = -x_1 + x_1^3 - x_2$ sistemini ele alın. $|x_1| < 1$ ve $E < \frac14$ olan her çözümün $\mathbf{0}$'a yakınsadığını gösterin.
:::
