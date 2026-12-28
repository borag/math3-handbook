---
title: Dışbükeyliği koruyan işlemler
source: content/C4-optimization/02-convex-functions/02-cvxf-operations.md
source_hash: "072f58e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:cvxf-convex eşitsizliğini her yeni fonksiyon için doğrudan kontrol etmek yavaştır. @sec:cvxs-sets kısmındaki dışbükey kümelerde olduğu gibi, dışbükeyliği koruyan işlemlerle basit fonksiyonlardan dışbükey fonksiyonlar kurmak daha hızlıdır. Bu kısımda bütün fonksiyonlar $\mathbb{R} \cup \{ +\infty \}$ içinde değer alır.

## Toplamlar, ölçekleme ve afin dönüşümler

::: proposition prop:cvxf-operations (Toplamlar ve afin yerine koyma)
1. $f_1, \dots, f_k$ dışbükey ve $w_1, \dots, w_k \ge 0$ ise $w_1 f_1 + \dots + w_k f_k$ dışbükeydir.
2. $f \colon \mathbb{R}^m \to \mathbb{R} \cup \{ +\infty \}$ dışbükey, $A$ bir $m \times n$ matris ve $b \in \mathbb{R}^m$ ise $g(x) = f(Ax + b)$ fonksiyonu $\mathbb{R}^n$ üzerinde dışbükeydir.
:::

::: proof
1. $f_i$ için @eq:cvxf-convex eşitsizliğini $w_i \ge 0$ ile çarpın ve toplayın.
2. $x \mapsto Ax + b$ dönüşümü $(1 - t) x + t y$ noktasını $(1 - t)(Ax + b) + t (Ay + b)$ noktasına götürür. Böylece $g((1 - t) x + t y) = f((1 - t)(Ax + b) + t(Ay + b)) \le (1 - t) g(x) + t g(y)$ olur.
:::

::: lean prop:cvxf-operations
:::

Buna göre $\lVert Ax - b \rVert$, $\lambda \ge 0$ için $\lVert Ax - b \rVert^2 + \lambda \lVert x \rVert^2$ ve $\operatorname{lse}(Ax + b)$ dışbükeydir. İkinci fonksiyon, istatistikteki ridge cezalı en küçük kareler fonksiyonudur ve @sec:cvxf-strong-smooth kısmında yeniden karşımıza çıkar.

## Maksimumlar ve supremumlar

::: proposition prop:cvxf-supremum (Dışbükey fonksiyonların supremumu dışbükeydir) {lean="none: Lean has only real valued functions whose supremum is finite at each point of a convex set, not the case with the value +infinity"}
Sonsuz da olabilen bir $I$ kümesindeki her $i$ için $f_i$ dışbükey olsun. O zaman $f(x) = \sup_{i \in I} f_i(x)$ dışbükeydir.
:::

::: proof
$f$ fonksiyonunun epigrafı, epigrafların kesişimidir: ancak ve ancak her $i$ için $f_i(x) \le s$ ise $f(x) \le s$ olur. Dışbükey kümelerin kesişimi dışbükeydir, dolayısıyla @prop:cvxf-epigraph-convex uygulanır.
:::

Bu yüzden afin fonksiyonların supremumu dışbükeydir. @fig:cvxf-max-affine içindeki resim, $\mathbb{R}$ üzerinde beş afin fonksiyon durumunu gösterir. Bölüm 1 bunun karşıtını verir: @prop:cvxs-intersection-halfspaces gereğince kapalı bir dışbükey küme, onu içeren yarı uzayların kesişimidir ve @sec:cvxf-conjugate bunu epigrafa uygular.

::: figure fig:cvxf-max-affine {fig=c4-cvxf-max-affine width=0.8}
$-2x - 3$, $-x - 1$, $\frac12$, $x - 1$ ve $2x - 4$ beş afin fonksiyonunun maksimumu, dışbükey parçalı doğrusal bir fonksiyondur. Grafiğinin $(-2, 1)$, $(-\frac32, \frac12)$, $(\frac32, \frac12)$ ve $(3, 2)$ köşeleri vardır; aktif parça bu noktalarda değişir. $-2$, $-1$, $0$, $1$, $2$ eğimleri soldan sağa doğru artar.
:::

Türevlerle ele alınması zor iki supremum:

1. Simetrik bir matrisin en büyük özdeğeri. A2'nin Courant-Fischer teoremine (@thm:man-courant-fischer) göre $\lambda_{\max}(X) = \max_{\lVert v \rVert = 1} v^{\mathsf T} X v$ olur. Sabit her $v$ için $X \mapsto v^{\mathsf T} X v$ dönüşümü $\mathbb{S}^n$ üzerinde doğrusaldır. Bu yüzden $\lambda_{\max}$, $\mathbb{S}^n$ üzerinde dışbükeydir.
2. Bir $S$ kümesinin destek fonksiyonu $\sigma_S(y) = \sup_{x \in S} \langle y, x \rangle$, $y$'nin doğrusal fonksiyonlarının supremumu olduğu için dışbükeydir.

## Kısmi minimizasyon

Dışbükey fonksiyonların minimumu çoğunlukla dışbükey değildir: $\min(x^2, (x - 2)^2)$ fonksiyonunun iki vadisi vardır. Ama birlikte dışbükey bir fonksiyonun değişkenlerinin bir bloğu üzerinden alınan minimumu dışbükeydir.

::: proposition prop:cvxf-partial-min (Kısmi minimizasyon)
$f(x, y)$, $\mathbb{R}^n \times \mathbb{R}^m$ üzerinde dışbükey olsun ve $g(x) = \inf_y f(x, y)$ olsun. Her $x$ için $g(x) > -\infty$ ise $g$ dışbükeydir.
:::

::: proof
$x_1, x_2 \in \operatorname{dom} g$, $0 \le t \le 1$ ve $\varepsilon > 0$ olsun. $f(x_i, y_i) \le g(x_i) + \varepsilon$ olacak biçimde $y_1, y_2$ seçin. O zaman
$$ \begin{aligned} g((1 - t) x_1 + t x_2) &\le f((1 - t)(x_1, y_1) + t (x_2, y_2)) \\ &\le (1 - t) f(x_1, y_1) + t f(x_2, y_2) \\ &\le (1 - t) g(x_1) + t g(x_2) + \varepsilon . \end{aligned} $$
$\varepsilon > 0$ keyfî olduğundan $g$, @eq:cvxf-convex eşitsizliğini sağlar. $x_1$ ya da $x_2$ noktası $\operatorname{dom} g$ içinde değilse eşitsizlik açıktır.
:::

::: lean prop:cvxf-partial-min
:::

Boş olmayan bir dışbükey $C$ kümesine olan uzaklık bir örnektir. $f(x, y) = \lVert x - y \rVert + \iota_C(y)$ fonksiyonu birlikte dışbükeydir ve $y$ üzerinden infimumu $d(x, C) = \inf_{y \in C} \lVert x - y \rVert$ olur. Bu yüzden $d(\cdot, C)$ dışbükeydir. $C$ kapalı olduğunda infimum, @thm:cvxs-projection içindeki $P_C(x)$ izdüşümünde alınır.

## Perspektif

::: proposition prop:cvxf-perspective (Dışbükey bir fonksiyonun perspektifi) {lean="none: Lean has only a real valued convex function on the whole space, not a function with the value +infinity"}
$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ dışbükey olsun. O zaman perspektifi $g(x, s) = s f(x / s)$, $s > 0$ için $\mathbb{R}^n \times (0, \infty)$ üzerinde dışbükeydir.
:::

::: proof
$(x, s)$ ve $(y, r)$ için $s, r > 0$ olsun, $0 \le t \le 1$ alın ve $\sigma = (1 - t) s + t r > 0$ yazın. $\alpha = (1 - t) s / \sigma$ ve $\beta = t r / \sigma$ ağırlıkları negatif değildir ve toplamları 1'dir. Ayrıca $((1 - t) x + t y) / \sigma = \alpha (x / s) + \beta (y / r)$ olur. Böylece
$$ g((1 - t)(x, s) + t (y, r)) = \sigma f(\alpha (x / s) + \beta (y / r)) \le \sigma \alpha f(x / s) + \sigma \beta f(y / r) = (1 - t) g(x, s) + t g(y, r) . $$
:::

$f(x) = x^{\mathsf T} x$ fonksiyonunun perspektifi $x^{\mathsf T} x / s$ olup $s > 0$ üzerinde dışbükeydir. $-\log x$ fonksiyonunun perspektifi $s \log (s / x)$ göreli entropidir ve $(x, s)$ çiftine göre dışbükeydir.

## Bileşke

Dışbükey fonksiyonların bileşkesi dışbükey olmak zorunda değildir: $e^{-x}$ dışbükeydir ama $e^{-(x^2)}$ değildir. Kural bir monotonluk koşulu gerektirir.

::: proposition prop:cvxf-composition (Bileşke kuralları)
$g \colon \mathbb{R}^n \to \mathbb{R}$ ve $h \colon \mathbb{R} \to \mathbb{R}$ olsun ve $f = h \circ g$ alın.

1. $g$ dışbükey, $h$ dışbükey ve azalmayan ise $f$ dışbükeydir.
2. $g$ içbükey, $h$ dışbükey ve artmayan ise $f$ dışbükeydir.
:::

::: proof
1. $g$ dışbükey olduğundan $g((1 - t) x + t y) \le (1 - t) g(x) + t g(y)$ olur. $h$ azalmayan ve dışbükey olduğundan şu geçerlidir:
$$ h(g((1 - t) x + t y)) \le h((1 - t) g(x) + t g(y)) \le (1 - t) h(g(x)) + t h(g(y)) . $$
2. Burada $g((1 - t) x + t y) \ge (1 - t) g(x) + t g(y)$ olur ve $h$ artmayandır, bu yüzden madde 1'in ilk eşitsizliği yine geçerlidir.
:::

::: lean prop:cvxf-composition
:::

Böylece dışbükey bir $g$ için $e^{g(x)}$ dışbükeydir. İçbükey bir $g$'nin pozitif olduğu yerde $1 / g(x)$ de dışbükeydir, çünkü $1/u$, $u > 0$ üzerinde dışbükey ve azalandır. Aynı ispat, birden çok değişkenli $h$ için de çalışır: $h$, $g_i$'si dışbükey olan her argümanda azalmayan, $g_i$'si içbükey olan her argümanda artmayan olmalıdır. $h = \operatorname{lse}$ alındığında bu, dışbükey $g_i$ için $\log \sum_i e^{g_i(x)}$ ifadesinin dışbükey olduğunu gösterir.

::: check chk:cvxf-operations
Bu kısımdaki kuralları kullanarak $f(x) = \max(\lVert x \rVert, \, 1 - x_1) + (x_1 + x_2)^2$ fonksiyonunun $\mathbb{R}^2$ üzerinde dışbükey olduğunu gösterin.
:::
