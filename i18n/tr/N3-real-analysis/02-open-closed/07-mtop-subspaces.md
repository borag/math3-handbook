---
title: Alt uzaylar
source: content/N3-real-analysis/02-open-closed/07-mtop-subspaces.md
source_hash: "be50b856"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $X$ metrik uzayının $Y$ alt kümesi, alt uzay metriğiyle (@def:ms-subspace-metric) bir metrik uzaydır, bu yüzden kendi açık kümeleri vardır. Bunlar $X$'in açık kümelerinden farklıdır. $[0, 1)$ aralığı $\mathbb{R}$ içinde açık değildir, ama $Y = [0, 1]$ uzayında $0$ merkezli $B_Y(0, \tfrac12) = [0, \tfrac12)$ yuvarı $[0, 1)$ içinde kalır ve $[0, 1)$, $Y$ içinde açıktır (@fig:mtop-relative-open).

::: definition def:mtop-relatively-open (Göreli açık küme)
$Y \subseteq X$ alt uzay metriğiyle donatılmış olsun. $U \subseteq Y$ kümesi $Y$ metrik uzayının bir açık kümesi ise $U$'ya $Y$ **içinde açık** ya da $Y$ içinde **göreli açık** (relatively open) denir. Bir kümenin $Y$ içindeki tümleyeni $Y$ içinde açıksa bu kümeye $Y$ içinde kapalı denir.
:::

::: lean def:mtop-relatively-open
:::

$Y$'nin bir yuvarı, $X$'in aynı merkezli bir yuvarının $Y$ üzerindeki izidir: $B_Y(y, r) = Y \cap B(y, r)$, çünkü iki küme de $Y$'nin $y$'ye uzaklığı $r$'den küçük olan noktalarını içerir. Bu, $Y$'nin açık kümelerini $X$'in açık kümelerinden verir.

::: proposition prop:mtop-relatively-open (Bir alt uzayın açık kümeleri)
$Y \subseteq X$ olsun. $U \subseteq Y$ kümesi ancak ve ancak $X$ içinde açık bir $V$ kümesi için $U = Y \cap V$ ise $Y$ içinde açıktır. $C \subseteq Y$ kümesi ancak ve ancak $X$ içinde kapalı bir $F$ kümesi için $C = Y \cap F$ ise $Y$ içinde kapalıdır.
:::

::: proof
$V$, $X$ içinde açık olsun ve $y \in Y \cap V$ alalım. Bir $B(y, r)$ yuvarı $V$ içinde kalır, bu yüzden $B_Y(y, r) = Y \cap B(y, r)$ kümesi $Y \cap V$ içinde kalır. Böylece $Y \cap V$, $Y$ içinde açıktır. Tersine, $U$ kümesi $Y$ içinde açık olsun. Her $y \in U$ için $B_Y(y, r_y) \subseteq U$ olacak şekilde $r_y > 0$ seçelim ve $V$, $X$'in $B(y, r_y)$ yuvarlarının birleşimi olsun. O zaman $V$, $X$ içinde açıktır ve $Y \cap V$, $Y \cap B(y, r_y) = B_Y(y, r_y)$ kümelerinin birleşimidir; bu da $U$'dur.

Kapalı kümeler için tümleyenleri alın: $Y \setminus (Y \cap V) = Y \cap (X \setminus V)$.
:::

::: lean prop:mtop-relatively-open
:::

::: figure fig:mtop-relative-open {fig=n3-mtop-relative-open width=0.8}
$[0, 1)$ aralığı $Y = [0, 1]$ içinde açıktır, çünkü $\mathbb{R}$'nin $(-1, 1)$ açık aralığının $Y$ üzerindeki izidir. $Y$'nin $0$ merkezli ve $\tfrac12$ yarıçaplı yuvarı $[0, \tfrac12)$'dir; bu, $\mathbb{R}$'nin $(-\tfrac12, \tfrac12)$ yuvarının yarısıdır.
:::

::: example ex:mtop-subspace-examples (Alt uzayların açık ve kapalı kümeleri)
1. $Y = [0, 1]$ içinde $[0, 1) = Y \cap (-1, 1)$ kümesi açıktır. $(\tfrac12, 1]$ kümesi $Y$ içinde açık, $[0, \tfrac12]$ kümesi $Y$ içinde kapalıdır.
2. $Y = \mathbb{Q}$ içinde $A = \{ q \in \mathbb{Q} : q^2 < 2 \}$ kümesi hem açık hem kapalıdır. Bu küme $\mathbb{Q} \cap (-\sqrt2, \sqrt2)$ ve aynı zamanda $\mathbb{Q} \cap [-\sqrt2, \sqrt2]$ kümesidir, çünkü $\pm\sqrt2$ rasyonel değildir. Yani $\mathbb{Q}$, $A$ ve tümleyeni olmak üzere iki açık parçaya ayrılır ve Bölüm 6, $\mathbb{Q}$'nun bağlantılı olmadığını söyler.
3. $Y = \mathbb{Z}$ içinde her $\{n\} = \mathbb{Z} \cap (n - \tfrac12, n + \tfrac12)$ kümesi açıktır. Dolayısıyla $\mathbb{Z}$'nin her alt kümesi, ayrık bir uzaydaki gibi, $\mathbb{Z}$ içinde açıktır.
:::

$Y$, $X$ içinde açıksa $Y$'nin bir alt kümesi ancak ve ancak $X$ içinde açıksa $Y$ içinde açıktır, çünkü o zaman $Y \cap V$, $X$'in iki açık kümesinin kesişimidir. Aynı biçimde, $Y$, $X$ içinde kapalıysa, $Y$ içinde kapalı olan kümeler, $X$ içinde kapalı olup $Y$ içinde kalan kümelerdir. $A \subseteq Y$ kümesinin $Y$ içindeki kapanışı $Y \cap \overline{A}$'dır; burada $\overline{A}$, $X$ içindeki kapanıştır. Dolayısıyla $\mathbb{Q}$, $\mathbb{R}$ içinde yoğundur ve $\mathbb{Q}$ alt uzayı içindeki kapanışı $\mathbb{Q}$'nun kendisidir.

::: check chk:mtop-subspaces
1. $(0, 1]$, $Y = [-1, 1]$ içinde açık mıdır? $Y = [0, 1]$ içinde açık mıdır? $Y = (0, 2)$ içinde kapalı mıdır?
2. $\mathbb{R}$'nin $\{ 1/n : n \ge 1 \}$ alt uzayında tek noktalı her kümenin açık olduğunu ve $\{0\} \cup \{ 1/n : n \ge 1 \}$ içinde $\{0\}$ kümesinin açık olmadığını gösterin.
3. Düzlemin $\{ x \in \mathbb{R}^2 : x_2 = 0 \}$ alt uzayında açık kümeleri betimleyin.
:::

## R^n'den metrik uzaylara {#sec:mtop-link-n2 link=N2}

N2, Bölüm 2, $\mathbb{R}^n$'nin açık kümelerini yuvarlardan kurdu. Sonuçlarının bir kısmı yalnızca üçgen eşitsizliğini kullanır ve bu bölüm onları her metrik uzayda ispatladı. Diğerleri koordinatları ya da $\mathbb{R}$'nin tamlığını kullanır ve bazı metrik uzaylarda bozulur.

Her metrik uzayda geçerli olan sonuçlar şunlardır. Açık yuvarlar açık, kapalı yuvarlar kapalıdır (@prop:top-balls-open, burada @prop:mtop-ball-open). Birleşim ve kesişim kuralları geçerlidir (@prop:top-unions-intersections, burada @thm:mtop-open-set-algebra). İç, bir kümenin içindeki en büyük açık kümedir ve kapanış, onu çevreleyen en küçük kapalı kümedir (@prop:top-interior-closure, burada @thm:mtop-closure-limits). Bir küme ancak ve ancak yakınsak dizilerinin limitlerini içeriyorsa kapalıdır (@prop:top-closed-sequences, burada @thm:mtop-closed-sequential).

$\mathbb{R}^n$'ye ihtiyaç duyan sonuçlar şunlardır. Her koordinatta yakınsaklık metrikte yakınsaklığı verir (@prop:coordinatewise-convergence) ve $\ell^\infty$ bunun sonsuz sayıda koordinatta bozulduğunu gösterir. Her sınırlı dizinin yakınsak bir alt dizisi vardır (@thm:bolzano-weierstrass-rn) ve $\ell^\infty$'un $e^{(n)}$ dizisi bunun bozulduğunu gösterir. Her Cauchy dizisi yakınsar (@prop:top-cauchy-complete) ve Bölüm 3'ün gösterdiği gibi bu, $\mathbb{Q}$ içinde bozulur. Kapalı sınırlı kümeler kompakt kümelerdir (@thm:heine-borel) ve Bölüm 4, bunun $\ell^\infty$ ve $C[0, 1]$ içinde bozulduğunu gösterir. Bir yuvarın kapanışı kapalı yuvardır ve @ex:mtop-discrete-closure bunun ayrık bir uzayda bozulduğunu gösterir.
