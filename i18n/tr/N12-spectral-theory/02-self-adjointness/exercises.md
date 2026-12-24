---
title: "Alıştırmalar"
source: content/N12-spectral-theory/02-self-adjointness/exercises.md
source_hash: "f1bb60d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sadj-multiplication-adjoint {level=1}
$(X, \mu)$ $\sigma$-sonlu bir ölçü uzayı ve $g$, $X$ üzerinde hemen her yerde sonlu olan ölçülebilir bir fonksiyon olsun. $M_g^* = M_{\bar g}$ olduğunu gösterin. $M_g^* \subset M_{\bar g}$ kapsaması için tanımı, $X_n = \{ |g| \le n \}$ olmak üzere, $\chi_{X_n} h$ fonksiyonlarıyla test edin.
:::

::: exercise exr:sadj-derivative-adjoint {level=1}
$H^1(0, 1)$ üzerinde $D = \frac{d}{dx}$ olsun. $D^*$'ın, $H^1_0(0, 1) = \{ u \in H^1(0, 1) : u(0) = u(1) = 0 \}$ üzerindeki $-\frac{d}{dx}$ olduğunu gösterin. @thm:sadj-closable teoreminden @exr:ubd-closure-cc alıştırmasının sonucunu çıkarın: @ex:ubd-cc-not-closed gereğince kapalı olmayan, $C_c^\infty(0, 1)$ üzerindeki $-i \frac{d}{dx}$'in kapanışı, $H^1_0(0, 1)$ üzerindeki $-i \frac{d}{dx}$'tir.
:::

::: exercise exr:sadj-real-spectrum {level=1}
$L^2(0, 1)$ üzerinde $A = M_x$ olsun. $A$'nın sınırlı ve öz-eşlenik olduğunu, $\sigma(A) = [0, 1]$ olduğunu ve $A$'nın özdeğeri olmadığını gösterin. $A - \frac{1}{2}$'nin görüntüsünde olmayan bir $f \in L^2(0, 1)$ fonksiyonu bulun.
:::

::: exercise exr:sadj-half-line-indices {level=1}
1. $C_c^\infty(0, \infty)$ ve $C_c^\infty(-\infty, 0)$ üzerindeki $-i \frac{d}{dx}$'in eksiklik indekslerini bulun ve iki operatörün hiçbirinin öz-eşlenik genişlemesi olmadığını gösterin.
2. $C_c^\infty(0, \infty)$ üzerindeki $-\frac{d^2}{dx^2}$'nin indekslerinin $(1, 1)$ olduğunu gösterin.
:::

::: exercise exr:sadj-adjoint-graph {level=2}
@prop:sadj-adjoint-graph önermesini ispatlayın. Önce $J(x, y) = (-y, x)$'in $\mathcal{H} \oplus \mathcal{H}$ üzerinde $J^2 = -1$ olan üniter bir operatör olduğunu ve her $M$ alt uzayı için $(J M)^\perp = J (M^\perp)$ olduğunu gösterin.
:::

::: exercise exr:sadj-maximal {level=2}
@prop:sadj-maximal önermesini ispatlayın. Buradan, farklı iki öz-eşlenik operatörün hiçbir zaman birbirinin genişlemesi olmadığını ve $C_c^\infty(0, 1)$ üzerindeki $-i \frac{d}{dx}$'in kapanışının, yani $H^1_0(0, 1)$ üzerindeki $-i \frac{d}{dx}$'in, öz-eşlenik olmadığını çıkarın.
:::

::: exercise exr:sadj-neumann-domain {level=2}
$A$, $C_c^\infty(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$'nin kapanışı ve $\omega = \frac{1 - i}{\sqrt 2}$ olsun, dolayısıyla $\omega^2 = -i$'dir. $c_+ = \cosh \omega(x - \frac{1}{2})$, $s_+ = \sinh \omega(x - \frac{1}{2})$ olsun ve $c_-$, $s_-$, $\omega$'nın yerinde $\bar\omega$ ile aynı fonksiyonlar olsun.

1. $c_\pm, s_\pm$'nin $K_\pm$'nin ortogonal bir tabanı olduğunu ve $\lVert c_+ \rVert = \lVert c_- \rVert$ ve $\lVert s_+ \rVert = \lVert s_- \rVert$ olduğunu gösterin.
2. @thm:sadj-extensions teoreminin, $A_U$'nun $u'(0) = u'(1) = 0$ Neumann genişlemesi olduğu üniter $U : K_+ \to K_-$ dönüşümünü bulun.
:::

::: exercise exr:sadj-bounded-perturbation {level=2}
$A$ öz-eşlenik ve $B$, $D(B) = \mathcal{H}$ ile sınırlı ve öz-eşlenik olsun. $D(A)$ üzerinde $A + B$'nin öz-eşlenik olduğunu ve $\sigma(A + B) \subset \mathbb{R}$ olduğunu gösterin. $H^2(\mathbb{R})$ üzerindeki $-\frac{d^2}{dx^2} + q$, sınırlı, gerçek ve sürekli her $q$ için öz-eşlenik midir?
:::

::: exercise exr:sadj-bounded-below {level=2}
@prop:sadj-bounded-below önermesini ispatlayın. $\lambda < -C$ olsun ve $u$, $u(0) = u'(0) = 1$ ile $\tau u = \lambda u$'yu çözsün. $[0, \infty)$ üzerinde $u \ge 1$ olduğunu gösterin ve @thm:sadj-weyl-alternative ile sonuca varın.
:::

::: exercise exr:sadj-inverse-square {level=3}
@prop:sadj-inverse-square önermesini ispatlayın. $c > -\frac{1}{4}$, $c = -\frac{1}{4}$ (burada çözümler $x^{1/2}$ ve $x^{1/2} \log x$'tir) ve $c < -\frac{1}{4}$ (burada üsler karmaşıktır) durumlarını ayrı ayrı ele alın.
:::

::: exercise exr:sadj-point-interaction {level=3}
$C_c^\infty(\mathbb{R} \setminus \{0\})$ üzerinde $A = -\frac{d^2}{dx^2}$ olsun.

1. $A^*$'ın, $(-\infty, 0)$ ve $(0, \infty)$'a kısıtlamaları $H^2$'de olan $u \in L^2(\mathbb{R})$ fonksiyonları üzerindeki $-\frac{d^2}{dx^2}$ olduğunu ve $A$'nın indekslerinin $(2, 2)$ olduğunu gösterin.
2. Gerçek $\alpha$ için $B_\alpha$, $u(0+) = u(0-)$ ve $u'(0+) - u'(0-) = \alpha u(0)$ olan $u$'lar üzerindeki $A^*$ olsun. $B_\alpha$'nın $A$'nın öz-eşlenik bir genişlemesi olduğunu gösterin.
3. $\alpha < 0$ için $B_\alpha$'nın tek bir özdeğeri olduğunu, bunun, özfonksiyonu $e^{\alpha |x| / 2}$ olan $-\frac{\alpha^2}{4}$ olduğunu gösterin.
:::

::: exercise exr:sadj-two-intervals {level=3}
$I = (0, 1) \cup (2, 3)$ olsun ve $L^2(I)$'de $C_c^\infty(I)$ üzerinde $A = -i \frac{d}{dx}$ olsun. $A^*$'ın tanım kümesindeki $u$ için $b_{\mathrm{in}}(u) = (u(0), u(2))$ ve $b_{\mathrm{out}}(u) = (u(1), u(3))$ olsun.

1. $A$'nın indekslerinin $(2, 2)$ olduğunu gösterin.
2. $A$'nın öz-eşlenik genişlemelerinin, $A^*$'ın $\{ u : b_{\mathrm{out}}(u) = U b_{\mathrm{in}}(u) \}$ kümesine kısıtlamaları olduğunu, her üniter $2 \times 2$ $U$ matrisi için bir tane bulunduğunu gösterin.
3. Hangi $U$'lar, $(0, 1)$ üzerindeki ve $(2, 3)$ üzerindeki genişlemelerin toplamı olan genişlemeler verir? Hangileri uzunluğu $2$ olan tek bir halkayı betimler?
:::

::: exercise exr:sadj-astara {level=3}
$A$ kapalı ve yoğun tanımlı olsun ve $A^* A$'nın tanım kümesi $\{ x \in D(A) : A x \in D(A^*) \}$ olsun.

1. Her $h \in \mathcal{H}$'nin, $x \in D(A^* A)$ olmak üzere $h = x + A^* A x$ diye yazılabileceğini göstermek için @prop:sadj-adjoint-graph önermesini kullanın.
2. $D(A^* A)$'nın yoğun olduğunu ve $A^* A$'nın, $\langle x, A^* A x \rangle \ge 0$ olan simetrik bir operatör olduğunu gösterin.
3. $A^* A$'nın öz-eşlenik olduğu sonucuna varın.
:::

::: exercise exr:sadj-punctured-laplacian {level=3}
$C_c^\infty(\mathbb{R}^3 \setminus \{0\})$ üzerinde $A = -\Delta$ ve $\omega = \frac{1 - i}{\sqrt 2}$ olsun. $u(x) = \frac{e^{-\omega |x|}}{|x|}$'in $L^2(\mathbb{R}^3)$'te ve $\ker(A^* - i)$'de olduğunu gösterin. Buradan, $C_c^\infty(\mathbb{R}^3)$ üzerindeki $-\Delta$ esasen öz-eşlenik olduğu hâlde (@prop:sadj-laplacian) $A$'nın esasen öz-eşlenik olmadığını çıkarın. $r = |x| > 0$ için $\Delta \frac{f(r)}{r} = \frac{f''(r)}{r}$ olduğunu kullanın.
:::

::: exercise exr:sadj-weyl-1910 {level=4 source=weyl1910b}
Weyl alternatifi @lem:sadj-weyl-circles içindeki çemberlerle ispatladı ve limit nokta durumunun $m_\infty$ noktasını inceledi. $P_b = \int_0^b |\varphi|^2$ ile, @sec:sadj-weyl kısmının gösterimini koruyun.

1. $c_b$ ve $r_b$, $D_b$'nin merkezi ve yarıçapı olmak üzere $\operatorname{Im}(\overline{\psi_m(b)} \psi_m'(b)) = -y P_b \big( |m - c_b|^2 - r_b^2 \big)$ olduğunu gösterin.
2. $m_\infty \in D_\infty$ olsun. $\psi = \psi_{m_\infty}$ için $0 \le \operatorname{Im}(\overline{\psi(b)} \psi'(b)) \le \frac{1}{4 y P_b}$ olduğunu gösterin.
3. Limit nokta durumunda $\operatorname{Im} m_\infty = y \int_0^\infty |\psi_{m_\infty}|^2$ olduğunu ve $\psi_{m_\infty}$'un, bir çarpan farkıyla, $\tau u = z u$'nun $L^2(0, \infty)$'daki biricik çözümü olduğunu gösterin.
4. Madde 3'ü $q = 0$, $z = i$ ve $\alpha = 0$ için kontrol edin.
:::

::: exercise exr:sadj-von-neumann-1930 {level=4 source=vonneumann1930}
Von Neumann yalnızca öz-eşlenik olanları değil, bütün kapalı simetrik genişlemeleri betimledi. $A$ kapalı ve simetrik olsun.

1. $A$'nın kapalı simetrik $B$ genişlemelerinin, $D(B) = \{ x + u + W u : x \in D(A), \ u \in D_W \}$ ile, kapalı bir $D_W \subset K_+$ alt uzayından $K_-$'nin içine giden $W$ izometrilerine karşılık geldiğini gösterin.
2. Ancak ve ancak $n_+ = 0$ ya da $n_- = 0$ ise $A$'nın simetrik bir öz genişlemesinin olmadığını gösterin.
3. $C_c^\infty(0, \infty)$ üzerindeki $-i \frac{d}{dx}$'in kapanışının simetrik bir öz genişlemesi olmadığını ve bu kapanışın öz-eşlenik olmadığını gösterin.
:::

::: exercise exr:sadj-robin-compute {level=2 compute=true}
$(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$'nin $u'(0) = h u(0)$, $u'(1) = -h u(1)$ Robin genişlemelerinin ilk üç özdeğerini $h = -10, -9.5, \dots, 10$ olan $41$ değer için hesaplamak üzere `examples/N12/extensions` içindeki `RobinEigenvalues` fonksiyonunu kullanın.

1. Özdeğerlerin $h$ ile arttığını kontrol edin ve $\lambda_2$'nin $0$'ı nerede geçtiğini bulun.
2. $h = 10^2, 10^3, 10^4$ için $\lambda_k(h)$'yi $(k\pi)^2$ Dirichlet değerleriyle karşılaştırın ve $h \big( 1 - \lambda_k(h) / (k\pi)^2 \big)$'nin $4$'e yakınsadığını sayısal olarak gösterin.
3. $h = -10, -20, -40$ için $\lambda_1$ ve $\lambda_2$'yi $-h^2$ ile, $\lambda_3$'ü $\pi^2$ ile karşılaştırın.
:::

::: exercise exr:sadj-lean {level=2 lean=true}
Mathlib'de tanım kümesi olan bir operatör, `E →ₗ.[ℂ] E` diye yazılan bir `LinearPMap`'tir ve `IsSelfAdjoint A`, `A† = A` demektir; burada `A†`, `A`'nın eşleniğidir. Karmaşık bir Hilbert uzayı üzerinde öz-eşlenik bir `A`'nın kapalı olduğunu Lean'de ifade edin ve bunu `IsSelfAdjoint.isClosed` ile ispatlayın. Bu, bölümün hangi ifadesidir?
:::

## Konuşalım

- Bir fizikçi “$p = -i \frac{d}{dx}$ momentum operatörü” yazıyor. Bunun $L^2(0, 1)$ üzerinde neden henüz bir operatör tanımlamadığını ve $\theta$ seçiminin bir halka üzerindeki bir parçacık için ne anlama geldiğini bir sınıf arkadaşınıza açıklayın.
- Simetrik ve öz-eşlenik, matrisler için ve sınırlı operatörler için aynı şeydir. Matrisler için spektral teoremin hangi adımının $(0, 1)$ üzerindeki $A_c$ için geçersiz olacağını tartışın.
- Limit çember durumunda klasik bir parçacık sonsuza sonlu zamanda ulaşır. Kuantum mekaniğinin o zaman sonsuzda neden bir sınır koşuluna ihtiyaç duyduğunu ve bunun fiziksel olarak ne anlama gelebileceğini tartışın.
- Proje: $1$ ile $3$ arasındaki birkaç $\gamma$ için $q(x) = -x^\gamma$'nın Weyl çemberlerini hesaplayın ve limit nokta durumunun nerede bittiğini tahmin edin.
