---
title: Çözümler
source: content/N2-multivariable-calculus/06-higher-derivatives/solutions.md
source_hash: "c85fb8ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hder-hessian
1. $e^x \sin y$ fonksiyonunun bütün ikinci kısmi türevleri $\pm e^x \sin y$ ya da $\pm e^x \cos y$ biçimindedir: $f_{xx} = e^x \sin y$, $f_{xy} = f_{yx} = e^x \cos y$ ve $f_{yy} = -e^x \sin y$. $(0, \pi/2)$ noktasında bu şunu verir:
$$ H_f(0, \pi/2) = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} . $$
2. $f_x = 2xy^3$ ve $f_{xy} = 6xy^2$. Öbür sırada $f_y = 3x^2 y^2$ ve $f_{yx} = 6xy^2$. İkisi aynıdır.
:::

::: answer chk:hder-schwarz
1. $S(h, k) = hk - 0 - 0 + 0 = hk$, bu yüzden bütün $h, k \ne 0$ için $S(h, k) / (hk) = 1$. Bu, $f_{xy} = f_{yx} = 1$ demektir.
2. $y \ne 0$ olsun. O zaman $\dfrac{f(h, y) - f(0, y)}{h} = \dfrac{y(h^2 - y^2)}{h^2 + y^2}$ olur ve bu, $h \to 0$ iken $\dfrac{y \cdot (-y^2)}{y^2} = -y$ değerine yakınsar. $y = 0$ için $f_x(0, 0) = 0 = -0$ olduğunu biliyoruz.
:::

::: answer chk:hder-classes
1. Hayır. $y \ne 0$ için $\big(f(h, y) - f(0, y)\big) / h = |h| y / h$ oranı $h > 0$ iken $y$, $h < 0$ iken $-y$ olur, bu yüzden $f_x(0, y)$ yoktur. $x > 0$ yarı düzleminde $f(x, y) = xy$ bir polinomdur, bu yüzden $f$ orada $C^\infty$ sınıfındadır.
2. @prop:hder-order-free gereğince yalnızca $x$ ve $y$ yönündeki türev sayısı önemlidir. Bu yüzden dört tane vardır: $f_{xxx}$, $f_{xxy}$, $f_{xyy}$ ve $f_{yyy}$.
:::

::: answer chk:hder-taylor
1. Orijinde $f = 0$, $f_x = \cos(x + 2y) = 1$, $f_y = 2$ ve bütün ikinci kısmi türevler $\sin 0 = 0$ içerir. Bu yüzden $T_2(x, y) = x + 2y$.
2. $\varphi(t) = (1 + t)^2 (1 + 2t) = 1 + 4t + 5t^2 + 2t^3$, dolayısıyla $\varphi''(0) = 10$. Öbür yandan $f_{xx} = 2y$, $f_{xy} = 2x$ ve $f_{yy} = 0$, bu yüzden $(1, 1)$ noktasında $\mathbf{h}^{\mathsf T} H_f \mathbf{h} = 2 \cdot 1^2 + 2 \cdot 2 \cdot 1 \cdot 2 + 0 = 10$ bulunur.
:::

::: answer chk:hder-multi-index
1. Altı çoklu indis $(2, 0, 0)$, $(0, 2, 0)$ ve $(0, 0, 2)$ (faktöriyeli 2) ile $(1, 1, 0)$, $(1, 0, 1)$ ve $(0, 1, 1)$ (faktöriyeli 1) olur. Sayı, $\binom{2 + 3 - 1}{3 - 1} = 6$ ile uyuşur.
2. $\alpha = (2, 2)$ olan terim $\dfrac{\partial^{(2, 2)} f(\mathbf{a})}{2! \, 2!} \, h^2 k^2$ olur, bu yüzden katsayı $\tfrac14 f_{xxyy}(\mathbf{a})$ değeridir.
:::

::: answer chk:hder-laplacian
1. $\Delta(x^3 - 3xy^2) = 6x - 6x = 0$ ve $\Delta(e^y \sin x) = -e^y \sin x + e^y \sin x = 0$, bu yüzden bu ikisi harmoniktir. $\Delta(x^3 + y^3) = 6x + 6y$, bu yüzden ikincisi harmonik değildir.
2. $u = v(r)$ için $v_{\theta\theta}$ terimi 0'dır, bu yüzden $u$ ancak ve ancak $v'' + v'/r = 0$, yani $(r v')' = 0$ ise harmoniktir. O hâlde $r v'(r) = c$ ve $c$, $d$ sabitleri için $v(r) = c \ln r + d$ olur.
:::

## Alıştırmalar

::: solution exr:hder-hessian-practice
1. $f_x = 2xy$ ve $f_y = x^2 + 3y^2$, bu yüzden $f_{xx} = 2y$, $f_{xy} = 2x$ ve $f_{yy} = 6y$. $(1, 1)$ noktasında $H_f = \begin{bmatrix} 2 & 2 \\ 2 & 6 \end{bmatrix}$.
2. $f_x = y \cos(xy)$ ve $f_y = x \cos(xy)$. O zaman $f_{xx} = -y^2 \sin(xy)$, $f_{xy} = \cos(xy) - xy \sin(xy)$ ve $f_{yy} = -x^2 \sin(xy)$. Orijinde $H_f = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ olur, bu da $xy$ fonksiyonunun Hesse matrisidir.
3. $\nabla f = (y + z, \ x + z, \ x + y)$, bu yüzden her noktada $H_f = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$. Fonksiyon, @ex:hder-quadratic-hessian örneğindeki gibi bir kuadratik formdur.
:::

::: solution exr:hder-mixed-practice
1. $f_x = (1 + xy) e^{xy}$, bu yüzden $f_{xy} = x e^{xy} + (1 + xy) x e^{xy} = (2x + x^2 y) e^{xy}$. Öbür sırada $f_y = x^2 e^{xy}$, bu yüzden $f_{yx} = 2x e^{xy} + x^2 y e^{xy}$, yani aynı fonksiyon.
2. $f_{xx} = 6xy^4$ için $f_{xxy} = 24xy^3$. $f_{xy} = 12x^2 y^3$ için $f_{xyx} = 24xy^3$. $f_{yx} = 12x^2 y^3$ için $f_{yxx} = 24xy^3$. Fonksiyon bir polinomdur, bu yüzden $C^\infty$ sınıfındadır ve @prop:hder-order-free türevlerin sırasının önemli olmadığını söyler.
:::

::: solution exr:hder-taylor-practice
1. Orijinde $f = 1$ ve $\nabla f = \mathbf{0}$. İkinci kısmi türevler $f_{xx} = -\cos x \cos y = -1$, $f_{xy} = \sin x \sin y = 0$ ve $f_{yy} = -1$ olur. Bu yüzden $T_2(x, y) = 1 - \tfrac12 (x^2 + y^2)$.
2. $w = 1 + x + 2y$ ile $f_x = 1/w$, $f_y = 2/w$, $f_{xx} = -1/w^2$, $f_{xy} = -2/w^2$ ve $f_{yy} = -4/w^2$. Orijinde $w = 1$ olur, bu yüzden şu bulunur:
$$ T_2(x, y) = x + 2y - \tfrac12 (x^2 + 4xy + 4y^2) = x + 2y - \tfrac12 (x + 2y)^2 . $$
Bu, $t = x + 2y$ için $\ln(1 + t)$ fonksiyonunun $t - t^2/2$ polinomudur.
3. $(1, 1)$ noktasında: $f = 1$, $f_x = 1/y = 1$, $f_y = -x/y^2 = -1$, $f_{xx} = 0$, $f_{xy} = -1/y^2 = -1$ ve $f_{yy} = 2x/y^3 = 2$. Bu yüzden şu bulunur:
$$ T_2 = 1 + h - k + \tfrac12 (0 \cdot h^2 - 2hk + 2k^2) = 1 + h - k - hk + k^2 . $$
$(1 + h)(1 - k + k^2) = 1 + h - k - hk + k^2 + hk^2$ çarpımı, üçüncü mertebeden $hk^2$ terimi farkıyla aynıdır.
:::

::: solution exr:hder-multi-index-practice
1. $|\alpha| = 3$, $\alpha! = 2! \, 0! \, 1! = 2$ ve $\mathbf{h}^\alpha = 1^2 \cdot 2^0 \cdot 3^1 = 3$. $x$ yönünde iki, $z$ yönünde bir türev $\partial^\alpha f = \partial_z (6xyz^2) = 12xyz$ verir.
2. $\binom{3 + 3 - 1}{3 - 1} = 10$ tane vardır: $(3, 0, 0)$, $(0, 3, 0)$, $(0, 0, 3)$, $(2, 1, 0)$, $(2, 0, 1)$, $(1, 2, 0)$, $(0, 2, 1)$, $(1, 0, 2)$, $(0, 1, 2)$ ve $(1, 1, 1)$.
3. $m = 2$ için, $\alpha$ bileşenlerinden biri 2 ise $m!/\alpha! = 1$, iki bileşeni 1 ise $m!/\alpha! = 2$ olur. Bu yüzden $(h_1 + h_2 + h_3)^2 = h_1^2 + h_2^2 + h_3^2 + 2h_1 h_2 + 2h_1 h_3 + 2h_2 h_3$.
:::

::: solution exr:hder-laplacian-practice
1. $\Delta = 2 + 2 + 2 = 6$. Harmonik değildir.
2. $f_{xx} = 12x^2 - 12y^2$ ve $f_{yy} = -12x^2 + 12y^2$, bu yüzden $\Delta f = 0$ ve $f$ harmoniktir.
3. $f_{xx} = a^2 f$ ve $f_{yy} = -b^2 f$, bu yüzden $\Delta f = (a^2 - b^2) e^{ax} \sin(by)$. Fonksiyon ancak ve ancak $a^2 = b^2$ ya da $b = 0$ ise (o zaman $f = 0$) harmoniktir.
:::

::: solution exr:hder-second-counterexample
1. $(x, y) \ne (0, 0)$ için bölüm kuralı şunu verir:
$$ \begin{gathered} f_x = \frac{3x^2 y (x^2 + y^2) - x^3 y \cdot 2x}{(x^2 + y^2)^2} = \frac{x^2 y (x^2 + 3y^2)}{(x^2 + y^2)^2} , \\[6pt] f_y = \frac{x^3 (x^2 + y^2) - x^3 y \cdot 2y}{(x^2 + y^2)^2} = \frac{x^3 (x^2 - y^2)}{(x^2 + y^2)^2} . \end{gathered} $$
Orijinde $f(x, 0) = 0$ ve $f(0, y) = 0$, bu yüzden $f_x(0, 0) = f_y(0, 0) = 0$.
2. $r^2 = x^2 + y^2$ olsun. $x^2 \le r^2$ ve $x^2 + 3y^2 \le 3r^2$ olduğundan $|f_x| \le |y| \cdot r^2 \cdot 3r^2 / r^4 = 3|y|$ bulunur. $|x^2 - y^2| \le r^2$ ve $x^2 \le r^2$ olduğundan $|f_y| \le |x| \cdot x^2 \cdot r^2 / r^4 \le |x|$ bulunur. Orijinden uzakta $f_x$ ve $f_y$ sürekli fonksiyonların oranlarıdır. Orijinde sınırlar $f_x \to 0$ ve $f_y \to 0$ verir, bunlar oradaki değerlerdir. Bu yüzden $f$, $C^1$ sınıfındadır.
3. $f_x$ formülünde $x^2$ çarpanı vardır, bu yüzden bütün $y$ için $f_x(0, y) = 0$ ve $f_{xy}(0, 0) = 0$. $x \ne 0$ için $f_y(x, 0) = x^5 / x^4 = x$ ve $f_y(0, 0) = 0$, yani bütün $x$ için $f_y(x, 0) = x$ ve $f_{yx}(0, 0) = 1$. @thm:schwarz gereğince karışık kısmi türevlerin ikisi birden orijinde sürekli olamaz.
:::

::: solution exr:hder-harmonic-examples
1. Zincir kuralıyla $\partial_i u = g'(r) \, x_i / r$, çünkü $\partial_i r = x_i / r$. Çarpım kuralı ve zincir kuralı yine uygulanırsa şu bulunur:
$$ \partial_i^2 u = g''(r) \frac{x_i^2}{r^2} + g'(r) \Big( \frac1r - \frac{x_i^2}{r^3} \Big) . $$
$i$ üzerinden toplam $\sum x_i^2 = r^2$ eşitliğini kullanır ve $g''(r) + g'(r) (n - 1)/r$ verir.
2. $n = 2$ ve $g(r) = \ln r^2 = 2\ln r$ için: $g' = 2/r$ ve $g'' = -2/r^2$, bu yüzden $\Delta u = -2/r^2 + 2/r^2 = 0$. $n \ge 3$ ve $g(r) = r^{2 - n}$ için: $g' = (2 - n) r^{1 - n}$ ve $g'' = (2 - n)(1 - n) r^{-n}$, bu yüzden $\Delta u = (2 - n) r^{-n} \big( (1 - n) + (n - 1) \big) = 0$.
3. $\partial_i (uv) = (\partial_i u) v + u \, \partial_i v$ ve bir kez daha $\partial_i^2 (uv) = (\partial_i^2 u) v + 2 \, \partial_i u \, \partial_i v + u \, \partial_i^2 v$. $i$ üzerinden toplam formüldür. $u$ ve $v$ harmonikse $\Delta(uv) = 2 \nabla u \cdot \nabla v$ olur, bu yüzden $uv$ ancak ve ancak her noktada $\nabla u \cdot \nabla v = 0$ ise harmoniktir. $x$ ve $y$ için $(1, 0)$ ve $(0, 1)$ gradyanları ortogonaldir ve $xy$ harmoniktir. $x$ ve $x$ için $\Delta(x^2) = 2 \cdot 1 = 2$ bulunur.
:::

::: solution exr:hder-hessian-gradient
1. $f(\mathbf{x}) = \tfrac12 \sum_{i, j} a_{ij} x_i x_j + \sum_i b_i x_i$. $x_k$ değişkeni $i = k$ olan terimlerde ve $j = k$ olan terimlerde bulunur, bu yüzden
$$ \partial_k f = \tfrac12 \Big( \sum_j a_{kj} x_j + \sum_i a_{ik} x_i \Big) + b_k = \tfrac12 \big( (A + A^{\mathsf T}) \mathbf{x} \big)_k + b_k . $$
Bu, $\mathbf{x}$'in doğrusal bir fonksiyonu artı bir sabittir, bu yüzden $\partial_l \partial_k f = \tfrac12 (a_{kl} + a_{lk})$ ve $H_f = \tfrac12 (A + A^{\mathsf T})$. $\mathbf{x}^{\mathsf T} A \mathbf{x} = \mathbf{x}^{\mathsf T} A^{\mathsf T} \mathbf{x}$ olduğundan yalnızca $A$'nın simetrik kısmı önemlidir.
2. $r = \lVert \mathbf{x} \rVert$ olsun. O zaman $\partial_i r = x_i / r$ ve
$$ \partial_j \partial_i r = \frac{\delta_{ij}}{r} - \frac{x_i x_j}{r^3} = \frac1r (\delta_{ij} - u_i u_j) , $$
bu da $\frac1r (I - \mathbf{u}\mathbf{u}^{\mathsf T})$ matrisinin $(i, j)$ elemanıdır. $\mathbf{u}^{\mathsf T} \mathbf{u} = 1$ olduğundan $H_f \mathbf{u} = \frac1r (\mathbf{u} - \mathbf{u}) = \mathbf{0}$ ve $\mathbf{v} \perp \mathbf{u}$ için $H_f \mathbf{v} = \mathbf{v} / r$ bulunur. Koni her ışın boyunca bir doğrudur, bu yüzden $\mathbf{u}$ yönündeki ikinci türev 0'dır. Işınları kesen yönde koni, yarıçapı $r$ olan bir çember gibi bükülür ve ikinci türev $1/r$ olur.
:::

::: solution exr:hder-taylor-error
1. Fonksiyon $C^\infty$ sınıfındadır. $\mathbf{a} = \mathbf{0}$, $\mathbf{h} = (x, y)$ ve $k = 2$ ile @thm:taylor-higher-order-rn gereğince şu olur:
$$ f(x, y) - T_2(x, y) = \sum_{|\alpha| = 3} \frac{\partial^\alpha f(\mathbf{c})}{\alpha!} \, \mathbf{h}^\alpha $$
Burada $\mathbf{c}$, $\mathbf{0}$'dan $(x, y)$'ye giden doğru parçası üzerinde bir noktadır. $e^x \cos y$ fonksiyonunun üçüncü mertebeden her kısmi türevi $\pm e^x \cos y$ ya da $\pm e^x \sin y$ biçimindedir. $\mathbf{c}$'nin ilk koordinatı en çok $0.1$'dir, bu yüzden $|\partial^\alpha f(\mathbf{c})| \le e^{0.1}$. O zaman $m = 3$ ve $|x|$, $|y|$ sayılarıyla @eq:hder-multinomial şunu verir:
$$ |f(x, y) - T_2(x, y)| \le e^{0.1} \sum_{|\alpha| = 3} \frac{|x|^{\alpha_1} |y|^{\alpha_2}}{\alpha!} = \frac{e^{0.1}}{3!} (|x| + |y|)^3 . $$
2. Kare üzerinde $|x| + |y| \le 0.2$, bu yüzden sınır $1.10517 \cdot 0.008 / 6 = 0.001474 \le 0.00148$ olur. Köşede $f(0.1, 0.1) = 1.105171 \cdot 0.995004 = 1.099650$ ve $T_2(0.1, 0.1) = 1.1$, yani hata $0.00035$'tir. Sınır, hatanın yaklaşık dört katıdır: üçüncü mertebeden bütün terimlere aynı işareti ve en büyük değeri verir.
:::

::: solution exr:hder-stencil-error
1. $u(\pm h, 0) = u(0, \pm h) = h^4$ ve $u(\mathbf{0}) = 0$, bu yüzden oran $4h^4 / h^2 = 4h^2$ olur. $\Delta u = 12x^2 + 12y^2$ orijinde 0 olduğundan hata $4h^2$'dir.
2. $u_{xxxx} = u_{yyyy} = 24$, bu yüzden $M = 24$ ve $M h^2 / 6 = 4h^2$. Sınıra her $h$ için ulaşılır, bu yüzden $C^4$ sınıfındaki bütün fonksiyonlar için geçerli olan daha küçük bir sabit yoktur.
:::

::: solution exr:hder-taylor-unique
1. $P = \sum_{m = 0}^k P_m$ yazın; burada $P_m$, $P$'nin $m$. dereceden terimlerinin toplamıdır. O zaman $P(t\mathbf{v}) = \sum_m t^m P_m(\mathbf{v})$. $\mathbf{v} \ne \mathbf{0}$ sabit olsun ve bir $m$ için $P_m(\mathbf{v}) \ne 0$ olduğunu varsayın. Böyle en küçük $m$ değeri $m_0 \le k$ olsun. O zaman $t \to 0$ iken $P(t\mathbf{v}) / t^{m_0} \to P_{m_0}(\mathbf{v}) \ne 0$. Ama
$$ \frac{|P(t\mathbf{v})|}{|t|^{m_0}} = \frac{|P(t\mathbf{v})|}{\lVert t\mathbf{v} \rVert^k} \, \lVert \mathbf{v} \rVert^k \, |t|^{k - m_0} \to 0 , $$
çünkü ilk çarpan 0'a yakınsar. Bu çelişki bütün $m$ için $P_m(\mathbf{v}) = 0$ verir, bu yüzden bütün $\mathbf{v} \ne \mathbf{0}$ için $P(\mathbf{v}) = 0$ olur ve $P(\mathbf{0}) = \lim P(t\mathbf{v}) = 0$ da olur. Demek ki $P$ sıfır fonksiyonudur. Katsayıları $\partial^\alpha P(\mathbf{0}) / \alpha! = 0$ olur, yani $P$ sıfır polinomudur.
2. $T_k$ Taylor polinomu olsun. @eq:hder-taylor-k-peano gereğince $f(\mathbf{a} + \mathbf{h}) = T_k(\mathbf{h}) + o(\lVert \mathbf{h} \rVert^k)$. Taraf tarafa çıkarın: $P - T_k$, derecesi en çok $k$ olan bir polinomdur ve $o(\lVert \mathbf{h} \rVert^k)$'dır. 1. madde gereğince $P = T_k$.
3. N1'den $e^x = p(x) + r_1(x)$, burada $p(x) = 1 + x + x^2/2 + x^3/6$ ve $r_1(x) = o(|x|^3)$; ayrıca $\sin y = q(y) + r_2(y)$, burada $q(y) = y - y^3/6$ ve $r_2(y) = o(|y|^3)$. O zaman $e^x \sin y = pq + p r_2 + q r_1 + r_1 r_2$. $pq$ çarpımı, $P(x, y) = y + xy + \tfrac12 x^2 y - \tfrac16 y^3$ artı 4 ile 6 arası dereceli terimlerdir; bu terimler $O(\lVert \mathbf{h} \rVert^4)$'tür. $p$ ve $q$ 0'ın yakınında sınırlı olduğundan ve $|x|, |y| \le \lVert \mathbf{h} \rVert$ olduğundan diğer üç terim $o(\lVert \mathbf{h} \rVert^3)$'tür. Bu yüzden $e^x \sin y = P(x, y) + o(\lVert \mathbf{h} \rVert^3)$ ve 2. madde gereğince 3. mertebeden Taylor polinomu $y + xy + \tfrac12 x^2 y - \tfrac16 y^3$ olur.
4. $\mathbf{a} = \mathbf{0}$ ve $\mathbf{h} \in \mathbb{R}^n$ olsun. $[\mathbf{0}, \mathbf{h}]$ doğru parçası $\mathbb{R}^n$ içindedir, bu yüzden @eq:hder-taylor-k-lagrange geçerlidir. Son toplamı 0'dır, çünkü $k + 1$. mertebeden bütün kısmi türevler sıfırdır. Bu yüzden her $\mathbf{h}$ için $f(\mathbf{h}) = \sum_{|\alpha| \le k} \partial^\alpha f(\mathbf{0}) \, \mathbf{h}^\alpha / \alpha!$ olur, yani derecesi en çok $k$ olan bir polinomdur.
:::

::: solution exr:hder-mean-value-property
1. Kapalı disk, $U$ açık kümesinin kompakt bir alt kümesidir, bu yüzden yarıçapı $R' > R$ olan biraz daha büyük bir kapalı disk de $U$ içindedir. $J = (-R', R')$, $\mathbf{e}(\theta) = (\cos\theta, \sin\theta)$ ve $h(r, \theta) = u(\mathbf{a} + r\mathbf{e}(\theta))$ olsun. Burada $r \in J$ için $\mathbf{a} + r\mathbf{e}(\theta)$, yarıçapı $R'$ olan kapalı diskin içindedir. Zincir kuralı gereğince şu olur:
$$ \dot h(r, \theta) = \nabla u(\mathbf{a} + r\mathbf{e}) \cdot \mathbf{e} , \qquad \ddot h(r, \theta) = \mathbf{e}^{\mathsf T} H_u(\mathbf{a} + r\mathbf{e}) \, \mathbf{e} , $$
Burada nokta, $r$'ye göre türevi gösterir. $u$'nun ikinci mertebeden kısmi türevleri yarıçapı $R'$ olan kompakt disk üzerinde süreklidir, bu yüzden orada sınırlıdır ve $\ddot h$, $J \times [0, 2\pi]$ üzerinde sınırlıdır. @lem:tech-differentiate-under, $m'(r) = \frac{1}{2\pi} \int_0^{2\pi} \dot h(r, \theta) \, d\theta$ verir. Aynı lemmanın $h$ yerine $\dot h$ için uygulanması $r$'ye göre üçüncü türev için bir sınır ister. Bu türev, $u$'nun üçüncü mertebeden kısmi türevlerinin $\cos\theta$ ve $\sin\theta$ çarpımlarıyla çarpımlarının toplamıdır ve $u$, $C^3$ sınıfında olduğundan aynı biçimde sınırlıdır. Bu yüzden $m''(r) = \frac{1}{2\pi} \int_0^{2\pi} \ddot h(r, \theta) \, d\theta$.
2. $\mathbf{a}$ etrafındaki kutupsal koordinatlarda $v(r, \theta) = h(r, \theta)$, yani $v_r = \dot h$ ve $v_{rr} = \ddot h$. $u(\mathbf{a} + \mathbf{x})$ fonksiyonunun Laplace operatörü $\Delta u(\mathbf{a} + \mathbf{x}) = 0$'dır, bu yüzden @eq:hder-polar-laplacian, $0 < r < R'$ için $\ddot h + \dot h / r + v_{\theta\theta} / r^2 = 0$ verir. $\theta \in [0, 2\pi]$ üzerinden integral alın ve $2\pi$'ye bölün. Son terim $\big( v_\theta(r, 2\pi) - v_\theta(r, 0) \big) / (2\pi r^2) = 0$ verir, çünkü $v$, $\theta$'da $2\pi$ periyotludur. Bu yüzden $m'' + m'/r = 0$, yani $(r m')' = r m'' + m' = 0$ ve N1'deki sıfır türev testiyle $(0, R')$ üzerinde $r m'(r) = C$ olur.
3. $G$, $\lVert \nabla u \rVert$ için yarıçapı $R$ olan disk üzerinde bir üst sınır olsun. O zaman Cauchy-Schwarz eşitsizliğiyle $|\dot h| \le G$, bu yüzden $|m'(r)| \le G$ ve bütün küçük $r > 0$ için $|C| = |r m'(r)| \le rG$ olur. Bu yüzden $C = 0$, $(0, R')$ üzerinde $m' = 0$ ve $m$ orada sabittir. $m$ fonksiyonu $J$ üzerinde türevlenebilirdir, bu yüzden 0'da süreklidir ve $m(0) = u(\mathbf{a})$. Böylece $0 < r \le R$ için $m(r) = u(\mathbf{a})$ olur.
:::

::: solution exr:hder-mixed-zero
1. $x$ sabit olsun. $y \mapsto f_x(x, y)$ fonksiyonunun türevi $f_{xy}(x, y) = 0$'dır, bu yüzden sabittir: $f_x(x, y) = f_x(x, 0)$. $F(x, y) = f(x, y) - f(x, 0)$ olsun. O zaman $F_x(x, y) = f_x(x, y) - f_x(x, 0) = 0$, bu yüzden sabit $y$ için $x \mapsto F(x, y)$ fonksiyonu sabittir ve $F(x, y) = F(0, y) = f(0, y) - f(0, 0)$. Böylece $g(x) = f(x, 0)$ ve $h(y) = f(0, y) - f(0, 0)$ ile $f(x, y) = g(x) + h(y)$ olur.
2. $(\xi, \eta) \mapsto (x, t)$ dönüşümü doğrusaldır, bu yüzden $w$, $C^2$ sınıfındadır ve $\partial x / \partial \xi = \partial x / \partial \eta = \tfrac12$, $\partial t / \partial \xi = \tfrac{1}{2c}$, $\partial t / \partial \eta = -\tfrac{1}{2c}$. @eq:chain-classical gereğince $w_\xi = \tfrac12 u_x + \tfrac{1}{2c} u_t$ ve bir kez daha türev alınırsa şu bulunur:
$$ w_{\xi\eta} = \tfrac12 \big( \tfrac12 u_{xx} - \tfrac{1}{2c} u_{xt} \big) + \tfrac{1}{2c} \big( \tfrac12 u_{tx} - \tfrac{1}{2c} u_{tt} \big) = \frac{1}{4c^2} \big( c^2 u_{xx} - u_{tt} \big) = 0 , $$
Burada @prop:hessian-symmetric, $u_{xt} = u_{tx}$ verir. 1. madde gereğince $w(\xi, \eta) = F(\xi) + G(\eta)$. Ters dönüşüm $\xi = x + ct$, $\eta = x - ct$ olduğundan $u(x, t) = F(x + ct) + G(x - ct)$ olur: $c$ hızıyla sola ve sağa giden iki dalga.
:::

::: solution exr:hder-laplacian-rotation
1. $A(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ olsun; $J_A = Q$. Zincir kuralıyla $\nabla v(\mathbf{x})^{\mathsf T} = \nabla u(A\mathbf{x})^{\mathsf T} Q$, bu yüzden $\nabla v(\mathbf{x}) = Q^{\mathsf T} \nabla u(A\mathbf{x})$. Bu, $\nabla u \circ A$ dönüşümünün ardından $Q^{\mathsf T}$ doğrusal dönüşümünün uygulanmasıdır. @eq:hder-hessian-jacobian ve yine zincir kuralıyla $H_v(\mathbf{x}) = Q^{\mathsf T} J_{\nabla u}(A\mathbf{x}) \, Q = Q^{\mathsf T} H_u(A\mathbf{x}) \, Q$.
2. Laplace operatörü Hesse matrisinin izidir ve $\operatorname{tr}(XY) = \operatorname{tr}(YX)$. Bu yüzden $\Delta v(\mathbf{x}) = \operatorname{tr}(Q^{\mathsf T} H_u Q) = \operatorname{tr}(H_u Q Q^{\mathsf T}) = \operatorname{tr} H_u(A\mathbf{x}) = \Delta u(A\mathbf{x})$.
3. $Lu = u_{xx} + 2u_{yy}$, $u = x^2$ olsun ve $Q$, $\pi/2$ kadar dönme olsun: $Q(x, y) = (-y, x)$. O zaman $v(x, y) = u(-y, x) = y^2$ ve $Lv = 4$, ama $(Lu) \circ Q = 2$.
:::

::: solution exr:hder-maximum-principle
1. $U$ üzerinde $\Delta v = \Delta u + 2n\varepsilon = 2n\varepsilon > 0$. $\overline U$ kümesi kapalı ve sınırlıdır, yani kompakttır ve sürekli $v$ fonksiyonu $\overline U$ üzerinde maksimumunu bir $\mathbf{p}$ noktasında alır. $\mathbf{p}$, $U$ içinde olsaydı $v$'nin $U$ içinde bir yerel maksimumu olurdu ve @prop:hder-no-interior-max bunu dışlar. Bu yüzden $\mathbf{p} \in \overline U \setminus U$. $U$ açık olduğundan $\overline U \setminus U = \partial U$.
2. $\mathbf{x} \in \overline U$ için
$$ u(\mathbf{x}) \le v(\mathbf{x}) \le v(\mathbf{p}) = u(\mathbf{p}) + \varepsilon \lVert \mathbf{p} \rVert^2 \le \max_{\partial U} u + \varepsilon \rho^2 . $$
$\partial U$ üzerindeki maksimum vardır, çünkü $\partial U$ kapalı ve sınırlıdır ve $u$ süreklidir. $\varepsilon \to 0$ olsun: $\max_{\overline U} u \le \max_{\partial U} u$. Diğer eşitsizlik, $\partial U \subseteq \overline U$ olduğu için geçerlidir.
3. $-u$ da harmoniktir, bu yüzden $\max_{\overline U} (-u) = \max_{\partial U} (-u)$ olur; bu, minimum için olan ifadedir.
4. İki fonksiyonun farkı $w$, $\overline U$ üzerinde sürekli, $U$ üzerinde harmonik ve $\partial U$ üzerinde 0'dır. 2. ve 3. maddeler gereğince $\overline U$ üzerindeki maksimumu ve minimumu 0'dır, yani $w = 0$.

Gauss 1840'ta, kütlelerin potansiyelinin kütlesiz bir bölgede ne maksimum ne de minimum aldığını ispatladı [@gauss1840]. $\varepsilon \lVert \mathbf{x} \rVert^2$ ile yapılan akıl yürütme, [@evans2010] içindeki gibi, standart modern ispattır.
:::
