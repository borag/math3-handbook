---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/exercises.md
source_hash: "f8f0e63f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pbt-polar-cycle {level=1}
$r' = r (r - 1)(r - 2)(3 - r)$, $\theta' = 1$ sisteminin periyodik yörüngelerini bulun ve her biri için çekici mi, itici mi, yoksa hiçbiri mi olduğunu söyleyin. $|\boldsymbol{\xi}| = \frac52$ olan bir $\boldsymbol{\xi}$ noktası için $\omega(\boldsymbol{\xi})$ nedir ve $\alpha(\boldsymbol{\xi})$ nedir?
:::

::: exercise exr:pbt-linear-omega {level=1}
Her $\boldsymbol{\xi}$ için ve her doğrusal sistem için, tanımlı oldukları yerde $\omega(\boldsymbol{\xi})$ ve $\alpha(\boldsymbol{\xi})$ kümelerini bulun.

1. $x' = -x$, $y' = -2y$.
2. $x' = y$, $y' = -x$.
3. $x' = x$, $y' = -y$.
4. $x' = -x - y$, $y' = x - y$.
:::

::: exercise exr:pbt-is-transversal {level=1}
1. Hangi $c > 0$ değerleri için $\{ (s, 1) : -c < s < c \}$ açık doğru parçası $x' = y$, $y' = -x - y$ sistemi için bir transversaldır?
2. $\{ (s, 0) : 0 < s < 1 \}$ kümesi, $x' = y$, $y' = -\sin x$ sarkacı için bir transversal midir? $\{ (s, 0) : \frac12 < s < 1 \}$ kümesi bir transversal midir?
3. @eq:pbt-van-der-pol için, pozitif $x$ ekseninin, kapanışı $\mathbf{0}$ noktasını içermeyen her doğru parçasının bir transversal olduğunu gösterin ve yörüngelerin onu hangi yönde kestiğini bulun.
:::

::: exercise exr:pbt-annulus {level=2}
$x' = x - y - x(x^2 + 2y^2)$, $y' = x + y - y(x^2 + 2y^2)$ sistemini ele alın.

1. $r' = r \big( 1 - r^2 (1 + \sin^2 \theta) \big)$ ve $\theta' = 1$ olduğunu gösterin.
2. Denge noktası içermeyen bir tuzak bölgesi olan bir $a \le r \le b$ dairesel halkası bulun ve sistemin bir periyodik yörüngesi olduğu sonucuna varın.
3. Her periyodik yörüngenin $1/\sqrt2 \le r \le 1$ dairesel halkasında yer aldığını gösterin.
:::

::: exercise exr:pbt-polar-map {level=2}
$r' = r (1 - r)$, $\theta' = 1$ sistemini ele alın. Bu, $r = \sqrt{x^2 + y^2}$ olmak üzere $x' = x (1 - r) - y$, $y' = y (1 - r) + x$ sistemidir.

1. Radyal denklemi çözün ve pozitif $x$ ekseni üzerindeki $P$ Poincaré dönüşümünü, $r_0$ parametresiyle kapalı biçimde yazın.
2. $P$ dönüşümünün artan olduğunu, tek sabit noktasının $1$ olduğunu ve $P'(1) = e^{-2\pi}$ olduğunu gösterin.
3. Alanın diverjansını hesaplayın ve $P'(1)$ değerini @thm:pbt-cycle-stability ile kontrol edin.
:::

::: exercise exr:pbt-multiplier {level=2}
$h$, $(0, \infty)$ üzerinde $C^1$ sınıfından olsun ve bir $\rho > 0$ için $h(\rho) = 0$ olmak üzere $r' = r h(r)$, $\theta' = 1$ sistemini ele alın.

1. Radyal denklemi $\rho$ noktasında doğrusallaştırın ve $r = \rho$ çemberinin Poincaré dönüşümünün $P'(\rho) = e^{2\pi \rho h'(\rho)}$ olduğunu gösterin.
2. Alanın diverjansının $2h(r) + r h'(r)$ olduğunu gösterin ve 1. maddeyi @eq:pbt-multiplier ile kontrol edin.
3. $r' = r(1 - r^2)(r^2 - 4)$, $\theta' = 1$ sisteminin iki çevriminin çarpanlarını bulun.
:::

::: exercise exr:pbt-connected {level=2}
$S$, $|x| < 1$ şeridi olsun, $\varepsilon > 0$ olsun, $H(x, y) = (1 - x^2)/(1 + y^2)$ olsun ve $J$, @eq:pbt-saddle-cycle içindeki gibi olmak üzere $\mathbf{x}' = J \nabla H - \varepsilon H \nabla H$ sistemini ele alın.

1. $x = 1$ ve $x = -1$ doğrularının değişmez olduğunu, her birinin tek bir yörünge olduğunu ve $S$ kümesinin değişmez olduğunu gösterin.
2. $\frac{d}{dt} H = -\varepsilon H \lVert \nabla H \rVert^2$ olduğunu ve $S$ içindeki tek denge noktasının $\mathbf{0}$ olduğunu gösterin.
3. $\boldsymbol{\xi} \in S$, $\boldsymbol{\xi} \ne \mathbf{0}$ olsun. $\omega(\boldsymbol{\xi})$ kümesinin $S$ içinde hiçbir nokta içermediğini gösterin.
4. Bir hesaplama, $\varepsilon = 0.1$ için $(0, 1)$ noktasından başlayan çözümün iki doğruya da yaklaşan ve giderek daha büyük $|y|$ değerlerine ulaşan döngüler çizdiğini gösterir. O hâlde $\omega(\boldsymbol{\xi})$ kümesinin neden bu iki doğrunun birleşimi olduğunu ve bunun @thm:pbt-limit-set ile neden çelişmediğini açıklayın.
:::

::: exercise exr:pbt-torus {level=2}
$a$ irrasyonel olsun ve $\{ t \}$, $t$ sayısının kesirli kısmını göstersin.

1. $k = 0, 1, 2, \dots$ için $\{ k a \}$ sayılarının birbirinden farklı olduğunu gösterin.
2. $N \ge 1$ verilsin. Güvercin yuvası ilkesiyle $\{ 0 \cdot a \}, \dots, \{ N a \}$ sayılarından ikisinin birbirine uzaklığının $1/N$'yi aşmadığını gösterin ve bir $m \ge 1$ için $\{ m a \}$ sayısının $(0, 1/N)$ ya da $(1 - 1/N, 1)$ aralığında olduğunu çıkarın.
3. $k \ge 0$ için $\{ k a \}$ dizisinin $[0, 1]$ içinde yoğun olduğu sonucuna varın ve @sec:pbt-next kısmındaki akışın simit üzerindeki her yörüngesinin $\omega$-limit kümesinin bütün simit olduğunu gösterin.
:::

::: exercise exr:pbt-glycolysis-corners {level=2}
@ex:pbt-glycolysis örneğinde alan, $K$ beşgeninin sınırına bazı noktalarda teğettir.

1. Bu noktaları bulun: $(0, 0)$, $(0, b/a)$ ve $(b, b/a)$ köşeleri ile düşey kenarın sıfır eğimli eğri üzerindeki üst ucu.
2. Bu noktaların her birinde, küçük $t \ge 0$ için çözümün $K$ içinde kaldığını gösterin, böylece @lem:pbt-boundary uygulanabilir. $(0, b/a)$ noktasında $x'$, $y'$, $y''$ ve $y'''$ değerlerini hesaplayın.
3. $a = 0.08$ ve $b = 0.6$ için düşey kenarın $x \approx 7.97$ noktasında olduğunu gösterin. Burada $x + y = b + b/a$ doğrusu $y = x/(a + x^2)$ sıfır eğimli eğrisini keser.
:::

::: exercise exr:pbt-compute {level=2 compute=true}
`poincare` Go paketiyle ya da kendi çözücünüzle $\mu = 0.1, 0.5, 1, 2, 5, 10$ için van der Pol çevrimini hesaplayın.

1. Çevrimin pozitif $x$ eksenini kestiği $(s^*, 0)$ noktasını ve $T(\mu)$ periyodunu bulun. Küçük $\mu$ için $T$ değerini $2\pi$ ile, büyük $\mu$ için $(3 - 2\ln 2)\mu$ ile karşılaştırın.
2. Çevrim üzerindeki en büyük $|x|$ değerini $2$ ile karşılaştırın.
3. $\log P'(s^*)$ değerini bir fark bölümüyle ve bir periyot boyunca $\mu (1 - x^2)$ integralini alarak @eq:pbt-multiplier ile hesaplayın.
:::

::: exercise exr:pbt-lean {level=2 lean=true}
Lean'de, $r(t) = 1$ sabit fonksiyonunun $r' = r(1 - r^2)$ denklemini çözdüğünü, alanın değeri için `norm_num` ve `hasDerivAt_const` kullanarak ispatlayın. Sonra, bir topolojik uzay üzerindeki $\varphi \colon \mathbb{R} \to \alpha \to \alpha$ akışının bir $\mathbf{p}$ sabit noktasının, Mathlib'in `omegaLimit atTop ϕ {p}` biçimindeki kendi $\omega$-limit kümesinde bulunduğunu ispatlayın.
:::

::: lean exr:pbt-lean
:::

::: exercise exr:pbt-semistable {level=3}
$r' = r (1 - r)^2$, $\theta' = 1$ sistemini ele alın.

1. Birim çember $\Gamma$ kümesinin bir periyodik yörünge olduğunu, içindeki çözümlerin ona yakınsadığını ve dışındakilerin her sınırlı kümeyi terk ettiğini gösterin.
2. Poincaré dönüşümü için $P'(1) = 1$ olduğunu hem @exr:pbt-multiplier ile hem de diverjansla gösterin.
3. $\Gamma$, @def:pbt-limit-cycle anlamında bir limit çevrim midir? Çekici midir?
:::

::: exercise exr:pbt-omega-intersection {level=3}
$\boldsymbol{\xi}$ noktasının çözümü her $t \ge 0$ için var olsun.

1. @eq:pbt-omega-intersection eşitliğini ispatlayın.
2. Çözüm üzerinde hiçbir sınır varsaymadan $\omega(\boldsymbol{\xi})$ kümesinin kapalı olduğunu çıkarın.
3. $s \ge 0$ için $\omega(\varphi_s(\boldsymbol{\xi})) = \omega(\boldsymbol{\xi})$ olduğunu gösterin.
4. $\boldsymbol{\xi}$ noktasının çözümü her $t \le 0$ için bir $K \subseteq W$ kompakt kümesinde yer alsın. $-\mathbf{f}$ alanını kullanarak @thm:pbt-limit-set teoreminin $\alpha(\boldsymbol{\xi})$ için benzerini söyleyin ve ispatlayın.
:::

::: exercise exr:pbt-encloses {level=3}
$\mathbf{f}$, $\mathbb{R}^2$ üzerinde $C^2$ sınıfından olsun ve $K = \{ a \le r \le b \}$ denge noktası içermeyen bir tuzak bölgesi olsun.

1. $K$ kümesinin bir $\Gamma$ periyodik yörüngesi içerdiğini gösterin.
2. $\Gamma$ yörüngesinin iç bölgesinin bir denge noktası içerdiğini ve $\Gamma$ yörüngesinin $r < a$ diskini çevrelediğini gösterin.
3. $K$ üzerinde $\operatorname{div} \mathbf{f} < 0$ ise $K$ kümesinin tek bir periyodik yörünge içerdiğini gösterin.
:::

::: exercise exr:pbt-saddle-square {level=3}
@eq:pbt-saddle-cycle sistemini $\varepsilon > 0$ için $Q = [0, \pi]^2$ karesi üzerinde ele alın.

1. $Q$ kümesinin bir tuzak bölgesi olduğunu gösterin.
2. $\mathbf{c} = (\pi/2, \pi/2)$ merkezinin itici bir odak olduğunu ve dört köşenin eyer olduğunu gösterin.
3. $Q$ kümesinin hiçbir periyodik yörünge içermediğini gösterin.
4. @thm:pbt-trapping teoreminin hangi varsayımı sağlanmıyor?
:::

::: exercise exr:pbt-lienard-apply {level=3}
1. $\mu > 0$ için $x'' + \mu (x^4 - 1) x' + x = 0$ denkleminin @prop:pbt-lienard önermesinin varsayımlarını sağladığını gösterin ve $a$ değerini bulun.
2. Rayleigh denklemi $x'' - (1 - x'^2) x' + x = 0$, Liénard biçiminde değildir. @exr:phpl-lienard kullanarak tek bir periyodik yörüngesi olduğunu ve bu yörüngenin $\mathbf{0}$ dışındaki bütün yörüngeleri çektiğini gösterin.
3. $g(x) = (x^2 - 1)(x^2 - 4)$ ve $h(x) = x$ için $G$ fonksiyonunu hesaplayın ve varsayımların sağlanmadığını gösterin. $G$ fonksiyonunun $(0, \infty)$ üzerindeki işaret değişimlerini sayın.
:::

::: exercise exr:pbt-bendixson-paper {level=4 source=bendixson1901}
Bendixson'un 1901 tarihli makalesi [@bendixson1901], $\frac{dy}{dx} = \frac{Y(x, y)}{X(x, y)}$ denkleminin integral eğrilerini inceler.

1. Yarı yörüngenin limitlerine ilişkin bölümü okuyun ve sonucunu @thm:pbt-poincare-bendixson teoremindeki gösterimle ifade edin. $X$ ve $Y$ için neyi, tekil noktalar için neyi varsayıyor?
2. Monoton kesişimler için kullandığı argümanı @thm:pbt-monotone ispatıyla karşılaştırın. Jordan eğri teoremi yerine neyi kullanıyor?
3. Kapalı eğrilerin bulunmadığına ilişkin ölçütünü bulun ve @thm:phpl-dulac ile karşılaştırın.
:::

::: exercise exr:pbt-vanderpol-paper {level=4 source=vanderpol1926}
Van der Pol'un gevşeme salınımlarına ilişkin 1926 tarihli makalesi [@vanderpol1926], adını taşıyan denklemi inceler.

1. Makaleyi okuyun ve denklemini @eq:pbt-van-der-pol biçiminde yazın. Devresinde $\mu$ sayısının fiziksel anlamı nedir?
2. İntegral eğrilerini izoklin yöntemiyle çizer. $\mu = 1$ için $\frac{dy}{dx} = \frac{-x + \mu (1 - x^2) y}{y}$ denkleminin izoklinlerini çizin ve çevrimin kabaca bir çizimini yapın.
3. Büyük $\mu$ için periyodu tahmin eder. Tahminini $(3 - 2\ln 2)\mu$ ile ve $\mu = 5$ için $11.61$, $\mu = 10$ için $19.08$ olarak hesaplanan periyotlarla karşılaştırın.
:::
