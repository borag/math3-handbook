---
title: Gauss uzayı
source: content/P8-high-dimensional-probability/03-concentration/03-cms-gauss.md
source_hash: "dc5c73fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Standart Gauss vektörünün $\gamma^n$ dağılımıyla birlikte $\mathbb{R}^n$ uzayına Gauss uzayı denir. $g$'nin doğrusal bir fonksiyonunun dağılımını biliyoruz. Genel bir Lipschitz fonksiyonu için ispat, Gauss dağılımının dönmeler altında değişmez olmasını kullanır.

::: theorem thm:cms-gauss (Gauss yoğunlaşma eşitsizliği) {lean="none: Mathlib has Fernique's theorem but no bound for Lipschitz functions"}
$f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonu, $L > 0$ olmak üzere $L$-Lipschitz olsun. O zaman $f(g)$ integrallenebilirdir, şu eşitsizlik sağlanır:
$$ \mathbb{E} \exp\big( \lambda (f(g) - \mathbb{E} f(g)) \big) \le e^{\pi^2 L^2 \lambda^2 / 8} \qquad (\lambda \in \mathbb{R}) , $$ {#eq:cms-gauss-mgf}
ve bütün $t \ge 0$ için şu sağlanır:
$$ \mathbb{P}\big( f(g) - \mathbb{E} f(g) \ge t \big) \le \exp\Big( -\frac{2t^2}{\pi^2 L^2} \Big) . $$ {#eq:cms-gauss}
:::

Buna **Gauss yoğunlaşma eşitsizliği** (Gaussian concentration inequality) denir. $-f$ fonksiyonu da $L$-Lipschitz'dir, bu yüzden alt kuyruk için de aynı sınır geçerlidir ve $\mathbb{P}(\lvert f(g) - \mathbb{E} f(g) \rvert \ge t) \le 2 \exp(-2t^2/(\pi^2L^2))$ olur. Sınırda $n$ boyutu geçmez. $2/\pi^2 = 0.203$ sabiti en iyi sabit değildir: $f(x) = x_1$ doğrusal fonksiyonu, $\frac12$'den büyük hiçbir sayının mümkün olmadığını gösterir ve Bölüm 5 teoremi $\frac12$ ile ispatlar.

## Pürüzsüz fonksiyonlar yeterlidir

İspat $f$'nin gradyanını kullanır, ama bir Lipschitz fonksiyonunun her noktada gradyanı olmayabilir. Bu yüzden önce $f$'nin küçük bir Gauss bulutu üzerinde ortalamasını alırız.

::: lemma lem:cms-smoothing (Gauss düzgünleştirmesi) {lean="none: Mathlib has convolutions, but not this statement"}
$f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonu $L$-Lipschitz olsun, $\varepsilon > 0$ olsun ve $f_\varepsilon(x) = \mathbb{E} f(x + \varepsilon g)$ diyelim.

1. $f_\varepsilon$ fonksiyonu sonludur ve her mertebeden sürekli kısmi türevleri vardır.
2. $f_\varepsilon$ fonksiyonu $L$-Lipschitz'dir, dolayısıyla her $x$ için $\lvert \nabla f_\varepsilon(x) \rvert \le L$ olur.
3. Her $x$ için $\lvert f_\varepsilon(x) - f(x) \rvert \le \varepsilon L \, \mathbb{E} \lvert g \rvert \le \varepsilon L \sqrt n$ olur.
:::

::: proof
$\lvert f(x + \varepsilon g) - f(x) \rvert \le \varepsilon L \lvert g \rvert$ ve $\mathbb{E} \lvert g \rvert \le (\mathbb{E} \lvert g \rvert^2)^{1/2} = \sqrt n$ olduğundan beklenen değer sonludur ve madde 3 sağlanır. Madde 2 için $\lvert f_\varepsilon(x) - f_\varepsilon(y) \rvert \le \mathbb{E} \lvert f(x + \varepsilon g) - f(y + \varepsilon g) \rvert \le L \lvert x - y \rvert$ olur. Gradyan var olduğunda uzunluğu en büyük yönlü türevdir ve her yönlü türev, mutlak değeri en çok $L$ olan oranların bir limitidir.

Madde 1 için $x$ değişkenini $p(z) = (2\pi\varepsilon^2)^{-n/2} e^{-\lvert z \rvert^2/(2\varepsilon^2)}$ yoğunluğunun içine taşıyalım; böylece $f_\varepsilon(x) = \int f(y) \, p(y - x) \, dy$ olur. $p(y - x)$'in $x$'e göre herhangi bir mertebeden kısmi türevi, $q$ bir polinom olmak üzere $q(y - x) \, p(y - x)$ biçimindedir. $\lvert x \rvert < R$ olsun. O zaman $\lvert y \rvert^2 \le 2\lvert y - x \rvert^2 + 2R^2$ olur, dolayısıyla bu türevin mutlak değeri en çok $C' (1 + \lvert y \rvert)^k e^{-\lvert y \rvert^2/(4\varepsilon^2)}$ olur; burada $C'$ ve $k$, $x$ ile $y$'ye bağlı değildir. Bunun $\lvert f(y) \rvert \le \lvert f(0) \rvert + L \lvert y \rvert$ ile çarpımı integrallenebilirdir. Demek ki integral işareti altında, değişkenlerin birine göre, ardından ötekine göre türev alabiliriz (@thm:mct-parameter-derivative). Türevler baskın yakınsaklık gereğince süreklidir (@thm:mct-dominated).
:::

## Dönme

$h$, $g$'nin bağımsız bir kopyası olsun. $f(g)$'yi beklenen değerle değil $f(h)$ ile, $h$'den $g$'ye giden bir yol boyunca karşılaştırırız. Doğrusal yolun noktalarının dağılımları farklıdır: ortadaki $\frac12(g + h)$ fazla kısadır. Dağılımı koruyan, şu çeyrek dönüştür:
$$ g_\varphi = h \cos\varphi + g \sin\varphi , \qquad \dot g_\varphi = - h \sin\varphi + g \cos\varphi \qquad (0 \le \varphi \le \tfrac\pi2) $$ {#eq:cms-rotation}
Her sabit $\varphi$ için $(g_\varphi, \dot g_\varphi)$ ikilisi, $\mathbb{R}^{2n}$ içindeki $(h, g)$ Gauss vektörünün bir ortogonal matris altındaki görüntüsüdür. Dolayısıyla $(h, g)$ ile aynı dağılıma sahiptir (@prop:lind-gaussian-linear): $g_\varphi$ noktası ile $\dot g_\varphi$ hız vektörü bağımsız standart Gauss vektörleridir. @fig:cms-rotation, düzlemin iki noktası için bu yolu gösterir.

::: figure fig:cms-rotation {fig=p8-cms-rotation width=0.72}
Düzlemde iki nokta, $h$ ve $g$; @eq:cms-rotation ile verilen, $h$'den $g$'ye giden $g_\varphi$ yolu ve $\varphi = 30^\circ$ için $\dot g_\varphi$ hız vektörü ($\frac12$ ile ölçeklenmiş). Gri doğru parçaları $h$ ile $g$'yi orijine birleştirir. $h$'den $g$'ye giden kesikli doğru parçası doğrusal yoldur. Bu yolun ortası, $g_{45^\circ}$ noktasının $\frac1{\sqrt2}$ katıdır ve $0$'dan bu noktaya giden gri kesikli doğrunun üzerindedir.
:::

::: proof (@thm:cms-gauss için ispat)
*İntegrallenebilirlik.* $\lvert f(x) \rvert \le \lvert f(0) \rvert + L \sum \lvert x_i \rvert$ ve $\mathbb{E} e^{a \lvert g_1 \rvert} \le 2e^{a^2/2}$ olduğundan $e^{\lambda f(g)}$ değişkeni her $\lambda$ için integrallenebilirdir. $f(g)$ de öyledir.

*Adım 1: pürüzsüz fonksiyonlar.* $f$'nin sürekli kısmi türevleri olsun ve $\lvert \nabla f \rvert \le L$ olsun. Zincir kuralı gereğince şu eşitlik sağlanır:
$$ f(g) - f(h) = \int_0^{\pi/2} \langle \nabla f(g_\varphi), \dot g_\varphi \rangle \, d\varphi . $$ {#eq:cms-path}
$[0, \frac\pi2]$ üzerindeki $\frac2\pi d\varphi$ ölçüsü bir olasılıktır. Üstel fonksiyon için Jensen eşitsizliği (@prop:lsp-jensen) şunu verir:
$$ \exp\big( \lambda (f(g) - f(h)) \big) \le \frac2\pi \int_0^{\pi/2} \exp\Big( \frac{\pi\lambda}2 \langle \nabla f(g_\varphi), \dot g_\varphi \rangle \Big) \, d\varphi . $$
Beklenen değer alalım ve beklenen değer ile integralin sırasını değiştirelim (@thm:fub-tonelli). Sabit bir $\varphi$ için $g_\varphi$ ve $\dot g_\varphi$ vektörleri bağımsızdır. $\nabla f(g_\varphi)$'nin her sabit $v$ değeri için $\langle v, \dot g_\varphi \rangle$ değişkeninin dağılımı $N(0, \lvert v \rvert^2)$ olur ve $\mathbb{E} \exp(\frac{\pi\lambda}2 \langle v, \dot g_\varphi \rangle) = e^{\pi^2\lambda^2 \lvert v \rvert^2/8} \le e^{\pi^2\lambda^2L^2/8}$ sağlanır. Böylece şunu buluruz:
$$ \mathbb{E} \exp\big( \lambda (f(g) - f(h)) \big) \le e^{\pi^2 L^2 \lambda^2/8} . $$ {#eq:cms-two-copies}

*Adım 2: kopyadan beklenen değere.* Bağımsızlık gereğince sol taraf $\mathbb{E} e^{\lambda f(g)} \cdot \mathbb{E} e^{-\lambda f(h)}$ olur. Jensen eşitsizliği gereğince ikinci çarpan en az $e^{-\lambda \mathbb{E} f(h)} = e^{-\lambda \mathbb{E} f(g)}$ olur. Bu, pürüzsüz $f$ için @eq:cms-gauss-mgf eşitsizliğini verir.

*Adım 3: bütün Lipschitz fonksiyonları.* $f_\varepsilon$, @lem:cms-smoothing içindeki fonksiyonlar olsun. Bunlar pürüzsüzdür ve $\lvert \nabla f_\varepsilon \rvert \le L$ sağlanır, dolayısıyla @eq:cms-gauss-mgf onlar için geçerlidir. Her yerde $\lvert f_\varepsilon - f \rvert \le \varepsilon L \sqrt n$ olduğundan eşitsizlik, sağ tarafta ek $e^{2 \lvert \lambda \rvert \varepsilon L \sqrt n}$ çarpanıyla $f$ için de geçerlidir. Sabit bir $n$ için $\varepsilon \to 0$ alalım.

*Adım 4: kuyruk.* Chernoff sınırı (@thm:chernoff-bound) gereğince @eq:cms-gauss içindeki olasılık, her $\lambda \ge 0$ için en çok $\exp(-\lambda t + \pi^2L^2\lambda^2/8)$ olur. $\lambda = 4t/(\pi^2L^2)$ seçimi iddiayı verir.
:::

@thm:sgv-equivalence gereğince teorem $\lVert f(g) - \mathbb{E} f(g) \rVert_{\psi_2} \le CL$ olduğunu söyler (@exr:cms-psi2-lipschitz).

::: example ex:cms-maximum (En büyük koordinat)
$f(x) = \max_i x_i$ olsun. Her $i$ için $x_i \le y_i + \lvert x - y \rvert \le f(y) + \lvert x - y \rvert$ olur, dolayısıyla $f$ fonksiyonu $1$-Lipschitz'dir. Bu yüzden $\mathbb{P}( \lvert f(g) - \mathbb{E} f(g) \rvert \ge t ) \le 2 e^{-2t^2/\pi^2}$ eşitsizliği her $n$ için sağlanır. Beklenen değer $\sqrt{2 \log n}$ gibi büyür (@prop:sgv-gaussian-maximum), dalgalanmalar ise sınırlı kalır. Sayısal bir integral hesabı, standart sapmaları $0.587$, $0.351$ ve $0.248$ olarak verir; bunlar sırasıyla $n = 10$, $1000$ ve $10^6$ içindir. Standart sapmalar azalır bile. Teorem yalnızca Lipschitz sabitini kullanır, bu yüzden bunu göremez.
:::

Aynı argüman bağımlı değişkenler için de işler. $X = Ag$, beklenen değeri $0$ olan bir Gauss vektörü olsun ve $\sigma^2 = \max_i \operatorname{Var}(X_i)$ olsun. $A$'nın $a_i$ satırları için $\lvert a_i \rvert \le \sigma$ olur, dolayısıyla $x \mapsto \max_i \langle a_i, x \rangle$ fonksiyonu $\sigma$-Lipschitz'dir. $\sigma > 0$ ise şu sağlanır:
$$ \mathbb{P}\big( \big\lvert \max_i X_i - \mathbb{E} \max_i X_i \big\rvert \ge t \big) \le 2 \exp\Big( -\frac{2t^2}{\pi^2\sigma^2} \Big) . $$ {#eq:cms-gaussian-maximum}
Bölüm 12, teoremi Gauss süreçlerinin supremumları için bu biçimde kullanır.

::: check chk:cms-gauss
1. $A$, operatör normu $\lVert A \rVert$ olan bir $n \times n$ matris olsun. $x \mapsto \lvert Ax \rvert$ fonksiyonunun en küçük Lipschitz sabiti nedir?
2. İspat, $g$ ile $h$'nin bağımsız olmasını nerede kullanır?
3. $(1 - s) h + s g$ doğrusal yolu için ispatın hangi adımı başarısız olur?
:::
