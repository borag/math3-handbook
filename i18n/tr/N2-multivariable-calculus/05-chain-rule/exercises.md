---
title: Alıştırmalar
source: content/N2-multivariable-calculus/05-chain-rule/exercises.md
source_hash: "d816686a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:chain-practice {level=1}
1. $f(x, y) = x e^y$ ve $\boldsymbol{\gamma}(t) = (t^2, t^3)$ olsun. @eq:chain-along-curve ile $(f \circ \boldsymbol{\gamma})'(1)$ değerini bulun ve sonucu $f(\boldsymbol{\gamma}(t))$ formülünden kontrol edin.
2. $\mathbf{F}(x, y) = (x + y, \ x - y)$ ve $g(u, v) = u^2 - v^2$ olsun. @thm:jacobian-product ile $\nabla(g \circ \mathbf{F})(1, 2)$ değerini bulun ve sonucu $g(\mathbf{F}(x, y))$ formülünden kontrol edin.
:::

::: exercise exr:chain-jacobian-practice {level=1}
$\mathbf{f}(x, y) = (xy, \ x^2 + y)$ ve $\mathbf{g}(u, v) = (u + v, \ uv, \ v^2)$ olsun. $J_{\mathbf{g} \circ \mathbf{f}}(1, 1)$ matrisini iki matrisin çarpımı olarak bulun. Her matrisin boyutunu söyleyin.
:::

::: exercise exr:chain-tree-practice {level=1}
$z = e^x \sin y$ olsun; burada $x = st$ ve $y = s + t$. Değişkenlerin ağacını çizin ve $(s, t) = (0, \pi/2)$ noktasında $\partial z / \partial s$ ile $\partial z / \partial t$ değerlerini bulun.
:::

::: exercise exr:chain-homogeneous-practice {level=1}
Hangi fonksiyonların homojen olduğuna ve derecelerine karar verin. Homojen olanlar için @eq:chain-euler eşitliğini kontrol edin.

1. $\mathbb{R}^2$ üzerinde $x^2 y - 4y^3$.
2. $\mathbb{R}^3$ üzerinde $(x^2 + y^2 + z^2)^{3/2}$.
3. $x + y > 0$ yarı düzleminde $(x - y)/(x + y)$.
4. $\mathbb{R}^2$ üzerinde $x^2 + y$.
:::

::: exercise exr:chain-coordinates-practice {level=1}
1. $(1, 1, \sqrt 2)$ noktasının silindirik ve küresel koordinatlarını bulun.
2. Küresel koordinatları $\rho = 2$, $\varphi = \pi/3$, $\theta = \pi/2$ olan noktayı bulun.
3. @eq:chain-cylindrical içindeki $\det J_{\mathbf{C}}$ değerini son satıra göre açarak hesaplayın.
:::

::: exercise exr:chain-transport {level=2}
$c$ bir sayı olsun. Taşınım denklemi, $\mathbb{R}^2$ üzerinde tanımlı bir $u(x, t)$ fonksiyonu için $\dfrac{\partial u}{\partial t} + c \, \dfrac{\partial u}{\partial x} = 0$ denklemidir.

1. $F \colon \mathbb{R} \to \mathbb{R}$ türevlenebilir olsun. $u(x, t) = F(x - ct)$ fonksiyonunun denklemi sağladığını gösterin.
2. $u$ türevlenebilir bir çözüm olsun ve $w(\xi, t) = u(\xi + ct, t)$ olsun. $\partial w / \partial t = 0$ olduğunu gösterin ve $u(x, t) = u(x - ct, 0)$ sonucunu çıkarın. Yani her çözüm, $c$ hızıyla ilerleyen, biçimi değişmeyen bir dalgadır.
:::

::: exercise exr:chain-polar-laplacian {level=2}
$u(x, y)$ fonksiyonunun $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde sürekli ikinci kısmi türevleri olsun (kısmi türevlerinin kısmi türevleri; bunları Bölüm 6 inceler) ve $v(r, \theta) = u(r\cos\theta, r\sin\theta)$ olsun.

1. @eq:chain-polar-partials denklemlerini $u_x$ ve $u_y$ için çözün: $u_x = \cos\theta \, v_r - \frac{\sin\theta}{r} v_\theta$ ve $u_y = \sin\theta \, v_r + \frac{\cos\theta}{r} v_\theta$ olduğunu gösterin.
2. Birinci formülü $u$ yerine $u_x$ için, ikinci formülü $u_y$ için uygulayın ve şunu çıkarın:
$$ \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} = \frac{\partial^2 v}{\partial r^2} + \frac{1}{r} \frac{\partial v}{\partial r} + \frac{1}{r^2} \frac{\partial^2 v}{\partial \theta^2} . $$
3. Formülü $u = x^2 + y^2$ ve $u = \ln(x^2 + y^2)$ için kontrol edin.
:::

::: exercise exr:chain-euler-second {level=2}
$f$, açık bir koni üzerinde $k$ dereceli homojen olsun ve sürekli ikinci kısmi türevleri bulunsun. @eq:chain-euler eşitliğini $\mathbf{x} \mapsto \mathbf{x} \cdot \nabla f(\mathbf{x})$ fonksiyonuna uygulayın ya da $f(t\mathbf{x}) = t^k f(\mathbf{x})$ eşitliğinin $t$'ye göre iki kez türevini alın ve şunu gösterin:
$$ \sum_{i=1}^{n} \sum_{j=1}^{n} x_i x_j \frac{\partial^2 f}{\partial x_i \partial x_j}(\mathbf{x}) = k(k - 1) f(\mathbf{x}) . $$
Bunu $f(x, y) = x^3 - 3xy^2$ için $(1, 1)$ noktasında kontrol edin.
:::

::: exercise exr:chain-inverse-polar {level=2}
$x > 0$ sağ yarı düzleminde kutupsal koordinatlar $r = \sqrt{x^2 + y^2}$ ve $\theta = \arctan(y/x)$ ile verilir.

1. @eq:chain-polar-jacobian matrisinin tersini alın ve $\partial r / \partial x$, $\partial r / \partial y$, $\partial \theta / \partial x$ ile $\partial \theta / \partial y$ değerlerini $r$ ve $\theta$ cinsinden okuyun.
2. Dört sonucu, $r$ ve $\theta$ formüllerinin türevini alarak kontrol edin.
3. $\partial r / \partial x = \cos\theta$ olduğunu, $\partial x / \partial r = \cos\theta$ olduğunu, ama $\partial \theta / \partial x \ne 1 / (\partial x / \partial \theta)$ olduğunu not edin. Kısmi türevlerin tersinin neden tek tek alınamadığını açıklayın.
:::

::: exercise exr:chain-level-tangent {level=2}
$f(x, y) = x^2 + xy + y^2$ olsun.

1. @prop:chain-gradient-level-set ile $\nabla f(1, 1)$ vektörünü ve $f = 3$ düzey eğrisinin $(1, 1)$ noktasındaki bir teğet vektörünü bulun.
2. @eq:chain-implicit ile düzey eğrisinin $(1, 1)$ noktasındaki $dy/dx$ eğimini bulun ve teğet doğrusunun denklemini yazın.
3. $f = 3$ düzey eğrisinin hangi noktalarında teğet düşeydir?
:::

::: exercise exr:chain-little-o {level=3}
N1'deki gibi (@def:little-o-at-point), $\mathbf{h} \to \mathbf{0}$ iken $\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$ ise $\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$ yazın.

1. $T$ doğrusal olsun. $\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$ ise $T\mathbf{r}(\mathbf{h}) = o(\lVert \mathbf{h} \rVert)$ olduğunu ispatlayın.
2. $\mathbf{s}(\mathbf{0}) = \mathbf{0}$ olmak üzere $\mathbf{s}(\mathbf{k}) = o(\lVert \mathbf{k} \rVert)$ olsun ve $\mathbf{k}(\mathbf{h})$, $\mathbf{0}$ yakınında $\lVert \mathbf{k}(\mathbf{h}) \rVert \le C \lVert \mathbf{h} \rVert$ koşulunu sağlasın. $\mathbf{s}(\mathbf{k}(\mathbf{h})) = o(\lVert \mathbf{h} \rVert)$ olduğunu ispatlayın.
3. $o(\lVert \mathbf{h} \rVert)$ olan iki fonksiyonun toplamının da $o(\lVert \mathbf{h} \rVert)$ olduğunu ispatlayın ve @thm:chain-rule-rn teoreminin ispatını 1. ve 2. maddeleri kullanarak birkaç satırda yazın.
:::

::: exercise exr:chain-mvt-curves {level=3}
$\mathbf{f} \colon [a, b] \to \mathbb{R}^m$ sürekli olsun ve $(a, b)$ üzerinde türevlenebilir olsun.

1. $\lVert \mathbf{f}(b) - \mathbf{f}(a) \rVert \le \lVert \mathbf{f}'(c) \rVert \, (b - a)$ koşulunu sağlayan bir $c \in (a, b)$ bulunduğunu ispatlayın.
2. $[0, \pi]$ üzerinde $\mathbf{f}(t) = (\cos t, \sin t)$ için, 1. maddedeki eşitsizliğin her $c$ için kesin olduğunu gösterin.
3. $[0, 1]$ üzerinde $\mathbf{f}(t) = (t, t^2)$ için, 1. maddedeki eşitsizliğin geçerli olduğu bütün $c$ değerlerini bulun.
:::

::: exercise exr:chain-partial-x-zero {level=3}
$U = \mathbb{R}^2 \setminus \{(0, y) : y \ge 0\}$, yani bir yarı doğrusu çıkarılmış düzlem olsun. $x > 0$ ve $y > 0$ ise $f(x, y) = y^2$, $U$'nun diğer noktalarında ise $f(x, y) = 0$ olsun.

1. $U$'nun açık ve yol bağlantılı olduğunu ispatlayın.
2. $f$'nin $U$ üzerinde türevlenebilir olduğunu ve $U$'nun her noktasında $\partial f / \partial x = 0$ olduğunu ispatlayın.
3. $f(1, 1) \ne f(-1, 1)$ olduğunu gösterin. Yani yol bağlantılı bir açık küme üzerinde $\partial f / \partial x = 0$ olmasına rağmen $f$ yalnızca $y$'nin fonksiyonu değildir.
4. $U$ dışbükey ise ya da $U$ her yatay doğruyla bir aralıkta kesişiyorsa, $U$ üzerinde $\partial f / \partial x = 0$ olmasının $f(x, y)$'nin yalnızca $y$'ye bağlı olduğunu gerçekten gerektirdiğini ispatlayın.
:::

::: exercise exr:chain-homogeneous-linear {level=3}
1. $f \colon \mathbb{R}^n \to \mathbb{R}$, 1 dereceli homojen olsun. $f(\mathbf{0}) = 0$ olduğunu gösterin. $f$, $\mathbf{0}$ noktasında türevlenebilir ise her $\mathbf{x}$ için $f(\mathbf{x}) = \nabla f(\mathbf{0}) \cdot \mathbf{x}$ olduğunu, yani $f$'nin doğrusal olduğunu ispatlayın.
2. $(x, y) \ne (0, 0)$ için $f(x, y) = x^3 / (x^2 + y^2)$ ve $f(0, 0) = 0$ olsun. $f$'nin 1 dereceli homojen olduğunu ve orijinde her yönde yönlü türevi bulunduğunu gösterin; 1. maddeden $f$'nin orijinde türevlenebilir olmadığını çıkarın.
:::

::: exercise exr:chain-hadamard {level=4 source=hadamard1906}
Her noktada tersinir Jacobi matrisi olan bir dönüşümün bire bir olması gerekmez. Hadamard, böyle bir dönüşümü bire bir ve örten yapan bir koşul buldu.

1. $\mathbf{F}(x, y) = (e^x \cos y, \ e^x \sin y)$ olsun. Her $(x, y)$ için $\det J_{\mathbf{F}}(x, y) = e^{2x} > 0$ olduğunu ve $\mathbf{F}$'nin bire bir olmadığını gösterin.
2. $\mathbf{F} \colon \mathbb{R}^n \to \mathbb{R}^n$ türevlenebilir olsun ve her $\mathbf{x}$ için $\lVert D\mathbf{F}(\mathbf{x}) - I \rVert \le \tfrac12$ olsun. @cor:chain-convex-lipschitz sonucunu $\mathbf{G}(\mathbf{x}) = \mathbf{F}(\mathbf{x}) - \mathbf{x}$ fonksiyonuna uygulayın ve $\lVert \mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) \rVert \ge \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$ olduğunu ispatlayın. $\mathbf{F}$'nin bire bir olduğunu çıkarın.
3. Hadamard teoremi şöyle der: $\mathbf{F} \colon \mathbb{R}^n \to \mathbb{R}^n$, $C^1$ sınıfındaysa, her $\mathbf{x}$ için $J_{\mathbf{F}}(\mathbf{x})$ tersinirse ve her $\mathbf{x}$ için $\lVert J_{\mathbf{F}}(\mathbf{x})^{-1} \rVert \le M$ ise $\mathbf{F}$, $\mathbb{R}^n$'den $\mathbb{R}^n$'ye bire bir ve örten bir dönüşümdür. 1. maddedeki dönüşümün bu sınırı sağlamadığını gösterin.
4. Hadamard teoremini $n = 1$ için ispatlayın.
:::

## Konuşalım

- Zincir kuralı, doğrusal dönüşümleri dönüşümlerin kendisiyle aynı sırada bileştirir. $J_{\mathbf{g}} J_{\mathbf{f}}$ matris çarpımında neden $J_{\mathbf{f}}$ sağdadır?
- $\partial z / \partial x$ klasik gösterimi bir fonksiyonu değil, bir niceliği adlandırır. Bu ne zaman işe yarar, ne zaman hangi değişkenlerin sabit kaldığını gizler?
- Ortalama değer teoremi gerçek değerli fonksiyonlar için bir eşitlik olarak, $\mathbb{R}^2$'ye giden dönüşümler için ise yalnızca bir eşitsizlik olarak geçerlidir. N1'deki ispatın hangi kısmı gerçek sayıların sıralamasını kullanır?
- Euler özdeşliği, ışınlar boyunca bir özelliği (homojenlik) her noktadaki bir özellikle (bir diferansiyel denklem) ilişkilendirir. Türevi her noktada bir koşulu sağladığı için bir kümenin tamamında geçerli olan başka özellikler düşünebiliyor musunuz?
