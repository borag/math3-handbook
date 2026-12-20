---
title: Uzaklıkları koruyan dönüşümler
source: content/N3-real-analysis/01-metric-spaces/07-ms-isometries.md
source_hash: "26c1a31f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki metrik uzay, aynı uzayın yeni bir biçimi olabilir. $[0, 1]$ aralığı ile $[5, 6]$ aralığı küme olarak farklıdır, ama $x \mapsto x + 5$ kaydırması birincinin her uzaklığını ikincide aynı uzaklığa taşır. Yalnızca uzaklıkları soran bu cildin soruları için iki aralık aynıdır.

::: definition def:ms-isometry (İzometri)
$(X, d_X)$ ve $(Y, d_Y)$ metrik uzaylar olsun. Bir $f \colon X \to Y$ fonksiyonu şu koşulu sağlıyorsa $f$'ye bir **izometrik gömme** (isometric embedding) denir:
$$ d_Y(f(x), f(x')) = d_X(x, x') \quad \text{şu değerlerin her biri için: } x, x' \in X . $$
$Y$ üzerine örten bir izometrik gömmeye **izometri** (isometry) denir. $X$'ten $Y$ üzerine bir izometri varsa iki uzaya **izometrik** (isometric) uzaylar denir.
:::

::: lean def:ms-isometry
:::

Bir izometrik gömme birebirdir: $f(x) = f(x')$ ise $d_X(x, x') = 0$ olur, yani $x = x'$. Bu yüzden bir izometri birebir örtendir ve tersi $Y$'den $X$ üzerine bir izometridir. İki izometrik gömmenin bileşkesi bir izometrik gömmedir. Bir metrik uzayın yalnızca metrik cinsinden ifade edilen her özelliği, örneğin sınırlı olmak ya da bir kümenin çapı, iki izometrik uzay için aynıdır.

Bir $f \colon X \to Y$ izometrik gömmesi, $X$'i $Y$'nin $f(X)$ alt uzayının izometrik bir kopyası yapar. Bu yüzden yeni görünen bir uzay çoğu zaman, izometri farkıyla, bilinen bir uzayın alt uzayıdır. @exr:ms-kuratowski gereğince her metrik uzay, sınırlı fonksiyonların $B(X)$ uzayının bir alt uzayına izometriktir.

## Doğrunun izometrileri

::: example ex:ms-isometries-line (Doğrunun izometrileri)
$\mathbb{R}$'nin kendi üzerine izometrileri, bir $c$ gerçek sayısı için $x \mapsto x + c$ ve $x \mapsto -x + c$ dönüşümleridir.

İki tür de uzaklıkları korur, çünkü $|(x + c) - (y + c)| = |x - y|$ ve $|(-x + c) - (-y + c)| = |x - y|$. Tersine, $f$, $\mathbb{R}$'nin kendi içine bir izometrik gömmesi olsun ve $c = f(0)$, $g(x) = f(x) - c$ alalım. O zaman $g$ uzaklıkları korur ve $g(0) = 0$ olur, dolayısıyla her $x$ için $|g(x)| = |x|$ olur. Böylece $g(1) = 1$ ya da $g(1) = -1$ olur.

$g(1) = 1$ olsun. Her $x$ için $g(x)$ sayısı $x$ ya da $-x$'tir ve $|g(x) - 1| = |x - 1|$ olur. $x \ne 0$ iken $g(x) = -x$ olsaydı $|x + 1| = |x - 1|$ çıkardı, yani $x = 0$ olurdu ki bu yanlıştır. Demek ki $g(x) = x$ ve $f(x) = x + c$. Aynı biçimde $g(1) = -1$ için $f(x) = -x + c$ bulunur.
:::

İspat daha fazlasını gösterir: $\mathbb{R}$'nin kendi içine bir izometrik gömmesi zaten örtendir. Bu, başka uzaylar için doğru değildir. $x \mapsto x + 1$ dönüşümü $[0, \infty)$'un kendi içine bir izometrik gömmesidir, ama görüntüsü $[1, \infty)$, $0$'ı içermez.

::: example ex:ms-isometric-embeddings (İzometrik gömmeler)
1. $x \mapsto (x, 0)$ dönüşümü, $\mathbb{R}$'nin, $d_1$, $d_2$ ve $d_\infty$ metriklerinden herhangi biriyle donatılmış düzlem içine bir izometrik gömmesidir.
2. $x \mapsto (x_1, x_2, \ldots, x_n, 0, 0, \ldots)$ dönüşümü, $d_2$ ile donatılmış $\mathbb{R}^n$ uzayının $\ell^2$ içine bir izometrik gömmesidir. Aynı biçimde $d_1$ ile $\mathbb{R}^n$, $\ell^1$ içine ve $d_\infty$ ile $\mathbb{R}^n$, $\ell^\infty$ içine gömülür.
3. Bir dizi, $\mathbb{N}$ üzerinde bir fonksiyondur. Sınırlı bir dizi bu yüzden $B(\mathbb{N})$'nin bir noktasıdır ve $\ell^\infty$'nin $d_\infty$ uzaklığı, $B(\mathbb{N})$'nin düzgün uzaklığıdır. Yani $\ell^\infty$ ile $B(\mathbb{N})$ aynı metrik uzaydır.
4. $d_1$ ile düzlem ve $d_\infty$ ile düzlem izometriktir. $f(x_1, x_2) = (x_1 + x_2, x_1 - x_2)$ dönüşümü, $(\mathbb{R}^2, d_1)$'den $(\mathbb{R}^2, d_\infty)$ üzerine bir izometridir, çünkü $s$ ve $t$ gerçek sayıları için $\max(|s + t|, |s - t|) = |s| + |t|$ olur. Bu dönüşüm, @fig:ms-opening içindeki eşkenar dörtgenin $(\pm 1, 0)$ ve $(0, \pm 1)$ köşelerini karenin $(\pm 1, \pm 1)$ dört köşesine taşır.
:::

## Çarpım metrikleri

Düzlem $\mathbb{R} \times \mathbb{R}$ çarpımıdır ve üç metriği $d_1$, $d_2$, $d_\infty$ her çarpandaki uzaklıktan kurulur. Aynı yöntem herhangi iki metrik uzay için işler.

::: definition def:ms-product-metric (Çarpım metrikleri)
$(X, d_X)$ ve $(Y, d_Y)$ metrik uzaylar olsun. $X \times Y$ Kartezyen çarpımının (@def:cartesian-product) $p = (x, y)$ ve $q = (x', y')$ noktaları için $a = d_X(x, x')$ ve $b = d_Y(y, y')$ alalım ve şunları tanımlayalım:
$$ d_1(p, q) = a + b , \qquad d_2(p, q) = \sqrt{a^2 + b^2} , \qquad d_\infty(p, q) = \max(a, b) . $$
Bu üç fonksiyonun her birine $X \times Y$ üzerinde bir **çarpım metriği** (product metric) denir.
:::

::: lean def:ms-product-metric
:::

::: proposition prop:ms-product-metric (Çarpım metrikleri birer metriktir)
$d_1$, $d_2$ ve $d_\infty$ fonksiyonları $X \times Y$ üzerinde metriktir ve
$$ d_\infty \le d_2 \le d_1 \le 2\, d_\infty . $$ {#eq:ms-product-comparison}
:::

::: proof
Pozitiflik ve simetri, $d_X$ ile $d_Y$'nin aynı özelliklerinden gelir: üç sayının her biri ancak ve ancak $a = b = 0$, yani $x = x'$ ve $y = y'$ ise 0'dır. Üçgen eşitsizliği için üçüncü bir $r = (x'', y'')$ noktası alalım ve $a' = d_X(x', x'')$, $b' = d_Y(y', y'')$, $a'' = d_X(x, x'')$, $b'' = d_Y(y, y'')$ yazalım. Çarpanların üçgen eşitsizlikleri $a'' \le a + a'$ ve $b'' \le b + b'$ verir.

$d_1$ için iki eşitsizliği toplayın. $d_\infty$ için $a'' \le a + a' \le \max(a, b) + \max(a', b')$ olduğuna ve aynısının $b''$ için de geçerli olduğuna dikkat edin. $d_2$ için $\sqrt{s^2 + t^2}$ fonksiyonu $s \ge 0$ ve $t \ge 0$ için her iki değişkene göre artan olduğundan şu olur:
$$ d_2(p, r) = \sqrt{a''^2 + b''^2} \le \sqrt{(a + a')^2 + (b + b')^2} \le \sqrt{a^2 + b^2} + \sqrt{a'^2 + b'^2} . $$
Son adım, $(a, b)$ ve $(a', b')$ vektörleri için düzlemdeki $d_2$'nin üçgen eşitsizliğidir (@prop:ms-euclidean-triangle).

Karşılaştırma, @eq:ms-plane-comparison içindeki gibi, $a, b \ge 0$ olan her iki sayı için geçerlidir: $\max(a, b)^2 \le a^2 + b^2 \le (a + b)^2$ ve $a + b \le 2 \max(a, b)$.
:::

::: lean prop:ms-product-metric
:::

Üç metrikten herhangi biriyle çarpım, her sabit $y_0 \in Y$ için $x \mapsto (x, y_0)$ dönüşümlerini $X$'in $X \times Y$ içine izometrik gömmeleri yapar. $X = Y = \mathbb{R}$ için üç çarpım metriği, düzlemin $d_1$, $d_2$ ve $d_\infty$ metrikleridir. Bu yöntem aynı formüllerle, yani $\sum a_i$, $(\sum a_i^2)^{1/2}$ ve $\max a_i$ ile $n$ çarpana genişler ve karşılaştırma $d_\infty \le d_2 \le d_1 \le n\, d_\infty$ olur.

## Bir çarpan farkıyla aynı yuvarlara sahip metrikler

Üç çarpım metriği farklı yuvarlar verir, ama birinin her yuvarı, aynı merkezli diğerinin bir yuvarını içerir. @eq:ms-product-comparison gereğince her $p$ noktası ve her $r > 0$ için şu kapsamalar geçerlidir:
$$ B_1(p, r) \subseteq B_2(p, r) \subseteq B_\infty(p, r) \subseteq B_1(p, 2r) , $$
burada alt simge yuvarın metriğini gösterir. Daha büyük bir uzaklık daha küçük bir yuvar verir, bu yüzden yuvarların sırası metriklerin sırasının tersidir. Düzlemde bu, @fig:ms-opening içindeki resimde eşkenar dörtgenin dairenin, dairenin de karenin içinde kalmasıdır; kare de iki kat büyük eşkenar dörtgenin içinde kalır.

Genel olarak, bir $X$ kümesi üzerindeki $d$ ve $d'$ metrikleri için şu koşulu sağlayan $c > 0$ ve $C > 0$ sabitleri varsa, bu metriklere çarpanlarla karşılaştırılabilir diyelim:
$$ c\, d(x, y) \le d'(x, y) \le C\, d(x, y) \quad \text{şu değerlerin her biri için: } x, y \in X . $$ {#eq:ms-comparable}
O zaman her $x$ noktası ve her $r > 0$ için $B_d(x, r/C) \subseteq B_{d'}(x, r) \subseteq B_d(x, r/c)$ olur. Dolayısıyla bir küme ancak ve ancak $d'$ için sınırlıysa $d$ için sınırlıdır. Bölüm 2, bu tür metriklerin aynı açık kümelere, aynı yakınsak dizilere ve aynı limitlere de sahip olduğunu gösterir. Bu durumda $\mathbb{R}^n$ hakkındaki pek çok önermenin ispatında $d_1$, $d_2$ ve $d_\infty$ içinden en kısa ispatı veren metrik kullanılabilir.

Bir küme üzerindeki her metrik çifti bu biçimde karşılaştırılabilir değildir. $\mathbb{R}$ üzerinde olağan metrik ile @ex:ms-metric-from-injection örneğindeki $|\arctan x - \arctan y|$ metriği karşılaştırılabilir değildir: birincisi $\mathbb{R}$'yi sınırsız, ikincisi sınırlı yapar. @exr:ms-truncated-metric alıştırmasındaki $\min(|x - y|, 1)$ metriği de sınırlıdır, ama olağan metrikle aynı küçük yuvarlara sahiptir. Bölüm 2'de aynı açık kümelere sahip metriklere denk metrikler denir ve bu, @eq:ms-comparable koşulundan daha zayıf bir koşuldur.

::: check chk:ms-isometries
1. $x \mapsto 2x$ dönüşümü $\mathbb{R}$'nin kendi içine bir izometrik gömme midir? $x \mapsto (\cos x, \sin x)$ dönüşümü, $\mathbb{R}$'nin $d_2$ ile düzlem içine bir izometrik gömmesi midir?
2. $\mathbb{R} \times \{0, 1\}^3$ çarpımının $(0, 000)$ ve $(3, 110)$ noktaları arasındaki $d_1$, $d_2$ ve $d_\infty$ uzaklıklarını hesaplayın. Burada $\{0, 1\}^3$ Hamming uzaklığını taşır.
3. $\mathbb{R}^2$ üzerinde $c\, d_2 \le d_1 \le C\, d_2$ olacak şekilde $c$ ve $C$ sabitlerini bulun ve daha küçük hiçbir $C$'nin işe yaramadığını gösterin.
:::
