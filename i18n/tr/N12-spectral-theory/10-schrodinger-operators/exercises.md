---
title: "Alıştırmalar"
source: content/N12-spectral-theory/10-schrodinger-operators/exercises.md
source_hash: "097e0be0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:schr-commutator {level=1}
$\mathcal{S}(\mathbb{R})$ üzerinde $Q = x$ ve $P = -i \frac{d}{dx}$ olsun. $a = (Q + iP)/\sqrt 2$ ve $a^* = (Q - iP)/\sqrt 2$'nin @eq:schr-ladder ile uyuştuğunu gösterin. Yalnızca $[Q, P] = i$'yi kullanarak, türev almadan, $[a, a^*] = 1$ ve $2 a^* a + 1 = P^2 + Q^2$ olduğunu çıkarın.
:::

::: exercise exr:schr-phi-two {level=1}
$\varphi_3 = a^* \varphi_2 / \sqrt 3$'ü @ex:schr-first-hermite örneğinden hesaplayın ve $H_3 = 8x^3 - 12x$ için @eq:schr-hermite ile karşılaştırın. $a \varphi_2 = \sqrt 2 \, \varphi_1$, $H \varphi_2 = 5 \varphi_2$, $\lVert \varphi_2 \rVert = 1$ ve $\langle \varphi_0, \varphi_2 \rangle = 0$ olduğunu doğrudan kontrol edin.
:::

::: exercise exr:schr-planar-degeneracy {level=1}
$L^2(\mathbb{R}^2)$ üzerindeki $-\Delta + |x|^2$'nin $2N + 2$ özdeğerinin katlılığını bulun ve $N = 2$ için $\varphi_{k_1}(x_1) \varphi_{k_2}(x_2)$ özvektörlerini listeleyin.
:::

::: exercise exr:schr-helium-ion {level=1}
He$^+$ helyum iyonunun bir elektronu ve yükü $2$ olan bir çekirdeği vardır. $e^{-|x|}$'in $\mathbb{R}^3 \setminus \{0\}$ üzerinde $-\Delta f - 2f/|x| = -f$'yi çözdüğünü, @eq:schr-product ile, doğrudan gösterin. Sonra @prop:schr-ground-state ispatındaki yerine koymayı uyarlayarak $-\Delta - 2/|x| \ge -1$ olduğunu gösterin ve @sec:schr-hydrogen kısmının sonundaki ölçeklemeyle karşılaştırın.
:::

::: exercise exr:schr-mehler-trace {level=2}
@prop:schr-mehler-trace önermesini ispatlayın. $e^{-t \bar H}$'nin pozitif olduğunu ve özdeğerlerinin $e^{-(2n+1)t}$ olduğunu kullanın (@def:cst-trace-class) ve $\int K_t(x, x) \, dx$'i @eq:schr-mehler eşitliğinden hesaplayın.
:::

::: exercise exr:schr-oscillator-n {level=2}
@prop:schr-oscillator-n önermesini ispatlayın. $\varphi_k$'lerin $L^2(\mathbb{R}^n)$'nin bir ortonormal tabanını oluşturduğunu, $H$'nin kapanışının doğal tanım kümesi üzerindeki $\sum_k (2|k| + n) \langle \varphi_k, \cdot \rangle \varphi_k$ operatörü olduğunu gösterin ve $|k| = N$ olan $k$'leri sayın.
:::

::: exercise exr:schr-heisenberg {level=2}
Bir $f \in \mathcal{S}(\mathbb{R})$ birim vektörü için $\langle x^2 \rangle = \lVert x f \rVert^2$ ve $\langle p^2 \rangle = \lVert f' \rVert^2$ olsun. $x$ ve $\frac{d}{dx}$'i $a$ ve $a^*$ ile yazarak, $\varphi_n$ durumunda ikisinin de $n + \frac12$'ye eşit olduğunu gösterin. $\langle x^2 \rangle \langle p^2 \rangle \ge \frac14$'ün her $\varphi_n$'de, eşitlik yalnızca $n = 0$ için olmak üzere, geçerli olduğunu çıkarın ve @thm:uncp-heisenberg ile karşılaştırın.
:::

::: exercise exr:schr-harmonic-dimension {level=2}
$\dim h_\ell = 2\ell + 1$ için ikinci bir ispat verin. $p \in P_\ell$'yi, $p_k$ iki değişkenli ve $\ell - k$ dereceli homojen olmak üzere, $p = \sum_{k=0}^{\ell} x_3^k p_k(x_1, x_2)$ olarak yazın. $\Delta p = 0$'ın ancak ve ancak bütün $k$'ler için $(k + 2)(k + 1) p_{k+2} = -(\partial_1^2 + \partial_2^2) p_k$ ise doğru olduğunu, dolayısıyla $p$'yi $p_0$ ve $p_1$'in serbest seçiminin belirlediğini gösterin.
:::

::: exercise exr:schr-ground-state {level=2}
$\ell \ge 0$ ve $\kappa = 1/(2(\ell + 1))$ olsun. Gerçek $u \in C_c^\infty(0, \infty)$ için $u = r^{\ell + 1} e^{-\kappa r} v$ yazın ve şunu gösterin:
$$ \int_0^\infty \Big( u'^2 + \Big( \frac{\ell(\ell + 1)}{r^2} - \frac1r \Big) u^2 \Big) \, dr = \int_0^\infty r^{2\ell + 2} e^{-2\kappa r} v'^2 \, dr - \kappa^2 \int_0^\infty u^2 \, dr . $$
$\tau_\ell$'nin bu fonksiyonlar üzerindeki alt ucunun $-1/(4(\ell + 1)^2)$ olduğunu çıkarın ve @prop:schr-radial-reduction önermesini kullanarak, $r^{-1} u(r) Y(\omega)$'ların gerdiği uzaydaki $f$ için @prop:schr-ground-state önermesindeki sınırın ikinci bir ispatını verin.
:::

::: exercise exr:schr-laguerre {level=3}
Laguerre polinomları $L_k^{(\alpha)}(s) = \sum_{j=0}^{k} (-1)^j \binom{k + \alpha}{k - j} \frac{s^j}{j!}$'dir ve $s y'' + (\alpha + 1 - s) y' + k y = 0$'ı çözer.

1. $v_{n\ell}(r)$'nin $L_{n - \ell - 1}^{(2\ell + 1)}(r/n)$'nin bir katı olduğunu gösterin.
2. $L^2(0, \infty)$'da normlanmış $u_{20}$, $u_{21}$, $u_{30}$, $u_{31}$ ve $u_{32}$'yi yazın ve $\langle u_{20}, u_{30} \rangle = 0$ olduğunu kontrol edin.
3. $u_{30}$ ve $u_{31}$'in $(0, \infty)$'daki sıfırlarını bulun ve @fig:schr-hydrogen ile karşılaştırın.
:::

::: exercise exr:schr-mean-values {level=3}
$\ell = n - 1$ olsun, dolayısıyla $u_{n, n-1} = r^n e^{-r/(2n)}$'dir.

1. Bu durumda $\langle r \rangle = n(2n + 1)$ ve $\langle 1/r \rangle = 1/(2n^2)$ olduğunu hesaplayın ve ikincisini @cor:schr-no-positive ile karşılaştırın.
2. $\langle r^2 \rangle$'yi hesaplayın ve $\sqrt{\langle r^2 \rangle - \langle r \rangle^2} / \langle r \rangle$ göreli yayılımının, $n \to \infty$ iken $0$'a yakınsadığını gösterin. Klasik olarak, bu durum hangi yörüngeye benzer?
:::

::: exercise exr:schr-oscillator-virial {level=3}
$|x|^2$ potansiyeli $L^2 + L^\infty$'da değildir, dolayısıyla @thm:schr-virial, $L^2(\mathbb{R}^n)$ üzerindeki $H = -\Delta + |x|^2$'ye uygulanamaz. $\mathcal{S}(\mathbb{R}^n)$ üzerinde $A = x \cdot \nabla + \frac n2$ olsun.

1. $\mathcal{S}(\mathbb{R}^n)$ üzerinde $[-\Delta, A] = -2\Delta$ ve $[|x|^2, A] = -2|x|^2$ olduğunu gösterin.
2. $\psi$, $H$'nin kapanışının bir özvektörü olsun. $\psi \in \mathcal{S}(\mathbb{R}^n)$ ve $\langle \psi, [H, A] \psi \rangle = 0$ olduğunu gösterin ve $\lVert \nabla \psi \rVert^2 = \lVert |x| \psi \rVert^2$ olduğunu çıkarın: her özdurumda kinetik ve potansiyel enerjiler eşittir.
3. Aynısını @fig:schr-virial içindeki $E(s) = s^2 T + s^{-2} \langle \psi, |x|^2 \psi \rangle$ fonksiyonundan türetin.
:::

::: exercise exr:schr-planar-oscillator {level=3}
$H = -\Delta + |x|^2$, $L^2(\mathbb{R}^2)$ üzerinde, $x = (r \cos\theta, r \sin\theta)$ kutupsal koordinatlarında olsun; burada $\Delta = \partial_r^2 + \frac1r \partial_r + \frac{1}{r^2} \partial_\theta^2$'dir.

1. $m \in \mathbb{Z}$ ve $k \ge 0$ için, @exr:schr-laguerre alıştırmasındaki Laguerre polinomlarıyla, $f = e^{im\theta} r^{|m|} L_k^{(|m|)}(r^2) e^{-r^2/2}$'nin $H f = 2(2k + |m| + 1) f$'yi sağladığını gösterin.
2. $2N + 2$'nin $N + 1$ katlılığını (@exr:schr-planar-degeneracy) yeniden çıkarın ve her $N$ için hangi $m$'lerin ortaya çıktığını bulun.
3. $-i \partial_\theta$ açısal momentumunun $\mathcal{S}(\mathbb{R}^2)$ üzerinde $H$ ile değişmeli olduğunu ve bu $f$'lerin ortak özvektörler olduğunu gösterin.
:::

::: exercise exr:schr-explicit-bound {level=3}
1. $V \in L^2(\mathbb{R}^3)$ gerçek olsun. @eq:schr-explicit-bound eşitsizliğini $V_2 = 0$ ve en iyi $\alpha$ ile kullanarak $-\Delta + V \ge -4 \lVert V \rVert_2^4/(27\pi^2)$ olduğunu gösterin.
2. $|x| < 1$ için $V_Z = -Z/|x|$, diğer durumlarda $V_Z = 0$ olsun. 1. maddenin $-\Delta + V_Z \ge -64 Z^4/27$, buna karşılık $V_Z \ge -Z/|x|$ ve @eq:schr-stability eşitsizliğinin $-\Delta + V_Z \ge -Z^2/4$ verdiğini gösterin.
3. Hangi $Z$ değerleri için 1. maddenin sınırı daha iyidir? Büyük $Z$ için neden kaybetmek zorunda olduğunu açıklayın.
:::

::: exercise exr:schr-schrodinger1926a {level=4 source=schrodinger1926a}
Schrödinger [@schrodinger1926a] hidrojenin düzeylerini, radyal denklemi Laplace integralleriyle çözerek buldu.

1. $\int |\psi|^2 \, dx = 1$ kısıtı altında, bir $E$ Lagrange çarpanıyla, $\int (|\nabla \psi|^2 - |\psi|^2/|x|) \, dx$'i durağan yapan pürüzsüz bir $\psi$'nin, $0$'dan uzakta $-\Delta \psi - \psi/|x| = E \psi$'yi sağladığını gösterin. Schrödinger denklemini ilk kez böyle yazdı.
2. $z = 2\kappa r$ ile, @thm:schr-hydrogen ispatının Adım 2'sindeki $v$'nin, $b = 2\ell + 2$ ve $a = \ell + 1 - 1/(2\kappa)$ olmak üzere, $z w'' + (b - z) w' - a w = 0$ Kummer denklemini çözdüğünü gösterin.
3. $0 < a < b$ ve $w(z) = \int_0^1 e^{zt} t^{a-1} (1 - t)^{b - a - 1} \, dt$ olsun. $w$'nun Kummer denklemini çözdüğünü, $w(0) \ne 0$ olduğunu ve $z \to \infty$ iken $w(z) e^{-z} z^{b - a} \to \Gamma(b - a)$ olduğunu gösterin.
4. $\kappa > 1/(2\ell + 2)$ için @thm:schr-hydrogen ispatındaki $u = C u_0$ çözümünün $e^{\kappa r} r^{-1/(2\kappa)}$ gibi büyüdüğünü, dolayısıyla bu $\ell$ ile hiçbir özvektörün $-\kappa^2$ özdeğerini almadığını çıkarın. Schrödinger'in fiziksel birimlerine dönün ve düzeylerin $-m e^4/(2\hbar^2 n^2)$ olduğunu gösterin.
:::

::: exercise exr:schr-pauli1926 {level=4 source=pauli1926}
Pauli [@pauli1926] hidrojeni, Schrödinger ile aynı zamanda, matris mekaniğinde Runge ve Lenz vektörüyle çözdü. $L = x \times p$ olsun.

1. Klasik olarak, $H = |p|^2 - 1/|x|$ ve $\dot x = 2p$, $\dot p = -x/|x|^3$ Hamilton denklemleriyle, $A = 2 p \times L - x/|x|$'in her yörünge boyunca sabit olduğunu ve $|A|^2 = 4 H |L|^2 + 1$ olduğunu gösterin.
2. Kuantum mekaniğinde, $p = -i\nabla$ ve $A = p \times L - L \times p - x/|x|$ ile, Pauli $[H, A_j] = 0$, $A \cdot L = L \cdot A = 0$, $[L_j, A_k] = i \epsilon_{jkl} A_l$, $[A_j, A_k] = -4i H \epsilon_{jkl} L_l$ ve $|A|^2 = 4H(|L|^2 + 1) + 1$ bağıntılarını buldu. Bunları verilmiş kabul edin. $H$'nin $E < 0$ özdeğerli bir özuzayı üzerinde $M = A/(2\sqrt{-E})$, $K = (L + M)/2$ ve $N = (L - M)/2$ olsun. $K$ ve $N$'nin açısal momentumun komütasyon bağıntılarını sağladığını, birbiriyle değişmeli olduğunu ve $|K|^2 = |N|^2$ ve $4|K|^2 + 1 = -1/(4E)$ olduğunu gösterin.
3. $2j + 1$ boyutlu indirgenemez bir uzay üzerinde, $2j \in \{0, 1, 2, \ldots\}$ olmak üzere, $|K|^2 = j(j + 1)$ olduğunu kullanarak $n = 2j + 1$ ile $E = -1/(4n^2)$ elde edin. Özuzay $K$ ve $N$ için birlikte indirgenemezse, boyutunun $n^2$ olduğunu ve $L = K + N$'nin onu, @thm:schr-hydrogen teoremindeki gibi, $\ell = 0, \ldots, n - 1$ değerlerine parçaladığını gösterin.
:::

::: exercise exr:schr-compute-radial {level=2 compute=true}
`examples/N12/schrodinger` içindeki `RadialEigenvalues` ile, $(0, 200)$ üzerinde $0.01$ adımıyla, $\ell = 0, 1, 2, 3$ için radyal operatörlerin en küçük dört özdeğerini hesaplayın ve onları $n = k + \ell + 1$ olmak üzere $-1/(4n^2)$ ile karşılaştırın. Hangi değerlerin hatası $10^{-6}$'dan büyüktür ve neden? $n = 7$ düzeyi için $R$ ne kadar büyük olmalıdır?
:::

::: exercise exr:schr-lean-hermite {level=2 lean=true}
Mathlib'in `Polynomial.hermite n`'si, $He_{n+1} = x He_n - He_n'$ (`Polynomial.hermite_succ`) olan, olasılıkçıların $He_n$ Hermite polinomudur. $\mathbb{Z}$ üzerinde `hermite 3 = X ^ 3 - 3 * X` olduğunu Mathlib ile Lean'de ispatlayın. Sonra $n = 3$ için, $H_3 = 8x^3 - 12x$ ile, $H_n(x) = 2^{n/2} He_n(\sqrt2 \, x)$ olduğunu elle gösterin.
:::

## Konuşalım

- Salınıcı ve hidrojen kesin olarak çözülür, başka hemen hemen hiçbir şey çözülmez. Onları özel yapan nedir: merdiven mi, @exr:schr-pauli1926 alıştırmasındaki gizli simetri mi, yoksa başka bir şey mi?
- Hidrojenin spektrumu, operatörden çok önce, bir spektroskopun çizgilerinden geldi. @thm:schr-hydrogen teoreminin hangi kısımlarını bir deney görür, hangilerini, örneğin $n^2$ katlılığını, görmez?
- Proje: `RadialMatrix`'i değiştirerek $D = 10, 20, 50$ için perdelenmiş $-e^{-r/D}/r$ potansiyelinin düzeylerini hesaplayın ve $D$ azaldıkça büyük $n$'li düzeylerin spektrumdan ayrılışını izleyin. $-1/r$'nin yavaş azalmasını gerektiren @thm:mmax-coulomb-infinite ile karşılaştırın.
