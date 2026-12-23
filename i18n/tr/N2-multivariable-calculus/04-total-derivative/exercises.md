---
title: Alıştırmalar
source: content/N2-multivariable-calculus/04-total-derivative/exercises.md
source_hash: "0f5d9241"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tot-partial-practice {level=1}
Her fonksiyonun bütün kısmi türevlerini bulun.

1. $f(x, y) = x^3 y^2 - 4xy + y^5$.
2. $x > 0$ için $f(x, y) = \arctan(y/x)$.
3. $f(x, y, z) = z \, e^{x^2 + y^2}$.
4. Sabit bir $\mathbf{c}$ vektörü için $\mathbb{R}^n$ üzerinde $f(\mathbf{x}) = \mathbf{c} \cdot \mathbf{x}$.
:::

::: exercise exr:tot-gradient-practice {level=1}
1. $f(x, y) = x^2 y + \ln(x + y)$ için $\nabla f(1, 1)$ değerini bulun.
2. $f(x, y, z) = xy + yz + zx$ fonksiyonunun $(1, 2, 3)$ noktasında $(1, 1, 1)$ vektörünün yönündeki yönlü türevini, birim uzaklık başına değişim hızı olarak bulun.
3. $f(x, y) = x^3 - 3x + y^2$ fonksiyonunun gradyanı düzlemin hangi noktalarında $\mathbf{0}$'a eşittir?
:::

::: exercise exr:tot-tangent-plane-practice {level=1}
$f$ fonksiyonunun grafiğinin $(a, b)$ noktasının üstündeki noktadaki teğet düzlemini bulun.

1. $(a, b) = (2, 1)$ noktasında $f(x, y) = x^2 - y^2$.
2. $(a, b) = (0, \pi/2)$ noktasında $f(x, y) = e^{x} \sin y$.
3. Genel bir $(a, b)$ noktasında $f(x, y) = xy$. $(0, 0)$ noktasındaki teğet düzlemin $z = 0$ düzlemi olduğunu ve grafiği iki doğruda kestiğini gösterin.
:::

::: exercise exr:tot-jacobian-practice {level=1}
Her dönüşümün Jacobi matrisini bulun. Matris kare ise determinantını da bulun.

1. $\mathbf{f}(x, y) = (x^2 - y^2, \; 2xy)$.
2. $\mathbf{f}(x, y, z) = (x + 2y + 3z, \; xyz)$.
3. $\mathbf{f}(t) = (\cos t, \; \sin t, \; t)$.
:::

::: exercise exr:tot-polar-spherical {level=2}
1. $\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$ kutupsal dönüşümünün $(2, \pi/3)$ noktasındaki Jacobi matrisini bulun ve bunu kullanarak $\mathbf{P}(2.01, \pi/3 + 0.02)$ değerini tahmin edin.
2. Küresel dönüşüm $\mathbf{S}(\rho, \varphi, \theta) = (\rho\sin\varphi\cos\theta, \; \rho\sin\varphi\sin\theta, \; \rho\cos\varphi)$ biçimindedir. Jacobi matrisini bulun ve determinantının $\rho^2 \sin\varphi$ olduğunu gösterin.
3. $J_{\mathbf{S}}$ matrisinin üç sütununun birbirine ortogonal olduğunu gösterin ve uzunluklarını bulun.
:::

::: exercise exr:tot-differentiable-not-c1 {level=2}
@pit:tot-c1-not-necessary içindeki gibi, $\mathbb{R}^2$ içinde $\mathbf{x} \ne \mathbf{0}$ için $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 \sin(1/\lVert \mathbf{x} \rVert)$ ve $f(\mathbf{0}) = 0$ olsun.

1. $f$ fonksiyonunun $\mathbf{0}$ noktasında türevlenebilir olduğunu ve $Df(\mathbf{0}) = 0$ olduğunu gösterin.
2. $(x, y) \ne (0, 0)$ için $f_x(x, y)$ değerini hesaplayın ve $x \to 0$ iken $f_x(x, 0)$ ifadesinin limiti olmadığını gösterin.
3. $f$ fonksiyonunun $\mathbb{R}^2$ içindeki her noktada türevlenebilir olduğunu, ama $\mathbb{R}^2$ üzerinde $C^1$ sınıfından olmadığını gösterin.
:::

::: exercise exr:tot-square-root {level=2}
$f(x, y) = \sqrt{|xy|}$ olsun.

1. $f_x(0, 0) = f_y(0, 0) = 0$ olduğunu ve $f$ fonksiyonunun orijinde sürekli olduğunu gösterin.
2. $f$ fonksiyonunun orijinde türevlenebilir olmadığını gösterin. $(t, t)$ noktalarına bakın.
:::

::: exercise exr:tot-norm-derivative {level=2}
$\mathbb{R}^n$ üzerinde $f(\mathbf{x}) = \lVert \mathbf{x} \rVert$ olsun.

1. $f$ fonksiyonunun her $\mathbf{a} \ne \mathbf{0}$ noktasında türevlenebilir olduğunu ve $\nabla f(\mathbf{a}) = \mathbf{a} / \lVert \mathbf{a} \rVert$ olduğunu gösterin. @thm:c1-implies-differentiable teoremini kullanın.
2. $f$ fonksiyonunun $\mathbf{0}$ noktasında kısmi türevlerinin olmadığını, dolayısıyla orada türevlenebilir olmadığını gösterin.
3. $f$ fonksiyonunun $\mathbf{a} \ne \mathbf{0}$ noktasındaki en dik artış yönünü ve $f$ fonksiyonunun düzey kümelerini sözcüklerle anlatın.
:::

::: exercise exr:tot-product-rule {level=2}
$f, g \colon U \to \mathbb{R}$ fonksiyonları $\mathbf{a}$ noktasında türevlenebilir olsun. @def:total-derivative tanımından yola çıkarak $fg$ fonksiyonunun $\mathbf{a}$ noktasında türevlenebilir olduğunu ve şunların geçerli olduğunu gösterin:
$$ D(fg)(\mathbf{a})\mathbf{h} = f(\mathbf{a}) \, Dg(\mathbf{a})\mathbf{h} + g(\mathbf{a}) \, Df(\mathbf{a})\mathbf{h} , \qquad \nabla(fg)(\mathbf{a}) = f(\mathbf{a}) \nabla g(\mathbf{a}) + g(\mathbf{a}) \nabla f(\mathbf{a}) . $$
:::

::: exercise exr:tot-product-lean {level=2 lean=true}
Mathlib'de `HasFDerivAt f f' p`, `f` fonksiyonunun `p` noktasındaki tam türevinin `f'` olduğunu söyler. Burada `f'` sürekli bir doğrusal dönüşümdür. Düzlemi `ℝ × ℝ` çarpım tipi olarak alın ve `ContinuousLinearMap.fst ℝ ℝ ℝ` ile `ContinuousLinearMap.snd ℝ ℝ ℝ` izdüşümlerini kullanın. $f(x, y) = xy$ fonksiyonunun $\mathbf{p} = (p_1, p_2)$ noktasındaki türevinin $p_1 \, \mathrm{snd} + p_2 \, \mathrm{fst}$ olduğunu Lean'de ispatlayın. Sonra @ex:tot-derivative-examples örneğindeki gibi bu dönüşümün $(h, k)$ çiftini $p_1 k + p_2 h$ değerine gönderdiğini ispatlayın.
:::

::: lean exr:tot-product-lean
:::

::: exercise exr:tot-weaker-c1 {level=3}
$U \subseteq \mathbb{R}^2$ açık olsun, $f \colon U \to \mathbb{R}$ bir fonksiyon olsun ve $\mathbf{a} \in U$ olsun. $f_x$ türevinin $\mathbf{a}$ noktasında var olduğunu, $f_y$ türevinin $\mathbf{a}$ çevresindeki bir yuvarda var olduğunu ve $\mathbf{a}$ noktasında sürekli olduğunu varsayın. $f$ fonksiyonunun $\mathbf{a}$ noktasında türevlenebilir olduğunu gösterin. Demek ki kısmi türevlerden biri için hiç süreklilik gerekmez.
:::

::: exercise exr:tot-gradient-level {level=3}
$f \colon U \to \mathbb{R}$ fonksiyonu $\mathbf{a}$ noktasında türevlenebilir olsun ve $\boldsymbol{\gamma} \colon (-\delta, \delta) \to U$, $\boldsymbol{\gamma}(0) = \mathbf{a}$ olan ve $0$ noktasında türevlenebilir bir eğri olsun.

1. @eq:tot-remainder bağıntısından yola çıkarak $t \mapsto f(\boldsymbol{\gamma}(t))$ fonksiyonunun $t = 0$ noktasındaki türevinin $\nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0)$ olduğunu gösterin. $\boldsymbol{\gamma}(t) = \mathbf{a}$ durumunu dikkatle ele alın.
2. $\boldsymbol{\gamma}$ eğrisi $\{f = c\}$ düzey kümesi içinde ilerliyorsa $\nabla f(\mathbf{a})$ vektörünün $\boldsymbol{\gamma}'(0)$ vektörüne ortogonal olduğu sonucunu çıkarın.
3. Bunu $f(x, y) = x^2 + 2y^2$ ve $(\cos t, \sin(t)/\sqrt{2})$ eğrisi için kontrol edin.
:::

::: exercise exr:tot-mean-value {level=3}
$U$ açık ve dışbükey olsun ve $f \colon U \to \mathbb{R}$ fonksiyonu $U$ üzerinde türevlenebilir olsun; her $\mathbf{x} \in U$ için $\lVert \nabla f(\mathbf{x}) \rVert \le M$ olsun.

1. $\mathbf{x}, \mathbf{y} \in U$ için $t \in [0, 1]$ olmak üzere $\varphi(t) = f(\mathbf{x} + t(\mathbf{y} - \mathbf{x}))$ alın. $\varphi'(t) = \nabla f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) \cdot (\mathbf{y} - \mathbf{x})$ olduğunu gösterin.
2. $|f(\mathbf{y}) - f(\mathbf{x})| \le M \lVert \mathbf{y} - \mathbf{x} \rVert$ olduğunu ispatlayın.
3. $U$ dışbükey olmadığında sonucun geçersiz olabileceğini bir örnekle gösterin. $1 < \lVert \mathbf{x} \rVert < 2$ dairesel halkası üzerinde, negatif $x$ ekseninin noktaları çıkarılmış hâlde kutupsal koordinatların $\theta$ açısını deneyin.
:::

::: exercise exr:tot-zero-gradient {level=3}
$U$ açık ve yol bağlantılı olsun ve $f \colon U \to \mathbb{R}$ fonksiyonu türevlenebilir olsun; $U$ üzerinde $\nabla f = \mathbf{0}$ olsun. $f$ fonksiyonunun $U$ üzerinde sabit olduğunu ispatlayın. Küçük yuvarlar üzerinde @exr:tot-mean-value alıştırmasını kullanın; ayrıca iki nokta arasındaki yolu ve $[0, 1]$ aralığının kompaktlığını kullanın.
:::

::: exercise exr:tot-frechet-example {level=4 source=frechet1912}
$(x, y) \ne (0, 0)$ için $f(x, y) = x^3 y / (x^4 + y^2)$ ve $f(0, 0) = 0$ olsun.

1. $f$ fonksiyonunun orijinde sürekli olduğunu gösterin.
2. Her $\mathbf{u}$ için $D_{\mathbf{u}} f(0, 0) = 0$ olduğunu gösterin. Demek ki $\mathbf{u} \mapsto D_{\mathbf{u}} f(0, 0)$ dönüşümü vardır ve doğrusaldır.
3. $f$ fonksiyonunun orijinde türevlenebilir olmadığını gösterin.

Yönlü türevleri var olan ve yöne doğrusal olarak bağlı olan bir dönüşüm Gateaux türevlenebilirdir. Örnek, bunun sürekli bir fonksiyon için bile tam türevden daha zayıf olduğunu gösterir. Fréchet'nin 1912 tarihli makalesi, kısmi türevlerden kurulan diferansiyeli @sec:tot-derivative kısmındaki tanımla karşılaştırır [@frechet1912].
:::
