---
title: Alıştırmalar
source: content/N2-multivariable-calculus/02-open-sets-continuity/exercises.md
source_hash: "78405610"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:top-open-closed-practice {level=1}
Her kümenin açık mı, kapalı mı, ikisi birden mi yoksa hiçbiri mi olduğuna ve kompakt olup olmadığına karar verin. Her durumda bir gerekçe verin.

1. $\mathbb{R}^2$ içinde $\{(x, y) : x > 0, \ y \ge 0\}$.
2. $\{(x, y) : x^2 + y^2 = 1\}$ çemberi.
3. Koordinatları tam sayı olan noktaların $\mathbb{Z}^2$ kümesi.
4. $\{(x, y) : 0 < x < 1\}$ şeridi.
5. $\{(x, y, z) : x + y + z \le 1, \ x, y, z \ge 0\}$ kümesi.
:::

::: exercise exr:top-interior-practice {level=1}
$\mathbb{R}^2$ içinde her kümenin içini, kapanışını ve sınırını bulun.

1. $\{(x, y) : 0 < x^2 + y^2 < 1\}$ delinmiş diski.
2. $\{(x, y) : y > 0\} \cup \{(0, 0)\}$ kümesi.
3. $\{(1/k, 0) : k = 1, 2, 3, \dots\}$ kümesi.
:::

::: exercise exr:top-sequence-practice {level=1}
$\mathbb{R}^2$ ya da $\mathbb{R}^3$ içinde her dizinin limitini bulun ya da limiti olmadığını gösterin.

1. $\mathbf{x}_k = \big( 1/k, \ (1 + 1/k)^k \big)$.
2. $\mathbf{x}_k = \big( (\sin k)/k, \ 2^{-k}, \ k/(k + 1) \big)$.
3. $\mathbf{x}_k = \big( \cos(\pi k), \ 1/k \big)$. Limitleri farklı iki alt dizi bulun.
:::

::: exercise exr:top-continuity-practice {level=1}
1. $f(x, y) = \dfrac{x^2 + y}{x^2 + y^2 - 1}$ fonksiyonu nerede süreklidir?
2. $\lim_{(x, y) \to (1, 2)} \dfrac{xy - 2}{x + y}$ limitini bulun.
3. $\lim_{(x, y) \to (0, 0)} \dfrac{x^3}{x^2 + y^2} = 0$ olduğunu gösterin. Kutupsal koordinatları kullanın.
:::

::: exercise exr:top-connected-practice {level=1}
$\mathbb{R}^2$ içindeki şu kümelerden hangilerinin dışbükey, hangilerinin yol bağlantılı olduğuna karar verin.

1. $[0, 1]^2$ kapalı karesi.
2. İki eksenin birleşimi $\{(x, y) : xy = 0\}$.
3. $\{(x, y) : xy = 1\}$ hiperbolü.
4. Kapalı birim diski çıkarılmış düzlem.
:::

::: exercise exr:top-closure-ball {level=2}
$\mathbf{a} \in \mathbb{R}^n$ ve $r > 0$ olsun. $B(\mathbf{a}, r)$ açık yuvarının kapanışının $\overline{B}(\mathbf{a}, r)$ kapalı yuvarı olduğunu ve sınırının $\{\mathbf{x} : \lVert \mathbf{x} - \mathbf{a} \rVert = r\}$ küresi olduğunu ispatlayın. 1'e yakın $t < 1$ için $\mathbf{a} + t(\mathbf{x} - \mathbf{a})$ noktalarını kullanın.
:::

::: exercise exr:top-unions-fail {level=2}
1. $\mathbb{R}$ içinde, birleşimi kapalı olmayan $F_1, F_2, \dots$ kapalı kümeleri verin.
2. $\mathbb{R}^2$ içinde, kesişimi açık olmayan $U_1, U_2, \dots$ açık kümeleri verin.
3. $k \ge 1$ için $\overline{B}(\mathbf{0}, 1 - 1/k)$ kapalı yuvarlarının birleşimi açık mıdır, kapalı mıdır, yoksa hiçbiri midir?
:::

::: exercise exr:top-limits-two-var {level=2}
$(0, 0)$ noktasında her limiti bulun ya da limitin var olmadığını gösterin.

1. $\dfrac{xy}{x^2 + y^2}$.
2. $\dfrac{x^2 y^2}{x^2 + y^2}$.
3. $\dfrac{x^2 y}{x^4 + y^2}$.
4. $\dfrac{\sin(x^2 + y^2)}{x^2 + y^2}$.
:::

::: exercise exr:top-extension {level=2}
$(x, y) \ne (0, 0)$ için $f(x, y) = \dfrac{x^3 - y^3}{x^2 + y^2}$ olsun. $f$ fonksiyonunun orijinde bir limiti olduğunu ve $f(0, 0)$ bu limite eşit alındığında $f$ fonksiyonunun $\mathbb{R}^2$ üzerinde sürekli olduğunu gösterin. Sonra @ex:top-limit-along-lines örneğindeki fonksiyonun böyle bir sürekli genişlemesi olmadığını gösterin.
:::

::: exercise exr:top-graph-closed {level=2}
$g \colon \mathbb{R} \to \mathbb{R}$ sürekli olsun.

1. $\{(x, g(x)) : x \in \mathbb{R}\}$ grafiğinin $\mathbb{R}^2$ içinde kapalı olduğunu ispatlayın. $(x, y) \mapsto y - g(x)$ fonksiyonuyla @prop:top-preimages önermesini kullanın.
2. Grafiğin üstündeki $\{(x, y) : y > g(x)\}$ bölgesinin açık olduğunu ispatlayın.
3. Sürekli olmayan ve grafiği kapalı olan bir $g$ fonksiyonu verin.
:::

::: exercise exr:top-uniform-practice {level=2}
1. $\mathbf{x} \mapsto \lVert \mathbf{x} \rVert$ fonksiyonunun $\mathbb{R}^n$ üzerinde düzgün sürekli olduğunu ispatlayın.
2. $f(x, y) = 1/(x^2 + y^2)$ fonksiyonunun $\{0 < x^2 + y^2 < 1\}$ delinmiş diski üzerinde düzgün sürekli olmadığını ispatlayın.
3. Madde 2'deki $f$ fonksiyonu $\{1/4 \le x^2 + y^2 \le 1\}$ dairesel halkası üzerinde düzgün sürekli midir?
:::

::: exercise exr:top-compact-lean {level=2 lean=true}
Mathlib'de $\overline{B}(\mathbf{a}, r)$ kapalı yuvarı `Metric.closedBall a r` ile yazılır ve bir `K` kümesi `IsCompact K` sağlandığında kompakttır. Lean'de `EuclideanSpace ℝ (Fin 2)` uzayının her kapalı yuvarının kompakt olduğunu ispatlayın. Sonra, @thm:heine-borel teoremindeki gibi, bu uzayın her kapalı ve sınırlı kümesinin kompakt olduğunu ispatlayın.
:::

::: lean exr:top-compact-lean
:::

::: exercise exr:top-image-compact {level=3}
$K \subseteq \mathbb{R}^n$ kompakt ve $\mathbf{f} \colon K \to \mathbb{R}^m$ sürekli olsun.

1. $\mathbf{f}(K)$ görüntüsünün kompakt olduğunu ispatlayın.
2. @thm:extreme-value-rn teoremini, madde 1'den ve $\mathbb{R}$'nin boş olmayan her kompakt kümesinin supremumunu içerdiği bilgisinden çıkarın.
3. Kapalı bir kümenin sürekli bir dönüşüm altındaki görüntüsünün kapalı olmak zorunda olmadığını bir örnekle gösterin.
:::

::: exercise exr:top-distance-closed-set {level=3}
$F \subseteq \mathbb{R}^n$ kapalı ve boş olmayan bir küme olsun ve $d_F(\mathbf{x}) = \inf \{ \lVert \mathbf{x} - \mathbf{y} \rVert : \mathbf{y} \in F \}$ olsun.

1. $|d_F(\mathbf{x}) - d_F(\mathbf{z})| \le \lVert \mathbf{x} - \mathbf{z} \rVert$ olduğunu, dolayısıyla $d_F$ fonksiyonunun düzgün sürekli olduğunu ispatlayın.
2. İnfimuma ulaşıldığını ispatlayın: $\lVert \mathbf{x} - \mathbf{y} \rVert = d_F(\mathbf{x})$ olacak biçimde bir $\mathbf{y} \in F$ vardır.
3. Ancak ve ancak $\mathbf{x} \in F$ ise $d_F(\mathbf{x}) = 0$ olduğunu ispatlayın.
4. $K$ kompakt, $F$ kapalı ve $K \cap F$ boş olsun. $\lVert \mathbf{x} - \mathbf{y} \rVert \ge \delta$ eşitsizliğini her $\mathbf{x} \in K$ ve $\mathbf{y} \in F$ için sağlayan bir $\delta > 0$ bulunduğunu ispatlayın. Bunun iki ayrık kapalı küme için bozulabileceğini gösterin.
:::

::: exercise exr:top-open-connected {level=3}
$U \subseteq \mathbb{R}^n$ açık ve boş olmayan bir küme olsun ve $U$ kümesinin birbirinden ayrık, boş olmayan iki açık kümenin birleşimi olmadığını varsayın. $U$ kümesinin yol bağlantılı olduğunu ispatlayın. Bir $\mathbf{a} \in U$ noktası sabitleyin ve $V$, $U$'nun, $U$ içindeki bir yolla $\mathbf{a}$'ya birleştirilen noktalarının kümesi olsun. $V$ ve $U \setminus V$ kümelerinin ikisinin de açık olduğunu gösterin.
:::

::: exercise exr:top-sine-curve {level=3}
$G = \{(x, \sin(1/x)) : 0 < x \le 1\}$ olsun ve $A = G \cup \{(0, y) : -1 \le y \le 1\}$ alın.

1. $G$ kümesinin yol bağlantılı olduğunu ve $A$ kümesinin $G$ kümesinin kapanışı olduğunu, dolayısıyla $A$ kümesinin kompakt olduğunu ispatlayın.
2. $A$ içinde $(0, 0)$ noktasını $(1, \sin 1)$ noktasına birleştiren hiçbir yol bulunmadığını ispatlayın.
:::

::: exercise exr:top-lebesgue-number {level=4 source=lebesgue1904}
$K \subseteq \mathbb{R}^n$ kompakt olsun ve $\mathcal{U}$, birleşimi $K$ kümesini içeren açık kümelerden oluşan bir aile olsun.

1. Her $\mathbf{x} \in K$ için $B(\mathbf{x}, \lambda)$ yuvarının $\mathcal{U}$ ailesinin bir kümesi içinde kalacağı bir $\lambda > 0$ sayısı bulunduğunu ispatlayın. Böyle bir $\lambda$ sayısına örtünün bir Lebesgue sayısı denir.
2. $\mathcal{U}$ ailesinin sonlu sayıda kümesinin $K$ kümesini örttüğünü çıkarın.
:::
