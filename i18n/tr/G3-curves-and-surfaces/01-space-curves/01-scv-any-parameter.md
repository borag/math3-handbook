---
title: Herhangi bir parametrede eğrilik ve burulma
source: content/G3-curves-and-surfaces/01-space-curves/01-scv-any-parameter.md
source_hash: "f4cf8f68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2, yay uzunluğuyla verilen bir eğri için Frenet çatısını, eğriliği ve burulmayı tanımladı (@def:frenet-frame ve @def:torsion). Çoğu eğri yay uzunluğuyla verilmez. Helis bir istisnadır. Burulmuş kübik $(t, t^2, t^3)$ için bile yay uzunluğu, kapalı bir biçimi olmayan bir integraldir. Bu yüzden eğrinin geldiği parametrede çalışan formüllere ihtiyacımız var. N2 herhangi bir parametrede eğriliği buldu (@prop:curvature-plane-formula) ve burulmayı bir alıştırmaya bıraktı. Bu kısım iki formülü çatıyla birlikte ispatlar.

## Kurulum

Bu kitapta eğri, açık bir $I$ aralığında tanımlı bir $\boldsymbol{\gamma} : I \to \mathbb{R}^3$ dönüşümüdür. Daha fazlası söylenmedikçe $C^3$ sınıfındadır ve [[regular-curve|regüler]]dir: her $t$ için $\boldsymbol{\gamma}'(t) \ne \mathbf{0}$. Eğrinin hızını $v = \lVert \boldsymbol{\gamma}' \rVert$ ile yazarız. @thm:arc-length-parametrization gereğince $s(t) = \int_{t_0}^t v(u)\,du$ yay uzunluğunun türevi $v > 0$'dır, bu yüzden bir tersi vardır ve $\boldsymbol{\beta}(s) = \boldsymbol{\gamma}(t(s))$, görüntüsü aynı olan bir birim hızlı eğridir. $\boldsymbol{\gamma}$'nın $t$ noktasındaki çatısı, eğriliği ve burulması, $\boldsymbol{\beta}$'nın $s(t)$ noktasındaki çatısı, eğriliği ve burulmasıdır. $\boldsymbol{\gamma}$'nın ve $t$'nin fonksiyonlarının üzerindeki üs işaretleri $t$'ye göre türev anlamına gelir.

Zincir kuralı $d/dt = v\,d/ds$ eşitliğini verir. Bu yüzden @eq:cur-frenet içindeki Frenet denklemleri, $t$ cinsinden yazıldığında bir $v$ çarpanı taşır:
$$ \mathbf{T}' = v\kappa\mathbf{N} , \qquad \mathbf{N}' = -v\kappa\mathbf{T} + v\tau\mathbf{B} , \qquad \mathbf{B}' = -v\tau\mathbf{N} . $$ {#eq:scv-frenet-t}

## Formüller

::: theorem thm:scv-any-parameter (Herhangi bir parametrede çatı, eğrilik ve burulma) {lean="none: Lean defines the frame, the curvature and the torsion by these formulas, so it does not prove that they agree with the frame, the curvature and the torsion of the arc length parameter"}
$\boldsymbol{\gamma}$, hızı $v$ olan $C^3$ sınıfından regüler bir eğri olsun. Ancak ve ancak $\boldsymbol{\gamma}'(t) \times \boldsymbol{\gamma}''(t) \ne \mathbf{0}$ ise eğriliği $t$ noktasında pozitiftir. Böyle bir noktada şunlar geçerlidir:
$$ \mathbf{T} = \frac{\boldsymbol{\gamma}'}{v} , \qquad \mathbf{B} = \frac{\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert} , \qquad \mathbf{N} = \mathbf{B} \times \mathbf{T} , $$ {#eq:scv-frame-any}
$$ \kappa = \frac{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert}{v^3} , \qquad \tau = \frac{\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''')}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2} . $$ {#eq:scv-kappa-tau-any}
:::

::: proof
$\boldsymbol{\gamma}' = v\mathbf{T}$ olduğundan, çarpım kuralı ve @eq:scv-frenet-t şunu verir:
$$ \boldsymbol{\gamma}'' = v'\mathbf{T} + v\mathbf{T}' = v'\mathbf{T} + v^2\kappa\mathbf{N} . $$
Böylece $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = vv'\,\mathbf{T} \times \mathbf{T} + v^3\kappa\,\mathbf{T} \times \mathbf{N} = v^3\kappa\mathbf{B}$ olur, çünkü $\mathbf{T} \times \mathbf{T} = \mathbf{0}$. Bu vektör ancak ve ancak $\kappa = 0$ ise $\mathbf{0}$'dır. Aksi hâlde uzunluğu $v^3\kappa$, yönü $\mathbf{B}$'dir. Bu, $\kappa$'yı, $\mathbf{B}$'yi ve $\mathbf{N} = \mathbf{B} \times \mathbf{T}$'yi verir, çünkü $\mathbf{T}, \mathbf{N}, \mathbf{B}$ pozitif yönlü bir ortonormal tabandır. Bir kez daha türev alır ve yine @eq:scv-frenet-t eşitliğini kullanırız:
$$ \boldsymbol{\gamma}''' = (v'' - v^3\kappa^2)\mathbf{T} + \big(v v'\kappa + (v^2\kappa)'\big)\mathbf{N} + v^3\kappa\tau\,\mathbf{B} . $$
Sütunları $\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}'''$ olan determinant, $(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}'''$ karma çarpımıdır (@prop:triple-product). $\boldsymbol{\gamma}'''$'nün yalnızca $\mathbf{B}$ bileşeni katkı verir ve çarpım $v^3\kappa \cdot v^3\kappa\tau = v^6\kappa^2\tau$ olur. $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = v^6\kappa^2$ ile bölmek $\tau$'yu verir.
:::

İspat, formüllerin biçimini de açıklar. Hız vektörü $\mathbf{T}$ yönündedir. $\boldsymbol{\gamma}''$ ivmesinin teğetsel bir parçası vardır: $v'\mathbf{T}$. Bu parça yalnızca hızı değiştirir. Normal parçası $v^2\kappa\mathbf{N}$'dir. Bu, yarıçapı $1/\kappa$ olan bir virajı $v$ hızıyla alan bir arabanın merkezcil ivmesidir. $\boldsymbol{\gamma}'$ ve $\boldsymbol{\gamma}''$'nün düzlemi, eğrinin büküldüğü düzlemdir ve bu düzlemden yalnızca üçüncü türev çıkabilir.

## Örnekler

::: example ex:scv-twisted-cubic (Burulmuş kübik)
$\boldsymbol{\gamma}(t) = (t, t^2, t^3)$ için şunlar bulunur:
$$ \boldsymbol{\gamma}' = (1, 2t, 3t^2) , \qquad \boldsymbol{\gamma}'' = (0, 2, 6t) , \qquad \boldsymbol{\gamma}''' = (0, 0, 6) , \qquad \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6t^2, -6t, 2) . $$
Böylece $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = 4(9t^4 + 9t^2 + 1)$ ve $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = 12$ olur. @thm:scv-any-parameter gereğince şunlar elde edilir:
$$ \kappa(t) = \frac{2\sqrt{9t^4 + 9t^2 + 1}}{(1 + 4t^2 + 9t^4)^{3/2}} , \qquad \tau(t) = \frac{3}{9t^4 + 9t^2 + 1} . $$
$t = 0$ noktasında çatı standart tabandır, $\kappa = 2$ ve $\tau = 3$'tür. Burulma her yerde pozitiftir, $t = 0$'da en büyüktür ve $|t| \to \infty$ iken $0$'a yakınsar. Orada eğri neredeyse düzleşir. @fig:scv-twisted-cubic içindeki resim eğriyi koordinat düzlemlerindeki gölgeleriyle gösterir.
:::

::: figure fig:scv-twisted-cubic {fig=g3-scv-twisted-cubic width=0.6}
$|t| \le 1.1$ için burulmuş kübik $(t, t^2, t^3)$ ve üç gölgesi: zeminde $y = x^2$ parabolü, arka duvarda $z = x^3$ kübiği ve yan duvarda $z^2 = y^3$ sivri noktalı eğrisi. @sec:scv-canonical kısmında, $\kappa > 0$ ve $\tau \ne 0$ olan her eğrinin her noktanın yakınında bu üç gölgeyi verdiği gösterilir.
:::

::: example ex:scv-viviani (Viviani eğrisi)
@fig:scv-opening içindeki $\boldsymbol{\gamma}(t) = (1 + \cos t, \sin t, 2\sin(t/2))$, $0 \le t \le 4\pi$ eğrisi $x^2 + y^2 + z^2 = 4$ küresi üzerindedir, çünkü $(1 + \cos t)^2 + \sin^2 t = 2 + 2\cos t = 4 - 4\sin^2(t/2)$. Eğri aynı zamanda $(x - 1)^2 + y^2 = 1$ silindiri üzerindedir. Yani bir kürenin ve ona içeriden değen bir silindirin kesişimidir. Türevleri şunlardır:
$$ \begin{gathered} \boldsymbol{\gamma}' = (-\sin t, \cos t, \cos\tfrac{t}{2}) , \\ \boldsymbol{\gamma}'' = (-\cos t, -\sin t, -\tfrac12\sin\tfrac{t}{2}) , \\ \boldsymbol{\gamma}''' = (\sin t, -\cos t, -\tfrac14\cos\tfrac{t}{2}) . \end{gathered} $$
Bir hesap $v^2 = 1 + \cos^2(t/2) = (3 + \cos t)/2$, $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = (13 + 3\cos t)/8$ ve $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = \frac34\cos(t/2)$ verir. Böylece şunlar elde edilir:
$$ \kappa(t) = \frac{\sqrt{13 + 3\cos t}}{(3 + \cos t)^{3/2}} , \qquad \tau(t) = \frac{6\cos(t/2)}{13 + 3\cos t} . $$
$t = 0$ için $\kappa = 1/2$ ve $\tau = 3/8$'dir. Eğrilik hiçbir zaman $1/2$'den küçük olmaz. Bu, kürenin bir büyük çemberinin eğriliğidir. @sec:scv-special kısmında bunun yarıçapı 2 olan bir küre üzerindeki her eğri için geçerli olduğu gösterilir.
:::

@sec:scv-numeric kısmındaki program ilk olarak bu örneklerdeki sayıları kontrol eder. @alg:scv-frame algoritması, @thm:scv-any-parameter teoreminin adımlar olarak yazılmış hâlidir.

::: algorithm alg:scv-frame (Üç türevden Frenet çatısı)
Girdi: $\mathbf{d}_1 = \boldsymbol{\gamma}'(t)$, $\mathbf{d}_2 = \boldsymbol{\gamma}''(t)$, $\mathbf{d}_3 = \boldsymbol{\gamma}'''(t)$ türevleri ve bir $\varepsilon > 0$ toleransı.

1. $v = \lVert \mathbf{d}_1 \rVert$ ve $\mathbf{c} = \mathbf{d}_1 \times \mathbf{d}_2$ olsun. $v \le \varepsilon$ ya da $\lVert \mathbf{c} \rVert \le \varepsilon v^2$ ise durun: çatı $t$ noktasında tanımlı değildir.
2. $\mathbf{T} = \mathbf{d}_1/v$, $\mathbf{B} = \mathbf{c}/\lVert \mathbf{c} \rVert$ ve $\mathbf{N} = \mathbf{B} \times \mathbf{T}$ olsun.
3. $\kappa = \lVert \mathbf{c} \rVert/v^3$ ve $\tau = (\mathbf{c} \cdot \mathbf{d}_3)/\lVert \mathbf{c} \rVert^2$ olsun; $\mathbf{T}, \mathbf{N}, \mathbf{B}, \kappa, \tau$ değerlerini döndürün.
:::

::: lean alg:scv-frame
:::

```go file=examples/G3/frenet/frenet.go region=frame
// FrameOf returns the Frenet frame, the curvature and the torsion at a point where the curve has the derivatives
// d1, d2 and d3. The second result is false when d1 x d2 is 0 (to the tolerance eps), so that the frame is not
// defined there.
func FrameOf(d1, d2, d3 Vec, eps float64) (Frame, bool) {
    v := d1.Norm()
    c := d1.Cross(d2)
    cn := c.Norm()
    if v <= eps || cn <= eps*v*v {
        return Frame{}, false
    }
    t := d1.Scale(1 / v)
    b := c.Scale(1 / cn)
    n := b.Cross(t)
    kappa := cn / (v * v * v)
    tau := c.Dot(d3) / (cn * cn)
    return Frame{T: t, N: n, B: b, Kappa: kappa, Tau: tau}, true
}
```

Yalnızca eğrinin kendisi bir fonksiyon olarak verildiğinde, türevler merkezî farklardan elde edilebilir: $\boldsymbol{\gamma}'(t) \approx (\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t - h))/(2h)$ ve ikinci ile üçüncü türevler için benzer fark bölümleri. Her birinin hatası $h^2$ mertebesindedir. Paketin `Derivatives` fonksiyonu bunu yapar. $h = 10^{-3}$ ile burulmuş kübiğin ve Viviani eğrisinin $\kappa$ ve $\tau$ değerlerini beş ondalık basamağa kadar bulur.

## Burulma sıfır ve bir uyarı

$\boldsymbol{\gamma}'$, $\boldsymbol{\gamma}''$ ve $\boldsymbol{\gamma}'''$ bir düzlemde olduğunda $\tau$'nun payı $0$'dır. @prop:cur-torsion-zero-planar gereğince, her yerde $\kappa > 0$ ve $\tau = 0$ olan bir eğri bir düzlemdedir. @exr:scv-planar-det alıştırması aynı önermeyi determinantla ister. $\kappa > 0$ koşulu kaldırılamaz.

::: example ex:scv-flat-pieces (Burulma sıfır ama eğri düzlemsel değil)
$t > 0$ için $\boldsymbol{\gamma}(t) = (t, e^{-1/t^2}, 0)$, $\boldsymbol{\gamma}(0) = \mathbf{0}$ ve $t < 0$ için $\boldsymbol{\gamma}(t) = (t, 0, e^{-1/t^2})$ olsun. $t = 0$'da $0$ ile genişletilen $e^{-1/t^2}$ fonksiyonunun $0$ noktasında bütün türevleri $0$'dır. Bu yüzden $\boldsymbol{\gamma}$, $C^\infty$ sınıfındandır ve regülerdir, ayrıca $\boldsymbol{\gamma}'' (0) = \mathbf{0}$'dır. $t > 0$ için eğri $z = 0$ düzleminde, $t < 0$ için $y = 0$ düzlemindedir. Dolayısıyla burulması her $t \ne 0$ için $0$'dır, ama eğrinin tamamı hiçbir düzlemde değildir. Çatı $t = 0$'da sıçrar: $\mathbf{N}$ bir tarafta $(0, 1, 0)$, öbür tarafta $(0, 0, 1)$'dir.
:::

Bu yüzden bu bölümde çatıyla ilgili her teorem $\kappa > 0$ varsayar. $\kappa = 0$ olan bir nokta eğrinin büküm noktasıdır ve orada çatı sürekli olarak genişletilemeyebilir.

::: check chk:scv-any-parameter
1. $(2\cos t, 2\sin t, t)$ helisinin $\kappa$ ve $\tau$ değerlerini @thm:scv-any-parameter ile bulun ve @ex:cur-helix-frenet ile karşılaştırın.
2. Eğri iki kat hızla dolaşıldığında, $t \mapsto \boldsymbol{\gamma}(2t)$, $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$ neden yönünü korur ama uzunluğunu korumaz?
3. $(\cos t, \sin t, \cos 2t)$ eğrisi $x^2 + y^2 = 1$ silindiri üzerindedir. Burulmasını $t = \pi/4$ noktasında bulun.
:::
