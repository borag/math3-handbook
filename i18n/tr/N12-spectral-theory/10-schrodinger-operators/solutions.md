---
title: "Çözümler"
source: content/N12-spectral-theory/10-schrodinger-operators/solutions.md
source_hash: "5698d691"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:schr-opening
1. $\frac1{n^2}$ azalarak $0$'a yakınsar, dolayısıyla $\frac14 - \frac1{n^2}$ artarak $\frac14$'e yakınsar.
2. $E_n - E_1 = \frac14 \big( 1 - \frac1{n^2} \big)$'dir, dolayısıyla sayılar $n \ge 2$ için $1 - \frac1{n^2}$'dir.
:::

::: answer chk:schr-ladder
1. @eq:schr-ladder gereğince $a + a^* = \sqrt 2 \, x$'tir, dolayısıyla $a \varphi_n = \sqrt n \, \varphi_{n-1}$, $a^* \varphi_n = \sqrt{n+1} \, \varphi_{n+1}$ ile $x \varphi_n = (a \varphi_n + a^* \varphi_n)/\sqrt 2$'dir.
2. $a^* f = 0$, distribüsyonlar anlamında $f' = x f$ demektir, dolayısıyla $(e^{-x^2/2} f)' = 0$ ve $f = c \, e^{x^2/2}$'dir; bu, yalnızca $c = 0$ için $L^2$'dedir.
:::

::: answer chk:schr-mehler
1. Formül $x$ ve $y$'ye göre simetriktir. $x = 0$'da integral, $A = \frac{\cosh 2t}{2 \sinh 2t} + \frac12 = \frac{e^{2t}}{2 \sinh 2t}$ ile $(2\pi \sinh 2t)^{-1/2} \pi^{-1/4} \int e^{-A y^2} \, dy$'dir ve $\sqrt{\pi/A} = \sqrt{2\pi \sinh 2t} \, e^{-t}$'dir. Demek ki integral $e^{-t} \pi^{-1/4} = e^{-t} \varphi_0(0)$'dır.
2. $(\cosh 2t - 1)/\sinh 2t = \tanh t$ olduğundan $K_t(x, x) = (2\pi \sinh 2t)^{-1/2} e^{-x^2 \tanh t}$'dir ve $\tanh t > 0$'dır.
:::

::: answer chk:schr-ccr
1. $e^{isP}$, $(e^{isP} f)(x) = f(x + s)$ ötelemesidir, $e^{itQ}$ de $e^{itx}$ ile çarpmadır. $x = 0$'da sol taraf $(e^{itQ} \varphi_0)(s) = e^{its} \varphi_0(s)$, sağ taraf $e^{ist} (e^{isP} \varphi_0)(0) = e^{ist} \varphi_0(s)$'dir.
2. $\binom{N}{0} = 1$'dir: @cor:schr-oscillator-spectrum sonucundaki gibi, her özdeğer basittir.
:::

::: answer chk:schr-radial
1. $\Delta (x_1 + i x_2)^\ell = \ell(\ell - 1)(x_1 + i x_2)^{\ell - 2} (1 + i^2) = 0$'dır.
2. $u'' = (-1 + r/4) e^{-r/2}$'dir, dolayısıyla $\tau_0 u = -u'' - u/r = -\frac r4 e^{-r/2} = -\frac14 u$'dur. $Y = 1 \in \mathcal{H}_0$ ile @eq:schr-radial, $(-\Delta - 1/|x|) e^{-|x|/2} = -\frac14 e^{-|x|/2}$ verir.
:::

::: answer chk:schr-hydrogen
1. $-\frac1{16}$ özdeğeri için $n = 2$'dir, $\ell$'li bir bileşen ise $n \ge \ell + 1 = 3$ gerektirir. Adım 4'te $\ell \ge n$ olan katsayılar sıfırdır.
2. $-\frac94$'tür; temel durum $e^{-3|x|/2} = \psi_0(3x)$'tir. $3$ ile genleşme, $3$ olan ortalama yarıçapı $3$'e böler, dolayısıyla ortalama yarıçap $1$'dir.
:::

::: answer chk:schr-virial
1. $Y$, $x_3/r$ ile orantılı olmak üzere $\psi = r^{-1} u_{21} Y$'dir, dolayısıyla $\langle 1/r \rangle = \int_0^\infty r^3 e^{-r/2} \, dr / 768 = 96/768 = \frac18$'dir. Burada $x \cdot \nabla V = 1/r$'dir, dolayısıyla @eq:schr-virial eşitliğinin sağ tarafı $\frac18$, sol tarafı $2T = -2E = \frac18$'dir.
2. $|x|^2$, $2$ dereceli homojendir, dolayısıyla $\beta = -2$, $(0, \frac32)$'de değildir ve $|x|^2$, $L^2 + L^\infty$'da değildir. Gerçekten, bütün özdeğerleri pozitiftir.
:::

::: answer chk:schr-stability
1. $-\Delta = \frac12 (-\Delta) + \frac12 (-\Delta)$ yazın. O zaman $Z = 2$ ile @eq:schr-stability gereğince $\frac12 (-\Delta) - \frac{1}{|x|} = \frac12 \big( -\Delta - \frac{2}{|x|} \big) \ge -\frac12$'dir ve aynısı, bir ötelemeden sonra, $\frac12 (-\Delta) - \frac{1}{|x - y|}$ için geçerlidir. Demek ki operatör en az $-1$'dir.
2. $\int_{|x| > 1} |x|^{-5\beta/2} \, dx = 4\pi \int_1^\infty r^{2 - 5\beta/2} \, dr$ ancak ve ancak $\beta > \frac65$ ise sonludur.
:::

::: answer chk:schr-computing
1. $u_{n\ell}$ fonksiyonu $n^2$ mertebesinden yarıçaplarda yaşar (@exr:schr-mean-values içindeki ortalama yarıçap $n(2n + 1)$'dir) ve ötesinde $e^{-r/(2n)}$ gibi azalır. Duvarda sabit bir göreli hata, $n^2$ mertebesinden bir $R$ gerektirir.
2. $\varphi_0(1) = \pi^{-1/4} e^{-1/2} \approx 0.4556$, $\varphi_1(1) = \sqrt 2 \, \varphi_0(1) \approx 0.6443$ ve $\varphi_2(1) = (\sqrt 2 \, \varphi_1(1) - \varphi_0(1))/\sqrt 2 = \varphi_0(1)/\sqrt 2 \approx 0.3221$'dir; bu da $\frac{2 - 1}{\sqrt 2 \, \pi^{1/4}} e^{-1/2}$'dir.
:::

::: answer chk:schr-link-n9
1. $x_1 x_2 = r^2 Y$ ve $\Delta(r^2 Y) = (2 + 4) Y + \Delta_S Y = 0$'dır, dolayısıyla $-\Delta_S Y = 6 Y$'dir.
2. $u_{32} = r^3 e^{-r/6}$'dır ve $r^2$ çarpı $x_3/r$'deki Legendre polinomu $(3x_3^2 - |x|^2)/2$'dir. Demek ki özvektör, bir sabit çarpan farkıyla, $(3x_3^2 - |x|^2) e^{-|x|/6}$'dır.
:::

::: solution exr:schr-commutator
$iP = \frac{d}{dx}$ olduğundan $(Q \pm iP)/\sqrt 2 = (x \pm \frac{d}{dx})/\sqrt 2$'dir. O zaman
$$ [a, a^*] = \tfrac12 [Q + iP, Q - iP] = \tfrac12 \big( -i[Q, P] + i[P, Q] \big) = \tfrac12 (1 + 1) = 1 , $$
ve $2 a^* a = (Q - iP)(Q + iP) = Q^2 + P^2 + i[Q, P] = Q^2 + P^2 - 1$'dir.
:::

::: solution exr:schr-phi-two
$e = e^{-x^2/2}$ ile $(x - \frac{d}{dx})((2x^2 - 1) e) = (4x^3 - 6x) e$'dir, dolayısıyla $\varphi_3 = \frac{(4x^3 - 6x) e}{\sqrt 3 \cdot \sqrt 2 \cdot \sqrt 2 \, \pi^{1/4}} = \frac{2x^3 - 3x}{\sqrt 3 \, \pi^{1/4}} e$'dir. @eq:schr-hermite aynısını, $(48\sqrt\pi)^{-1/2} (8x^3 - 12x) e$'yi verir. Sonra $(x + \frac{d}{dx})((2x^2 - 1) e) = 4x e$'dir, dolayısıyla $a \varphi_2 = \frac{2x}{\pi^{1/4}} e = \sqrt 2 \, \varphi_1$'dir. $f = (2x^2 - 1) e$ için $f'' = (2x^4 - 11x^2 + 5) e$ ve $-f'' + x^2 f = (10x^2 - 5) e = 5f$'dir. $\int x^2 e^{-x^2} = \frac{\sqrt\pi}{2}$ ve $\int x^4 e^{-x^2} = \frac{3\sqrt\pi}{4}$ ile $\lVert \varphi_2 \rVert^2 = \frac{1}{2\sqrt\pi} (3\sqrt\pi - 2\sqrt\pi + \sqrt\pi) = 1$ ve $\langle \varphi_0, \varphi_2 \rangle \propto \int (2x^2 - 1) e^{-x^2} \, dx = 0$'dır.
:::

::: solution exr:schr-planar-degeneracy
$n = 2$ ile @eq:schr-oscillator-multiplicity gereğince katlılık $\binom{N + 1}{1} = N + 1$'dir: $k_1 = 0, \ldots, N$ ve $k_2 = N - k_1$. $N = 2$ için özvektörler $\varphi_2(x_1) \varphi_0(x_2) = \frac{2x_1^2 - 1}{\sqrt{2\pi}} e^{-|x|^2/2}$, $\varphi_1(x_1) \varphi_1(x_2) = \frac{2 x_1 x_2}{\sqrt\pi} e^{-|x|^2/2}$ ve $\varphi_0(x_1) \varphi_2(x_2) = \frac{2x_2^2 - 1}{\sqrt{2\pi}} e^{-|x|^2/2}$'dir.
:::

::: solution exr:schr-helium-ion
$\ell = 0$ ve $g = e^{-r}$ ile @eq:schr-product gereğince $\Delta e^{-r} = (1 - 2/r) e^{-r}$'dir, dolayısıyla $-\Delta f - 2f/r = -f$'dir. Sınır için $f \in C_c^\infty(\mathbb{R}^3)$ ve $f = e^{-r} g$ olsun. O zaman $|\nabla f|^2 = e^{-2r} (|\nabla g|^2 - \frac{x}{r} \cdot \nabla |g|^2 + |g|^2)$'dir. $F = e^{-2r} x/r$, $\operatorname{div} F = e^{-2r} (2/r - 2)$ ve @prop:schr-ground-state içindeki kesme fonksiyonuyla
$$ \lVert \nabla f \rVert^2 = \int e^{-2r} |\nabla g|^2 \, dx + \int \Big( \frac2r - 2 \Big) |f|^2 \, dx + \lVert f \rVert^2 , $$
dolayısıyla $\langle f, (-\Delta - 2/|x|) f \rangle = \int e^{-2r} |\nabla g|^2 \, dx - \lVert f \rVert^2 \ge -\lVert f \rVert^2$'dir. Kesme fonksiyonuyla yapılan akıl yürütme gereğince $e^{-r}$ bir özvektördür, dolayısıyla alt uç $-1$'dir. Bu, ölçeklemenin söylediği gibi, $e^{-Zr/2}$ temel durumuyla, $Z = 2$ için $-Z^2/4$'tür.
:::

::: solution exr:schr-mehler-trace
$e^{-t \bar H}$, $\varphi_n$ tabanında, $e^{-(2n+1)t} \to 0$ pozitif özdeğerleriyle köşegendir, dolayısıyla kompakt ve pozitiftir ve tekil değerleri bu özdeğerlerdir. Toplamları $e^{-t} \sum_n e^{-2nt} = \frac{e^{-t}}{1 - e^{-2t}} = \frac{1}{2 \sinh t}$'dir, dolayısıyla $e^{-t \bar H}$ iz sınıfındandır ve izi budur. Öte yandan @chk:schr-mehler gereğince $K_t(x, x) = (2\pi \sinh 2t)^{-1/2} e^{-x^2 \tanh t}$'dir, dolayısıyla
$$ \int K_t(x, x) \, dx = \frac{1}{\sqrt{2\pi \sinh 2t}} \sqrt{\frac{\pi}{\tanh t}} = \frac{1}{\sqrt{4 \sinh t \cosh t \cdot \sinh t/\cosh t}} = \frac{1}{2 \sinh t} . $$
:::

::: solution exr:schr-oscillator-n
*Taban.* Fubini teoremi gereğince $\varphi_k$'ler ortonormaldir. Tamlık için $n$ üzerinden tümevarım kullanın. $f \in L^2(\mathbb{R}^n)$ bütün $\varphi_k$'lere ortogonal olsun ve $j \ge 0$ için, $x' \in \mathbb{R}^{n-1}$'de $F_j(x') = \int f(x', x_n) \varphi_j(x_n) \, dx_n$ olsun. Fubini teoremi ve hemen her $x'$ için $x_n$'ye göre Parseval özdeşliği gereğince $\sum_j \lVert F_j \rVert^2 = \lVert f \rVert^2$'dir. Her $F_j$, $\mathbb{R}^{n-1}$ üzerindeki bütün $\varphi_{k'}$'lere ortogonaldir, dolayısıyla tümevarımla $F_j = 0$ ve $f = 0$'dır.

*Kapanış.* $\{ u : \sum_k (2|k| + n)^2 |\langle \varphi_k, u \rangle|^2 < \infty \}$ üzerinde $\Lambda u = \sum_k (2|k| + n) \langle \varphi_k, u \rangle \varphi_k$ olsun; bu, öz-eşlenik bir operatördür. $f \in \mathcal{S}(\mathbb{R}^n)$ için $\langle \varphi_k, H f \rangle = \langle H \varphi_k, f \rangle = (2|k| + n) \langle \varphi_k, f \rangle$'dir, dolayısıyla $H \subset \Lambda$ ve $\bar H \subset \Lambda$'dır. $\varphi_k$'lerin sonlu toplamları $\mathcal{S}(\mathbb{R}^n)$'dedir ve $u \in D(\Lambda)$'nın kısmi toplamları, $\Lambda$'nın grafik normunda $u$'ya yakınsar. Demek ki $\Lambda \subset \bar H$ ve $\bar H = \Lambda$'dır. Spektrumu $\{ 2N + n \}$ kapalı kümesidir.

*Sayım.* $|k| = N$ olan $k$'ler, $N$ topu $n$ kutuya koymanın yollarıdır; bunların sayısı $\binom{N + n - 1}{n - 1}$'dir: $N + n - 1$ yer arasından $n - 1$ duvarın yerlerini seçin.
:::

::: solution exr:schr-heisenberg
$x = (a + a^*)/\sqrt 2$ ve $\frac{d}{dx} = (a - a^*)/\sqrt 2$'dir. Demek ki $x \varphi_n = (\sqrt n \, \varphi_{n-1} + \sqrt{n+1} \, \varphi_{n+1})/\sqrt 2$ ve $\varphi_n' = (\sqrt n \, \varphi_{n-1} - \sqrt{n+1} \, \varphi_{n+1})/\sqrt 2$'dir; ikisinin de normunun karesi $\frac{n + (n + 1)}{2} = n + \frac12$'dir. Çarpım $(n + \frac12)^2 \ge \frac14$'tür ve eşitlik yalnızca $n = 0$ için sağlanır. @thm:uncp-heisenberg teoreminin Fourier dönüşümüyle $\hat{f'}(\xi) = 2\pi i \xi \hat f(\xi)$'dir, dolayısıyla $\lVert f' \rVert = 2\pi \lVert \xi \hat f \rVert$'dir ve @thm:uncp-heisenberg, yani $\lVert x f \rVert \lVert \xi \hat f \rVert \ge \frac{1}{4\pi} \lVert f \rVert^2$, birim $f$ için $\lVert x f \rVert \lVert f' \rVert \ge \frac12$ olur. Eşitlik Gauss fonksiyonları için sağlanır ve $\varphi_0$ bunlardan biridir.
:::

::: solution exr:schr-harmonic-dimension
$\Delta' = \partial_1^2 + \partial_2^2$ ile $\Delta p = \sum_k \big( x_3^k \Delta' p_k + k(k - 1) x_3^{k-2} p_k \big)$'dir. $x_3^k$'nin katsayısı $\Delta' p_k + (k + 2)(k + 1) p_{k+2}$'dir, dolayısıyla $\Delta p = 0$ ancak ve ancak indirgeme bağıntısı geçerliyse doğrudur. $p_0$ ve $p_1$ verildiğinde bağıntı, $\ell - k$ dereceli homojen bütün $p_k$'leri tanımlar; $\Delta'$, derecesi en çok $1$ olan polinomları sıfırladığından, $k > \ell$ için $0$ verir. Demek ki $p \mapsto (p_0, p_1)$, $h_\ell$'den, boyutu $(\ell + 1) + \ell = 2\ell + 1$ olan bir uzaya birebir örten bir dönüşümdür ($\ell = 0$ için $p_1$ yoktur ve boyut $1$'dir).
:::

::: solution exr:schr-ground-state
$\Phi = r^{\ell + 1} e^{-\kappa r}$ olsun, dolayısıyla $u = \Phi v$'dir. O zaman $u'^2 = \Phi^2 v'^2 + \Phi \Phi' (v^2)' + \Phi'^2 v^2$'dir ve bir kısmi integrasyon $\int u'^2 = \int \Phi^2 v'^2 - \int (\Phi''/\Phi) u^2$ verir. Burada
$$ \frac{\Phi''}{\Phi} = \Big( \frac{\ell + 1}{r} - \kappa \Big)^2 - \frac{\ell + 1}{r^2} = \frac{\ell(\ell + 1)}{r^2} - \frac{2\kappa(\ell + 1)}{r} + \kappa^2 , $$
ve $2\kappa(\ell + 1) = 1$'dir; bu, özdeşliği verir. Demek ki form en az $-\kappa^2 \lVert u \rVert^2$'dir. $[0, 1]$ üzerinde $\eta = 1$ ve $[2, \infty)$ üzerinde $0$ olmak üzere $v = \eta(r/R)(1 - \eta(r/\varepsilon))$ alın. O zaman $\int \Phi^2 v'^2 \le C(\varepsilon^{2\ell + 1} + R^{2\ell + 1} e^{-2\kappa R}) \to 0$'dır, dolayısıyla alt uç $-\kappa^2$'dir. $u_{\ell m} \in C_c^\infty(0, \infty)$ olan, sonlu bir $f = \sum_{\ell, m} r^{-1} u_{\ell m} Y_{\ell m}$ toplamı için @prop:schr-radial-reduction, $\langle f, H f \rangle = \sum \langle u_{\ell m}, \tau_\ell u_{\ell m} \rangle$ verir. $\tau_\ell$ gerçek olduğundan gerçek ve sanal kısımlar toplanır ve toplam en az $-\sum_{\ell, m} \frac{1}{4(\ell + 1)^2} \lVert u_{\ell m} \rVert^2 \ge -\frac14 \lVert f \rVert^2$'dir.
:::

::: solution exr:schr-laguerre
1. $\kappa = \frac{1}{2n}$ ve $s = r/n$ ile Adım 2'nin denklemi $s v'' + (2\ell + 2 - s) v' + (n - \ell - 1) v = 0$ olur; bu, $\alpha = 2\ell + 1$ ve $k = n - \ell - 1$ ile Laguerre denklemidir. Polinom çözümlerini, Adım 2'deki gibi, sabit terim belirler, dolayısıyla $v_{n\ell}(r) = L_{n - \ell - 1}^{(2\ell + 1)}(r/n) / \binom{n + \ell}{n - \ell - 1}$'dir.
2. $\int_0^\infty r^m e^{-cr} \, dr = m!/c^{m+1}$'den:
$$ u_{20} = \tfrac14 r (1 - \tfrac r4) e^{-r/4} , \quad u_{21} = \tfrac{1}{16\sqrt 3} r^2 e^{-r/4} , $$
$$ u_{30} = \tfrac{1}{3\sqrt 6} r (1 - \tfrac r3 + \tfrac{r^2}{54}) e^{-r/6} , \quad u_{31} = \tfrac{1}{27\sqrt 3} r^2 (1 - \tfrac{r}{12}) e^{-r/6} , \quad u_{32} = \tfrac{1}{324\sqrt{15}} r^3 e^{-r/6} . $$
Ortogonallik için $(1 - \frac r4)(1 - \frac r3 + \frac{r^2}{54}) = 1 - \frac{7r}{12} + \frac{11 r^2}{108} - \frac{r^3}{216}$'dır ve $q = \frac{12}{5}$ ile $\int_0^\infty r^2 (\cdots) e^{-5r/12} \, dr = q^3 (2 - \frac72 q + \frac{22}{9} q^2 - \frac59 q^3) = q^3 (2 - 8.4 + 14.08 - 7.68) = 0$'dır.
3. $u_{30}$, $r^2 - 18r + 54 = 0$ olan yerde, yani $r = 9 \pm 3\sqrt 3 \approx 3.80$ ve $14.20$'de, $u_{31}$ ise $r = 12$'de sıfırdır. Bunlar @fig:schr-hydrogen içindeki (b) panelindeki sıfırlardır.
:::

::: solution exr:schr-mean-values
1. $J_m = \int_0^\infty r^m e^{-r/n} \, dr = m! \, n^{m+1}$ olsun. O zaman $\langle r \rangle = J_{2n+1}/J_{2n} = n(2n + 1)$ ve $\langle 1/r \rangle = J_{2n-1}/J_{2n} = 1/(2n^2)$'dir. Virial teoremi de aynısını, $\langle V \rangle = 2E = -1/(2n^2)$'yi verir.
2. $\langle r^2 \rangle = J_{2n+2}/J_{2n} = (2n + 1)(2n + 2) n^2$'dir, dolayısıyla varyans $n^2 (2n + 1)$'dir ve göreli yayılım $1/\sqrt{2n + 1} \to 0$'dır. Durum $2n^2$ yarıçapının yakınında yoğunlaşır ve en büyük $\ell$ ile dairesel bir yörüngeye benzer; bu, Bohr modelinin, yarıçapı $2$ Bohr yarıçapının $n^2$ katı olan yörüngesidir.
:::

::: solution exr:schr-oscillator-virial
1. $\Delta(x \cdot \nabla f) = 2\Delta f + x \cdot \nabla \Delta f$'dir, dolayısıyla $[\Delta, x \cdot \nabla] = 2\Delta$ ve $[-\Delta, A] = -2\Delta$'dır. Ayrıca $|x|^2 x \cdot \nabla f - x \cdot \nabla (|x|^2 f) = -2|x|^2 f$'dir.
2. @prop:schr-oscillator-n gereğince $2N + n$'nin özuzayını, $\mathcal{S}(\mathbb{R}^n)$'de olan, $|k| = N$'li $\varphi_k$'ler gerer. $H$, $\mathcal{S}$ üzerinde simetrik ve $A \psi \in \mathcal{S}$ olduğundan $\langle \psi, H A \psi \rangle - \langle \psi, A H \psi \rangle = \lambda \langle \psi, A\psi \rangle - \lambda \langle \psi, A \psi \rangle = 0$'dır. 1. madde gereğince $[H, A] = 2(-\Delta) - 2|x|^2$'dir, dolayısıyla $\lVert \nabla \psi \rVert^2 = \lVert |x| \psi \rVert^2$'dir.
3. @prop:ston-dilation önermesinin 2. maddesi gereğince $\theta = 0$'da $\frac{d}{d\theta} U(\theta) \psi = A \psi$'dir ve $A$, $\mathcal{S}$ üzerinde çarpık simetriktir. Demek ki $\theta = 0$'da $\frac{d}{d\theta} \langle \psi_\theta, H \psi_\theta \rangle = 2 \lambda \operatorname{Re} \langle \psi, A \psi \rangle = 0$'dır, oysa $E'(1) = 2T - 2\langle \psi, |x|^2 \psi \rangle$'dir.
:::

::: solution exr:schr-planar-oscillator
1. $\mu = |m|$, $f = e^{im\theta} R(r)$ ve $\Phi = r^\mu e^{-r^2/2}$ ile $R = \Phi w$ olsun. O zaman $H f = e^{im\theta} (-R'' - R'/r + (\mu^2/r^2 + r^2) R)$'dir ve $\Phi'/\Phi = \mu/r - r$ ile bir hesap şunu verir:
$$ -R'' - \frac{R'}{r} + \Big( \frac{\mu^2}{r^2} + r^2 \Big) R = \Phi \Big( -w'' - \Big( \frac{2\mu + 1}{r} - 2r \Big) w' + (2\mu + 2) w \Big) . $$
$w(r) = y(r^2)$ ve $s = r^2$ ile parantezin içi, $y = L_k^{(\mu)}$ için $-4(s y'' + (\mu + 1 - s) y') + (2\mu + 2) y = (4k + 2\mu + 2) y$'dir. Ayrıca $f = (x_1 \pm i x_2)^\mu L_k^{(\mu)}(|x|^2) e^{-|x|^2/2}$, $\mathcal{S}(\mathbb{R}^2)$'dedir.
2. $2(2k + |m| + 1) = 2N + 2$, $2k + |m| = N$ demektir, dolayısıyla $m \in \{ -N, -N + 2, \ldots, N \}$'dir; bu, her biri tek bir $k$ ile, $N + 1$ değerdir. Farklı $m$'li fonksiyonlar ortogonaldir, dolayısıyla bunlar $N + 1$ ortogonal özvektördür, @exr:schr-planar-degeneracy alıştırmasının saydığı kadardır ve özuzayın bir tabanını oluştururlar.
3. $\partial_\theta = x_1 \partial_2 - x_2 \partial_1$, doğrudan bir hesap gereğince ya da dönmeler ikisini de koruduğundan, $\Delta$ ile ve $|x|^2$ ile değişmelidir ve $-i\partial_\theta f = m f$'dir.
:::

::: solution exr:schr-explicit-bound
1. $V_2 = 0$ ile sınır $-N^4/(64\pi^2 \alpha^3 (1 - \alpha))$'dır. $\alpha^3 (1 - \alpha)$ fonksiyonu en büyük değeri olan $\frac{27}{256}$'yı $\alpha = \frac34$'te alır ve bu $-\frac{256 N^4}{64 \cdot 27 \pi^2} = -\frac{4N^4}{27\pi^2}$ verir.
2. $\lVert V_Z \rVert_2^4 = (4\pi Z^2)^2 = 16\pi^2 Z^4$'tür, dolayısıyla 1. madde $-\frac{64 Z^4}{27}$ verir. Ayrıca $-\Delta + V_Z \ge -\Delta - Z/|x| \ge -Z^2/4$'tür.
3. $\frac{64 Z^4}{27} < \frac{Z^2}{4}$ ancak ve ancak $Z < \sqrt{27}/16 \approx 0.325$ ise doğrudur. Büyük $Z$ için $-\Delta + V_Z$'nin temel durumu, $V_Z$'nin Coulomb potansiyeli olduğu birim yuvarın içinde, $1/Z$ ölçeğindedir, dolayısıyla alt uç $-Z^2/4$'e yakındır. Yalnızca $\lVert V \rVert_2$'ye bağlı bir sınır, ölçekleme gereğince $\lVert V \rVert_2^4$ mertebesinden olmak zorundadır ve bu da $Z^4$'tür.
:::

::: solution exr:schr-schrodinger1926a
1. Desteği kompakt ve $0$'dan uzakta olan bir $\eta$ test fonksiyonu için $\int (|\nabla(\psi + \varepsilon\eta)|^2 - |\psi + \varepsilon\eta|^2/r - E|\psi + \varepsilon\eta|^2)$'nin $\varepsilon = 0$'daki türevi $2 \operatorname{Re} \int (-\Delta \bar\psi - \bar\psi/r - E\bar\psi) \eta$'dır. Bu, $\eta$ ve $i\eta$ için sıfırdır, dolayısıyla $-\Delta \psi - \psi/r = E\psi$'dir.
2. $\frac{d}{dr} = 2\kappa \frac{d}{dz}$ ve $r = z/(2\kappa)$ ile denklem $2\kappa (z v'' + (2\ell + 2 - z) v') + (1 - 2\kappa(\ell + 1)) v = 0$ olur; $2\kappa$'ya bölün.
3. İntegralin altında $z t^2 + (b - z) t - a = -(z t(1 - t) + a - bt)$ ve $\frac{d}{dt} \big( e^{zt} t^a (1 - t)^{b-a} \big) = e^{zt} t^{a-1} (1 - t)^{b-a-1} (z t(1 - t) + a - bt)$'dir. Demek ki $a > 0$ ve $b - a > 0$ olduğundan $z w'' + (b - z) w' - a w = -[e^{zt} t^a (1 - t)^{b-a}]_0^1 = 0$'dır. Ayrıca $w(0) = \int_0^1 t^{a-1} (1 - t)^{b-a-1} \, dt > 0$'dır. $t = 1 - \sigma/z$ ile
$$ w(z) = e^z z^{a-b} \int_0^z e^{-\sigma} \sigma^{b-a-1} (1 - \sigma/z)^{a-1} \, d\sigma . $$
$[0, z/2]$ üzerinde son çarpan iki sabit arasındadır ve $1$'e yakınsar, dolayısıyla baskın yakınsaklık gereğince o kısım $\Gamma(b - a)$'ya yakınsar. $[z/2, z]$ üzerindeki kısım en çok $e^{-z/2}$ çarpı $z$'nin bir kuvvetidir ve $0$'a yakınsar.
4. $a > 0$, $\kappa > 1/(2\ell + 2)$ demektir. O zaman $r^{\ell+1} e^{-\kappa r} w(2\kappa r)$, $0$'da $O(r^{\ell+1})$ olan bir çözümdür, dolayısıyla Adım 2 gereğince $C \ne 0$ ile $C u_0$'dır ve $\ell + 1 + a - b = -1/(2\kappa)$ olmak üzere $\Gamma(b - a) (2\kappa)^{a-b} e^{\kappa r} r^{\ell + 1 + a - b}$ gibi davranır. Demek ki $u_0 \notin L^2$'dir. Fiziksel birimlerde, $\rho = \hbar^2/(2me^2)$ ile $x = \rho y$ olsun. O zaman $-\frac{\hbar^2}{2m} \Delta_x - \frac{e^2}{|x|} = \frac{e^2}{\rho} \big( -\Delta_y - \frac{1}{|y|} \big)$'dir ve genleşme, çarpan farkıyla, üniterdir, dolayısıyla düzeyler $\frac{2me^4}{\hbar^2} \cdot \big( -\frac{1}{4n^2} \big) = -\frac{m e^4}{2\hbar^2 n^2}$'dir.
:::

::: solution exr:schr-pauli1926
1. Kuvvet merkezcil olduğundan $L$ sabittir. O zaman $\frac{d}{dt} (2 p \times L) = -\frac{2}{r^3} x \times (x \times p) = \frac{2p}{r} - \frac{2x (x \cdot p)}{r^3}$ ve $\dot x = 2p$ olduğundan $\frac{d}{dt} \frac{x}{r} = \frac{2p}{r} - \frac{2x(x \cdot p)}{r^3}$'tür. Demek ki $\dot A = 0$'dır. $p \perp L$ ve $(p \times L) \cdot x = L \cdot (x \times p) = |L|^2$ olduğundan $|A|^2 = 4|p|^2 |L|^2 - 4|L|^2/r + 1 = 4H|L|^2 + 1$'dir.
2. $M$, $H$ ile değişmelidir, dolayısıyla özuzay üzerinde, $[L_j, M_k] = i\epsilon_{jkl} M_l$ ve $[M_j, M_k] = -4iE \epsilon_{jkl} L_l/(-4E) = i \epsilon_{jkl} L_l$ ile etki eder. O hâlde $[K_j, K_k] = \frac14 i \epsilon_{jkl} (L_l + M_l + M_l + L_l) = i \epsilon_{jkl} K_l$'dir, $N$ için de aynısı geçerlidir ve $[K_j, N_k] = \frac14 i\epsilon_{jkl}(L_l - M_l + M_l - L_l) = 0$'dır. Sonra $|K|^2 - |N|^2 = \frac12 (L \cdot M + M \cdot L) = 0$ ve $|K|^2 + |N|^2 = \frac12 (|L|^2 + |M|^2)$'dir. $|A|^2 = 4E(|L|^2 + 1) + 1$'den $|M|^2 = -|L|^2 - 1 - \frac{1}{4E}$ elde edilir. Demek ki $2|K|^2 = \frac12 (-1 - \frac{1}{4E})$, yani $4|K|^2 + 1 = -\frac{1}{4E}$'dir.
3. İndirgenemez bir parça üzerinde $4j(j + 1) + 1 = (2j + 1)^2 = -1/(4E)$'dir, dolayısıyla $n = 2j + 1$ ile $E = -1/(4n^2)$'dir ve @thm:schr-hydrogen gereğince her pozitif $n$ tam sayısı ortaya çıkar. Aynı $j$ ile değişmeli iki açısal momentum, $(2j + 1)^2 = n^2$ boyutlu bir uzay üzerinde indirgenemez biçimde etki eder. Açısal momentumları toplama kuralı gereğince $L = K + N$ onu, her biri bir kez olmak üzere, $\ell = 0, 1, \ldots, 2j = n - 1$ değerlerine parçalar ve $\sum_{\ell < n} (2\ell + 1) = n^2$'dir.
:::

::: solution exr:schr-compute-radial
$h = 0.01$ ve $R = 200$ ile $\ell \le 2$ ve $n \le 4$ için olan değerler @sec:schr-computing kısmındaki tablodadır. Ötekiler şunlardır:

| $\ell$ | $n$ | hesaplanan | hata |
| --- | --- | --- | --- |
| $1$ | $5$ | $-0.0099999938$ | $6 \cdot 10^{-9}$ |
| $2$ | $5$ | $-0.0099999951$ | $5 \cdot 10^{-9}$ |
| $2$ | $6$ | $-0.0069385999$ | $5.8 \cdot 10^{-6}$ |
| $3$ | $4$ | $-0.0156250002$ | $-2 \cdot 10^{-10}$ |
| $3$ | $5$ | $-0.0099999982$ | $2 \cdot 10^{-9}$ |
| $3$ | $6$ | $-0.0069413306$ | $3.1 \cdot 10^{-6}$ |
| $3$ | $7$ | $-0.0049424733$ | $1.6 \cdot 10^{-4}$ |

$\ell = 0$, $n = 1$ için olan değerin hatası, fark bölümünün $h^2/64$ hatası olan $1.6 \cdot 10^{-6}$'dır. $n = 6$ ve $7$ için olan değerler duvar yüzünden fazla büyüktür: $r^n e^{-r/(2n)}$ en büyük değerini $r = 2n^2$'de alır ve $r = 200$'de hâlâ $n = 6$ için maksimumunun yaklaşık $\%1$'i, $n = 7$ için $\%10$'udur. $R = 300$ ile $n = 7$'nin hatası $1.3 \cdot 10^{-7}$'ye, $R = 400$ ile $2 \cdot 10^{-10}$'a iner.
:::

::: solution exr:schr-lean-hermite
```lean
import Mathlib

open Polynomial

theorem hermite_three : hermite 3 = X ^ 3 - 3 * X := by
  rw [hermite_succ, hermite_succ, hermite_one]
  simp only [derivative_sub, derivative_mul, derivative_X, derivative_one]
  ring
```

`hermite_succ`, `hermite 3`'ü iki kez, `hermite 1 = X`'e kadar açar, `derivative` lemmaları yol üzerindeki türevleri hesaplar ve `ring` terimleri toplar. Elle, $He_1 = x$, $He_2 = x^2 - 1$ ve $He_3 = x(x^2 - 1) - 2x = x^3 - 3x$'tir. O zaman $2^{3/2} He_3(\sqrt 2 \, x) = 2^{3/2} (2\sqrt 2 \, x^3 - 3\sqrt 2 \, x) = 8x^3 - 12x = H_3(x)$'tir.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
