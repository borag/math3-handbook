---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/03-regular-surfaces/exercises.md
source_hash: "c1fa7e05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rsf-ellipsoid {level=1}
$a, b, c > 0$ olsun ve $E$, $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ elipsoidi olsun.

1. $\mathbf{x}(u, v) = (a\cos v\cos u, \ b\cos v\sin u, \ c\sin v)$ dönüşümünü @eq:rsf-spherical içindeki $U$ kümesinde alın. $\mathbf{x}_u \times \mathbf{x}_v = \cos v\,(bc\cos v\cos u, \ ac\cos v\sin u, \ ab\sin v)$ olduğunu ve bunun $U$ üzerinde $\mathbf{0}$ olmadığını gösterin.
2. $L(x, y, z) = (ax, by, cz)$ olsun. $S^2$ yüzeyinin her $\mathbf{y}$ haritası için $L \circ \mathbf{y}$ dönüşümünün $E$ yüzeyinin bir haritası olduğunu gösterin. $E$ yüzeyini örten iki harita bulun.
:::

::: exercise exr:rsf-graph-tangent {level=1}
Maymun eyeri, $f(x, y) = x^3 - 3xy^2$ fonksiyonunun grafiğidir. $(1, 1, -2)$ noktasındaki teğet düzlemi ve iki birim normali, orijindeki teğet düzlemi bulun.
:::

::: exercise exr:rsf-level-normal {level=1}
$A > R > 0$ olsun ve $T$, @sec:rsf-gallery içindeki $\mathbf{x}(u, v) = \big( (A + R\cos v)\cos u, \ (A + R\cos v)\sin u, \ R\sin v \big)$ haritasıyla verilen simit olsun. Bu simit, $F = \big( \sqrt{x^2 + y^2} - A \big)^2 + z^2$ fonksiyonunun $F = R^2$ seviye kümesidir.

1. $\mathbf{x}(u, v)$ noktasında $\nabla F = 2R\,(\cos v\cos u, \ \cos v\sin u, \ \sin v)$ olduğunu gösterin.
2. $\mathbf{x}_u \times \mathbf{x}_v = R(A + R\cos v)\,\nabla F / \lVert \nabla F \rVert$ olduğunu gösterin. Yani haritanın normali ile @prop:rsf-level-orientable içindeki normal eşittir.
:::

::: exercise exr:rsf-cylinder {level=2}
$C$, $x^2 + y^2 = 1$ silindiri olsun. $(0, 2\pi) \times \mathbb{R}$ üzerinde $\mathbf{x}(u, v) = (\cos u, \sin u, v)$ ve $(-\pi, \pi) \times \mathbb{R}$ üzerinde $\mathbf{y}(\bar u, \bar v) = (\cos\bar u, \sin\bar u, \bar v)$ dönüşümlerini alın.

1. $\mathbf{x}$ ve $\mathbf{y}$ dönüşümlerinin harita olduğunu ve $C$ yüzeyini örttüklerini gösterin.
2. Parametre değişimini bulun. Tanım kümesi iki parçadan oluşur. Jacobi determinantının her iki parçada da $1$ olduğunu gösterin.
3. $\mathbf{x}$ haritasının normalini bulun ve onu @prop:rsf-level-orientable içindeki normalle karşılaştırın.
:::

::: exercise exr:rsf-cone-tangent {level=2}
$\mathbf{a}$ bir nokta ve $\mathbf{w}$, bir $I$ aralığında $\mathbf{w} \times \mathbf{w}' \ne \mathbf{0}$ koşulunu sağlayan pürüzsüz bir eğri olsun. $t \in I$ ve $v > 0$ için $\mathbf{x}(t, v) = \mathbf{a} + v\,\mathbf{w}(t)$ olsun.

1. $\mathbf{x}$ dönüşümünün regüler olduğunu ve $\mathbf{x}(t, v)$ noktasındaki teğet düzleminin $v$'ye bağlı olmadığını gösterin.
2. Afin teğet düzlem $\mathbf{p} + T_{\mathbf{p}}S$ düzleminin $\mathbf{a}$ tepe noktasını içerdiğini gösterin.
3. Her iki olguyu da $x^2 + y^2 = z^2$, $z > 0$ konisi üzerinde @cor:rsf-level-tangent ile kontrol edin.
:::

::: exercise exr:rsf-saddle-ruled {level=2}
$S$, $z = xy$ yüzeyi olsun.

1. $\mathbf{p} = (a, b, ab)$ olsun. $\mathbf{p} + s\mathbf{d}$ doğrusunun $S$ içinde kalmasını sağlayan bütün $\mathbf{d}$ doğrultularını bulun. İki doğrultu olduğunu, yani $S$ yüzeyinin çift regle olduğunu gösterin.
2. $S$ yüzeyini @eq:rsf-ruled biçiminde bir regle yüzey olarak iki farklı yolla yazın ve @eq:rsf-ruled-normal ifadesini kontrol edin.
:::

::: exercise exr:rsf-helix-tube {level=2}
$a > 0$, $b \in \mathbb{R}$ olsun ve $\boldsymbol{\beta}$, $(a\cos t, a\sin t, bt)$ helisi olsun. Eğriliğini ve burulmasını bulun. $\boldsymbol{\beta}$ etrafındaki tüpün @eq:rsf-tube dönüşümü, hangi $r$ yarıçapları için her noktada regülerdir? $b = 0$ için sonucu simitle karşılaştırın.
:::

::: exercise exr:rsf-torus-height {level=2}
$h(x, y, z) = x$ olsun ve bunu @exr:rsf-level-normal içindeki $T$ simidi üzerinde ele alın.

1. $h$ fonksiyonunu harita cinsinden yazın ve $dh_{\mathbf{p}} = 0$ olan noktaları bulun.
2. Bu noktaların normalin $\pm\mathbf{e}_1$ olduğu noktalar olduğunu gösterin ve orada $h$ fonksiyonunun değerlerini bulun. Bunlardan hangileri $h$ fonksiyonunun en büyük ve en küçük değeridir?
:::

::: exercise exr:rsf-stereo-diffeo {level=2}
$P$, $z = 0$ düzlemi, yani regüler bir yüzey olsun.

1. @eq:rsf-stereo içindeki $\pi_{\mathbf{n}}$ dönüşümünün $S^2 \setminus \{\mathbf{n}\}$ kümesinden $P$ düzlemi üzerine bir difeomorfizma olduğunu gösterin.
2. $\mathbf{s} = (0, 0, -1)$ olsun. $\mathbf{w} \in T_{\mathbf{s}}S^2$ için $d(\pi_{\mathbf{n}})_{\mathbf{s}}(\mathbf{w}) = \frac12\mathbf{w}$ olduğunu gösterin ve sonucu @eq:rsf-stereo-metric ile karşılaştırın.
:::

::: exercise exr:rsf-enneper {level=2 compute=true}
$\mathbf{x}$, @eq:rsf-enneper içindeki Enneper yaması olsun.

1. $\mathbf{x}_u \cdot \mathbf{x}_v = 0$ ve $\lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = 1 + u^2 + v^2$ olduğunu gösterin. Yani alan elemanı $(1 + u^2 + v^2)^2$ olur.
2. $u^2 = 3(1 + v^2)$ olduğunda $\mathbf{x}(u, v) = \mathbf{x}(-u, v)$ olduğunu gösterin. Yani $\mathbf{x}$ dönüşümü, yarıçapı $\sqrt3$'ten büyük bir daire üzerinde birebir değildir.
3. $s = 1.5, 1.6, 1.7, 1.75, 2$ için $[-s, s]^2$ kareleri üzerinde, $80 \times 80$ ızgara ve $\delta = 0.5$ ile `MinSeparation` kullanın. Değer nerede düşer ve neden orada?
:::

::: exercise exr:rsf-lean {level=2 lean=true}
@eq:rsf-stereo-inverse içindeki stereografik harita $S^2$ içine değer alır ve $(\cos t - w\sin t, \ \sin t + w\cos t, \ w)$ regle yüzeyi $x^2 + y^2 - z^2 = 1$ hiperboloidi üzerinde yer alır. Her iki olgunun ispatını tamamlayın. `field_simp` taktiği, $0$ olmayan paydaları temizler.

```lean
example (u v : ℝ) :
    (2 * u / (u ^ 2 + v ^ 2 + 1)) ^ 2 + (2 * v / (u ^ 2 + v ^ 2 + 1)) ^ 2
      + ((u ^ 2 + v ^ 2 - 1) / (u ^ 2 + v ^ 2 + 1)) ^ 2 = 1 ∧
    ∀ t w : ℝ, (Real.cos t - w * Real.sin t) ^ 2 + (Real.sin t + w * Real.cos t) ^ 2 - w ^ 2 = 1 := by
  sorry
```

$t$ sabitken elde edilen doğru, @prop:rsf-hyperboloid-ruled içindeki ana doğrulardan hangisidir?
:::

::: lean exr:rsf-lean
:::

::: exercise exr:rsf-two-orientations {level=3}
$S$, üzerinde bir $\mathbf{N}$ birim normal alanı bulunan, yol bağlantılı ve yönlendirilebilir bir yüzey olsun.

1. $S$ üzerindeki her birim normal alanın $\mathbf{N}$ ya da $-\mathbf{N}$ olduğunu gösterin. Yani $S$ yüzeyinin tam iki yönlendirmesi vardır.
2. Ekvatoru çıkarılmış küre üzerinde kaç birim normal alan vardır?
:::

::: exercise exr:rsf-abs-not-regular {level=3}
$S = \{ z = \lvert x \rvert \}$ kümesinin regüler bir yüzey olmadığını gösterin. @prop:rsf-local-graph kullanın ve orijinde üç koordinat düzlemini test edin.
:::

::: exercise exr:rsf-compact-normals {level=3}
$S$ kompakt bir regüler yüzey ve $\mathbf{w}$ bir birim vektör olsun. $\mathbf{p} \cdot \mathbf{w}$ değerinin en büyük olduğu $\mathbf{p}$ noktasında $T_{\mathbf{p}}S = \mathbf{w}^\perp$ olduğunu gösterin. Buradan her birim vektörün, $S$ yüzeyinin bir noktasındaki normali olduğu sonucunu çıkarın.
:::

::: exercise exr:rsf-mobius-surface {level=3}
$M$ ile $\mathbf{r}$, $\mathbf{x}$ ve $\mathbf{y}$ dönüşümleri @sec:rsf-orientation içindeki gibi olsun.

1. $\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \ge 2 + v\cos\frac{u}{2} \ge \frac32$ olduğunu gösterin.
2. $\mathbf{x}$ dönüşümünün birebir olduğunu, görüntüsünün $M$ içinde açık olduğunu ve tersinin sürekli olduğunu gösterin. $v$ için $x$, $y$, $z$ ve $u$ cinsinden bir formül bulun.
3. Buradan $M$ kümesinin regüler bir yüzey olduğu sonucunu çıkarın.
:::

::: exercise exr:rsf-gauss-tangent {level=4 source=gauss1827}
Gauss'un *Disquisitiones generales circa superficies curvas* [@gauss1827] makalesinin Madde 3 ve 4'ünü okuyun. Gauss bir yüzeyi üç yolla tanımlar. Her birini bu bölümdeki bir sonuçla eşleştirin ve normal için verdiği formülleri bizimkilerle karşılaştırın. Üçüncü yolu neden ilk ikisinin özel bir hâli olarak adlandırır? Madde 3'te hangi noktaları dışarıda bırakır ve @prop:rsf-cone bunlardan birini nasıl ele alır?
:::

::: exercise exr:rsf-gauss-orientation {level=4 source=gauss1827}
Aynı makalenin [@gauss1827] Madde 2'sinin (VII) kısmını, Madde 5'ini ve Madde 6'sının sonunu okuyun. Gauss, üç yolunun her birinde iki normal arasında nasıl seçim yapar? İkinci yol için kuralını bir determinantın işareti olarak yazın ve onu @eq:rsf-chart-normal ile karşılaştırın. Eğrilik ölçüsünün işareti neden yüzeyin belirli bir yüzünü gerektirir?
:::
