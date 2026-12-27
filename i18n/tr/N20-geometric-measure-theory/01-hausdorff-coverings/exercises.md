---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/exercises.md
source_hash: "3f0d3b42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$C$, ortadaki üçte birlerin çıkarılmasıyla elde edilen Cantor kümesidir ve $C$ ile ilgili alıştırmalarda $s = \log 2 / \log 3$ alırız.

::: exercise exr:hcov-omega {level=1}
$\omega_n$ değerini $n = 1, \dots, 5$ için @eq:hcov-omega eşitliğinden hesaplayın; burada $\Gamma(\frac12) = \sqrt\pi$ ve $\Gamma(x + 1) = x \Gamma(x)$ alın. $\omega_{n+2} = \frac{2\pi}{n+2} \, \omega_n$ olduğunu gösterin.
:::

::: exercise exr:hcov-polygon {level=1}
$P \subset \mathbb{R}^2$, içiyle birlikte alınan, alanı $a > 0$ ve kenarlarının toplam uzunluğu $\ell$ olan kapalı bir çokgen olsun. $\mathcal{H}^s(\partial P)$ ve $\mathcal{H}^s(P)$ değerlerini $s = 1$ ve $s = 2$ için bulun.
:::

::: exercise exr:hcov-reuleaux-ratio {level=1}
1. Reuleaux üçgeninin alanı, aynı çaplı diskin alanının yüzde kaçıdır?
2. İki sınır eğrisinin uzunluklarını karşılaştırın.
:::

::: exercise exr:hcov-half-disc {level=1}
$H = \{ (x, y) : x^2 + y^2 \le 1, \ y \ge 0 \}$ olsun. $H$'nin $(1, 0)$ ve $(0, 1)$ yönlerindeki Steiner simetrizasyonlarını, alanları ve çaplarıyla birlikte bulun.
:::

::: exercise exr:hcov-besicovitch-line {level=2}
$A \subset \mathbb{R}$ sonlu olsun ve $A$'nın her noktası kapalı bir aralığın merkezi olsun.

1. Bu aralıklardan, $A$'yı hâlâ örtecek şekilde, olabildiğince az sayıda seçin. Hiçbir noktanın bunların üçünde birden bulunmadığını gösterin.
2. Ayrık aralıklardan oluşan iki ailenin yeterli olduğu sonucuna varın.
3. Bir ailenin yeterli olmadığı, iki noktalı bir örnek bulun.
:::

::: exercise exr:hcov-unbounded {level=2}
$A = \{ 1, 2, 3, \dots \}$ olsun ve $\mathcal{F}$, $[0, 2k]$ aralıklarının $k \in A$ için oluşturduğu aile olsun.

1. $\mathcal{F}$'nin ayrık aralıklarından oluşan sonlu sayıda ailenin $A$'yı hiçbir zaman örtmediğini gösterin.
2. $A$ sınırlıysa ama yarıçaplar sınırlı değilse @thm:hcov-besicovitch teoreminde ne olur?
:::

::: exercise exr:hcov-jung {level=2}
$A \subset \mathbb{R}^n$, dışbükey olan ya da olmayan, çapı $1$ olan bir küme olsun. $A$'nın, yarıçapı $\sqrt{n / (2n + 2)}$ olan kapalı bir yuvarın içinde bulunduğunu gösteriyoruz. $K$, $A$'nın kapanışı olsun.

1. $K$'yi içeren, en küçük $\varrho$ yarıçaplı bir kapalı yuvar olduğunu gösterin. Merkezini $0$'a kaydırın.
2. $0$'ın, $|x_i| = \varrho$ ve $m \le n + 1$ olmak üzere $x_i \in K$ noktalarının bir $\sum_{i=1}^m \lambda_i x_i$ dışbükey bileşimi olduğunu gösterin.
3. $\sum_i \lambda_i |x_i - x_k|^2$ toplamını hesaplayın ve sonuca varın.
4. Bu yarıçapın olabilecek en iyi yarıçap olduğunu gösterin.
:::

::: exercise exr:hcov-isodiametric-equality {level=2}
$K \subset \mathbb{R}^n$ kompakt ve dışbükey olsun; $\operatorname{diam} K = 2$ ve $|K| = \omega_n$ olsun. $K$'nin bir yuvar olduğunu gösteriyoruz.

1. Bir $e$ yönü için $K^s$'nin $0$ etrafındaki kapalı birim yuvar olduğunu varsayın. $x \in e^\perp$, $|x| \le 1$ için $c(x)$, $K_x$ kirişinin orta noktası olsun. $c(x) = c(-x)$ olduğunu gösterin.
2. $2 |c(x) - c(z)| \, (H(x) + H(z)) \le |x - z|^2 + (H(x) - H(z))^2$ olduğunu gösterin; burada $H(x) = \sqrt{1 - |x|^2}$'dir. Buradan $c$'nin sabit olduğu sonucuna varın.
3. @thm:hcov-isodiametric teoreminin ispatındaki $n$ simetrizasyonu geriye doğru izleyin.
:::

::: exercise exr:hcov-line-density {level=2}
$L \subset \mathbb{R}^2$ bir doğru ve $\mu = \mathcal{H}^1 \llcorner L$ olsun.

1. $\Theta^s(\mu, x)$ değerini her $x \in \mathbb{R}^2$ ve her $s \ge 0$ için bulun.
2. $x$'in $L$'ye uzaklığı $a > 0$ olsun. Hangi $r$ değerleri için $\mu(\overline{B}(x, r)) > \frac12 \cdot 2r$ olur?
:::

::: exercise exr:hcov-different-densities {level=2}
$\mu = \mathcal{H}^s \llcorner C$ olsun. $\Theta_*^s(\mu, x) < \Theta^{*s}(\mu, x)$ eşitsizliğinin her $x \in C$ için sağlandığını gösterin. Önce, kuruluştaki aralıkların uç noktalarını ele alın.
:::

::: exercise exr:hcov-spherical-segment {level=2}
1. Bir $E \subset \mathbb{R}^n$ doğru parçası için $\mathcal{S}^1(E) = \mathcal{H}^1(E)$ olduğunu doğrudan tanımlardan gösterin.
2. $V \subset \mathbb{R}^n$, boyutu $m \ge 1$ olan bir doğrusal alt uzay olsun. $\mathcal{S}^m(A) = \mathcal{H}^m(A)$ eşitliğinin her $A \subset V$ için sağlandığını gösterin.
:::

::: exercise exr:hcov-lost-mass {level=2}
1. $\Omega = (0, 1)$ üzerinde $\mu_j$'nin yoğunluğu $j \, 1_{(0, 1/j)}$ olsun. $\Omega$ içindeki zayıf yıldız limitini bulun. $\mathbb{R}$ içindeki limit nedir?
2. $\mu_j \to \mu$, bir $\Omega$ açık kümesi üzerinde, değerleri $[0, \infty)$ içinde olan, zayıf yıldız yakınsak Radon ölçüleri olsun. Her $\varepsilon > 0$ için öyle bir kompakt $K \subset \Omega$ bulunduğunu varsayın ki $\mu_j(\Omega \setminus K) \le \varepsilon$ eşitsizliği bütün $j$ için sağlansın. $\mu_j(\Omega) \to \mu(\Omega)$ olduğunu gösterin.
:::

::: exercise exr:hcov-greedy-random {level=2 compute=true}
1. @alg:hcov-greedy algoritmasını, merkezleri birim karede, yarıçapları $0$ ile $0.1$ arasında olan $m$ rastgele disk üzerinde $m = 100$, $1000$ ve $10\,000$ için çalıştırın. Kaç aileye ihtiyacınız olur?
2. Adım 1'de en küçük diskleri öne koyun ve yarıçapı $3^{-j}$ olan, $(3^{-j}, 0)$ etrafındaki diskleri $j = 1, \dots, m$ için alın. İki sıralamayı karşılaştırın.
:::

::: exercise exr:hcov-counting {level=2}
$\mathbb{R}$'nin Borel kümeleri üzerinde $\lambda$ Lebesgue ölçüsü, $\kappa$ da sayma ölçüsü olsun.

1. $\kappa(B) = 0$ olmasının $\lambda(B) = 0$ olmasını gerektirdiğini gösterin.
2. Bütün $B$ kümeleri için $\lambda(B) = \int_B f \, d\kappa$ olacak şekilde hiçbir $f \ge 0$ Borel fonksiyonunun bulunmadığını gösterin.
3. $\kappa$, @thm:radn-radon-nikodym teoreminin ve @thm:hcov-differentiation teoreminin hangi varsayımını bozar?
:::

::: exercise exr:hcov-cantor-densities {level=3}
$\mu = \mathcal{H}^s \llcorner C$ olsun; @ex:hcov-cantor-value gereğince $\mu(C) = \omega_s 2^{-s}$ olur.

1. $\Theta^{*s}(\mu, x) \ge 2^{-s} = 0.6458$ eşitsizliğinin her $x \in C$ için sağlandığını ve $x = 0$ noktasında eşitlik olduğunu gösterin.
2. $\Theta^{*s}(\mu, x) \le (\frac34)^s = 0.8340$ eşitsizliğinin her $x \in C$ için sağlandığını gösterin.
3. Madde 2'deki eşitliğin $\mu$-hemen her $x$ için sağlandığını gösterin.
4. @thm:hcov-density-comparison, $\mu(C)$ ile $\mathcal{H}^s(C)$ arasında hangi sınırları verir? Bu iki sayı burada eşittir. Sabitlerin her ikisi de $1$ midir?
:::

::: exercise exr:hcov-cubes {level=3}
$Q(x, r) = x + [-r, r]^n$ olsun; $\mu$ ve $\nu$ de bir $\Omega \subset \mathbb{R}^n$ açık kümesi üzerinde Radon ölçüleri olsun.

1. @thm:hcov-besicovitch teoreminin $Q(x, r)$ küpleri için, aynı $9^n$ sayısıyla geçerli olduğunu gösterin.
2. $\lim_{r \to 0} \nu(Q(x, r)) / \mu(Q(x, r)) = D_\mu \nu(x)$ eşitliğinin $\mu$-hemen her $x$ için sağlandığını gösterin.
:::

::: exercise exr:hcov-lean {level=3 lean=true}
Mathlib'de `μH[d]` ölçüsünde sabit yoktur ve `Fin 2 → ℝ` tipindeki uzaklık $\max_i |x_i - y_i|$'dir.

1. Bu tip üzerinde `μH[2]` ölçüsünün hacim olduğunu Lean'de ispatlayın. Neden hiçbir çarpan ortaya çıkmaz?
2. @eq:hcov-omega formülü için $\omega_2 2^{-2} = \frac\pi4$ olduğunu Lean'de ispatlayın.
:::

::: exercise exr:hcov-many-balls {level=4 source=furediloeb1994}
@thm:hcov-besicovitch teoreminin 1 numaralı maddesinin $\mathbb{R}^n$ içinde bir $N(n)$ sayısıyla geçerli olduğunu varsayın. $N(n) \ge (2/\sqrt3)^n$ olduğunu gösteriyoruz. $P$, birim küre üzerinde, birbirlerine uzaklıkları $1$'den büyük olan noktalardan oluşan ve olabildiğince çok noktası olan bir küme olsun.

1. $N(n) \ge \kappa$ olduğunu gösterin; burada $\kappa$, $P$ içindeki noktaların sayısıdır. Merkezleri $P$ içinde olan kapalı birim yuvarlara bakın.
2. Kürenin her noktasının, $0$'dan bakıldığında, en az bir $p \in P$ ile en çok $60$ derecelik bir açı altında görüldüğünü gösterin.
3. Birim yuvarın, $p$ etrafındaki $60$ derecelik koninin içinde kalan parçasının, yarıçapı $\frac{\sqrt3}2$ olan bir yuvarın içinde bulunduğunu gösterin ve sonuca varın.
:::

## Konuşalım

1. Bir ülkenin alanını küçük karolarla ölçüyorsunuz. Yalnızca karoların sayısı önemliyse hangi şekli, yalnızca çaplar önemliyse hangi şekli seçersiniz?
2. Besicovitch teoremi, merkezleri $A$ içinde olmayan yuvarlar için geçerli değildir. Bu bölümde, merkezlerini bilmediğimiz yuvarlara nerede ihtiyaç duyduk?
3. Bir ölçü dizisi, salınımını limitte yitirir. Bu salınımı hatırlamak için limite ek olarak ne saklayabilirsiniz?

Proje: kendi seçtiğiniz bir şekli, @fig:hcov-fill içindeki gibi tur tur, ayrık disklerle dolduran bir program yazın. Her turdan sonra alanın ne kadarlık bir kısmı kalır? Bunu $1 - \frac\pi4$ ile karşılaştırın ve karelerin yerine altıgenleri deneyin.
