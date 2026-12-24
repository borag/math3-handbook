---
title: "Alıştırmalar"
source: content/N12-spectral-theory/01-unbounded-operators/exercises.md
source_hash: "77486551"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ubd-one-over-x {level=1}
$(0, 1)$ üzerinde $g(x) = 1/x$ olsun ve $M_g$, $L^2(0, 1)$'de etki etsin. $x^s \in D(M_g)$ olmasının ancak ve ancak $s > \frac12$ ise geçerli olduğunu, bir $(0, \delta)$ aralığı üzerinde sıfır olan her $f \in L^2(0, 1)$'in $D(M_g)$'de olduğunu ve $1 \notin D(M_g)$ olduğunu gösterin. $D(M_g)$ kapalı bir alt uzay mıdır?
:::

::: exercise exr:ubd-c1-not-closed {level=1}
$B u = u'$, $D(B) = C^1[0, 1]$ üzerinde, $L^2(0, 1)$'de bir operatör olsun. $u_n(x) = \sqrt{(x - \frac12)^2 + \frac1{n^2}}$ olsun. $L^2(0, 1)$'de $u_n \to |x - \frac12|$ olduğunu ve $B u_n$'nin yakınsadığını gösterin. Buradan $B$'nin kapalı olmadığını çıkarın. $B$ kapatılabilir midir?
:::

::: exercise exr:ubd-graph-norm-h2 {level=1}
$A$, N8'in dönüşümü ve normuyla, $H^2(\mathbb{R})$ üzerindeki $-d^2/dx^2$ olsun. Bütün $u \in H^2(\mathbb{R})$ için
$$ \frac{16 \pi^4}{1 + 16 \pi^4} \lVert u \rVert_{H^2}^2 \le \lVert u \rVert_A^2 \le 16 \pi^4 \lVert u \rVert_{H^2}^2 $$
olduğunu ve iki sabitin hiçbirinin iyileştirilemeyeceğini gösterin.
:::

::: exercise exr:ubd-rationals-range {level=1}
$\mathbf{1}_{\mathbb{Q}}$ gösterge fonksiyonunun, Lebesgue ölçüsüyle $\mathbb{R}$ üzerinde, esas görüntüsünü ve $L^2(\mathbb{R})$ üzerindeki çarpma operatörünün spektrumunu bulun. Sonra, $\sigma$-sonlu bir uzay üzerindeki herhangi bir ölçülebilir $g$ için, $\mu \{ g = z \} > 0$ olan her $z$'nin $g$'nin esas görüntüsünde olduğunu gösterin.
:::

::: exercise exr:ubd-closed-inverse {level=2}
@prop:ubd-closed-inverse önermesini ispatlayın. Sonra, görüntüsü kapalı olan ama $\mathcal{H}$'nin tamamı olmayan, kapalı ve birebir bir $A$'nın $\operatorname{ran} A$ üzerinde sınırlı bir tersi olduğunu gösterin ve $\mathcal{H} = \ell^2$ ile bir örnek verin.
:::

::: exercise exr:ubd-closed-sum {level=2}
@prop:ubd-closed-sum önermesini ispatlayın. $\mathcal{H} \oplus \mathcal{H}$'nin $\Phi(x, y) = (x, y + T x)$ dönüşümünü kullanın ve $\Phi$'nin sınırlı olduğunu, sınırlı bir tersi olduğunu ve $\Phi(\Gamma(A)) = \Gamma(A + T)$ olduğunu gösterin. $A$ ile $A + T$'nin grafik normlarının $D(A)$ üzerinde denk olduğunu da gösterin.
:::

::: exercise exr:ubd-closure-cc {level=2}
$D(A_{00}) = \{ u \in H^1(0, 1) : u(0) = u(1) = 0 \}$ üzerinde $A_{00} u = u'$ olsun. $A_{00}$'ın kapalı olduğunu ve $A_c$'nin kapanışı olduğunu gösterin. İkinci iddia için $u \in D(A_{00})$ olsun; $L^2$'de $u'$'ne $\int_0^1 \varphi_n = 0$ olan $\varphi_n \in C_c^\infty(0, 1)$ fonksiyonlarıyla yaklaşın ve integral alın.
:::

::: exercise exr:ubd-boundary-spectrum {level=2}
$\alpha \in \mathbb{C}$ için $A_\alpha u = u'$, Kısım 1.8'deki koşulla verilen $D(A_\alpha) = \{ u \in H^1(0, 1) : u(0) = \alpha u(1) \}$ üzerinde tanımlansın. Demek ki $A_0$, @eq:ubd-four-domains içindeki operatördür ve $A_1 = A_{per}$'dir. $A_\alpha$'nın kapalı olduğunu ve $\alpha \ne 0$ için
$$ \sigma(A_\alpha) = \{ z \in \mathbb{C} : \alpha e^z = 1 \} = \{ -\log |\alpha| - i \arg \alpha + 2 \pi i k : k \in \mathbb{Z} \} , $$
olduğunu ve bunun her noktasının bir özdeğer olduğunu gösterin ve $\alpha e^z \ne 1$ için $R(z)$'yi bulun. $\alpha \to 0$ iken ve $|\alpha| \to \infty$ iken spektrum ne yapar ve spektrumu boş olan hangi operatörler limittir?
:::

::: exercise exr:ubd-square-domain {level=2}
$D$, $L^2(0, 1)$'deki polinomların uzayı olsun ve $D(A) = D$ üzerinde $A p = e^x p$ olsun. $A$'nın yoğun tanımlı ve birebir olduğunu ve $D(A^2) = \{ 0 \}$ olduğunu gösterin. $A$'nın kapatılabilir olduğunu gösterin, $\overline{A}$'yı bulun ve $D(A^2)$ ile $D(\overline{A}^2)$'yi karşılaştırın.
:::

::: exercise exr:ubd-closable-graph {level=3}
@prop:ubd-closable-criterion önermesinin 1. ve 3. maddelerinin denkliğini diziler olmadan ispatlayın. Önce, $\mathcal{H} \oplus \mathcal{H}$'nin bir $G$ alt uzayının, ancak ve ancak $G \cap (\{ 0 \} \oplus \mathcal{H}) = \{ 0 \}$ ise bir operatörün grafiği olduğunu gösterin. Sonra $\overline{\Gamma(A)}$'yı kapalı bir genişlemenin grafiğiyle karşılaştırın.
:::

::: exercise exr:ubd-given-spectrum {level=3}
$K \subset \mathbb{C}$ kapalı olsun; boş ya da sınırsız olabilir. $\sigma(A) = K$ olan kapalı, yoğun tanımlı bir $A$ operatörü bulun. $K$'nin sayılabilir yoğun bir alt kümesinin her noktasının bir özdeğer olmasını da sağlayabilir misiniz?
:::

::: exercise exr:ubd-resolvent-norm {level=3}
$R(z)$, $A_0$'ın @eq:ubd-volterra-resolvent rezolventi ve $a = \operatorname{Re} z$ olsun.

1. $\lVert R(z) \rVert = \lVert R(a) \rVert$ olduğunu gösterin.
2. $R(a)^*$'ı bulun ve $R(a)^* R(a)$'nın $\mu > 0$ özdeğerine ait bir $f$ özfonksiyonunun, $v'' = (a^2 - 1/\mu) v$, $v(1) = 0$ ve $v'(0) + a v(0) = 0$ olan $v = R(a)^* R(a) f$'yi verdiğini gösterin.
3. Buradan, $a > 1$ için, $\kappa$, $\tanh \kappa = \kappa / a$'nın pozitif kökü olmak üzere $\lVert R(a) \rVert = (a^2 - \kappa^2)^{-1/2}$ olduğunu ve $\lVert R(1) \rVert = 1$ olduğunu çıkarın. $\operatorname{Re} z = 2$ ve $3$ için $\lVert R(z) \rVert$'yi hesaplayın.
4. $a \to \infty$ iken $\lVert R(a) \rVert \sim e^{a} / (2a)$ olduğunu gösterin.
:::

::: exercise exr:ubd-wielandt-banach {level=3 source=wielandt1949}
$\mathcal{A}$, birimi $1$ olan bir Banach cebiri olsun.

1. @thm:ubd-wielandt teoreminin yöntemiyle, $x y - y x = 1$'in $x, y \in \mathcal{A}$ çözümü olmadığını gösterin.
2. Buradan, $\lambda \ne 0$ için $x y - y x = \lambda 1$'in çözümü olmadığını çıkarın.
3. $\mathcal{A}$, $n \times n$ matrislerin cebiri olduğunda izle ikinci bir ispat verin. Bu ispat neden $\ell^2$ üzerindeki sınırlı operatörlere genişlemez?
:::

::: exercise exr:ubd-sum-not-closable {level=3}
$h \in L^2(0, 1)$, $h \ne 0$ olsun ve $u \in H^1(0, 1)$ için $N u = u(0) h$ olsun.

1. $0 < \delta \le 1$ için $|u(0)| \le \delta^{-1/2} \lVert u \rVert + \delta^{1/2} \lVert u' \rVert$ olduğunu gösterin.
2. $H^1(0, 1)$ üzerindeki $A = A_{max} + N$'nin kapalı olduğunu gösterin.
3. Buradan, $A$ ve $B = -A_{max}$'ın, toplamları kapatılabilir olmayan kapalı operatörler olduğunu çıkarın.
:::

::: exercise exr:ubd-von-neumann {level=4 source=vonneumann1929b}
Yoğun tanımlı bir $T$ için $D(T^*)$, $x \mapsto \langle y, T x \rangle$'in $D(T)$ üzerinde sınırlı olduğu $y \in \mathcal{H}$'lerin kümesi olsun. Bu, Bölüm 2'nin eşleniğinin tanım kümesidir.

1. $A$, $L^2(\mathbb{R})$ üzerindeki $M_x$ olsun. $D(A^*) = D(A)$ olduğunu gösterin.
2. $U$ üniter olsun ve $D(T) = D(A)$ üzerinde $T = U A$ olsun. $T$'nin kapalı olduğunu ve $D(T^*) = U D(A)$ olduğunu gösterin.
3. Von Neumann, $M_x$ gibi sınırsız her öz-eşlenik $A$ için $U D(A) \cap D(A) = \{ 0 \}$ olan üniter bir $U$ bulunduğunu ispatladı. Buradan, $D(T) \cap D(T^*) = \{ 0 \}$ olan kapalı, yoğun tanımlı bir $T$ bulunduğunu çıkarın.
:::

::: exercise exr:ubd-wintner {level=4 source=wintner1947}
Sınırlı operatörlerin komütasyon bağıntısını sağlayamayacağının ilk ispatını, spektrumlar üzerine bir akıl yürütmeyle Wintner verdi. Böyle bir akıl yürütme şöyledir. $P$ ve $Q$, $\mathcal{H}$ üzerinde sınırlı operatörler olsun.

1. $1 - P Q$ tersinirse $1 - Q P$'nin de tersinir olduğunu ve tersinin $1 + Q (1 - P Q)^{-1} P$ olduğunu gösterin. Buradan $\sigma(P Q) \cup \{ 0 \} = \sigma(Q P) \cup \{ 0 \}$ olduğunu çıkarın.
2. $c \ne 0$ olmak üzere $P Q - Q P = c I$ olduğunu varsayın. $\sigma(P Q) = \sigma(Q P) + c$ olduğunu gösterin ve $\sigma(Q P)$'nin kompakt olduğunu ve boş olmadığını (@thm:sptr-nonempty) kullanarak bir çelişkiye ulaşın.
:::

::: exercise exr:ubd-difference-compute {level=2 compute=true}
`examples/N12/unbounded` içindeki `Spectrum` ve `ResolventNorm` fonksiyonlarını kullanın.

1. $N = 8, 64, 512$ ve $\alpha = 1$ için $\lambda_1$'in $-2 \pi i$'ye uzaklığını hesaplayın ve onu $2 \pi^2 / N$ ile karşılaştırın.
2. $\alpha = 0$ için bütün özdeğerlerin $N$'ye eşit olduğunu kontrol edin. Sonra $\alpha = 10^{-16}$ ve $N = 32$ alın ve özdeğerlerin $N$'ye uzaklığını bulun.
3. Aynı $N$'ler için ayrık $R(0)$'ın normunu hesaplayın ve onun $2/\pi$'ye uzaklığını $1/(N \pi)$ ile karşılaştırın.
:::

::: exercise exr:ubd-lean-closable {level=2 lean=true}
Mathlib'de bir operatör, `E →ₗ.[ℂ] F` diye yazılan bir `LinearPMap`'tir ve `LinearPMap.IsClosable`, grafiğin kapanışının bir grafik olduğunu söyler; bu, @prop:ubd-closable-criterion önermesinin 3. maddesidir. Kapatılabilir bir `f`'nin `f ≤ g` olan kapalı bir `g` genişlemesi olduğunu Lean'de ifade edin ve bunu `f.closure`, `LinearPMap.IsClosable.closure_isClosed` ve `LinearPMap.le_closure` ile ispatlayın. Karşıtını `LinearPMap.IsClosable.leIsClosable` ile ispatlayın ve `LinearPMap.isClosable_iff_exists_closed_extension` ile karşılaştırın.
:::

## Konuşalım

- Momentum operatörü $-i \, d/dx$'tir, ama hangi fonksiyonlar üzerinde? Tanım kümesi seçiminin neden operatörün bir parçası olduğunu, @eq:ubd-four-domains ile verilen dört türevi ve spektrumlarını kullanarak bir sınıf arkadaşınıza açıklayın.
- Spektrumu boş olan bir operatörün rezolventi çok büyük olabilir. Spektrumun $A_0$ hakkında ne söylediğini ve neyi gizlediğini tartışın.
- Fizikçiler sık sık $[P, Q] = -i$ yazar ve onunla serbestçe hesap yapar. Böyle bir hesabın hangi adımlarının tanım kümelerine ihtiyaç duyduğunu ve Wielandt teoreminin onları nerede zorunlu kıldığını tartışın.
- Proje: Kısım 1.8'deki matrislerin $\lVert (z - D_0)^{-1} \rVert = 10^k$ düzey eğrilerini $N = 16$ ve $N = 64$ için karmaşık düzlemde çizin ve onları $A_0$'ın rezolvent normuyla karşılaştırın.
