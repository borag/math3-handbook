---
title: Açık ve kapalı kümeler
source: content/N2-multivariable-calculus/02-open-sets-continuity/01-top-open-sets.md
source_hash: "7919786c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğru üzerinde bir açık aralığın her noktasının iki yanında boşluk vardır, kapalı bir aralık ise uç noktalarını içerir. $\mathbb{R}^n$ içinde aralıklar yuvarlara, uç noktalar da bir kümenin kenarına dönüşür.

::: definition def:open-ball (Açık yuvar ve kapalı yuvar)
$\mathbf{a} \in \mathbb{R}^n$ ve $r > 0$ olsun. Merkezi $\mathbf{a}$, yarıçapı $r$ olan **açık yuvar** (open ball) şu kümedir:
$$ B(\mathbf{a}, r) = \{ \mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} - \mathbf{a} \rVert < r \} , $$
**kapalı yuvar** (closed ball) ise $\overline{B}(\mathbf{a}, r) = \{ \mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} - \mathbf{a} \rVert \le r \}$ kümesidir.
:::

::: lean def:open-ball
:::

$\mathbb{R}$ içinde $B(a, r)$ açık yuvarı $(a - r, a + r)$ aralığıdır. $\mathbb{R}^2$ içinde çemberi olmayan bir disk, $\mathbb{R}^3$ içinde de küresi olmayan dolu bir yuvardır. Tanım Öklid normunu kullanır. Maksimum normunun bir yuvarı bir kare ya da bir küptür ve @thm:norms-equivalent gereğince bir normun her yuvarı, öbür normun aynı merkezli bir yuvarını içerir. Bu yüzden bu bölümün, bir kümenin içinde bir yuvar bulunmasından başka bir şey istemeyen bütün kavramları $\mathbb{R}^n$ üzerindeki her norm için aynıdır.

::: definition def:open-set (Açık küme)
Her $\mathbf{a} \in U$ için $B(\mathbf{a}, r) \subseteq U$ olacak biçimde bir $r > 0$ varsa $U \subseteq \mathbb{R}^n$ kümesine **açık** (open) denir.
:::

::: lean def:open-set
:::

::: definition def:closed-set (Kapalı küme)
Tümleyeni $\mathbb{R}^n \setminus F$ açık olan $F \subseteq \mathbb{R}^n$ kümesine **kapalı** (closed) denir.
:::

::: lean def:closed-set
:::

$r$ yarıçapı noktaya bağlı olabilir. Açık bir diskin kenarına yakın yerlerde yarıçap küçük olmalıdır ama hiçbir zaman 0 olmaz.

::: proposition prop:top-balls-open (Açık yuvarlar açıktır, kapalı yuvarlar kapalıdır)
Her $\mathbf{a} \in \mathbb{R}^n$ ve $r > 0$ için $B(\mathbf{a}, r)$ yuvarı açık, $\overline{B}(\mathbf{a}, r)$ yuvarı kapalıdır.
:::

::: proof
$\mathbf{x} \in B(\mathbf{a}, r)$ ve $s = r - \lVert \mathbf{x} - \mathbf{a} \rVert > 0$ olsun. $\mathbf{y} \in B(\mathbf{x}, s)$ için üçgen eşitsizliği şunu verir:
$$ \lVert \mathbf{y} - \mathbf{a} \rVert \le \lVert \mathbf{y} - \mathbf{x} \rVert + \lVert \mathbf{x} - \mathbf{a} \rVert < s + \lVert \mathbf{x} - \mathbf{a} \rVert = r , $$
yani $B(\mathbf{x}, s) \subseteq B(\mathbf{a}, r)$. Kapalı yuvar için $\mathbf{x}$ tümleyenin bir noktası olsun, yani $\lVert \mathbf{x} - \mathbf{a} \rVert > r$ olsun, ve $s = \lVert \mathbf{x} - \mathbf{a} \rVert - r > 0$ alalım. $\mathbf{y} \in B(\mathbf{x}, s)$ için şu geçerlidir:
$$ \lVert \mathbf{y} - \mathbf{a} \rVert \ge \lVert \mathbf{x} - \mathbf{a} \rVert - \lVert \mathbf{x} - \mathbf{y} \rVert > \lVert \mathbf{x} - \mathbf{a} \rVert - s = r . $$
Böylece $B(\mathbf{x}, s)$ tümleyenin içinde kalır ve tümleyen açıktır.
:::

::: lean prop:top-balls-open
:::

::: example ex:top-open-closed-sets (Açık, kapalı ya da hiçbiri)
1. $\{(x, y) : y > 0\}$ yarı düzlemi açıktır: $b > 0$ olan bir $(a, b)$ noktası için $B((a, b), b)$ yuvarı bu kümenin içinde kalır, çünkü yuvarın her noktasında $|y - b| < b$ olur.
2. $\{(x, y) : y \ge 0\}$ yarı düzlemi kapalıdır, çünkü tümleyeni $\{y < 0\}$ aynı gerekçeyle açıktır.
3. $\{(x, y) : 0 < x \le 1\}$ kümesi ne açık ne kapalıdır. $(1, 0)$ çevresindeki her yuvar $x > 1$ olan noktalar içerir, bu yüzden küme açık değildir. Tümleyenin bir noktası olan $(0, 0)$ çevresindeki her yuvar kümenin noktalarını içerir, bu yüzden tümleyen açık değildir.
4. Tek bir noktadan oluşan $\{\mathbf{a}\}$ kümesi kapalıdır, çünkü tümleyeni açıktır: $\mathbf{x} \ne \mathbf{a}$ için $B(\mathbf{x}, \lVert \mathbf{x} - \mathbf{a} \rVert)$ yuvarı $\mathbf{a}$'yı içermez.
5. Bütün $\mathbb{R}^n$ uzayı ve $\varnothing$ boş kümesi hem açık hem kapalıdır. Boş küme açıktır, çünkü test edilecek hiçbir noktası yoktur.
:::

::: pitfall
“Kapalı”, “açık”ın karşıtı değildir. @ex:top-open-closed-sets örneğinin gösterdiği gibi bir küme açık, kapalı, ikisi birden ya da hiçbiri olabilir. Bir kümenin kapalı olduğunu ispatlamak için tümleyeninin açık olduğunu gösterin ya da @sec:top-sequences kısmındaki dizilerle testi kullanın.
:::

::: proposition prop:top-unions-intersections (Birleşimler ve kesişimler)
1. Açık kümelerden oluşan herhangi bir ailenin birleşimi açıktır ve sonlu sayıda açık kümenin kesişimi açıktır.
2. Kapalı kümelerden oluşan herhangi bir ailenin kesişimi kapalıdır ve sonlu sayıda kapalı kümenin birleşimi kapalıdır.
:::

::: proof
1. $\mathbf{a}$ birleşimdeyse kümelerden birinde, örneğin $U$ içindedir ve bir $B(\mathbf{a}, r) \subseteq U$ yuvarı birleşimin içinde kalır. $\mathbf{a}$, $U_1 \cap \dots \cap U_m$ içindeyse $B(\mathbf{a}, r_i) \subseteq U_i$ olan yuvarlar vardır. En küçük yarıçaplı, yani $r = \min(r_1, \dots, r_m) > 0$ yarıçaplı yuvar her $U_i$ içinde kalır.
2. De Morgan yasaları (@prop:sets-de-morgan-families) gereğince bir kesişimin tümleyeni tümleyenlerin birleşimidir, bir birleşimin tümleyeni de tümleyenlerin kesişimidir. Madde 1'i tümleyenlere uygulayın.
:::

::: lean prop:top-unions-intersections
:::

“Sonlu sayıda” sözü önemlidir. $k = 1, 2, 3, \dots$ için $B(\mathbf{0}, 1/k)$ açık yuvarlarının kesişimi $\{\mathbf{0}\}$ kümesidir ve bu küme açık değildir. $\overline{B}(\mathbf{0}, 1 - 1/k)$ kapalı yuvarlarının birleşimi $B(\mathbf{0}, 1)$ kümesidir ve bu küme kapalı değildir.

## İç, kapanış ve sınır

Her $A$ kümesinin en büyük bir açık parçası ve onu içeren en küçük bir kapalı küme vardır. Böylece $\mathbb{R}^n$ içindeki noktalar, @fig:top-interior-boundary içindeki resimdeki gibi üç türe ayrılır.

::: definition def:interior (İç)
Bir $B(\mathbf{a}, r)$ yuvarı $A$ içinde kalıyorsa $\mathbf{a}$ noktasına $A \subseteq \mathbb{R}^n$ kümesinin bir [iç noktası]{.idx} denir. $A$'nın iç noktalarının kümesine $A$'nın **iç**i (interior) denir ve $\operatorname{int} A$ ile gösterilir.
:::

::: lean def:interior
:::

::: definition def:closure (Kapanış)
Her $B(\mathbf{a}, r)$ yuvarı $A$'nın bir noktasını içerecek biçimdeki $\mathbf{a}$ noktalarının kümesine $A \subseteq \mathbb{R}^n$ kümesinin **kapanış**ı (closure) denir ve $\overline{A}$ ile gösterilir.
:::

::: lean def:closure
:::

::: definition def:boundary (Sınır)
$A \subseteq \mathbb{R}^n$ kümesinin **sınır**ı (boundary) $\partial A = \overline{A} \setminus \operatorname{int} A$ kümesidir. Bir $\mathbf{a}$ noktası, her $B(\mathbf{a}, r)$ yuvarı $A$'nın bir noktasını ve $A$'nın tümleyeninin bir noktasını içerdiğinde $\partial A$ içindedir.
:::

::: lean def:boundary
:::

::: figure fig:top-interior-boundary {fig=n2-interior-boundary width=0.6}
Düzlemde bir $A$ kümesi ve üç nokta. $\mathbf{a}$ iç noktası çevresindeki küçük bir disk $A$ içinde kalır. $\mathbf{b}$ sınır noktası çevresindeki her disk hem $A$ ile hem tümleyeniyle kesişir. $\mathbf{c}$ noktası çevresindeki küçük bir disk $A$ ile kesişmez, bu yüzden $\mathbf{c}$ kapanışta değildir.
:::

Düzlemin $D = B(\mathbf{0}, 1)$ açık birim diski için $\operatorname{int} D = D$ olur, kapanış $\overline{B}(\mathbf{0}, 1)$ kapalı diskidir ve sınır birim çemberdir. Kapalı diskin içi, kapanışı ve sınırı da bunlarla aynıdır. Bir kümenin sınırı büyük de olabilir. $A$, düzlemde iki koordinatı da rasyonel olan noktaların kümesi olsun. Rasyonel sayıların yoğunluğu (@thm:reals-rationals-dense) gereğince her yuvar hem $A$'nın noktalarını hem $A$'da olmayan noktaları içerir. Böylece $\operatorname{int} A = \varnothing$, $\overline{A} = \mathbb{R}^2$ ve $\partial A = \mathbb{R}^2$ olur.

::: proposition prop:top-interior-closure (İç ve kapanış)
$A \subseteq \mathbb{R}^n$ olsun. O zaman:

1. $\operatorname{int} A$ açıktır ve $A$ içinde kalan her açık küme $\operatorname{int} A$ içinde kalır;
2. $\overline{A}$ kapalıdır ve $A$'yı içeren her kapalı küme $\overline{A}$'yı içerir;
3. $A$ ancak ve ancak $A = \operatorname{int} A$ ise açıktır, ancak ve ancak $A = \overline{A}$ ise kapalıdır.
:::

::: proof
1. $\mathbf{a} \in \operatorname{int} A$ ve $B(\mathbf{a}, r) \subseteq A$ olsun. @prop:top-balls-open gereğince $B(\mathbf{a}, r)$ yuvarının her $\mathbf{x}$ noktasının bir $B(\mathbf{x}, s) \subseteq B(\mathbf{a}, r) \subseteq A$ yuvarı vardır, dolayısıyla $\mathbf{x} \in \operatorname{int} A$ olur. Böylece $B(\mathbf{a}, r) \subseteq \operatorname{int} A$ ve $\operatorname{int} A$ açıktır. $U \subseteq A$ açıksa $U$'nun her noktasının $U$ içinde, dolayısıyla $A$ içinde bir yuvarı vardır, bu yüzden $U \subseteq \operatorname{int} A$ olur.
2. Bir nokta ancak ve ancak çevresindeki bir yuvar $A$ ile kesişmiyorsa, yani $A^c$ tümleyeninin içinde kalıyorsa $\overline{A}$ içinde değildir. Bu yüzden $\overline{A}$'nın tümleyeni $\operatorname{int}(A^c)$ kümesidir; bu küme madde 1 gereğince açıktır ve $\overline{A}$ kapalıdır. $F \supseteq A$ kapalıysa $F^c$, $A^c$ içinde kalan açık bir kümedir; madde 1 gereğince $F^c \subseteq \operatorname{int}(A^c)$ olur ve $\overline{A} \subseteq F$ elde edilir.
3. $A$ açıksa madde 1, $U = A$ için $A \subseteq \operatorname{int} A$ verir; $\operatorname{int} A \subseteq A$ ise her zaman geçerlidir. Tersine, $A = \operatorname{int} A$ ise $A$ madde 1 gereğince açıktır. Kapalı kümelerle ilgili ifade madde 2'den aynı biçimde çıkar.
:::

::: lean prop:top-interior-closure
:::

::: check chk:top-open-sets
1. $\{(x, y) : x^2 + y^2 < 1, \ x \ne 0\}$ kümesi açık mıdır? Kapalı mıdır?
2. $\mathbb{R}^2$ içindeki $[0, 1) \times \{0\}$ aralığının içini, kapanışını ve sınırını bulun.
:::
