---
title: Genişlemeyen dönüşümler ve Moreau zarfı
source: content/C4-optimization/10-proximal-methods/03-prox-moreau.md
source_hash: "252e46ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kapalı bir dışbükey kümeye yapılan izdüşüm uzaklıkları artırmaz (@prop:cvxs-nonexpansive). Her proksimal operatör bu özelliğe daha güçlü bir biçimde sahiptir. Bu kısım bunu ispatlar ve $f$ fonksiyonundan, aynı minimum noktalarına sahip pürüzsüz bir fonksiyon kurar.

## Sıkıca genişlemeyen dönüşümler

::: definition def:prox-firmly-nonexpansive (Genişlemeyen ve sıkıca genişlemeyen dönüşümler)
Bir $T \colon \mathbb{R}^n \to \mathbb{R}^n$ dönüşümü, her $x, y$ için $\lVert Tx - Ty \rVert \le \lVert x - y \rVert$ ise **genişlemeyen** (nonexpansive) bir dönüşümdür. Şu koşulu sağlıyorsa **sıkıca genişlemeyen** (firmly nonexpansive) bir dönüşümdür:
$$ \lVert Tx - Ty \rVert^2 \le \langle Tx - Ty, x - y \rangle \qquad \text{şu noktaların her biri için: } x, y \in \mathbb{R}^n . $$ {#eq:prox-firmly}
:::

::: lean def:prox-firmly-nonexpansive
:::

Genişlemeyen bir dönüşüm, sabiti $1$ olan bir [[lipschitz-map|Lipschitz dönüşümüdür]]. Bir [[contraction|büzülme dönüşümünün]] (@def:cmap-contraction) sabiti $1$'den küçüktür ve bu yüzden tek bir sabit noktası vardır (@thm:cmap-banach). Genişlemeyen bir dönüşümün hiç sabit noktası olmayabilir ($x \mapsto x + 1$) ya da çok sayıda sabit noktası olabilir (birim dönüşüm). Bu yüzden Banach teoremi burada uygulanamaz.

Sıkıca genişlemeyen bir dönüşüm genişlemeyendir: Cauchy-Schwarz eşitsizliği gereğince @eq:prox-firmly eşitsizliğinden $\lVert Tx - Ty \rVert^2 \le \lVert Tx - Ty \rVert \lVert x - y \rVert$ çıkar. $u = Tx - Ty$ ve $w = x - y$ yazalım. $\lVert w - u \rVert^2 = \lVert w \rVert^2 - 2 \langle u, w \rangle + \lVert u \rVert^2$ olduğundan @eq:prox-firmly koşulu şuna denktir:
$$ \lVert Tx - Ty \rVert^2 + \lVert (x - Tx) - (y - Ty) \rVert^2 \le \lVert x - y \rVert^2 . $$ {#eq:prox-firmly-sum}
Demek ki $T$ sıkıca genişlemeyen ise $I - T$ dönüşümü de sıkıca genişlemeyendir. Tek değişkenli durumda bir $T$ dönüşümü ancak ve ancak her $x \ne y$ için $0 \le (Tx - Ty)/(x - y) \le 1$ ise sıkıca genişlemeyendir: dönüşüm azalmaz ve eğimleri en çok $1$'dir. $[a, b]$ aralığına yapılan $x \mapsto \max(a, \min(b, x))$ izdüşümü bir örnektir.

::: theorem thm:prox-firmly-nonexpansive (Proksimal operatörler sıkıca genişlemeyendir)
$f$ has, dışbükey ve kapalı olsun ve $\lambda > 0$ olsun. O zaman $\operatorname{prox}_{\lambda f}$ sıkıca genişlemeyendir, dolayısıyla genişlemeyendir.
:::

::: lean thm:prox-firmly-nonexpansive
:::

İspatın planı kısadır; ayrıntıları @exr:prox-firmly-nonexpansive-proof alıştırması ister. $p = \operatorname{prox}_{\lambda f}(x)$ ve $q = \operatorname{prox}_{\lambda f}(y)$ olsun.

1. @prop:prox-characterization gereğince $(x - p)/\lambda \in \partial f(p)$ ve $(y - q)/\lambda \in \partial f(q)$ olur.
2. Alt gradyan eşitsizliğini $p$ noktasında $q$ noktasına karşı ve $q$ noktasında $p$ noktasına karşı yazın ve ikisini toplayın. $f$ değerleri birbirini götürür ve geriye $\langle (x - p) - (y - q), p - q \rangle \ge 0$ kalır. Bu da @eq:prox-firmly eşitsizliğidir.

İkinci adımdaki eşitsizlik, yani $g_p \in \partial f(p)$ ve $g_q \in \partial f(q)$ alt gradyanları için $\langle g_p - g_q, p - q \rangle \ge 0$, alt diferansiyelin monoton bir dönüşüm olduğunu söyler. $C$ kapalı ve dışbükey ise @prop:prox-indicator-projection, teoremi @prop:cvxs-nonexpansive önermesinin daha güçlü bir biçimine dönüştürür: $P_C$ sıkıca genişlemeyendir. @fig:prox-firmly içindeki resim bunu bir çokgen üzerinde kontrol eder.

::: figure fig:prox-firmly {fig=c4-prox-firmly width=0.8}
@fig:cvxs-projection içindeki köşeleri $(0, 0)$, $(3, 0)$, $(4, 2)$, $(2, 3)$ ve $(0, 2)$ olan $C$ çokgeni. $y = (\frac{18}{5}, \frac{37}{10})$ noktasının izdüşümü bir ayrıt üzerindeki $P(y) = (3, \frac52)$ noktası, $y' = (-\frac45, -\frac{9}{10})$ noktasınınki ise $P(y') = (0, 0)$ köşesidir. Burada $\lVert P(y) - P(y') \rVert^2 = \frac{61}{4}$ ve $\langle P(y) - P(y'), y - y' \rangle = \frac{247}{10}$ olur; @eq:prox-firmly tam da bunu ister. @eq:prox-firmly-sum biçiminde ise $y - P(y)$ ve $y' - P(y')$ hareketlerinin farkı, uzunluğunun karesi $\frac{637}{100}$ olan bir vektördür ve $\frac{61}{4} + \frac{637}{100} = \frac{1081}{50} \le \lVert y - y' \rVert^2 = \frac{1013}{25}$ olur.
:::

## Moreau zarfı

@eq:prox-operator içindeki minimum değer, kendi başına $v$'nin yararlı bir fonksiyonudur.

::: definition def:prox-moreau-envelope (Moreau zarfı)
$f$ has, dışbükey ve kapalı olsun ve $\lambda > 0$ olsun. $f$ fonksiyonunun $\lambda$ parametreli **Moreau zarfı** (Moreau envelope) şu fonksiyondur:
$$ M_{\lambda f}(v) = \min_{x \in \mathbb{R}^n} \Big( f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2 \Big) = f(p) + \frac{1}{2\lambda} \lVert p - v \rVert^2 , \qquad p = \operatorname{prox}_{\lambda f}(v) . $$ {#eq:prox-envelope}
:::

::: lean def:prox-moreau-envelope
:::

$x = v$ seçimi $M_{\lambda f}(v) \le f(v)$ verir. Zarf, $f = +\infty$ olan yerlerde bile her yerde sonludur. Kapalı dışbükey bir $C$ kümesinin gösterge fonksiyonu için zarf $\frac{1}{2\lambda} d(v, C)^2$ olur. Burada $d(v, C)$, $v$'nin $C$'ye uzaklığıdır.

::: theorem thm:prox-moreau-smooth (Moreau zarfı pürüzsüzdür) {lean="none: the proof of differentiability needs a long two sided estimate that Mathlib does not have"}
$f$ has, dışbükey ve kapalı olsun ve $\lambda > 0$ olsun. O zaman $M_{\lambda f}$ dışbükeydir, $\mathbb{R}^n$ üzerinde türevlenebilirdir ve gradyanı şudur:
$$ \nabla M_{\lambda f}(v) = \frac{1}{\lambda} \big( v - \operatorname{prox}_{\lambda f}(v) \big) , $$ {#eq:prox-envelope-gradient}
Bu gradyan $\frac{1}{\lambda}$-Lipschitz'tir, dolayısıyla $M_{\lambda f}$ fonksiyonu $\frac{1}{\lambda}$-pürüzsüzdür. $M_{\lambda f}$ ile $f$ aynı minimum değere ve aynı minimum noktalarına sahiptir.
:::

İspatın planı üç adımdan oluşur; ayrıntıları @exr:prox-moreau-smooth-proof alıştırması ister. $p = \operatorname{prox}_{\lambda f}(v)$ ve $g = (v - p)/\lambda$ yazalım.

1. *Dışbükeylik.* $(x, v) \mapsto f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2$ fonksiyonu $(x, v)$ çiftine göre birlikte dışbükeydir ve $M_{\lambda f}$ onun $x$ üzerindeki minimumudur. @prop:cvxf-partial-min önermesini uygulayın.
2. *Gradyan.* $M_{\lambda f}(w)$ tanımında $x = p$ seçimi, üstten sınırı verir: $M_{\lambda f}(w) \le M_{\lambda f}(v) + \langle g, w - v \rangle + \frac{1}{2\lambda} \lVert w - v \rVert^2$. Aynı sınırın $v$ ile $w$ yer değiştirmiş hâli ve $I - \operatorname{prox}_{\lambda f}$ dönüşümünün @eq:prox-firmly-sum gereğince sıkıca genişlemeyen olması, ters işaretle aynı sınırı alttan verir. Böylece $M_{\lambda f}(w) - M_{\lambda f}(v) - \langle g, w - v \rangle = O(\lVert w - v \rVert^2)$ olur ve $g$ gradyandır.
3. *Sabit ve minimum noktaları.* $I - \operatorname{prox}_{\lambda f}$ dönüşümü genişlemeyendir, bu yüzden @eq:prox-envelope-gradient $\frac{1}{\lambda}$-Lipschitz'tir. Gradyan, operatörün sabit noktalarında ve yalnızca bu noktalarda sıfırdır; @prop:prox-fixed-points gereğince bunlar $f$'nin minimum noktalarıdır. Böyle bir noktada $M_{\lambda f}(v) = f(v)$ olur.

Böylece pürüzsüz olmayan bir $f$ fonksiyonunu, aynı minimum noktalarına sahip pürüzsüz bir fonksiyonla değiştirebiliriz. Zarf üzerinde $\lambda$ adımıyla yapılan bir gradyan adımı $v - \lambda \nabla M_{\lambda f}(v) = \operatorname{prox}_{\lambda f}(v)$ olur ve bu, proksimal nokta yöntemidir. İstatistik, aykırı değerli verilere model uydurmak için mutlak değerin zarfını kullanır.

::: proposition prop:prox-huber (Mutlak değerin zarfı)
$\lambda > 0$ için $f(x) = \lvert x \rvert$ fonksiyonunun Moreau zarfı, türevi $\max(-1, \min(1, v/\lambda))$ olan şu Huber fonksiyonudur:
$$ M_{\lambda f}(v) = \begin{cases} \dfrac{v^2}{2\lambda} , & \lvert v \rvert \le \lambda , \\[1ex] \lvert v \rvert - \dfrac{\lambda}{2} , & \lvert v \rvert > \lambda , \end{cases} $$ {#eq:prox-huber}
:::

::: proof
@prop:prox-soft-thresholding içindeki $p = S_\lambda(v)$ değerini @eq:prox-envelope içine koyun. $\lvert v \rvert \le \lambda$ ise $p = 0$ ve $M_{\lambda f}(v) = v^2/(2\lambda)$ olur. $v > \lambda$ ise $p = v - \lambda$ ve $M_{\lambda f}(v) = v - \lambda + \lambda^2/(2\lambda) = v - \lambda/2$ olur. $v < -\lambda$ durumu simetriyle aynıdır. @eq:prox-envelope-gradient gereğince türev $(v - S_\lambda(v))/\lambda$ olur. Bu, $[-\lambda, \lambda]$ üzerinde $v/\lambda$, dışında $\pm 1$ değerini alır.
:::

::: lean prop:prox-huber
:::

Huber fonksiyonu $0$ yakınında kuadratiktir, uzakta ise $\lvert v \rvert$ gibi büyür. $\lvert v \rvert$ fonksiyonunun en çok $\lambda/2$ kadar altında kalır; $\lvert v \rvert \ge \lambda$ için fark tam bu kadardır. @fig:prox-huber içindeki resim onu üç $\lambda$ değeri için çizer.

::: figure fig:prox-huber {fig=c4-prox-huber width=0.8}
Mutlak değer $\lvert v \rvert$ (düz çizgi) ve $\lambda = \frac12$, $1$ ve $2$ için Moreau zarfları. Her zarf, $[-\lambda, \lambda]$ üzerinde $v^2/(2\lambda)$ parabolü, dışında $\lvert v \rvert - \lambda/2$ doğrusudur; iki parça, noktayla işaretli $(\lambda, \lambda/2)$ noktalarında aynı $1$ eğimiyle birleşir. Daha büyük bir $\lambda$, gradyan sabiti $1/\lambda$ olan daha pürüzsüz bir fonksiyon verir ve bu fonksiyon $\lvert v \rvert$'nin daha altında kalır.
:::

## Moreau ayrışımı

$f$ fonksiyonunun ve onun eşleniği $f^*$ fonksiyonunun (@def:cvxf-conjugate) proksimal operatörleri her vektörü iki parçaya ayırır.

::: proposition prop:prox-moreau-decomposition (Moreau ayrışımı) {lean="none: the proof needs subdifferentials of the conjugate function, which Mathlib does not have"}
$f$ has, dışbükey ve kapalı olsun. O zaman her $v \in \mathbb{R}^n$ için şu eşitlik geçerlidir:
$$ v = \operatorname{prox}_f(v) + \operatorname{prox}_{f^*}(v) . $$ {#eq:prox-moreau-decomposition}
:::

::: proof
$f^*$ eşleniği dışbükey ve kapalıdır (@sec:cvxf-conjugate) ve @prop:prox-well-defined ispatının ilk adımı gereğince hastır. Bu yüzden $\operatorname{prox}_{f^*}$ tanımlıdır. $p = \operatorname{prox}_f(v)$ ve $q = v - p$ olsun. @prop:prox-characterization gereğince $q \in \partial f(p)$ olur. @eq:cvxf-inverse-subgradient gereğince bu $p \in \partial f^*(q)$ demektir, yani $v - q \in \partial f^*(q)$ olur. @prop:prox-characterization önermesi $f^*$ için uygulanınca bu, $q = \operatorname{prox}_{f^*}(v)$ olduğunu söyler.
:::

$f = \lvert x \rvert$ için eşlenik $[-1, 1]$ aralığının gösterge fonksiyonudur, bu yüzden ayrışım $v = S_1(v) + \max(-1, \min(1, v))$ olarak okunur: yumuşak eşikleme artı $[-1, 1]$ aralığına izdüşüm. Bir $V$ alt uzayı için $\iota_V$ fonksiyonunun eşleniği $\iota_{V^\perp}$ olur ve ayrışım $v = P_V v + P_{V^\perp} v$ biçimini alır. Bu, doğrusal cebirdeki ortogonal ayrışımdır. Bir normun eşleniği, dual normun birim yuvarının gösterge fonksiyonudur. Bu yüzden bir normun proksimal operatörü, $v$'den bir yuvara izdüşümünün çıkarılmasıyla elde edilir.

::: check chk:prox-moreau
$f(x) = \lvert x \rvert$ ve $\lambda = 1$ için $M_{\lambda f}(3)$ ve $M_{\lambda f}(0.5)$ değerlerini ve oradaki türevleri @eq:prox-envelope-gradient ile hesaplayın. @eq:prox-moreau-decomposition ayrışımını $v = 3$ ve $v = 0.5$ için kontrol edin. Sonra $\mathbb{R}$ üzerinde $x \mapsto 2x$, $x \mapsto -x$ ve $x \mapsto \frac12 x$ dönüşümlerinden hangilerinin genişlemeyen, hangilerinin sıkıca genişlemeyen olduğuna karar verin.
:::
