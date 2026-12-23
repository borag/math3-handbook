---
title: Alıştırmalar
source: content/N2-multivariable-calculus/03-curves/exercises.md
source_hash: "ba1061ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cur-lengths-practice {level=1}
Her eğrinin uzunluğunu bulun.

1. $0 \le t \le 4\pi$ için $(2\cos t, 2\sin t, t)$ helisi.
2. $0 \le t \le 1$ için $(t^2, t^3)$ eğrisi.
3. $0 \le x \le 1$ için $y = \cosh x$ fonksiyonunun grafiği.
:::

::: exercise exr:cur-velocity-practice {level=1}
1. $(t, t^2, t^3)$ [burulmuş kübik]{.idx} eğrisinin hız vektörünü ve hızını bulun, regüler olduğunu gösterin ve $t = 1$ anındaki teğet doğrusunu bulun.
2. [Astroit]{.idx}, $0 \le t \le 2\pi$ için $(\cos^3 t, \sin^3 t)$ eğrisidir. Hızını, regüler olmadığı anları ve uzunluğunu bulun.
:::

::: exercise exr:cur-curvature-practice {level=1}
Şunların eğriliğini bulun:

1. $y = e^x$ fonksiyonunun grafiği, $x = 0$ noktasında;
2. $x^2/9 + y^2/4 = 1$ elipsi, $(3, 0)$ ve $(0, 2)$ noktalarında;
3. $(t, t^2, t^3)$ burulmuş kübik eğrisi, $t = 0$ anında.
:::

::: exercise exr:cur-reparam-practice {level=1}
$(e^t\cos t, \, e^t\sin t, \, e^t)$ eğrisinin $t = 0$ anından başlayan yay uzunluğu fonksiyonunu ve yay uzunluğuyla yeniden parametrizasyonunu bulun.
:::

::: exercise exr:cur-regular-graph {level=2}
$\boldsymbol{\gamma} = (x, y)$, bir $I$ açık aralığı üzerinde $C^1$ sınıfından regüler bir düzlem eğrisi olsun ve $t_0 \in I$ noktasında $x'(t_0) \ne 0$ olsun. $t_0$ noktasını içeren öyle bir $J$ açık aralığı olduğunu gösterin ki $x$ bu aralıkta kesin monoton olsun. $\boldsymbol{\gamma}$ eğrisinin $J$ üzerindeki izinin, $x(J)$ aralığı üzerinde $C^1$ sınıfından bir $g$ fonksiyonunun grafiği olduğunu gösterin. $x'(t_0) = 0$ olduğunda ne olur?
:::

::: exercise exr:cur-unit-speed-unique {level=2}
$\boldsymbol{\beta}_1$ birim hızlı bir eğri olsun ve $\boldsymbol{\beta}_2 = \boldsymbol{\beta}_1 \circ \varphi$ onun yine birim hızlı bir yeniden parametrizasyonu olsun. Bir $c$ sabiti için her $u$ değerinde $\varphi(u) = u + c$ ya da her $u$ değerinde $\varphi(u) = -u + c$ olduğunu gösterin.
:::

::: exercise exr:cur-constant-curvature {level=2}
$\boldsymbol{\beta}$, bir aralık üzerinde $C^2$ sınıfından, eğriliği sabit $\kappa_0 > 0$ olan birim hızlı bir düzlem eğrisi olsun. $k$ onun @eq:cur-signed-curvature işaretli eğriliği olsun ve $\mathbf{N} = J\mathbf{T}$ olsun.

1. $\mathbf{N}' = -k\mathbf{T}$ olduğunu ve $k$'nin sabit olduğunu gösterin.
2. $\mathbf{c} = \boldsymbol{\beta} + \mathbf{N}/k$ vektörünün sabit olduğunu gösterin ve $\boldsymbol{\beta}$ eğrisinin yarıçapı $1/\kappa_0$ olan bir çember üzerinde bulunduğu sonucunu çıkarın.
:::

::: exercise exr:cur-graph-curvature {level=2}
$y = \ln x$ fonksiyonunun grafiğinin eğriliğini $x > 0$ için $x$'in fonksiyonu olarak bulun. Eğriliğin en büyük olduğu noktayı ve $x \to 0$ ile $x \to \infty$ için limitlerini bulun.
:::

::: exercise exr:cur-polar-length {level=2}
[Kutupsal biçim]{.idx}de verilen bir eğri, $C^1$ sınıfından bir $f \ge 0$ fonksiyonu için $\boldsymbol{\gamma}(\theta) = (f(\theta)\cos\theta, \, f(\theta)\sin\theta)$ eğrisidir.

1. Hızının $\sqrt{f(\theta)^2 + f'(\theta)^2}$ olduğunu gösterin.
2. $0 \le \theta \le 2\pi$ için $f(\theta) = 1 + \cos\theta$ olan [kardiyoit]{.idx} eğrisinin uzunluğunu bulun.
:::

::: exercise exr:cur-circle-lean {level=2 lean=true}
Mathlib'de `HasDerivAt f f' t`, gerçek değişkenli `f` fonksiyonunun `t` noktasında `f'` türevine sahip olduğunu söyler ve düzlem `ℝ × ℝ` çarpım tipi olabilir. `ℝ × ℝ` içindeki $t \mapsto (\cos t, \sin t)$ eğrisinin her $t$ noktasında $(-\sin t, \cos t)$ türevine sahip olduğunu Lean'de ispatlayın. Sonra $(-\sin t)^2 + (\cos t)^2 = 1$ olduğunu ispatlayın; böylece Öklid normuna göre hız 1'dir.
:::

::: lean exr:cur-circle-lean
:::

::: exercise exr:cur-lipschitz-rectifiable {level=3}
$t > 0$ için $f(t) = t^2\sin(1/t)$ ve $f(0) = 0$ olsun; $[0, 1]$ üzerinde $\boldsymbol{\gamma}(t) = (t, f(t))$ olsun.

1. $f$ fonksiyonunun $[0, 1]$ üzerinde türevlenebilir olduğunu ve $|f'| \le 3$ sağladığını, ama $f'$ fonksiyonunun 0 noktasında sürekli olmadığını gösterin.
2. $\boldsymbol{\gamma}$ eğrisinin doğrultulabilir olduğunu ve $L(\boldsymbol{\gamma}) \le \sqrt{10}$ sağladığını gösterin.
3. Aynı akıl yürütmenin @ex:cur-non-rectifiable örneğindeki eğri için neden geçersiz olduğunu açıklayın.
:::

::: exercise exr:cur-planar-torsion {level=3}
$\boldsymbol{\beta}$, $\mathbb{R}^3$ içinde $C^3$ sınıfından, $\kappa > 0$ olan ve birim normal vektörü $\mathbf{n}$ olan bir düzlemde yer alan birim hızlı bir eğri olsun. Eğrinin tamamı boyunca işareti değişmeden $\mathbf{B} = \pm\mathbf{n}$ olduğunu gösterin ve $\tau = 0$ sonucunu çıkarın.
:::

::: exercise exr:cur-torsion-formula {level=3}
$\boldsymbol{\gamma}$, $\mathbb{R}^3$ içinde $C^3$ sınıfından, $\kappa > 0$ olan regüler bir eğri olsun ve $v$ onun hızı olsun. Şunları gösterin:
$$ \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = v^3 \kappa \, \mathbf{B} \quad \text{ve} \quad (\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}''' = v^6 \kappa^2 \tau , $$
sonra @eq:cur-torsion-formula formülünü türetin. Bu formülü kullanarak $(t, t^2, t^3)$ burulmuş kübik eğrisinin $t = 0$ anındaki burulmasını bulun.
:::

::: exercise exr:cur-osculating-contact {level=3}
$\boldsymbol{\beta}$, $C^3$ sınıfından, $\kappa(0) > 0$ olan birim hızlı bir düzlem eğrisi olsun. $\rho > 0$ için $C_\rho$, yarıçapı $\rho$ ve merkezi $\mathbf{c} = \boldsymbol{\beta}(0) + \rho\mathbf{N}(0)$ olan çember olsun. Bu çember eğriye $\boldsymbol{\beta}(0)$ noktasında teğettir. $g(s) = \lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert^2 - \rho^2$ olsun.

1. $s \to 0$ için $g(s) = (1 - \rho\kappa(0)) s^2 + O(s^3)$ olduğunu gösterin.
2. $\boldsymbol{\beta}(s)$ noktasının $C_\rho$ çemberine uzaklığının, $\rho = 1/\kappa(0)$ oskülatör çemberi için $s^3$ mertebesinde ya da daha küçük, başka her $\rho$ için tam olarak $s^2$ mertebesinde olduğu sonucunu çıkarın.
:::

::: exercise exr:cur-polygon-error {level=3 compute=true}
$p_n = 2n\sin(\pi/n)$, birim çembere içten çizilen düzgün $n$-genin çevre uzunluğu olsun.

1. $2\pi - p_n = \pi^3/(3n^2) + O(n^{-4})$ olduğunu gösterin.
2. @alg:arc-length algoritmasını birim çember için $m = 8, 16, 32, 64$ ile çalıştırın ve çokgen uzunluğunun hatasının $m^2$ katının $\pi^3/3 \approx 10.34$ değerine yakınsadığını kontrol edin.
3. Aynısını @sec:cur-arc-length kısmındaki elips tablosuyla yapın. Orada da hatanın $m^2$ katı yaklaşık sabit mi?
:::

::: exercise exr:cur-four-vertex {level=4 source=mukhopadhyaya1909}
$C^3$ sınıfından bir düzlem eğrisinin [tepe noktası]{.idx}, işaretli eğriliğin türevinin 0 olduğu bir noktadır.

1. Çember olmayan bir elipsin tam dört tepe noktası olduğunu ve bunların eksenlerin uçları olduğunu gösterin.
2. $\boldsymbol{\beta}$, uzunluğu $L$ olan, $k > 0$ koşulunu sağlayan ve izi dışbükey bir bölgeyi sınırlayan, kapalı, birim hızlı bir düzlem eğrisi olsun. $\int_0^L k'(s) \, ds = 0$ ve $\int_0^L k'(s) \, \boldsymbol{\beta}(s) \, ds = \mathbf{0}$ olduğunu gösterin.
3. [Dört tepe noktası teoremi]{.idx}ni ispatlayın: böyle bir eğrinin en az dört tepe noktası vardır.
:::
