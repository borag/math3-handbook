---
title: "Çözümler"
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/solutions.md
source_hash: "bdbc22e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spub-opening
1. $\lVert A u_a \rVert^2 = \int 16\pi^4 \xi^4 a^{-2} e^{-2\pi \xi^2/a^2} \, d\xi$ ve $\lVert u_a \rVert^2 = \int a^{-2} e^{-2\pi \xi^2/a^2} \, d\xi$'dir. Oran, varyansı $\sigma^2 = a^2/4\pi$ olan merkezlenmiş bir normal dağılımın $3\sigma^4 = 3a^4/16\pi^2$ olan dördüncü momentinin $16\pi^4$ katıdır. Demek ki oran $3\pi^2 a^4$'tür ve $a$'ya göre sınırsızdır.
2. Görüntü, $\{ 4\pi^2 \xi^2 \le 4\pi^2 \} = [-1, 1]$ dışında hemen her yerde $\hat u = 0$ olan $u \in L^2(\mathbb{R})$'lerden oluşur. $e^{-\pi x^2}$'nin $e^{-\pi \xi^2}$ dönüşümü $[-1, 1]$ dışında pozitiftir, dolayısıyla $e^{-\pi x^2}$ görüntüde değildir.
:::

::: answer chk:spub-integrals
1. Burada $\mu_x = \sum_n |x_n|^2 \delta_n$'dir, dolayısıyla $D_f = \{ x : \sum_n n^4 |x_n|^2 < \infty \}$ ve $I(f) x = \sum_n n^2 x_n \delta_n$ olur.
2. $|f| \le M$ ise $\int |f|^2 \, d\mu_x \le M^2 \lVert x \rVert^2$'dir, dolayısıyla $D_f = \mathcal{H}$ olur. $n \ge M$ için $f_n = f$'dir, dolayısıyla $I(f) = I(f_n)$, @prop:spbd-pvm-integral önermesindeki sınırlı integraldir.
:::

::: answer chk:spub-theorem
1. $\varphi(\sqrt 3) = (\sqrt 3 - i)^2 / 4 = (1 - \sqrt 3 i)/2 = e^{-i\pi/3}$'tür. $w = e^{i\theta}$ için $\frac{1 + w}{1 - w} = \frac{e^{-i\theta/2} + e^{i\theta/2}}{e^{-i\theta/2} - e^{i\theta/2}} = \frac{2 \cos(\theta/2)}{-2i \sin(\theta/2)}$'dir, dolayısıyla $\psi(e^{i\theta}) = -\cot(\theta/2)$ olur; bu gerçektir.
2. $A$ sınırlıdır, $\sigma(A) = \{ -1, 1 \}$'dir ve $\varphi(1) = (1 - i)/(1 + i) = -i$, $\varphi(-1) = i$'dir. Demek ki $F(\{ -i \})$, $\ker(A - 1)$ üzerine $\frac12 (I + A)$ izdüşümüdür, $F(\{ i \}) = \frac12 (I - A)$'dır ve $E(\{ 1 \}) = \frac12 (I + A)$, $E(\{ -1 \}) = \frac12 (I - A)$ olur.
:::

::: answer chk:spub-multiplication
1. @ex:spub-multiplication-pvm ve @eq:spub-unitary-invariance gereğince $E_P(\Omega)$, $\chi_\Omega(2\pi\xi)$ çarpanıdır, dolayısıyla $E_P([0, 2\pi])$, $\chi_{[0, 1]}(\xi)$ çarpanıdır. $e^{isP}$ operatörü $e^{2\pi i s \xi}$ çarpanıdır ve $u(\cdot + s)$'nin dönüşümü $e^{2\pi i s \xi} \hat u(\xi)$ olduğundan $(e^{isP} u)(x) = u(x + s)$ olur.
2. $E$'nin desteği $\{ 0 \}$'dır, dolayısıyla her $x$ için $\mu_x$, $\{ 0 \}$ üzerinde taşınır. O zaman $\int \lambda^2 \, d\mu_x = 0$'dır, dolayısıyla $D(A) = \mathcal{H}$ ve $A x = 0$ olur.
:::

::: answer chk:spub-commuting
1. @lem:spub-image gereğince $f(A) = \int t \, d(f_* E_A)(t)$'dir, dolayısıyla @thm:spub-spectral teoremindeki teklik gereğince $f(A)$'nın izdüşümleri $E_A(f^{-1}(\Omega))$'lardır. $E_A(\Omega_1) E_A(\Omega_2) = E_A(\Omega_1 \cap \Omega_2)$ olduğundan bunlar bütün $E_A(\Omega')$'lerle değişmelidir.
2. $e^{is\lambda}$ basit fonksiyonların düzgün limiti olduğundan $e^{isA} = \int e^{is\lambda} \, dE_A$, $E_A(\Omega)$ izdüşümlerinin bileşimlerinin norm limitidir; aynısı $e^{itB}$ için de geçerlidir. İzdüşümlerin çarpımları değişmelidir, dolayısıyla limitler de değişmelidir.
:::

::: answer chk:spub-examples
1. $u \in L^1 \cap L^2(0, \infty)$ için Fubini, $e^{-tA_D^{+}} u(x) = \int_0^\infty p_t(x, y) u(y) \, dy$ verir; burada
$$ p_t(x, y) = \frac2\pi \int_0^\infty e^{-tk^2} \sin kx \sin ky \, dk = \frac{1}{\sqrt{4\pi t}} \Big( e^{-(x - y)^2/4t} - e^{-(x + y)^2/4t} \Big) , $$
olur ve formül süreklilikle $L^2(0, \infty)$'un tamamına genişler. Bu, doğrunun çekirdeğinden onun ayna görüntüsünün çıkarılmasıdır, yani görüntüler yöntemidir.
2. $e^{-t\bar H} u = \sum_n e^{-2\pi(2n + 1)t} \langle e_n, u \rangle e_n$'dir ve operatörün normu $e^{-2\pi t}$'dir; buna $u = e_0$'da ulaşılır. O zaman $e^{2\pi t} e^{-t\bar H} u = \langle e_0, u \rangle e_0 + \sum_{n \ge 1} e^{-4\pi n t} \langle e_n, u \rangle e_n$ olur; bu, normda $\langle e_0, u \rangle e_0$'a yakınsar.
:::

::: answer chk:spub-compact-resolvent
1. $A$ sınırlı ve $R(z)$ kompakt ise $I = (z - A) R(z)$ kompakttır. Sonsuz boyutlu bir uzayda birim dönüşüm kompakt değildir, çünkü ortonormal bir dizinin yakınsak alt dizisi yoktur.
2. $e_k = e^{2\pi i k x}$ ile $e^{t\Delta_{\mathrm{per}}} u = \sum_{k \in \mathbb{Z}} e^{-4\pi^2 k^2 t} \langle e_k, u \rangle e_k$'dir. $t \to \infty$ iken normda $\langle e_0, u \rangle e_0$'a, yani sabit $\int_0^1 u$ fonksiyonuna yakınsar.
:::

::: answer chk:spub-computing
1. $u_j = \frac12 (e^{2\pi i \cdot 3 x_j/L} + e^{-2\pi i \cdot 3 x_j/L})$'nin dönüşümü $k = 3$ ve $k = N - 3$'tedir; $3 < \frac N2$ olduğundan bunlar $\pm 3/L$ frekanslarını temsil eder. Algoritma, yuvarlama dışında kesin olarak $e^{-36\pi^2 t/L^2} \cos(6\pi x_j/L)$ döndürür.
2. Izgara üzerinde $e^{2\pi i j k/N}$ ile $e^{2\pi i j (k - N)/N}$ aynıdır, dolayısıyla $k \ge \frac N2$ indisi $(k - N)/L$ frekansıdır; bu, $0$'a en yakın olanıdır. $u_j = \cos(2\pi x_j/L)$ için dönüşüm $k = 1$ ve $k = N - 1$'dedir. Her $k$ için $k/L$ ile, $N - 1$ indisi $f(4\pi^2 (N-1)^2/L^2)$ alır; ısı operatörü için bu pratikte $0$'dır ve sonuç yaklaşık $\frac12 e^{-4\pi^2 t/L^2} e^{2\pi i x_j/L}$'dir: karmaşıktır ve gerçek kısmı doğru olanın yarısıdır.
:::

::: solution exr:spub-abs-momentum-domain
@eq:spub-unitary-invariance ve @ex:spub-multiplication-pvm gereğince $\{ u : \int |2\pi\xi|^2 |\hat u|^2 < \infty \} = D(P) = H^1(\mathbb{R})$ üzerinde $|P| = \mathcal{F}^{-1} M_{2\pi|\xi|} \mathcal{F}$ ve $\lVert |P| u \rVert^2 = \int 4\pi^2 \xi^2 |\hat u|^2 = \lVert P u \rVert^2$ olur. O zaman $|P|^2$ ve $P^2$'nin ikisi de $H^2(\mathbb{R})$ üzerinde $4\pi^2 \xi^2$ çarpanıdır; bu, @prop:spub-laplacian gereğince $-\frac{d^2}{dx^2}$'dir. $\hat u$, $(0, \infty)$ üzerinde sıfır ve $u \ne 0$ ise $|P| u = -P u \ne P u$ olur.

$|P|$ yerel değildir. $u \ne 0$ pürüzsüz ve desteği $(0, 1)$ içinde olsun ve $[0, 1]$ dışında $|P| u = 0$ olduğunu varsayalım. O zaman $u$ ve $|P| u$ kompakt desteklidir, dolayısıyla $\hat u$ ve $g = 2\pi|\xi| \hat u$ tam fonksiyonlara genişler. $(0, \infty)$ üzerinde $g = 2\pi \xi \hat u$'dur ve bir yarı doğru üzerinde aynı olan iki tam fonksiyon her yerde aynıdır, dolayısıyla bütün $\xi$ için $g(\xi) = 2\pi \xi \hat u(\xi)$ olur. Aynı biçimde bütün $\xi$ için $g(\xi) = -2\pi \xi \hat u(\xi)$ olur. Demek ki $\xi \hat u = 0$, $\hat u = 0$ ve $u = 0$'dır; bu bir çelişkidir. Gerçekte $\mathcal{H}$ Hilbert dönüşümüyle $|P| u = \mathcal{H}(u')$'dür ve $x \notin [0, 1]$ için kısmi integrasyon $|P| u(x) = -\frac1\pi \int u(y) (x - y)^{-2} \, dy$ verir; bu, $u \ge 0$ olduğunda negatiftir.
:::

::: solution exr:spub-zero-projection
@prop:spub-laplacian gereğince $f(-\Delta) = \mathcal{F}^{-1} M_{\chi_{\{0\}}(4\pi^2|\xi|^2)} \mathcal{F}$'dir ve $\chi_{\{0\}}(4\pi^2|\xi|^2)$, sıfır ölçülü bir küme olan $\{ \xi = 0 \}$'ın gösterge fonksiyonudur, dolayısıyla $f(-\Delta) = 0$ olur. $-\Delta_{\mathrm{per}}$ için @thm:spub-compact-resolvent gereğince $f(-\Delta_{\mathrm{per}}) u = \sum_k \chi_{\{0\}}(4\pi^2 k^2) \langle e_k, u \rangle e_k = \langle e_0, u \rangle e_0 = \int_0^1 u$ olur. @prop:spub-spectrum-support önermesinin 2. maddesi gereğince $f(A) = E(\{0\})$, $\ker A$ üzerine izdüşümdür. $-\Delta$'nın özdeğeri olmadığından çekirdeği $\{0\}$'dır; $\Delta_{\mathrm{per}}$'in çekirdeği ise sabitlerdir.
:::

::: solution exr:spub-hermite-measure
@prop:spub-spectrum-support önermesinin 2. maddesi gereğince $E(\{\lambda_n\}) e_n = e_n$'dir, dolayısıyla $\lambda_n = 2\pi(2n + 1)$ ile $\mu_{e_n} = \delta_{\lambda_n}$ olur. $u = e_0 + 2 e_1$ için $\mu_u = \delta_{2\pi} + 4 \delta_{6\pi}$'dir. Demek ki $\lVert e^{-t\bar H} u \rVert^2 = \int e^{-2t\lambda} \, d\mu_u = e^{-4\pi t} + 4 e^{-12\pi t}$ ve $\langle u, \bar H u \rangle = 2\pi + 24\pi = 26\pi$ olur. @lem:spub-image gereğince $e_n$'nin $\bar H^2 - 1$ için ölçüsü, $\delta_{\lambda_n}$'nin $\lambda \mapsto \lambda^2 - 1$ altındaki görüntüsü, yani $\delta_{4\pi^2 (2n + 1)^2 - 1}$ atomudur.
:::

::: solution exr:spub-resolvent
$\sigma(A)$ üzerinde $g(\lambda) = (\lambda - z)^{-1}$, başka yerlerde $g = 0$ olsun. $\sigma(A)$'nın tümleyeninin $E$ ölçüsü @prop:spub-spectrum-support gereğince sıfırdır ve $d = \operatorname{dist}(z, \sigma(A)) > 0$ ile $|g| \le d^{-1}$'dir, dolayısıyla $I(g)$ sınırlıdır. @prop:spub-integral önermesinin 3. maddesi gereğince $(A - z) I(g) = I((\lambda - z) g) = I$ ve $I(g) (A - z) \subset I$'dır, dolayısıyla $I(g) = (A - z)^{-1}$ ve $\lVert (A - z)^{-1} \rVert \le d^{-1}$ olur. $\sigma(A)$ kapalı olduğundan bir $\lambda_0 \in \sigma(A)$ için $|\lambda_0 - z| = d$'dir. $\varepsilon > 0$ için, $0$ olmayan $E((\lambda_0 - \varepsilon, \lambda_0 + \varepsilon))$'nin görüntüsündeki bir $x$ birim vektörü $\lVert I(g) x \rVert^2 = \int |g|^2 \, d\mu_x \ge (d + \varepsilon)^{-2}$ eşitsizliğini sağlar. Demek ki norm $d^{-1}$'dir. Gerçek olmayan $z$ için, $\sigma(A) \subset \mathbb{R}$ olduğundan, $d \ge |\operatorname{Im} z|$'dir.
:::

::: solution exr:spub-integral-rules
$x \in D_g$ ve $\Omega$ Borel kümesi için, sınırlı $\chi_\Omega$ ile @prop:spub-integral önermesinin 3. maddesi $E(\Omega) I(g) x = I(\chi_\Omega g) x$ verir, dolayısıyla @eq:spub-unbounded-norm gereğince $\mu_{I(g) x}(\Omega) = \lVert I(\chi_\Omega g) x \rVert^2 = \int_\Omega |g|^2 \, d\mu_x$ olur. Buradan, ancak ve ancak $\int |f g|^2 \, d\mu_x < \infty$ ise $I(g) x \in D_f$ olduğu ve $D(I(f) I(g)) = D_g \cap D_{fg}$ olduğu çıkar. Böyle $x$ için, $f_n$ sınırlı olduğundan, 3. madde gereğince $I(f_n) I(g) x = I(f_n g) x$'tir ve 3. maddenin ispatındaki gibi baskın yakınsaklık gereğince $I(f_n g) x \to I(f g) x$ olur. Demek ki $I(f) I(g) \subset I(f g)$'dir.

Toplamlar için $x \in D_f \cap D_g$ ve $\Omega_n = \{ |f| \le n, |g| \le n \}$ olsun. O zaman $I(f \chi_{\Omega_n}) x + I(g \chi_{\Omega_n}) x = I((f + g) \chi_{\Omega_n}) x$ olur ve $|f + g|^2 \le 2|f|^2 + 2|g|^2$ olması $x$'i $D_{f + g}$ içine koyduğundan üç terim baskın yakınsaklık gereğince $I(f) x$, $I(g) x$ ve $I(f + g) x$'e yakınsar. İç çarpımlar için @prop:spbd-pvm-integral gereğince $\langle y, I(f_n) x \rangle = \int f_n \, d\mu_{y, x}$'tir. $\mu_{y, x}$'in toplam değişimi $|\mu_{y, x}|(\Omega) \le \mu_y(\Omega)^{1/2} \mu_x(\Omega)^{1/2}$ eşitsizliğini sağlar, dolayısıyla Cauchy-Schwarz gereğince $\int |f| \, d|\mu_{y, x}| \le \lVert y \rVert (\int |f|^2 \, d\mu_x)^{1/2}$ olur ve iki tarafta baskın yakınsaklık $\langle y, I(f) x \rangle = \int f \, d\mu_{y, x}$ verir.

Örnekler için $L^2(\mathbb{R})$ üzerinde $E(\Omega) = M_{\chi_\Omega}$ alın, böylece $I(f) = M_f$ olur. $f(\lambda) = \lambda$, $\lambda \ne 0$ için $g(\lambda) = 1/\lambda$ ve $f(0) = g(0) = 1$ ile $f g = 1$ ve $I(f g) = I$'dır, ama $D(I(f) I(g)) = D_g = \{ u : \int |u|^2 / x^2 < \infty \} \ne L^2(\mathbb{R})$'dir. $g = -f$ ile $L^2(\mathbb{R})$ üzerinde $I(f + g) = 0$'dır, oysa $I(f) + I(g)$, $D_f \ne L^2(\mathbb{R})$ üzerinde $0$'dır.
:::

::: solution exr:spub-spectrum-support
$\lambda$ destekte değilse bir $\varepsilon > 0$ için $E((\lambda - \varepsilon, \lambda + \varepsilon)) = 0$'dır. $|t - \lambda| \ge \varepsilon$ için $g(t) = (\lambda - t)^{-1}$, değilse $g = 0$ olsun, dolayısıyla $|g| \le \varepsilon^{-1}$ olur. @prop:spub-integral önermesinin 3. maddesi gereğince $(\lambda - A) I(g) = I(\chi_{\{ |t - \lambda| \ge \varepsilon \}}) = I$ ve $I(g) (\lambda - A) \subset I$'dır, dolayısıyla $\lambda \in \rho(A)$ olur.

$\lambda$ destekteyse $x_n$, $\Omega_n = (\lambda - \frac1n, \lambda + \frac1n)$ olmak üzere $E(\Omega_n)$'nin görüntüsünde bir birim vektör olsun. O zaman $\mu_{x_n}$, $\Omega_n$ üzerinde taşınır, dolayısıyla $x_n \in D(A)$ ve $\lVert (A - \lambda) x_n \rVert^2 = \int (t - \lambda)^2 \, d\mu_{x_n} \le n^{-2}$ olur. $\lambda \in \rho(A)$ olsaydı $1 = \lVert x_n \rVert \le \lVert R(\lambda) \rVert \, \lVert (\lambda - A) x_n \rVert \to 0$ olurdu; bu yanlıştır. Demek ki $\sigma(A) = \operatorname{supp} E$'dir.
:::

::: solution exr:spub-bounded-support
$\operatorname{supp} E \subset [-r, r]$ olsun. Tümleyeni, $E$ ölçüsü sıfır olan açık aralıkların sayılabilir bir birleşimidir, dolayısıyla her $\mu_x$, $[-r, r]$ üzerinde taşınır, $\int \lambda^2 \, d\mu_x \le r^2 \lVert x \rVert^2$, $D(A) = \mathcal{H}$ ve $\lVert A \rVert \le r$ olur. Tersine, $A$ sınırlı olsun. Öz-eşlenik bir operatör kapalıdır, dolayısıyla $D(A)$ kapalı ve yoğundur, $D(A) = \mathcal{H}$'dir ve $\sigma(A)$, $\lVert A \rVert$ ile sınırlıdır. @prop:spub-spectrum-support gereğince $E$'nin desteği $\sigma(A)$'dır. Norm için $r_0 = \max \{ |\lambda| : \lambda \in \operatorname{supp} E \}$ olsun ve buna $\lambda_0$'da ulaşılsın. $E((\lambda_0 - \varepsilon, \lambda_0 + \varepsilon))$'nin görüntüsündeki bir $x$ birim vektörü için $\lVert A x \rVert \ge r_0 - \varepsilon$'dur, dolayısıyla $\lVert A \rVert = r_0$ olur.

$A$ sınırsızsa $\sigma(A)$ sınırsızdır, dolayısıyla $|\lambda_n| \to \infty$ olan $\lambda_n \in \sigma(A)$ vardır ve $\varphi(\lambda_n) \to 1$ olur. $\varphi(\lambda_n)$ noktaları @thm:spub-spectral ve @prop:spub-spectrum-support gereğince $\sigma(V)$ içindedir ve $\sigma(V)$ kapalıdır, dolayısıyla $1 \in \sigma(V)$ olur. Bir özdeğer değildir, çünkü $1 - V$, @prop:sadj-cayley gereğince birebirdir.
:::

::: solution exr:spub-eigenvalue-sequence
$D(A) = \{ x : \sum_n \lambda_n^2 |x_n|^2 < \infty \}$ üzerinde $(A x)_n = \lambda_n x_n$ olsun. Öz-eşleniktir (@ex:spub-diagonal), $A \delta_n = \lambda_n \delta_n$'dir ve $|\lambda_n| \to \infty$ olduğundan her değer sonlu sayıda $n$ için ortaya çıkar. @thm:spub-compact-resolvent gereğince $A$'nın kompakt rezolventi vardır. $\lVert A \delta_n \rVert = |\lambda_n| \to \infty$ olduğundan sınırsızdır. $|\lambda_{n_j}| \ge j$ olacak biçimde $n_1 < n_2 < \cdots$ seçin ve $x_{n_j} = j^{-1/2} |\lambda_{n_j}|^{-1}$, öteki $n$'ler için $x_n = 0$ olsun. O zaman $\sum |x_n|^2 \le \sum j^{-3} < \infty$, oysa $\sum \lambda_n^2 |x_n|^2 = \sum j^{-1} = \infty$ olur, dolayısıyla $x \notin D(A)$'dır. $\lambda_n = n$ için $A^{1/2}$, $\sqrt n$ ile çarpar ve $x_n = n^{-6/5}$ için $\sum n \cdot n^{-12/5} < \infty$ ve $\sum n^2 \cdot n^{-12/5} = \infty$ olur.
:::

::: solution exr:spub-gaussian-rn
@thm:ftr-gaussian gereğince $\hat u(\xi) = e^{-\pi|\xi|^2}$ ve @prop:spub-laplacian gereğince $\mu_u(\Omega) = \int \chi_\Omega(4\pi^2 |\xi|^2) e^{-2\pi|\xi|^2} \, d\xi$ olur. Kutupsal koordinatlarda (@thm:cvar-polar) bu, $|S^{n-1}| \int_0^\infty \chi_\Omega(4\pi^2 r^2) e^{-2\pi r^2} r^{n-1} \, dr$'dir ve $r = \sqrt\lambda / 2\pi$, $dr = d\lambda / (4\pi \sqrt\lambda)$ değişken değişimi yoğunluğu verir. Kütle $\int e^{-2\pi|\xi|^2} \, d\xi = (\int e^{-2\pi t^2} \, dt)^n = 2^{-n/2}$'dir. $n = 1$ için $|S^0| = 2$'dir ve yoğunluk $e^{-\lambda/2\pi}/(2\pi\sqrt\lambda)$ olur. Son olarak $\int \lambda \, d\mu_u = \int 4\pi^2 |\xi|^2 e^{-2\pi|\xi|^2} \, d\xi = n \cdot 4\pi^2 \cdot \frac{1}{4\pi\sqrt 2} \cdot 2^{-(n-1)/2} = n \pi \, 2^{-n/2}$'dir ve $\lVert \nabla u \rVert^2 = \sum_j \int 4\pi^2 x_j^2 e^{-2\pi|x|^2} \, dx$ aynı sayıdır.
:::

::: solution exr:spub-positive
$\sigma(A) \subset [0, \infty)$ ise her $\mu_x$, $[0, \infty)$ üzerinde taşınır ve $x \in D(A)$ için $\langle x, A x \rangle = \int \lambda \, d\mu_x \ge 0$ olur. $\sigma(A)$, $(-\infty, 0)$ ile kesişiyorsa $E((-\infty, 0)) \ne 0$'dır; $(-\infty, 0)$, $[-n, -\frac1n]$ aralıklarının birleşimi olduğundan $0 < a < b$ olmak üzere bir $E([-b, -a]) \ne 0$ olur. Görüntüsündeki bir $x$ birim vektörü $D(A)$ içindedir ve $\langle x, A x \rangle \le -a < 0$ eşitsizliğini sağlar.

$A \ge 0$ ve, $\lambda < 0$ için $\sqrt\lambda = 0$ olmak üzere, $B = \int \sqrt\lambda \, dE$ olsun. Öz-eşlenik ve pozitiftir. @prop:spub-integral önermesinin 4. maddesi gereğince, $[0, \infty)$ üzerinde $\sqrt\lambda \le 1 + \lambda$ olduğundan $D(B^2) = D_{\sqrt\lambda} \cap D_\lambda = D_\lambda$ olmak üzere, $B^2 \subset A$'dır; demek ki $B^2 = A$ olur. $C \ge 0$, $C^2 = A$ olan öz-eşlenik bir operatör ise $q(t) = t^2$ olsun. $B$ için olduğu gibi, @lem:spub-image gereğince $C^2 = \int t^2 \, dE_C = \int s \, d(q_* E_C)$'dir, dolayısıyla @thm:spub-spectral teoremindeki teklik gereğince $q_* E_C = E$ olur. $E_C$, $q$'nun Borel tersinin $\sqrt{\cdot}$ olduğu $[0, \infty)$ üzerinde bulunduğundan $E_C = (\sqrt{\cdot})_* E$ ve $C = \int \sqrt s \, dE = B$ olur.

$-\frac{d^2}{dx^2}$ için, @exr:spub-abs-momentum-domain gereğince $B = \mathcal{F}^{-1} M_{2\pi|\xi|} \mathcal{F} = |P|$'dir. $A = T^* T$ ve $x \in D(A)$ için $\lVert B x \rVert^2 = \langle x, A x \rangle = \langle T x, T x \rangle$ olur. $D(A)$ kümesi $B$ için bir öz tanım kümesidir, çünkü $x \in D(B)$ için $E([0, n]) x \to x$ ve $B E([0, n]) x = E([0, n]) B x \to B x$ olur; varsayım gereğince $T$ için de bir öz tanım kümesidir. $B$ ve $T$'nin grafik normları $D(A)$ üzerinde aynıdır, dolayısıyla kapanışlar aynıdır: $D(B) = D(T)$ ve $\lVert B x \rVert = \lVert T x \rVert$.
:::

::: solution exr:spub-joint-two
$A_1$'in ve $A_2$'nin sınırlı Borel fonksiyonları birbiriyle değişmelidir, çünkü her biri spektral izdüşümlerin bileşimlerinin norm limitidir; dolayısıyla $B_1 B_2 = B_2 B_1$ olur. $B_k$'ler, normu en çok $1$ olan öz-eşlenik operatörlerdir ve $N^* N = B_1^2 + B_2^2 = N N^*$'dır. @thm:spbd-normal gereğince $\mathbb{C} = \mathbb{R}^2$ üzerinde izdüşüm değerli bir $G$ ölçüsü için $N = \int z \, dG(z)$'dir. O zaman $B_1 = \int \operatorname{Re} z \, dG$ ve $B_2 = \int \operatorname{Im} z \, dG$ olur, dolayısıyla @lem:spub-image ve @thm:spbd-spectral teoremindeki teklik gereğince $(\operatorname{Re})_* G$ ve $(\operatorname{Im})_* G$ marjinalleri $E_{B_1}$ ve $E_{B_2}$'dir. @thm:spub-multiplication-form teoreminin ispatı gereğince $E_{B_k} = h_* E_{A_k}$'dir ve $(-1, 1)$ üzerindedir. Demek ki $(-1, 1)^2$'nin tümleyeninin $G$ değeri en çok $E_{B_1}(\mathbb{R} \setminus (-1, 1)) + E_{B_2}(\mathbb{R} \setminus (-1, 1)) = 0$'dır. $H(z) = (\tilde h(\operatorname{Re} z), \tilde h(\operatorname{Im} z))$ ve $E = H_* G$ olsun. O zaman $E$'nin $k$-inci marjinali $\tilde h_* E_{B_k} = (\tilde h \circ h)_* E_{A_k} = E_{A_k}$'dir, dolayısıyla $E$ ortak izdüşüm değerli ölçüdür. Tekliği @thm:spub-joint teoreminin ispatındaki gibi çıkar, çünkü $E(\Omega_1 \times \Omega_2) = E_{A_1}(\Omega_1) E_{A_2}(\Omega_2)$, $E$'yi dikdörtgenler üzerinde belirler.
:::

::: solution exr:spub-heat-limit
$e^{-tA} = \int e^{-t\lambda} \, dE$'dir ve baskın yakınsaklık gereğince $\lVert e^{-tA} x - E(\{0\}) x \rVert^2 = \int_{(0, \infty)} e^{-2t\lambda} \, d\mu_x \to 0$ olur. @prop:spub-spectrum-support önermesinin 2. maddesi gereğince $E(\{0\})$, $\ker A$ üzerine izdüşümdür. Normda, @exr:spub-resolvent çözümündeki akıl yürütmeyle, $\delta = \inf (\sigma(A) \setminus \{0\})$ olmak üzere $\lVert e^{-tA} - E(\{0\}) \rVert = \sup \{ e^{-t\lambda} : \lambda \in \sigma(A) \setminus \{0\} \} = e^{-t\delta}$ olur. Bu, ancak ve ancak $\delta > 0$ ise, yani $0$, $\sigma(A)$'nın bir limit noktası değilse $0$'a yakınsar. $-\Delta$ için çekirdek $\{0\}$'dır, dolayısıyla $e^{t\Delta} u \to 0$ ve $\lVert e^{t\Delta} \rVert = \sup_{\lambda \ge 0} e^{-t\lambda} = 1$ olur. Gauss fonksiyonu için $\lVert e^{t\Delta} u \rVert^2 = \int e^{-2\pi(1 + 4\pi t)|\xi|^2} \, d\xi = (2 (1 + 4\pi t))^{-n/2}$'dir, dolayısıyla $\lVert e^{t\Delta} u \rVert$, $t^{-n/4}$ gibi azalır.
:::

::: solution exr:spub-neumann
$\lVert J_+ u \rVert^2 = 2 \cdot \frac12 \int_0^\infty |u|^2$'dir ve her çift fonksiyon, kısıtlamasının bir katının $J_+$ altındaki görüntüsüdür, dolayısıyla $J_+$ çift fonksiyonlar üzerine üniterdir. $4\pi^2 \xi^2$ çarpanı çift fonksiyondur, dolayısıyla $-\frac{d^2}{dx^2}$, $H^2(\mathbb{R})$ içindeki çift fonksiyonları çift fonksiyonlara götürür ve oradaki kısmı, $A_D^{+}$ için olduğu gibi, öz-eşleniktir. Çift olan $v \in H^2(\mathbb{R})$ için $v'$ süreklidir ve tek fonksiyondur, dolayısıyla $v'(0) = 0$ olur. Tersine, $u'(0) = 0$ olan $u \in H^2(0, \infty)$'un çift genişlemesinin türevi $0$'dan geçerken süreklidir ve bu genişleme $H^2(\mathbb{R})$ içindedir. Demek ki $A_N$, $u'(0) = 0$ ile $-u''$'dür.

Çift olan $v = J_+ u$ için $\hat v(\xi) = 2^{1/2} \int_0^\infty u(x) \cos(2\pi x \xi) \, dx$'tir ve Plancherel teoremi, $k = 2\pi\xi$ ile, $\lVert u \rVert^2 = \lVert \hat v \rVert^2 = 4 \int_0^\infty |\int_0^\infty u \cos(2\pi x \xi) \, dx|^2 \, d\xi = \lVert C u \rVert^2$ verir. Çift bir fonksiyonun dönüşümü çift fonksiyondur ve $L^2$ içindeki her çift fonksiyon böyle bir dönüşümdür, dolayısıyla $C$ örtendir. O zaman @eq:spub-unitary-invariance, $A_N = C^{-1} M_{k^2} C$ verir. Isı çekirdeği
$$ \frac2\pi \int_0^\infty e^{-tk^2} \cos kx \cos ky \, dk = \frac{1}{\sqrt{4\pi t}} \Big( e^{-(x - y)^2/4t} + e^{-(x + y)^2/4t} \Big) , $$
yani doğrunun çekirdeği ile onun ayna görüntüsünün toplamıdır. $y \in (0, \infty)$ üzerinden integrali $1$'dir: Neumann koşuluyla ısı korunur, Dirichlet koşuluyla ise $0$'dan çıkıp gider.
:::

::: solution exr:spub-compact-resolvent-proof
$g(\lambda) = (i - \lambda) \chi_{(-r, r)}(\lambda)$ olsun; bu, sınırlı bir fonksiyondur. @prop:spub-integral önermesinin 3. maddesi gereğince $R(i) g(A) = I(\chi_{(-r, r)}) = E((-r, r))$ olur. $R(i)$ kompaktsa bu izdüşüm de kompakttır; kompakt bir izdüşümün rankı sonludur, çünkü görüntüsü üzerinde birim dönüşümdür. Tersine, $E((-r, r))$'nin rankı sonluysa $R(i) E((-r, r))$'ninki de sonludur ve
$$ \lVert R(i) - R(i) E((-r, r)) \rVert = \sup_{|\lambda| \ge r} |i - \lambda|^{-1} \le (1 + r^2)^{-1/2} \to 0 $$
olur; bunu @exr:spub-resolvent çözümündeki akıl yürütme verir. Dolayısıyla $R(i)$, sonlu ranklı operatörlerin bir norm limitidir ve kompakttır.

Şimdi teorem. $A$'nın kompakt rezolventi varsa, $r = 1, 2, \dots$ için $\Omega_r = (-r, -r + 1] \cup [r - 1, r)$ olmak üzere $E(\Omega_r)$'lerin görüntüleri sonlu boyutlu, ortogonal, $A$ altında değişmez ve $D(A)$'nın içindedir; $E((-r, r)) x \to x$ olduğundan toplamları yoğundur. Her birinin üzerinde $A$, özvektörlerden oluşan ortonormal bir tabanı olan öz-eşlenik bir matristir. Bunlar birlikte tam bir ortonormal dizi oluşturur ve $(-r, r)$ içinde, katlılıklarıyla, yalnızca sonlu sayıda özdeğer vardır, dolayısıyla $|\lambda_n| \to \infty$ olur. Tersine, 2. madde sağlanıyorsa $E((-r, r))$, $|\lambda_n| < r$ olan $e_n$'lerin sonlu boyutlu olan gereni üzerine izdüşümdür.
:::

::: solution exr:spub-nelson
$u \in D$ ve küçük $s$ için $(e^{isA} u - u)/s - \partial_x u$, destekleri sabit tutulan kompakt bir kümede kalarak düzgün olarak, dolayısıyla $L^2(X)$ içinde $0$'a yakınsar. Demek ki, üretecin her doğru üzerindeki dönüşümle tanımı gereğince, $A u = -i \partial_x u$ ile $u \in D(A)$'dır ve aynısı $B$ için de geçerlidir. $D$ içindeki fonksiyonların türevleri $D$ içindedir ve $\partial_x \partial_y u = \partial_y \partial_x u$'dur, dolayısıyla $D$ değişmezdir ve $D$ üzerinde $A B u = B A u$ olur.

$p = (-1, -\frac12)$, 1 numaralı yaprakta ve $q = (1, \frac12)$ olsun. $(e^{isA} v)(p) = v(p + s e_x)$ olduğundan $(e^{2iA} e^{iB} u)(p)$, $u$'nun, $p$'den $2$ sağa, sonra $1$ yukarı giden yolun ucundaki değeridir. Bu yol gerçek ekseni kesikten uzakta, $x = 1 > 0$'da keser ve 1 numaralı yapraktaki $q$'da biter. $(e^{iB} e^{2iA} u)(p)$ için yol önce $1$ yukarı gider, kesiği $x = -1$'de geçer ve 2 numaralı yapraktaki $q$'da biter. Aynısı $p$'nin yakınındaki bütün noktalar için geçerlidir. $u$'nun desteği 1 numaralı yapraktaki $q$'nun yakınındaysa ve $u(q) \ne 0$ ise, birinci vektör $p$'nin yakınında $u(\cdot + (2, 1))$'dir, ikincisi orada $0$'dır, dolayısıyla farklıdırlar. $A$ ve $B$ güçlü değişmeli olsaydı @chk:spub-commuting gereğince $e^{2iA}$ ve $e^{iB}$ değişmeli olurdu. Demek ki değildirler.
:::

::: solution exr:spub-stieltjes
1. Rezolvent özdeşliği normda $\frac{d}{dz} (A - z)^{-1} = (A - z)^{-2}$ verir, dolayısıyla $F_x$ holomorftur. $y = (A - z)^{-1} x$ ile $F_x(z) = \langle (A - z) y, y \rangle = \langle A y, y \rangle - \bar z \lVert y \rVert^2$'dir ve $\langle A y, y \rangle$ gerçektir, dolayısıyla $\operatorname{Im} F_x(z) = \operatorname{Im} z \lVert y \rVert^2$ olur. $\lVert (A - z) y \rVert^2 = \lVert (A - \operatorname{Re} z) y \rVert^2 + (\operatorname{Im} z)^2 \lVert y \rVert^2$ olduğundan $\lVert y \rVert \le \lVert x \rVert / \operatorname{Im} z$'dir; bu, sınırı verir. $x \in D(A)$ için $-iy (A - iy)^{-1} x = x - (A - iy)^{-1} A x \to x$'tir ve $-iy (A - iy)^{-1}$ operatörlerinin normu en çok $1$'dir, dolayısıyla limit bütün $x$'ler için geçerlidir ve $-iy F_x(iy) \to \lVert x \rVert^2$ olur.
2. Herglotz temsili, $a$ gerçek, $b \ge 0$ ve $\int (1 + t^2)^{-1} \, d\nu < \infty$ olmak üzere $F_x(z) = a + b z + \int \big( (t - z)^{-1} - t (1 + t^2)^{-1} \big) \, d\nu(t)$'dir. $|F_x(iy)| \le \lVert x \rVert^2 / y$ sınırı $b = 0$ olmasını zorunlu kılar ve 1. maddeyle birlikte $\nu$'nün sonlu olduğunu ve kütlesi $\lVert x \rVert^2$ olan $\mu_x = \nu$ ile $F_x = \int (t - z)^{-1} \, d\mu_x$ olduğunu gösterir. Şimdi $\frac1\pi \operatorname{Im} F_x(\lambda + i\varepsilon) = \int \frac1\pi \frac{\varepsilon}{(t - \lambda)^2 + \varepsilon^2} \, d\mu_x(t)$'dir. $[a, b]$ üzerinde integral alıp Fubini'yi kullanmak, $P_\varepsilon(t) = \frac1\pi \big( \arctan \frac{b - t}{\varepsilon} - \arctan \frac{a - t}{\varepsilon} \big)$ ile $\int P_\varepsilon \, d\mu_x$ verir. Bunlar $[0, 1]$ içindedir ve $(a, b)$ üzerinde $1$'e, $a$ ve $b$'de $\frac12$'ye, başka yerlerde $0$'a yakınsar, dolayısıyla baskın yakınsaklık formülü verir.
3. Kutuplama $\langle y, (A - z)^{-1} x \rangle$'i karmaşık $\mu_{y, x}$ ölçüleriyle $\int (t - z)^{-1} \, d\mu_{y, x}$'e çevirir; bu ölçüler 2. madde gereğince bu fonksiyonla belirlenir, dolayısıyla $(y, x)$'e yarı çift doğrusal olarak bağlıdır ve $|\mu_{y, x}(\Omega)| \le \lVert y \rVert \lVert x \rVert$ olur. Bu, $0 \le E(\Omega) \le I$ ve $E(\mathbb{R}) = I$ olan sınırlı öz-eşlenik $E(\Omega)$'ları tanımlar. $(A - z)^{-1} (A - w)^{-1} = \big( (A - z)^{-1} - (A - w)^{-1} \big)/(z - w)$ rezolvent özdeşliği ve basit kesirler $d\mu_{y, (A - w)^{-1} x} = (t - w)^{-1} \, d\mu_{y, x}$ verir. Buradan $\langle y, E(\Omega) (A - w)^{-1} x \rangle = \int_\Omega (t - w)^{-1} \, d\mu_{y, x}$ çıkar ve $(t - w)^{-1}$ fonksiyonları @thm:sw-stone-weierstrass gereğince $C_0(\mathbb{R})$ içinde yoğun bir küme gerdiğinden $d\mu_{y, E(\Omega') x} = \chi_{\Omega'} \, d\mu_{y, x}$ olur; bu, $E(\Omega) E(\Omega') = E(\Omega \cap \Omega')$'dür. Demek ki $E$ izdüşüm değerli bir ölçüdür, $(A - z)^{-1} = \int (t - z)^{-1} \, dE$'dir ve $A$ ile $\int \lambda \, dE$'nin rezolventleri aynıdır, dolayısıyla eşittirler.

Stone formülü aynı Poisson çekirdeğinden çıkar. $(\lambda - i\varepsilon - t)^{-1} - (\lambda + i\varepsilon - t)^{-1} = 2i\varepsilon / ((\lambda - t)^2 + \varepsilon^2)$ olduğundan $\frac{1}{2\pi i} \int_a^b (R(\lambda - i\varepsilon) - R(\lambda + i\varepsilon)) \, d\lambda$ operatörü $\int P_\varepsilon \, dE$'dir ve $P = \chi_{(a, b)} + \frac12 \chi_{\{a, b\}}$ ile $\lVert \int P_\varepsilon \, dE \, x - \int P \, dE \, x \rVert^2 = \int |P_\varepsilon - P|^2 \, d\mu_x \to 0$ olur. $\int P \, dE = \frac12 (E([a, b]) + E((a, b)))$'dir.
:::

::: solution exr:spub-compute-density
Bu hesabı `examples/N12/functionalcalculus` içindeki `TestSpectralMeasureOfGaussian` testi yapar. $\pm k$ aynı atomu verdiğinden ve $\lambda_{k + 1/2} - \lambda_{k - 1/2} = 8\pi^2 k/L^2$ olduğundan kestirim $2 w_k L^2 / (8\pi^2 k) = |\hat u_k|^2 L / (4\pi^2 k)$'dir; $\lambda_k$'deki formül ise $e^{-2\pi \xi_k^2} / (2\pi \cdot 2\pi k/L)$, yani $|\hat u_k|^2$ yerine $e^{-2\pi \xi_k^2}$ ile aynı ifadedir. Demek ki kestirim $|\hat u_k|$ kadar iyidir: $k \le 40$ için göreli hata yaklaşık $3 \times 10^{-15}$'tir. Daha büyük $k$ için ağırlıklar çok küçüktür, $\xi_k = k/40$ ile yaklaşık $e^{-2\pi \xi_k^2}$'dir ve dönüşümün, mutlak olarak yaklaşık $10^{-16}$ olan yuvarlama hatası göreli hatayı büyütür: Go testi $k = 100$'de $3.1 \times 10^{-7}$ kaydeder. $\lambda_{K + 1/2}$'deki dağılım fonksiyonu, $r = (K + \frac12)/L$ olmak üzere $\int_{-r}^{r} e^{-2\pi \xi^2} \, d\xi$ için orta nokta kuralıdır ve hatası $L^{-2}$ mertebesindedir, burada yaklaşık $10^{-4}$'tür. $\lambda$ yakınında atomların arası $4\pi\sqrt\lambda / L$'dir; $\lambda > 1/\pi^2 \approx 0.1$ olur olmaz bu $0.1$'den büyüktür, dolayısıyla $0.1$ genişliğindeki sınıfların çoğunda hiç atom yoktur ya da bir atom vardır ve histogram $0$ ile yoğunluğun birkaç katı arasında sıçrar.
:::

::: solution exr:spub-lean-cayley
Gerçek $t$ için payın da paydanın da `normSq` değeri $t^2 + 1 > 0$'a eşittir, dolayısıyla kesrin `normSq` değeri $1$'dir ve norm bunun kareköküdür.

```lean
import Mathlib

example (t : ℝ) : ‖((t : ℂ) - Complex.I) / ((t : ℂ) + Complex.I)‖ = 1 := by
  have h1 : Complex.normSq ((t : ℂ) - Complex.I) = t ^ 2 + 1 := by
    rw [Complex.normSq_apply]; simp; ring
  have h2 : Complex.normSq ((t : ℂ) + Complex.I) = t ^ 2 + 1 := by
    rw [Complex.normSq_apply]; simp; ring
  have hpos : (0 : ℝ) < t ^ 2 + 1 := by positivity
  have hsq : Complex.normSq (((t : ℂ) - Complex.I) / ((t : ℂ) + Complex.I)) = 1 := by
    rw [Complex.normSq_div, h1, h2]; field_simp
  rw [← Real.sqrt_one, ← hsq, Complex.norm_def]
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
