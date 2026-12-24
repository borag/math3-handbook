---
title: "Çözümler"
source: content/N12-spectral-theory/01-unbounded-operators/solutions.md
source_hash: "8b2487dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ubd-opening
1. $f(x) = e^{-x^2/2}$ için $P f = -i f' = i x f$'dir, dolayısıyla $Q P f = i x^2 f$ ve $P Q f = -i (x f)' = -i f + i x^2 f$ olur. Fark $-i f$'dir.
2. Sonlu normlara ihtiyaç duyan $\lVert P Q^n - Q^n P \rVert \le 2 \lVert P \rVert \lVert Q \rVert \lVert Q^{n-1} \rVert$ eşitsizliğinde ve $P$ ile $Q$'nun uzayın tamamında tanımlı olmasına ihtiyaç duyan $P Q^n$ ve $Q^n P$ çarpımlarında.
3. $B = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$'dır, dolayısıyla $Q_2 = \frac{1}{\sqrt 2} \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $P_2 = \frac{i}{\sqrt 2} \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ olur. O zaman $P_2 Q_2 = \frac i2 \operatorname{diag}(-1, 1)$ ve $Q_2 P_2 = \frac i2 \operatorname{diag}(1, -1)$'dir ve, $m = 2$ ile formülün söylediği gibi, $P_2 Q_2 - Q_2 P_2 = -i \operatorname{diag}(1, -1)$ olur.
:::

::: answer chk:ubd-domains
1. $\Gamma(A) \subseteq \Gamma(B)$, her $x \in D(A)$ için $(x, A x) \in \Gamma(B)$ olduğunu, yani $x \in D(B)$ ve $B x = A x$ olduğunu söyler. Bu, $A \subset B$'dir.
2. $(1 + x^2)^{-s}$, $s > \frac14$ için $L^2(\mathbb{R})$'dedir ve $x (1 + x^2)^{-s}$ sonsuzda $|x|^{1 - 2s}$ gibi davranır; bunun karesi $s > \frac34$ için integrallenebilir. Demek ki yanıt $s > \frac34$'tür.
3. $\sqrt x$, $[0, 1]$ üzerinde mutlak süreklidir, ama $\frac{1}{2\sqrt x}$ türevi $L^2(0, 1)$'de değildir, dolayısıyla $\sqrt x \notin H^1(0, 1)$'dir. $x^{3/4}$'ün türevi $\frac34 x^{-1/4}$'tür ve bunun $\frac{9}{16} x^{-1/2}$ karesi integrallenebilirdir, dolayısıyla $x^{3/4} \in H^1(0, 1)$'dir.
:::

::: answer chk:ubd-closed
1. $\ker A$, $\Gamma(A)$'nın sürekli $x \mapsto (x, 0)$ dönüşümü altındaki ters görüntüsüdür. Görüntünün kapalı olması gerekmez: $L^2(0, 1)$ üzerindeki $M_x$ sınırlıdır, dolayısıyla kapalıdır ve görüntüsü yoğundur ama, $1/x \notin L^2$ olduğundan, $1$'i içermez.
2. $\lVert e^x \rVert_{A_{max}}^2 = \int_0^1 e^{2x} \, dx + \int_0^1 e^{2x} \, dx = e^2 - 1$'dir, dolayısıyla grafik normu $\sqrt{e^2 - 1} \approx 2.53$ olur.
:::

::: answer chk:ubd-closable
1. Hayır. $A$ kapalıysa $\overline{A} = A$'dır.
2. Kapanış, birinci koordinatı aynı olan iki çifti, $(0, h)$ ve $(0, 0)$'ı içerir.
3. Evet. $f \in D(M_x)$ olsun. Baskın yakınsaklık gereğince grafik normunda $\mathbf{1}_{[-R, R]} f \to f$ olur. $[-R, R]$ dışında sıfır olan $f$ için, @prop:ftr-schwartz-dense önermesindeki gibi, $1$'in altındaki bir yarıçapla yumuşatın: bu, $[-R - 1, R + 1]$ dışında sıfır olan ve $L^2$'de $\varphi_n \to f$ olan $\varphi_n \in C_c^\infty$ verir ve $\lVert x (\varphi_n - f) \rVert \le (R + 1) \lVert \varphi_n - f \rVert \to 0$ olur.
:::

::: answer chk:ubd-spectrum
1. Kapatılabilir olmayan bir operatör kapalı değildir, dolayısıyla @prop:ubd-not-closed gereğince $\sigma(A) = \mathbb{C}$'dir.
2. $R(z)$, $D(A)$'dan $\mathcal{H}$ üzerine birebir örten $z - A$'nın tersidir, dolayısıyla $\mathcal{H}$'den $D(A)$ üzerine birebir örtendir.
3. $\sigma(A_0) = \varnothing$ olduğundan $z - (A_0 + 5) = (z - 5) - A_0$, her $z$ için $D(A_0)$'dan $L^2$ üzerine birebir örtendir. Demek ki $\sigma(A_0 + 5) = \varnothing$'dir.
:::

::: answer chk:ubd-multiplication
1. $g$, uzunluğu $1$ olan aralıklar üzerinde $0, 1, 2$ değerlerini alır. Demek ki $\sigma(M_g) = \{ 0, 1, 2 \}$'dir ve her nokta, özuzayı kendi aralığının sonsuz boyutlu $L^2$'si olan bir özdeğerdir.
2. $0$, $[0, 1]$ esas görüntüsündedir, dolayısıyla $0 \in \sigma(M_x)$'tir. $\{ x = 0 \}$ sıfır ölçülü bir küme olduğundan özdeğer değildir.
3. Hayır. $(0, 1)$ üzerinde $g(x) = x$ için $\operatorname{Re} g > 0$ ve $0 \in \sigma(M_g) = [0, 1]$'dir. $1/(0 - g)$ rezolventi sınırsız olurdu.
:::

::: answer chk:ubd-algebra
1. $(x_n, (A + 3i) x_n)$, ancak ve ancak $(x_n, A x_n)$ yakınsaksa yakınsaktır ve limitler birbirine karşılık gelir. Demek ki $\Gamma(A)$ ile birlikte $\Gamma(A + 3i)$ de kapalıdır.
2. Hayır. $1$ sabiti her iki tanım kümesindedir ve türevi $0$'dır.
3. $D(A_0 T) = \{ x : 0 \in D(A_0) \} = L^2(0, 1)$ ve $L^2(0, 1)$'in tamamında $A_0 T = 0$'dır.
:::

::: answer chk:ubd-computing
1. Bir matrisin karakteristik polinomunun $\mathbb{C}$'de bir kökü vardır. $A_0$ için polinom yoktur ve $z - A_0$ her $z$ için tersinirdir.
2. $\lambda_k = 4 (1 - i^k)$, yani $0$, $4 - 4i$, $8$ ve $4 + 4i$.
3. $N$ merkezli, $N e^{1/N}$ yarıçaplı çember üzerindedirler. Sabit tutulan $k$ için $\lambda_k = N (1 - e^{(1 + 2\pi i k)/N}) \to -1 - 2 \pi i k$ olur, dolayısıyla $-1 + 2 \pi i \mathbb{Z}$'ye yaklaşırlar. Bu, @exr:ubd-boundary-spectrum alıştırmasındaki $A_e$'nin, yani $u(0) = e \, u(1)$ koşullu türevin spektrumudur.
:::

## Çözümler

::: solution exr:ubd-one-over-x
$\int_0^1 x^{2s - 2} \, dx$, ancak ve ancak $2s - 2 > -1$, yani $s > \frac12$ ise sonludur. $(0, \delta)$ üzerinde $f = 0$ ise $|f(x)/x| \le |f(x)|/\delta$, dolayısıyla $f/x \in L^2$ olur. $1/x$ fonksiyonu $L^2(0, 1)$'de değildir, dolayısıyla $1 \notin D(M_g)$'dir. @prop:ubd-multiplication-dense gereğince $D(M_g)$ yoğundur ve $L^2$'nin tamamı değildir, dolayısıyla kapalı değildir.
:::

::: solution exr:ubd-c1-not-closed
$\sqrt{t^2 + \varepsilon^2} - |t| \le \varepsilon$ olduğundan düzgün olarak $u_n \to u = |x - \frac12|$ olur. $u_n'(x) = (x - \frac12) / \sqrt{(x - \frac12)^2 + n^{-2}}$ türevlerinin mutlak değeri en çok $1$'dir ve $x \ne \frac12$ için $\operatorname{sgn}(x - \frac12)$'ye yakınsarlar, dolayısıyla baskın yakınsaklık gereğince $L^2$'de yakınsarlar. $u$ limiti $C^1[0, 1]$'de değildir, dolayısıyla $B$ kapalı değildir. $B \subset A_{max}$ ve $A_{max}$ kapalı olduğundan $B$ kapatılabilirdir. Gerçekte $\overline{B} = A_{max}$'tır: $u'$'ne sürekli $v_n$'lerle yaklaşın ve integral alın.
:::

::: solution exr:ubd-graph-norm-h2
Plancherel teoremi gereğince, $t = \xi^2$ ile, $\lVert u \rVert_A^2 = \int (1 + 16 \pi^4 t^2) |\hat u|^2 \, d\xi$ ve $\lVert u \rVert_{H^2}^2 = \int (1 + t)^2 |\hat u|^2 \, d\xi$ olur. $r(t) = (1 + 16 \pi^4 t^2)/(1 + t)^2$ olsun. Türevinin işareti $16 \pi^4 t - 1$'in işaretidir, dolayısıyla minimum $t_0 = 1/(16 \pi^4)$'te $r(t_0) = 16\pi^4/(1 + 16\pi^4)$, supremum ise $\lim_{t \to \infty} r(t) = 16 \pi^4 > r(0)$'dır. İkisi de keskindir: $\hat u$'yu $|\xi| = \sqrt{t_0}$ yakınında ya da büyük bir $|\xi|$ yakınında yoğunlaşmış alın.
:::

::: solution exr:ubd-rationals-range
Hemen her yerde $\mathbf{1}_{\mathbb{Q}} = 0$'dır, dolayısıyla esas görüntüsü $0$'ınkidir ve bu $\{ 0 \}$'dır. Çarpma operatörü $0$'dır ve spektrumu $\{ 0 \}$'dır. İkinci iddia için $\{ |g - z| < \varepsilon \} \supseteq \{ g = z \}$'dir ve bunun ölçüsü her $\varepsilon$ için pozitiftir.
:::

::: solution exr:ubd-closed-inverse
$\Gamma(A^{-1})$, $\Gamma(A)$'nın, $\mathcal{H} \oplus \mathcal{H}$'nin bir izometrisi olan $(x, y) \mapsto (y, x)$ yer değiştirmesi altındaki görüntüsüdür, dolayısıyla kapalıdır. $\operatorname{ran} A$ kapalıysa bir Hilbert uzayıdır ve $A$, $(D(A), \lVert \cdot \rVert_A)$ Hilbert uzayından (@prop:ubd-closed-graph-norm) onun üzerine sınırlı ve birebir örten bir dönüşümdür. @thm:omap-bounded-inverse gereğince tersi sınırlıdır, dolayısıyla $\lVert x \rVert \le \lVert x \rVert_A \le C \lVert A x \rVert$ olur. Bu, $\operatorname{ran} A = \mathcal{H}$ durumunu da kapsar. Örnek: $\ell^2$ üzerinde $D(A) = \{ x : \sum k^2 |x_k|^2 < \infty \}$ ile $A e_k = k e_{k+1}$ olsun. $M$ kapalı $M e_k = k e_k$ köşegen operatörü ve $S$ izometrik sağa kaydırma olmak üzere $A = S M$ olduğundan $A$ kapalıdır. Görüntüsü $\{ y : y_1 = 0 \}$'dır ve $A^{-1} y = \sum_k y_{k+1} e_k / k$'nin normu $1$'dir.
:::

::: solution exr:ubd-closed-sum
$\lVert \Phi(x, y) \rVert \le (1 + \lVert T \rVert) \lVert (x, y) \rVert$'dir ve $\Phi^{-1}(x, y) = (x, y - T x)$ aynı biçimde sınırlıdır. Tanım gereğince $\Phi(\Gamma(A)) = \{ (x, A x + T x) : x \in D(A) \} = \Gamma(A + T)$'dir. Bir homeomorfizma kapalı kümeleri ve kapanışları kapalı kümelere ve kapanışlara taşır. $A$ kapatılabilirse $\overline{\Gamma(A + T)} = \Phi(\overline{\Gamma(A)}) = \Phi(\Gamma(\overline{A})) = \Gamma(\overline{A} + T)$ bir grafiktir, dolayısıyla $A + T$ kapatılabilirdir ve kapanışı $\overline{A} + T$'dir. Normlar için $\lVert x \rVert_{A + T}^2 \le \lVert x \rVert^2 + 2 \lVert A x \rVert^2 + 2 \lVert T \rVert^2 \lVert x \rVert^2 \le (2 + 2 \lVert T \rVert^2) \lVert x \rVert_A^2$ olur ve ters yöndeki sınır $A = (A + T) + (-T)$'den çıkar.
:::

::: solution exr:ubd-closure-cc
$A_{00}$, @ex:ubd-derivative-closed örneğindeki gibi kapalıdır: grafik normunda noktalardaki değerler yakınsar, dolayısıyla $u_n(0) = u_n(1) = 0$ limite geçer. $A_c \subset A_{00}$ olduğundan $\overline{A_c} \subset A_{00}$'dır. Tersine, $u \in D(A_{00})$ ve $w = u'$ olsun, dolayısıyla $\int_0^1 w = u(1) - u(0) = 0$'dır. @ex:ubd-dense-domains gereğince $L^2$'de $\psi_n \to w$ olan $\psi_n \in C_c^\infty(0, 1)$ vardır. $\int \theta = 1$ olan bir $\theta \in C_c^\infty(0, 1)$'i sabit tutalım ve $\varphi_n = \psi_n - (\int \psi_n) \theta$ olsun. $\int \psi_n \to \int w = 0$ olduğundan $L^2$'de $\varphi_n \to w$ ve $\int \varphi_n = 0$ olur. $v_n(x) = \int_0^x \varphi_n$ olsun. Pürüzsüzdür, $0$'ın yakınında sıfırdır ve $1$'in yakınında $\int_0^1 \varphi_n = 0$'a eşittir, dolayısıyla $v_n \in C_c^\infty(0, 1)$'dir. O zaman $v_n' = \varphi_n \to u'$ ve düzgün olarak $|v_n - u| \le \lVert \varphi_n - w \rVert_1 \to 0$ olur. Demek ki $(u, u') \in \overline{\Gamma(A_c)}$'dir.
:::

::: solution exr:ubd-boundary-spectrum
Noktalardaki değerler yakınsadığından $A_\alpha$, @ex:ubd-derivative-closed örneğindeki gibi kapalıdır. $(z - A_\alpha) u = 0$ ise $u = c e^{z x}$'tir ve koşul $c = \alpha c e^z$ verir. Demek ki $z$, ancak ve ancak $\alpha e^z = 1$ ise bir özdeğerdir. $\alpha e^z \ne 1$ olsun ve $R_0$, $A_0$'ın @eq:ubd-volterra-resolvent formülündeki rezolventi olsun. $(z - A_{max}) u = f$ denkleminin çözümleri, $u(0) = c$ ve $u(1) = (R_0 f)(1) + c e^z$ olmak üzere $u = R_0 f + c e^{z x}$'tir. $u(0) = \alpha u(1)$ koşulu yalnız bir $c$ için sağlanır:
$$ R(z) f = R_0 f + \frac{\alpha (R_0 f)(1)}{1 - \alpha e^z} \, e^{z x} . $$
Demek ki $z - A_\alpha$ birebir örtendir ve $z \in \rho(A_\alpha)$'dır. $\alpha \to 0$ iken spektrumun $-\log |\alpha|$ gerçek kısmı $+\infty$'a ıraksar ve koşul $u(0) = 0$'a yaklaşır; bu, spektrumu boş olan $A_0$'ı verir. $|\alpha| \to \infty$ iken spektrum $-\infty$'a gider ve koşul $u(1) = 0$'a yaklaşır. Bu operatörün spektrumu da, @prop:ubd-spectrum-examples önermesinin 1. maddesindeki akıl yürütmeyle, $\int_0^x$ yerine $\int_x^1$ konarak, boştur.
:::

::: solution exr:ubd-square-domain
Weierstrass teoremi (@thm:sw-weierstrass) gereğince polinomlar $C[0, 1]$'de maksimum normuna göre yoğundur ve $C[0, 1]$, $L^2(0, 1)$'de yoğundur, dolayısıyla $D$ yoğundur. $e^x p = 0$ ise $p = 0$'dır. Şimdi, $p \in D(A^2)$, bir $q$ polinomu için $e^x p = q$ demektir. İki yan da $\mathbb{R}$ üzerinde yakınsayan kuvvet serileriyle verilir ve $(0, 1)$ üzerinde aynıdır, dolayısıyla $\mathbb{R}$ üzerinde aynıdır. $p \ne 0$ ise büyük $x$ için $|q(x)/p(x)| = e^x$ olur; bu yanlıştır, çünkü $e^x$ her rasyonel fonksiyondan daha hızlı büyür. Demek ki $D(A^2) = \{ 0 \}$'dır. $A$ operatörü, $L^2(0, 1)$ üzerindeki sınırlı $M_{e^x}$ çarpmasının $D$'ye kısıtlamasıdır, dolayısıyla kapatılabilirdir ve $D(\overline{A}^2) = L^2(0, 1)$ olmak üzere $\overline{A} = M_{e^x}$'tir.
:::

::: hint exr:ubd-closable-graph
$(x, y)$ ve $(x, y')$ bir $G$ alt uzayındaysa $(0, y - y') \in G$'dir. Demek ki $G$, ancak ve ancak $\{ 0 \} \oplus \mathcal{H}$ ile yalnızca $0$'da kesişiyorsa bir grafiktir. $B$, $A$'nın kapalı bir genişlemesiyse $\overline{\Gamma(A)} \subseteq \Gamma(B)$'dir ve $\Gamma(B)$, $\{ 0 \} \oplus \mathcal{H}$ ile yalnızca $0$'da kesişir. Tersine, $\overline{\Gamma(A)}$ bir grafikse operatörü kapalıdır ve $A$'yı genişletir.
:::

::: hint exr:ubd-given-spectrum
$K = \varnothing$ için $A_0$'ı alın. Aksi hâlde $z_1, z_2, \dots$, değerlerinin kümesi $K$'nin yoğun bir alt kümesi olan bir dizi olsun ve $A$, $D(A) = \{ x : \sum |z_n x_n|^2 < \infty \}$ ile $\ell^2$ üzerindeki $A e_n = z_n e_n$ köşegen operatörü olsun. Bu, sayma ölçüsü ve $g(n) = z_n$ ile $\mathbb{N}$ üzerindeki $M_g$'dir. Her $\{ n \}$ kümesinin ölçüsü $1$'dir, dolayısıyla esas görüntü $\{ z_n \}$'nin kapanışı, yani $K$'dir ve her $z_n$ bir özdeğerdir.
:::

::: hint exr:ubd-resolvent-norm
1. $z = a + i b$ ile, $U$, $e^{i b x}$ ile çarpma olmak üzere $R(z) = U R(a) U^{-1}$'dir.
2. $R(a)^* g(x) = -\int_x^1 e^{a (s - x)} g(s) \, ds$'dir. $u = R(a) f$ ve $v = R(a)^* u = \mu f$ ile $u' = a u - v/\mu$, $u(0) = 0$, $v' + a v = u$ ve $v(1) = 0$ bulunur. Üçüncü denklemin türevini alın ve birincisini kullanın.
3. $R(a)$'nın çekirdeği sınırlıdır, dolayısıyla $R(a)^* R(a)$ kompakt ve öz-eşleniktir ve $\lVert R(a) \rVert^2$ onun en büyük özdeğeridir. $a^2 - 1/\mu = \kappa^2 > 0$ için çözüm $v = \sinh(\kappa (1 - x))$'tir ve $0$'daki koşul, yalnızca $a > 1$ için pozitif bir kökü olan $\tanh \kappa = \kappa / a$'dır. $a^2 - 1/\mu = -k^2$ için çözüm, $a \sin k = k \cos k$ olmak üzere $v = \sin(k (1 - x))$'tir ve bu daha küçük $\mu = 1/(a^2 + k^2)$ verir. $a = 1$'de $v = 1 - x$ ve $\mu = 1$'dir. Sayısal olarak $\lVert R(z) \rVert$, $\operatorname{Re} z = 2$ için $1.73358$, $\operatorname{Re} z = 3$ için $3.30520$'dir.
4. $\kappa = a - \delta$ yazın. O zaman $\tanh \kappa = 1 - 2 e^{-2\kappa} + \cdots = 1 - \delta / a$, $\delta \approx 2 a e^{-2a}$ verir ve $a^2 - \kappa^2 \approx 2 a \delta \approx 4 a^2 e^{-2a}$ olur.
:::

::: hint exr:ubd-wielandt-banach
1. @thm:ubd-wielandt teoreminin ispatı yalnızca $\lVert x y \rVert \le \lVert x \rVert \lVert y \rVert$ norm eşitsizliğini ve birimi kullanır, dolayısıyla $c$'nin işareti farkıyla $Q = x$ ve $P = y$ alınarak $\mathcal{A}$'da sözcüğü sözcüğüne geçerlidir.
2. $x$'in yerine $x / \lambda$ koyun.
3. $\operatorname{tr}(x y) = \operatorname{tr}(y x)$'tir, oysa $\operatorname{tr} 1 = n \ne 0$'dır. $\ell^2$ üzerinde birim operatörün sonlu bir izi yoktur ve iz, sınırlı operatörlerin hepsi üzerinde tanımlı değildir.
:::

::: hint exr:ubd-sum-not-closable
1. $u(0) = u(x) - \int_0^x u'$ eşitliğinin $x \in (0, \delta)$ üzerinden ortalamasını alın ve $(0, \delta)$ üzerinde Cauchy-Schwarz eşitsizliğini kullanın.
2. $\delta$'yı $\lVert h \rVert \delta^{1/2} \le \frac12$ olacak biçimde seçin. O zaman $\lVert N u \rVert \le \frac12 \lVert u' \rVert + C \lVert u \rVert$ olur, dolayısıyla $A_{max}$ ile $A_{max} + N$'nin grafik normları $H^1(0, 1)$ üzerinde denktir ve @prop:ubd-closed-graph-norm uygulanır.
3. $H^1(0, 1)$ üzerinde $A + B = N$'dir. $u_n(x) = \max(0, 1 - n x)$ çadırları $H^1(0, 1)$'dedir, $L^2$'de $0$'a yakınsar ve onlar için $N u_n = h$'dir.
:::

::: hint exr:ubd-von-neumann
1. $g \mapsto \langle f, x g \rangle$ sınırlıysa Riesz temsili, $g \in D(M_x)$ için $\langle f, x g \rangle = \langle k, g \rangle$ olan bir $k$ verir. Her $[-n, n]$ üzerinde $x f = k$ elde etmek için $g = \mathbf{1}_{[-n, n]} \varphi$ ile test edin.
2. $U$ bir izometridir, dolayısıyla $(x_n, U A x_n)$, ancak ve ancak $(x_n, A x_n)$ yakınsaksa yakınsaktır. Ayrıca $\langle y, U A x \rangle = \langle U^* y, A x \rangle$'tir.
3. Bu, [@vonneumann1929b] içindeki Satz 18'dir. Böyle bir $U$ ile $D(T) \cap D(T^*) = D(A) \cap U D(A) = \{ 0 \}$ olur.
:::

::: hint exr:ubd-wintner
1. $(1 - Q P)(1 + Q (1 - P Q)^{-1} P)$ çarpımını açın ve $Q P Q (1 - PQ)^{-1} P$'yi $Q (1 - PQ)^{-1} P$ ile gruplayın. $z \ne 0$ için $z - P Q = z (1 - (P/z) Q)$'dur.
2. $z - P Q = (z - c) - Q P$'dir. $K = \sigma(Q P)$ olsun, dolayısıyla $(K + c) \cup \{ 0 \} = K \cup \{ 0 \}$'dır. $\operatorname{Re}(z \bar c)$'si en büyük olan $z \in K$'yi ve en küçük olan $w \in K$'yi alın. O zaman $z + c \in K \cup \{ 0 \}$ olması $z = -c$'yi, $w - c \in K$ ya da $w = 0$ olması $w = 0$'ı zorunlu kılar. Ama $\operatorname{Re}(-c \bar c) < 0$'dır.
:::

::: solution exr:ubd-difference-compute
1. Uzaklıklar $2.42541$, $0.30834$, $0.03855$'tir ve $2\pi^2/N$ değerleri $2.46740$, $0.30843$, $0.03855$'tir. @eq:ubd-periodic-error açılımının öngördüğü gibi oran $1$'e yakınsar.
2. $\alpha = 0$ ile $r$ kökü $0$'dır ve her $\lambda_k$, $N$'dir. $\alpha = 10^{-16}$ ve $N = 32$ ile $32$ özdeğerin hepsinin $32$'ye uzaklığı $32 \cdot 10^{-1/2} = 10.119$'dur.
3. Normlar $0.677372$, $0.641609$, $0.637242$'dir. Bunların $2/\pi = 0.636620$'ye uzaklıkları $4.08$, $0.499$, $0.0622$ çarpı $10^{-2}$'dir ve $1/(N\pi)$ değerleri $3.98$, $0.497$, $0.0622$ çarpı $10^{-2}$'dir. Norm $2/\pi$'ye yukarıdan, $1/(N \pi)$ hızıyla yaklaşır.
:::

::: solution exr:ubd-lean-closable
Kapanış, kapalı genişlemedir. Karşıtı, kapatılabilir bir operatörün altındaki bir operatörün kapatılabilir olmasını kullanır.

```lean
import Mathlib.Topology.Algebra.Module.LinearPMap
import Mathlib.Analysis.InnerProductSpace.Basic

variable {E F : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E]
  [NormedAddCommGroup F] [InnerProductSpace ℂ F]

/-- A closable operator has a closed extension: its closure. -/
theorem closable_has_closed_extension (f : E →ₗ.[ℂ] F) (hf : f.IsClosable) :
    ∃ g : E →ₗ.[ℂ] F, g.IsClosed ∧ f ≤ g :=
  ⟨f.closure, hf.closure_isClosed, f.le_closure⟩

/-- Conversely, an operator with a closed extension is closable. -/
theorem closable_of_closed_extension (f g : E →ₗ.[ℂ] F) (hg : g.IsClosed) (h : f ≤ g) :
    f.IsClosable :=
  hg.isClosable.leIsClosable h

example (f : E →ₗ.[ℂ] F) :
    f.IsClosable ↔ ∃ g : E →ₗ.[ℂ] F, g.IsClosed ∧ f ≤ g :=
  ⟨closable_has_closed_extension f, fun ⟨g, hg, h⟩ => closable_of_closed_extension f g hg h⟩

example (f : E →ₗ.[ℂ] F) :
    f.IsClosable ↔ ∃ g : E →ₗ.[ℂ] F, g.IsClosed ∧ f ≤ g :=
  LinearPMap.isClosable_iff_exists_closed_extension
```

Denkliğin iki ispatı birbirine uyar: Mathlib'in lemması aynı iki terimle ispatlanır.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
