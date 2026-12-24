---
title: "Cevaplar ve çözümler"
source: content/G12-lie-groups/12-lattices/solutions.md
source_hash: "43887031"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mahl-opening
1. Determinant $2 \cdot \frac12 - 0 = 1$'dir. $(0, 1) = 2(1, \frac12) - (2, 0)$ olduğundan nokta kafestedir. $2$ ve $-1$ sayılarının ortak çarpanı yoktur, dolayısıyla vektör ilkeldir.
2. Ortalama yalnızca $B$'nin hacmine bağlıdır. Hacimleri aynı olan iki küme, biçimleri ne olursa olsun, aynı ortalamayı verir.
3. $1$ boyutta eş hacmi $1$ olan biricik kafes $\mathbb{Z}$'dir. Rastgele bir seçim yoktur ve bir kümedeki sıfırdan farklı tam sayıların sayısı kümenin uzunluğu değildir.
:::

::: answer chk:mahl-lattices
1. $\mathbb{Z}$'de ve $\mathbb{R}$'de yanıt aynıdır: $m \ge 1$ olan $m\mathbb{Z}$ grupları. Bölüm uzaylarının $m$ elemanı vardır ve uzunluğu $m$'dir. $\{0\}$ grubunun eş hacmi ikisinde de sonsuzdur.
2. Ayrık bir alt grup kapalıdır ve burada kompakt ve ayrıktır, dolayısıyla sonludur. $F = G$ kümesi her yan kümeyle $|\Gamma|$ noktada kesişir, dolayısıyla @lem:mahl-count gereğince $\operatorname{covol}(\Gamma) = 1/|\Gamma|$'dır.
3. @eq:mahl-unfold gereğince $\lambda$ ölçüsü, dolayısıyla eş hacim, $5$ ile çarpılır.
:::

::: answer chk:mahl-modular
1. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ya da bunların negatifleri.
2. $y > 2$ olan kısmın alanı $\int_2^\infty dy/y^2 = \frac12$'dir. Pay $\frac12 \cdot \frac3\pi \approx 0.4775$'tir.
3. $|\tau| = 1$ için $\tau$ vektörü $1$ kadar kısadır. O zaman birinci vektörü $\tau$ olan tabanın biçimi de $\mathcal{F}$'de olabilir. Gerçekten $\tau \mapsto -1/\tau$, yayı kendisine gönderir.
:::

::: answer chk:mahl-siegel
1. Burada $a_1 = 1$, $a_2 = \frac{\sqrt3}{2}$ ve $n_{12} = \frac12$'dir. Demek ki $a_1/a_2 = \frac{2}{\sqrt3}$'tür ve iki koşul da eşitlikle geçerlidir. Eş hacmin onlar için önemi yoktur.
2. İspat, sıfırdan farklı bütün $w \in \Lambda$ için $|w| \ge |v_1|$ olduğunu kullanır. Bu, @eq:mahl-projection eşitsizliğini ve dolayısıyla $a_2/a_1$ için alt sınırı verir.
3. $i(n - i)$ sayıları $3$, $4$, $3$'tür. Sınır $\frac{1}{36}(\frac{2}{\sqrt3})^{10} = \frac{1}{36}(\frac43)^5 \approx 0.1171$'dir.
:::

::: answer chk:mahl-criterion
1. @cor:mahl-systole gereğince $c > (4/3)^{1/4}$ için.
2. @eq:mahl-ell gereğince $\ell(h\Lambda) \ge \ell(\Lambda)/\max_{h \in C}\lVert h^{-1} \rVert$'dir. Öte yandan küme, $C$'nin sürekli bir dönüşüm altındaki görüntüsüdür. Demek ki kompakttır ve ölçüt $r$'yi verir.
3. $t \to \infty$ için $\operatorname{diag}(1/t, 1/t, t^2)\mathbb{Z}^3$. Burada $a_1 = a_2 = 1/t$'dir.
:::

::: answer chk:mahl-mean-value
1. $0$ vektörü her kafestedir. Sol tarafa $f(0)$ eklerdi, oysa $f$ bir noktada değiştirilirse sağ taraf değişmez.
2. $n = 1$ için $X_1$ uzayı bir noktadır ve $\sum_{m \ne 0} f(m)$, $\int f$ değildir. İspat, $G$'nin sıfırdan farklı vektörler üzerinde geçişli olduğunu kullanır ve $SL(1, \mathbb{R}) = \{1\}$ geçişli değildir.
3. $B$'deki sıfırdan farklı noktalar $\pm v$ çiftleri hâlinde gelir, dolayısıyla bunların sayısı çift sayıdır. Her kafesin böyle bir noktası olsaydı sayı en az $2$ olurdu ve ortalama $1$ olamazdı.
:::

::: answer chk:mahl-cocompact
1. $B(v, e) = 3v_1 - 3v_3$ ve $Q(e) = 6$'dır. Demek ki $s_e(v) = v - (v_1 - v_3)(3, 0, 1) = (-2v_1 + 3v_3, \, v_2, \, -v_1 + 2v_3)$'tür.
2. Yakınsak bir tam sayı dizisi sonunda sabittir. $x^2 - \sqrt2y^2$ için $Q \circ \gamma_k$'nin katsayıları, $a$, $b$ tam sayıları ile $a + b\sqrt2$ biçimindedir. Bu sayılar $\mathbb{R}$'de yoğundur ve adım geçerli olmaz.
3. Yeni bir şey söylemez: $H = SO(n)$ kompakttır ve $H_{\mathbb{Z}}$ sonludur.
:::

::: answer chk:mahl-dani
1. Vektörler $(\frac q2 - p, q)$'dur. En kısası $(1, 0)$'dır, dolayısıyla $\ell(\Lambda_{1/2}) = 1$'dir. Büyük $t$ için $g_t\Lambda_{1/2}$'nin en kısa vektörü $(0, 2)$'nin görüntüsüdür ve limit $2$'dir.
2. Her $q$ tam sayısı için $\lVert q(\alpha + 1) \rVert = \lVert q\alpha + q \rVert = \lVert q\alpha \rVert$'dır.
3. $t \to -\infty$ için $g_t(1, 0)$ vektörünün uzunluğu, her $\alpha$ için, $e^t \to 0$'dır. Demek ki yörünge her zaman sivri uca gider.
:::

::: answer chk:mahl-computing
1. $v = (4, 1)$, $w = (7, 2)$ ile $\frac{30}{17}$ elde ederiz, dolayısıyla $m = 2$ ve $u = (-1, 0)$'dır. Sonra $v = (-1, 0)$, $w = (4, 1)$, $m = -4$ ve $u = (0, 1)$'dir. Kafes $\mathbb{Z}^2$'dir.
2. $x + iy$ biçimi $\mathcal{F}$'dedir, dolayısıyla $v$ en kısa vektörlerden biridir ve $|v| = y^{-1/2}$'dir. En büyük değer, $y = \frac{\sqrt3}{2}$ için, $(4/3)^{1/4} \approx 1.0746$'dır.
3. Eş hacmi $1$ olan rastgele bir kafesi $\sqrt5$ ile çarpın.
:::

## Alıştırmalar

::: solution exr:mahl-points
(a) $\tau = i$. (b) $(3, 1)$'den $(1, 2)$'yi çıkarın: $(1, 2)$, $(2, -1)$ tabanı ortogonaldir ve iki vektörün de uzunluğu $\sqrt5$'tir. Demek ki $\tau = i$'dir. (c) $v = (1, 1)$ ve $w = (3, 0) - (1, 1) = (2, -1)$ ile $\langle v, w \rangle = 1$, $|v|^2 = 2$ ve eş hacim $3$'tür. Demek ki $|\operatorname{Re}\tau| = \frac12$ ve $\operatorname{Im}\tau = \frac32$'dir. $\pm\frac12 + \frac32i$ noktaları aynı kafestir. (d) $\langle v, w \rangle/|v|^2 = \frac12$ ve $\operatorname{Im}\tau = 2\sqrt3/4$'tür. Bu, $\frac12 + \frac{\sqrt3}{2}i$ köşesi, yani altıgen kafestir.
:::

::: solution exr:mahl-reduce
$v = (8, 3)$ ve $w = (13, 5)$ olsun. O zaman $\frac{119}{73}$, $m = 2$ ve $u = (-3, -1)$'i verir. Sonra $v = (-3, -1)$, $w = (8, 3)$ ve $-\frac{27}{10}$, $m = -3$, $u = (-1, 0)$'ı verir. Son olarak $v = (-1, 0)$, $w = (-3, -1)$, $m = 3$, $u = (0, -1)$'i verir. Demek ki kafes $\mathbb{Z}^2$'dir. Bu, $13 \cdot 3 - 5 \cdot 8 = -1$ determinantından da görülür. Determinantı $\pm 1$ olan bir tam sayı matrisinin tersi tam sayılıdır.
:::

::: solution exr:mahl-not-lattice
$\Gamma$'nın farklı elemanları arasında, matrisin bir elemanında en az $1$ uzaklık vardır, dolayısıyla $\Gamma$ ayrıktır. $g = kan$ koordinatlarında, sayısı $m$ olan elemanla sağdan çarpma $x = n_{12}$'nin yerine $x + m$ koyar ve $k$ ile $a$'yı korur. Demek ki $F = \{ 0 \le x < 1 \}$ kümesi her $g\Gamma$ yan kümesiyle tam olarak bir noktada kesişir. @lem:mahl-count ve @eq:mahl-hyperbolic gereğince eş hacim $\mu_G(F) = \int_0^\infty dy/y^2 = \infty$'dur.
:::

::: solution exr:mahl-hexagonal
1\. $\ge$ ile @eq:mahl-form-bound gereğince, uzunluğu $1$ olan bir $m + k\tau$ vektörü için $m^2 - |mk| + k^2 \le 1$'dir, dolayısıyla $(m, k)$; $\pm(1, 0)$, $\pm(0, 1)$, $\pm(1, 1)$, $\pm(1, -1)$'den biridir. $\pm 1$ vektörlerinin uzunluğu her zaman $1$'dir. $\pm\tau$ vektörlerininki $|\tau| = 1$ için $1$'dir. $|1 \pm \tau|^2 = 1 \pm 2x + |\tau|^2$'dir. Bu yalnızca $|\tau| = 1$ ve $x = \mp\frac12$ için $1$'dir. Demek ki köşelerde $6$, yayın öteki noktalarında $4$, başka her yerde $2$ tane en kısa vektör vardır.

2\. $\gamma$, $\tau$'yu sabit bırakıyorsa $\gamma$'nın verdiği tabanın biçimi ve eş hacmi $1, \tau$'nunkilerle aynıdır. Demek ki bu taban, $|\zeta| = 1$ ile $\zeta, \zeta\tau$'dur ve $\zeta\Lambda = \Lambda$'dır. Dolayısıyla $\zeta = \zeta \cdot 1$ en kısa vektörlerden biridir. Yalnızca iki tane varsa $\zeta = \pm 1$ ve $\gamma = \pm I$'dır. Dört tane varsa bunlar $\pm 1, \pm\tau$'dur. $\zeta = \pm\tau$ için $\tau^2$ de bunlardan biridir. $\tau \ne \pm 1$ olduğundan $\tau^2 = -1$ ve $\tau = i$'dir.

3\. Bunlar altıgen kafeslerdir (@cor:mahl-systole), dolayısıyla $6$ tane vardır.
:::

::: solution exr:mahl-cocompact
$1$ fonksiyonu $C_c(G/\Gamma)$'dadır. @lem:lhaa-fiber gereğince $C_c(G)$'de, bütün $g$'ler için $\sum_\gamma u(g\gamma) = 1$ olan bir $u \ge 0$ vardır. $u'$ böyle başka bir fonksiyon olsun. $\nu$ sağ değişmez olduğundan
$$ \int u \, d\nu = \int u(g)\sum_\gamma u'(g\gamma) \, d\nu(g) = \sum_\gamma \int u(g\gamma^{-1})u'(g) \, d\nu(g) = \int u' \, d\nu . $$ {#eq:mahl-same-mass}
$h \in G$ için $u'(g) = u(hg)$ fonksiyonunun özelliği $u$'nunkiyle aynıdır. Demek ki $\int u(hg) \, d\nu(g) = \int u \, d\nu > 0$'dır. @prop:lhaa-modular gereğince bir sol öteleme $\nu$'yü bir $\Delta_G(h)^{\pm 1}$ kuvvetiyle çarpar. Bu çarpan $1$ olmak zorundadır, dolayısıyla $\Delta_G = 1$'dir. @thm:lhaa-quotient-measure gereğince $G/\Gamma$ üzerinde değişmez bir $\lambda \ne 0$ Radon ölçüsü vardır. Sonludur, çünkü $G/\Gamma$ kompakttır.
:::

::: solution exr:mahl-finite-index
$G$ üzerinde $\int f \, d\mu_G < \infty$ olan sürekli bir $f > 0$ vardır, çünkü $G$ sayılabilir sayıda kompakt kümenin birleşimidir. @eq:mahl-unfold gereğince $s(g) = \sum_{\gamma \in \Gamma} f(g\gamma)$ toplamının $G/\Gamma$ üzerindeki integrali sonludur, dolayısıyla toplam hemen hemen her yerde sonludur. $s$'nin sonlu olduğu yerde $\varphi = f/s$, başka her yerde $\varphi = 0$ olsun. O zaman hemen hemen her yerde $\sum_{\gamma \in \Gamma}\varphi(g\gamma) = 1$'dir ve @eq:mahl-unfold gereğince $\operatorname{covol}(\Gamma) = \int_G \varphi \, d\mu_G$'dir.

$\Gamma$, $\Gamma'\delta_1, \dots, \Gamma'\delta_m$'nin ayrık birleşimi ve $\psi(g) = \sum_i \varphi(g\delta_i)$ olsun. O zaman hemen hemen bütün $g$'ler için $\sum_{\gamma' \in \Gamma'}\psi(g\gamma') = \sum_{\gamma \in \Gamma}\varphi(g\gamma) = 1$'dir. Dolayısıyla $\operatorname{covol}(\Gamma') = \int_G \psi \, d\mu_G$'dir. Sağ değişmezlik gereğince bu, $m\int_G \varphi \, d\mu_G = m\operatorname{covol}(\Gamma)$'dır.
:::

::: solution exr:mahl-unipotent
Elemanları tam sayı olan matrislerin $\Gamma$ grubu ayrıktır. $g \in N$ olsun. $i < j$ olan $I + mE_{ij}$ ile sağdan çarpma, $g$'nin $i$ sütununun $m$ katını $j$ sütununa ekler. Bu, $g_{ij}$'yi $m$ kadar değiştirir ve $j$ sütununda bunun dışında yalnızca $i$ satırının üstündeki elemanları değiştirir. Her $j = 2, \dots, n$ sütunu için $i = j - 1, j - 2, \dots, 1$'i bu sırayla alırız ve yeni $g_{ij}$, $[0, 1)$'de olacak biçimde $m \in \mathbb{Z}$ seçeriz. Sonraki hiçbir adım, işi bitmiş bir elemanı değiştirmez: aynı sütundaki sonraki adımlar yalnızca daha yukarıdaki satırların elemanlarını değiştirir ve başka sütunlar için yapılan adımlar $j$ sütununu değiştirmez. Demek ki her $g\Gamma$ yan kümesi, $N$'deki, köşegenin üstündeki elemanları $[0, 1]$'de olan matrislerin kompakt kümesiyle kesişir. Dolayısıyla $N/\Gamma$ kompakttır ve @exr:mahl-cocompact gereğince $\Gamma$ bir kafestir.
:::

::: solution exr:mahl-short
@eq:mahl-ell-y gereğince $\ell < r$ koşulu $y > r^{-2}$ olduğunu söyler. $r \le 1$ için $r^{-2} \ge 1$'dir, dolayısıyla bu, $|x| \le \frac12$ şeridinin $r^{-2}$'nin üstündeki kısmının tamamıdır. Alanı $\int_{r^{-2}}^\infty dy/y^2 = r^2$, pay ise $\frac3\pi r^2$'dir.

$r \ge 1$ için $y = r^{-2}$ doğrusu birim çemberle $x = \pm x_0$'da kesişir ve $r^{-2} \ge \frac{\sqrt3}{2}$ olduğundan $x_0 \le \frac12$'dir. $|x| \le x_0$ için yay doğrunun üstündedir ve bütün $y \ge \sqrt{1 - x^2}$'ler sayılır. $x_0 \le |x| \le \frac12$ için bütün $y > r^{-2}$'ler sayılır. Demek ki alan
$$ 2\int_0^{x_0} \frac{dx}{\sqrt{1 - x^2}} + 2\big( \tfrac12 - x_0 \big)r^2 = 2\arcsin x_0 + 2r^2\big( \tfrac12 - x_0 \big) , $$ {#eq:mahl-short-area}
olur ve $\frac3\pi$ çarpanı formülü verir. Bu, $r = 1$ için $\frac3\pi$, $r = (4/3)^{1/4}$ için $\frac6\pi\arcsin\frac12 = 1$'dir.
:::

::: solution exr:mahl-bounded-basis
$C$, sütunlarının uzunluğu en çok $R$ olan $g \in SL(n, \mathbb{R})$'lerin kümesi olsun. Matrisler uzayında kapalı ve sınırlıdır, dolayısıyla kompakttır. Her $\Lambda \in M$'nin betimlendiği gibi bir tabanı varsa bir vektörün işaretini değiştirebilir ve $g \in C$ ile $\Lambda = g\mathbb{Z}^n$ elde edebiliriz. Demek ki $M$, $C$'nin kompakt görüntüsündedir.

Tersine, $M$'nin $L$ kapanışı kompakt olsun. $\{ g : \lVert g \rVert < R \}$ açık kümelerinin $X_n$'deki görüntüleri açıktır ve $X_n$'yi örter. $R$ ile birlikte büyürler, dolayısıyla bunlardan biri $L$'yi içerir. $g$'nin bir sütununun uzunluğu en çok $\lVert g \rVert$'dir.
:::

::: solution exr:mahl-forms
1\. @lem:mahl-no-zero lemmasındaki gibi, $p \mid x^2 + y^2$'nin $p \mid x$ ve $p \mid y$'yi gerektirdiğini göstermek yeter. O zaman $p^2 \mid pz^2$, dolayısıyla $p \mid z$'dir ve çözümü $p$'ye bölebiliriz. $p$'nin $y$'yi bölmediğini varsayalım. O zaman $y$'nin $p$ modülünde bir tersi vardır ve $s = xy^{-1}$, $p$ modülünde $s^2 = -1$'i sağlar. Demek ki $s$'nin, $p$ modülünde sıfırdan farklı $p - 1$ sınıfın grubundaki mertebesi $4$'tür ve $4 \mid p - 1$'dir. Bu yanlıştır. Demek ki $p \mid y$ ve sonra $p \mid x$'tir.

2\. $1^2 + 2^2 = 5 \cdot 1^2$. $x^2 + y^2 - 7z^2$ için 1. madde $0$ dışında tam sayı olan bir sıfır bulunmadığını gösterir, dolayısıyla tam sayı noktaları bu formun grubunda kokompakt bir kafestir. $x^2 + y^2 - 5z^2$ için teorem hiçbir şey söylemez. Godement ölçütü gereğince tam sayı noktaları kokompakt değildir.
:::

::: solution exr:mahl-quadratic
1\. $\alpha + \alpha' = b/a$ ve $\alpha\alpha' = c/a$'dır; bu, çarpımı verir. Kökler irrasyoneldir. Demek ki $m$, $q$ tam sayıları ile $m + q\alpha = 0$ olması $q = 0$ ve $m = 0$'ı gerektirir ve aynısı $\alpha'$ için de geçerlidir.

2\. $x = m + q\alpha$ olsun. O zaman $m + q\alpha' = x - q(\alpha - \alpha') = -(\alpha - \alpha')\big( q - \frac{x}{\alpha - \alpha'} \big)$'dür. $\beta = -1/(\alpha - \alpha')$ ile $M(m, q)$ vektörü $(x, q + \beta x)$'tir. Demek ki $(X, Y) = M(m, q)$ olmak üzere $Q(m, q) = -a(\alpha - \alpha') \cdot X \cdot Y$'dir. $g_t$ matrisi $XY$ çarpımını korur, dolayısıyla $h_t = M^{-1}g_tM$, $Q$'yu korur.

3\. $H$, $Q$'nun grubu olsun. @thm:mahl-anisotropic gereğince $H\mathbb{Z}^2$ yörüngesi kompakttır, dolayısıyla $M$ altındaki görüntüsü kompakttır. Bu görüntü, $B = \begin{pmatrix} 1 & 0 \\ \beta & 1 \end{pmatrix}$ olmak üzere bütün $Mh_t\mathbb{Z}^2 = g_tM\mathbb{Z}^2 = g_tB\Lambda_\alpha$ kafeslerini içerir. Şimdi $g_t\Lambda_\alpha = (g_tB^{-1}g_t^{-1})\,g_tB\Lambda_\alpha$'dır ve birinci çarpan $\begin{pmatrix} 1 & 0 \\ -\beta e^{-2t} & 1 \end{pmatrix}$, $t \ge 0$ için kompakt bir kümede kalır. @eq:mahl-ell gereğince $\ell(g_t\Lambda_\alpha)$ sayılarının $t \ge 0$ için pozitif bir alt sınırı vardır. @thm:mahl-dani gereğince $\alpha$ sayısı kötü yaklaşılabilirdir.
:::

::: solution exr:mahl-sol
$S$ matrisi simetriktir, determinantı $1$ ve izi $3$'tür. Özdeğerleri $\mu = \frac{3 + \sqrt5}{2}$ ve $\mu^{-1}$'dir, dolayısıyla $T = \log\mu \approx 0.9624$ ve gerçek, tersinir bir $P$ ile $PSP^{-1} = \operatorname{diag}(\mu, \mu^{-1}) = g_T$'dir.

$g_{kT}P = PS^k$ olduğundan $(Pm, kT)(Pm', k'T) = (P(m + S^km'), (k + k')T)$'dir ve bu $\Gamma$'dadır, çünkü $S^k$'nin elemanları tam sayıdır. Tersi $(-PS^{-k}m, -kT)$'dir. Demek ki $\Gamma$ bir alt gruptur. Ayrıktır, çünkü $P\mathbb{Z}^2$, $\mathbb{R}^2$'de, $T\mathbb{Z}$ ise $\mathbb{R}$'de ayrıktır.

$(v, t) \in G$ olsun. Sağdan $(0, kT)$ ile çarparız ve $t' = t + kT \in [0, T)$ olan $(v, t')$'yü elde ederiz. Sonra $(Pm, 0)$ ile çarparız ve $(v + g_{t'}Pm, t')$'yü elde ederiz. $m$'yi, bu birinci bileşen $g_{t'}P[0, 1]^2$'de olacak biçimde seçebiliriz. Demek ki her yan küme kompakt $\{ (g_sPx, s) : x \in [0, 1]^2, 0 \le s \le T \}$ kümesiyle kesişir. Dolayısıyla $G/\Gamma$ kompakttır ve @exr:mahl-cocompact gereğince $\Gamma$ bir kafestir.

Buradan $G$'nin unimodüler olduğu çıkar. $ax + b$ dönüşümlerinin grubunda $a \ne 1$ olan her $x \mapsto ax$ ölçeklemesi, normal alt gruptaki uzunlukları büyütür ya da küçültür. Burada $\det g_s = 1$'dir: bir yön büyür, öteki aynı çarpanla küçülür.
:::

::: solution exr:mahl-cusp-measure
$a_i = a_1/(t_1 \cdots t_{i - 1})$ ve $\prod_i a_i = 1$'den $a_1^n = \prod_{i = 2}^n t_1 \cdots t_{i - 1} = \prod_{i = 1}^{n - 1} t_i^{n - i}$ elde ederiz.

*Üst sınır.* @thm:mahl-siegel teoreminin ispatı gereğince $\ell < r$ olan her kafesin $\mathfrak{S}$'de, $a_1 = \ell < r$ olan bir tabanı vardır. Demek ki $F = \{ g \in \mathfrak{S} : a_1 < r \}$'ye uygulanan @lem:mahl-count gereğince $\mu_G(F)$ için bir sınır bulmak yeter. $t_2, \dots, t_{n - 1}$'i sabit tutun ve $q = \prod_{i \ge 2} t_i^{n - i}$ olsun. Koşul $t_1^{n - 1} < r^n/q$'dur ve
$$ \int_{t_1^{n - 1} < r^n/q} t_1^{n - 1} \, \frac{dt_1}{t_1} = \frac{r^n}{(n - 1)q} . $$ {#eq:mahl-cusp-integral}
$1/q$ çarpanı, öteki $t_i$'lerin üssünü $i(n - i)$'den $(i - 1)(n - i) > 0$'a değiştirir. Demek ki $2 \le i \le n - 1$ için $0 < t_i \le \frac{2}{\sqrt3}$ üzerindeki integraller yakınsar ve $\mu_G(F) \le C'r^n$'dir.

*Alt sınır.* $F'$, $t_1^{n - 1} < r^n$ ve $i \ge 2$ için $\frac12 \le t_i \le 1$ olan $g \in \mathfrak{S}$'lerin kümesi olsun. $F'$ üzerinde $a_1^n \le t_1^{n - 1} < r^n$'dir, dolayısıyla $\ell < r$'dir. $F'$'nün ölçüsü, $c' > 0$ ile $c'r^n$'dir. $F'$'nün bir yan kümedeki elemanlarının sayısının yalnızca $n$'ye bağlı bir $m$ sınırı olduğunu gösteriyoruz. O zaman @lem:mahl-count gereğince $\lambda(\ell < r) \ge c'r^n/m$'dir.

$v_1, \dots, v_n$, $F'$'den bir taban olsun. $t_1 < 1$ olduğundan $a_1 < a_2 \le \dots \le a_n$'dir. Sıfırdan farklı son katsayısı $m_j$ olan bir $\sum m_jv_j$ vektörünün uzunluğu en az $a_j$'dir. Demek ki en kısa vektörler yalnızca $\pm v_1$'dir ve $v_1$, işaret farkıyla biriciktir. $v_1^\perp$'de $v_2', \dots, v_n'$ izdüşümleri $\Lambda'$'nün bir tabanıdır. Aynı argüman gereğince $\ell(\Lambda') = a_2$'dir ve $a_i \le 2^{n}a_2$, $|v_j'| \le n2^na_2$'yi verir. $\Lambda'$'nün noktalarının çevresindeki $\frac12a_2$ yarıçaplı yuvarlar örtüşmez. Demek ki $\Lambda'$'nün $n2^na_2$ yarıçaplı yuvardaki noktalarının sayısının yalnızca $n$'ye bağlı bir sınırı vardır. Her $v_j'$ için onun üzerinde $|n_{1j}| \le \frac12$ olan en çok iki $v_j \in \Lambda$ vardır. Bu, tabanların sayısını sınırlar.

Her $r > 0$ için $\{ \ell < r \}$ kümesinin ölçüsü pozitiftir, dolayısıyla küme boş değildir. @thm:mahl-mahler gereğince $X_n$ uzayı kompakt değildir.
:::

::: solution exr:mahl-free
1\. $X$ ve $Y$, düzlemdeki $|x| > |y|$ ve $|x| < |y|$ kümeleri olsun. $k \ne 0$ ve $(x, y) \in Y$ için $|x + 2ky| \ge 2|y| - |x| > |y|$'dir, dolayısıyla $U^kY \subseteq X$'tir. Aynı biçimde $L^kX \subseteq Y$'dir. $w = U^{k_1}L^{k_2}U^{k_3} \cdots U^{k_s}$, üsleri sıfırdan farklı olan ve $U$'nun bir kuvvetiyle başlayıp biten bir kelime olsun. O zaman $wY \subseteq X$'tir, dolayısıyla $w \ne I$'dır. $\ne 1$ olan başka her indirgenmiş kelime, $U$'nun uygun bir kuvvetiyle eşlenirse böyle bir kelime olur. Demek ki hiçbir indirgenmiş kelime $I$'yı vermez.

2\. $S$, betimlenen matrislerin kümesi olsun. Böyle matrislerin çarpımları ve tersleri aynı türdendir, dolayısıyla $S$ bir gruptur. $U$ ve $L$'yi içerir, dolayısıyla $F \subseteq S$'dir. $g \in S$'nin birinci sütunu, $a$ tek sayı ve $c$ çift sayı olmak üzere $(a, c)$ olsun; demek ki $|a| \ne |c|$'dir. $|a| > |c| > 0$ ise bir $U^kg$'nin birinci elemanı, $|a + 2kc| \le |c|$, hatta $< |c|$ olan $a + 2kc$'dir. $|c| > |a|$ ise bir $L^kg$'nin ikinci elemanı, büyüklüğü $|a|$'dan küçük olan $c + 2ka$'dır. Bu adımlar $|a| + |c|$'yi küçültür, dolayısıyla sonunda $c = 0$'dır. O zaman $a = \pm 1$'dir ve $4$ modülünde kalan nedeniyle $a = 1$'dir. Demek ki son matris $U$'nun bir kuvvetidir ve $g \in F$'dir.

3\. $F$ grubu, $SL(2, \mathbb{Z})$'den sonlu $SL(2, \mathbb{Z}/4)$ grubuna homomorfizmanın çekirdeğini içerir. Demek ki $F$'nin $SL(2, \mathbb{Z})$'deki indeksi sonludur ve @thm:mahl-modular ile @exr:mahl-finite-index gereğince $F$ bir kafestir.
:::

::: solution exr:mahl-density
$B$, $0$ çevresinde, hacmi $V < 2\zeta(n)$ olan bir yuvar olsun. @thm:mahl-siegel-formula gereğince $B$'deki ilkel vektörlerin ortalama sayısı $V/\zeta(n) < 2$'dir. $v$ ile birlikte $-v$ de $B$'dedir, dolayısıyla bunların sayısı çift sayıdır ve $B$'de hiçbir ilkel vektörü olmayan bir kafes vardır. O zaman bu kafesin $B$'de sıfırdan farklı hiçbir vektörü yoktur, çünkü her biri, $|w| \le |mw|$ olan ilkel bir $w$ vektörünün bir $mw$ katıdır.

Demek ki hacmi $2\zeta(n)$ olan yuvarın $R_0$ yarıçapından küçük her $R$ için $\ell \ge R$ olan bir kafes vardır. @cor:mahl-systole gereğince $\ell$ fonksiyonunun bir maksimumu vardır ve maksimum $\ge R_0$'dır. $\Lambda$, $\ell(\Lambda) \ge R_0$ olan bir kafes olsun. Noktalarının çevresindeki $R_0/2$ yarıçaplı yuvarlar örtüşmez. Hacmi $1$ olan her hücre için bir yuvar vardır, dolayısıyla yoğunluk bir yuvarın hacmi olan $2\zeta(n)/2^n$'dir.

$n = 2$ için bu $\frac{\pi^2}{12} \approx 0.8225$'tir. Altıgen kafes için $\ell^2 = \frac{2}{\sqrt3}$'tür ve yoğunluk $\frac\pi4 \cdot \frac{2}{\sqrt3} \approx 0.9069$'dur.
:::

::: solution exr:mahl-matrix
$\Lambda_A$'nın sıfırdan farklı vektörleri, $x = Aq + p$ olan $(x, q)$'lardır. $|x|^m|q|^n$ sayısı $g_t(x, q) = (e^{t/m}x, e^{-t/n}q)$ için de aynıdır.

$A$, $c$ sabitiyle kötü yaklaşılabilir olsun. $q \ne 0$ ise $g_t(x, q)$'nun $x'$ ve $q'$ kısımları $|x'|^m|q'|^n \ge c$'yi sağlar, dolayısıyla büyük olanı en az $c^{1/(m + n)}$'dir. $q = 0$ ise $x = p$'dir ve $t \ge 0$ için $|x'| \ge |p| \ge 1$'dir. Demek ki $\ell(g_t\Lambda_A) \ge \min(1, c^{1/(m + n)})$'dir ve @thm:mahl-mahler gereğince kapanış kompakttır.

Tersine, $0 < r \le 1$ olmak üzere, bütün $t \ge 0$ için $\ell(g_t\Lambda_A) \ge r$ olsun. $q \ne 0$ ve $x = Aq + p$ olsun. $e^{-t/n}|q| = \frac r2$ olan $t$'yi seçin. Bu $t$ pozitiftir, çünkü $|q| \ge 1$'dir. $g_t(x, q)$ vektörünün uzunluğu en az $r$'dir, dolayısıyla $e^{t/m}|x| \ge \frac{\sqrt3}{2}r \ge \frac r2$'dir. Dolayısıyla $|x|^m|q|^n = (e^{t/m}|x|)^m(e^{-t/n}|q|)^n \ge (\frac r2)^{m + n}$'dir ve $A$ kötü yaklaşılabilirdir.
:::

::: solution exr:mahl-law
`examples/G12/lattices` testi bir çalıştırmada bu payları verir. Kesin değerler @eq:mahl-short ve @eq:mahl-short-long eşitlikleridir.

| $r$ | $\ell < r$ olanların payı | kesin olasılık |
| --- | --- | --- |
| $0.5$ | $0.2412$ | $0.2387$ |
| $1$ | $0.9554$ | $0.9549$ |
| $1.02$ | $0.9792$ | $0.9791$ |
| $1.05$ | $0.9963$ | $0.9963$ |

$r = 0.5$ için standart hata $\sqrt{0.2387 \cdot 0.7613/100\,000} \approx 0.0013$'tür. Oradaki fark yaklaşık iki standart hatadır, öteki satırlarda ise birden küçüktür.
:::

::: solution exr:mahl-lean
Bir karenin $3$ ile bölümünden kalan $0$ ya da $1$'dir, dolayısıyla `three_dvd`, $3$'ün $x$ ve $y$'yi böldüğünü bulur. O zaman $3$, $z$'yi de böler ve $(x/3, y/3, z/3)$ bir çözümdür. @lem:mahl-no-zero lemmasının ispatı bu noktada en küçük bir çözüm alır. Lean'de $|z|$ için bir $n$ sınırı üzerinde tümevarım daha kolaydır ve `descent` bu yolla $z = 0$ olduğunu gösterir. Geriye $x^2 + y^2 = 0$ kalır.

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring

theorem three_dvd {x y z : ℤ} (h : x ^ 2 + y ^ 2 = 3 * z ^ 2) :
    x % 3 = 0 ∧ y % 3 = 0 := by
  have hx : x % 3 = 0 ∨ x % 3 = 1 ∨ x % 3 = 2 := by omega
  have hy : y % 3 = 0 ∨ y % 3 = 1 ∨ y % 3 = 2 := by omega
  have h' : (x ^ 2 + y ^ 2) % 3 = 0 := by rw [h]; exact Int.mul_emod_right 3 _
  rcases hx with hx | hx | hx <;> rcases hy with hy | hy | hy <;>
    simp [pow_two, Int.add_emod, Int.mul_emod, hx, hy] at h' ⊢

theorem descent (n : ℕ) : ∀ x y z : ℤ, z.natAbs ≤ n → x ^ 2 + y ^ 2 = 3 * z ^ 2 → z = 0 := by
  induction n with
  | zero => intro x y z hz _; omega
  | succ n ih =>
    intro x y z hz h
    obtain ⟨hx, hy⟩ := three_dvd h
    obtain ⟨a, rfl⟩ := Int.dvd_of_emod_eq_zero hx
    obtain ⟨b, rfl⟩ := Int.dvd_of_emod_eq_zero hy
    have hz3 : z % 3 = 0 := by
      have h2 : (z ^ 2) % 3 = 0 := by
        rw [show z ^ 2 = 3 * (a ^ 2 + b ^ 2) by linarith]; exact Int.mul_emod_right 3 _
      have hc : z % 3 = 0 ∨ z % 3 = 1 ∨ z % 3 = 2 := by omega
      rcases hc with hc | hc | hc <;> simp [pow_two, Int.mul_emod, hc] at h2 ⊢
    obtain ⟨c, rfl⟩ := Int.dvd_of_emod_eq_zero hz3
    have hc : c = 0 := ih a b c (by omega) (by linarith)
    omega

example (x y z : ℤ) (h : x ^ 2 + y ^ 2 = 3 * z ^ 2) : x = 0 ∧ y = 0 ∧ z = 0 := by
  obtain rfl := descent z.natAbs x y z le_rfl h
  have hx : x ^ 2 = 0 := by linarith [sq_nonneg x, sq_nonneg y]
  have hy : y ^ 2 = 0 := by linarith [sq_nonneg x, sq_nonneg y]
  exact ⟨pow_eq_zero_iff (two_ne_zero) |>.mp hx, pow_eq_zero_iff (two_ne_zero) |>.mp hy, rfl⟩
```
:::
