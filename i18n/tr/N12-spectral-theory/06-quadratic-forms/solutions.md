---
title: "Çözümler"
source: content/N12-spectral-theory/06-quadratic-forms/solutions.md
source_hash: "7108147b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qfrm-forms
1. Alt sınır olarak $m = -C$ ile $\lVert u \rVert^2 \le \lVert u \rVert_q^2 = q(u) + (1 + C) \lVert u \rVert^2 \le (1 + 2C) \lVert u \rVert^2$'dir. Demek ki form normu $\mathcal{H}$'nin normuna denktir ve $Q(q) = \mathcal{H}$ bu normda tamdır.
2. $u_n - u = \frac1n \sin n\pi x$'tir, dolayısıyla $\lVert u_n - u \rVert^2 = \frac{1}{2n^2}$ ve $\lVert u_n - u \rVert = \frac{1}{\sqrt 2 \, n} \to 0$'dır. Ama her $n$ için $q(u_n - u) = \frac{1}{n^2} \int_0^1 n^2 \pi^2 \cos^2 n\pi x \, dx = \frac{\pi^2}{2}$'dir, dolayısıyla $u_n$ form normunda $u$'ya yakınsamaz.
:::

::: answer chk:qfrm-representation
1. $\langle u, A u \rangle = \sum_k (k\pi)^2 |u_k|^2$'dir ve @thm:qfrm-representation teoreminin 3. maddesi gereğince kapalı form, $Q(q) = D(A^{1/2}) = \{ u \in \ell^2 : \sum_k k^2 |u_k|^2 < \infty \}$ üzerinde $q(u) = \sum_k (k\pi)^2 |u_k|^2$'dir. Alt sınır $\pi^2$'dir.
2. $m = \pi^2$ ile kaydırılmış form, operatörü $A + 1 - \pi^2$ olan $q(u) + (1 - \pi^2) \lVert u \rVert^2$'dir. Demek ki $G = (A + 1 - \pi^2)^{-1}$, $k$-inci koordinat üzerinde $\big( (k^2 - 1)\pi^2 + 1 \big)^{-1}$ ile çarpmadır. Normu $1$'dir ve bu değere $k = 1$'de ulaşılır.
:::

::: answer chk:qfrm-friedrichs
1. $A_F$, $S$'nin kapalı bir genişlemesidir, dolayısıyla $\bar S$'yi genişletir. Öz-eşlenik $\bar S$ operatörünü genişleten öz-eşlenik bir operatör, @prop:sadj-maximal gereğince ona eşittir.
2. $D(A_F) \subset Q(\bar q_S) = H_0^1(0, 1)$'dir, dolayısıyla her $u \in D(A_F)$ için $u(0) = 0$'dır. $u = 1 + h x (1 - x)$ fonksiyonu için $u'(0) = h = h u(0)$ ve $u'(1) = -h = -h u(1)$'dir, dolayısıyla bu fonksiyon Robin operatörünün tanım kümesindedir ve $u(0) = 1$'dir.
:::

::: answer chk:qfrm-dirichlet
1. $w$ kapalı dilimde süreklidir ve iki kenarında $0$'dır, $\chi$ ise $|x| \ge \frac12$ için $0$'dır, dolayısıyla kapalı $\{ |w| \ge \varepsilon \} \cap \operatorname{supp} \chi$ kümesi $U$'nun kompakt bir alt kümesidir. Demek ki $\chi G_\varepsilon(w)$, $U$'da kompakt destekli bir $C^1$ fonksiyonudur ve @lem:qfrm-lattice lemmasının 2. maddesi gereğince $Q_U$'dadır. $G_\varepsilon(w) \nabla \chi + \chi G_\varepsilon'(w) \nabla w$ gradyanı baskın yakınsaklık gereğince $L^2$'de $w \nabla \chi + \chi \nabla w$'ye yakınsar, çünkü $|G_\varepsilon(w)| \le |w|$, $0 \le G_\varepsilon' \le 1$, $w > 0$ olan yerlerde $G_\varepsilon'(w) \to 1$'dir ve $|\nabla w| = \frac23 r^{-1/3}$ karesi integrallenebilirdir. Demek ki form normunda $\chi G_\varepsilon(w) \to v$'dir ve $v \in Q_U$'dur. $\Delta v$ sınırlı olduğundan @eq:qfrm-dirichlet-domain gereğince $v \in D(-\Delta_U)$'dur.
2. $(-1, 1) \times (0, 1)$ dikdörtgeni $U$'nun içindedir ve @ex:qfrm-box gereğince birinci özdeğeri $\pi^2 (\frac14 + 1) = \frac{5\pi^2}{4}$'tür. $(-1, 1)^2$ karesi $U$'yu içerir ve birinci özdeğeri $\pi^2 (\frac14 + \frac14) = \frac{\pi^2}{2}$'dir. @prop:qfrm-domain-inclusion gereğince $4.93 \approx \frac{\pi^2}{2} \le \lambda_1 \le \frac{5\pi^2}{4} \approx 12.34$'tür ve $9.6397$ bunların arasındadır.
:::

::: answer chk:qfrm-positivity
1. $T$ öz-eşlenik olduğundan $\langle u, T u \rangle$ gerçektir ve $|T u| \le T |u|$'dur, dolayısıyla $\langle u, T u \rangle \le \int |u| \, |T u| \, d\mu \le \langle |u|, T |u| \rangle$'dur. $\lVert |u| \rVert = \lVert u \rVert$ olduğundan $\lVert u \rVert^2$'den çıkarmak eşitsizliği verir.
2. $z_1 < \cdots < z_r$ sıfırlar olsun. Bunların arasındaki her aralıkta $|u| = \pm u$, $|u|' = \pm u'$ ile $C^1$ sınıfındandır. Demek ki $|u|$ sürekli ve parçalı $C^1$'dir, dolayısıyla hemen her yerde türevi $\operatorname{sign}(u) u'$ olan mutlak sürekli bir fonksiyondur. Bu türev $L^2$'dedir ve hemen her yerde $|(|u|)'| = |u'|$'dür, dolayısıyla integraller çakışır.
:::

::: answer chk:qfrm-extensions
1. $u \in D(A_K)$ için $b = u'(0) = u'(1) = u(1) - u(0)$ olsun. Kısmi integrasyon $\langle u, A_K u \rangle = -\int_0^1 \bar u u'' = \int_0^1 |u'|^2 - \big( \overline{u(1)} - \overline{u(0)} \big) b = \int_0^1 |u'|^2 - |u(1) - u(0)|^2$ verir. Cauchy-Schwarz eşitsizliği gereğince $|u(1) - u(0)|^2 = |\int_0^1 u'|^2 \le \int_0^1 |u'|^2$'dir ve eşitlik yalnızca sabit $u'$ için, yani $\ker A_K$ üzerinde sağlanır.
2. $u(0)$ değeri @eq:qfrm-trace-bound gereğince $H^1(0, 1)$ üzerinde süreklidir, dolayısıyla $u(0) = 0$ kapalı bir alt uzay tanımlar ve koşul kapanışta kalır. $u'(0)$ türevi form normu için sürekli değildir: $u'(0) = u'(1) = 0$ olan $C^1$ fonksiyonları $H^1(0, 1)$'de yoğundur, dolayısıyla Neumann koşulunu tanım kümesine koymak, kapanışı yine $q_N$ olan bir form verir. Koşul yalnızca operatörden çıkabilir.
:::

::: answer chk:qfrm-computing
1. $V_\ell \subset Q_U$'dur, dolayısıyla $q_U(u) / \lVert u \rVert^2$'nin $V_\ell$ üzerindeki minimumu en az $Q_U$ üzerindeki $\lambda_1$ infimumu kadardır. $\ell$'yi yarıya indirmek $V_\ell \subset V_{\ell/2}$ verir ve daha büyük bir uzay üzerindeki minimum daha küçüktür.
2. $g_1 = (-1, 0)/\ell$, $g_2 = (1, -1)/\ell$, $g_3 = (0, 1)/\ell$ gradyanları ve $\ell^2/2$ alanı ile, $\frac{\ell^2}{2} g_i \cdot g_j$ elemanları $\frac12 \begin{pmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{pmatrix}$ matrisini oluşturur. Köşegenin uçları olan $(0, 0)$ ve $(\ell, \ell)$ için eleman $0$'dır. Öteki $(0, 0), (\ell, \ell), (0, \ell)$ üçgeninde köşegenin uçlarındaki şapka fonksiyonları, gradyanları ortogonal olan $1 - y/\ell$ ve $x/\ell$'dir, dolayısıyla eleman orada da $0$'dır.
:::

::: answer chk:qfrm-link-n11
1. $\varphi \in C_c^\infty(U)$ için $|\varphi|^2$ ve $|\nabla \varphi|^2$'nin $U$ üzerindeki ve $\mathbb{R}^n$ üzerindeki integralleri çakışır, dolayısıyla $0$ ile genişletme, $H^1(U)$ normlu $C_c^\infty(U)$'dan $H^1(\mathbb{R}^n)$ içine bir izometridir. Bu, kapanışların bir izometrisine genişler. Genişlemelerin $H^1(\mathbb{R}^n)$'deki limiti $U$'nun dışında $0$'dır ve $U$ üzerinde $H^1(U)$'daki limite eşittir, dolayısıyla genişletilmiş dönüşüm $0$ ile genişletmedir ve görüntüsü $Q_U$ kapanışıdır.
2. $\Delta u \in L^2$ olanların hepsi; bunlar da tam olarak karenin $u \in H_0^1 \cap H^2$ fonksiyonlarıdır. $u \in H_0^1$ ve $f = -\Delta u \in L^2$ ise $u$, $f$ için zayıf çözümdür ve @thm:edq-convex, $u \in H^2$ verir. Demek ki kare için $D(-\Delta_U) = H^2 \cap H_0^1$'dir.
:::

## Alıştırmalar

::: solution exr:qfrm-multiplication
$m = 0$ ile form normu $\lVert u \rVert_q^2 = \int (1 + g) |u|^2 \, d\mu$'dür, dolayısıyla $Q(q)$, tam olan $L^2((1 + g) \mu)$ uzayıdır. $u \in L^2$ için $u_n = u \chi_{\{ g \le n \}} \in C$ olsun. Baskın yakınsaklık gereğince $L^2$'de, $u \in Q(q)$ için ayrıca $L^2((1 + g)\mu)$'de, $u_n \to u$'dur; dolayısıyla $C$ yoğundur ve formun bir öz tanım kümesidir. $g v \in L^2$ ise $u \in Q(q)$ için $q(u, v) = \langle u, g v \rangle$'dir ve @thm:qfrm-representation teoreminin 4. maddesi, $A v = g v$ ile, $v$'yi $D(A)$'ya koyar. Tersine, bütün $u \in Q(q)$ için $q(u, v) = \langle u, f \rangle$ ise, $E \subset \{ g \le n \}$ sonlu ölçülü ve $h$ sınırlı olmak üzere $u = \chi_E h$ alın. O zaman bütün böyle $E$ ve $h$ için $\int_E \bar h (g v - f) \, d\mu = 0$'dır, dolayısıyla her $n$ için $\{ g \le n \}$ üzerinde hemen her yerde $g v = f$'dir ve $g v = f \in L^2$'dir.
:::

::: solution exr:qfrm-c1-closure
$m = 0$ ile form normu $H^1(0, 1)$'in normudur. $u_n \in C^1[0, 1]$ bu norm için Cauchy ise ve $L^2$'de $u_n \to 0$ ise $u_n$, tam olan $H^1(0, 1)$ uzayında yakınsar, limit $0$'dır ve $q(u_n) \to 0$'dır. Demek ki @eq:qfrm-closable sağlanır. Kapanışın tanım kümesi $\overline{C^1[0, 1]}$'dir; kapanış $H^1(0, 1)$'de alınır. Bu, $H^1(0, 1)$'in tamamıdır: $u \in H^1(0, 1)$ için $L^2$'de $g_n \to u'$ olan sürekli $g_n$'ler seçin ve $u_n(x) = u(0) + \int_0^x g_n$ olsun. O zaman $u_n \in C^1[0, 1]$, $L^2$'de $u_n' \to u'$ ve $\sup |u_n - u| \le \lVert g_n - u' \rVert \to 0$'dır. Demek ki kapanış, @ex:qfrm-interval-forms gereğince operatörü Neumann operatörü olan $q_N$'dir.

Kısıtlama için, $\{ u \in C^1[0, 1] : u(0) = u(1) = 0 \}$ kümesinin $H^1(0, 1)$'deki kapanışı $C_c^\infty(0, 1)$'i, dolayısıyla $H_0^1(0, 1)$'i içerir ve $H_0^1(0, 1)$'in içindedir; $H_0^1(0, 1)$ kapalıdır, çünkü $u \mapsto u(0)$ ve $u \mapsto u(1)$, @eq:ubd-sup-bound gereğince süreklidir. Demek ki kapanış $q_D$'dir.
:::

::: solution exr:qfrm-half-line-friedrichs
$u \in C_c^\infty(0, \infty)$ için $\langle u, S u \rangle = \int_0^\infty |u'|^2 \ge 0$'dır ve form normu $H^1(0, \infty)$'un normudur. $Q_0 = \{ u \in H^1(0, \infty) : u(0) = 0 \}$ olsun; $u \mapsto u(0)$ sürekli olduğundan bu kapalıdır. $C_c^\infty(0, \infty)$'un kapanışı $Q_0$'ın içindedir. Tersine $u \in Q_0$ olsun. $\theta$ pürüzsüz, $[0, 1]$ üzerinde $1$ ve $[2, \infty)$ üzerinde $0$ olmak üzere, $\theta(x/R)$'nin türevi en çok $\lVert \theta' \rVert_\infty / R$ olduğundan, $R \to \infty$ iken baskın yakınsaklık gereğince $H^1$'de $\theta(x/R) u \to u$'dur. $Q_0$'daki, $[b, \infty)$ üzerinde $0$ olan bir fonksiyon $H_0^1(0, b)$'dedir ve $(0, b)$'ye ölçeklenmiş @exr:ubd-closure-cc gereğince $C_c^\infty(0, b)$'deki fonksiyonların bir limitidir. Demek ki $Q(\bar q_S) = Q_0$'dır.

$A_D^{+}$ öz-eşleniktir; $\varphi \in C_c^\infty(0, \infty)$'un tek fonksiyon olan genişlemesi pürüzsüz olduğundan $S$'yi genişletir; tanım kümesi de $H^2(\mathbb{R})$'deki tek fonksiyonların kısıtlamalarından oluşur, bunlar $H^1(0, \infty)$'dadır ve $0$'da $0$'dır. Demek ki $D(A_D^{+}) \subset Q(\bar q_S)$'dir ve @thm:qfrm-friedrichs teoreminin 4. maddesi gereğince $A_D^{+} = A_F$'dir. Bölüm 4'teki gibi çift genişlemeden kurulan, yarı doğru üzerindeki Neumann operatörü, negatif olmayan başka bir genişlemedir. Formu, @ex:qfrm-interval-forms örneğindeki $q_N$ için olduğu gibi, $H^1(0, \infty)$'un tamamı üzerinde $\int_0^\infty |u'|^2$'dir.
:::

::: solution exr:qfrm-robin-large
$0 \le h \le h'$ için $H^1(0, 1)$ üzerinde $q_h \le q_{h'}$'dür ve @thm:qfrm-representation teoreminin 1. maddesi gereğince $\lambda_1(h) \le \lambda_1(h')$'dür. $H_0^1(0, 1)$ üzerinde $q_h = q_D$'dir, dolayısıyla birim vektörler üzerinden $\lambda_1(h) \le \inf q_D(u) = \pi^2$'dir. $u = \cos k (x - \frac12)$ fonksiyonu için $u(0) = \cos \frac k2$ ve $u'(0) = k \sin \frac k2$'dir, dolayısıyla $u'(0) = h u(0)$, $k \tan \frac k2 = h$ demektir ve $u'(1) = -h u(1)$ simetriden çıkar. $(0, \pi)$ üzerinde $k \tan \frac k2$ fonksiyonu $0$'dan $\infty$'a artar, dolayısıyla $h > 0$ için orada yalnız bir kök vardır. Tek fonksiyonlar olan $\sin k (x - \frac12)$'ler $k \cot \frac k2 = -h < 0$ gerektirir, dolayısıyla $k > \pi$'dir ve $\pi^2$'nin altındaki bir özdeğer çift fonksiyonun kökünden gelir. Demek ki bu kökle $\lambda_1(h) = k^2$'dir.

$k = \pi - \delta$ koyun. O zaman $\tan \frac k2 = \cot \frac\delta2 = \frac2\delta - \frac\delta6 + O(\delta^3)$'tür ve denklem $\frac{2\pi}{\delta} - 2 + O(\delta) = h$ olur. Demek ki $\delta = \frac{2\pi}{h + 2} + O(h^{-3}) = \frac{2\pi}{h} + O(h^{-2})$'dir ve şu geçerlidir:
$$ \lambda_1(h) = (\pi - \delta)^2 = \pi^2 - 2\pi\delta + \delta^2 = \pi^2 - \frac{4\pi^2}{h} + O(h^{-2}) . $$
$h = 100$ için iki terim $9.4748$ verir, değer ise $9.4865$'tir. $h = 10$ için $5.92$ verirler, değer ise $6.9047$'dir: $O(h^{-2})$ terimi hâlâ büyüktür. $\delta = 2\pi/(h + 2)$ biçimi $9.4864$ ve $6.854$ verir.
:::

::: solution exr:qfrm-lsc-weak
Bir alt dizi boyunca $q(u_n) \to c$ olsun. O zaman $\lVert u_n \rVert_q^2 = q(u_n) + (1 - m) \lVert u_n \rVert^2$ sınırlıdır. $Q(q)$ bir Hilbert uzayıdır, dolayısıyla yansımalıdır ve @thm:wtop-reflexive-ball teoreminin 2. maddesi gereğince bu alt dizinin bir alt dizisi $Q(q)$'da bir $v$'ye zayıf yakınsar. $h \in \mathcal{H}$ için $\lVert w \rVert \le \lVert w \rVert_q$ olduğundan $w \mapsto \langle h, w \rangle$ dönüşümü $Q(q)$ üzerinde sınırlı bir doğrusal fonksiyoneldir. Demek ki $\langle h, u_n \rangle \to \langle h, v \rangle$ ve ayrıca $\langle h, u_n \rangle \to \langle h, u \rangle$'dur. Buradan $u = v \in Q(q)$ çıkar. $Q(q)$'nun normu dışbükey ve süreklidir, dolayısıyla $\lVert u_n \rVert \to \lVert u \rVert$ olduğundan @cor:wtop-lower-semicontinuous, $\lVert u \rVert_q^2 \le \liminf \lVert u_n \rVert_q^2 = c + (1 - m) \lVert u \rVert^2$ verir. Demek ki $q(u) \le c$'dir.

Tersine, özelliği varsayalım ve $(u_n)$ form normunda Cauchy olsun. $\mathcal{H}$'de bir $u$'ya yakınsar. $n$'yi sabit tutalım; $\mathcal{H}$'de $u_k - u_n \to u - u_n$'dir ve $\varepsilon_n \to 0$ olmak üzere $\liminf_k q(u_k - u_n) \le \varepsilon_n$'dir, dolayısıyla $q(u - u_n) \le \varepsilon_n$ ile $u - u_n \in Q(q)$'dur. $q \ge \lVert \cdot \rVert^2$ yapan kaydırmadan sonra bu, form normunda $u_n \to u$ demektir, dolayısıyla $Q(q)$ tamdır.
:::

::: solution exr:qfrm-domain-inclusion
$0$ ile genişletilmiş bir $\varphi \in C_c^\infty(U)$ fonksiyonu $C_c^\infty(V)$'dedir ve $\mathbb{R}^n$ üzerinde bir fonksiyon olarak, $H^1(\mathbb{R}^n)$'deki normu aynı olan aynı fonksiyondur. Demek ki $C_c^\infty(U)$'nun $H^1(\mathbb{R}^n)$'deki $Q_U$ kapanışı, $C_c^\infty(V)$'nin $Q_V$ kapanışının içindedir ve iki form da $\int |\nabla u|^2$'dir, dolayısıyla $Q_U$ üzerinde $q_V = q_U$'dur. @thm:qfrm-representation teoreminin 1. maddesi gereğince $\inf \sigma(-\Delta_V)$, $q_V(u)$'nun $Q_V$'nin birim vektörleri üzerindeki infimumudur; bu, $Q_U$'nun birim vektörlerinden daha büyük bir kümedir, dolayısıyla infimum en çok $\inf \sigma(-\Delta_U)$'dur. $U \ne V$ için eşitlik sağlanabilir: $n \ge 2$ ile $V = \mathbb{R}^n$ ve $U = \mathbb{R}^n \setminus \{0\}$ için @ex:qfrm-punctured, $-\Delta_U = -\Delta_V$ verir ve iki alt sınır da $0$'dır.
:::

::: solution exr:qfrm-neumann-box
*Madde 1.* Bir $(0, a)$ aralığında, $f \in L^2(0, a)$, $k \ge 0$ olan bütün $\cos(k\pi x/a)$'lara ortogonal olsun. $(-a, a)$'ya $F$ çift genişlemesi, $\int_{-a}^a F \cos = 2 \int_0^a f \cos$ olduğundan kosinüslere, $F$ çift fonksiyon olduğundan sinüslere ortogonaldir. Bunlar $L^2(-a, a)$'nın Fourier tabanını oluşturur, dolayısıyla $F = 0$ ve $f = 0$'dır. Normlar $\nu_k$ çarpanlarını verir. Kutu için, ayrı değişkenlerdeki tabanların çarpımları ortonormaldir ve tamlık, @ex:qfrm-box örneğindeki gibi, Fubini teoremi ve $n$ üzerinde tümevarımla çıkar. Tek fonksiyon olan genişlemeyle aynı argüman, $k \ge 1$ olan $\sin(k\pi x/a)$ sinüslerinin $L^2(0, a)$'da tam olduğunu gösterir, dolayısıyla $k_j \ge 1$ olan $s_{k,j}$'ler bir ortonormal taban oluşturur.

*Madde 2.* $j$'yi ve $k_j \ge 1$ olan bir $k$'yi sabit tutalım. O zaman $s_{k,j} = \sigma(x_j) \tau(x')$'dür; burada $\sigma$, $H_0^1(0, a_j)$'de olan sinüs çarpanı, $\tau$ ise öteki çarpanların, kapalı yüzde pürüzsüz olan çarpımıdır. $H^1$'de $\sigma_m \to \sigma$ olan $\sigma_m \in C_c^\infty(0, a_j)$ ve açık yüzün $C_c^\infty$ uzayında, $L^2$'de $\tau_m \to \tau$ olan $\tau_m$ seçin. Zayıf türevin tanımı gereğince $\langle \sigma_m \tau_m, \partial_j u \rangle = -\langle \sigma_m' \tau_m, u \rangle$'dur ve limitte
$$ \langle s_{k,j}, \partial_j u \rangle = -\langle \partial_j s_{k,j}, u \rangle = -\frac{k_j \pi}{a_j} \langle c_k, u \rangle , $$
elde edilir, çünkü $\partial_j s_{k,j} = \frac{k_j \pi}{a_j} c_k$'dir ve $k_j \ge 1$ iken sinüs ile kosinüsün $\nu$ çarpanları çakışır. $(s_{k,j})$ tabanında Parseval özdeşliği $\lVert \partial_j u \rVert^2 = \sum_{k_j \ge 1} (k_j \pi / a_j)^2 |\langle c_k, u \rangle|^2$ verir ve $j$ üzerinden toplam $\sum_k \mu_k |\langle c_k, u \rangle|^2$'dir. Tersine, bu toplam sonluysa $g_j = -\sum_{k_j \ge 1} (k_j\pi/a_j) \langle c_k, u \rangle s_{k,j} \in L^2(R)$ koyun. $\varphi \in C_c^\infty(R)$ için $\langle \partial_j \varphi, c_k \rangle = -\langle \varphi, \partial_j c_k \rangle = \frac{k_j\pi}{a_j} \langle \varphi, s_{k,j} \rangle$'dir, dolayısıyla $-\langle \partial_j \varphi, u \rangle = -\sum_k \langle \partial_j \varphi, c_k \rangle \langle c_k, u \rangle = \langle \varphi, g_j \rangle$'dir. Demek ki distribüsyon anlamında $\partial_j u = g_j$ ve $u \in H^1(R)$'dir.

*Madde 3.* $\ell^2$ üzerine örten üniter $u \mapsto (\langle c_k, u \rangle)_k$ dönüşümü, formu kendi tanım kümesi üzerindeki $\sum_k \mu_k |x_k|^2$'ye taşır; bu ise @exr:qfrm-multiplication gereğince kapalıdır ve operatörü $\mu_k$ ile çarpmadır. Demek ki $-\Delta_R^N c_k = \mu_k c_k$'dir, alt sınır $\mu_0 = 0$'dır ve her $C$ için yalnızca sonlu sayıda $k$, $\mu_k \le C$ eşitsizliğini sağladığından özdeğerlerin katlılığı sonludur ve özdeğerler $\infty$'a gider; bu da @thm:spub-compact-resolvent gereğince kompakt rezolvent demektir.
:::

::: solution exr:qfrm-half-line-robin
$u \in H^1(0, \infty)$ için $|u|^2$ fonksiyonunun türevi $2 \operatorname{Re}(\bar u u') \in L^1$'dir, dolayısıyla $\infty$'da bir limiti vardır; $|u|^2$ integrallenebilir olduğundan bu limit $0$'dır. Demek ki $|u(0)|^2 = -2 \operatorname{Re} \int_0^\infty \bar u u' \le 2 \lVert u \rVert \lVert u' \rVert \le \varepsilon \lVert u' \rVert^2 + \varepsilon^{-1} \lVert u \rVert^2$'dir. $\varepsilon = 1/(2|\alpha|)$ ile bu, $q(u) \ge \frac12 \lVert u' \rVert^2 - 2\alpha^2 \lVert u \rVert^2$ ve ayrıca $q(u) \le \frac32 \lVert u' \rVert^2 + 2\alpha^2 \lVert u \rVert^2$ verir. Demek ki $q$ alttan sınırlıdır ve form normu $H^1(0, \infty)$'un normuna denktir: $q$ kapalıdır.

$v$, operatörün tanım kümesinde olsun ve $u \in H^1(0, \infty)$ için $q(u, v) = \langle u, f \rangle$ sağlansın. Test fonksiyonları distribüsyon anlamında $-v'' = f$ verir, dolayısıyla @lem:sadj-weak-derivative gereğince her sınırlı aralıkta $v' \in H^1$'dir ve $v \in H^2(0, \infty)$'dur. Sınırlı destekli $u \in H^1$ için $\int_0^\infty \bar u' v' = -\overline{u(0)} v'(0) - \int_0^\infty \bar u v''$'dür, dolayısıyla $q(u, v) - \langle u, f \rangle = \overline{u(0)} (\alpha v(0) - v'(0)) = 0$ ve $v'(0) = \alpha v(0)$'dır. Tersine, bu koşulu sağlayan her $v \in H^2(0, \infty)$ için $q(u, v) = \langle u, -v'' \rangle$'dür, dolayısıyla @thm:qfrm-representation teoreminin 4. maddesi gereğince operatör bu $v$'ler üzerinde $-v''$'dür.

$\alpha < 0$ için $v = e^{\alpha x}$, $H^2(0, \infty)$'dadır, $v'(0) = \alpha = \alpha v(0)$ ve $-v'' = -\alpha^2 v$'dir. $\varepsilon = 1/|\alpha|$ ile $\alpha |u(0)|^2 \ge -\lVert u' \rVert^2 - \alpha^2 \lVert u \rVert^2$'dir, dolayısıyla $q(u) \ge -\alpha^2 \lVert u \rVert^2$'dir ve $-\alpha^2$ özdeğeri spektrumun alt ucudur.
:::

::: solution exr:qfrm-form-sum
$q(u) \ge (m_1 + m_2) \lVert u \rVert^2$'dir. Bu alt sınırla $\lVert u \rVert_q^2 = \lVert u \rVert_{q_1}^2 + \lVert u \rVert_{q_2}^2 - \lVert u \rVert^2$'dir; $\lVert u \rVert \le \lVert u \rVert_{q_i}$ olduğundan bu, $\frac12 (\lVert u \rVert_{q_1}^2 + \lVert u \rVert_{q_2}^2)$ ile $\lVert u \rVert_{q_1}^2 + \lVert u \rVert_{q_2}^2$ arasındadır. $q$ için bir Cauchy dizisi $q_1$ ve $q_2$ için Cauchy'dir, dolayısıyla $Q(q_1)$'de ve $Q(q_2)$'de yakınsar ve iki limit de dizinin $\mathcal{H}$'deki $u$ limitidir. Demek ki $u \in Q(q)$'dur ve dizi, $q$'nun form normunda $u$'ya yakınsar.

$v \in D(A_1) \cap D(A_2)$ ve $u \in Q(q_1) \cap Q(q_2)$ ise $q(u, v) = \langle u, A_1 v \rangle + \langle u, A_2 v \rangle$'dir ve @thm:qfrm-representation teoreminin 4. maddesi, $(A_1 \dotplus A_2) v = A_1 v + A_2 v$ ile $v \in D(A_1 \dotplus A_2)$ verir.

$M_V$'nin formu, @exr:qfrm-multiplication gereğince $\{ V^{1/2} u \in L^2 \}$ üzerinde $\int V |u|^2$'dir, $-\Delta$'nın formu ise $H^1(\mathbb{R}^n)$ üzerinde $\int |\nabla u|^2$'dir. $\varphi \in C_c^\infty(\mathbb{R}^n)$ için $\int V |\varphi|^2 \le \lVert \varphi \rVert_\infty^2 \int_{\operatorname{supp} \varphi} V < \infty$'dur, dolayısıyla kesişim $C_c^\infty(\mathbb{R}^n)$'yi içerir ve yoğundur. $n = 1$ için, $(r_k)$ rasyonel sayıları numaralandırsın ve $V(x) = \sum_k 2^{-k} |x - r_k|^{-1/2}$ olsun. Bir $I$ aralığında her $r$ için $\int_I |x - r|^{-1/2} \, dx \le 2 \sqrt{2|I|}$'dir, dolayısıyla $V$ sınırlı kümelerde integrallenebilirdir. $u \in H^2(\mathbb{R})$ ve $V u \in L^2$ ise $u$ süreklidir ve $u(r_k) \ne 0$ olsaydı $r_k$ yakınında $|V u|^2 \ge c |x - r_k|^{-1}$ olurdu; bu ise integrallenebilir değildir. Demek ki rasyonel sayılar üzerinde $u = 0$ ve $u = 0$'dır: $D(-\Delta) \cap D(M_V) = \{0\}$.
:::

::: solution exr:qfrm-ball
Kenarı $2/\sqrt n$ olan $(-1/\sqrt n, 1/\sqrt n)^n$ küpü, köşelerinin normu $1$ olduğundan $B$'nin içindedir ve birinci özdeğeri $n \pi^2 / (2/\sqrt n)^2 = n^2 \pi^2 / 4$'tür. $(-1, 1)^n$ küpü $B$'yi içerir ve birinci özdeğeri $n \pi^2 / 4$'tür. @prop:qfrm-domain-inclusion iki sınırı verir. $n = 2$ için bunlar $4.93 \le 5.7832 \le 9.87$'dir ve alt sınır çok daha yakındır. Dıştaki karenin alanı $4$'tür, yani diskin $\pi$ alanına yakındır, içteki karenin alanı ise $2$'dir ve bir özdeğer alanın tersi gibi ölçeklenir: $\lambda_1(t U) = t^{-2} \lambda_1(U)$.
:::

::: solution exr:qfrm-punctured-disk
@prop:qfrm-domain-inclusion gereğince $Q_U \subset Q_D$'dir. $C_c^\infty(D)$, $q_D$ formunun bir öz tanım kümesi ve $Q_U$, $H^1(\mathbb{R}^2)$'de kapalı olduğundan, $\varphi \in C_c^\infty(D)$ için $\varphi \in Q_U$ olduğunu göstermek yeter. $\eta_\varepsilon$, $n = 2$ için @ex:qfrm-punctured örneğinin kesme fonksiyonu olsun. O zaman $\varepsilon \to 0$ iken $H^1$'de $(1 - \eta_\varepsilon) \varphi \to \varphi$'dir, dolayısıyla $\psi = (1 - \eta_\varepsilon) \varphi \in Q_U$ olduğunu göstermek yeter. $\psi$ fonksiyonu $|x| \le \varepsilon^2$ için $0$'dır, dolayısıyla desteği yalnızca $2^{-k} \ge \varepsilon^2$ olan sonlu sayıda $p_k$'yi içerir. $\delta$, bu noktalardan herhangi ikisi arasındaki uzaklığın yarısından ve $\{0\}$'a uzaklıklarından küçük olsun ve bu $k$'ler üzerinden $\psi_\delta = \psi \prod_k (1 - \eta_\delta(x - p_k))$ koyun. $\eta_\delta(\cdot - p_k)$ çarpanlarının destekleri ayrıktır, dolayısıyla $\psi - \psi_\delta = \sum_k \eta_\delta(x - p_k) \psi$'dir ve her terim @ex:qfrm-punctured örneğindeki kestirim gereğince $H^1$'de $0$'a yakınsar. $\psi_\delta$ fonksiyonu $C_c^\infty(U)$'dadır. Demek ki $\psi \in Q_U$'dur ve aynı formla $Q_U = Q_D$'dir. @thm:qfrm-representation teoremindeki teklik gereğince $-\Delta_U = -\Delta_D$'dir.
:::

::: solution exr:qfrm-krein-zero
$u, v \in D(A_K)$ için $b_u = u(1) - u(0) = u'(0) = u'(1)$ ve aynı biçimde $b_v$ koyun. Kısmi integrasyon şunu verir:
$$ \langle u, A_K v \rangle = \int_0^1 \bar u' v' - \big[ \bar u v' \big]_0^1 = \int_0^1 \bar u' v' - \overline{b_u} \, b_v , $$
bu, eşlenik alma farkıyla $u$ ve $v$'ye göre simetriktir, dolayısıyla $A_K$ simetriktir. $C_c^\infty(0, 1) \subset D(A_K)$ olduğundan yoğun tanımlıdır. $u = v$ ile bu, $\int |u'|^2 - |\int u'|^2 \ge 0$'dır. $A_K u = 0$ ise $u'' = 0$'dır, dolayısıyla $u = a + b x$'tir ve bunlar koşulları sağlar. $z = -1$ ve $f \in L^2$ için $u_p \in H^2(0, 1)$, $-u'' + u = f$'nin bir çözümü olsun. Genel çözüm $u_p + \alpha e^x + \beta e^{-x}$'tir ve $u'(0) = u(1) - u(0)$ ile $u'(1) = u(1) - u(0)$ koşulları $(\alpha, \beta)$ için iki doğrusal denklemdir. $f = 0$ ise ve $u$ bunları sağlıyorsa $0 = \langle u, (A_K + 1) u \rangle \ge \lVert u \rVert^2$'dir, dolayısıyla homojen sistemin yalnızca sıfır çözümü vardır, sistem tersinirdir ve $A_K + 1$ örtendir. @prop:sadj-real-point gereğince $A_K$ öz-eşleniktir.

$u(x) \mapsto u(1 - x)$ dönüşümü $D(A_K)$'yi korur ve $A_K$ ile değişmelidir, dolayısıyla özfonksiyonlar $\frac12$'ye göre çift ve tek olanlara ayrılır. $\lambda = k^2 > 0$ için, $u = \cos k(x - \frac12)$'de $u'(0) = k \sin \frac k2 = -u'(1)$'dir, dolayısıyla $\sin \frac k2 = 0$, $k = 2\pi j$'dir ve o zaman $u(1) - u(0) = 0 = u'(0)$'dır: özdeğerler $4\pi^2 j^2$'dir. $u = \sin k(x - \frac12)$ için $u'(0) = u'(1) = k \cos \frac k2$ ve $u(1) - u(0) = 2 \sin \frac k2$'dir, dolayısıyla koşul $\tan \frac k2 = \frac k2$'dir. $s = k/2$ ile, $(\pi, \frac{3\pi}{2})$ üzerinde $\sin s - s \cos s$ için ikiye bölme $s \approx 4.49341$ verir, dolayısıyla $k \approx 8.98682$ ve $\lambda \approx 80.763$'tür. Sonraki kökler $\lambda \approx 238.72$ vb. verir ve katlılığı $2$ olan $0$ ile birlikte spektrum $0, 0, 39.478, 80.763, 157.914$ ile başlar.
:::

::: solution exr:qfrm-interval-positivity
$U = (0, 1)$ için, @ex:qfrm-friedrichs-interval ve @def:qfrm-dirichlet-laplacian tanımından sonraki açıklama gereğince $Q_U = H_0^1(0, 1)$ ve $q_U = q_D$'dir. @lem:qfrm-lattice lemmasının 1. maddesi, $q_D(|u|) \le q_D(u)$ ile $|u| \in H_0^1(0, 1)$ verir, dolayısıyla @thm:qfrm-beurling-deny gereğince $e^{-tA_D}$ pozitifliği korur. Özdeğerleri $k^2 \pi^2$ olan $\sqrt 2 \sin k\pi x$ özfonksiyonları $2 \sum_{k \ge 1} e^{-k^2\pi^2 t} \sin k\pi x \sin k\pi y$ çekirdeğini verir. Küçük $t$ için yaklaşık $t^{-1/2}$ terimin büyüklüğü, işaretleri $k$ ile değişerek, maksimumlarına yakındır ve pozitiflik, serinin göstermediği bir sadeleşmeden gelir. Büyük $t$ için $|\sin k\theta| \le k |\sin \theta|$ şunu verir:
$$ p_t(x, y) \ge 2 \sin \pi x \sin \pi y \Big( e^{-\pi^2 t} - \sum_{k \ge 2} k^2 e^{-k^2 \pi^2 t} \Big) , $$
bu, $\sum_{k \ge 2} k^2 e^{-(k^2 - 1)\pi^2 t} < 1$ olur olmaz pozitiftir; örneğin toplamın yaklaşık $0.011$ olduğu $t \ge 0.2$ için.
:::

::: solution exr:qfrm-half-square
$y = 0$ ve $x = \pi$ üzerinde iki terim de $0$'dır, $y = x$ üzerinde ise iki terim eşittir. Her terim, $-\Delta = 1 + 4 = 5$ olan bir sinüs çarpımıdır. $\sin 2y = 2 \sin y \cos y$ ile $u = 2 \sin x \sin y (\cos y - \cos x)$'tir; $0 < y < x < \pi$, $\cos y > \cos x$ verdiğinden bu, $T$ üzerinde pozitiftir. Demek ki $u|_T$ gerçektir, süreklidir, $0$ ile genişletildiğinde $H^1$'dedir ve $T$'nin dışında $0$'dır, dolayısıyla @lem:qfrm-lattice lemmasının 2. maddesi gereğince $Q_T$'de, @eq:qfrm-dirichlet-domain gereğince de $D(-\Delta_T)$'dedir. Demek ki $5$, $-\Delta_T$'nin bir özdeğeridir ve $\lambda_1(T) \le 5$'tir.

$\sigma(x, y) = (y, x)$ olsun. $\varphi_m \in C_c^\infty(T)$ form normunda $v$'ye yakınsıyorsa $\varphi_m - \varphi_m \circ \sigma \in C_c^\infty(W)$'dir ve normu $\varphi_m$'ninkinin $\sqrt 2$ katıdır, dolayısıyla bu fonksiyonlar $H^1$'de $\tilde v$ genişlemesine yakınsar ve $\tilde v \in Q_W$'dir. $-\Delta_T v = \lambda v$ ve $w \in C_c^\infty(W)$ gerçek olsun. $w_s = \frac12 (w + w \circ \sigma)$ ve $w_a = \frac12 (w - w \circ \sigma)$ ile $w = w_s + w_a$ yazın. $\sigma$ ölçüyü ve gradyanların iç çarpımını koruduğundan ve $\tilde v \circ \sigma = -\tilde v$ olduğundan, $\nabla w_s \cdot \nabla \tilde v$ ile $w_s \tilde v$'nin integralleri $0$'dır. $w_a$ fonksiyonu köşegen üzerinde ve $T$'nin öteki kenarlarının yakınında $0$'dır, dolayısıyla $w_a$'nın $T$'ye kısıtlaması @lem:qfrm-lattice lemmasının 2. maddesi gereğince $Q_T$'dedir. Demek ki şu geçerlidir:
$$ q_W(w, \tilde v) = 2 \int_T \nabla w_a \cdot \nabla v = 2 \lambda \int_T w_a v = \lambda \langle w, \tilde v \rangle . $$
Bu, karmaşık $w$ için de, süreklilik gereğince de $w \in Q_W$ için geçerlidir. @thm:qfrm-representation teoreminin 4. maddesi $-\Delta_W \tilde v = \lambda \tilde v$ verir. $a = \pi$ ile @ex:qfrm-box gereğince $W$'nin özdeğerleri $j^2 + k^2$'dir. $2$ özdeğerinin özuzayı, simetrik olan $\sin x \sin y$ tarafından gerilir, $\tilde v$ ise antisimetriktir ve $0$ değildir. Demek ki $\lambda \ne 2$, dolayısıyla $\lambda \ge 5$'tir ve $\lambda_1(T) = 5$'tir.
:::

::: solution exr:qfrm-friedrichs1934
1. $[u, v]$, $v$'ye göre doğrusaldır ve simetri gereğince $\overline{[v, u]} = \overline{\langle v, S u \rangle} = \langle S u, v \rangle = \langle u, S v \rangle = [u, v]$'dir. $[u, u] \ge \lVert u \rVert^2$, $S \ge 1$ demektir, dolayısıyla form bir iç çarpımdır.
2. Kapsama dönüşümünün normu en çok $1$'dir, dolayısıyla $\lVert J \rVert \le 1$ olan bir $J : \mathcal{K} \to \mathcal{H}$'ye genişler. $x \in \mathcal{K}$, $J x = 0$ olan ve $\mathcal{H}$'de $u_n \to 0$ olmak üzere $D(S)$'deki bir $(u_n)$ Cauchy dizisinin limiti olan bir eleman olsun. O zaman $[u_n, u_n] \le C$'dir. $\varepsilon > 0$ verildiğinde, $n, m \ge N$ için $[u_n - u_m, u_n - u_m] \le \varepsilon^2$ olan bir $N$ alın. $[u_n, u_n] = [u_n, u_n - u_m] + \langle S u_n, u_m \rangle$'de birinci terim Cauchy-Schwarz eşitsizliği gereğince en çok $C^{1/2} \varepsilon$'dur ve ikincisi $m \to \infty$ iken $0$'a yakınsar. Demek ki $n \ge N$ için $[u_n, u_n] \le C^{1/2} \varepsilon$'dur ve $x = \lim u_n = 0$'dır.
3. $f \in \mathcal{H}$ için $w \mapsto \langle f, J w \rangle$, $\mathcal{K}$ üzerinde normu en çok $\lVert f \rVert$ olan sınırlı bir doğrusal fonksiyoneldir. @thm:hilb-riesz-frechet gereğince $[G f, w] = \langle f, J w \rangle$, yani $[w, G f] = \langle J w, f \rangle$ olan bir $G f \in \mathcal{K}$ vardır. @thm:qfrm-representation teoreminin ispatındaki gibi $[G f, G f] = \langle J G f, f \rangle \le \lVert G f \rVert_{\mathcal{K}} \lVert f \rVert$'dir, dolayısıyla $JG$, $\mathcal{H}$ üzerinde normu en çok $1$ olan sınırlı bir operatördür. $\langle J G g, f \rangle = [G g, G f] = \overline{[G f, G g]} = \langle g, J G f \rangle$ olduğundan $JG$ öz-eşleniktir. $J G f = 0$ ise, 2. madde gereğince $J$ birebir olduğundan $G f = 0$'dır, dolayısıyla $w \in D(S)$ için $\langle J w, f \rangle = [w, G f] = 0$'dır ve $D(S)$, $\mathcal{H}$'de yoğun olduğundan $f = 0$'dır. Demek ki $JG$ birebirdir ve öz-eşlenik $JG$ için $(\operatorname{ran} JG)^\perp = \ker JG = 0$ olduğundan görüntüsü yoğundur. Bu yüzden $JG$'nin $A$ tersi yoğun tanımlı ve simetriktir, görüntüsü $\mathcal{H}$'dir, dolayısıyla @prop:sadj-real-point gereğince öz-eşleniktir. $v, w \in D(S)$ için $[w, v] = \langle w, S v \rangle = [w, G S v]$'dir ve $D(S)$, $\mathcal{K}$'de yoğun olduğundan $v = G S v$'dir. Demek ki $v \in D(A)$ ve $A v = S v$'dir.
4. $\mathcal{K}$'nin normuyla $J(\mathcal{K})$, $D(S)$'nin form normundaki tamlamasıdır; bu da @eq:qfrm-closable koşulundan sonraki kuruluş gereğince $Q(\bar q_S)$'dir. Demek ki $D(A) = \operatorname{ran} JG \subset Q(\bar q_S)$'dir, $A$, $S$'nin öz-eşlenik bir genişlemesidir ve @thm:qfrm-friedrichs teoreminin 4. maddesi gereğince $A = A_F$'dir.
:::

::: solution exr:qfrm-beurlingdeny1958
1. $p = q + \lambda \lVert \cdot \rVert^2$, operatörü $\lambda + A$ olan kapalı bir form olsun. $(\lambda + A) u = \lambda f$ olduğundan $w \in Q(q)$ için $p(w, u) = \lambda \langle w, f \rangle$'dir ve şu geçerlidir:
$$ J(w) = p(w) - 2 \lambda \operatorname{Re} \langle f, w \rangle + \lambda \lVert f \rVert^2 = p(w - u) - p(u) + \lambda \lVert f \rVert^2 . $$
$p(w - u) \ge \lambda \lVert w - u \rVert^2$ olduğundan $u$, $J$'yi en küçük yapan biricik fonksiyondur. $f$ gerçek olduğundan $J(\bar u) = J(u)$'dur, dolayısıyla $\bar u = u$'dur ve $u$ gerçektir.
2. Varsayım gereğince $q(\min(u, 1)) \le q(u)$'dur. $u \le 1$ olan yerde $\min(u, 1) - f = u - f$'dir. $u > 1$ olan yerde, $f \le 1$ olduğundan $|\min(u, 1) - f| = 1 - f < u - f$'dir. Demek ki $\lVert \min(u, 1) - f \rVert \le \lVert u - f \rVert$ ve $J(\min(u, 1)) \le J(u)$'dur. Teklik gereğince $\min(u, 1) = u$, yani $u \le 1$'dir.
3. 2\. madde gereğince $T = \frac nt (\frac nt + A)^{-1}$ operatörü gerçek $f \le 1$ fonksiyonlarını gerçek $\le 1$ fonksiyonlara götürür; $T^n = (1 + \frac tn A)^{-n}$ de öyle. @prop:ston-euler gereğince $L^2$'de $T^n f \to e^{-tA} f$'dir, bir alt dizi hemen her yerde yakınsar ve $e^{-tA} f \le 1$'dir. Ayrıca $q(|u|) \le q(u)$ ise @thm:qfrm-beurling-deny gereğince $e^{-tA}$ pozitifliği korur ve $0 \le f \le 1$, $0 \le e^{-tA} f \le 1$ verir.

$q_U$ için, eşlenik alma $C_c^\infty(U)$'yu ve formu korur, dolayısıyla $Q_U$'yu ve $q_U$'yu korur. $|u|$ üzerindeki koşul, @lem:qfrm-lattice lemmasının 1. maddesidir. $u$, $Q_U$'da gerçek olmak üzere $\min(u, 1)$ için, $F_\varepsilon$, $s \le 1$ için $F_\varepsilon(s) = s$, $0 \le F_\varepsilon' \le 1$ ve $|F_\varepsilon(s) - \min(s, 1)| \le \varepsilon$ olan bir $C^1$ fonksiyonu olsun. @lem:qfrm-lattice lemmasının 2. maddesindeki zincir kuralı ispatı $F_\varepsilon$ için de geçerlidir, dolayısıyla $|\nabla F_\varepsilon(u^+)| \le |\nabla u^+|$ ile $F_\varepsilon(u^+) \in H^1(\mathbb{R}^n)$'dir ve $0 \le F_\varepsilon(u^+) \le |u|$'dur, dolayısıyla 3. madde gereğince $F_\varepsilon(u^+) \in Q_U$'dur. Ayrıca $u^- = \frac12 (|u| - u) \in Q_U$'dur. Demek ki $F_\varepsilon(u) = F_\varepsilon(u^+) - u^-$, $\nabla F_\varepsilon(u) = F_\varepsilon'(u) \nabla u$ ve $q_U(F_\varepsilon(u)) \le q_U(u)$ ile $Q_U$'dadır. $\varepsilon \to 0$ iken $L^2$'de $F_\varepsilon(u) \to \min(u, 1)$'dir, çünkü fark en çok $\varepsilon$'dur ve $u \le 1$ olan yerde, yani tümleyeninin ölçüsü sonlu olan bir kümede, $0$'dır. @prop:qfrm-lower-semicontinuous, $\min(u, 1) \in Q_U$ ve $q_U(\min(u, 1)) \le q_U(u)$ verir. $q_D$ formu $U = (0, 1)$ durumudur.
:::

::: solution exr:qfrm-lshape-compute
`examples/N12/forms` içinde `go test -run TestTable -v` değerleri yazdırır. L biçimli bölge için bunlar $9.916549$, $9.728373$, $9.669817$ ve $9.650416$'dır. $\ell = \frac1{32}$ ve $\frac1{64}$'teki hızlar $\log_2 (0.188176 / 0.058556) = 1.684$ ve $\log_2 (0.058556 / 0.019401) = 1.594$'tür; bunlar $\frac43$'ün üstündedir ve azalır. $\lambda_\ell = \lambda + c \ell^p$ ise $\lambda_{2\ell} - \lambda_\ell = c \ell^p (2^p - 1)$'dir, dolayısıyla $c \ell^p = (\lambda_{2\ell} - \lambda_\ell)/(2^p - 1)$ ve $\lambda = \lambda_\ell - (\lambda_{2\ell} - \lambda_\ell)/(2^p - 1)$'dir. $\ell = \frac1{64}$'te $p = \frac43$, $-0.0021$ hatasıyla $9.637651$ verir; ölçülen $p = 1.594$ ise $+0.0011$ hatasıyla $9.640803$ verir. Bunlar, hatası $0.0107$ olan $\lambda_{1/64}$'ün kendisinden yaklaşık beş ve on kat iyidir. Bu ağ aralıklarında kesin $p$'ye ulaşılmaz, dolayısıyla ekstrapolasyon yalnızca kısmen başarılıdır.

Kare için değerler $20.505545$, $19.929790$, $19.786792$ ve $19.751101$'dir, hızlar da $2.010$ ve $2.002$'dir. $p = 2$ ile $\lambda \approx 19.751101 - 0.035691/3 = 19.739204$'tür, karşılaştırılacak değer ise $2\pi^2 = 19.739209$'dur: hata $0.0119$'dan $5 \cdot 10^{-6}$'ya iner. Pürüzsüz özfonksiyon $\lambda + c \ell^2 + O(\ell^4)$ açılımını isabetli kılar, L biçimli bölgenin köşesi ise bunu bozar.
:::

::: solution exr:qfrm-lax-milgram
`IsCoercive.continuousLinearEquivOfBilin`, $B u v = \langle f, v \rangle$ olan $u \mapsto f$ dönüşümüdür ve $V$'nin kendisiyle sürekli bir doğrusal denkliğidir; varlığı, temsil teoreminin sınırlı durumudur. Çözüm, tersinin $f$'ye uygulanmasıdır. Teklik için denkliği $u$'ya uygulayın ve her $v$ ile iç çarpımları karşılaştırın.

```lean
import Mathlib

open scoped RealInnerProductSpace

variable {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] [CompleteSpace V]

/-- Lax-Milgram: a coercive bounded bilinear form has a solution operator. -/
theorem laxMilgram_existsUnique (B : V →L[ℝ] V →L[ℝ] ℝ) (hB : IsCoercive B) (f : V) :
    ∃! u : V, ∀ v : V, B u v = ⟪f, v⟫ := by
  refine ⟨hB.continuousLinearEquivOfBilin.symm f, ?_, ?_⟩
  · intro v
    rw [← hB.continuousLinearEquivOfBilin_apply,
      ContinuousLinearEquiv.apply_symm_apply]
  · intro u hu
    apply hB.continuousLinearEquivOfBilin.injective
    rw [ContinuousLinearEquiv.apply_symm_apply]
    apply ext_inner_right ℝ
    intro v
    rw [hB.continuousLinearEquivOfBilin_apply, hu]
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
