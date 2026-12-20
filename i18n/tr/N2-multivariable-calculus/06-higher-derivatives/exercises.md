---
title: Alıştırmalar
source: content/N2-multivariable-calculus/06-higher-derivatives/exercises.md
source_hash: "4b35163c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hder-hessian-practice {level=1}
Her fonksiyonun Hesse matrisini verilen noktada bulun.

1. $f(x, y) = x^2 y + y^3$, nokta $(1, 1)$.
2. $f(x, y) = \sin(xy)$, nokta $(0, 0)$.
3. $f(x, y, z) = xy + yz + zx$, herhangi bir nokta.
:::

::: exercise exr:hder-mixed-practice {level=1}
1. $f(x, y) = x e^{xy}$ olsun. $f_{xy}$ ve $f_{yx}$ türevlerini hesaplayın ve eşit olduklarını kontrol edin.
2. $f(x, y) = x^3 y^4$ olsun. $f_{xxy}$, $f_{xyx}$ ve $f_{yxx}$ türevlerini hesaplayın. Bölümün hangi sonucu bunların eşit olduğunu söyler?
:::

::: exercise exr:hder-taylor-practice {level=1}
Her fonksiyonun verilen noktadaki ikinci mertebeden Taylor polinomunu bulun.

1. $f(x, y) = \cos x \cos y$, nokta $(0, 0)$.
2. $f(x, y) = \ln(1 + x + 2y)$, nokta $(0, 0)$.
3. $f(x, y) = x / y$, nokta $(1, 1)$. Sonucu $h = x - 1$ ve $k = y - 1$ cinsinden yazın ve $(1 + h)(1 - k + k^2)$ çarpımından kontrol edin.
:::

::: exercise exr:hder-multi-index-practice {level=1}
1. $\alpha = (2, 0, 1)$ ve $\mathbf{h} = (1, 2, 3)$ olsun. $|\alpha|$, $\alpha!$ ve $\mathbf{h}^\alpha$ değerlerini bulun ve $f(x, y, z) = x^3 y z^2$ için $\partial^\alpha f$ türevini hesaplayın.
2. Üç değişkende mertebesi 3 olan kaç çoklu indis vardır? Hepsini yazın.
3. @eq:hder-multinomial ile $(h_1 + h_2 + h_3)^2$ ifadesini açın.
:::

::: exercise exr:hder-laplacian-practice {level=1}
Her fonksiyonun Laplace operatörünü hesaplayın ve hangi fonksiyonların harmonik olduğunu söyleyin.

1. $\mathbb{R}^3$ üzerinde $x^2 + y^2 + z^2$.
2. $\mathbb{R}^2$ üzerinde $x^4 - 6x^2 y^2 + y^4$.
3. $a$ ve $b$ gerçek sayılar olmak üzere $\mathbb{R}^2$ üzerinde $e^{ax} \sin(by)$.
:::

::: exercise exr:hder-second-counterexample {level=2}
$(x, y) \ne (0, 0)$ için $f(x, y) = \dfrac{x^3 y}{x^2 + y^2}$ ve $f(0, 0) = 0$ olsun.

1. $f_x$ ve $f_y$ türevlerini orijinden uzakta ve orijinde hesaplayın.
2. $|f_x(x, y)| \le 3|y|$ ve $|f_y(x, y)| \le |x|$ olduğunu gösterin ve $f$ fonksiyonunun $\mathbb{R}^2$ üzerinde $C^1$ sınıfından olduğunu çıkarın.
3. $f_{xy}(0, 0) = 0$ ve $f_{yx}(0, 0) = 1$ olduğunu gösterin.
:::

::: exercise exr:hder-harmonic-examples {level=2}
1. $g$, $(0, \infty)$ üzerinde iki kez türevlenebilir olsun ve $\mathbb{R}^n \setminus \{\mathbf{0}\}$ üzerinde $u(\mathbf{x}) = g(\lVert \mathbf{x} \rVert)$ olsun. $r = \lVert \mathbf{x} \rVert$ için $\Delta u = g''(r) + \dfrac{n - 1}{r} \, g'(r)$ olduğunu gösterin.
2. $\ln(x^2 + y^2)$ fonksiyonunun $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde, $n \ge 3$ için $\lVert \mathbf{x} \rVert^{2 - n}$ fonksiyonunun da $\mathbb{R}^n \setminus \{\mathbf{0}\}$ üzerinde harmonik olduğunu çıkarın.
3. $C^2$ sınıfından fonksiyonlar için $\Delta(uv) = u \, \Delta v + 2 \nabla u \cdot \nabla v + v \, \Delta u$ olduğunu gösterin. İki harmonik fonksiyonun çarpımı ne zaman harmoniktir? Cevabınızı $xy$ ve $x \cdot x$ üzerinde deneyin.
:::

::: exercise exr:hder-hessian-gradient {level=2}
1. $A$, simetrik olması gerekmeyen $n \times n$ bir matris olsun, $\mathbf{b} \in \mathbb{R}^n$ olsun ve $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} + \mathbf{b} \cdot \mathbf{x}$ olsun. $\nabla f(\mathbf{x}) = \tfrac12 (A + A^{\mathsf T}) \mathbf{x} + \mathbf{b}$ ve $H_f = \tfrac12 (A + A^{\mathsf T})$ olduğunu gösterin.
2. $\mathbb{R}^n \setminus \{\mathbf{0}\}$ üzerinde $f(\mathbf{x}) = \lVert \mathbf{x} \rVert$ ve $\mathbf{u} = \mathbf{x} / \lVert \mathbf{x} \rVert$ olsun. $H_f(\mathbf{x}) = \dfrac{1}{\lVert \mathbf{x} \rVert} (I - \mathbf{u} \mathbf{u}^{\mathsf T})$ olduğunu gösterin. $H_f(\mathbf{x}) \mathbf{u}$ ve $\mathbf{v} \perp \mathbf{u}$ için $H_f(\mathbf{x}) \mathbf{v}$ değerlerini bulun ve iki cevabı $z = \sqrt{x^2 + y^2}$ konisinin biçimiyle açıklayın.
:::

::: exercise exr:hder-taylor-error {level=2}
$f(x, y) = e^x \cos y$ olsun ve $T_2(x, y) = 1 + x + \tfrac12 (x^2 - y^2)$, @ex:hder-taylor-exp-cos örneğindeki Taylor polinomu olsun.

1. $k = 2$ ile @thm:taylor-higher-order-rn kullanarak $|x|, |y| \le 0.1$ karesi üzerinde $|f(x, y) - T_2(x, y)| \le \dfrac{e^{0.1}}{6} (|x| + |y|)^3$ olduğunu gösterin.
2. Kare üzerinde $0.00148$ sınırını çıkarın ve bunu $(0.1, 0.1)$ köşesindeki $|f - T_2|$ değeriyle karşılaştırın.
:::

::: exercise exr:hder-stencil-error {level=2}
$u(x, y) = x^4 + y^4$ ve $\mathbf{a} = \mathbf{0}$ olsun.

1. Her $h > 0$ için @prop:hder-five-point önermesindeki beş nokta oranını ve hatasını hesaplayın.
2. Hatanın $M h^2 / 6$ sınırına eşit olduğunu gösterin. Yani önermedeki $1/6$ sabiti daha küçük yapılamaz.
:::

::: exercise exr:hder-taylor-unique {level=3}
1. $P$, $n$ değişkenli ve derecesi en çok $k$ olan bir polinom olsun ve $\mathbf{h} \to \mathbf{0}$ iken $P(\mathbf{h}) = o(\lVert \mathbf{h} \rVert^k)$ olsun. $P = 0$ olduğunu gösterin. (Sabit bir $\mathbf{v}$ için $P(t\mathbf{v})$ ifadesini $t$ cinsinden bir polinom olarak yazın.)
2. Şunu çıkarın: $f$, $\mathbf{a}$ yakınında $C^k$ sınıfındansa ve $P$, derecesi en çok $k$ olan ve $f(\mathbf{a} + \mathbf{h}) = P(\mathbf{h}) + o(\lVert \mathbf{h} \rVert^k)$ eşitliğini sağlayan bir polinomsa, $P$ polinomu $f$ fonksiyonunun $\mathbf{a}$ noktasındaki $k$. mertebeden Taylor polinomudur.
3. N1'deki iki serinin çarpımından $e^x \sin y$ fonksiyonunun orijindeki 3. mertebeden Taylor polinomunu bulun.
4. $f$, $\mathbb{R}^n$ üzerinde $C^{k+1}$ sınıfından olsun ve $|\alpha| = k + 1$ olan her $\alpha$ için $\partial^\alpha f = 0$ olsun. $f$ fonksiyonunun derecesi en çok $k$ olan bir polinom olduğunu gösterin.
:::

::: exercise exr:hder-mean-value-property {level=3}
$u$, merkezi $\mathbf{a}$ ve yarıçapı $R$ olan kapalı daireyi içeren açık bir $U \subseteq \mathbb{R}^2$ kümesi üzerinde harmonik ve $C^3$ sınıfından olsun. $0 < r \le R$ için şunu tanımlayın:
$$ m(r) = \frac{1}{2\pi} \int_0^{2\pi} u(\mathbf{a} + r(\cos\theta, \sin\theta)) \, d\theta , $$
Bu, $u$ fonksiyonunun yarıçapı $r$ olan çember üzerindeki ortalamasıdır.

1. @lem:tech-differentiate-under kullanarak $m$ fonksiyonunun iki kez türevlenebilir olduğunu gösterin ve $m'$ ile $m''$ türevlerini integral olarak yazın.
2. @eq:hder-polar-laplacian kullanarak $m''(r) + m'(r)/r = 0$ olduğunu gösterin. Böylece $r \, m'(r)$ sabittir.
3. $m'$ fonksiyonunun 0 yakınında sınırlı olduğunu gösterin ve her $r$ için $m(r) = u(\mathbf{a})$ olduğunu çıkarın. Harmonik bir fonksiyon, her çember üzerindeki ortalamasına eşittir.
:::

::: exercise exr:hder-mixed-zero {level=3}
1. $f$, $\mathbb{R}^2$ üzerinde $C^2$ sınıfından olsun ve $f_{xy} = 0$ olsun. Tek değişkenli iki $g$ ve $h$ fonksiyonu için $f(x, y) = g(x) + h(y)$ olduğunu gösterin.
2. $c > 0$ olsun ve $u(x, t)$, $\mathbb{R}^2$ üzerinde $C^2$ sınıfından olsun ve $u_{tt} = c^2 u_{xx}$ olsun. Bu, dalga denklemidir. $w(\xi, \eta) = u\big(\tfrac12 (\xi + \eta), \tfrac{1}{2c} (\xi - \eta)\big)$ olsun. $w_{\xi\eta} = 0$ olduğunu gösterin ve tek değişkenli iki $F$ ve $G$ fonksiyonu için $u(x, t) = F(x + ct) + G(x - ct)$ olduğunu çıkarın.
:::

::: exercise exr:hder-laplacian-rotation {level=3}
$u$, $\mathbb{R}^n$ üzerinde $C^2$ sınıfından olsun, $Q$ ortogonal bir matris olsun, $\mathbf{b} \in \mathbb{R}^n$ olsun ve $v(\mathbf{x}) = u(Q\mathbf{x} + \mathbf{b})$ olsun.

1. $H_v(\mathbf{x}) = Q^{\mathsf T} H_u(Q\mathbf{x} + \mathbf{b}) \, Q$ olduğunu gösterin.
2. $\Delta v(\mathbf{x}) = \Delta u(Q\mathbf{x} + \mathbf{b})$ olduğunu çıkarın. Yani Laplace operatörü dönmeleri ve ötelemeleri görmez ve döndürülmüş bir harmonik fonksiyon harmoniktir.
3. $\mathbb{R}^2$ üzerinde $u \mapsto u_{xx} + 2u_{yy}$ operatörünün bu özelliği taşımadığını gösterin.
:::

::: exercise exr:hder-maximum-principle {level=4 source=gauss1840}
$U \subseteq \mathbb{R}^n$ açık ve sınırlı olsun, $\overline U$ onun kapanışı, $\partial U$ de sınırı olsun. $u$, $\overline U$ üzerinde sürekli, $U$ üzerinde $C^2$ sınıfından ve $U$ üzerinde harmonik olsun.

1. $\varepsilon > 0$ için $v = u + \varepsilon \lVert \mathbf{x} \rVert^2$ olsun. $v$ fonksiyonunun $\overline U$ üzerindeki maksimumunu $\partial U$ üzerinde bir noktada aldığını gösterin.
2. $\rho$, $\overline U$ üzerinde $\lVert \mathbf{x} \rVert$ için bir üst sınır olsun. Her $\varepsilon > 0$ için $\max_{\overline U} u \le \max_{\partial U} u + \varepsilon \rho^2$ olduğunu gösterin ve maksimum ilkesini, yani $\max_{\overline U} u = \max_{\partial U} u$ eşitliğini çıkarın.
3. $\min_{\overline U} u = \min_{\partial U} u$ eşitliğinin de doğru olduğunu gösterin.
4. Böyle iki fonksiyonun $\partial U$ üzerindeki değerleri aynı olsun. Bunların $\overline U$ üzerinde eşit olduğunu gösterin. Yani sınırdaki değerler bir harmonik fonksiyonu belirler.
:::

## Konuşalım

- Hesse matrisi, gradyanın Jacobi matrisidir. Matrisin her satırı gradyan alanı hakkında size ne söylüyor?
- Schwarz teoremi karışık kısmi türevlerin sürekli olmasını ister. Peano'nun örneğinde birinci mertebeden kısmi türevler süreklidir. Bu neden yetmiyor?
- $\mathbb{R}^n$ içindeki Taylor formülü, bir doğru parçası boyunca tek değişkenli Taylor formülünden gelir. Bu bölümün hangi sonuçları N1'den aynı biçimde gelir, hangileri aynı anda birden fazla yön ister?
- Beş nokta formülü Laplace operatörünü, bir değerle komşularının ortalaması arasındaki farka çevirir. Bu resim, harmonik bir fonksiyonun tanım kümesinin içinde kesin bir maksimumu olmadığını nasıl açıklar?
