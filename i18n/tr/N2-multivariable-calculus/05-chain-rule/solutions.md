---
title: Çözümler
source: content/N2-multivariable-calculus/05-chain-rule/solutions.md
source_hash: "0f24230b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chain-rule
1. $g(\boldsymbol{\gamma}(t)) = t \cdot t^2 = t^3$ olduğundan 1 noktasındaki türev 3'tür. Zincir kuralıyla: $\nabla g(x, y) = (y, x)$, dolayısıyla $\nabla g(1, 1) = (1, 1)$ ve $\boldsymbol{\gamma}'(1) = (1, 2)$ olur. İç çarpım $1 + 2 = 3$'tür.
2. $\mathbf{g}(\mathbf{b} + \mathbf{k})$ için verilen formül $\mathbf{k} = \mathbf{0}$ noktasında $\mathbf{s}(\mathbf{0}) = \mathbf{0}$ verir, bu yüzden sınırın iki tarafı da 0'dır.
:::

::: answer chk:chain-matrices
1. $J_{\mathbf{f}}$ matrisi $2 \times 3$, $J_{\mathbf{g}}$ matrisi $4 \times 2$, $J_{\mathbf{g} \circ \mathbf{f}}$ matrisi $4 \times 3$ boyutundadır.
2. $J_{\mathbf{f}} = \begin{bmatrix} 2x & -2y \\ 2y & 2x \end{bmatrix}$, yani $\det J_{\mathbf{f}}(x, y) = 4(x^2 + y^2)$. $\mathbf{f}(1, 1) = (0, 2)$ olduğundan @eq:chain-det gereğince $\det J_{\mathbf{f} \circ \mathbf{f}}(1, 1) = \det J_{\mathbf{f}}(0, 2) \cdot \det J_{\mathbf{f}}(1, 1) = 16 \cdot 8 = 128$ olur.
:::

::: answer chk:chain-classical
1. $\partial z / \partial s = y \cdot 2s + x \cdot 1 = 2s(s + t) + s^2$ olur ve bu değer $(1, 1)$ noktasında 5'tir. Doğrudan: $z = s^3 + s^2 t$ ve $\partial z / \partial s = 3s^2 + 2st = 5$.
2. $F = x^3 + y^3 - 9$ ile $(1, 2)$ noktasında $F_x = 3x^2 = 3$ ve $F_y = 3y^2 = 12$ olur, yani eğim $-3/12 = -1/4$'tür.
:::

::: answer chk:chain-mvt
1. $D\mathbf{f}(x, y)(h, k) = (h \cos x, \ -\tfrac12 k \sin y)$ ve normunun karesi $h^2 \cos^2 x + \tfrac14 k^2 \sin^2 y \le h^2 + k^2$ olur. Yani $\lVert D\mathbf{f}(x, y) \rVert \le 1$ ve $\mathbb{R}^2$ dışbükey olduğundan @cor:chain-convex-lipschitz gereğince $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le \lVert \mathbf{x} - \mathbf{y} \rVert$ olur.
2. $\mathbf{a}$ ve $\mathbf{b}$ noktalarının orijine uzaklığı aynıdır: $r \approx 1.5008$. $\mathbf{a}$ noktasından başlayarak yarıçapı $r$ olan çember boyunca saat yönünün tersinde $\mathbf{b}$ noktasına gidin. Yayın açısı $2\pi - 0.067$ olduğundan uzunluğu yaklaşık $1.5008 \times 6.217 \approx 9.33$'tür.
:::

::: answer chk:chain-homogeneous
1. $f(tx, ty) = \sqrt{t^4(x^4 + y^4)} = t^2 f(x, y)$, yani derece 2'dir. $(1, 1)$ noktasında $f = \sqrt 2$ ve $f_x = 2x^3 / \sqrt{x^4 + y^4} = \sqrt 2 = f_y$ olur, bu yüzden $x f_x + y f_y = 2\sqrt 2 = 2f$.
2. $k = 0$ için @eq:chain-euler, $\mathbf{x} \cdot \nabla f(\mathbf{x}) = 0$ biçimini alır. $f$'nin $\mathbf{x}$ noktasından geçen ışın boyunca türevi 0'dır; ışın üzerinde sabit olan bir fonksiyon için de böyle olması gerekir.
:::

::: answer chk:chain-coordinates
1. $(-1, \sqrt 3)$ için: $r = 2$ ve $\theta = 2\pi/3$. $(0, 1, 1)$ için: $\rho = \sqrt 2$, $\cos\varphi = 1/\sqrt 2$ olduğundan $\varphi = \pi/4$ ve $\theta = \pi/2$.
2. $v = r\cos\theta$ olduğundan $v_r = \cos\theta$ ve $v_\theta = -r\sin\theta$. O zaman $v_r^2 + v_\theta^2 / r^2 = \cos^2\theta + \sin^2\theta = 1 = \lVert (1, 0) \rVert^2 = \lVert \nabla u \rVert^2$.
:::

## Alıştırmalar

::: solution exr:chain-practice
1. $\nabla f = (e^y, \ x e^y)$, $\boldsymbol{\gamma}(1) = (1, 1)$ ve $\boldsymbol{\gamma}'(1) = (2, 3)$. Böylece $(f \circ \boldsymbol{\gamma})'(1) = 2e + 3e = 5e$. Doğrudan: $f(\boldsymbol{\gamma}(t)) = t^2 e^{t^3}$ ve türevi $(2t + 3t^4) e^{t^3}$ olur; bu da $t = 1$ için $5e$'dir.
2. $\mathbf{F}(1, 2) = (3, -1)$ ve $J_g(3, -1) = \begin{bmatrix} 2u & -2v \end{bmatrix} = \begin{bmatrix} 6 & 2 \end{bmatrix}$. $J_{\mathbf{F}} = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ ile çarpım $\begin{bmatrix} 8 & 4 \end{bmatrix}$ olur. Doğrudan: $g(\mathbf{F}(x, y)) = (x + y)^2 - (x - y)^2 = 4xy$ ve gradyanı $(1, 2)$ noktasında $(4y, 4x) = (8, 4)$'tür.
:::

::: solution exr:chain-jacobian-practice
$\mathbf{f}(1, 1) = (1, 2)$. Matrisler şöyledir:
$$ J_{\mathbf{g}}(1, 2) J_{\mathbf{f}}(1, 1) = \begin{bmatrix} 1 & 1 \\ v & u \\ 0 & 2v \end{bmatrix} \begin{bmatrix} y & x \\ 2x & 1 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 2 & 1 \\ 0 & 4 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 2 & 1 \end{bmatrix} = \begin{bmatrix} 3 & 2 \\ 4 & 3 \\ 8 & 4 \end{bmatrix} , $$
ve bu matrislerin boyutları $3 \times 2$, $2 \times 2$ ve $3 \times 2$'dir. Kontrol için: $\mathbf{g}(\mathbf{f}(x, y)) = \big( xy + x^2 + y, \ x^3 y + x y^2, \ (x^2 + y)^2 \big)$ ve kısmi türevleri $(1, 1)$ noktasında $(3, 2)$, $(4, 3)$ ve $(8, 4)$'tür.
:::

::: solution exr:chain-tree-practice
Ağacın en üstünde $z$, onun altında $x$ ve $y$, $x$ ile $y$'nin her birinin altında da $s$ ve $t$ vardır. $(s, t) = (0, \pi/2)$ noktasında $x = 0$ ve $y = \pi/2$ olur, yani $z_x = e^x \sin y = 1$ ve $z_y = e^x \cos y = 0$. $x_s = t$, $x_t = s$ ve $y_s = y_t = 1$ olduğundan şunu buluruz:
$$ \frac{\partial z}{\partial s} = 1 \cdot \frac{\pi}{2} + 0 \cdot 1 = \frac{\pi}{2}, \qquad \frac{\partial z}{\partial t} = 1 \cdot 0 + 0 \cdot 1 = 0 . $$
:::

::: solution exr:chain-homogeneous-practice
1. Derece 3. $x(2xy) + y(x^2 - 12y^2) = 3x^2 y - 12 y^3 = 3f$.
2. Derece 3. Gradyan $3(x^2 + y^2 + z^2)^{1/2} (x, y, z)$ olur ve $(x, y, z)$ ile iç çarpımı $3(x^2 + y^2 + z^2)^{3/2} = 3f$ eder.
3. Derece 0. $f_x = 2y/(x + y)^2$ ve $f_y = -2x/(x + y)^2$, yani $x f_x + y f_y = 0$.
4. Homojen değil: $y$ ekseni üzerinde $f(0, t) = t$ değeri $t^1$ gibi büyür, $x$ ekseni üzerinde ise $f(t, 0) = t^2$ değeri $t^2$ gibi büyür.
:::

::: solution exr:chain-coordinates-practice
1. Silindirik: $r = \sqrt 2$, $\theta = \pi/4$, $z = \sqrt 2$. Küresel: $\rho = \sqrt{1 + 1 + 2} = 2$, $\cos\varphi = \sqrt 2 / 2$ olduğundan $\varphi = \pi/4$ ve $\theta = \pi/4$.
2. $\big( 2 \sin\tfrac{\pi}{3} \cos\tfrac{\pi}{2}, \ 2 \sin\tfrac{\pi}{3} \sin\tfrac{\pi}{2}, \ 2 \cos\tfrac{\pi}{3} \big) = (0, \sqrt 3, 1)$.
3. Son satır $(0, 0, 1)$ olduğundan determinant $1 \cdot \det \begin{bmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{bmatrix} = r$ olur.
:::

::: solution exr:chain-transport
1. Zincir kuralıyla, $u_t = -c F'(x - ct)$ ve $u_x = F'(x - ct)$ olur, yani $u_t + c u_x = 0$.
2. Zincir kuralıyla, $w_t = u_x(\xi + ct, t) \cdot c + u_t(\xi + ct, t) = 0$. Sabit bir $\xi$ için $t \mapsto w(\xi, t)$ fonksiyonunun türevi $\mathbb{R}$ üzerinde sıfırdır, bu yüzden @prop:zero-derivative-constant gereğince sabittir ve $w(\xi, t) = w(\xi, 0) = u(\xi, 0)$ olur. $\xi = x - ct$ ile bu, $u(x, t) = u(x - ct, 0)$ biçiminde okunur.
:::

::: solution exr:chain-polar-laplacian
1. Matrislerle $\begin{bmatrix} v_r & v_\theta \end{bmatrix} = \begin{bmatrix} u_x & u_y \end{bmatrix} J_{\mathbf{P}}$ olur, dolayısıyla $\begin{bmatrix} u_x & u_y \end{bmatrix} = \begin{bmatrix} v_r & v_\theta \end{bmatrix} J_{\mathbf{P}}^{-1}$ olur; burada ters matris şudur:
$$ J_{\mathbf{P}}^{-1} = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta / r & \cos\theta / r \end{bmatrix} . $$
İki sütun iki formülü verir.
2. $W = \cos\theta \, v_r - \frac{\sin\theta}{r} v_\theta$ olsun; bu, $u_x$ fonksiyonunun kutupsal koordinatlardaki hâlidir. O zaman $u_{xx} = \cos\theta \, W_r - \frac{\sin\theta}{r} W_\theta$ olur; burada türevler şunlardır:
$$ W_r = \cos\theta \, v_{rr} + \frac{\sin\theta}{r^2} v_\theta - \frac{\sin\theta}{r} v_{\theta r}, \qquad W_\theta = -\sin\theta \, v_r + \cos\theta \, v_{r\theta} - \frac{\cos\theta}{r} v_\theta - \frac{\sin\theta}{r} v_{\theta\theta} . $$
Böylece şunu buluruz:
$$ u_{xx} = \cos^2\theta \, v_{rr} + \frac{\sin^2\theta}{r} v_r + \frac{\sin^2\theta}{r^2} v_{\theta\theta} + \frac{2 \sin\theta\cos\theta}{r^2} v_\theta - \frac{\sin\theta\cos\theta}{r} (v_{r\theta} + v_{\theta r}) . $$
$u_y$ ile aynı adımlar şunu verir:
$$ u_{yy} = \sin^2\theta \, v_{rr} + \frac{\cos^2\theta}{r} v_r + \frac{\cos^2\theta}{r^2} v_{\theta\theta} - \frac{2 \sin\theta\cos\theta}{r^2} v_\theta + \frac{\sin\theta\cos\theta}{r} (v_{r\theta} + v_{\theta r}) . $$
Toplamda karışık terimler sadeleşir ve $\cos^2\theta + \sin^2\theta = 1$ formülü verir.
3. $u = x^2 + y^2$ için $v = r^2$ olur ve sağ taraf $2 + 2 + 0 = 4 = u_{xx} + u_{yy}$ eder. $u = \ln(x^2 + y^2)$ için $v = 2\ln r$ olur ve sağ taraf $-2/r^2 + 2/r^2 = 0$ eder. Doğrudan: $u_{xx} = 2(y^2 - x^2)/(x^2 + y^2)^2$ ve $u_{yy} = 2(x^2 - y^2)/(x^2 + y^2)^2$ olur, toplamları 0'dır.
:::

::: solution exr:chain-euler-second
$\varphi(t) = f(t\mathbf{x}) = t^k f(\mathbf{x})$ olsun. @eq:chain-along-curve gereğince $\varphi'(t) = \sum_i x_i \, \partial_i f(t\mathbf{x})$. Her $\partial_i f$ fonksiyonunun sürekli kısmi türevleri vardır, bu yüzden türevlenebilirdir (@thm:c1-implies-differentiable) ve zincir kuralı yine uygulanınca $\varphi''(t) = \sum_i \sum_j x_i x_j \, \partial_j \partial_i f(t\mathbf{x})$ olur. Öbür yandan $\varphi''(t) = k(k - 1) t^{k-2} f(\mathbf{x})$ olur. $t = 1$ alın.

$f = x^3 - 3xy^2$ için: $f_{xx} = 6x$, $f_{xy} = f_{yx} = -6y$ ve $f_{yy} = -6x$. $(1, 1)$ noktasında toplam $6 - 6 - 6 - 6 = -12$ olur ve $k(k - 1) f = 6 \cdot (-2) = -12$.
:::

::: solution exr:chain-inverse-polar
1. Ters matris @exr:chain-polar-laplacian alıştırmasının çözümündedir. Satırları $r$ ve $\theta$ fonksiyonlarının gradyanlarıdır: $\partial r / \partial x = \cos\theta$, $\partial r / \partial y = \sin\theta$, $\partial \theta / \partial x = -\sin\theta / r$ ve $\partial \theta / \partial y = \cos\theta / r$.
2. $r_x = x/r = \cos\theta$ ve $r_y = y/r = \sin\theta$. $\theta = \arctan(y/x)$ için $\theta_x = \dfrac{-y/x^2}{1 + y^2/x^2} = -\dfrac{y}{x^2 + y^2} = -\dfrac{\sin\theta}{r}$ ve $\theta_y = \dfrac{x}{x^2 + y^2} = \dfrac{\cos\theta}{r}$.
3. $\partial x / \partial \theta = -r\sin\theta$ olduğundan $1/(\partial x / \partial \theta) = -1/(r\sin\theta)$ olur ve bu, $\sin^2\theta = 1$ olmadıkça $\partial\theta / \partial x = -\sin\theta / r$ değerinden farklıdır. $\partial \theta / \partial x$ türevi $y$'yi sabit tutar, $\partial x / \partial \theta$ türevi ise $r$'yi sabit tutar: bunlar farklı eğriler boyunca değişimi anlatır. Jacobi matrisleri bir bütün olarak terslenir, eleman eleman değil.
:::

::: solution exr:chain-level-tangent
1. $(1, 1)$ noktasında $\nabla f = (2x + y, \ x + 2y) = (3, 3)$. Bir teğet vektör ona ortogonaldir, örneğin $(1, -1)$.
2. Eğim $-f_x / f_y = -1$ ve teğet doğru $y - 1 = -(x - 1)$, yani $x + y = 2$.
3. Teğet, $f_y = 0$ ve $f_x \ne 0$ olan noktalarda düşeydir. $x + 2y = 0$ denkleminden $x = -2y$ bulunur ve $f = 4y^2 - 2y^2 + y^2 = 3y^2 = 3$ ifadesi $y = \pm 1$ verir. Noktalar $(-2, 1)$ ve $(2, -1)$'dir; bu noktalarda $f_x = \mp 3 \ne 0$.
:::

::: solution exr:chain-little-o
1. @eq:rn-operator-inequality gereğince $\lVert T\mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \le \lVert T \rVert \, \lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$.
2. $\varepsilon > 0$ olsun ve $\lVert \mathbf{k} \rVert < \eta$ için $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$ olacak şekilde bir $\eta > 0$ seçin; bu $\mathbf{k} = \mathbf{0}$ için de geçerlidir. $\mathbf{k}(\mathbf{h})$ üzerindeki sınır $\lVert \mathbf{h} \rVert < \delta_1$ için geçerliyse, $\lVert \mathbf{h} \rVert < \min(\delta_1, \eta / C)$ için $\lVert \mathbf{k}(\mathbf{h}) \rVert < \eta$ ve $\lVert \mathbf{s}(\mathbf{k}(\mathbf{h})) \rVert \le \varepsilon C \lVert \mathbf{h} \rVert$ olur.
3. Böyle iki fonksiyonun toplamı, üçgen eşitsizliğiyle $o(\lVert \mathbf{h} \rVert)$ olur. @thm:chain-rule-rn teoreminin ispatındaki gösterimle $\mathbf{g}(\mathbf{f}(\mathbf{a} + \mathbf{h})) = \mathbf{g}(\mathbf{b}) + BA\mathbf{h} + B\mathbf{r}(\mathbf{h}) + \mathbf{s}(\mathbf{k}(\mathbf{h}))$. $B\mathbf{r}(\mathbf{h})$ terimi 1. madde gereğince $o(\lVert \mathbf{h} \rVert)$'dir. $\mathbf{0}$ yakınında $\lVert \mathbf{k}(\mathbf{h}) \rVert \le (\lVert A \rVert + 1) \lVert \mathbf{h} \rVert$ olduğundan $\mathbf{s}(\mathbf{k}(\mathbf{h}))$ terimi 2. madde gereğince $o(\lVert \mathbf{h} \rVert)$'dir. Toplamları $o(\lVert \mathbf{h} \rVert)$ olur, yani türev $BA$'dır.
:::

::: solution exr:chain-mvt-curves
1. $\mathbf{v} = \mathbf{f}(b) - \mathbf{f}(a)$ olsun; $\mathbf{v} = \mathbf{0}$ ise her $c$ işe yarar. Değilse $\varphi(t) = \mathbf{v} \cdot \mathbf{f}(t)$ fonksiyonu $[a, b]$ üzerinde süreklidir ve $(a, b)$ üzerinde türevlenebilirdir, türevi $\varphi' = \mathbf{v} \cdot \mathbf{f}'$ olur. @thm:mean-value gereğince $\lVert \mathbf{v} \rVert^2 = \varphi(b) - \varphi(a) = \mathbf{v} \cdot \mathbf{f}'(c) (b - a) \le \lVert \mathbf{v} \rVert \, \lVert \mathbf{f}'(c) \rVert (b - a)$ olacak şekilde bir $c$ vardır. $\lVert \mathbf{v} \rVert$'ye bölün.
2. $\lVert \mathbf{f}(\pi) - \mathbf{f}(0) \rVert = \lVert (-2, 0) \rVert = 2$ iken her $c$ için $\lVert \mathbf{f}'(c) \rVert \pi = \pi > 2$.
3. $\lVert \mathbf{f}(1) - \mathbf{f}(0) \rVert = \sqrt 2$ ve $\lVert \mathbf{f}'(c) \rVert = \sqrt{1 + 4c^2}$. $\sqrt 2 \le \sqrt{1 + 4c^2}$ eşitsizliği $c \ge 1/2$ için geçerlidir, yani 1. maddedeki $c$ sayıları $[1/2, 1)$ aralığındakilerdir.
:::

::: solution exr:chain-partial-x-zero
1. Çıkarılan yarı doğru, $\{x = 0\}$ ve $\{y \ge 0\}$ kapalı kümelerinin kesişimidir, bu yüzden kapalıdır ve $U$ açıktır. $U$'nun $y < 0$ olan her $(x, y)$ noktası, üzerinde $y < 0$ olan bir doğru parçasıyla $(0, -1)$ noktasına bağlanır. $x \ne 0$ olan her nokta, üzerinde $x \ne 0$ olan dikey bir doğru parçasıyla $(x, -1)$ noktasına, oradan da $(0, -1)$ noktasına bağlanır. Yani $U$ yol bağlantılıdır.
2. $x > 0$ ve $y > 0$ olan bir noktanın yakınında $f = y^2$. $x < 0$ ya da $y < 0$ olan bir noktanın yakınında $f = 0$. $x > 0$ olan bir $(x, 0)$ noktasının yakınında $f(x, y) = \max(y, 0)^2$ olur; $\max(y, 0)^2 \le y^2$ olduğundan bu fonksiyon $y = 0$ için türevlenebilirdir ve türevi 0'dır. Her durumda $f$, noktanın yakınında $x$'e bağlı değildir, bu yüzden $\partial f / \partial x = 0$.
3. $f(1, 1) = 1$ ve $f(-1, 1) = 0$.
4. $U$, $y$ yüksekliğindeki doğruyla bir aralıkta kesişiyorsa, bu aralık üzerinde $x \mapsto f(x, y)$ fonksiyonunun türevi sıfırdır, bu yüzden bu fonksiyon @prop:zero-derivative-constant gereğince sabittir. Dışbükey bir küme her doğruyla, doğrunun dışbükey bir alt kümesinde, yani bir aralıkta kesişir.
:::

::: solution exr:chain-homogeneous-linear
1. $f(\mathbf{0}) = f(2 \cdot \mathbf{0}) = 2 f(\mathbf{0})$, yani $f(\mathbf{0}) = 0$. $\mathbf{x} \ne \mathbf{0}$ ve $t > 0$ olsun. O zaman $f(\mathbf{x}) = f(t\mathbf{x}) / t = \nabla f(\mathbf{0}) \cdot \mathbf{x} + r(t\mathbf{x}) / t$ olur; burada $r$, $\mathbf{0}$ noktasındaki kalandır. $t \to 0^+$ iken $|r(t\mathbf{x})| / t = \lVert \mathbf{x} \rVert \, |r(t\mathbf{x})| / \lVert t\mathbf{x} \rVert \to 0$ olur, bu yüzden $f(\mathbf{x}) = \nabla f(\mathbf{0}) \cdot \mathbf{x}$.
2. $f(tx, ty) = t^3 x^3 / (t^2(x^2 + y^2)) = t f(x, y)$. Bir birim vektör $\mathbf{u} = (u_1, u_2)$ için, $t > 0$ iken $f(t\mathbf{u})/t = f(\mathbf{u}) = u_1^3$ olur ve $f(-\mathbf{x}) = -f(\mathbf{x})$ olduğundan $t < 0$ için de böyledir. Yani yönlü türev $u_1^3$'tür. $f$ orijinde türevlenebilir olsaydı, 1. madde gereğince $f(x, y) = f(1, 0) x + f(0, 1) y = x$ olurdu. Ama $f(1, 1) = 1/2$.
:::

::: solution exr:chain-hadamard
1. $J_{\mathbf{F}} = e^x \begin{bmatrix} \cos y & -\sin y \\ \sin y & \cos y \end{bmatrix}$ ve determinantı $e^{2x}(\cos^2 y + \sin^2 y) = e^{2x}$. Ama $\mathbf{F}(0, 0) = \mathbf{F}(0, 2\pi) = (1, 0)$.
2. $D\mathbf{G}(\mathbf{x}) = D\mathbf{F}(\mathbf{x}) - I$ dönüşümünün normu en çok $\tfrac12$'dir ve $\mathbb{R}^n$ dışbükeydir, bu yüzden $\lVert \mathbf{G}(\mathbf{x}) - \mathbf{G}(\mathbf{y}) \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$. Sonra $\mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) = (\mathbf{x} - \mathbf{y}) + (\mathbf{G}(\mathbf{x}) - \mathbf{G}(\mathbf{y}))$ ve ters üçgen eşitsizliği $\lVert \mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) \rVert \ge \lVert \mathbf{x} - \mathbf{y} \rVert - \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$ verir. $\mathbf{F}(\mathbf{x}) = \mathbf{F}(\mathbf{y})$ ise bu, $\mathbf{x} = \mathbf{y}$ olmasını zorunlu kılar.
3. $J_{\mathbf{F}}^{-1} = e^{-x} \begin{bmatrix} \cos y & \sin y \\ -\sin y & \cos y \end{bmatrix}$, $e^{-x}$ ile bir dönme matrisinin çarpımıdır, bu yüzden normu $e^{-x}$'tir ve bu değer $x \to -\infty$ iken sınırlı değildir.
4. $f \colon \mathbb{R} \to \mathbb{R}$, $C^1$ sınıfından olsun ve $f'(x) \ne 0$ ile $|1/f'(x)| \le M$, yani $|f'(x)| \ge 1/M$ koşullarını sağlasın. $f'$ sürekli olduğundan ve hiçbir yerde 0 olmadığından, ara değer teoremi gereğince işareti değişmez; örneğin $f' \ge 1/M$ olsun. O zaman $f$ kesin artandır, dolayısıyla bire birdir ve @thm:mean-value gereğince $x > 0$ için $f(x) \ge f(0) + x/M$, $x < 0$ için $f(x) \le f(0) + x/M$ olur. Yani $f$ istenildiği kadar büyük ve istenildiği kadar küçük değerler alır ve ara değer teoremi gereğince her değeri alır.
:::
