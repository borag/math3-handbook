---
title: Alıştırmalar
source: content/C4-optimization/02-convex-functions/exercises.md
source_hash: "05acdb22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cvxf-normal-cone {level=1}
$C$ boş olmayan kapalı bir dışbükey küme ve $x \in C$ olsun.

1. $\partial \iota_C(x) = \{ g : \langle g, y - x \rangle \le 0 \text{, şu noktaların her biri için: } y \in C \}$ olduğunu ve bu kümenin kapalı bir dışbükey koni olduğunu gösterin.
2. $C = [0, 1]^2$ karesi için $\partial \iota_C(x)$ kümesini $x = (\frac12, \frac12)$, $x = (1, \frac12)$ ve $x = (1, 1)$ noktalarında bulun.
3. Birim disk için, $\lVert x \rVert = 1$ olan bir $x$ noktasında $\partial \iota_C(x)$ kümesini bulun.
:::

::: exercise exr:cvxf-quasiconvex-line {level=2}
$f \colon \mathbb{R} \to \mathbb{R}$ sürekli olsun. $f$ fonksiyonunun ancak ve ancak $f$ artmayansa, $f$ azalmayansa ya da $f$ fonksiyonunun $(-\infty, c]$ üzerinde artmayan ve $[c, \infty)$ üzerinde azalmayan olduğu bir $c$ noktası varsa yarı dışbükey olduğunu gösterin.
:::

::: exercise exr:cvxf-monotone-convex {level=2}
$f \colon \mathbb{R}^n \to \mathbb{R}$ türevlenebilir olsun ve her $x, y$ için $\langle \nabla f(x) - \nabla f(y), x - y \rangle \ge 0$ olsun. $f$ fonksiyonunun dışbükey olduğunu gösterin. $f$ fonksiyonunu bir doğruya kısıtlayın, $\varphi(t) = f(x + t(y - x))$ alın, $\varphi'$ fonksiyonunun azalmayan olduğunu gösterin ve N1'den, türevi azalmayan olan tek değişkenli türevlenebilir bir fonksiyonun dışbükey olduğunu hatırlayın.
:::

::: exercise exr:cvxf-logistic {level=2}
$a \ne 0$ olan bir $a \in \mathbb{R}^n$ vektörü ve $b \in \{ -1, 1 \}$ etiketi için $\ell(x) = \log(1 + e^{-b \langle a, x \rangle})$ tek bir örneğin lojistik kaybı olsun.

1. $u = b \langle a, x \rangle$ ve $\sigma(u) = 1 / (1 + e^{-u})$ için $\nabla^2 \ell(x) = \sigma(u) \sigma(-u) \, a a^{\mathsf T}$ olduğunu gösterin.
2. $\ell$ fonksiyonunun dışbükey ve $L = \frac14 \lVert a \rVert^2$ ile L-pürüzsüz olduğunu ve bu $L$ değerinin en iyi sabit olduğunu gösterin.
3. $\ell$ fonksiyonunun kuvvetli dışbükey olmadığını gösterin. $\ell(x) + \frac{\lambda}{2} \lVert x \rVert^2$ fonksiyonunun $\mu$ ve $L$ değerleri nedir?
:::

::: exercise exr:cvxf-self-conjugate {level=2}
$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ has bir fonksiyon olsun ve $f^* = f$ olsun. $f(x) = \frac12 \lVert x \rVert^2$ olduğunu gösterin. Önce @eq:cvxf-fenchel-young eşitsizliğini $y = x$ için kullanın. Sonra $g \le h$ ise $h^* \le g^*$ olduğunu gösterin.
:::

::: exercise exr:cvxf-norm-conjugate {level=2}
$\lVert \cdot \rVert$, $\mathbb{R}^n$ üzerinde bir norm olsun ve dual normu $\lVert y \rVert_* = \sup_{\lVert x \rVert \le 1} \langle y, x \rangle$ olsun.

1. $\lVert \cdot \rVert$ normunun dışbükey eşleniğinin, $\lVert y \rVert_* \le 1$ iken $0$, aksi halde $+\infty$ olduğunu gösterin.
2. $\lVert \cdot \rVert_1$ normunun dual normunun $\lVert \cdot \rVert_\infty$ olduğunu ve Öklid normunun kendi dual normu olduğunu gösterin.
3. $\frac12 \lVert x \rVert_1^2$ fonksiyonunun dışbükey eşleniğini bulun.
:::

::: exercise exr:cvxf-subdifferential-sum {level=2}
$f_1, f_2$, $\mathbb{R}^n$ üzerinde dışbükey ve sonlu olsun. Şu kapsamaları ispatlayın: $\partial f_1(x) + \partial f_2(x) \subseteq \partial (f_1 + f_2)(x)$; kural 4'teki gibi bir $\phi$ ile $h(x) = \phi(Ax + b)$ için $A^{\mathsf T} \partial \phi(Ax + b) \subseteq \partial h(x)$; ve $f_1(x) = f_2(x)$ olduğunda, $\partial f_1(x) \cup \partial f_2(x)$ kümesinin dışbükey örtüsünün $\partial \max(f_1, f_2)(x)$ içinde olması.
:::

::: exercise exr:cvxf-linear-fractional {level=2}
$P = \{ x : Gx \le h \}$ sınırlı bir çokyüzlü olsun ve $P$ üzerinde $c^{\mathsf T} x + d > 0$ olsun. $P$ üzerinde $(a^{\mathsf T} x + b) / (c^{\mathsf T} x + d)$ ifadesini minimize etme problemini ele alın. $s = 1 / (c^{\mathsf T} x + d)$ ve $z = s x$ alın. Problemin şu doğrusal programa denk olduğunu gösterin:
$$ \text{minimize edin: } a^{\mathsf T} z + b s \quad \text{kısıtlar: } Gz \le h s , \ c^{\mathsf T} z + d s = 1 , \ s \ge 0 . $$
:::

::: exercise exr:cvxf-legendre-compute {level=2 compute=true}
`examples/C4/convfn` paketinin `Conjugate` fonksiyonunu kullanın.

1. $f(x) = \frac13 \lvert x \rvert^3$ fonksiyonunu $-3, -2.99, \dots, 3$ ızgarasında örnekleyin ve dışbükey eşleniğini $-4, -3.99, \dots, 4$ eğimlerinde hesaplayın. Sonucu $\frac23 \lvert y \rvert^{3/2}$ ile karşılaştırın. Hata en çok nerededir ve neden?
2. $[0, 4\pi]$ üzerinde $\cos x$ örneklerinin çift eşleniğini hesaplayın ve $\cos x$ ile birlikte çizin. İkisi hangi aralıklarda aynıdır?
:::

::: exercise exr:cvxf-lean-convex {level=2 lean=true}
Mathlib, `s` kümesi üzerinde dışbükey bir `f` fonksiyonu için `ConvexOn ℝ s f` yazar. $x^2 + \lvert x \rvert$ fonksiyonunun $\mathbb{R}$ üzerinde dışbükey olduğunu ispatlayın. $x^2$ için `Even.convexOn_pow`, $\lVert x \rVert = \lvert x \rvert$ için `convexOn_univ_norm` ve toplam için `ConvexOn.add` kullanın.

```lean
import Mathlib

theorem convexOn_sq_add_norm :
    ConvexOn ℝ Set.univ (fun x : ℝ => x ^ 2 + ‖x‖) := by
  sorry
```
:::

::: lean exr:cvxf-lean-convex
:::

::: exercise exr:cvxf-first-order-proof {level=3}
@thm:cvxf-first-order teoreminin 2. maddesini ispatlayın. $f$, açık bir dışbükey $C$ kümesi üzerinde türevlenebilir olsun.

1. @eq:cvxf-first-order eşitsizliği $x \ne y$ için kesin olsun. $x \ne y$, $0 < t < 1$ ve $z = (1 - t) x + t y$ olsun. Kesin eşitsizliği $z$ noktasında $x$ ve $y$ noktalarına uygulayın ve iki sonucu $1 - t$ ve $t$ ağırlıklarıyla toplayın. $f$ fonksiyonunun kesin dışbükey olduğu sonucuna varın.
2. $f$ kesin dışbükey ve $x \ne y$ olsun. Teoremin 1. maddesini $x$ noktasında, $x$ ile $y$ noktalarının orta noktası $m$ için uygulayın ve $f(m) < \frac12 f(x) + \frac12 f(y)$ ile karşılaştırın.
3. $x^4$ fonksiyonu kesin dışbükeydir ve $f''(0) = 0$ olur. Teoremin 2. maddesini bu fonksiyon için $x = 0$ noktasında kontrol edin ve @prop:cvxf-hessian-test içindeki Hesse testinin kesin dışbükeylik için neden karşıtının olmadığını söyleyin.
:::

::: exercise exr:cvxf-continuity-proof {level=3}
@thm:cvxf-continuity teoremini, ondan sonra verilen üç adımda ispatlayın. Adım 1'de $\delta$ sayısını, $x \pm \delta e_i$ köşeleri $\operatorname{dom} f$ kümesinin iç kısmında kalacak şekilde seçin. Sonra bu köşelere sahip, $B(x, \delta / \sqrt{n})$ yuvarını içeren çapraz politopu ve onun her noktasının köşelerinin bir dışbükey bileşimi olduğunu kullanın. Adım 3'te, $y \ne z$ olan $y, z \in B(x, r)$ için $w = z + r (z - y) / \lVert z - y \rVert$ alın ve $z$ noktasını $y$ ile $w$ noktalarının bir dışbükey bileşimi olarak yazın.
:::

::: exercise exr:cvxf-cocoercive-proof {level=3}
@prop:cvxf-cocoercive önermesini, ondan sonra verilen fikirle ispatlayın.

1. $g(z) = f(z) - \langle \nabla f(x), z \rangle$ fonksiyonunun dışbükey ve L-pürüzsüz olduğunu ve minimumunu $z = x$ noktasında aldığını gösterin.
2. @eq:cvxf-sufficient-decrease eşitsizliğini $g$ fonksiyonuna $y$ noktasında uygulayarak $f(x) \le f(y) - \langle \nabla f(x), y - x \rangle - \frac{1}{2L} \lVert \nabla f(y) - \nabla f(x) \rVert^2$ eşitsizliğini elde edin.
3. $x$ ile $y$ noktalarının yerlerini değiştirin ve toplayın.
:::

::: exercise exr:cvxf-fenchel-history {level=4 source=fenchel1949}
Fenchel'in 1949 tarihli makalesi, bir dışbükey fonksiyonun eşleniğini @def:cvxf-conjugate içindeki gibi tanımladı. Ondan önce mekanikte Legendre dönüşümü kullanılıyordu: $f'' > 0$ olan ve $f'$ fonksiyonu $\mathbb{R}$ üzerine olan, $\mathbb{R}$ üzerinde $C^2$ bir $f$ fonksiyonu için dönüşüm, $f'(x) = y$ olmak üzere $g(y) = x y - f(x)$ ile verilir.

1. $g = f^*$ olduğunu, $g' = (f')^{-1}$ olduğunu ve $g$ fonksiyonunun Legendre dönüşümünün $f$ olduğunu gösterin.
2. $L(v) = \frac12 m v^2$, $m$ kütleli serbest bir parçacığın Lagrange fonksiyonu olsun. Onun Legendre dönüşümünü, yani $p$ momentumu cinsinden enerji olan $H(p)$ fonksiyonunu bulun.
:::
