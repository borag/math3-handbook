---
title: Uygulamalar
source: content/N2-multivariable-calculus/09-lagrange/04-lag-applications.md
source_hash: "cb33ff1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda yöntemi dört klasik probleme uygularız. Her birinde zor olan çoğu zaman denklemler değil, birinci adım, yani uç değerin var olduğunun ispatıdır.

## Bir elipsoidin içindeki en büyük kutu

Yüzleri koordinat düzlemlerine paralel olan ve şu elipsoidin içinde kalan en büyük kutuyu bulun:
$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1 , \qquad a, b, c > 0 . $$
Simetriden dolayı kutunun merkezi orijindedir, $x, y, z > 0$ olan $(x, y, z)$ köşesi elipsoidin üzerindedir ve hacmi $V = 8xyz$ olur. Elipsoidin $x, y, z \ge 0$ olan $E_+$ parçası kompakttır, bu yüzden $V$ bu parçada bir en büyük değer alır. $E_+$ parçasının kenarında, yani bir koordinatın 0 olduğu yerde hacim 0'dır; bu yüzden en büyük değer $x, y, z > 0$ olan bir noktada alınır. Böyle bir nokta, $V$'nin bütün elipsoit üzerinde bir yerel maksimumudur ve $\nabla g = (2x/a^2, 2y/b^2, 2z/c^2) \ne \mathbf{0}$ olduğundan teorem orada uygulanabilir.

Denklemler şunlardır:
$$ 8yz = \frac{2\lambda x}{a^2} , \qquad 8xz = \frac{2\lambda y}{b^2} , \qquad 8xy = \frac{2\lambda z}{c^2} . $$
Bunları sırasıyla $x$, $y$ ve $z$ ile çarpın: her sol taraf $8xyz$ olur, dolayısıyla şu elde edilir:
$$ \frac{x^2}{a^2} = \frac{y^2}{b^2} = \frac{z^2}{c^2} . $$
Bu üç eşit sayının toplamı 1'dir, yani her biri $\tfrac13$'tür. Köşe $(a, b, c)/\sqrt3$ olur ve en büyük hacim şudur:
$$ V = \frac{8abc}{3\sqrt3} . $$
Elipsoidin hacmi $\tfrac43 \pi abc$'dir (Bölüm 11 bunu ispatlar), bu yüzden en büyük kutu, $a$, $b$ ve $c$ ne olursa olsun, elipsoidin $2/(\sqrt3 \, \pi) \approx 0.368$ oranındaki kısmını doldurur. @fig:lag-box içindeki resim, $V = 8/\sqrt3 \approx 4.619$ olan $a = 2$, $b = \tfrac32$, $c = 1$ durumunu gösteriyor.

::: figure fig:lag-box {fig=n2-box-in-ellipsoid width=0.55}
Yarı eksenleri $2$, $\tfrac32$ ve $1$ olan elipsoidin içindeki en büyük kutu. Kutunun $(2, \tfrac32, 1)/\sqrt3$ köşesi elipsoit üzerindedir ve hacmi $8/\sqrt3 \approx 4.619$'dur.
:::

## Bir noktanın bir eğriye uzaklığı

@fig:lag-distance içindeki resimde çizilen $y = x^2$ parabolünün $\mathbf{p} = (0, 2)$ noktasına en yakın noktalarını bulun. $g(x, y) = y - x^2 = 0$ kısıtı altında $f(x, y) = x^2 + (y - 2)^2$ uzaklık karesini minimize ederiz; bu fonksiyonun minimum noktaları uzaklığınkilerle aynıdır, türevleri ise daha basittir.

Parabol sınırlı değildir, bu yüzden birinci adım bir akıl yürütme ister. Orijin parabol üzerindedir ve $\mathbf{p}$'ye uzaklığı 2'dir. Parabolün $\mathbf{p}$'ye uzaklığı en çok 2 olan noktaları, boş olmayan, kapalı ve sınırlı bir $K$ kümesi oluşturur. Böylece $f$, $K$ üzerinde bir en küçük değer alır. $K$'nin dışında $f > 4$ olduğundan bu, bütün parabol üzerindeki en küçük değerdir.

$\nabla g = (-2x, 1)$ gradyanı hiçbir yerde sıfır değildir. Denklemler şunlardır:
$$ 2x = -2\lambda x , \qquad 2(y - 2) = \lambda , \qquad y = x^2 . $$
$x = 0$ ise $y = 0$ ve $\lambda = -4$ olur. $x \ne 0$ ise $\lambda = -1$ olur, dolayısıyla $y = \tfrac32$ ve $x = \pm \sqrt{3/2}$ bulunur. Değerler $f(0, 0) = 4$ ve $f(\pm\sqrt{3/2}, \tfrac32) = \tfrac32 + \tfrac14 = \tfrac74$'tür. Demek ki en yakın noktalar $(\pm \sqrt{3/2}, \tfrac32)$ noktalarıdır ve uzaklık $\sqrt7/2 \approx 1.323$'tür.

Orijin de denklemleri sağlar ama minimum değildir. Parabol boyunca $f(x, x^2) = x^4 - 3x^2 + 4$ olur ve bu fonksiyonun $x = 0$'da bir yerel maksimumu vardır. Lagrange denklemleri, $f$'nin eğri boyunca durağan olduğu bütün noktaları bulur; bunları ancak değerlerin karşılaştırılması ayırt eder.

::: figure fig:lag-distance {fig=n2-distance-to-curve width=0.5}
$y = x^2$ parabolü ve $\mathbf{p} = (0, 2)$ noktası. $\mathbf{p}$ merkezli, yarıçapı $\sqrt7/2$ olan çember parabole en yakın iki noktada değer ve $\mathbf{p}$'den bu noktalara giden doğru parçaları parabole diktir. Orijin de denklemleri sağlar, ama onun yakınında parabol yarıçapı 2 olan kesikli çemberin içinden geçer: orijin uzaklığın bir yerel maksimum noktasıdır.
:::

Resim geometriyi gösteriyor. En yakın bir $\mathbf{q}$ noktasında $\nabla f = \lambda \nabla g$ denklemi, $\mathbf{q} - \mathbf{p}$ vektörünün eğriye normal olduğunu söyler. Bu, her pürüzsüz eğri ve eğri üzerinde olmayan her $\mathbf{p}$ noktası için doğrudur. Bir noktadan bir yola giden en kısa yolun yolla dik açı yapacak biçimde birleşmesinin nedeni budur.

## Ortalamalar eşitsizliği

Pozitif $x_1, \dots, x_n$ sayılarının aritmetik ortalaması $(x_1 + \dots + x_n)/n$, geometrik ortalaması $(x_1 x_2 \cdots x_n)^{1/n}$'dir.

::: proposition prop:lag-am-gm (Ortalamalar eşitsizliği)
Bütün pozitif $x_1, \dots, x_n$ sayıları için şu eşitsizlik geçerlidir:
$$ (x_1 x_2 \cdots x_n)^{1/n} \le \frac{x_1 + \dots + x_n}{n} , $$
ve eşitlik yalnızca $x_1 = x_2 = \dots = x_n$ olduğunda sağlanır.
:::

::: proof
$s > 0$ sabitleyin ve $P(\mathbf{x}) = x_1 x_2 \cdots x_n$ fonksiyonunu, bütün $x_i \ge 0$ ve $x_1 + \dots + x_n = s$ olan noktaların $T$ kümesinde ele alın. $T$ kümesi kapalı ve sınırlıdır, bu yüzden $P$, $T$ üzerinde bir en büyük değer alır. $P(s/n, \dots, s/n) > 0$ olduğundan bu değer pozitiftir; bu yüzden değer, bütün $a_i > 0$ olan bir $\mathbf{a}$ noktasında alınır, çünkü aksi hâlde $P$ orada 0 olurdu. O zaman $\mathbf{a}$, $P$'nin $U = (0, \infty)^n$ açık kümesindeki $x_1 + \dots + x_n = s$ kümesi üzerinde bir yerel maksimumudur.

$g(\mathbf{x}) = x_1 + \dots + x_n$ kısıtının gradyanı $\nabla g = (1, \dots, 1) \ne \mathbf{0}$'dır. $U$ üzerinde $\partial_i P(\mathbf{x}) = P(\mathbf{x})/x_i$ olduğundan Lagrange teoremi her $i$ için $P(\mathbf{a})/a_i = \lambda$ verir. Böylece bütün $a_i$ değerleri $P(\mathbf{a})/\lambda$'ya, dolayısıyla $s/n$'ye eşittir ve $\mathbf{a}$, $T$ içinde $P$'nin en büyük olduğu tek noktadır. Bu, $T$ üzerinde $x_1 \cdots x_n \le (s/n)^n$ verir ve eşitlik yalnızca $\mathbf{a}$ noktasında olur. $s = x_1 + \dots + x_n$ alın ve iki tarafın $n$. dereceden kökünü alın.
:::

::: lean prop:lag-am-gm
:::

İspat, birçok eşitsizliğin örüntüsünü gösterir: $F \le G$ ispatlamak için $G$'yi sabitleyin ve çarpanlar yöntemiyle $F$'nin en büyük değerinin en çok $G$ olduğunu gösterin. @exr:lag-weighted-am-gm, ağırlıklı bir biçimi bu yolla ispatlar.

## Uç değerler olarak özdeğerler

$A$ gerçek simetrik bir $n \times n$ matris olsun ve $Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x} = \sum_{j,k} a_{jk} x_j x_k$ onun kuadratik formu olsun (@def:quadratic-form). Doğrusal cebir, $A$'nın özdeğerlerinin gerçek olduğunu ve $A$'nın özvektörlerinden oluşan bir ortonormal taban bulunduğunu (@thm:spectral-real), ayrıca $Q(\mathbf{x})/\mathbf{x} \cdot \mathbf{x}$ Rayleigh bölümünün en küçük ve en büyük özdeğer arasında kaldığını (@thm:rayleigh) ispatlamıştı. Çarpanlar yöntemi, ikinci olguyu ve birincinin bir kısmını analizden verir.

::: proposition prop:rayleigh-quotient-extremum (Rayleigh bölümünün uç değerleri)
$A$ gerçek simetrik bir $n \times n$ matris olsun ve $Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$ olsun. $\lVert \mathbf{x} \rVert = 1$ birim küresi üzerinde $Q$ formu bir $\lambda_{\max}$ en büyük değerini ve bir $\lambda_{\min}$ en küçük değerini alır. Bunlardan birinin alındığı her nokta, $A$'nın $\lambda_{\max}$ ya da $\lambda_{\min}$ özdeğerine ait bir özvektörüdür. $A$'nın her gerçek özdeğeri $\lambda_{\min}$ ile $\lambda_{\max}$ arasındadır.
:::

::: proof
Birim küre kapalı ve sınırlıdır, $Q$ ise süreklidir; bu yüzden iki uç değer vardır. $g(\mathbf{x}) = \mathbf{x} \cdot \mathbf{x} = 1$ kısıtını alın; bunun için $\nabla g = 2\mathbf{x}$ olur ve bu vektör küre üzerinde sıfır değildir. $Q$'nun kısmi türevleri şunlardır:
$$ \partial_i Q(\mathbf{x}) = \sum_k a_{ik} x_k + \sum_j a_{ji} x_j = 2 (A\mathbf{x})_i , $$
çünkü $a_{ji} = a_{ij}$'dir; dolayısıyla $\nabla Q = 2A\mathbf{x}$ olur. $Q$'nun küre üzerinde uç değer aldığı bir $\mathbf{u}$ noktasında Lagrange teoremi $2A\mathbf{u} = 2\lambda \mathbf{u}$ verir. Yani $\mathbf{u}$ bir özvektördür ve özdeğeri $\lambda = \lambda \, \mathbf{u} \cdot \mathbf{u} = \mathbf{u} \cdot A\mathbf{u} = Q(\mathbf{u})$, yani uç değerdir. $\mu$, $\mathbf{w}$ birim özvektörüne ait gerçek bir özdeğerse, $\mu = Q(\mathbf{w})$ değeri $\lambda_{\min}$ ile $\lambda_{\max}$ arasındadır.
:::

::: lean prop:rayleigh-quotient-extremum
:::

Demek ki gerçek simetrik bir matrisin gerçek bir özdeğeri ve gerçek bir özvektörü vardır ve bunu görmek için karmaşık sayılara ihtiyaç duymadık. En büyük özdeğerin özvektörü, formun en büyük olduğu yöndür. @fig:lag-rayleigh içindeki resim bunu şu matris için gösteriyor:
$$ A = \begin{pmatrix} 5 & 2 \\ 2 & 2 \end{pmatrix} , \qquad Q(\cos t, \sin t) = \tfrac72 + \tfrac32 \cos 2t + 2 \sin 2t . $$
Son ifadenin genliği $\sqrt{9/4 + 4} = \tfrac52$'dir, dolayısıyla $Q$ çember üzerinde $\tfrac72 - \tfrac52 = 1$ ile $\tfrac72 + \tfrac52 = 6$ arasında değişir ve 1 ile 6, $A$'nın özdeğerleridir. @exr:lag-second-eigenvalue, kısıt ekleyerek diğer özdeğerleri bulur.

::: figure fig:lag-rayleigh {fig=n2-rayleigh-sphere width=0.85}
(a) Birim çember ve $Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$ için $Q = 6$ ve $Q = 1$ düzey eğrileri. Bunlar çembere $\pm \mathbf{v}_1 = \pm(2, 1)/\sqrt5$ ve $\pm \mathbf{v}_2 = \pm(1, -2)/\sqrt5$ özvektörlerinde değer. (b) $Q$'nun çember boyunca aldığı değerler, 1 ve 6 özdeğerleri arasında.
:::

::: check chk:lag-applications
1. $x + y + z = 6$ koşulunu sağlayan $x, y, z \ge 0$ için $xyz$'nin en büyük değerini bulun.
2. Birim çember üzerinde $2x^2 + 2xy + 2y^2$'nin en büyük ve en küçük değerini ve bu değerlerin alındığı noktaları bulun.
:::
