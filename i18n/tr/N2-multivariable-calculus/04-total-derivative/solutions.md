---
title: Çözümler
source: content/N2-multivariable-calculus/04-total-derivative/solutions.md
source_hash: "153b956c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tot-partial
$f_x = e^x \cos y$ ve $f_y = -e^x \sin y$. Yönlü türev için $\varphi(t) = f(t\cos\theta, t\sin\theta) = e^{t\cos\theta} \cos(t\sin\theta)$ alın. O zaman $\varphi'(t) = \cos\theta \, e^{t\cos\theta} \cos(t\sin\theta) - \sin\theta \, e^{t\cos\theta} \sin(t\sin\theta)$ olur, dolayısıyla $D_{\mathbf{u}} f(0, 0) = \varphi'(0) = \cos\theta$.
:::

::: answer chk:tot-not-enough
$\mathbf{u} = (1, -1)$ için $u_1^2/u_2 = -1$, $\mathbf{u} = (2, 1)$ için $4/1 = 4$ buluruz. $y = 0$ doğrusu üzerinde $g$ fonksiyonu her noktada 0'dır, yani bu doğruya kısıtlaması sabittir ve süreklidir. Yine de $\mathbb{R}^2$ üzerindeki $g$ fonksiyonu orijinde sürekli değildir.
:::

::: answer chk:tot-derivative
$f(1 + h, 2 + k) - f(1, 2) = 2h + 4k + h^2 + k^2$. $T(h, k) = 2h + 4k$ ile hata $h^2 + k^2 = \lVert (h, k) \rVert^2$ olur ve $\lVert (h, k) \rVert$ normuna bölününce 0'a yakınsar. Demek ki $Df(1, 2)(h, k) = 2h + 4k$. $g$ fonksiyonu orijinde sürekli değildir, bu yüzden @prop:differentiable-continuous-rn gereğince orada türevlenebilir değildir.
:::

::: answer chk:tot-jacobian
Satırlar $x + y$, $xy$ ve $e^x$ ifadelerinin kısmi türevleridir: $(1 \;\; 1)$, $(y \;\; x)$ ve $(e^x \;\; 0)$. $(0, 1)$ noktasında matris şöyledir:
$$ \begin{pmatrix} 1 & 1 \\ 1 & 0 \\ 1 & 0 \end{pmatrix} . $$
:::

::: answer chk:tot-c1
$f_x = 2xy\cos(x^2 y) + e^{x - y}$ ve $f_y = x^2 \cos(x^2 y) - e^{x - y}$. İkisi de $\mathbb{R}^2$ üzerinde süreklidir, dolayısıyla $f$ fonksiyonu $C^1$ sınıfındandır ve @thm:c1-implies-differentiable gereğince her noktada türevlenebilirdir. Orijinde $f_x = 1$ ve $f_y = -1$, yani $Df(0, 0)(h, k) = h - k$.
:::

::: answer chk:tot-gradient
$\nabla f = (2x, 4y)$ ve bu, $(1, 0.5)$ noktasında $(2, 2)$ olur. En dik artış yönü $(1, 1)/\sqrt{2}$, en büyük artış hızı ise $\lVert (2, 2) \rVert = 2\sqrt{2}$'dir. $f(1, 0.5) = 1.5$ olduğundan teğet düzlem $z = 1.5 + 2(x - 1) + 2(y - 0.5)$, yani $z = 2x + 2y - 1.5$ olur.
:::

## Alıştırmalar

::: solution exr:tot-partial-practice
1. $f_x = 3x^2 y^2 - 4y$ ve $f_y = 2x^3 y - 4x + 5y^4$.
2. N1'deki zincir kuralıyla $f_x = \dfrac{1}{1 + y^2/x^2} \cdot \Big(-\dfrac{y}{x^2}\Big) = -\dfrac{y}{x^2 + y^2}$ ve $f_y = \dfrac{1}{1 + y^2/x^2} \cdot \dfrac{1}{x} = \dfrac{x}{x^2 + y^2}$.
3. $\partial_1 f = 2xz \, e^{x^2 + y^2}$, $\partial_2 f = 2yz \, e^{x^2 + y^2}$ ve $\partial_3 f = e^{x^2 + y^2}$.
4. $f(\mathbf{x}) = c_1 x_1 + \dots + c_n x_n$, dolayısıyla her noktada $\partial_i f = c_i$.
:::

::: solution exr:tot-gradient-practice
1. $f_x = 2xy + 1/(x + y)$ ve $f_y = x^2 + 1/(x + y)$, yani $\nabla f(1, 1) = (5/2, \, 3/2)$.
2. $(1, 2, 3)$ noktasında $\nabla f = (y + z, \, x + z, \, x + y) = (5, 4, 3)$. Fonksiyon bir polinomdur, dolayısıyla türevlenebilirdir ve @prop:directional-from-gradient önermesi $\mathbf{u} = (1, 1, 1)/\sqrt{3}$ birim vektörüyle uygulanır. Hız $(5 + 4 + 3)/\sqrt{3} = 4\sqrt{3}$ olur.
3. $\nabla f = (3x^2 - 3, \, 2y)$ ve bu vektör ancak ve ancak $(x, y)$ noktası $(1, 0)$ ya da $(-1, 0)$ ise $\mathbf{0}$ olur.
:::

::: solution exr:tot-tangent-plane-practice
1. $f(2, 1) = 3$, $f_x = 2x = 4$ ve $f_y = -2y = -2$. Düzlem $z = 3 + 4(x - 2) - 2(y - 1)$ olur.
2. $f(0, \pi/2) = 1$, $f_x = e^x \sin y = 1$ ve $f_y = e^x \cos y = 0$. Düzlem $z = 1 + x$ olur.
3. $f_x = y$ ve $f_y = x$, dolayısıyla düzlem $z = ab + b(x - a) + a(y - b) = bx + ay - ab$ olur. $(0, 0)$ noktasında bu düzlem $z = 0$'dır. Grafik bu düzlemle $xy = 0$ olan yerde kesişir; bu küme $x$ ekseni ile $y$ ekseninin birleşimidir.
:::

::: solution exr:tot-jacobian-practice
1. $J_{\mathbf{f}} = \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$ ve determinantı $4x^2 + 4y^2$.
2. $J_{\mathbf{f}} = \begin{pmatrix} 1 & 2 & 3 \\ yz & xz & xy \end{pmatrix}$.
3. $J_{\mathbf{f}}(t)$, $(-\sin t, \, \cos t, \, 1)$ sütunudur ve bu, helisin hız vektörüdür.
:::

::: solution exr:tot-polar-spherical
1. @ex:tot-polar-jacobian gereğince
$$ J_{\mathbf{P}}(2, \pi/3) = \begin{pmatrix} 1/2 & -\sqrt{3} \\ \sqrt{3}/2 & 1 \end{pmatrix} , \qquad \mathbf{P}(2, \pi/3) = (1, \sqrt{3}) . $$
$\mathbf{h} = (0.01, 0.02)$ için $J_{\mathbf{P}}\mathbf{h} \approx (-0.02964, \, 0.02866)$ buluruz, dolayısıyla $\mathbf{P}(2.01, \pi/3 + 0.02) \approx (0.97036, \, 1.76071)$. Gerçek değer $(0.96999, \, 1.76046)$'dır.
2. $J_{\mathbf{S}}$ matrisinin sütunları $\rho$, $\varphi$ ve $\theta$'ya göre kısmi türevlerdir:
$$ \partial_\rho \mathbf{S} = (\sin\varphi\cos\theta, \, \sin\varphi\sin\theta, \, \cos\varphi) , \qquad \partial_\varphi \mathbf{S} = (\rho\cos\varphi\cos\theta, \, \rho\cos\varphi\sin\theta, \, -\rho\sin\varphi) , $$
$$ \partial_\theta \mathbf{S} = (-\rho\sin\varphi\sin\theta, \, \rho\sin\varphi\cos\theta, \, 0) . $$
Determinantı üçüncü satır $(\cos\varphi, \, -\rho\sin\varphi, \, 0)$ boyunca açarız. İlk elemanın minörü $\rho^2 \cos\varphi \sin\varphi (\cos^2\theta + \sin^2\theta) = \rho^2 \cos\varphi\sin\varphi$, ikinci elemanın minörü ise $\rho \sin^2\varphi$'dir. Böylece determinant $\cos\varphi \cdot \rho^2 \cos\varphi\sin\varphi + \rho\sin\varphi \cdot \rho\sin^2\varphi = \rho^2 \sin\varphi$ olur.
3. $\partial_\rho \mathbf{S} \cdot \partial_\varphi \mathbf{S} = \rho\sin\varphi\cos\varphi - \rho\cos\varphi\sin\varphi = 0$ ve diğer iki iç çarpım da aynı biçimde sıfırdır, çünkü $\sin\theta\cos\theta$ içeren terimler birbirini götürür. Uzunluklar 1, $\rho$ ve $\rho|\sin\varphi|$'dir. Çarpımları $\rho^2 \sin\varphi$, $0 \le \varphi \le \pi$ için determinantın mutlak değeridir; ortogonal sütunlar için de böyle olması gerekir.
:::

::: solution exr:tot-differentiable-not-c1
1. $|f(\mathbf{h})| \le \lVert \mathbf{h} \rVert^2$, dolayısıyla $|f(\mathbf{h}) - f(\mathbf{0}) - 0| / \lVert \mathbf{h} \rVert \le \lVert \mathbf{h} \rVert \to 0$. Yani @eq:tot-derivative eşitliği $T = 0$ ile sağlanır.
2. $r = \sqrt{x^2 + y^2}$ yazalım; böylece $\partial r / \partial x = x/r$ olur. O zaman şu bulunur:
$$ f_x(x, y) = 2x \sin(1/r) + r^2 \cos(1/r) \cdot \Big(-\frac{1}{r^2}\Big) \cdot \frac{x}{r} = 2x\sin(1/r) - \frac{x}{r}\cos(1/r) . $$
$x > 0$ ve $y = 0$ için bu $2x\sin(1/x) - \cos(1/x)$ olur. $x = 1/(2k\pi)$ noktasında $-1$, $x = 1/((2k + 1)\pi)$ noktasında $1$ değerini alır. İki dizi de 0'a yakınsar, dolayısıyla $f_x(x, 0)$ için $x \to 0^+$ iken limit yoktur.
3. $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ açık kümesinde iki kısmi türev de süreklidir; bunu madde 2'deki formül ve $f_y$ için aynı formül gösterir. Dolayısıyla $f$ orada @thm:c1-implies-differentiable gereğince, $\mathbf{0}$ noktasında ise madde 1 gereğince türevlenebilirdir. Madde 2'ye göre $f_x$ fonksiyonu $\mathbf{0}$'da sürekli değildir, bu yüzden $f$, $\mathbb{R}^2$ üzerinde $C^1$ sınıfından değildir.
:::

::: solution exr:tot-square-root
1. İki eksen üzerinde de $f = 0$'dır, dolayısıyla orijindeki fark bölümleri 0'dır ve $f_x(0, 0) = f_y(0, 0) = 0$. $|xy| \le (x^2 + y^2)/2$ olduğundan $f(x, y) \le \lVert (x, y) \rVert / \sqrt{2}$ olur ve bu 0'a yakınsar.
2. $f$ orijinde türevlenebilir olsaydı, @thm:jacobian-represents-derivative gereğince $Df(0, 0) = 0$ olurdu ve $f(\mathbf{h}) / \lVert \mathbf{h} \rVert$ 0'a yakınsardı. $t \ne 0$ için $\mathbf{h} = (t, t)$ noktasında $f(\mathbf{h}) = |t|$ ve $\lVert \mathbf{h} \rVert = \sqrt{2}\,|t|$ buluruz. Oran her $t$ için $1/\sqrt{2}$'dir, yani 0'a yakınsamaz.
:::

::: solution exr:tot-norm-derivative
1. $\mathbb{R}^n \setminus \{\mathbf{0}\}$ açık kümesinde $f = (x_1^2 + \dots + x_n^2)^{1/2}$ olur ve N1'deki zincir kuralıyla $\partial_i f(\mathbf{x}) = x_i / \lVert \mathbf{x} \rVert$ bulunur. Bu fonksiyonlar orada süreklidir, dolayısıyla $f$, her $\mathbf{a} \ne \mathbf{0}$ noktasında türevlenebilirdir ve $\nabla f(\mathbf{a}) = \mathbf{a} / \lVert \mathbf{a} \rVert$.
2. $\big(f(t\mathbf{e}_i) - f(\mathbf{0})\big)/t = |t|/t$ olur; bu $t > 0$ için $1$, $t < 0$ için $-1$'dir. Limiti yoktur, dolayısıyla $\partial_i f(\mathbf{0})$ yoktur ve @thm:jacobian-represents-derivative gereğince $f$, $\mathbf{0}$'da türevlenebilir değildir.
3. Gradyan, orijinden $\mathbf{a}$'ya doğru uzanan birim vektördür. Yani $f$, orijinden doğrudan uzaklaşırken en hızlı büyür ve hızı 1'dir. $c > 0$ için $\{f = c\}$ düzey kümeleri orijin merkezli $c$ yarıçaplı kürelerdir ve gradyan onlara ortogonaldir.
:::

::: solution exr:tot-product-rule
@eq:tot-remainder gereğince $f(\mathbf{a} + \mathbf{h}) = A + B + C$ ve $g(\mathbf{a} + \mathbf{h}) = A' + B' + C'$ olur; burada $A = f(\mathbf{a})$, $B = Df(\mathbf{a})\mathbf{h}$, $C = \lVert \mathbf{h} \rVert \varepsilon_1(\mathbf{h})$ ve $A'$, $B'$, $C'$ aynı terimlerin $g$ için karşılıklarıdır. Çarpım $AA' + (AB' + BA') + R$ olur, burada
$$ R = BB' + AC' + CA' + BC' + CB' + CC' . $$
$\mathbf{h} \mapsto AB' + BA'$ dönüşümü doğrusaldır. $R / \lVert \mathbf{h} \rVert \to 0$ olduğunu gösteririz. Operatör normlarıyla $|B| \le \lVert Df(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert$ ve $|B'| \le \lVert Dg(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert$. Dolayısıyla $|BB'| / \lVert \mathbf{h} \rVert \le \lVert Df(\mathbf{a}) \rVert \, \lVert Dg(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert \to 0$. Sonra $AC' / \lVert \mathbf{h} \rVert = f(\mathbf{a}) \varepsilon_2(\mathbf{h}) \to 0$ olur ve $CA'$ de benzerdir. $BC'$, $CB'$ ve $CC'$ terimlerinin her biri, $\lVert \mathbf{h} \rVert$, sınırlı bir çarpan ve $\varepsilon_1$ ya da $\varepsilon_2$ çarpımıdır; aynı argüman burada da işe yarar. Bu, $D(fg)(\mathbf{a})$ için formülü verir. Matrisi $f(\mathbf{a}) J_g(\mathbf{a}) + g(\mathbf{a}) J_f(\mathbf{a})$ olur ve bu, gradyan formülünü verir.
:::

::: solution exr:tot-product-lean
Mathlib'de izdüşümlerin türevleri olan `hasFDerivAt_fst` ve `hasFDerivAt_snd` ile çarpım kuralı `HasFDerivAt.mul` bulunur. $c = \mathrm{fst}$ ve $d = \mathrm{snd}$ için çarpım kuralı $c(\mathbf{p}) \, d' + d(\mathbf{p}) \, c' = p_1 \, \mathrm{snd} + p_2 \, \mathrm{fst}$ türevini verir:

```lean
example (p : ℝ × ℝ) :
    HasFDerivAt (fun q : ℝ × ℝ => q.1 * q.2)
      (p.1 • ContinuousLinearMap.snd ℝ ℝ ℝ + p.2 • ContinuousLinearMap.fst ℝ ℝ ℝ) p :=
  hasFDerivAt_fst.mul hasFDerivAt_snd

example (p h : ℝ × ℝ) :
    (p.1 • ContinuousLinearMap.snd ℝ ℝ ℝ + p.2 • ContinuousLinearMap.fst ℝ ℝ ℝ) h
      = p.1 * h.2 + p.2 * h.1 := by
  simp
```

İkinci ifade, sürekli doğrusal dönüşümlerin toplamını ve katlarını açar; `simp` bunu `add_apply`, `smul_apply`, `fst` ve `snd` lemmalarıyla yapar. Sonuç olan $p_1 k + p_2 h$, @ex:tot-derivative-examples örneğindeki türevdir. Bu dönüşümün matrisi $(p_2 \;\; p_1)$ satırıdır ve `Fin n → ℝ` uzayları arasındaki dönüşümler için Mathlib bu tür matrisleri `LinearMap.toMatrix'` ile hesaplar.
:::

::: hint exr:tot-weaker-c1
$f(a + h, b + k) - f(a, b) = \big[f(a + h, b + k) - f(a + h, b)\big] + \big[f(a + h, b) - f(a, b)\big]$ yazın. İlk köşeli parantezde yalnızca $y$ hareket eder, dolayısıyla ortalama değer teoremi $0 < \theta < 1$ için $k \, f_y(a + h, b + \theta k)$ verir ve $f_y$'nin $(a, b)$'deki sürekliliği $f_y(a + h, b + \theta k) - f_y(a, b)$ farkını denetler. İkinci köşeli parantez, @prop:linear-approximation gereğince $h f_x(a, b) + h \, \varepsilon(h)$ olur. İki hatayı toplayın ve $\lVert (h, k) \rVert$ normuna bölün.
:::

::: hint exr:tot-gradient-level
1. $\mathbf{k}(t) = \boldsymbol{\gamma}(t) - \mathbf{a}$ alın. @eq:tot-remainder gereğince $f(\boldsymbol{\gamma}(t)) - f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{k}(t) + \lVert \mathbf{k}(t) \rVert \, \varepsilon(\mathbf{k}(t))$ olur; $\varepsilon(\mathbf{0}) = 0$ olduğundan bu, $\mathbf{k}(t) = \mathbf{0}$ iken de geçerlidir. $t$'ye bölün. $\mathbf{k}(t)/t$ oranı $\boldsymbol{\gamma}'(0)$ vektörüne yakınsar, dolayısıyla $\lVert \mathbf{k}(t) \rVert / |t|$ sınırlı kalır ve $\mathbf{k}(t) \to \mathbf{0}$ olduğundan $\varepsilon(\mathbf{k}(t)) \to 0$ olur.
2. $t \mapsto f(\boldsymbol{\gamma}(t))$ fonksiyonu sabittir.
3. $f(\cos t, \sin(t)/\sqrt{2}) = \cos^2 t + \sin^2 t = 1$. $t = 0$ iken nokta $(1, 0)$'dır, $\nabla f = (2, 0)$ ve $\boldsymbol{\gamma}'(0) = (0, 1/\sqrt{2})$.
:::

::: hint exr:tot-mean-value
1. $\varphi$'nin $t$'deki fark bölümü, $f$'nin $\mathbf{x} + t(\mathbf{y} - \mathbf{x})$ noktasında $\mathbf{y} - \mathbf{x}$ vektörü boyunca fark bölümüdür. @prop:directional-from-gradient önermesini kullanın.
2. Ortalama değer teoremini $\varphi$'ye $[0, 1]$ üzerinde, sonra Cauchy-Schwarz eşitsizliğini uygulayın.
3. $\theta \in (-\pi, \pi)$ açısının gradyanı $(-y, x)/(x^2 + y^2)$'dir ve dairesel halka üzerinde normu $1/\lVert \mathbf{x} \rVert \le 1$'dir. Küçük $\varepsilon > 0$ için $(-1.5, \pm\varepsilon)$ noktalarını karşılaştırın.
:::

::: hint exr:tot-zero-gradient
$U$ içindeki her yuvar üzerinde $f$ sabittir; bu, $M = 0$ ile @exr:tot-mean-value alıştırmasından gelir. $\mathbf{x}$'ten $\mathbf{y}$'ye giden bir $\boldsymbol{\gamma} \colon [0, 1] \to U$ yolu için, her $u \in [0, t]$ olduğunda $f(\boldsymbol{\gamma}(u)) = f(\mathbf{x})$ olacak şekildeki $t$ değerlerinin supremumu $s$ olsun. $\boldsymbol{\gamma}(s)$ çevresinde bir yuvar ve $\boldsymbol{\gamma}$'nın sürekliliğini kullanarak $s = 1$ olduğunu ve bu supremuma ulaşıldığını gösterin.
:::

::: hint exr:tot-frechet-example
1. $|x^3 y| = |x| \cdot |x^2 y| \le |x| \, (x^4 + y^2)/2$.
2. $u_2 \ne 0$ için fark bölümü $t u_1^3 u_2 / (t^2 u_1^4 + u_2^2)$ olur.
3. @prop:tot-directional-linear gereğince tek aday $Df(\mathbf{0}) = 0$'dır. $f(\mathbf{h}) / \lVert \mathbf{h} \rVert$ oranını, $f = x/2$ olan $\mathbf{h} = (x, x^2)$ parabolü üzerinde deneyin.
:::
