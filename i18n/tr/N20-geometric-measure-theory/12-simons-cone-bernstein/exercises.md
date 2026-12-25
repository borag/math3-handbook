---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/exercises.md
source_hash: "80816cde"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiperyüzeyler, Kısım 12.2'deki gibi, $C^\infty$ sınıfındandır ve bir birim normal alanları vardır; $r$ ise $0$'a olan uzaklıktır.

::: exercise exr:scon-torus-cone {level=1}
$\{ \lvert x \rvert = \lvert y \rvert \} \subset \mathbb{R}^2 \times \mathbb{R}^2$ konisinin birim yuvarda kalan parçasının alanını bulun.
:::

::: exercise exr:scon-cylinder-sphere {level=1}
$H$ ve $\lvert A \rvert^2$ değerlerini, $\mathbb{R}^n$ içindeki $R$ yarıçaplı küre için ve küresinin yarıçapı $R$ olan $S^p \times \mathbb{R}^{q}$ silindiri için bulun; burada $p + q = n - 1$.
:::

::: exercise exr:scon-plane {level=1}
$M$, $\mathbb{R}^2 \times \{0\}$ düzlemi olsun ($\mathbb{R}^3$ içinde) ve $\varphi = (1 - \lvert x \rvert^2)^2$ ($\lvert x \rvert < 1$ için), diğer yerlerde $\varphi = 0$ olsun. $Q(\varphi)$ değerini bulun. Bunu $t \varphi$ fonksiyonunun grafiğinin alanının ikinci türeviyle karşılaştırın.
:::

::: exercise exr:scon-diagonal-cost {level=1}
$(1,1)$ noktasından $0$'a giden köşegenin ve $(1, 1)$ noktasından $(1, 0)$ noktasına giden doğru parçasının maliyetini her $k \ge 1$ için bulun. Hangisi daha ucuzdur?
:::

::: exercise exr:scon-catenoid-unstable {level=2}
Katenoit, $(\cosh t \cos \alpha, \cosh t \sin \alpha, t)$ yüzeyidir ($\mathbb{R}^3$ içinde). $\lvert A \rvert^2 = 2 / \cosh^4 t$ olduğunu ve katenoidin minimal olduğunu, kararlı olmadığını gösterin.
:::

::: exercise exr:scon-graphs-stable {level=2}
$M$ minimal bir hiperyüzey olsun ve üzerinde $C^2$ sınıfından, $\Delta w + \lvert A \rvert^2 w = 0$ koşulunu sağlayan bir $w > 0$ fonksiyonu bulunsun. $M$'nin kararlı olduğunu gösterin. Buradan, minimal yüzey denkleminin bir açık küme üzerindeki bir çözümünün grafiğinin kararlı olduğu sonucunu çıkarın. İpucu: $\varphi = w \eta$ yazın.
:::

::: exercise exr:scon-product-cone {level=2}
$p, q \ge 1$ ve $a, b > 0$ olsun, $a^2 + b^2 = 1$ sağlansın. Hangi $a$, $b$ için $S^p(a) \times S^q(b)$ üzerindeki koni, $\mathbb{R}^{p+1} \times \mathbb{R}^{q+1}$ içinde, tepe noktasının dışında minimaldir? Burada $S^p(a)$, yarıçapı $a$ olan küredir.
:::

::: exercise exr:scon-product-curvature {level=2}
$\lvert A \rvert^2 = \frac{p + q}{r^2}$ eşitliğinin @exr:scon-product-cone alıştırmasındaki minimal koni üzerinde geçerli olduğunu gösterin.
:::

::: exercise exr:scon-seven {level=2}
$S^p \times S^q$ üzerindeki, $p + q = 6$ olan minimal konilerden hangileri kararlıdır? Cevap, bunlardan hangilerinin en küçük alana sahip olduğunu gösterir mi?
:::

::: exercise exr:scon-hardy {level=2}
$n > 3$ olsun ve $M \subset \mathbb{R}^n$, @prop:scon-cone-stability önermesindeki gibi bir koni olsun. $\int_M \frac{\varphi^2}{r^2} \le \frac{4}{(n-3)^2} \int_M \lvert \nabla \varphi \rvert^2$ eşitsizliğini $\varphi \in C_c^1(M)$ için gösterin. Daha küçük bir sabitin mümkün olmadığını ve eşitliğin yalnızca $\varphi = 0$ için geçerli olduğunu gösterin. Bu sabite $r$'nin hangi kuvveti karşılık gelir?
:::

::: exercise exr:scon-catenoid-identity {level=2}
$\lvert \nabla A \rvert^2 = 2 \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2$ eşitliğinin $\mathbb{R}^3$ içindeki minimal bir yüzey üzerinde, $A \ne 0$ olan yerlerde geçerli olduğunu gösterin. Sonra @thm:scon-simons-identity teoremini katenoit üzerinde test edin.
:::

::: exercise exr:scon-log-cutoff {level=2}
Bernstein teoremini $m = 2$ için konileri kullanmadan ispatlayın: grafiğin kararlılığını, @prop:mnsr-density önermesindeki alan sınırını ve şu $\varphi$ fonksiyonunu kullanın: $\varphi = 1$ ($r \le R$ için), $\varphi = 2 - \frac{\log r}{\log R}$ ($R \le r \le R^2$ için) ve $\varphi = 0$ ($r \ge R^2$ için).
:::

::: exercise exr:scon-least-cost {level=2 compute=true}
$(1, 1)$ noktasından bir eksene giden bir yolun en küçük maliyetini $k = 1, 2, 3$ için, $N = 20$, $40$ ve $80$ olan ızgaralarda hesaplayın. Eğrinin denkleminden elde edilen değere uzaklık ne kadardır?
:::

::: exercise exr:scon-field-three {level=2}
$k = 3$ için @eq:scon-divergence-field eşitliğinin sağ tarafının $3 (u^2 - v^2)^3 (u^2 + v^2)$ olduğunu gösterin. $\operatorname{div} \xi$ koninin yakınında nasıl davranır?
:::

::: exercise exr:scon-exponents {level=3}
$n \ge 2$ bir gerçek sayı olsun. $a > \frac{5-n}{2} > b$, $a^2 < 2$ ve $b^2 < 2$ koşullarını sağlayan $a$ ve $b$ sayılarının ancak ve ancak $\lvert n - 5 \rvert < 2 \sqrt2$ ise var olduğunu gösterin. Bunun $n - 2 > \frac{(n-3)^2}{4}$ ile aynı şey olduğunu gösterin.
:::

::: exercise exr:scon-field-fails {level=3}
$k = 2$ olsun. @lem:scon-subcalibration içindeki $\operatorname{div} \xi$ hangi noktalarda yanlış işarete sahiptir? İspat başka bir vektör alanıyla onarılabilir mi?
:::

::: exercise exr:scon-lean {level=3 lean=true}
$n - 2 > \frac{(n-3)^2}{4}$ eşitsizliğini, $3 \le n \le 7$ koşulunu sağlayan gerçek $n$ sayıları için Lean'de ispatlayın; bunun $n = 8$ için geçerli olmadığını da ispatlayın.
:::

::: exercise exr:scon-ssy {level=4 source=schoensimonyau1975}
$M \subset \mathbb{R}^n$ kararlı bir minimal hiperyüzey olsun, $n \ge 3$.

1. $\lvert \nabla A \rvert^2 \ge \bigl( 1 + \frac{2}{n-1} \bigr) \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2$ eşitsizliğinin $A \ne 0$ olan yerlerde geçerli olduğunu gösterin.
2. $\int_M \lvert A \rvert^4 \zeta^4 \le C \int_M \lvert \nabla \zeta \rvert^4$ eşitsizliğinin, $\zeta \ge 0$ koşulunu sağlayan bütün $\zeta \in C_c^1(M)$ için geçerli olduğunu gösterin; burada $C$ yalnızca $n$'ye bağlıdır.
3. $n = 3$ ya da $n = 4$ olsun, $M$ kümesi $\mathbb{R}^n$ içinde kapalı olsun ve bütün $R \ge 1$ için $\mathcal{H}^{n-1}(M \cap B(0, R)) \le C R^{n-1}$ olsun. $M$'nin her bileşeninin bir hiperdüzlem olduğunu gösterin.
:::

## Konuşalım

1. Koni $\mathbb{R}^8$ içinde en küçük alana sahiptir, $\mathbb{R}^6$ içinde ise değildir. Boyut büyüdüğünde tepe noktasının yakınında ne daha pahalı hâle gelir?
2. @thm:scon-simons teoreminin ispatı tek bir vektör alanı gerektirir, @thm:scon-regularity teoreminin ispatı ise uzun bir teoremler zinciri gerektirir. Bir yüzeyin en küçük alana sahip olduğunu göstermek, böyle yüzeylerin hepsinin pürüzsüz olduğunu göstermekten neden daha kolaydır?
3. Bir bilgisayar, geniş bir sınıftaki hiçbir eğrinin köşegenden daha iyi olmadığını buluyor. Bunu bir ispata dönüştürmek için neye ihtiyacınız olurdu?

Proje: $S^p \times S^q$ üzerindeki konilerin bir tablosunu $2 \le p + q \le 7$ için yapın. Düz ışının maliyetini ve en küçük maliyeti $u^p v^q$ ağırlığıyla hesaplayın ve hangi konilerin kararlılık testini geçtiğini işaretleyin.
