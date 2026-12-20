---
title: Çözümler
source: content/N2-multivariable-calculus/03-curves/solutions.md
source_hash: "f92cd9a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cur-parametrized
1. $\boldsymbol{\gamma}'(t) = e^t(\cos t - \sin t, \, \sin t + \cos t)$. Hızın karesi $e^{2t}\big((\cos t - \sin t)^2 + (\sin t + \cos t)^2\big) = 2e^{2t}$ olur, bu yüzden hız $\sqrt{2}\,e^t > 0$'dır ve eğri regülerdir.
2. $t = \pi/2$ için nokta $(0, 1, \pi/2)$, hız vektörü $(-1, 0, 1)$'dir. Teğet doğrusu $\{(0, 1, \pi/2) + u(-1, 0, 1) : u \in \mathbb{R}\}$ kümesidir.
:::

::: answer chk:cur-arc-length
1. @sec:cur-parametrized kısmındaki ilk soruya göre hız $\sqrt{2}\,e^t$'dir, bu yüzden uzunluk $\int_0^1 \sqrt{2}\,e^t \, dt = \sqrt{2}(e - 1) \approx 2.43$ olur.
2. $\mathbf{p} + t(\mathbf{q} - \mathbf{p})$ doğru parçası için bir çokgenin her kenarının uzunluğu $(t_i - t_{i-1})\lVert \mathbf{q} - \mathbf{p} \rVert$'dir ve toplam her $P$ için $\lVert \mathbf{q} - \mathbf{p} \rVert = L$ olur. $0 \le t \le \pi/2$ için $(\cos t, \sin t)$ çeyrek çemberinde $\{0, \pi/2\}$ bölüntüsü $\sqrt{2} < \pi/2$ verir.
:::

::: answer chk:cur-arc-parameter
1. Hız $\sqrt{9\sin^2 t + 9\cos^2 t + 16} = 5$'tir, bu yüzden $s = 5t$ ve $\boldsymbol{\beta}(s) = (3\cos(s/5), \, 3\sin(s/5), \, 4s/5)$ olur.
2. Burada $\boldsymbol{\gamma} = \mathbf{c} \circ \varphi$ olur; $\varphi(t) = t^2$ fonksiyonu $[0, \infty)$ aralığının $C^1$ sınıfından bire bir örten bir dönüşümüdür. Ama $\varphi'(0) = 0$ olduğundan $\boldsymbol{\gamma}$, $[0, \infty)$ üzerinde @def:reparametrization anlamında bir yeniden parametrizasyon değildir; $(0, \infty)$ üzerinde ise bir yeniden parametrizasyondur. $2t(-\sin t^2, \cos t^2)$ hız vektörü $t = 0$ için $\mathbf{0}$'dır, bu yüzden $\boldsymbol{\gamma}$ regüler değildir.
:::

::: answer chk:cur-curvature
1. $f = \ln$ için $f'(1) = 1$ ve $f''(1) = -1$ olur, bu yüzden $\kappa = 1/2^{3/2} = 1/(2\sqrt{2})$ ve $\rho = 2\sqrt{2}$ bulunur. Grafik sağa, yani aşağı doğru bükülür, bu yüzden $\mathbf{N} = (1, -1)/\sqrt{2}$ olur. Oskülatör çemberin merkezi $(1, 0) + 2\sqrt{2}\,(1, -1)/\sqrt{2} = (3, -2)$, yarıçapı $2\sqrt{2}$'dir.
2. $\boldsymbol{\gamma}' = (-\sin t, \cos t, 1)$, $\boldsymbol{\gamma}'' = (-\cos t, -\sin t, 0)$ ve $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (\sin t, -\cos t, 1)$ olur. Bunun normu $\sqrt{2}$'dir. Böylece $\kappa = \sqrt{2}/(\sqrt{2})^3 = 1/2$ bulunur. Bu, $r = c = 1$ için @ex:cur-helix-frenet örneğindeki sonuçla uyuşur.
:::

::: answer chk:cur-frenet
1. @ex:cur-helix-frenet örneğinde $r = c = 1$ ve $w = \sqrt{2}$ alınırsa $t = 0$ anında $\mathbf{T} = (0, 1, 1)/\sqrt{2}$, $\mathbf{N} = (-1, 0, 0)$, $\mathbf{B} = (0, -1, 1)/\sqrt{2}$ ve $\kappa = \tau = 1/2$ bulunur.
2. Frenet denklemlerine göre $\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$ olur, bu yüzden $\tau\mathbf{B} = \mathbf{0}$ ve $\tau = 0$'dır. @prop:cur-torsion-zero-planar gereğince eğri bir düzlemde yer alır.
:::

::: answer chk:cur-circle
1. Yay, yarıçapı 3 olan çemberin dörtte biridir, bu yüzden uzunluğu $3 \cdot \pi/2 = 3\pi/2 \approx 4.71$'dir.
2. $p_4 = 8\sin(\pi/4) = 4\sqrt{2} \approx 5.66$, bu da $2\pi \approx 6.28$'den küçüktür.
:::

## Alıştırmalar

::: solution exr:cur-lengths-practice
1. Hız $\sqrt{4\sin^2 t + 4\cos^2 t + 1} = \sqrt{5}$'tir, bu yüzden uzunluk $4\pi\sqrt{5} \approx 28.1$ olur.
2. Hız vektörü $(2t, 3t^2)$, hız ise $t \ge 0$ için $\sqrt{4t^2 + 9t^4} = t\sqrt{4 + 9t^2}$'dir. $u = 4 + 9t^2$ değişken değiştirmesiyle şunu buluruz:
$$ \int_0^1 t\sqrt{4 + 9t^2} \, dt = \Big[ \tfrac{1}{27}(4 + 9t^2)^{3/2} \Big]_0^1 = \frac{13\sqrt{13} - 8}{27} \approx 1.44 . $$
3. $(x, \cosh x)$ eğrisinin hızı $\sqrt{1 + \sinh^2 x} = \cosh x$'tir, bu yüzden uzunluk $\sinh 1 \approx 1.18$ olur.
:::

::: solution exr:cur-velocity-practice
1. Hız vektörü $(1, 2t, 3t^2)$, hız ise $\sqrt{1 + 4t^2 + 9t^4}$'tür. Hız vektörünün ilk koordinatı 1'dir, bu yüzden eğri regülerdir. $t = 1$ için teğet doğru $\{(1, 1, 1) + u(1, 2, 3) : u \in \mathbb{R}\}$ kümesidir.
2. Hız vektörü $(-3\cos^2 t \sin t, \, 3\sin^2 t\cos t) = 3\sin t\cos t \, (-\cos t, \sin t)$'dir, bu yüzden hız $3|\sin t\cos t| = \tfrac{3}{2}|\sin 2t|$ olur. Hız, $t = 0, \pi/2, \pi, 3\pi/2, 2\pi$ için 0'dır; bunlar $(\pm 1, 0)$ ve $(0, \pm 1)$ olan dört noktadır. Bu noktalarda eğri regüler değildir ve izinde sivri uçlar vardır. Uzunluk şudur:
$$ \int_0^{2\pi} \tfrac{3}{2}|\sin 2t| \, dt = 4\int_0^{\pi/2} \tfrac{3}{2}\sin 2t \, dt = 4 \cdot \tfrac{3}{2} = 6 . $$
:::

::: solution exr:cur-curvature-practice
1. $f = \exp$ için $f'(0) = f''(0) = 1$ olur, bu yüzden @eq:cur-curvature-graph gereğince $\kappa = 1/2^{3/2} = \sqrt{2}/4 \approx 0.354$ bulunur.
2. @ex:cur-curvature-examples örneğinde $a = 3$ ve $b = 2$ alınırsa eğrilik $(3, 0)$ noktasında $a/b^2 = 3/4$, $(0, 2)$ noktasında $b/a^2 = 2/9$ olur.
3. $\boldsymbol{\gamma}'(0) = (1, 0, 0)$ ve $\boldsymbol{\gamma}''(0) = (0, 2, 0)$ olur, vektörel çarpımları $(0, 0, 2)$'dir. @eq:cur-curvature-space gereğince $\kappa = 2/1^3 = 2$ bulunur.
:::

::: solution exr:cur-reparam-practice
Hız vektörü $e^t(\cos t - \sin t, \, \sin t + \cos t, \, 1)$'dir ve hızın karesi $e^{2t}(2 + 1)$ olur, bu yüzden hız $\sqrt{3}\,e^t$'dir. Yay uzunluğu fonksiyonu $s(t) = \int_0^t \sqrt{3}\,e^u \, du = \sqrt{3}(e^t - 1)$'dir ve tersi $s > -\sqrt{3}$ için $t = \ln(1 + s/\sqrt{3})$'tür. $q = 1 + s/\sqrt{3}$ yazalım. O zaman şunu buluruz:
$$ \boldsymbol{\beta}(s) = \big( q\cos\ln q, \ q\sin\ln q, \ q \big) . $$
:::

::: solution exr:cur-regular-graph
$x'$ sürekli ve $x'(t_0) \ne 0$ olduğundan, $x'$ fonksiyonunun $x'(t_0)$ ile aynı işareti taşıdığı açık bir $J \ni t_0$ aralığı vardır. Ortalama değer teoremine göre $x$, $J$ üzerinde kesin monotondur, yani $J$'den $x(J)$'ye bire bir örtendir; ara değer teoremine göre $x(J)$ açık bir aralıktır. @thm:inverse-derivative gereğince $x^{-1}$ tersi türevlenebilirdir ve türevi $1/x'(x^{-1}(u))$'dur; bu türev süreklidir. Böylece zincir kuralına göre $g = y \circ x^{-1}$, $x(J)$ üzerinde $C^1$ sınıfındandır. $t \in J$ için $\boldsymbol{\gamma}(t) = (x(t), g(x(t)))$ olur, bu yüzden $J$ üzerindeki iz $g$'nin grafiğidir.

$x'(t_0) = 0$ ise eğri regüler olduğundan $y'(t_0) \ne 0$ olur. $x$ ile $y$'nin rolleri değiştirilerek aynı akıl yürütme uygulanırsa, $t_0$ yakınında izin $C^1$ sınıfından bir fonksiyonun $x = h(y)$ grafiği olduğu görülür.
:::

::: solution exr:cur-unit-speed-unique
Zincir kuralına göre $1 = \lVert \boldsymbol{\beta}_2'(u) \rVert = |\varphi'(u)| \, \lVert \boldsymbol{\beta}_1'(\varphi(u)) \rVert = |\varphi'(u)|$. Yani her $u$ için $\varphi'(u) = \pm 1$ olur. $\varphi'$ bir aralık üzerinde süreklidir ve yalnızca $1$ ile $-1$ değerlerini alır, bu yüzden ara değer teoremine göre sabittir. $\varphi' = 1$ ise $\varphi(u) - u$ fonksiyonunun türevi 0'dır ve @prop:zero-derivative-constant gereğince bir $c$ sabitine eşittir. $\varphi' = -1$ ise aynı sonuç $\varphi(u) + u$ için geçerlidir.
:::

::: solution exr:cur-constant-curvature
1. $J$ dönüşümü doğrusaldır ve $J(J\mathbf{v}) = -\mathbf{v}$ sağlar. @eq:cur-signed-curvature gereğince $\mathbf{N}' = J\mathbf{T}' = J(kJ\mathbf{T}) = -k\mathbf{T}$ olur. $k = x'y'' - y'x''$ fonksiyonu süreklidir ve $|k| = \kappa_0$'dır, bu yüzden $k$ yalnızca $\pm\kappa_0$ değerlerini alır; ara değer teoremine göre de sabittir.
2. $k$ sıfırdan farklı bir sabit olduğundan $\mathbf{c}' = \mathbf{T} + \mathbf{N}'/k = \mathbf{T} - \mathbf{T} = \mathbf{0}$ olur ve her koordinata uygulanan @prop:zero-derivative-constant gereğince $\mathbf{c}$ sabittir. O zaman her $s$ için $\lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert = \lVert \mathbf{N}(s) \rVert / |k| = 1/\kappa_0$ olur. Yani eğri, merkezi $\mathbf{c}$ ve yarıçapı $1/\kappa_0$ olan çemberin üzerinde yer alır.
:::

::: solution exr:cur-graph-curvature
$f = \ln$ için $f'(x) = 1/x$ ve $f''(x) = -1/x^2$ olur. @eq:cur-curvature-graph gereğince şunu buluruz:
$$ \kappa(x) = \frac{1/x^2}{(1 + 1/x^2)^{3/2}} = \frac{x}{(1 + x^2)^{3/2}} . $$
Türev $\kappa'(x) = (1 + x^2)^{-5/2}\big((1 + x^2) - 3x^2\big) = (1 - 2x^2)(1 + x^2)^{-5/2}$'dir. Bu türev $x < 1/\sqrt{2}$ için pozitif, $x > 1/\sqrt{2}$ için negatiftir. Böylece eğrilik en büyük değerini $(1/\sqrt{2}, \, -\tfrac{1}{2}\ln 2)$ noktasında alır ve orada $\kappa = 2/(3\sqrt{3}) \approx 0.385$ olur. $x \to 0$ ve $x \to \infty$ için eğrilik 0'a yakınsar: 0 yakınında grafik neredeyse düşey bir doğrudur, uzaklarda ise neredeyse yataydır.
:::

::: solution exr:cur-polar-length
1. Hız vektörü $(f'\cos\theta - f\sin\theta, \ f'\sin\theta + f\cos\theta)$'dır. Kareleri alıp topladığımızda $\mp 2ff'\sin\theta\cos\theta$ karışık terimleri birbirini götürür ve geriye $f'^2(\cos^2\theta + \sin^2\theta) + f^2(\sin^2\theta + \cos^2\theta) = f^2 + f'^2$ kalır.
2. $f = 1 + \cos\theta$ için $f^2 + f'^2 = 1 + 2\cos\theta + \cos^2\theta + \sin^2\theta = 2 + 2\cos\theta = 4\cos^2(\theta/2)$ olur. Böylece hız $2|\cos(\theta/2)|$, uzunluk da şudur:
$$ \int_0^{2\pi} 2\left|\cos\tfrac{\theta}{2}\right| d\theta = 4\int_0^{\pi} |\cos u| \, du = 8 . $$
:::

::: solution exr:cur-circle-lean
Bir ikilinin türevi türevlerin ikilisidir ve Mathlib'de kosinüsün ve sinüsün türevleri vardır:

```lean
example (t : ℝ) :
    HasDerivAt (fun t => (Real.cos t, Real.sin t)) (-Real.sin t, Real.cos t) t :=
  (Real.hasDerivAt_cos t).prod (Real.hasDerivAt_sin t)

example (t : ℝ) : (-Real.sin t) ^ 2 + Real.cos t ^ 2 = 1 := by
  rw [neg_sq]
  exact Real.sin_sq_add_cos_sq t
```

İlk ispat @def:cur-velocity tanımını izler: `HasDerivAt.prod` iki koordinatın türevlerini birleştirir. İkincisi, `neg_sq` işareti kaldırdıktan sonra @prop:sin-sq-add-cos-sq önermesidir. Mathlib'in `ℝ × ℝ` üzerine maksimum normu koyduğuna dikkat edin; bu yüzden orada hız vektörünün normu 1 değil, $\max(|\sin t|, |\cos t|)$'dir. Bu kitabın Öklid düzlemi `EuclideanSpace ℝ (Fin 2)`'dir.
:::

::: hint exr:cur-lipschitz-rectifiable
1. 0 noktasında $|f(t)/t| \le t$ eşitsizliğini kullanın. $t > 0$ için $f'(t) = 2t\sin(1/t) - \cos(1/t)$ olur ve $t = 1/(2k\pi)$ noktasında bu değer $-1$'dir.
2. Ortalama değer teoremine göre $|f(t) - f(u)| \le 3|t - u|$ olur, bu yüzden içten çizilmiş bir çokgenin her kenarının uzunluğu en çok $\sqrt{1 + 9}\,(t_i - t_{i-1})$'dir.
3. $t\sin(1/t)$ için $\sin(1/t) - \cos(1/t)/t$ türevi sınırlı değildir ve $|f(t) - f(u)| \le M|t - u|$ biçiminde bir sınır yoktur.
:::

::: hint exr:cur-planar-torsion
$(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{n} = 0$ eşitliğinin iki kez türevini alın; $\mathbf{T} \cdot \mathbf{n} = 0$ ve $\mathbf{N} \cdot \mathbf{n} = 0$ elde edersiniz. O zaman $\mathbf{n}$, $\mathbf{T}$ ve $\mathbf{N}$'ye ortogonaldir, bu yüzden $\mathbf{B} \cdot \mathbf{n} = \pm 1$ olur. Bu, bir aralık üzerinde sürekli bir fonksiyondur, bu yüzden sabittir ve $\mathbf{B}' = \mathbf{0}$ olur.
:::

::: hint exr:cur-torsion-formula
$\boldsymbol{\gamma}' = v\mathbf{T}$ yazın ve Frenet denklemleriyle türev alın; burada $d/dt = v \, d/ds$'dir: $\boldsymbol{\gamma}'' = v'\mathbf{T} + v^2\kappa\mathbf{N}$ ve $\boldsymbol{\gamma}'''$ vektörünün $\mathbf{B}$ bileşeni $v^3\kappa\tau\mathbf{B}$'dir. Burulmuş kübik için 0 noktasında $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, 0, 2)$ ve $\boldsymbol{\gamma}''' = (0, 0, 6)$ olur, bu yüzden $\tau = 12/4 = 3$ bulunur.
:::

::: hint exr:cur-osculating-contact
Her koordinatta Taylor teoremi $\boldsymbol{\beta}(s) = \boldsymbol{\beta}(0) + s\mathbf{T}(0) + \tfrac{1}{2}s^2\kappa(0)\mathbf{N}(0) + O(s^3)$ verir. Böylece $\boldsymbol{\beta}(s) - \mathbf{c} = s\mathbf{T}(0) + (\tfrac{1}{2}s^2\kappa(0) - \rho)\mathbf{N}(0) + O(s^3)$ olur; bunun normunun karesini hesaplayın. Bir $\mathbf{x}$ noktasının $C_\rho$ çemberine uzaklığı $\big| \lVert \mathbf{x} - \mathbf{c} \rVert - \rho \big| = |g| / (\lVert \mathbf{x} - \mathbf{c} \rVert + \rho)$'dur ve payda $2\rho$'ya yakındır.
:::

::: hint exr:cur-polygon-error
1. $x = \pi/n$ ile $\sin x = x - x^3/6 + O(x^5)$ açılımını kullanın.
2. $[0, 2\pi]$ üzerinde $\mathbf{c}(t) = (\cos t, \sin t)$ için @alg:arc-length algoritmasını çalıştırın. $m$ eşit adımla çokgen, düzgün $m$-gendir ve hata $2\pi - p_m$'dir.
3. Tabloya göre hatanın $m^2$ katı yaklaşık $15.3$, $15.9$, $15.9$ ve $15.9$'dur. Genel kural şudur: yay uzunluğu $\Delta s$ olan bir parçanın kirişi yaklaşık $\kappa^2(\Delta s)^3/24$ kadar kısadır. Bu, $C^3$ sınıfından bir eğri için yaklaşık $\tfrac{h^2}{24}\int_a^b \kappa^2 v^3 \, dt$ hatası verir.
:::

::: hint exr:cur-four-vertex
1. @ex:cur-curvature-examples örneğine göre $\kappa' = 0$ olması ancak ve ancak $a^2\sin^2 t + b^2\cos^2 t$ ifadesinin türevi, yani $2(a^2 - b^2)\sin t\cos t$ sıfır ise gerçekleşir.
2. $k$ fonksiyonu periyodiktir, bu yüzden ilk integral 0'dır. İkincisi için kısmi integral alın: $\int_0^L k'\boldsymbol{\beta} \, ds = -\int_0^L k\mathbf{T} \, ds = \int_0^L \mathbf{N}' \, ds = \mathbf{0}$; çünkü @exr:cur-constant-curvature alıştırmasındaki gibi $\mathbf{N}' = -k\mathbf{T}$'dir.
3. Sürekli $k$ fonksiyonunun kapalı eğri üzerinde bir maksimumu ve bir minimumu vardır, bu yüzden en az iki tepe noktası vardır. Bir yay boyunca $k' = 0$ ise sonsuz sayıda tepe noktası vardır. Aksi hâlde $k'$, kapalı eğri boyunca çift sayıda kez işaret değiştirir. Yalnızca iki noktada işaret değiştirdiğini varsayın. Bu iki noktadan geçen doğru dışbükey eğriyi iki yaya böler ve her yay üzerinde $k'$ fonksiyonunun işareti değişmez. $\mathbf{a}$ ve $c$ değerlerini, her $s$ için $\mathbf{a} \cdot \boldsymbol{\beta}(s) + c$ ifadesi $k'(s)$ ile aynı işareti taşıyacak biçimde seçin. O zaman $\int_0^L k'(s)(\mathbf{a} \cdot \boldsymbol{\beta}(s) + c) \, ds$ integrali pozitiftir, oysa 2. madde bunun 0 olduğunu söyler. Demek ki $k'$ en az dört kez işaret değiştirir. Teoremi 1909'da Mukhopadhyaya ispatladı [@mukhopadhyaya1909].
:::
