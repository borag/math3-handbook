---
title: Asli eğrilikler
source: content/G3-curves-and-surfaces/05-gauss-map/04-gmap-principal.md
source_hash: "3f8ad42a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal eğrilik $II_{\mathbf{p}}(\mathbf{T})$, $T_{\mathbf{p}}S$ düzleminin birim çemberi üzerinde hesaplanan bir kuadratik formdur. A1'deki spektral teorem böyle bir fonksiyonu tamamen betimler: fonksiyonun ortogonal doğrultularda bir en büyük ve bir en küçük değeri vardır, aradaki değerleri ise sabit bir kural belirler.

## Asli eğrilikler ve asli doğrultular

$T_{\mathbf{p}}S$ için bir ortonormal taban seçin. @thm:gmap-self-adjoint gereğince $W_{\mathbf{p}}$ operatörünün bu tabandaki matrisi bir [[symmetric-matrix|simetrik]] $2 \times 2$ matristir. [[spectral-decomposition|Spektral teorem]] (@thm:spectral-real), $T_{\mathbf{p}}S$ için $W_{\mathbf{p}}$ operatörünün [[eigenvector|özvektörlerinden]] oluşan $\mathbf{e}_1$, $\mathbf{e}_2$ ortonormal tabanını verir. Bu özvektörlerin [[eigenvalue|özdeğerleri]] gerçek sayılardır: $k_1 \ge k_2$.

::: definition def:gmap-principal-curvatures (Asli eğrilikler ve asli doğrultular)
$W_{\mathbf{p}}$ şekil operatörünün $k_1 \ge k_2$ özdeğerlerine $S$ yüzeyinin $\mathbf{p}$ noktasındaki **asli eğrilik** (principal curvature) denir. $W_{\mathbf{p}}$ operatörünün bir birim özvektörüne $S$ yüzeyinin $\mathbf{p}$ noktasındaki **asli doğrultu** (principal direction) denir.
:::

::: lean def:gmap-principal-curvatures
:::

Asli eğrilikler yönlendirmeyle birlikte işaret değiştirir ve bu durumda $k_1$ ile $k_2$ adlarını değiş tokuş eder. $k_1 > k_2$ ise işaret farkıyla iki asli doğrultu vardır: $\pm\mathbf{e}_1$ ve $\pm\mathbf{e}_2$. Bu doğrultular ortogonaldir. $k_1 = k_2$ ise $T_{\mathbf{p}}S$ uzayının her birim vektörü bir asli doğrultudur.

Dış normalli birim kürede @ex:gmap-forms gereğince $W = -\mathrm{id}$ olur, dolayısıyla $k_1 = k_2 = -1$ bulunur. Dış normalli $r$ yarıçaplı silindirde, ana doğruların doğrultusu olan $(0, 0, 1)$ doğrultusunun özdeğeri $0$, yatay doğrultunun özdeğeri $-1/r$ olur, yani $k_1 = 0$ ve $k_2 = -1/r$ olur. $z = xy$ eyeri için orijinde $W$ operatörünün $(1, 0, 0)$, $(0, 1, 0)$ tabanındaki matrisinin elemanları $0, 1, 1, 0$ olur. Böylece $(1, 1, 0)/\sqrt{2}$ doğrultusunda $k_1 = 1$, $(1, -1, 0)/\sqrt{2}$ doğrultusunda $k_2 = -1$ olur.

## Euler formülü

::: theorem thm:gmap-euler (Euler formülü)
$\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{p}$ noktasında $k_1$, $k_2$ asli eğriliklerine karşılık gelen ortonormal asli doğrultular olsun. $\mathbf{T} = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$ birim vektörünün normal eğriliği şudur:
$$ k_n(\theta) = II_{\mathbf{p}}(\mathbf{T}) = k_1 \cos^2\theta + k_2 \sin^2\theta . $$ {#eq:gmap-euler}
Özel olarak $k_1$, $\mathbf{p}$ noktasındaki en büyük normal eğrilik, $k_2$ ise en küçük normal eğriliktir.
:::

::: proof
$W\mathbf{T} = k_1\cos\theta\,\mathbf{e}_1 + k_2\sin\theta\,\mathbf{e}_2$ olduğundan $\langle W\mathbf{T}, \mathbf{T} \rangle = k_1\cos^2\theta + k_2\sin^2\theta$ bulunur. Bu ifade $k_2 + (k_1 - k_2)\cos^2\theta$ biçimindedir, $k_2$ ile $k_1$ arasında kalır ve her iki değeri de alır.
:::

::: lean thm:gmap-euler
:::

Son ifade, öz-eşlenik $W_{\mathbf{p}}$ dönüşümü için [[rayleigh-quotient|Rayleigh]] teoremidir de (@thm:rayleigh). $\cos^2\theta = (1 + \cos 2\theta)/2$ yazılırsa formül şu olur:
$$ k_n(\theta) = \frac{k_1 + k_2}{2} + \frac{k_1 - k_2}{2} \cos 2\theta . $$
Yani normal eğrilik, $(k_1 + k_2)/2$ ortalama değeri çevresinde, genliği $(k_1 - k_2)/2$ olan ve periyodu $\pi$ olan bir dalgadır. $\theta$ ve $\theta + \pi/2$ gibi iki ortogonal doğrultunun normal eğrilikleri toplamı $k_1 + k_2$ eder. Bütün doğrultular üzerinden $k_n$ değerinin ortalaması $(k_1 + k_2)/2$ olur. @fig:gmap-euler içindeki resim dalgayı iki nokta için çizer.

::: figure fig:gmap-euler {fig=g3-gmap-euler width=1.0}
$0 \le \theta \le \pi$ için $k_n(\theta)$ normal eğriliği. (a) $k_1 = 2$, $k_2 = 0.5$: bütün doğrultularda yüzey aynı yöne bükülür. (b) $k_1 = 1$, $k_2 = -2$: $\tan^2\theta_0 = -k_1/k_2$ olmak üzere $\theta_0$ ve $\pi - \theta_0$ doğrultularında normal eğrilik sıfırdır.
:::

Euler bu formülü 1767'de, Berlin Akademisi'nin 1760 yılı bildirilerinde yayımladı. Formülde normal kesitlerin eğrilikleri değil, eğrilik yarıçapları vardı. En büyük ve en küçük eğrilikli kesitlerin her zaman dik olduğunu ve üç kesitin bütün öbürlerini belirlediğini belirtti (@exr:gmap-euler1767).

## Göbek noktaları

::: definition def:gmap-umbilical (Göbek noktası)
$S$ yüzeyinin bir $\mathbf{p}$ noktası, $k_1 = k_2$ olduğunda bir **göbek noktası** (umbilical point) olur. O zaman $k = k_1 = k_2$ olmak üzere $W_{\mathbf{p}} = k\,\mathrm{id}$ olur ve $\mathbf{p}$ noktasındaki bütün normal kesitlerin eğriliği $\lvert k \rvert$ olur.
:::

::: lean def:gmap-umbilical
:::

Bir düzlemin bütün noktaları $k = 0$ ile göbek noktasıdır. $r$ yarıçaplı bir kürenin bütün noktaları $k = \pm 1/r$ ile göbek noktasıdır. Silindirin göbek noktası yoktur. Üç ekseni farklı bir elipsoidin tam dört göbek noktası vardır (@exr:gmap-ellipsoid-umbilics); bir sonraki kısımda @fig:gmap-lines-curvature içindeki resim onları gösterir. Göbek noktasından başka noktası olmayan bağlantılı yüzeyler yalnızca düzlemlerin ve kürelerin bağlantılı açık parçalarıdır.

::: theorem thm:gmap-umbilical (Göbek noktalarından oluşan yüzeyler)
Bağlantılı bir regüler $S$ yüzeyinin bütün noktaları göbek noktasıysa $S$ bir düzlemin ya da bir kürenin içinde kalır.
:::

İspat @exr:gmap-umbilical-proof ile verilir. Bir haritada $\mathbf{N}_u = -k\,\mathbf{x}_u$ ve $\mathbf{N}_v = -k\,\mathbf{x}_v$ olur ve karışık kısmi türevlerin eşitliği $k$ sayısının sabit olmasını gerektirir. $k = 0$ ise normal sabittir ve harita bir düzlemde yer alır. $k \ne 0$ ise $\mathbf{x} + \mathbf{N}/k$ noktası sabittir ve harita merkezi bu nokta olan bir küre üzerinde yer alır. Bağlantılılık, sonucu tek bir haritadan $S$ yüzeyinin tamamına taşır.

::: check chk:gmap-principal
1. $k_1 = 3$ ve $k_2 = 1$ olan bir noktada, $\mathbf{e}_1$ ile $60^\circ$ açı yapan doğrultuda normal eğriliği ve $k_n = 2$ olduğu doğrultuları bulun.
2. Hiçbir ikisi eşit ya da zıt olmayan üç doğrultudaki normal kesitlerin işaretli eğrilikleri aynı olan bir noktanın göbek noktası olduğunu gösterin.
:::
