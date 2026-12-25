---
title: Alıştırmalar
source: content/G4-manifolds/07-tensors-lie-derivative/exercises.md
source_hash: "4a92b872"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tlie-dtheta-components {level=1}
$\mathbb{R}^2$ üzerinde $\eta = x \, dy - y \, dx$ olsun. $\eta$'nın bileşenlerini $x = r\cos t$ ve $y = r\sin t$ ile verilen $(r, t)$ kutupsal koordinatlarında bulun. $\eta(X)$ değerini $X = -y \, \partial_x + x \, \partial_y$ dönme alanı için ve $x \, \partial_x + y \, \partial_y$ ölçekleme alanı için hesaplayın. $\eta$ bir fonksiyonun diferansiyeli midir?
:::

::: exercise exr:tlie-equator-length {level=1}
@eq:tlie-round-metric içindeki yuvarlak metriği stereografik haritada kullanarak $c(t) = (\cos t, \sin t)$, $0 \le t \le 2\pi$ eğrisinin uzunluğunu hesaplayın. Bu, $S^2$ üzerinde hangi eğridir? Sonra $c_\rho(t) = (\rho\cos t, \rho\sin t)$ eğrisinin uzunluğunu hesaplayın ve uzunluğu en büyük yapan $\rho$ değerini bulun.
:::

::: exercise exr:tlie-lie-function {level=1}
$\mathbb{R}^2$ üzerinde $X = x \, \partial_x + 2y \, \partial_y$ ve $f = x^2 y$ olsun. $X$'in akışını bulun, $\theta_t^* f = f \circ \theta_t$ ifadesini hesaplayın ve bunun $t = 0$ noktasındaki türevinin $Xf$ olduğunu kontrol edin. Sonra $\theta_t^*(dx \otimes dy)$ ve $\mathcal{L}_X(dx \otimes dy)$ ifadelerini hesaplayın.
:::

::: exercise exr:tlie-polar-metric {level=1}
Bir ışının çıkarıldığı düzlemde, @eq:tlie-polar-metric gereğince Öklid metriği $dr^2 + r^2 \, dt^2$ biçimindedir.

1. Müzikal izomorfizmaları bu koordinatlarda bulun: $(\partial_r)^\flat$, $(\partial_t)^\flat$, $(dr)^\sharp$ ve $(dt)^\sharp$ ifadelerini hesaplayın.
2. @eq:tlie-gradient-coordinates eşitliğini kullanarak $\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$ olduğunu gösterin.
3. $\operatorname{grad} t$ ifadesini hesaplayın ve açının Öklid gradyanı formülüyle karşılaştırın.
:::

::: exercise exr:tlie-round-stereo {level=2}
$S^2$'nin güney haritası $\varphi_S$ için $\varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \mathbf{u}/|\mathbf{u}|^2$ olur.

1. Güney haritasında yuvarlak metriğin yine $4(dw_1^2 + dw_2^2)/(1 + |\mathbf{w}|^2)^2$ olduğunu gösterin. $S^2$'nin $(x, y, z) \mapsto (x, y, -z)$ simetrisini kullanın.
2. Sonucu, $\mathbf{w} = \mathbf{u}/|\mathbf{u}|^2$ ters çevirmesi için @eq:tlie-change-of-components bileşen değişimi ile kontrol edin.
:::

::: exercise exr:tlie-torus-metric {level=2}
$a > b > 0$ için $\mathbf{x}(u, v) = ((a + b\cos v)\cos u, (a + b\cos v)\sin u, b\sin v)$ olsun.

1. Dönel simidin @eq:tlie-torus-metric metriğini türetin.
2. Bir haritadaki bir bölgenin alanı $\int \sqrt{\det(g_{ij})} \, du \, dv$ ile verilir. Simidin alanının $4\pi^2 ab$ olduğunu gösterin.
3. Dış çember $v = 0$, iç çember $v = \pi$ ve $u = \text{sabit}$ çemberlerinin uzunluklarını hesaplayın.
:::

::: exercise exr:tlie-angle-closed {level=2}
$\omega$ ve $\iota$, @prop:tlie-angle-form içindeki gibi olsun ve $t \in [0, 2\pi]$ için $c(t) = (\cos t, \sin t)$ alın.

1. $S^1$ üzerindeki her pürüzsüz kovektör alanı $\eta$ için, $S^1$ üzerinde $\eta = h \, \iota^*\omega$ olacak şekilde tek bir pürüzsüz $h$ fonksiyonu bulunduğunu gösterin.
2. $k = \frac{1}{2\pi} \int_c \eta$ olsun. $S^1$ üzerinde bir pürüzsüz $f$ fonksiyonu için $\eta - k \, \iota^*\omega = df$ olduğunu gösterin.
3. $\eta$'nın bir pürüzsüz $f$ için $df$ olmasının ancak ve ancak $\int_c \eta = 0$ ise mümkün olduğunu sonuç olarak çıkarın.
:::

::: exercise exr:tlie-bracket-translation {level=2}
1. $\mathbb{R}^n$ üzerinde $X = \partial_x$ olsun ve akışı $\theta_t(\mathbf{x}) = \mathbf{x} + t\mathbf{e}_1$ olsun. Her $Y$ alanı için $(\theta_t^* Y)(\mathbf{x}) = Y(\mathbf{x} + t\mathbf{e}_1)$ olduğunu, dolayısıyla $\mathcal{L}_X Y = \partial Y/\partial x$ olduğunu gösterin. Bunu $[X, Y] = DY \cdot X - DX \cdot Y$ ile kontrol edin.
2. @fig:tlie-lie-derivative içindeki gibi, $\mathbb{R}^2$ üzerinde $X = -y \, \partial_x + x \, \partial_y$ ve $Y = \partial_x$ olsun. $\theta_t^* Y$ ifadesini hesaplayın, $t = 0$ noktasında türevini alın ve $[X, Y]$ ile karşılaştırın.
:::

::: exercise exr:tlie-sphere-gradient {level=2}
Yuvarlak $S^2$ üzerinde $h(x, y, z) = z$ olsun. $h$'yi $\varphi_N$ stereografik haritasında yazın ve @eq:tlie-gradient-coordinates eşitliğini kullanarak $\operatorname{grad} h = u \, \partial_u + v \, \partial_v$ olduğunu gösterin. Sonucu güney kutbunda @prop:tlie-gradient-height ile kontrol edin.
:::

::: exercise exr:tlie-metric-exists {level=3}
$M$ kompakt bir manifold olsun.

1. Whitney teoremini (@thm:pou-whitney) kullanarak $M$'yi bir $\mathbb{R}^N$ içine gömün ve indüklenmiş metriğin $M$ üzerinde bir Riemann metriği olduğunu gösterin.
2. Herhangi bir manifold üzerindeki Riemann metriklerinin dışbükey bir koni oluşturduğunu gösterin: $g_1$ ve $g_2$ metrik, $s, t \ge 0$ ikisi birden $0$ olmayan sayılar ise $s g_1 + t g_2$ de bir metriktir.
3. Her noktada pozitif yarı tanımlı olan bütün simetrik $2$-tensör alanlarının kümesi toplama altında kapalı mıdır? Dejenere olmayan bütün simetrik $2$-tensör alanlarının kümesi toplama altında kapalı mıdır?
:::

::: exercise exr:tlie-sphere-distance {level=3}
$\mathbf{p}, \mathbf{q} \in S^2$ olsun. Yuvarlak metrik için $d_g(\mathbf{p}, \mathbf{q}) = \arccos(\mathbf{p} \cdot \mathbf{q})$ olduğunu gösterin.

1. $\mathbf{p}$'den $\mathbf{q}$'ya giden büyük çember yayının uzunluğu budur, dolayısıyla $d_g(\mathbf{p}, \mathbf{q}) \le \arccos(\mathbf{p} \cdot \mathbf{q})$ olur.
2. $S^2 \setminus \{\pm\mathbf{p}\}$ üzerinde $f(\mathbf{x}) = \arccos(\mathbf{p} \cdot \mathbf{x})$ olsun. $\lvert \operatorname{grad} f \rvert_g = 1$ olduğunu gösterin.
3. $\mathbf{p}$'den $\mathbf{q}$'ya giden parçalı pürüzsüz bir $\gamma$ eğrisi için $L_g(\gamma) \ge f(\mathbf{q}) - f(\mathbf{p})$ olduğunu gösterin. $\gamma$'nın $\pm\mathbf{p}$ noktalarından geçtiği anlara dikkat edin.
:::

::: exercise exr:tlie-killing-stereo {level=3}
Stereografik haritada yuvarlak metrik, $\lambda = 4/D^2$ ve $D = 1 + u^2 + v^2$ olmak üzere $g = \lambda \, (du^2 + dv^2)$ biçimindedir. Bu haritada $L_x$ olan $X = uv \, \partial_u + \frac12 (1 - u^2 + v^2) \, \partial_v$ alanını alın.

1. $DX = \begin{pmatrix} v & u \\ -u & v \end{pmatrix}$ ve $X\lambda = -8v/D^2$ olduğunu gösterin.
2. $\lambda \bar{g}$ metriği için @eq:tlie-killing-equation Killing denkleminin $(X\lambda) \, \delta_{ij} + \lambda (\partial_i X^j + \partial_j X^i) = 0$ olduğunu gösterin.
3. @thm:tlie-killing-sphere teoremini kullanmadan $X$'in bir Killing alanı olduğunu sonuç olarak çıkarın.
:::

::: exercise exr:tlie-tori-not-isometric {level=3}
Düz simidin @eq:tlie-flat-torus metriğinin ve dönel simidin @eq:tlie-torus-metric metriğinin, her $a > b > 0$ için izometrik olmadığını gösterin.

1. Düz simidin her noktasının, $\mathbb{R}^2$'nin bir açık kümesine izometrik bir komşuluğu olduğunu gösterin.
2. Theorema Egregium'u (@thm:egr-theorema-egregium) kullanarak dönel simidin, dış çember $v = 0$ üzerindeki bir noktanın çevresinde böyle bir komşuluğu olmadığını gösterin.
3. Aynı argümanın $v = \pm\pi/2$ çemberleri için neden işlemediğini açıklayın.
:::

::: exercise exr:tlie-killing-bracket {level=3}
$X$ ve $Y$ pürüzsüz vektör alanları, $A$ da pürüzsüz bir kovaryant tensör alanı olsun.

1. @eq:tlie-lie-formula eşitliğini ve @thm:vff-bracket-jacobi içindeki Jacobi özdeşliğini kullanarak $\mathcal{L}_{[X, Y]} A = \mathcal{L}_X \mathcal{L}_Y A - \mathcal{L}_Y \mathcal{L}_X A$ olduğunu gösterin.
2. İki Killing alanının parantezinin bir Killing alanı olduğunu sonuç olarak çıkarın.
3. Sonucu $\mathbb{R}^2$'nin $\partial_x$ ve $-y \, \partial_x + x \, \partial_y$ Killing alanları için kontrol edin.
:::

::: exercise exr:tlie-riemann {level=4 source=riemann1868}
Riemann'ın 1854'te verilen ve ölümünden sonra basılan *Ueber die Hypothesen, welche der Geometrie zu Grunde liegen* [@riemann1868] konuşmasını okuyun. Riemann, $n$ boyutlu bir manifoldu nasıl betimliyor? Bir çizginin uzunluğunu nasıl ölçmeyi öneriyor ve diferansiyellerdeki bir kuadratik formun karekökünü neden seçiyor? Eğrilik ölçüsü hakkında ne söylüyor ve her noktada kaç sayıya ihtiyaç duyuyor?
:::

::: exercise exr:tlie-killing {level=4 source=killing1892}
Killing'in *Ueber die Grundlagen der Geometrie* [@killing1892] çalışmasının, kuadratik çizgi elemanı olan bir uzayın hareketlerini anlatan kısımlarını okuyun. Sonsuz küçük hareketler hangi denklem sistemini sağlar ve bu sistem @eq:tlie-killing-equation ile nasıl ilişkilidir? Sonra şu sınırı ispatlayın. Bağlantılı bir Riemann $n$-manifoldu üzerinde, $p$ noktasında $X(p) = 0$ ve bir haritada $DX(p) = 0$ olan bir $X$ Killing alanının $0$ olduğunu gösterin. Killing alanlarının boyutu en çok $n(n + 1)/2$ olan bir uzay oluşturduğunu sonuç olarak çıkarın. @prop:tlie-killing-plane önermesinin ispatını izleyin: $X$'in ikinci türevleri $X$ ve $DX$ ile belirlenir.
:::

::: exercise exr:tlie-compute {level=2 compute=true}
`examples/G4/metric` paketinde `Length`, `ImageLength`, `LieFormula` ve `LieFlow` vardır; metrikler `RoundStereo` ve `Euclid`'dir.

1. $c(t) = (\cos t, \frac12 \sin t)$, $0 \le t \le 2\pi$ eğrisi stereografik haritada bir elipstir. Onun $S^2$ üzerindeki uzunluğunu `Length` ile, $\mathbb{R}^3$ içinde $\psi(c(t_k))$ görüntülerinden geçen çokgenin uzunluğunu `ImageLength` ile hesaplayın. Uyuşuyorlar mı?
2. İki yöntem ne kadar hızlı yakınsar? Adım sayısı iki katına çıktığında hatanın kaçta birine indiğini bulun.
3. Yuvarlak metrik için $\mathcal{L}_X g$ ifadesinin en büyük elemanını, $[-2, 2]^2$ ızgarası üzerinde $0.5$ adımıyla, $X = L_x$ ve $u \, \partial_u + v \, \partial_v$ ölçekleme alanı için hesaplayın. Hem `LieFormula` hem de `LieFlow` kullanın. Hangi alan bir Killing alanıdır?
:::

::: exercise exr:tlie-lean {level=2 lean=true}
Mathlib'de `Bundle.RiemannianMetric E`, bir vektör demetinin `E b` liflerinde tanımlı `g.inner b` iç çarpımlarından oluşan bir ailedir. Her biri sürekli, simetrik ve pozitif tanımlı bir çift doğrusal dönüşümdür. İki teknik alan, bunun lifin topolojisini vermesini ister. Bir Riemann metriğinin iki katının bir Riemann metriği olduğunu gösterin.

```lean
example {B : Type*} [TopologicalSpace B] {F : Type*} [NormedAddCommGroup F] [NormedSpace ℝ F]
    {E : B → Type*} [TopologicalSpace (Bundle.TotalSpace F E)]
    [∀ b, TopologicalSpace (E b)] [∀ b, AddCommGroup (E b)] [∀ b, Module ℝ (E b)]
    [∀ b, IsTopologicalAddGroup (E b)] [∀ b, ContinuousConstSMul ℝ (E b)]
    [FiberBundle F E] [VectorBundle ℝ F E] (g : Bundle.RiemannianMetric E) :
    ∃ g' : Bundle.RiemannianMetric E, ∀ b (v w : E b), g'.inner b v w = 2 * g.inner b v w := by
  sorry
```
:::

::: lean exr:tlie-lean
:::
