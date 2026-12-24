---
title: "Çözümler"
source: content/N12-spectral-theory/09-min-max/solutions.md
source_hash: "6b476cfd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mmax-opening
1. $I_j = \int x^{2j} e^{-ax^2} \, dx$ olsun, dolayısıyla $I_{j+1} = \frac{2j+1}{2a} I_j$'dir. $u = x e^{-ax^2/2}$ için $\lVert u \rVert^2 = I_1$'dir, $u' = (1 - a x^2) e^{-ax^2/2}$ eşitliği $\lVert u' \rVert^2 = I_0 - 2a I_1 + a^2 I_2 = \frac{3a}{2} I_1$ verir ve $\lVert x^2 u \rVert^2 = I_3 = \frac{15}{4a^2} I_1$'dir. Oranın $\frac32 - \frac{15}{2a^3}$ türevi $a^3 = 5$'te sıfırdır ve orada değer $\frac32 5^{1/3} + \frac34 5^{1/3} = \frac94 \cdot 5^{1/3} \approx 3.8475$'tir.
2. Çift fonksiyon olan en iyi Gauss fonksiyonuyla tek fonksiyon olan en iyi deneme fonksiyonunun gerdiği uzay. İki fonksiyon $L^2$'de ortogonaldir; $u_1' \overline{u_2'}$ ve $x^4 u_1 \overline{u_2}$ tek fonksiyon olduğundan $q$ için de ortogonaldir. Demek ki gerdikleri uzayda oran, $1.0817$ ile $3.8475$'in bir ağırlıklı ortalamasıdır, yani en çok $3.8475$'tir ve @eq:mmax-mu, $k = 2$ ile $\mu_2 \le 3.85$ verir.
:::

::: answer chk:mmax-principle
1. $\sigma(A) = [0, 1]$'in yalıtılmış noktası yoktur, dolayısıyla $\sigma_{ess}(A) = [0, 1]$ ve $\Sigma = 0$'dır. $0$'ın altında özdeğer yoktur, dolayısıyla @thm:mmax-min-max teoreminin 2. maddesi gereğince her $k$ için $\mu_k(A) = 0$'dır. $u \ne 0$ için $q(u) = \int_0^1 x |u|^2 \, dx > 0$'dır, dolayısıyla herhangi bir $L \ne 0$ alt uzayı üzerindeki supremum pozitiftir ve $0$ infimumuna ulaşılmaz.
2. Kompakt rezolventle $\sigma_{ess}(A) = \emptyset$'dir, dolayısıyla $\Sigma = \infty$'dur, her $\mu_k$ bir özdeğerdir ve @thm:mmax-min-max gereğince $\mu_k \to \Sigma = \infty$'dur.
:::

::: answer chk:mmax-consequences
1. $N(\lambda, A)$, $\lambda > 0$ için $\pi k < \sqrt\lambda$ olan $k \ge 1$'lerin sayısıdır, $\lambda \le 0$ için $0$'dır. $\sqrt{100}/\pi \approx 3.18$ olduğundan $N(100, A) = 3$'tür.
2. $L \subset Q(A')$, $u \in L$, $u \ne 0$ için $q'(u) < \lambda \lVert u \rVert^2$'yi sağlasın. O zaman $L \subset Q(A)$ ve $q(u) \le q'(u) < \lambda \lVert u \rVert^2$'dir. Demek ki @lem:mmax-glazman içinde $A'$ için sayılan her alt uzay $A$ için de sayılır ve $N(\lambda, A') \le N(\lambda, A)$'dır.
:::

::: answer chk:mmax-bracketing
1. Her parçanın Dirichlet özdeğerleri $\pi^2 k^2$, $k \ge 1$, Neumann özdeğerleri $\pi^2 k^2$, $k \ge 0$'dır. Demek ki $N_D(\lambda) = 2 \# \{ k \ge 1 : \pi^2 k^2 < \lambda \}$ ve $N_N(\lambda) = 2 \# \{ k \ge 0 : \pi^2 k^2 < \lambda \}$'dır. $(0, 2)$ için özdeğerler $\pi^2 k^2 / 4$'tür. $\lambda = 50$'de $\lambda / \pi^2 \approx 5.07$'dir, dolayısıyla $N_D = 4$, $N(\lambda, -\Delta_{(0,2)}) = 4$ ($k = 1, \ldots, 4$), $(0, 2)$'nin Neumann sayısı $5$ ($k = 0, \ldots, 4$) ve $N_N = 6$'dır: $4 \le 4 \le 5 \le 6$.
2. Her Neumann parçasının $0$ özdeğeri vardır, dolayısıyla her $\lambda > 0$ için $N_N(\lambda) \ge m$'dir. Bir $\mu_1 \ge \lambda$ alt sınırı $N(\lambda) = 0$ olmasını gerektirirdi ve $N(\lambda) \le N_N(\lambda)$ bunu hiçbir zaman vermez.
:::

::: answer chk:mmax-ritz
1. $e^{-x^2/2}$ ve $x^2 e^{-x^2/2}$, $1$ ve $5$ özdeğerli özvektörler olan $g_0$ ve $g_2$ Hermite fonksiyonlarıyla aynı uzayı gerer. $g_0, g_2$ ortonormal tabanında sıkıştırma $\operatorname{diag}(1, 5)$'tir, dolayısıyla Ritz değerleri $1$ ve $5$'tir, ikisi de kesindir.
2. $e = \frac{1 + 3}{2} = 2$, $\lVert A u \rVert^2 = \frac{1 + 9}{2} = 5$'tir ve formül $2 - \frac{1}{3} = \frac53 > 1 = \mu_1$ verir. $\nu \le \inf(\sigma(A) \setminus \{ \mu_1 \}) = 3$ varsayımı bozulur: $u$'nun $g_1$ yönünde bir bileşeni vardır ve $\nu = 5$'e yalnızca çift fonksiyonlar üzerinde izin vardır.
:::

::: answer chk:mmax-bound-states
1. Örtüşen desteklerle $\langle \varphi_{R_j}, H \varphi_{R_k} \rangle$ çapraz terimleri sıfır olmaz ve pozitif olabilir. O zaman gerilen uzaydaki oran, tek tek fonksiyonların oranlarıyla denetlenemez ve fonksiyonlar bağımsız bile olmayabilir.
2. $c = 2$'dir, dolayısıyla $E(0.01) \approx -\frac{10^{-4}}{4} \cdot 4 = -10^{-4}$'tür. $k^2 + \kappa^2 = 0.01$ ile $k \tan k = \kappa$'dan elde edilen kesin değer yaklaşık $-0.99 \cdot 10^{-4}$'tür.
:::

::: answer chk:mmax-computing
1. $k = 3$ ile @eq:mmax-quartic-lower, $\mu_4 \ge \frac34 \cdot 7^{4/3} \approx 10.04 > 10$ verir, dolayısıyla en çok $\mu_1, \mu_2, \mu_3$, $10$'un altındadır.
2. $n = 2$ için, $g_1$ tek fonksiyon olduğundan, Ritz vektörü $g_0$'dır. O zaman $e = \frac54$ ve $\lVert A g_0 \rVert^2 - e^2 = \frac72$'dir; bu, $\nu - e \approx 2.00$ aralığına göre büyük bir artıktır, dolayısıyla sınır $1.25 - 1.75 = -0.50$'dir.
:::

::: answer chk:mmax-link-n11
1. $c \ge 0$ için $a(u, u) \ge 0$'dır ve $\langle u, u \rangle_\rho \le \langle u, u \rangle_{\tilde \rho}$'dur, dolayısıyla her $u$ için $\rho$'lu oran en az $\tilde \rho$'lu oran kadardır. $E$ üzerindeki maksimumu, sonra da $E$'ler üzerinden minimumu alın.
2. Kompakt rezolventle minimuma ilk $k$ özfonksiyonun gerdiği uzayda ulaşılır ve sonlu boyutlu bir alt uzayda oran, maksimumuna kompakt birim küre üzerinde ulaşır. @eq:mmax-mu içinde, $\mu_k = \Sigma$ olduğunda, infimuma ulaşılmayabilir (@chk:mmax-principle).
:::

::: solution exr:mmax-interval-trial
$u = x(1 - x) \in H_0^1(0, 1)$ için $\lVert u' \rVert^2 = \int_0^1 (1 - 2x)^2 \, dx = \frac13$ ve $\lVert u \rVert^2 = \frac{1}{30}$'dur, dolayısıyla oran $10$'dur. $u = \sin \pi x + b \sin 3\pi x$ için iki terim $L^2$'de ve $q$ için ortogonaldir, dolayısıyla oran $\pi^2 \frac{1 + 9 b^2}{1 + b^2}$'dir. İki fonksiyon da $Q(A)$'dadır, dolayısıyla @eq:mmax-mu gereğince, $k = 1$ ile, oranları en az $\mu_1 = \pi^2$'dir; ikincisi yalnızca $b = 0$ için $\pi^2$'ye eşittir.
:::

::: solution exr:mmax-two-dimensional
$L$, @eq:mmax-mu içindeki, $k = 2$ için olan alt uzaylardan biridir, dolayısıyla $\mu_2 \le \sup_L q(u)/\lVert u \rVert^2$'dir. $u = x(1 - x)$ ve $v = x(1 - x)(1 - 2x)$ olsun. $x = \frac12$'ye göre $u$ çift fonksiyon, $v$ tek fonksiyondur, dolayısıyla $\langle u, v \rangle = 0$ ve $\langle u', v' \rangle = 0$'dır. $t = x - \frac12$ ile $v = -2t(\frac14 - t^2)$'dir ve $\lVert v \rVert^2 = \frac{1}{210}$, $\lVert v' \rVert^2 = \frac15$'tir, dolayısıyla $v$'nin oranı $42$'dir. $w = \alpha u + \beta v$ için
$$ \frac{q(w)}{\lVert w \rVert^2} = \frac{\frac13 |\alpha|^2 + \frac15 |\beta|^2}{\frac1{30} |\alpha|^2 + \frac1{210} |\beta|^2} $$
$10$ ile $42$'nin bir ağırlıklı ortalamasıdır ve en büyük değeri $42$'dir. Demek ki $\mu_2 \le 42$'dir; gerçek değer $4\pi^2 \approx 39.48$'dir.
:::

::: solution exr:mmax-intervals
$u \in C_c^\infty(a, b)$ için $0$ ile genişletilmiş fonksiyon $C_c^\infty(c, d)$'dedir ve $u$ ile $u'$'nün $L^2$ normları aynı kalır. İki uzay da $H^1$ normundaki kapanışlardır, dolayısıyla genişletme $H_0^1(a, b)$'yi $H_0^1(c, d)$'nin içine izometrik olarak götürür ve $\lVert u' \rVert^2$'yi korur. @cor:mmax-monotone sonucunun 2. maddesi $\mu_k(c, d) \le \mu_k(a, b)$, yani $\frac{\pi^2 k^2}{(d - c)^2} \le \frac{\pi^2 k^2}{(b - a)^2}$ verir; $d - c \ge b - a$ olduğundan bu doğrudur.
:::

::: solution exr:mmax-square-count
@ex:qfrm-box gereğince $2 \sin \pi j x \sin \pi k y$, $j, k \ge 1$, fonksiyonları $\pi^2 (j^2 + k^2)$ özdeğerli özvektörlerden oluşan bir ortonormal taban oluşturur. Demek ki $\operatorname{ran} E((-\infty, \lambda))$'yı $\pi^2(j^2 + k^2) < \lambda$ olanlar gerer ve $N(\lambda)$ çiftleri sayar. $\lambda = 100$ için $j^2 + k^2 < 10.13$ koşulu $(1,1), (1,2), (2,1), (2,2), (1,3), (3,1)$ verir, dolayısıyla $N(100) = 6$'dır. $\lambda = 200$ için $j^2 + k^2 < 20.26$ koşulu $(2,3), (3,2), (1,4), (4,1), (3,3), (2,4), (4,2)$'yi ekler, dolayısıyla $N(200) = 13$'tür. $\lambda / (4\pi)$ değerleri $7.96$ ve $15.92$'dir. Sayılar bunlardan küçüktür; fark, @eq:eei-weyl-two içindeki $\sqrt\lambda / \pi$ sınır teriminin mertebesindendir.
:::

::: solution exr:mmax-core
1. $C$, Dirichlet Laplasyeninin form tanım kümesi olan $H_0^1(0, 1)$'in içindedir ve orada Neumann formu Dirichlet formudur. $C$, Dirichlet formunun bir öz tanım kümesidir, dolayısıyla Dirichlet Laplasyeni için @prop:mmax-core gereğince sağ taraf onun $k$ numaralı özdeğeri $\pi^2 k^2$'dir, oysa $\mu_k(A) = \pi^2 (k - 1)^2$'dir.
2. İspat, sonlu boyutlu herhangi bir $L \subset Q(A)$'nın bir ortonormal tabanına, form normunda, $C$'nin elemanlarıyla yaklaşır. Bu, $1$'in gerdiği $L$ için geçersizdir. Burada form normu $H^1(0, 1)$'in normudur. $C$'nin bu normdaki kapanışı, elemanları uçlarda $0$ değerini alan sürekli fonksiyonlar olan $H_0^1(0, 1)$'dir, dolayısıyla $1$ bir limit değildir. O hâlde $C$, $A$'nın formunun bir öz tanım kümesi değildir.
:::

::: solution exr:mmax-monotone
1. $C \subset Q(A)$, $q'$ formunun, üzerinde $q \le q'$ olan bir öz tanım kümesi olsun. $A'$ için @prop:mmax-core gereğince $\mu_k(A')$, $\sup_L q'(u)/\lVert u \rVert^2$'nin $k$ boyutlu $L \subset C$ alt uzayları üzerinden infimumudur. Böyle her $L$, $Q(A)$'nın içindedir, dolayısıyla @eq:mmax-mu gereğince $\mu_k(A) \le \sup_L q(u) / \lVert u \rVert^2 \le \sup_L q'(u)/\lVert u \rVert^2$'dir. $L$ üzerinden infimum alın. $A \le A'$ ise $C = Q(A')$ alın.
2. @prop:qfrm-domain-inclusion gereğince $0$ ile genişletme, normu ve formu koruyan, birebir ve doğrusal bir $Q_U \to Q_V$ dönüşümüdür. $k$ boyutlu her $L \subset Q_U$ alt uzayını, $Q_V$'nin aynı oranları olan $k$ boyutlu bir alt uzayına götürür, dolayısıyla $\mu_k(-\Delta_V) \le \sup_L q_U(u)/\lVert u \rVert^2$'dir. $L$ üzerinden infimum alın.
:::

::: solution exr:mmax-ritz
$u = \sum_j c_j \varphi_j$ için $q(u) = \langle c, h c \rangle$ ve $\lVert u \rVert = |c|$'dir. $c^{(1)}, \ldots, c^{(k)}$, $h$'nin $\nu_1, \ldots, \nu_k$ için ortonormal özvektörleri olsun ve $M \subset L$, bunlara karşılık gelen $u$'ların gerdiği uzay olsun. Boyutu $k$'dir ve üzerinde $\langle c, h c \rangle \le \nu_k |c|^2$'dir, dolayısıyla @eq:mmax-mu, $\mu_k(A) \le \nu_k$ verir. $L \subset L'$ için $L$'nin tabanını $L'$'nün bir ortonormal tabanına genişletin. O zaman $h$, $L'$'nün $h'$ matrisinin sol üst $n \times n$ bloğudur. @thm:man-courant-fischer gereğince $\nu'_k$, $h'$'nün en büyük Rayleigh bölümünün, $\mathbb{C}^{n'}$'nün $k$ boyutlu alt uzayları üzerinden minimumudur. $\mathbb{C}^n \times \{ 0 \}$'ın alt uzayları $h$ için olan değerleri verir, dolayısıyla $\nu'_k \le \nu_k$'dir.
:::

::: solution exr:mmax-hydrogen
1. @thm:cvar-polar gereğince $\int_{\mathbb{R}^3} f(|x|) \, dx = 4\pi \int_0^\infty r^2 f(r) \, dr$'dir. Demek ki $\lVert u_a \rVert^2 = 4\pi \int_0^\infty r^2 e^{-ar^2} \, dr = (\pi/a)^{3/2}$'dir. $\nabla u_a = -a x u_a$ olduğundan ve her koordinat $\frac{1}{2a} \lVert u_a \rVert^2$ kadar katkıda bulunduğundan $\lVert \nabla u_a \rVert^2 = a^2 \cdot \frac{3}{2a} \lVert u_a \rVert^2 = \frac{3a}{2} \lVert u_a \rVert^2$'dir. Son olarak $\int |u_a|^2 / |x| \, dx = 4\pi \int_0^\infty r e^{-ar^2} \, dr = 2\pi/a$'dır.
2. $u = e^{-b|x|}$ için $\lVert u \rVert^2 = 4\pi \int_0^\infty r^2 e^{-2br} \, dr = \pi / b^3$'tür, $|\nabla u| = b u$ eşitliği $\lVert \nabla u \rVert^2 = \pi / b$ verir ve $\int u^2 / |x| \, dx = 4\pi \int_0^\infty r e^{-2br} \, dr = \pi / b^2$'dir. Demek ki oran $b^2 - b$'dir; en küçük değerini $b = \frac12$'de alır ve bu değer $-\frac14$'tür. $r > 0$ için $\Delta u = u'' + \frac2r u' = (b^2 - \frac{2b}{r}) u$'dur, dolayısıyla $b = \frac12$ için $-\Delta u - u/|x| = (-b^2 + \frac{2b - 1}{r}) u = -\frac14 u$'dur. Fonksiyon, gradyanı sınırlı bir Lipschitz fonksiyonudur, dolayısıyla bu aynı zamanda $\mathbb{R}^3$ üzerindeki distribüsyonel Laplasyendir ve $1/r^2$, $0$'ın yakınında integrallenebilir olduğundan $L^2$'dedir. Demek ki $u \in H^2(\mathbb{R}^3) = D(H)$ ve $H u = -\frac14 u$'dur.
:::

::: solution exr:mmax-triangle
1. $T \subset S$'dir, dolayısıyla @cor:mmax-monotone sonucunun 2. maddesi uygulanır.
2. Fonksiyona $w$ diyelim. Her terim $x = 0$, $y = 0$, $x = 1$ ve $y = 1$ üzerinde sıfırdır ve $w(x, x) = 0$'dır, dolayısıyla $w$, $y = 0$, $x = 1$ ve $y = x$ üzerinde bulunan $\partial T$ üzerinde sıfırdır. İki terim de $-\Delta w = \pi^2 (j^2 + k^2) w$'yu sağlar. Fonksiyon $\bar T$ üzerinde pürüzsüzdür ve dışbükey $T$ kümesinin sınırında sıfırdır, dolayısıyla $w \in Q_T$'dir. Kısmi integrasyon $v \in C_c^\infty(T)$ için, yoğunluktan da $v \in Q_T$ için, $q_T(v, w) = \langle v, -\Delta w \rangle$ verir, dolayısıyla @thm:qfrm-representation teoreminin 4. maddesi, $\pi^2(j^2 + k^2)$ özdeğeriyle $w \in D(-\Delta_T)$ verir. En küçüğü, $j = 2$, $k = 1$ için, $5\pi^2$'dir.
3. $u \in C_c^\infty(T)$ için $\tilde u$ genişlemesi $C_c^\infty(S)$'dedir, çünkü $u$'nun desteği köşegenden uzak kalır; ayrıca $\lVert \tilde u \rVert^2 = 2 \lVert u \rVert^2$ ve $q_S(\tilde u) = 2 q_T(u)$'dur. Yoğunluktan, genişletme $Q_T$'yi aynı oranlarla $Q_S$'nin antisimetrik fonksiyonlarının içine götürür. @ex:qfrm-box örneğindeki gibi $\tilde u = \sum 2 c_{jk} \sin \pi j x \sin \pi k y$ açılımını yazın. Antisimetri $c_{kj} = -c_{jk}$ verir, dolayısıyla $c_{jj} = 0$'dır ve @eq:mmax-form-measure gereğince
$$ q_S(\tilde u) = \sum_{j, k} \pi^2 (j^2 + k^2) |c_{jk}|^2 \ge 5\pi^2 \sum_{j, k} |c_{jk}|^2 = 5\pi^2 \lVert \tilde u \rVert^2 . $$
Demek ki $Q_T$ üzerinde $q_T(u) \ge 5\pi^2 \lVert u \rVert^2$ ve $\mu_1(-\Delta_T) \ge 5\pi^2$'dir. 2. maddeyle birlikte $\mu_1(-\Delta_T) = 5\pi^2$'dir.
:::

::: solution exr:mmax-temple
@prop:spub-integral gereğince $\int t \, d\mu_u = e$ ve $\int t^2 \, d\mu_u = \lVert A u \rVert^2 = \delta^2 + e^2$'dir.

1. $\int (t - \alpha)(t - \beta) \, d\mu_u = \delta^2 + e^2 - (\alpha + \beta) e + \alpha\beta = \delta^2 - (e - \alpha)(\beta - e)$'dir. İntegrali alınan fonksiyon $(\alpha, \beta)$ dışında $\ge 0$'dır. $\mu_u((\alpha, \beta)) = 0$ ise integral $\ge 0$ ve $\delta^2 \ge (e - \alpha)(\beta - e)$'dir.
2. $\sigma(A) \subset (-\infty, \alpha] \cup \{ \mu \} \cup [\beta, \infty)$ üzerinde $(t - \mu)(t - \beta)$ ve $(t - \mu)(t - \alpha)$'nın ikisi de $\ge 0$'dır. İntegral almak $\delta^2 + e^2 - (\mu + \beta) e + \mu\beta \ge 0$, yani $\mu(\beta - e) \ge \beta e - e^2 - \delta^2$ verir, dolayısıyla $\mu \ge e - \frac{\delta^2}{\beta - e}$'dir. Aynı biçimde $\mu (e - \alpha) \le e^2 + \delta^2 - \alpha e$'dir, dolayısıyla $\mu \le e + \frac{\delta^2}{e - \alpha}$'dır.
3. $\alpha < \inf \sigma(A)$ ise koşul, $\mu = \mu_1 = \inf \sigma(A)$ ve $\beta \le \inf(\sigma(A) \setminus \{ \mu_1 \})$ olduğunu söyler ve $e > \alpha$ her zaman geçerlidir. $\beta = \nu$ ile soldaki eşitsizlik @eq:mmax-temple içindekidir.
:::

::: solution exr:mmax-square-well
1. $\varphi_j$ süreklidir, parçalı pürüzsüzdür ve $(-1, 1)$ dışında sıfırdır, dolayısıyla $\varphi_j \in H^1(\mathbb{R}) = Q(H_\lambda)$'dır. $(-1, 1)$ üzerinde bunlar, $(j\pi/2)^2$ özdeğerli Dirichlet özfonksiyonlarıdır ve $L^2$'de ve $\int u' \bar v'$ için ortogonaldir. $j\pi/2 < \sqrt\lambda$ olan $j$'ler üzerinden $u = \sum c_j \varphi_j$ için, $u \ne 0$ ise $q(u) = \sum |c_j|^2 ((j\pi/2)^2 - \lambda) \lVert \varphi_j \rVert^2 < 0$'dır ve @lem:mmax-glazman, $0$ düzeyiyle, sınırı verir.
2. $H_\lambda$, $u(x) \mapsto u(-x)$ ile değişmelidir, dolayısıyla her özuzay, çift fonksiyon ya da tek fonksiyon olan bir $u \in H^2 \subset C^1$ özfonksiyonu içerir. $[-1, 1]$ dışında $u'' = \kappa^2 u$ ve $u \in L^2$, soldaki işaret farkıyla, $u = B e^{-\kappa |x|}$ olmasını zorunlu kılar, dolayısıyla $u'(1) = -\kappa u(1)$'dir. İçeride $u'' = -(\lambda - \kappa^2) u$'dur. $\lambda - \kappa^2 \le 0$ ise $\mathbb{R}$ üzerinde $(u^2)'' = 2u'^2 + 2 u u'' \ge 0$'dır, $u^2$ dışbükeydir ve $0$'a yakınsar, dolayısıyla $u = 0$'dır. Demek ki $k^2 = \lambda - \kappa^2 \in (0, \lambda)$'dır ve $(-1, 1)$ üzerinde $u = \cos kx$ ya da $u = \sin kx$'tir. $1$'deki koşul $-k \sin k = -\kappa \cos k$, yani $k \tan k = \kappa$, ya da $k \cos k = -\kappa \sin k$, yani $-k \cot k = \kappa$'dır.
3. $(0, \sqrt\lambda)$ üzerinde $\kappa(k) = \sqrt{\lambda - k^2}$ azalır. $k \tan k$ yalnızca $(m\pi, m\pi + \frac\pi2)$ aralıklarında pozitif ve artandır, $0$'dan $\infty$'a gider; dolayısıyla $k \tan k - \kappa(k)$'nin, $m\pi < \sqrt\lambda$ olan böyle her aralıkta tam olarak bir sıfırı vardır ($k = \sqrt\lambda$'da $\kappa = 0$'dır). Aynı biçimde $-k \cot k = \kappa$'nın, $(m + \frac12)\pi < \sqrt\lambda$ olan her $((m + \frac12)\pi, (m+1)\pi)$ üzerinde yalnız bir çözümü vardır. İki denklem aynı $k$'de geçerli olamaz, çünkü $\tan^2 k = -1$ olanaksızdır, dolayısıyla her çözüm basit bir özdeğerdir. Sayı, $j\pi/2 < \sqrt\lambda$ olan $j \ge 0$'ların sayısıdır: $\cos$ için çift sayı olan $j = 2m$'ler, $\sin$ için tek sayı olan $j = 2m + 1$'ler. 1. madde bunların biri dışında hepsini bulur.
:::

::: solution exr:mmax-weak-existence
@sec:mmax-bound-states kısmındaki gibi, $V \in L^2$'dir, dolayısıyla $H_\lambda$, $\sigma_{ess} = [0, \infty)$ ile $H^2$ üzerinde öz-eşleniktir ve formu $H^1$ üzerinde $\lVert u' \rVert^2 + \lambda \int V |u|^2$'dir. $u = e^{-\varepsilon |x|}$ için $\lVert u \rVert^2 = 1/\varepsilon$ ve $\lVert u' \rVert^2 = \varepsilon$'dur, dolayısıyla
$$ \frac{q_\lambda(u)}{\lVert u \rVert^2} = \varepsilon^2 + \lambda \varepsilon \, I(\varepsilon) , \qquad I(\varepsilon) = \int V e^{-2\varepsilon |x|} \, dx . $$
$|V e^{-2\varepsilon|x|}| \le |V|$ olduğundan baskın yakınsaklık (@thm:mct-dominated), $\varepsilon \to 0$ iken $I(\varepsilon) \to -c$ verir. $\lambda$'yı sabit tutalım ve $\varepsilon < \lambda c/2$'yi $I(\varepsilon) < -c/2$ olacak kadar küçük alalım. O zaman oran $< \varepsilon(\varepsilon - \lambda c/2) < 0$'dır, dolayısıyla @thm:mmax-min-max gereğince $\mu_1(H_\lambda) < 0$ bir özdeğerdir. $\varepsilon = \lambda c/2$ ile oran $\frac{\lambda^2 c^2}{4} + \frac{\lambda^2 c}{2} I(\lambda c/2) = -\frac{\lambda^2 c^2}{4} + o(\lambda^2)$'dir.
:::

::: solution exr:mmax-two-dimensions
1. $V$ sınırlıdır ve desteği kompakttır, dolayısıyla $V \in L^2(\mathbb{R}^2)$'dir ve $n = 2$ ile @thm:essp-schrodinger uygulanır. @sec:mmax-bound-states kısmındaki gibi, form $H^1(\mathbb{R}^2)$ üzerinde $\lVert \nabla u \rVert^2 + \lambda \int V |u|^2$'dir.
2. $\varphi$, kompakt destekli bir Lipschitz fonksiyonudur, dolayısıyla $\varphi \in H^1$'dir ve $1 < |x| < R$ üzerinde $\nabla \varphi = -x / (|x|^2 \log R)$'dir. Demek ki $\lVert \nabla \varphi \rVert^2 = \int_1^R \frac{2\pi r}{r^2 \log^2 R} \, dr = \frac{2\pi}{\log R}$'dir. $0 \le \varphi \le 1$ ve destek, yarıçapı $R$ olan diskte olduğundan $\lVert \varphi \rVert^2 \le \pi R^2$'dir.
3. $V$'nin desteği üzerinde $\varphi = 1$'dir, dolayısıyla $q(\varphi) = \frac{2\pi}{\log R} - \lambda c$'dir. $\log R = \frac{4\pi}{\lambda c}$ ile $q(\varphi) = -\frac{\lambda c}{2}$ ve $\mu_1(H) \le q(\varphi)/\lVert \varphi \rVert^2 \le -\frac{\lambda c}{2\pi R^2} = -\frac{\lambda c}{2\pi} e^{-8\pi/(\lambda c)}$'dir. $\sigma_{ess}(H) = [0, \infty)$ olduğundan bu, negatif bir özdeğerdir. Simon [@simon1976], $\lambda \to 0$ iken $\log(-E) \sim -4\pi/(\lambda c)$ olduğunu gösterir, dolayısıyla $8\pi$ üssü keskin değildir. $\log R = 2\pi(1 + \theta)/(\lambda c)$ seçimi her $\theta > 0$ için $E \le -\frac{\lambda c \theta}{\pi (1 + \theta)} e^{-4\pi(1 + \theta)/(\lambda c)}$ verir.
4. İki boyutta $\lVert \nabla u \rVert^2$, $u(x) \mapsto u(x/R)$ altında değişmezdir. $u = e^{-\varepsilon |x|}$ için, her $\varepsilon$ için $\lVert \nabla u \rVert^2 = \frac\pi2$'dir, dolayısıyla $q(u) \to \frac\pi2 - \lambda c$'dir ve bu, yalnızca $\lambda c > \frac\pi2$ için negatiftir. Logaritma, kinetik enerjiyi küçük yapar.
:::

::: solution exr:mmax-weyl-box
1. $R$'nin Dirichlet özdeğerleri $j, k \ge 1$ ile $\pi^2 (j^2/a^2 + k^2/b^2)$'dir, Neumann özdeğerleri de $j, k \ge 0$ ile aynıdır (@ex:qfrm-box, @prop:qfrm-neumann-box). $Z = \{ (x, y) : x, y > 0, \ x^2/a^2 + y^2/b^2 < \lambda/\pi^2 \}$ olsun; alanı $\frac{ab}{4\pi} \lambda$'dır. $j, k \ge 1$ olan, $Z$'deki bir $(j, k)$ noktası $Z$'nin içindeki bir birim karenin sağ üst köşesidir, dolayısıyla Dirichlet sayısı en çok alan kadardır. Sol alt köşeleri $j, k \ge 0$, $j^2/a^2 + k^2/b^2 < \lambda/\pi^2$ olan $(j, k)$'ler olan birim kareler $Z$'yi örter, dolayısıyla Neumann sayısı en az alan kadardır. İki sayının farkı, $j = 0$ ya da $k = 0$ olan noktalardır; bunlar en çok $(a + b)\sqrt\lambda/\pi + 1$ tanedir. Demek ki ikisi de $\frac{ab}{4\pi}\lambda + O(\sqrt\lambda)$'dır.
2. $U$, kenarı $s$ olan $m$ tane $R_1, \ldots, R_m$ karesinden oluşsun, dolayısıyla $|U| = m s^2$ ve $W = U$'dur. @thm:mmax-bracketing teoreminin 1. maddesi $N_D(\lambda) \le N(\lambda, -\Delta_U)$, 2. maddesi $N(\lambda, -\Delta_U) \le N_N(\lambda)$ verir. Bu alıştırmanın 1. maddesi gereğince $N_D$ ve $N_N$'nin ikisi de $m (\frac{s^2}{4\pi}\lambda + O(\sqrt\lambda)) = \frac{|U|}{4\pi}\lambda + O(\sqrt\lambda)$'dır. $\lambda$'ya bölün.
3. $U_j^-$, $U$'nun içindeki kapalı ızgara karelerinin birleşiminin içi, $U_j^+$ da $\bar U$ ile kesişen kapalı ızgara karelerinin birleşiminin içi olsun. O zaman $U_j^- \subset U \subset U_j^+$'dır ve bölgeye göre monotonluk, $U \subset V$ için $N(\lambda, -\Delta_U) \le N(\lambda, -\Delta_V)$ biçiminde, $N(\lambda, -\Delta_{U_j^-}) \le N(\lambda, -\Delta_U) \le N(\lambda, -\Delta_{U_j^+})$ verir. 2. madde gereğince $N(\lambda, -\Delta_U)/\lambda$'nın alt ve üst limitleri $|U_j^-|/(4\pi)$ ile $|U_j^+|/(4\pi)$ arasındadır. $\bar U$ ile kesişen ve $U$'nun içinde olmayan bir kapalı kare bağlantılıdır ve $\bar U$'nun ve $U$'nun tümleyeninin noktalarını içerir, dolayısıyla $\partial U$ ile kesişir. Demek ki $|U_j^+| - |U_j^-| \to 0$'dır ve ikisi de $|U|$'ya yakınsar.
:::

::: solution exr:mmax-fischer1905
1. $\rho(u) = q(u)/\lVert u \rVert^2$ yazalım. $y_1, \ldots, y_{k-1}$'i ve $k$ boyutlu bir $L \subset Q(A)$ alt uzayını sabit tutalım. $u \perp y_j$ koşulları $L$'den, boyutu $\ge 1$ olan bir alt uzay keser, dolayısıyla sağdaki infimum bir $u \in L$ için en çok $\rho(u) \le \sup_L \rho$'dur. $L$ üzerinden infimum, sonra $y_j$'ler üzerinden supremum almak “$\ge$” verir. “$\le$” için $\varepsilon > 0$ ve $P = E((-\infty, \mu_k - \varepsilon))$ olsun. @eq:mmax-counting-mu gereğince $\dim \operatorname{ran} P = N(\mu_k - \varepsilon, A) \le k - 1$'dir, dolayısıyla $\operatorname{ran} P$'yi geren $y_1, \ldots, y_{k-1}$ seçebiliriz. $u \in Q(A)$ bunlara ortogonalse $\mu_u$, $[\mu_k - \varepsilon, \infty)$ üzerinde taşınır ve @eq:mmax-form-measure gereğince $\rho(u) \ge \mu_k - \varepsilon$'dur. $\varepsilon \to 0$ yapın.
2. Birinci eşitsizlik geçerlidir, çünkü @eq:mmax-mu içindekinden daha az deneme alt uzayı vardır. İkincisi için $L \subset Q(A)$'nın boyutu $k + m$ olsun. $m$ tane $u \perp z_j$ koşulu $L$'den, boyutu en az $k$ olan bir alt uzay keser ve bunun $k$ boyutlu herhangi bir $L'$ alt uzayı için $\sup_{L'} \rho \le \sup_L \rho$'dur. Demek ki $\mu_k(A; z_1, \ldots, z_m) \le \sup_L \rho$'dur. $L$ üzerinden infimum alın.
:::

::: solution exr:mmax-temple1928
1. $\mu_1$ ve $\nu$ için özvektörlerle $u = \alpha \varphi_1 + \beta \varphi_\nu$ ise $\mu_u = |\alpha|^2 \delta_{\mu_1} + |\beta|^2 \delta_\nu$'dür, @thm:mmax-temple ispatındaki integral $0$'dır ve her adım bir eşitliktir.
2. Böyle bir ölçü varsa eşitsizliği @thm:mmax-temple ispatı verir. Desteği $[\mu_1, \infty)$'un içindedir, dolayısıyla $\mu_1 \le e$'dir ve $\mu_1 = e$, onu $s = e^2$ ile $\delta_e$ yapardı. Tersine, $e - (s - e^2)/(\nu - e) \le \mu_1 < e$ olsun, $t = e + (s - e^2)/(e - \mu_1)$ ve $p = (t - e)/(t - \mu_1) \in (0, 1)$ olsun. O zaman $p \delta_{\mu_1} + (1 - p) \delta_t$'nin ortalaması $e$, varyansı $p(1 - p)(t - \mu_1)^2 = (t - e)(e - \mu_1) = s - e^2$'dir ve $t \ge \nu$, varsayılan eşitsizliktir.
3. $m$, $e - (s - e^2)/(\nu - e)$ Temple değeri olsun ve 2. maddedeki $t$ ve $p$'yi $\mu_1 = m$ ile alın, dolayısıyla $t = \nu$'dür. $\mathbb{C}^2$ üzerinde $A = \operatorname{diag}(m, \nu)$ ve $u = (\sqrt p, \sqrt{1 - p})$ olsun. O zaman $\langle u, A u \rangle = e$, $\lVert A u \rVert^2 = s$, $\nu \le \inf(\sigma(A) \setminus \{ m \})$ ve $\mu_1 = m$'dir. Yalnızca $e$, $s$ ve $\nu$'ye bağlı olan geçerli bir alt sınır burada $\le m$ olmalıdır, dolayısıyla Temple'ınkinden daha iyi değildir.
:::

::: solution exr:mmax-compute-quartic
$\nu = \frac34 \cdot 3^{4/3} \approx 3.2450615332$ ile `Quartic`, $n = 2$ için $1.25$ ve $-0.504$, $n = 4$ için $1.071091654200$ ve $0.904398942895$ sınırlarını verir, dolayısıyla $n = 4$, alt sınırın pozitif olduğu en küçük çift sayıdır (bütün $n$'lerin en küçüğü ise $n = 3$'tür). Sınırlar arasındaki aralık $n = 24$'te $1.5 \cdot 10^{-5}$, sınırların $1.060362156663$ ve $1.060358352786$ olduğu $n = 26$'da $3.8 \cdot 10^{-6}$'dır, dolayısıyla $n = 26$, sınırların en çok $10^{-5}$ hatayla uyuştuğu en küçük çift sayıdır. $n = 30$'da aralık $6.1 \cdot 10^{-6}$'dır: alt sınırlar düzenli olarak artmaz ve en çok $10^{-6}$ hatayla uyuşma ilk kez $n = 34$'te gelir.

Gerçek $\mu_2$, @eq:mmax-temple içinde yalnızca paydayı değiştirir. $e$'den alt sınıra olan uzaklık $(\nu - e)/(\mu_2 - e)$ ile çarpılır; bu, $n = 4$ için $0.797$, büyük $n$ için $0.7975$'tir. Demek ki alt sınır $n = 4$'te $0.9044$'ten $0.9383$'e, $n = 24$'te $1.0603468962$'den $1.0603499884$'e yükselir: hatanın beşte biri gider ve büyüklük mertebesi kalır. Doğruluğu $\nu$ değil, artık belirler.
:::

::: solution exr:mmax-lean-top
$\mathbb{R}$ üzerinde `RCLike.re` birim dönüşümdür, dolayısıyla Mathlib'in önermesi `simp`'ten sonra istediğimiz önerme olur.

```lean
import Mathlib

open scoped RealInnerProductSpace

variable {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
  [FiniteDimensional ℝ E] [Nontrivial E]

/-- The largest Rayleigh quotient of a symmetric operator is an eigenvalue. -/
theorem iSup_rayleigh_hasEigenvalue (T : E →ₗ[ℝ] E) (hT : T.IsSymmetric) :
    Module.End.HasEigenvalue T (⨆ x : { x : E // x ≠ 0 }, ⟪T x, x⟫ / ‖(x : E)‖ ^ 2) := by
  simpa using hT.hasEigenvalue_iSup_of_finiteDimensional
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
