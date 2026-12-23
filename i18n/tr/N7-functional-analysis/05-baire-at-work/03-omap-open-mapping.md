---
title: "Açık dönüşüm teoremi"
source: content/N7-functional-analysis/05-baire-at-work/03-omap-open-mapping.md
source_hash: "ed62a838"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sürekli bir dönüşüm altında açık kümelerin ters görüntüleri açıktır. Bir [[open-map|açık dönüşüm]] tersini yapar: açık kümeleri açık kümelere gönderir. $\mathbb{R}^2$'den $\mathbb{R}$ üzerine $(x, y) \mapsto x$ izdüşümü açıktır ve $\mathbb{R}^n$'den $\mathbb{R}^m$ üzerine doğrusal bir dönüşüm açıktır. N3'ün notları, Baire teoreminin bunu Banach uzaylarına genişleteceği sözünü vermişti. Bu kısım boyunca $B_X$, $X$'in açık birim yuvarı ve $B(y, r)$, $Y$ içinde $y$ merkezli ve $r$ yarıçaplı açık yuvardır.

::: theorem thm:omap-open-mapping (Açık dönüşüm teoremi)
$X$ ve $Y$ Banach uzayları ve $T \in B(X, Y)$ örten olsun.

1. $T$, $X$'in her açık kümesini $Y$'nin açık bir kümesine gönderir.
2. Şu koşulu sağlayan bir $c$ sabiti vardır: her $y \in Y$, $\lVert x \rVert \le c \lVert y \rVert$ olan bir $x$ için $T x$'tir.
:::

::: lean thm:omap-open-mapping
:::

Bu teoreme **Banach uzayları için açık dönüşüm teoremi** (open mapping theorem for Banach spaces) denir. İspatın üç adımı vardır. Birinci adım $Y$'nin tamlığını ve Baire teoremini kullanır. İkinci adım $X$'in tamlığını kullanır.

::: proof
*Adım 1: $T(B_X)$'in kapanışı bir yuvar içerir.* $K$, $T(B_X)$'in kapanışı olsun. $T(B_X)$ kümesi dışbükey ve simetriktir, yani her $y \in T(B_X)$ için $-y \in T(B_X)$'tir; $K$ kapanışı da öyledir. $T$ örten olduğundan $Y = \bigcup_n T(n B_X) \subseteq \bigcup_n n K$ olur. Her $n K$ kapalıdır ve $Y$ tamdır. @cor:baire-category sonucunun 3. maddesi gereğince bir $n K$, bir $B(y_0, r)$ yuvarını içerir. Simetri gereğince $n K$, $B(-y_0, r)$'yi içerir. $\lVert y \rVert < r$ olan her $y$, $n K$'nin iki noktasının $\frac12 (y_0 + y) + \frac12 (-y_0 + y)$ orta noktasıdır, dolayısıyla dışbükeylik gereğince $y \in n K$ olur. $\delta = r/n$ ile bu, @fig:omap-baire-step içindeki resimdeki gibi, $B(0, \delta) \subseteq K$ verir. Ölçekleme ile, her $t > 0$ için $T(t B_X)$'in kapanışı $B(0, t \delta)$'yı içerir.

*Adım 2: ardışık yaklaşım.* $\lVert y \rVert < \delta$ olsun. Adım 1 gereğince $\lVert x_1 \rVert < 1$ ve $\lVert y - T x_1 \rVert < \delta/2$ olan bir $x_1$ vardır. $t = \frac12$ ile adım 1 gereğince $\lVert x_2 \rVert < \frac12$ ve $\lVert y - T x_1 - T x_2 \rVert < \delta/4$ olan bir $x_2$ vardır. Tümevarımla, şunları sağlayan $x_k$'leri elde ederiz:
$$ \lVert x_k \rVert < 2^{1-k} , \qquad \lVert y - T s_k \rVert < \delta \, 2^{-k} , \qquad s_k = x_1 + \dots + x_k , $$ {#eq:omap-approximation}
ve @fig:omap-approximation içindeki resim bunu gösteriyor. $\sum_k x_k$ serisi mutlak yakınsaktır, dolayısıyla $X$ Banach uzayında bir $x$'e yakınsar (@thm:nsp-absolute-series). O zaman $\lVert x \rVert \le \sum_k \lVert x_k \rVert < 2$ ve $T x = \lim_k T s_k = y$ olur. Bu, $B(0, \delta) \subseteq T(2 B_X)$, dolayısıyla $B(0, \delta/2) \subseteq T(B_X)$ olduğunu gösterir.

*Adım 3: açık kümeler.* $U \subseteq X$ açık olsun ve $x \in U$, $x + \varepsilon B_X \subseteq U$ olsun. Adım 2 gereğince $T(U)$, $T x + \varepsilon T(B_X) \supseteq B(T x, \varepsilon \delta / 2)$ kümesini içerir. Demek ki $T(U)$ açıktır. 2\. madde için $y \ne 0$ ve $y' = \frac{\delta}{4 \lVert y \rVert} y$ olsun. Adım 2, $T x' = y'$ olan bir $x' \in B_X$ verir ve $x = \frac{4 \lVert y \rVert}{\delta} x'$ için $T x = y$ ve $\lVert x \rVert \le \frac{4}{\delta} \lVert y \rVert$ olur.
:::

::: figure fig:omap-baire-step {fig=n7-omap-baire-step width=0.95}
İspatın 1. adımı. Solda: kapalı dışbükey $n K$ kümeleri $Y$'yi örter, dolayısıyla bunlardan biri bir yuvar içerir. Sağda: yuvar, simetri ve dışbükeylikle başlangıç noktasına taşınır.
:::

::: figure fig:omap-approximation {fig=n7-omap-approximation width=0.95}
$\mathbb{R}^2$ üzerinde $T(a, b) = (a, 0.8 \, b)$ için ispatın 2. adımı. Her $x_k$ düzeltmesinin uzunluğu bir öncekinin yarısıdır, $s_k$ kısmi toplamları $x$'e, $T s_k$ ise $y$'ye yakınsar.
:::

Baire teoremi kapalı kümelerle çalıştığından adım 1 yalnızca $T(B_X)$'in kapanışında bir yuvar bulur ve adım 2 kapanışı kaldırır. Kapalı birim yuvarın görüntüsü kapalı olmak zorunda değildir. $\ell^1$ üzerinde $T a = \sum_k (1 - \frac1k) a_k$ için, $\lVert a \rVert_1 \le 1$ olan her $a$'da $|T a| \le \sum_k (1 - \frac1k) |a_k| < 1$ olur, oysa $T e_k = 1 - \frac1k \to 1$'dir. Demek ki kapalı birim yuvarın görüntüsü $(-1, 1)$'dir.

Adım 2 yalnızca iki olguyu kullanır: $T(B_X)$'in kapanışı $0$ merkezli bir yuvar içerir ve $X$ tamdır. Kısım 5.4, adım 2'yi Baire olmadan bir kez daha kullanır.

$T(B_X) \supseteq B(0, \delta)$ olan doğrusal bir $T$ dönüşümü örtendir, çünkü görüntü kümesi $0$ merkezli bir yuvar içeren bir alt uzaydır. Demek ki açık bir doğrusal dönüşüm örtendir ve teoremin koşulu gereklidir. Tamlık olmadan teorem bozulur: $C[0, 1]$'in, maksimum normundan $\lVert f \rVert_1 = \int_0^1 |f|$ normuna birim dönüşüm sınırlı ve örtendir ve Kısım 5.4 onun açık olmadığını gösterir.

## Denetimli çözümler

2\. madde, $T x = y$ denkleminin, normu $y$'nin normuyla denetlenen bir çözümü olduğunu söyler. Teorem bir $c$ sabiti verir, ama onun için bir formül vermez. Basit örneklerde en iyi sabiti bulabiliriz. $X = C^1[0, 1]$, $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ normuyla verilsin. Kısım 5.5'in gösterdiği gibi bu bir Banach uzayıdır. $X$'ten $C[0, 1]$'e $D f = f'$ operatörü sınırlıdır ve $\lVert D \rVert \le 1$'dir. $(V g)(x) = \int_0^x g$ için $D(V g) = g$ olduğundan örtendir.

$f' = g$'nin çözümleri, $C$ bir sabit olmak üzere, $V g + C$ fonksiyonlarıdır. $m$ ve $M$, $V g$'nin en küçük ve en büyük değerleri olsun. $|V g(x) - V g(t)| \le |x - t| \, \lVert g \rVert_\infty$ olduğundan $M - m \le \lVert g \rVert_\infty$ olur. $C = -\frac12 (m + M)$ ile $\lVert V g + C \rVert_\infty \le \frac12 \lVert g \rVert_\infty$ elde ederiz. Demek ki 2. madde $c = \frac32$ ile sağlanır. Daha küçük hiçbir sabit işe yaramaz. $g = 1$ için her çözüm $f(x) = x + C$'dir ve $\lVert x + C \rVert_\infty \ge \frac12$, dolayısıyla $\lVert f \rVert_{C^1} \ge \frac32 \lVert g \rVert_\infty$ olur.

1\. madde aynı şeyi her noktanın yakınında söyler. $g$, $f_0'$ türevine yakın ise, $f_0$'a yakın bir $f$ fonksiyonu için $g = f'$ olur; örneğin $f = f_0 + V(g - f_0')$ için $\lVert f - f_0 \rVert_{C^1} \le 2 \lVert g - f_0' \rVert_\infty$'dur.

::: check chk:omap-open-mapping
1. $\mathbb{R}^2$'nin $(x, y) \mapsto x$ izdüşümü kapalı mıdır, yani kapalı kümeleri kapalı kümelere gönderir mi? $x y = 1$ kümesini düşünün.
2. Adım 2'de $x$ neden yalnızca $2 B_X$'in kapanışında değil, $2 B_X$ içindedir?
3. Öklid normlu $\mathbb{R}^2$ üzerinde $T(a, b) = (a, 0.5 \, b)$ olsun. $B(0, \delta) \subseteq T(B_X)$ olan en büyük $\delta$'yı bulun. İspattaki $c = 4/\delta$ sabitini, olabilecek en küçük $c$ ile karşılaştırın.
:::
