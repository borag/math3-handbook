---
title: Engeller ve merkezî yol
source: content/C4-optimization/09-interior-point/03-ipm-barrier.md
source_hash: "a6d67711"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ceza, yinelemelerin olurlu kümeden çıkmasına izin verir ve onları geri çeker. Bir engel ise onları içeride tutar: kümenin içinde sonlu olan ve sınırında sınırsız büyüyen bir terim ekler. @eq:kkt-problem problemini yalnızca eşitsizlik kısıtlarıyla alın:
$$ \text{minimize edin: } f(x) \quad \text{kısıtlar:} \quad g_i(x) \le 0 \ (i = 1, \dots, m) , $$ {#eq:ipm-problem}
Burada $f$ ve $g_i$ dışbükey ve iki kez türevlenebilirdir. Slater koşulunu (@def:kkt-slater) varsayın: $D^\circ = \{ x : g_i(x) < 0 \text{, her } i \text{ için} \}$ kümesi boş değildir. $Ax = b$ eşitlik kısıtları eklenebilir ve her alt problemde kısıt olarak kalır.

::: definition def:ipm-log-barrier (Logaritmik engel)
@eq:ipm-problem probleminin kısıtlarının **logaritmik engel**i (logarithmic barrier) şudur:
$$ \varphi(x) = - \sum_{i=1}^m \log \big( -g_i(x) \big) \quad \text{şu noktalar için: } x \in D^\circ , $$
Diğer $x$ için $\varphi(x) = +\infty$ alınır. $A$ matrisinin satırları $a_i^{\mathsf T}$ olan bir $Ax \le b$ çokyüzlüsü için $\varphi(x) = -\sum_i \log (b_i - a_i^{\mathsf T} x)$ olur.
:::

::: lean def:ipm-log-barrier
:::

$s_i = b_i - a_i^{\mathsf T} x$ sayısı $i$ kısıtının aylaklığıdır. $x$ sınırdaki bir noktaya yaklaşırken bir aylaklık $0$'a gider ve $\varphi(x) \to +\infty$ olur.

::: proposition prop:ipm-barrier-convex (Engel dışbükeydir) {lean="none: the Hessian formulas and the test for strict convexity need second derivatives in several variables, which Mathlib does not give in matrix form"}
1. Her $g_i$ dışbükeyse $\varphi$, $D^\circ$ üzerinde dışbükeydir ve şu eşitlikler geçerlidir:
$$ \nabla \varphi = \sum_{i=1}^m \frac{\nabla g_i}{-g_i} , \qquad \nabla^2 \varphi = \sum_{i=1}^m \frac{\nabla g_i \nabla g_i^{\mathsf T}}{g_i^2} + \sum_{i=1}^m \frac{\nabla^2 g_i}{-g_i} . $$
2. Bir çokyüzlü için $\nabla^2 \varphi(x) = A^{\mathsf T} S^{-2} A$ olur, burada $S = \operatorname{diag}(s_1, \dots, s_m)$'dir. Ancak ve ancak $A$'nın rankı $n$ ise $\varphi$ kesin dışbükeydir.
:::

::: proof
1. $u \mapsto -\log(-u)$ fonksiyonu $(-\infty, 0)$ üzerinde dışbükey ve artandır, bu yüzden bileşke kurallarına (@prop:cvxf-composition) göre her terim dışbükeydir. Formüller zincir kuralından çıkar. 2. Burada $\nabla g_i = a_i$ ve $\nabla^2 g_i = 0$ olduğundan $v^{\mathsf T} \nabla^2 \varphi(x) v = \sum_i (a_i^{\mathsf T} v)^2 / s_i^2$ olur. Bu ifade ancak ve ancak $Av = 0$ ise sıfırdır.
:::

$-x \le 0$ ve $x - 1 \le 0$ olarak yazılan $[0, 1]$ aralığı için engel $\varphi(x) = -\log x - \log(1 - x)$ olur. Minimum noktası olan $\frac12$, logaritma anlamında iki uca da en uzak noktadır.

## Merkezî yol

Engel yöntemi, bir $t > 0$ parametresi için @eq:ipm-problem problemini $t f + \varphi$ fonksiyonunu minimize etme problemiyle değiştirir. Küçük bir $t$ engeli, büyük bir $t$ amaç fonksiyonunu öne çıkarır.

::: definition def:ipm-central-path (Merkezî yol)
$t > 0$ için $x^*(t)$, var olduğunda ve tek olduğunda $t f + \varphi$ fonksiyonunun minimum noktası olsun. $t \mapsto x^*(t)$ eğrisine @eq:ipm-problem probleminin **merkezî yol**u (central path) denir. $\varphi$'nin minimum noktası, varsa, $D^\circ$ kümesinin analitik merkezidir.
:::

::: lean def:ipm-central-path
:::

“$[0, 1]$ üzerinde $x$'i minimize edin” için $t - 1/x + 1/(1 - x) = 0$ koşulu $t x^2 - (t + 2) x + 1 = 0$ denklemidir ve bunun $(0, 1)$ içindeki kökü şudur:
$$ x^*(t) = \frac{t + 2 - \sqrt{t^2 + 4}}{2t} . $$
Buna göre $x^*(1) = (3 - \sqrt5)/2 \approx 0.382$, $x^*(4) \approx 0.191$, $x^*(16) \approx 0.0586$ ve büyük $t$ için $x^*(t) \approx 1/t$ olur (`TestBarrierInterval`). @fig:ipm-barrier içindeki resim $t x + \varphi(x)$ fonksiyonlarını gösterir.

::: figure fig:ipm-barrier {fig=c4-ipm-barrier width=0.8}
$[0, 1]$ aralığının gri çizilen $\varphi(x) = -\log x - \log(1 - x)$ engeli ve $t = 1$, $4$ ve $16$ için $t x + \varphi(x)$ fonksiyonları. Noktalar minimum noktalarını, $x^*(t) \approx 0.382$, $0.191$ ve $0.0586$ değerlerini gösterir. Bunlar $t$ büyüdükçe $0$ çözümüne doğru ilerler.
:::

::: proposition prop:ipm-central-path-exists (Sınırlı bir çokyüzlünün merkezî yolu) {lean="none: the existence of the minimizer needs a long argument on the growth of the barrier near the boundary"}
$P = \{ x : Ax \le b \}$ sınırlı olsun ve $Ax < b$ olan bir nokta içersin. O zaman her $c \in \mathbb{R}^n$ ve $t > 0$ için $t \langle c, x \rangle + \varphi(x)$ fonksiyonunun tek bir minimum noktası vardır. Dolayısıyla “$P$ üzerinde $\langle c, x \rangle$'i minimize edin” probleminin merkezî yolu vardır, analitik merkez de vardır.
:::

::: proof
$d \ne 0$ için $Ad = 0$ ise $P$, kendi bir noktasından $d$ yönünde geçen doğruyu içerir ve $P$ sınırlı olmaz. Demek ki $A$'nın rankı $n$'dir ve @prop:ipm-barrier-convex gereğince $F = t \langle c, \cdot \rangle + \varphi$ kesin dışbükeydir. En çok bir minimum noktası vardır. $x_0$, $Ax_0 < b$ olan bir nokta olsun. Doğrusal terim kompakt $P$ kümesi üzerinde sınırlıdır ve $P$'nin sınırında $\varphi \to +\infty$ olur. Bu yüzden $\{ x : F(x) \le F(x_0) \}$ kümesi sınırdan uzak kalır, kapalı ve sınırlıdır ve $F$ minimumuna bu küme üzerinde ulaşır.
:::

Aynı ispat, olurlu küme sınırlı ve $t f + \varphi$ kesin dışbükey olduğunda dışbükey $f$ ve $g_i$ için de çalışır. @fig:ipm-central-path içindeki resim, düzlemdeki bir doğrusal programın merkezî yolunu gösterir.

::: figure fig:ipm-central-path {fig=c4-ipm-central-path width=1}
“$x, y \ge 0$, $x + 2y \le 4$ ve $3x + y \le 6$ koşullarında $-(x + y)$'yi minimize edin” probleminin merkezî yolu. Yol, $(0.683, 0.724)$ yakınındaki analitik merkezde başlar ve $(\frac85, \frac65)$ çözümünde biter. Kapalı eğriler, $t = 1$, $4$ ve $16$ için $x^*(t)$ noktasının çevresindeki $t f + \varphi = \min (t f + \varphi) + d$ düzey eğrileridir ($d = 0.5$, $2$ ve $5$).
:::

## Merkezî yoldaki boşluk

Merkezî yolun her noktası, Bölüm 4'teki dual problemin bir noktasıyla birlikte gelir ve böylece kendi hatası için bir sınır da verir.

::: theorem thm:ipm-central-path-gap (Merkezî yoldaki boşluk)
$f$ ve $g_i$ dışbükey ve türevlenebilir olsun, $x^*(t)$ de $t f + \varphi$ fonksiyonunu minimize etsin. $\lambda_i^*(t) = -1/\big(t \, g_i(x^*(t))\big)$ alın. O zaman $\lambda^*(t) > 0$ olur ve $\lambda^*(t)$'nin dual fonksiyondaki (@eq:ldual-dual-function) değeri şudur:
$$ q(\lambda^*(t)) = f(x^*(t)) - \frac{m}{t} , $$
Ayrıca $f(x^*(t)) - p^* \le m/t$ olur.
:::

::: lean thm:ipm-central-path-gap
:::

İspatın planı üç adımdan oluşur; eşitlik kısıtları da eklenerek ayrıntılar @exr:ipm-central-path-gap-proof alıştırmasında istenir.

1. $t f + \varphi$ fonksiyonunun gradyanı $x^*(t)$ noktasında $0$'dır. Bunu $t$'ye bölün: orada $\nabla f + \sum_i \lambda_i^*(t) \nabla g_i = 0$ olur.
2. $f + \sum_i \lambda_i^*(t) g_i$ Lagrange fonksiyonu dışbükeydir ve $x^*(t)$ noktasında gradyanı sıfırdır. Bu yüzden $x^*(t)$ onu minimize eder ve $q(\lambda^*(t)) = f(x^*(t)) + \sum_i \lambda_i^*(t) g_i(x^*(t)) = f(x^*(t)) - m/t$ olur.
3. Zayıf dualite (@thm:ldual-weak) $q(\lambda^*(t)) \le p^*$ verir.

$(x^*(t), \lambda^*(t))$ çifti, KKT koşullarını (@eq:kkt-conditions) sağlar. Tek fark, $\lambda_i g_i = 0$ tamamlayıcı gevşekliğinin $\lambda_i g_i = -1/t$ biçiminde gevşetilmesidir. $t \to \infty$ iken gevşetilmiş koşullar gerçek koşullara yaklaşır. “$[0, 1]$ üzerinde $x$'i minimize edin” için sınır $2/t$'dir. @fig:ipm-central-path programı için sınır $4/t$'dir ve resmin programı, $(x^*(t), \lambda^*(t))$ çiftinin boşluğunun $4/t$'ye eşit olduğunu kontrol eder.

## Engel yöntemi

$m/t$ sınırı yöntemi önerir: bir $t$ için merkezleyin, $t$'yi bir çarpanla artırın ve son noktadan başlayarak yeniden merkezleyin.

::: algorithm alg:ipm-barrier (Engel yöntemi) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
Girdi: kesin olurlu bir $x$, ilk parametre $t_0 > 0$, bir $\kappa > 1$ çarpanı ve bir $\varepsilon > 0$ toleransı.
1. $t = t_0$ olsun
2. tekrarlayın:
3. | merkezleme: $x$'ten başlayarak $t f + \varphi$ fonksiyonunu sönümlü Newton ile minimize edin ve $x$, bulunan minimum noktası olsun
4. | $m/t < \varepsilon$ ise: $x$ döndürün
5. | $t = \kappa t$ olsun
:::

`examples/C4/interior/` içindeki `Barrier` fonksiyonunun döngü gövdesi şöyledir:

```go file=examples/C4/interior/barrier.go region=barrier
tr := newton.Damped(Centering(f, g, t), x, 0.01, 0.5, 1e-5, 500) // centering step
x = tr.X
out = append(out, Center{t, x, m / t, len(tr.Steps)})
if m/t < eps { // the duality gap is at most m/t
    return out
}
t *= kappa
```

Merkezleme, @def:qnwt-decrement tanımındaki Newton azalmasıyla $\frac12 \lambda(x)^2 \le 10^{-5}$ olduğunda durur. Sönümlü Newton yöntemi $D^\circ$ kümesinden hiç çıkmaz, çünkü dışarıda $\varphi = +\infty$'dir ve geri izleme, kümeden çıkacak her adımı kısaltır.

::: corollary cor:ipm-barrier-count (Merkezleme adımlarının sayısı) {lean="none: the claim is about runs of the barrier method, which has no Lean version in Mathlib"}
@alg:ipm-barrier algoritmasının her merkezlemesi kesin olsun ve $m / (t_0 \varepsilon) \ge 1$ olsun. O zaman yöntem $k + 1$ merkezleme adımından sonra durur. Burada $k$, $m/(t_0 \kappa^k) < \varepsilon$ koşulunu sağlayan en küçük tam sayıdır, yani $k = \lfloor \log(m/(t_0 \varepsilon)) / \log \kappa \rfloor + 1$. Döndürdüğü noktada $f(x) - p^* < \varepsilon$ olur.
:::

::: proof
$j + 1$ numaralı merkezlemeden sonra parametre $t_0 \kappa^j$ olur ve 4. adımdaki test $m/(t_0 \kappa^j)$ değerini $\varepsilon$ ile karşılaştırır. $f(x) - p^*$ üzerindeki sınır @thm:ipm-central-path-gap teoremidir.
:::

“$[0, 1]$ üzerinde $x$'i minimize edin” için $t_0 = 1$, $\kappa = 2$ ve $\varepsilon = 10^{-3}$ alındığında sonuç $k = \lfloor \log_2 2000 \rfloor + 1 = 11$ verir ve yöntem $12$ merkezleme adımı atar (`TestBarrierInterval`). $\kappa$ büyüdükçe merkezleme adımlarının sayısı azalır, ama her merkezleme hedefinden daha uzakta başlar ve daha çok Newton adımı ister. Bir merkezlemenin Newton adımlarını @sec:ipm-self-concordance sınırlar, bu dengeyi de @exr:ipm-barrier-counts-compute ölçer.

Yöntem kesin olurlu bir başlangıç ister. Hiçbiri bilinmiyorsa birinci aşama, herhangi bir $x$ ve büyük bir $s$ değerinden başlayarak “$g_i(x) \le s$ koşulunda $s$'yi minimize edin” problemini çözer ve $s < 0$ olur olmaz durur [@boyd2004, Kısım 11.4].

::: check chk:ipm-barrier
“$\lvert x \rvert \le 1$ ve $\lvert y \rvert \le 1$ koşullarında $x + y$'yi minimize edin” problemini $m = 4$ eşitsizlikle yazın ve merkezî yol $x^*(t)$'yi bulun. $t = 1$ için $f(x^*(t)) - p^* \le 4/t$ sınırını kontrol edin ve büyük $t$ için $x^*(t) + (1, 1)$ noktasının yaklaşık $(1/t, 1/t)$ olduğunu gösterin.
:::
