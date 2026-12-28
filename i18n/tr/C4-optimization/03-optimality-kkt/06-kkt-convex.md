---
title: Dışbükey programlar ve Slater koşulu
source: content/C4-optimization/03-optimality-kkt/06-kkt-convex.md
source_hash: "33b0d007"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dışbükey bir programda resim @sec:kkt-theorem kısmındakinden daha nettir. KKT koşulları, hiçbir kısıt nitelemesi ve ikinci mertebe gerekmeden global bir minimum için yeter koşuldur. Tek bir noktaya değil bütün olurlu kümeye bakan yeni türden bir kısıt nitelemesi ise onları gerekli kılar. Bu kısımda @eq:kkt-problem problemi dışbükeydir: $f$ ve $g_i$ dışbükeydir, $h_j$ ise afindir.

## Koşullar yeterlidir

::: theorem thm:kkt-sufficient (Dışbükey programların KKT noktaları minimum noktalarıdır)
@eq:kkt-problem, $f$ ve $g_i$ türevlenebilir olan bir dışbükey program olsun. $x^*$ bir KKT noktası ise $x^*$ bir global minimum noktasıdır.
:::

::: proof
$(\lambda, \nu)$ çarpanlar olsun. $\lambda \ge 0$ ve $h_j$ fonksiyonları afin olduğundan $\mathcal{L}(x) = \mathcal{L}(x, \lambda, \nu)$ fonksiyonu $x$'e göre dışbükeydir ve $\nabla \mathcal{L}(x^*) = 0$'dır. @thm:cvxf-first-order gereğince her $x$ için $\mathcal{L}(x) \ge \mathcal{L}(x^*)$'dır. Olurlu bir $x$ için şu sağlanır:
$$ f(x) \ge f(x) + \sum_i \lambda_i g_i(x) + \sum_j \nu_j h_j(x) = \mathcal{L}(x) \ge \mathcal{L}(x^*) = f(x^*) , $$
burada ilk adımda $\lambda_i g_i(x) \le 0$ ve $h_j(x) = 0$, son adımda ise tamamlayıcı gevşeklik kullanılır.
:::

::: lean thm:kkt-sufficient
:::

İspat daha fazlasını gösterir: $x^*$, $\mathcal{L}(\cdot, \lambda, \nu)$ fonksiyonunu yalnızca $S$ üzerinde değil, bütün $\mathbb{R}^n$ üzerinde minimize eder. Kısıtlar doğru fiyatlarla amaç fonksiyonuna taşınmıştır. Bölüm 4, dual problemi bu fikrin üzerine kurar.

## Slater koşulu

Karşıt yön için bir kısıt nitelemesi gerekir. $g(x) = x^2 \le 0$ kısıtı altında $f(x) = x$ fonksiyonunu minimize edin. Bu, olurlu kümesi $\{ 0 \}$ olan bir dışbükey programdır, dolayısıyla $x^* = 0$'dır. Ama $\nabla g(0) = 0$ ve $1 + \lambda \cdot 0 = 0$ denkleminin çözümü yoktur. Olurlu küme fazla incedir: hiçbir nokta kısıtı kesin biçimde sağlamaz.

::: definition def:kkt-slater (Slater koşulu)
Bir dışbükey programın bir **Slater noktası**, yani $g_i(\bar x) < 0$ eşitsizliklerini her $i$ için ve $h_j(\bar x) = 0$ eşitliklerini her $j$ için sağlayan bir $\bar x$ noktası varsa programın **Slater koşulu**nu (Slater's condition) sağladığı söylenir.
:::

::: lean def:kkt-slater
:::

Slater koşulu, problemin bütününün bir özelliğidir ve kontrol etmesi kolaydır: tek bir nokta yeter. Açılış problemi için $(0, 0)$ bir Slater noktasıdır. $-w_i \le 0$ eşitsizliklerini içeren @eq:kkt-markowitz portföy problemi için bir Slater noktası, bütün $w_i > 0$ olan ve ortalama getirisi $r$ olan bir portföydür. $r$, $\mu_i$ değerlerinin en küçüğü ile en büyüğü arasında kesin olarak yer alıyorsa böyle bir portföy vardır.

::: theorem thm:kkt-convex-slater (Dışbükey programlar için KKT teoremi) {lean="none: Mathlib has no strong duality theorem for convex programs"}
$f, g_1, \dots, g_m \colon \mathbb{R}^n \to \mathbb{R}$ dışbükey olsun, eşitlik kısıtı bulunmasın, Slater koşulu sağlansın ve $p^*$ sonlu olsun. O zaman şu eşitliği sağlayan bir $\lambda^* \ge 0$ vardır:
$$ \inf_{x \in \mathbb{R}^n} \Big( f(x) + \sum_{i=1}^m \lambda^*_i g_i(x) \Big) = p^* . $$ {#eq:kkt-slater-value}
$x^*$ bir minimum noktası ise her $i$ için $\lambda^*_i g_i(x^*) = 0$'dır ve $x^*$, $\mathcal{L}(\cdot, \lambda^*)$ fonksiyonunu minimize eder. Ayrıca $f$ ve $g_i$ fonksiyonları türevlenebilirse $x^*$, $\lambda^*$ çarpanlarıyla bir KKT noktasıdır.
:::

::: proof
İspat dört adımdan oluşur. $g(x) = (g_1(x), \dots, g_m(x))$ yazın; vektörler için $u \le v$ eleman eleman anlaşılır.

1. *Bir dışbükey küme.* $\mathcal{G} = \{ (u, t) \in \mathbb{R}^m \times \mathbb{R} : \text{bir } x \text{ için } g(x) \le u \text{ ve } f(x) \le t \}$ olsun. Bu küme dışbükeydir: $x$, $(u, t)$ için ve $x'$, $(u', t')$ için uygunsa, $f$ ve $g_i$ fonksiyonlarının dışbükeyliği $(1 - s) x + s x'$ noktasının $(1 - s)(u, t) + s (u', t')$ için uygun olduğunu gösterir. $B = \{ (0, t) : t < p^* \}$ kümesi de dışbükeydir ve $\mathcal{G}$ ile kesişmez. $\mathcal{G}$ içinde $t < p^*$ olan bir $(0, t)$ noktası, $f(x) < p^*$ olan olurlu bir $x$'ten gelirdi.
2. *Ayıran bir hiperdüzlem.* @prop:cvxs-disjoint-separation gereğince, öyle bir $(\lambda, \lambda_0) \ne 0$ vardır ki her $s < p^*$ ve her $(u, t) \in \mathcal{G}$ için $\lambda_0 s \le \langle \lambda, u \rangle + \lambda_0 t$ olur. $\mathcal{G}$ kümesi her noktasıyla birlikte, daha büyük $u$ ve daha büyük $t$ içeren bütün noktaları da içerir. Bu yüzden $\lambda \ge 0$ ve $\lambda_0 \ge 0$ olur, çünkü aksi hâlde sağ taraf alttan sınırsız olurdu. $s \to p^*$ alınca $\mathcal{G}$ üzerinde $\langle \lambda, u \rangle + \lambda_0 t \ge \lambda_0 p^*$ elde edilir.
3. *Hiperdüzlem düşey değildir.* $\lambda_0 = 0$ ise $\lambda \ne 0$ ve $\mathcal{G}$ üzerinde $\langle \lambda, u \rangle \ge 0$ olur. $\bar x$ Slater noktası $(g(\bar x), f(\bar x)) \in \mathcal{G}$ verir ve $\lambda \ge 0$, $\lambda \ne 0$, $g(\bar x) < 0$ olduğundan $\langle \lambda, g(\bar x) \rangle < 0$ olur. Bu bir çelişkidir, dolayısıyla $\lambda_0 > 0$'dır.
4. *Çarpanlar.* $\lambda^* = \lambda / \lambda_0 \ge 0$ alın. Her $x$ için $(g(x), f(x))$ noktası $\mathcal{G}$ içinde yer alır, dolayısıyla $f(x) + \langle \lambda^*, g(x) \rangle \ge p^*$ olur. Olurlu bir $x$ için sol taraf en çok $f(x)$ kadardır ve $f$'nin $S$ üzerindeki infimumu $p^*$'dır. Bu, @eq:kkt-slater-value eşitliğini ispatlar. Bir $x^*$ minimum noktası için $p^* \le f(x^*) + \langle \lambda^*, g(x^*) \rangle \le f(x^*) = p^*$ olur. Böylece $\langle \lambda^*, g(x^*) \rangle = 0$ ve terim terim $\lambda^*_i g_i(x^*) = 0$ elde edilir, ayrıca $x^*$, @eq:kkt-slater-value içindeki infimuma ulaşır. Fonksiyonlar türevlenebilirse, $\mathcal{L}(\cdot, \lambda^*)$ fonksiyonunun bu kısıtsız minimum noktasında Fermat kuralı @eq:kkt-conditions içindeki ilk satırı verir.
:::

@fig:kkt-slater-separation içindeki resim, ispatı tek değişken için çizer. Ayıran doğrunun eğimi $-\lambda^*$'dır ve Slater koşulu doğrunun düşey olmasını engeller. $Ax = b$ biçimindeki afin eşitlik kısıtları da eklenebilir: bu durumda $\mathcal{G}$ kümesi $\mathbb{R}^m \times \mathbb{R}^p \times \mathbb{R}$ içinde alınır ve Slater noktası denklemleri sağlar. Bu durumda 3. adım ayrıca $A$'nın satırlarının bağımsız olmasını da gerektirir. S. Boyd ve L. Vandenberghe ayrıntıları verir [@boyd2004, Kısım 5.3.2].

::: figure fig:kkt-slater-separation {fig=c4-kkt-slater-separation width=0.75}
“$(x - 2)(x - 4) \le 0$ kısıtı altında $x^2 + 1$ fonksiyonunu minimize edin” problemi; $x^* = 2$ noktasında $p^* = 5$ olur. Eğri, $0 \le x \le 3$ için $(g(x), f(x))$ ikililerinin kümesidir ve renkli $\mathcal{G}$ kümesi onun üstünde ve sağında yer alır. $(0, 5)$ noktasından geçen $t = 5 - 2u$ doğrusu $\mathcal{G}$ kümesini destekler ve eğimi $\lambda^* = 2$ değerini verir.
:::

Bunu @thm:kkt-licq ile karşılaştırın. Orada çarpanlar, $x^*$ noktasındaki yerel bir doğrusallaştırmadan geliyordu. Burada ise global bir ayırmadan gelirler ve fonksiyonlar türevlenebilir olmasa bile vardırlar. Teorem, bu kitabın dönüm noktasının ilk yarısıdır. Bölüm 4, @eq:kkt-slater-value eşitliğini güçlü dualite olarak okur: bütün $\lambda \ge 0$ üzerinde en iyi alt sınır $\inf_x \mathcal{L}(x, \lambda)$, $p^*$'a eşittir.

Bir sonuç daha: çarpanlar tek bir minimum noktasına değil, probleme aittir.

::: proposition prop:kkt-multipliers-independent (Çarpanlar minimum noktasına bağlı değildir)
@eq:kkt-problem, türevlenebilir fonksiyonlara sahip bir dışbükey program olsun. $(\lambda^*, \nu^*)$ bir $x^*$ KKT noktasının çarpanlarıysa her minimum noktasının da çarpanlarıdır.
:::

::: proof
@thm:kkt-sufficient ispatı gereğince $x^*$, $\mathcal{L}(\cdot) = \mathcal{L}(\cdot, \lambda^*, \nu^*)$ fonksiyonunu $\mathbb{R}^n$ üzerinde $\mathcal{L}(x^*) = f(x^*) = p^*$ değeriyle minimize eder. $x^{**}$ başka bir minimum noktası olsun. O zaman $p^* \le \mathcal{L}(x^{**}) = p^* + \sum_i \lambda^*_i g_i(x^{**}) \le p^*$ olur. Böylece her $\lambda^*_i g_i(x^{**}) = 0$'dır ve $x^{**}$ da $\mathcal{L}$ fonksiyonunu minimize eder. Fermat kuralı $\nabla \mathcal{L}(x^{**}) = 0$ verir.
:::

::: lean prop:kkt-multipliers-independent
:::

::: check chk:kkt-convex
“$(x - 2)(x - 4) \le 0$ kısıtı altında $x^2 + 1$ fonksiyonunu minimize edin” problemi için bir Slater noktası ve $x^* = 2$ noktasındaki çarpanı bulun. $x^2 + 1 + 2 (x - 2)(x - 4)$ fonksiyonunun $\mathbb{R}$ üzerinde minimum değerinin $5$ olduğunu kontrol edin.
:::
