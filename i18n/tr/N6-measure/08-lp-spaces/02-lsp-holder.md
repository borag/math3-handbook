---
title: Young, Hölder ve Minkowski eşitsizlikleri
source: content/N6-measure/08-lp-spaces/02-lsp-holder.md
source_hash: "7f0c3d83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac1\infty = 0$ alınarak, $\frac1p + \frac1q = 1$ koşulunu sağlayan iki $p, q \in [1, \infty]$ üssüne **eşlenik üsler** (conjugate exponents) denir. Yani $1$ ile $\infty$ eşleniktir, $2$ kendisinin eşleniğidir, $3$ ile $\frac32$ de eşleniktir. $1 < p < \infty$ için eşlenik $q = \frac{p}{p - 1}$ olur ve $(p - 1)(q - 1) = 1$ sağlanır.

## Çarpımlar için Young eşitsizliği

@fig:lsp-young içindeki resim $p = 3$ için $y = x^{p - 1}$ eğrisini gösterir. $(p - 1)(q - 1) = 1$ olduğundan aynı eğri $x = y^{q - 1}$ eğrisidir.

::: figure fig:lsp-young {fig=n6-lsp-young width=0.85}
$p = 3$ ve $a = 1.2$ için $y = x^{p - 1}$ eğrisi. $[0, a]$ üzerinde eğrinin altında kalan alan $\frac{a^p}{p}$'dir (mavi), eğrinin $b$ yüksekliğine kadar solunda kalan alan ise $\frac{b^q}{q}$'dur (turuncu). İkisi birlikte $[0, a] \times [0, b]$ dikdörtgenini örter. Solda: $b = 1 < a^{p - 1}$. Sağda: $b = 2 > a^{p - 1}$. Dikdörtgenin dışında kalan kısım, @eq:lsp-young-ab içindeki farktır.
:::

::: proposition prop:lsp-young-ab (Çarpımlar için Young eşitsizliği)
$1 < p < \infty$ olsun, $q$ onun eşleniği olsun ve $a, b \ge 0$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ ab \le \frac{a^p}{p} + \frac{b^q}{q} , $$ {#eq:lsp-young-ab}
ve ancak ve ancak $b = a^{p - 1}$ ise eşitlik sağlanır.
:::

::: proof
Alanlar $\int_0^a x^{p - 1} \, dx = \frac{a^p}{p}$ ve $\int_0^b y^{q - 1} \, dy = \frac{b^q}{q}$'dur. $[0, a] \times [0, b]$ dikdörtgeninin her $(x, y)$ noktası için ya $y \le x^{p - 1}$ olur ve nokta eğrinin altında kalır, ya da $y > x^{p - 1}$, yani $x < y^{q - 1}$ olur ve nokta eğrinin solunda kalır. Buradan $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ bulunur. İki bölge yalnızca eğri üzerinde kesişir ve eğrinin alanı $0$'dır. Bu yüzden iki tarafın farkı, bölgelerin dikdörtgenin dışında kalan kısımlarının alanıdır. $b = a^{p - 1}$ ise eğri $(a, b)$ köşesinden geçer. O zaman eğrinin altındaki bölge $b$ yüksekliğinin altında kalır, eğrinin solundaki bölge de $x = a$ doğrusunun solunda kalır. Fark $0$ olur. $b < a^{p - 1}$ ise $b^{q - 1} < a$ olur ve eğrinin altındaki bölge, $b^{q - 1} < x < a$ ve $b < y < x^{p - 1}$ koşullarını sağlayan noktaları içerir. Bu küme pozitif alanlıdır ve dikdörtgenin üstünde yer alır. $b > a^{p - 1}$ ise eğrinin solundaki bölge aynı biçimde dikdörtgenin sağında pozitif alanlı bir küme içerir. Her iki durumda da eşitsizlik kesindir.
:::

## Hölder eşitsizliği

Örneğin $[0, 1]$ üzerinde $f(x) = x$ ve $g(x) = x^2$ olsun. O zaman $\int f g = \frac14$ olur, oysa $\lVert f \rVert_2 \lVert g \rVert_2 = (\frac13 \cdot \frac15)^{1/2} \approx 0.258$'dir. Teorem, birinci sayının ikinciyi hiçbir zaman aşmadığını söyler.

::: theorem thm:lsp-holder (Hölder eşitsizliği)
$p$ ve $q$ eşlenik üsler olsun, $f$ ve $g$ fonksiyonlar olsun. O zaman şu eşitsizlik geçerlidir:
$$ \lVert f g \rVert_1 \le \lVert f \rVert_p \, \lVert g \rVert_q . $$ {#eq:lsp-holder}
$1 < p < \infty$ ve $0 < \lVert f \rVert_p, \lVert g \rVert_q < \infty$ için eşitlik ancak ve ancak hemen her yerde $|f|^p / \lVert f \rVert_p^p = |g|^q / \lVert g \rVert_q^q$ ise sağlanır.
:::

::: proof
$p = 1$ için hemen her yerde $|f g| \le |f| \, \lVert g \rVert_\infty$ olur; integralini alın. $p = \infty$ durumu aynıdır. $1 < p < \infty$ olsun. $\lVert f \rVert_p = 0$ ise hemen her yerde $f = 0$ olur ve iki taraf da $0$'dır. Aynısı $g$ için de geçerlidir. Normlardan biri $\infty$ ve öteki $0$'dan farklıysa ispatlanacak bir şey yoktur. Aksi hâlde $F = |f| / \lVert f \rVert_p$ ve $G = |g| / \lVert g \rVert_q$ alın. Böylece $\int F^p = \int G^q = 1$ olur. Her noktada @eq:lsp-young-ab uygulanırsa şu bulunur:
$$ \int F G \, d\mu \le \frac1p \int F^p \, d\mu + \frac1q \int G^q \, d\mu = 1 , $$
ve buradan @eq:lsp-holder elde edilir. Eşitlik ancak ve ancak $\frac{F^p}{p} + \frac{G^q}{q} - F G \ge 0$ fonksiyonunun integrali $0$ ise sağlanır; o zaman bu fonksiyon hemen her yerde $0$'dır. @prop:lsp-young-ab gereğince bu, hemen her yerde $G = F^{p - 1}$, yani $G^q = F^p$ demektir.
:::

Bu, **Hölder eşitsizliği**dir (Hölder's inequality). $p = q = 2$ için bu, $\int |f g| \le \lVert f \rVert_2 \lVert g \rVert_2$ Cauchy-Schwarz eşitsizliğidir. Yukarıdaki örnekte $g / f = x$ sabit değildir, bu yüzden eşitsizlik kesindir.

## Minkowski eşitsizliği

::: theorem thm:lsp-minkowski (Minkowski eşitsizliği)
$1 \le p \le \infty$ ve $f, g \in L^p(\mu)$ olsun. O zaman $\lVert f + g \rVert_p \le \lVert f \rVert_p + \lVert g \rVert_p$ olur.
:::

::: proof
$p = 1$ için $|f + g| \le |f| + |g|$ eşitsizliğinin integralini alın. $p = \infty$ için bu, @sec:lsp-norms kısmındaki sınırdır. $1 < p < \infty$ olsun. @eq:lsp-sum-bound gereğince $\lVert f + g \rVert_p < \infty$ olur. $(p - 1) q = p$ olduğundan Hölder eşitsizliği şunu verir:
$$ \int |f| \, |f + g|^{p - 1} \le \lVert f \rVert_p \Big( \int |f + g|^p \Big)^{1/q} = \lVert f \rVert_p \, \lVert f + g \rVert_p^{p - 1} , $$
$f$ yerine $g$ yazınca da aynısı elde edilir. İkisini toplayın ve $|f + g|^p \le (|f| + |g|) \, |f + g|^{p - 1}$ eşitsizliğini kullanın:
$$ \lVert f + g \rVert_p^p \le \big( \lVert f \rVert_p + \lVert g \rVert_p \big) \lVert f + g \rVert_p^{p - 1} . $$
$\lVert f + g \rVert_p > 0$ ise $\lVert f + g \rVert_p^{p - 1}$'e bölün.
:::

Bu, **Minkowski eşitsizliği**dir (Minkowski's inequality), yani $\lVert \cdot \rVert_p$ normunun üçgen eşitsizliğidir. Demek ki $L^p(\mu)$, $1 \le p \le \infty$ için $\lVert f - g \rVert_p$ uzaklığıyla bir normlu uzaydır. $p = 1$ için $f g \ge 0$ olduğunda eşitlik sağlanır. @fig:lsp-unit-balls içindeki $p = 1$ birim yuvarının kenarlarının düz olmasının nedeni budur.

## Jensen eşitsizliği

Bir olasılık uzayında integral bir ortalamadır ve bir ortalamanın dışbükey fonksiyonu, dışbükey fonksiyonun ortalamasından büyük olamaz. $\varphi(t) = t^2$ için bu, $(\int f)^2 \le \int f^2$ demektir.

::: proposition prop:lsp-jensen (Jensen eşitsizliği)
$\mu(X) = 1$ olsun, $\varphi$ açık bir $I$ aralığında dışbükey olsun ve $f$, değerleri $I$ içinde olan integrallenebilir bir fonksiyon olsun. O zaman $\int f \, d\mu \in I$ olur ve şu eşitsizlik geçerlidir:
$$ \varphi\Big( \int f \, d\mu \Big) \le \int \varphi \circ f \, d\mu , $$ {#eq:lsp-jensen}
burada sağ taraf $\infty$ olabilir.
:::

::: proof
$t_0 = \int f$ olsun. $I$ aralığının bir sol ucu $\alpha$ varsa $f - \alpha > 0$ olur, dolayısıyla @prop:lint-zero-ae gereğince $\int (f - \alpha) > 0$ ve $t_0 > \alpha$ bulunur. Aynısı bir sağ uç için de geçerlidir. Demek ki $t_0 \in I$ olur. @lem:mvt-three-chords gereğince $\varphi$'nin $t_0$'ın solundaki her kirişinin eğimi, sağındaki her kirişin eğiminden büyük değildir. Bu yüzden bunların arasında, şu koşulu sağlayan bir $c$ sayısı vardır:
$$ \varphi(t) \ge \varphi(t_0) + c \, (t - t_0) \qquad (t \in I) . $$
Eğimler üzerindeki bu sınırlar $\varphi$'yi sürekli de yapar, dolayısıyla $\varphi \circ f$ ölçülebilirdir. Bu fonksiyon, integrallenebilir $\varphi(t_0) + c (f - t_0)$ fonksiyonunun üstünde kalır, bu yüzden integrali tanımlıdır. İntegral alınca $\int \varphi \circ f \ge \varphi(t_0) + c (t_0 - t_0) = \varphi(t_0)$ bulunur.
:::

Bu, **Jensen eşitsizliği**dir (Jensen's inequality). P1 bunu beklenen değerler için verir (@thm:jensen) ve @sec:lsp-link-p1 ikisini karşılaştırır.

## Kapsamalar

$(0, 1)$ üzerinde, $a > 0$ için $x^{-a}$ fonksiyonu ancak ve ancak $a p < 1$ ise $L^p$ içindedir, çünkü $\int_0^1 x^{-ap} \, dx$ integrali tam da bu durumda sonludur. $(1, \infty)$ üzerinde ise ancak ve ancak $a p > 1$ ise $L^p$ içindedir. $0$ yakınında büyük bir kuvvet tepeyi kötüleştirir. $\infty$ yakınında ise kuyruğu iyileştirir. @fig:lsp-inclusions içindeki resim iki durumu gösterir.

::: figure fig:lsp-inclusions {fig=n6-lsp-inclusions width=0.95}
Solda: $(0, 1]$ üzerinde $x^{-1/2}$ (mavi) fonksiyonunun alanı $2$'dir, ama karesi $x^{-1}$ (turuncu) sonsuz alanlıdır. Bu yüzden $x^{-1/2}$, $L^1(0, 1)$ içindedir ve $L^2(0, 1)$ içinde değildir. Sağda: $[1, \infty)$ üzerinde $x^{-1}$ (mavi) fonksiyonunun alanı sonsuzdur, ama karesi $x^{-2}$ (turuncu) $1$ alanlıdır. Bu yüzden $x^{-1}$, $L^2(1, \infty)$ içindedir ve $L^1(1, \infty)$ içinde değildir.
:::

$L^1(\mathbb{R})$ ve $L^2(\mathbb{R})$ uzaylarından hiçbiri ötekini kapsamaz. Sonlu bir ölçünün kuyruğu yoktur, sayma ölçüsünün de tepesi yoktur. Bu yüzden bu iki durumda bir kapsama geçerlidir.

::: proposition prop:lsp-inclusions (Kapsamalar)
$1 \le p < r \le \infty$ olsun.

1. $\mu(X) < \infty$ ise $\lVert f \rVert_p \le \mu(X)^{1/p - 1/r} \lVert f \rVert_r$ olur, dolayısıyla $L^r(\mu) \subseteq L^p(\mu)$ olur.
2. $\mathbb{N}$ üzerindeki sayma ölçüsü için $\lVert x \rVert_r \le \lVert x \rVert_p$ olur, dolayısıyla $\ell^p \subseteq \ell^r$ olur.
:::

::: proof
1. $r = \infty$ için $\int |f|^p \le \lVert f \rVert_\infty^p \, \mu(X)$ olur. $r < \infty$ için Hölder eşitsizliğini $|f|^p \cdot 1$ çarpımına, $\frac{r}{p}$ üssü ve eşleniği $\frac{r}{r - p}$ ile uygulayın:
$$ \int |f|^p \le \Big( \int |f|^r \Big)^{p/r} \mu(X)^{1 - p/r} . $$
İki tarafın $\frac1p$ kuvvetini alın.
2. İki taraf da $x$ ile ölçeklenir, bu yüzden $\lVert x \rVert_p = 1$ alın. O zaman her $|x_k| \le 1$ olur, dolayısıyla $|x_k|^r \le |x_k|^p$ ve $\sum_k |x_k|^r \le 1$ bulunur. $r = \infty$ için her $|x_k| \le \lVert x \rVert_p$ olur.
:::

Bir olasılık uzayında 1. madde, @fig:lsp-opening içindeki $f$ için olduğu gibi, $\lVert f \rVert_p$ normunun $p$ ile arttığını söyler.

::: check chk:lsp-holder
1. $4$ ve $\frac54$ sayılarının eşleniklerini bulun.
2. @eq:lsp-young-ab eşitsizliğini $p = 2$, $a = 3$ ve $b = 1$ için kontrol edin. $a = 3$ için eşitlik ne zaman sağlanır?
3. $x^{-1/3}$ fonksiyonu hangi $p$ değerleri için $L^p(0, 1)$ içindedir?
:::
