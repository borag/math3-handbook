---
title: Açık kümeler
source: content/N3-real-analysis/02-open-closed/01-mtop-open-sets.md
source_hash: "6e2f7341"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $(X, d)$ bir metrik uzaydır ve yuvarlar, @def:ms-ball içindeki $B(x, r) = \{ y \in X : d(x, y) < r \}$ açık yuvarlarıdır.

::: definition def:mtop-open-set (Açık küme)
Her $x \in U$ için $B(x, r) \subseteq U$ olacak şekilde bir $r > 0$ yarıçapı varsa, $U \subseteq X$ kümesine $X$'in bir **açık küme**si (open set) denir. Bu durumda $U$'ya $X$'te **açık** da deriz.
:::

::: lean def:mtop-open-set
:::

Yarıçap noktaya bağlı olabilir. $\mathbb{R}$'de $(0, 1)$ aralığı açıktır: $x \in (0, 1)$ için $r = \min(x, 1 - x)$ yarıçapı işe yarar. $[0, 1)$ aralığı açık değildir, çünkü $0$ noktası etrafındaki her $(-r, r)$ yuvarı negatif sayılar içerir. “Her $x \in U$ için” ifadesi boş kümeyi de açık yapar, çünkü boş kümede denetlenecek nokta yoktur.

::: proposition prop:mtop-ball-open (Açık yuvarlar açıktır)
Her $x \in X$ ve $r > 0$ için $B(x, r)$ yuvarı bir açık kümedir.
:::

::: proof
$y \in B(x, r)$ olsun ve $s = r - d(x, y)$ diyelim. Bu sayı pozitiftir. $z \in B(y, s)$ için üçgen eşitsizliği şunu verir:
$$ d(x, z) \le d(x, y) + d(y, z) < d(x, y) + s = r , $$
yani $z \in B(x, r)$. Böylece $B(y, s) \subseteq B(x, r)$ olur (@fig:mtop-ball-is-open).
:::

::: lean prop:mtop-ball-open
:::

::: figure fig:mtop-ball-is-open {fig=n3-mtop-ball-is-open width=0.5}
$s = r - d(x, y)$ olmak üzere $B(y, s)$ yuvarı, $B(x, r)$ yuvarının içinde kalır. Küçük yuvarın bir $z$ noktasının $x$'e uzaklığı $d(x, y) + s = r$ değerinden azdır.
:::

İspat yalnızca üçgen eşitsizliğini kullanır, başka bir şey kullanmaz. Bu yüzden her metrik uzayda geçerlidir. Resim düzlemin resmidir ama ispatın resme ihtiyacı yoktur.

## Birleşimler ve kesişimler

::: theorem thm:mtop-open-set-algebra (Açık kümelerin birleşimleri ve kesişimleri)
1. Boş küme ve $X$ açıktır.
2. Açık kümelerden oluşan herhangi bir ailenin birleşimi açıktır.
3. Sonlu sayıda açık kümenin kesişimi açıktır.
:::

::: proof
Birinci madde için: boş kümenin noktası yoktur ve $X$'in her yuvarı $X$'in içinde kalır. İkinci madde için: $x$, $U_i$ açık kümelerinden oluşan bir ailenin birleşiminde olsun. O zaman bir $i$ için $x \in U_i$ olur ve bir $B(x, r)$ yuvarı $U_i$'nin içinde kalır, dolayısıyla birleşimin içinde kalır. Üçüncü madde için: $x$, $U_1 \cap \dots \cap U_n$ kümesinde olsun. Her $k$ için $B(x, r_k) \subseteq U_k$ olacak şekilde bir $r_k > 0$ vardır. $r = \min(r_1, \dots, r_n)$ yarıçapı pozitiftir ve $B(x, r)$ her $U_k$'nin içinde kalır.
:::

::: lean thm:mtop-open-set-algebra
:::

“Sonlu” sözü önemlidir, çünkü sonsuz sayıda yarıçapın minimumu 0 olabilir. $\mathbb{R}$'de $(-1/n, 1/n)$ açık aralıklarının kesişimi $\{0\}$'dır ve bu küme açık değildir. Madde 2'ye göre açık yuvarların her birleşimi açıktır. Tersine, her $U$ açık kümesi yuvarların birleşimidir: her $x \in U$ için $B(x, r_x) \subseteq U$ olan bir yuvar seçin, $U$ bu yuvarların birleşimidir.

::: example ex:mtop-open-sets (Çeşitli metriklerde açık kümeler)
1. $d_2$ ile $\mathbb{R}^n$'de, $\{ x \in \mathbb{R}^2 : x_1 > 0 \}$ yarı düzlemi açıktır: $x$ etrafındaki $x_1$ yarıçaplı yuvar bu kümenin içinde kalır. Aynısı $d_1$ ve $d_\infty$ için de geçerlidir, çünkü onların $x$ etrafındaki $x_1$ yarıçaplı yuvarları da yarı düzlemin içinde kalır.
2. Ayrık metrikte $B(x, 1) = \{x\}$ olur. Yani tek noktalı her küme açıktır ve her küme, noktalarının birleşimi olarak açıktır.
3. $\mathbb{Z}$ üzerindeki 3-adik uzaklıkta, 3'ün katları @ex:ms-ball-gallery içindeki $B(0, 1)$ yuvarını oluşturur. Dolayısıyla açık bir küme oluştururlar. Aynı biçimde her $a + 3^k\mathbb{Z}$ sınıfı açıktır.
4. $\ell^\infty$ içinde $U$, her $k$ için $|x_k| < 1$ olan dizilerin kümesi olsun. Tek başına her $|x_k| < 1$ koşulu açık bir küme verir ama $U$ açık değildir. $x_k = 1 - 1/k$ olan $x$ dizisi $U$'dadır. Her $r > 0$ için $y = x + \tfrac{r}{2} (1, 1, 1, \dots)$ dizisi $B(x, r)$ içindedir ve yeterince büyük bütün $k$ için $y_k > 1$ olur, yani $y \notin U$. $U$ kümesi sonsuz sayıda açık kümenin kesişimidir.
:::

::: check chk:mtop-open-sets
1. $\{ (x_1, x_2) : x_1 x_2 > 0 \}$ kümesinin düzlemde açık olduğunu, $\{ (x_1, x_2) : x_1 x_2 \ge 0 \}$ kümesinin ise açık olmadığını gösterin.
2. Rasyonel sayıların $\mathbb{Q}$ kümesi $\mathbb{R}$'de açık mıdır? Ayrık metrikli $\mathbb{R}$'de açık mıdır?
3. $\ell^\infty$ içinde, $\sup_k |x_k| < 1$ olan dizilerin kümesinin açık olduğunu gösterin.
:::
