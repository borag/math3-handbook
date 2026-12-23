---
title: "Çözümler"
source: content/N11-elliptic-equations/04-l2-regularity/solutions.md
source_hash: "ccf48378"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:edq-opening
1. Fonksiyonun desteği kompakt değildir. Kısmi integrasyonlarda sınır terimleri ortaya çıkar ve burada bunlar $0$ değildir.
2. $\Delta u = -5u$ ve $\int u^2 \, dx = \pi^2$'dir, dolayısıyla sağ taraf $25 \pi^2$'dir. Solda $\partial_{11} u$ ve $\partial_{22} u$'nun kareleri $\pi^2$ ve $16 \pi^2$ verir, $2 \cos x \cos 2y$ karışık türevi ise $2 \cdot 4 \pi^2$ verir. Toplam $25 \pi^2$'dir. Fonksiyon periyodiktir, dolayısıyla karşılıklı kenarlar üzerindeki sınır terimleri birbirini götürür.
3. Hayır. Bir $q \ne 0$ sabitiyle $u' = \frac qA$'dır ve $0$'ın yakınında $u''$ türevinin büyüklüğü $\frac{|q|}{2 \sqrt{|x|}}$'tir. Karesi integrallenebilir değildir.
:::

::: answer chk:edq-quotients
1. $D^h u(x) = 2x + h$'dir ve limit $2x$'tir.
2. Bütün açık $V \subset U$ kümelerine, $V = U$'ya da.
3. Son adımda. $p > 1$ için $p' < \infty$'dur, dolayısıyla test fonksiyonları $L^{p'}$'de yoğundur ve $L^{p'}$ üzerindeki her sınırlı fonksiyonel $L^p$'deki bir fonksiyondur.
4. Evet. İspat bir $h \to 0$ limiti alır ve bunun için bir dizi yeterlidir.
:::

::: answer chk:edq-caccioppoli
1. $\zeta^2 (u - m)$, $H^1$'dedir ve desteği $B_R$ içinde kompakttır, dolayısıyla $H_0^1(B_R)$'dedir. $u - m$ fonksiyonu $\partial B_R$ üzerinde $0$ olmayabilir.
2. $u$'nun $B_R$ üzerindeki ortalaması.
3. $u_k$ harmonik olduğundan $\int |\nabla u_k|^2 \, dx = \int_{\partial B_1} u_k \, \partial_r u_k \, dS = k \int_0^{2\pi} \cos^2 k\theta \, d\theta = \pi k$'dir.
:::

::: answer chk:edq-interior
1. $n = 3$ için evet: her yuvar üzerinde $u \in H^2$ ve $H^2 \subset C^{0,1/2}$'dir. $n = 4$ için @thm:esm-embedding teoreminin $kp = n$ sınır durumundayız. O zaman $u$, yuvarlar üzerinde $q < \infty$ olan bütün $L^q$'lardadır, ama sürekli olmayabilir.
2. @eq:edq-main eşitliğinin sağındaki ikinci terimdeki $|D_k^h A| \le K$ sınırında.
3. $f$, $L^2$'dedir ve $H^1$'de değildir. Demek ki her daha küçük disk üzerinde $u \in H^2$ elde ederiz. Her açık yarıda $f$ pürüzsüzdür, dolayısıyla $u$ orada pürüzsüzdür.
4. İkinci fonksiyonun desteği kompakt değildir, dolayısıyla izin verilen bir test fonksiyonu değildir.
:::

::: answer chk:edq-boundary
1. Kaydırma düz yüzü yerinden oynatır. Kaydırılmış fonksiyon orada $0$ değildir ve $h$'nin bir işareti için düz yüzün yakınında tanımlı değildir.
2. $D\Phi^{-1} = \begin{pmatrix} 1 & 0 \\ -y_1 & 1 \end{pmatrix}$'dir, dolayısıyla $\tilde A = \begin{pmatrix} 1 & -y_1 \\ -y_1 & 1 + y_1^2 \end{pmatrix}$'dir. $y_1 = 0$'da birim matristir.
3. $\tilde A$ Lipschitz olmalıdır ve $u = w \circ \Phi^{-1}$ için zincir kuralı, $\Phi^{-1}$'in sınırlı ikinci türevlerini gerektirir. $\psi$'nin gradyanının Lipschitz olması ikisi için de yeterlidir.
4. Bütün $\gamma < 1$ için, çünkü düzlemde $H^2(U) \subset C^{0,\gamma}(\bar U)$'dur.
:::

::: answer chk:edq-classical
1. Evet: $u = \frac{1}{2\pi^2} \sin \pi x_1 \sin \pi x_2$. Bir köşe verilerin çoğu için sorun çıkarır, hepsi için değil.
2. $u = \frac14 (1 - |x|^2)$, bir polinom.
3. İspat $U$'nun içinde $G$'yi çıkarır ve $LG$ sınıra kadar pürüzsüz olmalıdır. Pürüzsüz bir sınır için $\partial U$ üzerindeki her pürüzsüz fonksiyonun böyle bir genişletmesi vardır.
:::

::: answer chk:edq-corners
1. Deliğin köşelerinde bölgenin açısı $\frac{3\pi}{2}$'dir. Demek ki en küçük üs $\frac23$'tür. Altıgenin köşelerinde $\frac32$'dir.
2. $\alpha \ge 1$ için gradyan sınırlıdır ve bütün $p$'lere izin vardır. $\alpha < 1$ için $p(1 - \alpha) < 2$ gerekir. $\alpha \ne 1$ için ikinci türevlerin büyüklüğü $r^{\alpha - 2}$'dir. $\alpha < 2$, $\alpha \ne 1$ için $p < \frac{2}{2 - \alpha}$ gerekir. $\alpha \ge 2$ için bütün $p$'lere izin vardır.
3. $\Delta v = -2n$, $|D^2 v|^2 = 4n$, $\partial_\nu v = -2$ ve $H = n - 1$'dir. $|\partial B_1| = n |B_1|$ ile iki taraf da $4n^2 |B_1|$'dir.
4. $s$ fonksiyonu $S_\omega$'nın sınırının yakınında sıfır değildir. Onu $\eta$ ile çarparsak Laplasyen artık $0$ olmaz. Üstelik $\eta s \notin H^2$'dir ve özdeşlik $H_0^2$ gerektirir.
:::

::: answer chk:edq-fem
1. $\alpha = \frac12$'dir. Demek ki mertebe enerji normunda $\frac12$, $L^2$'de $1$'dir. Her $g > 2$ onları onarır.
2. Birinci sınırda $u$ için, ikincisinde $z$ için.
3. $z$'nin sağ tarafı hâlâ $e \in L^2(U)$'dur. Demek ki $\lVert e \rVert \le C h \lVert \nabla e \rVert$'dir. Enerji hatasının kendisinin hiçbir mertebesi olmasa bile $L^2$'deki hata, enerji hatasından bir $h$ çarpanı daha iyidir.
:::

## Alıştırmaların çözümleri

::: solution exr:edq-square-root
$x \ge 0$ için fark bölümü $2x + h$, $x \le -h$ için $-2x - h$'dir. $0 < \tau < 1$ olmak üzere $x = -\tau h$ için $h ((1 - \tau)^2 + \tau^2)$'dir ve $2|x| = 2 \tau h$'den farkı $h (1 - 4\tau + 2\tau^2)$'dir. Demek ki her yerde $|D^h u - 2|x|| \le h$'dir. Zayıf ikinci türev $2 \operatorname{sign} x$'tir. Sınırlıdır, dolayısıyla her sınırlı aralık üzerinde $u \in H^2$'dir ve $u$, $C^2$ sınıfından değildir.
:::

::: solution exr:edq-angles
$k$ mertebeli her türevin büyüklüğü, $\alpha (\alpha - 1) \cdots (\alpha - k + 1)$ çarpanıyla, $r^{\alpha - k}$'dir. Gradyan $\alpha \ge 1$, yani $\omega \le \pi$ için $0$'da süreklidir. Üçüncü türevlerin karesi, $2(\alpha - 3) > -2$ ise, yani $\alpha > 2$ ve $\omega < \frac\pi2$ için, ya da çarpan $0$ ise integrallenebilirdir. Çarpan $\alpha = 1$ ve $\alpha = 2$ için $0$'dır: $s = x_2$ ve $s = 2 x_1 x_2$. Demek ki $\omega \le \frac\pi2$ için ve $\omega = \pi$ için $s \in H^3$'tür.
:::

::: solution exr:edq-saddle
$|\nabla u|^2 = 4 |x|^2$'dir, dolayısıyla sol taraf $4 \int_0^r 2\pi t^3 \, dt = 2 \pi r^4$'tür. $u = |x|^2 \cos 2\theta$ ile $\int_{B_{2r}} u^2 \, dx = \pi \int_0^{2r} t^5 \, dt = \frac{32}{3} \pi r^6$ elde ederiz. $A = I$ için sabit $17$'dir, dolayısıyla sağ taraf $\frac{544}{3} \pi r^4$'tür. Bu, sol tarafın $\frac{272}{3} \approx 91$ katıdır.
:::

::: solution exr:edq-line
Bütün $\varphi$ test fonksiyonları için $\int_0^1 u' \varphi' \, dx = \int_0^1 f \varphi \, dx$ zayıf denklemi, $(u')' = -f$'nin tanımıdır. $u'$ ve $f$, $L^2(0, 1)$'de olduğundan $u' \in H^1(0, 1)$'dir.

$f = x^{-1/4}$ için iki kez integral almak $u = -\frac{16}{21} x^{7/4} + c x$ verir ve $u(1) = 0$, $u = \frac{16}{21} ( x - x^{7/4} )$ verir. $u'' = -x^{-1/4}$ fonksiyonu sınırlı değildir, dolayısıyla $u \notin C^2[0, 1]$'dir.
:::

::: solution exr:edq-fourier
$D_k^h u$'nun Fourier dönüşümü, $m_h(\xi) = \frac1h ( e^{2\pi i h \xi_k} - 1 )$ ile $m_h \hat u$'dur. $|m_h(\xi)| \le 2\pi |\xi_k|$'dir ve $h \to 0$ için $m_h(\xi) \to 2\pi i \xi_k$ olur. Plancherel teoremi ve Fatou lemması gereğince
$$ \int |2\pi \xi_k|^2 \, |\hat u|^2 \, d\xi \le \liminf_j \int |m_{h_j}|^2 \, |\hat u|^2 \, d\xi = \liminf_j \lVert D_k^{h_j} u \rVert^2 \le K^2 . $$
Demek ki $2\pi i \xi_k \hat u \in L^2$'dir. Bu, $\partial_k u$ zayıf türevinin dönüşümüdür ve normu en çok $K$'dir. $\partial_k u \in L^2$ ise $|2\pi \xi_k|^2 |\hat u|^2$ integrallenebilirdir ve $|m_h|^2 |\hat u|^2$'yi üstten sınırlar. Demek ki baskın yakınsaklık gereğince $\lVert D_k^h u \rVert \to \lVert \partial_k u \rVert$ olur.
:::

::: solution exr:edq-rectangle
*Sonlu toplamlar.* $v = \sum c_{jk} \sin \frac{j\pi x_1}{a} \sin \frac{k\pi x_2}{b}$ sonlu bir toplam olsun ve $p = \frac{j\pi}{a}$, $q = \frac{k\pi}{b}$ koyun. Sinüs çarpımları ortogonaldir, $\partial_{12} v$'deki kosinüs çarpımları da öyledir. Hepsinin normunun karesi $\frac{ab}{4}$'tür. Demek ki
$$ \int_U |D^2 v|^2 \, dx = \frac{ab}{4} \sum c_{jk}^2 ( p^4 + 2 p^2 q^2 + q^4 ) = \frac{ab}{4} \sum c_{jk}^2 (p^2 + q^2)^2 = \int_U (\Delta v)^2 \, dx . $$

*Limit.* $f = -\Delta u \in L^2(U)$ olsun. Sinüs çarpımları bir tam ortogonal sistemdir, dolayısıyla sinüs serisinin $f_N$ kısmi toplamları $L^2(U)$'da $f$'ye yakınsar. $-\Delta v_N = f_N$ olan $v_N$ sonlu toplamlarını elde etmek için $f_N$'nin katsayılarını $p^2 + q^2$'ye bölün. $v_N - v_M$'ye uygulanan birinci kısım ve @eq:ewk-estimate-zero gereğince bunlar $H^2(U)$'da bir Cauchy dizisidir. $v \in H^2(U) \cap H_0^1(U)$ limiti $-\Delta v = f$'yi sağlar. Zayıf çözüm biriciktir, dolayısıyla $v = u$'dur. Özdeşlik limite geçer.
:::

::: solution exr:edq-liouville
$|u| \le M$ olsun. $u$'nun bütün türevleri harmoniktir. Harmonik bir $v$ fonksiyonu için @eq:edq-caccioppoli eşitsizliği $\int_{B_r} |\nabla v|^2 \, dx \le \frac{17}{r^2} \int_{B_{2r}} v^2 \, dx$ verir. Bunu $k$ kez, önce $k - 1$ mertebeli türevler için, en son da en büyük yuvarda $u$ için kullanırız:
$$ \int_{B_r} |D^k u|^2 \, dx \le \frac{C}{r^{2k}} \int_{B_{2^k r}} u^2 \, dx \le C' M^2 r^{n - 2k} . $$
$2k > n$ alın ve $r \to \infty$ olsun. O zaman $D^k u = 0$'dır, dolayısıyla $u$ bir polinomdur. Sınırlı bir polinom sabittir.
:::

::: solution exr:edq-lipschitz-wall
$q = a u'$ akısı sabittir ve $1 = \int_0^1 u' \, dx = q \int_0^1 \frac{dx}{a} = 2 q \ln \frac32$'dir. Demek ki $q = 1.233$ ile $u' = \frac{q}{a}$'dır. Bu Lipschitz'dir, dolayısıyla $u \in H^2(0, 1)$'dir. $u'' = -\frac{q a'}{a^2}$'dir; bu, $x < \frac12$ için $\frac{q}{a^2}$, $x > \frac12$ için $-\frac{q}{a^2}$'dir. $x = \frac12$'de $q$'dan $-q$'ya sıçrar. Demek ki $u$, $C^2$ sınıfından değildir ve $u''$'nün $L^2$'de zayıf türevi yoktur.

Örnek @thm:edq-interior-smooth teoremini tamamlar: $f = 0$ olmasına karşın, $u \in H^3$ için Lipschitz bir katsayı yetmez.
:::

::: solution exr:edq-neumann
*Madde 1.* Düzlem boyunca bir kaydırma $U$'yu kendisine gönderir, dolayısıyla $v \in H^1(U)$'dur ve @eq:edq-parts, $l$ yönü için $U$ üzerinde geçerlidir. $w = D_l^h u$ ile denklem
$$ \lVert \nabla w \rVert^2 + \lVert w \rVert^2 = -\int_U f \, D_l^{-h} w \, dx \le \lVert f \rVert \, \lVert \partial_l w \rVert \le \lVert f \rVert \, \lVert \nabla w \rVert , $$
verir; burada @eq:edq-easy eşitsizliğini kullandık. Demek ki her $h$ için $\lVert D_l^h \nabla u \rVert \le \lVert f \rVert$'dir. @prop:edq-quotients gereğince $\partial_l \nabla u \in L^2(U)$'dur. Bu, fark bölümlerinin zayıf limitidir, dolayısıyla normu en çok $\lVert f \rVert$'dir.

*Madde 2.* Test fonksiyonları için denklem, zayıf anlamda $-\Delta u + u = f$ olduğunu söyler. Demek ki $\partial_{nn} u = u - f - \sum_{l < n} \partial_{ll} u \in L^2(U)$ ve $u \in H^2(U)$'dur. Şimdi $v$, $C_c^\infty(\mathbb{R}^n)$'deki bir fonksiyonun kısıtlaması olsun. $v$'nin desteğini içeren bir yarım yuvarda, düz yüz üzerinde $\nu = -e_n$ ile, @cor:esb-green gereğince
$$ \int_U f v \, dx = \int_U (\nabla u \cdot \nabla v + u v) \, dx = \int_U (-\Delta u + u) v \, dx - \int_{\partial U} v \, \partial_n u \, dS . $$
Demek ki bütün bu $v$'ler için $\int_{\partial U} v \, \partial_n u \, dS = 0$'dır ve $\partial U$ üzerinde $\partial_n u = 0$'dır.
:::

::: solution exr:edq-hole
*Madde 1.* $Q = B_{2\rho} \setminus \bar B_\rho$ olsun. $m = u_Q$ ile @prop:edq-caccioppoli önermesinin son cümlesi gereğince $\int_{B_\rho} |\nabla u|^2 \, dx \le \frac{C}{\rho^2} \int_Q |u - u_Q|^2 \, dx$'tir. $n \ge 2$ için $Q$ halkası bağlantılı bir Lipschitz bölgesidir. @thm:esm-poincare-wirtinger ve ölçekleme gereğince son integral en çok $C' \rho^2 \int_Q |\nabla u|^2 \, dx$'tir; burada $C'$ yalnızca $n$'ye bağlıdır.

*Madde 2.* $\varphi(\rho) = \int_{B_\rho} |\nabla u|^2 \, dx$ olsun. Toplamadan sonra $(1 + C_1) \, \varphi(\rho) \le C_1 \, \varphi(2\rho)$ olur. Demek ki $\vartheta = \frac{C_1}{1 + C_1} < 1$ ile $\varphi(\rho) \le \vartheta \, \varphi(2\rho)$'dur. $\vartheta = 2^{-2\alpha}$ yazın. $r \le R$ için $2^{-k-1} R < r \le 2^{-k} R$ olan bir $k \ge 0$ seçin. O zaman
$$ \varphi(r) \le \varphi(2^{-k} R) \le \vartheta^k \varphi(R) = 2^{-2\alpha k} \varphi(R) \le \Big( \frac{2r}{R} \Big)^{2\alpha} \varphi(R) . $$
Demek ki $C = 2^{2\alpha} = \frac1\vartheta$'dır. $\frac{a_1}{a_0}$ büyükse $\alpha$ üssü küçüktür.
:::

::: solution exr:edq-curvature-neumann
@lem:edq-curvature lemmasının ispatında yalnızca sınır terimi değişir. $\tau$ birim teğet vektör olsun. O zaman $\partial_\tau \nu = H \tau$'dur: $R$ yarıçaplı bir disk için iki taraf da $\frac1R \tau$'dur. Şimdi $\partial U$ üzerinde $\nabla v = (\partial_\tau v) \, \tau$'dur, dolayısıyla
$$ X \cdot \nu = \Delta v \, \partial_\nu v - (D^2 v) \nabla v \cdot \nu = -\partial_\tau v \, (D^2 v) \tau \cdot \nu . $$
$\nabla v \cdot \nu = 0$'ın sınır boyunca türevini alın: $(D^2 v) \tau \cdot \nu + \nabla v \cdot H \tau = 0$. Demek ki $(D^2 v) \tau \cdot \nu = -H \, \partial_\tau v$ ve $X \cdot \nu = H (\partial_\tau v)^2$'dir.

Pürüzsüz dışbükey bir bölgede, Neumann probleminin $\bar U$ üzerinde $C^3$ sınıfından olan çözümleri için $\lVert D^2 v \rVert \le \lVert \Delta v \rVert$ çıkar. @thm:edq-convex teoremindeki gibi, bütün dışbükey bölgeler için $H^2$ beklenebilir ve bu doğrudur.
:::

::: solution exr:edq-mixed
$g'' = -\beta^2 g$ ise $r^\beta g(\theta)$ fonksiyonu harmoniktir. $g(0) = 0$ ile $g = \sin \beta\theta$ elde ederiz ve $g'(\omega) = 0$, $\cos \beta\omega = 0$ verir. En küçük $\beta$, $\frac{\pi}{2\omega}$'dır. @prop:edq-corner önermesindeki gibi, ancak ve ancak $\beta \ge 1$, yani $\omega \le \frac\pi2$ ise $r^\beta \sin \beta\theta \in H^2$'dir.

Düz bir kenarda $\omega = \pi$ ve $\beta = \frac12$'dir. Sınırın hiç köşesi olmadığı hâlde gradyan, bir çatlağın ucundaki gibi, $r^{-1/2}$ gibi büyür. Koşulun değişmesi bir yarık kadar kötüdür.
:::

::: solution exr:edq-drift
@thm:edq-interior gereğince $\rho < R$ için $u \in H^2(B_\rho)$'dur ve hemen her yerde $\Delta u = b \cdot \nabla u$'dur. $\zeta \in C_c^\infty(B_R)$, $B_{R/2}$ üzerinde $\zeta = 1$, $|\nabla \zeta| \le \frac CR$ ve $|\Delta \zeta| \le \frac{C}{R^2}$ ile verilsin. $m$, $u$'nun $B_R$ üzerindeki ortalaması ve $w = \zeta (u - m)$ olsun. Bu fonksiyonun desteği $B_R$ içinde kompakttır, dolayısıyla $w \in H_0^2(B_R)$'dir ve
$$ \Delta w = \zeta \, b \cdot \nabla u + 2 \nabla \zeta \cdot \nabla u + (u - m) \, \Delta \zeta . $$
@cor:esm-sobolev-poincare gereğince $\lVert u - m \rVert \le C R \lVert \nabla u \rVert$'dur. Demek ki @lem:ewk-hessian şunu verir:
$$ \lVert D^2 u \rVert_{L^2(B_{R/2})} \le \lVert D^2 w \rVert = \lVert \Delta w \rVert \le \Big( M + \frac CR \Big) \lVert \nabla u \rVert_{L^2(B_R)} . $$

*Örnek.* $n = 1$ ve $b = \operatorname{sign} x$ için denklem $u'' = b u'$'dür ve $u' = e^{|x|}$ bir çözümdür. O zaman $u'' = \operatorname{sign}(x) \, e^{|x|}$, $0$'da sıçrar, dolayısıyla $u \notin H^3$'tür.
:::

::: solution exr:edq-plate
Zayıf denklem, test fonksiyonları için $\int_U w \, \Delta \varphi \, dx = \int_U f \varphi \, dx$ olduğunu söyler, dolayısıyla distribüsyonlar anlamında $\Delta w = f$'dir. $V \Subset W \Subset U$ olsun ve $w_\varepsilon = w * \rho_\varepsilon$ olsun. Küçük $\varepsilon$ için bu, $\Delta w_\varepsilon = f * \rho_\varepsilon$ ile $\bar W$ üzerinde pürüzsüzdür. $V \Subset W$ üzerinde @eq:edq-interior gereğince
$$ \lVert w_\varepsilon \rVert_{H^2(V)} \le C \big( \lVert f * \rho_\varepsilon \rVert_{L^2(W)} + \lVert w_\varepsilon \rVert_{L^2(W)} \big) \le C ( \lVert f \rVert + \lVert w \rVert ) . $$
Bir alt dizi $H^2(V)$'de zayıf yakınsar ve limiti $w$'dir. Demek ki her $V \Subset U$ için $w \in H^2(V)$'dir. Şimdi $u$, $-\Delta u = -w$'nin bir zayıf çözümüdür ve $k = 2$ ile @thm:edq-interior-smooth, $u \in H^4(V)$ verir.
:::

::: solution exr:edq-nirenberg
*Madde 1.* Çarpım kuralı gereğince $a(\zeta u, v) - a(u, \zeta v)$ iki tür terimin bir toplamıdır. Birinci tür, $|\delta| \le m - 1$ ve $\zeta$'nın bir $\eta$ türevi ile $\int a_{\alpha\gamma} \, \partial^\alpha u \, \eta \, \partial^\delta v \, dx$'tir. En çok $C \lVert u \rVert_{H^m} \lVert v \rVert_{H^{m-1}}$'dir. İkinci tür, $|\beta| \le m - 1$ ve $|\gamma| = m$ ile $\int a_{\alpha\gamma} \, \eta \, \partial^\beta u \, \partial^\gamma v \, dx$'tir. $a_{\alpha\gamma}$ Lipschitz olduğundan $a_{\alpha\gamma} \, \eta \, \partial^\beta u$ fonksiyonu $H_0^1(W)$'dedir. Demek ki bir türevi $v$'den ona taşıyabiliriz ve sınır aynıdır. Son olarak $a(u, \zeta v) = \int f \zeta v \, dx$ en çok $C \lVert f \rVert \, \lVert v \rVert_{H^{m-1}}$'dir.

*Madde 2.* $z = D_k^h w$ ve $v = D_k^{-h} z$ olsun. Küçük $h$ için ikisinin de desteği $W$ içinde kompakttır. @eq:edq-parts ve @lem:edq-rules lemmasının 1. kuralı gereğince
$$ -a(w, v) = \sum_{\alpha, \gamma} \int a_{\alpha\gamma}^h \, \partial^\alpha z \, \partial^\gamma z \, dx + \sum_{\alpha, \gamma} \int (D_k^h a_{\alpha\gamma}) \, \partial^\alpha w \, \partial^\gamma z \, dx . $$
Değişkenin bir kaydırılması birinci toplamı, kaydırılmış $z^{-h}(x) = z(x - h e_k)$ fonksiyonuyla $a(z^{-h}, z^{-h})$'ye dönüştürür. Gårding eşitsizliği gereğince bu en az $c_0 \lVert z \rVert_{H^m}^2 - C_0 \lVert z \rVert^2$'dir. İkinci toplam en çok $C \lVert w \rVert_{H^m} \lVert z \rVert_{H^m}$'dir. @eq:edq-easy gereğince $\lVert v \rVert_{H^{m-1}} \le \lVert z \rVert_{H^m}$ ve $\lVert z \rVert \le \lVert \partial_k w \rVert \le C K$'dir. 1. madde ile
$$ c_0 \lVert z \rVert_{H^m}^2 \le C K \lVert z \rVert_{H^m} + C K^2 , $$
ve dolayısıyla $\lVert z \rVert_{H^m} \le C K$'dir.

*Madde 3.* $V$ üzerinde $\zeta = 1$ alın. $|\alpha| = m$ olan $\partial^\alpha w$'ye uygulanan @prop:edq-quotients gereğince bütün $\partial_k \partial^\alpha u$'lar $L^2(V)$'dedir.
:::

::: solution exr:edq-polygon
*Madde 1.* $u$ ve $f$'yi $r \ge 1$'e $0$ ile genişletin. O zaman $r > \frac12$ için $u = 0$ olduğundan $-\Delta u = f$ bütün sonsuz dilimde sağlanır. $\sin \beta_j \theta$ fonksiyonları $(0, \omega)$ üzerinde ortogonaldir. $(r \partial_r)^2 u_j - \beta_j^2 u_j = -r^2 f_j$'yi elde etmek için denklemi $\varphi(r) \sin \beta_j \theta$ ile test edin. $t$ değişkeninde $r \partial_r = \partial_t$ ve $\partial_t (e^t y_j) = e^t (\partial_t + 1) y_j$'dir. $r$ ile bölün. Ayrıca $\int |f|^2 \, dx = \frac\omega2 \sum_j \int f_j^2 \, r \, dr = \frac\omega2 \sum_j \int g_j^2 \, dt$'dir.

*Madde 2.* $\tau$, $\partial_t$'nin $i\tau$'ya dönüştüğü Fourier dönüşümünün değişkeni olsun. Bize $\hat{\tilde y}_j = m_j \hat g_j$ gerekir; burada
$$ m_j(\tau) = \frac{-1}{(1 + i\tau)^2 - \beta_j^2} , \qquad |m_j|^{-1} = |\beta_j - 1 - i\tau| \; |\beta_j + 1 + i\tau| . $$
Çarpım en az $|\beta_j - 1| (\beta_j + 1)$, en az $|\tau| (\beta_j + 1)$ ve en az $\tau^2$'dir. Burada $\beta_1 = \alpha < 1$'dir ve $\omega < 2\pi$ olduğundan $j \ge 2$ için $\beta_j \ge 2\alpha > 1$'dir. Demek ki $\frac{\beta_j}{|\beta_j - 1|}$, yalnızca $\alpha$'ya bağlı bir sabitle sınırlıdır. Buradan $\beta_j^2 |m_j|$, $\beta_j |\tau| |m_j|$ ve $\tau^2 |m_j|$, $j$ ve $\tau$'ya göre düzgün sınırlıdır. Plancherel teoremi gereğince üç fonksiyonun normları en çok $C \lVert g_j \rVert$'dir.

*Madde 3.* $d = y_j - \tilde y_j$ farkı, denklemi $0$ sağ tarafıyla çözer, dolayısıyla $d = a e^{(\beta_j - 1)t} + b e^{-(\beta_j + 1)t}$'dir. $\nabla u \in L^2$ olduğundan $\int \beta_j^2 u_j^2 \, dt = \int \beta_j^2 \frac{u_j^2}{r^2} \, r \, dr$ integrali sonludur. Demek ki $e^t y_j$, $L^2(-\infty, 0)$'dadır, $e^t \tilde y_j$ de öyledir. O zaman $a e^{\beta_j t} + b e^{-\beta_j t}$ bu uzaydadır ve $b = 0$'dır. $t > 0$ için $y_j = 0$'dır, dolayısıyla $d = -\tilde y_j \in L^2(0, \infty)$'dur. $\beta_j > 1$ ise bu, $a = 0$ verir. $j = 1$ için $\alpha - 1$ üssü negatiftir ve $a$ herhangi bir sayı olabilir. Demek ki $u_1 = r \tilde y_1 + a r^\alpha$'dır ve $c = a$ koyarız.

Şimdi $S_\omega$'da $u - cs = \sum_j r \tilde y_j \sin \beta_j \theta$'dır. Bunun $\partial_{rr}$, $\frac1r \partial_r$, $\frac{1}{r^2} \partial_{\theta\theta}$, $\frac1r \partial_{r\theta}$ ve $\frac{1}{r^2} \partial_\theta$ türevleri olan fonksiyonlar, katsayıları $\frac1r$ çarpı $\tilde y_j''$, $\beta_j \tilde y_j'$, $\beta_j^2 \tilde y_j$ ve alt mertebeli terimlerin bileşimleri olan serilerdir. 2. madde gereğince normlarının karelerinin toplamı en çok $C \sum_j \lVert g_j \rVert^2 \le C \lVert f \rVert^2$'dir. $x_1$ ve $x_2$'ye göre ikinci türevler, bu beş fonksiyonun sınırlı katsayılı bileşimleridir. Demek ki $u - cs \in H^2(S_\omega)$'dır.
:::

::: solution exr:edq-grading
*Madde 1.* Enerji normundaki mertebe $\alpha$'dır. Son iki satır $\log_2 \frac{0.0502}{0.0318} = 0.66$ verir ve $0.65$, $0.65$, $0.66$ dizisi yavaşça $\frac23$'e yükselir.

*Madde 2.* Köşedeki üçgenlerin büyüklüğü $h^g$'dir, dolayısıyla enerji hataları $h^{g\alpha}$ mertebesindedir. $g < \frac32$ için bu $h^{2g/3}$'tür. $r = h^g$'den başlayarak alınan @eq:edq-graded integrali aynı mertebeyi verir. $g = 1.25$ için $0.83$ bekleriz. $g = 1.5$ için, integral bir logaritma gibi büyüdüğünden, ek bir $\sqrt{|\log h|}$ çarpanıyla $1$ mertebesini bekleriz.

| $m$ | $g = 1.25$ | mertebe | $g = 1.5$ | mertebe |
| --- | --- | --- | --- | --- |
| $8$ | $0.0992$ | | $0.0854$ | |
| $16$ | $0.0579$ | $0.78$ | $0.0469$ | $0.87$ |
| $32$ | $0.0335$ | $0.79$ | $0.0254$ | $0.89$ |
| $64$ | $0.0193$ | $0.80$ | $0.0136$ | $0.90$ |

Mertebeler beklenen değerlere yavaşça yükselir.
:::

::: solution exr:edq-lean-parts
Farkı ayırın, birinci toplamı $1$ kaydırın ve toplamları yeniden birleştirin. Her adım, toplamların yalnızca sonlu sayıda terimi olmasını gerektirir ve bunu $v$'nin desteği verir.

```lean
import Mathlib

theorem sum_by_parts (u v : ℤ → ℝ) (hv : v.support.Finite) :
    ∑ᶠ x, u x * (v (x + 1) - v x) = ∑ᶠ x, v x * (u (x - 1) - u x) := by
  have h₁ : (Function.support fun x => u x * v x).Finite :=
    hv.subset fun x hx => right_ne_zero_of_mul hx
  have h₂ : (Function.support fun x => u (x - 1) * v x).Finite :=
    hv.subset fun x hx => right_ne_zero_of_mul hx
  have h₃ : (Function.support fun x => u x * v (x + 1)).Finite := by
    refine (hv.preimage (f := fun x : ℤ => x + 1) (by intro a _ b _ h; simpa using h)).subset ?_
    intro x hx
    exact right_ne_zero_of_mul hx
  have shift : ∑ᶠ x, u x * v (x + 1) = ∑ᶠ x, u (x - 1) * v x := by
    rw [← finsum_comp_equiv (Equiv.addRight (1 : ℤ)) (f := fun x => u (x - 1) * v x)]
    simp
  calc ∑ᶠ x, u x * (v (x + 1) - v x)
      = ∑ᶠ x, (u x * v (x + 1) - u x * v x) := by simp only [mul_sub]
    _ = ∑ᶠ x, u (x - 1) * v x - ∑ᶠ x, u x * v x := by
        rw [finsum_sub_distrib h₃ h₁, shift]
    _ = ∑ᶠ x, (u (x - 1) * v x - u x * v x) := (finsum_sub_distrib h₂ h₁).symm
    _ = ∑ᶠ x, v x * (u (x - 1) - u x) := by congr 1; ext x; ring
```
:::
