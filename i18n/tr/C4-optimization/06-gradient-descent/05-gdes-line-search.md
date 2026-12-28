---
title: Doğru araması
source: content/C4-optimization/06-gradient-descent/05-gdes-line-search.md
source_hash: "36f4db22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:gdes-convex kısmındaki $1/L$ adımı $L$ sabitini gerektirir; bu sabit nadiren bilinir ve en kötü yeri betimler. Bir [[line-search|doğru araması]], $t_k$ adımını $f$'nin $x_k - t \nabla f(x_k)$ ışını boyunca aldığı değerlerden seçer. Bu kısım, kuadratik bir fonksiyon üzerinde kesin doğru aramasını ve N2'deki @alg:gradient-descent algoritmasında olduğu gibi Armijo koşuluyla geri izlemeyi ele alır.

## Kesin doğru araması

$A$ simetrik pozitif tanımlı olsun ve $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ olsun. Gradyanı $g = Ax - b \ne 0$ olan bir $x$ noktasında fonksiyon, ışın boyunca $t$ değişkeninin bir parabolüdür:
$$ f(x - t g) = f(x) - t \, g^{\mathsf T} g + \frac{t^2}{2} \, g^{\mathsf T} A g . $$
Parabolün minimumu şu noktadadır:
$$ t = \frac{g^{\mathsf T} g}{g^{\mathsf T} A g} . $$ {#eq:gdes-exact-step}
Bu, kesin doğru aramalı gradyan inişidir. Paketteki `Exact` fonksiyonu adımı hesaplar:

```go file=examples/C4/gradient/gradient.go region=exact
t := gg / convex.Dot(g, mulVec(q.A, g)) // the minimum of the parabola t ↦ f(x − t g)
```

::: proposition prop:gdes-exact-line-search (Kesin doğru aramasının hızı) {lean="none: the proof needs the Kantorovich inequality, which Mathlib does not have"}
$A$ simetrik pozitif tanımlı olmak üzere $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ olsun. $\mu$ ve $L$, $A$'nın en küçük ve en büyük özdeğeri olsun ve $\kappa = L/\mu$ olsun. @eq:gdes-exact-step adımlarıyla yapılan gradyan inişi şunu sağlar:
$$ f(x_{k+1}) - f^* \le \Big( \frac{\kappa - 1}{\kappa + 1} \Big)^2 \big( f(x_k) - f^* \big) . $$
:::

::: proof
Minimum noktası $x^* = A^{-1} b$'dir. @prop:itm-quadratic gereğince, $r(x) = b - Ax$ artığıyla $f(x) - f^* = \frac12 \lVert x - x^* \rVert_A^2$ ve $\nabla f(x) = -r(x)$ olur. Bu durumda $t_k = r_k^{\mathsf T} r_k / r_k^{\mathsf T} A r_k$ olmak üzere $x_{k+1} = x_k + t_k r_k$ adımı, C1'deki en dik iniş adımıdır (@def:itm-steepest-descent). @thm:itm-descent-rate gereğince $e_k = x^* - x_k$ hataları $\lVert e_{k+1} \rVert_A \le \frac{\kappa - 1}{\kappa + 1} \lVert e_k \rVert_A$ eşitsizliğini sağlar. Bunun karesini alın ve $\frac12$ ile çarpın.
:::

Sınır iyileştirilemez: @eq:gdes-valley vadisinde $(\kappa, 1)$ noktasından başlandığında her adım $f$'yi önermedeki çarpanla çarpar (@exr:gdes-exact-worst). $\kappa = 10$ için bütün adımlar $2/11$'dir, $f$ her adımda $\frac{81}{121}$ çarpanıyla küçülür ve $28$ adım onu $10^{-3}$'ün altına indirir (`TestExactZigzag`). Bu, @fig:gdes-opening içindeki zikzaktır.

Bu çarpan, @prop:gdes-optimal-step içindeki $2/(\mu + L)$ en iyi sabit adımının çarpanıdır ve $(10, 1)$ noktasından başlandığında ikisi aynı yinelemeleri verir. Kesin doğru araması ne $\mu$'ye ne de $L$'ye ihtiyaç duyar; ama kuadratik olmayan bir fonksiyon için ışın boyunca minimumun formülü yoktur ve onu dikkatle aramak $f$'nin çok sayıda değerine mal olur. Uygulamadaki yöntemler, $f$'yi yeterince düşüren herhangi bir adımı kabul eder.

## Armijo koşulu

::: definition def:gdes-armijo (Armijo koşulu)
$d$, $f$'nin $x$ noktasındaki bir iniş yönü olsun (@def:gdes-descent-direction) ve $c \in (0, 1)$ olsun. Bir $t > 0$ adımı, şu durumda **Armijo koşulu**nu (Armijo condition) sağlar:
$$ f(x + t d) \le f(x) + c \, t \, \langle \nabla f(x), d \rangle . $$ {#eq:gdes-armijo}
$g = \nabla f(x)$ olmak üzere $d = -g$ yönü için koşul $f(x - t g) \le f(x) - c \, t \lVert g \rVert^2$ olur.
:::

::: lean def:gdes-armijo
:::

Koşula yeterli azalma koşulu da denir. $\varphi(t) = f(x + t d)$ ile koşul, $\varphi$'nin grafiğinin $(0, \varphi(0))$ noktasından geçen ve eğimi $c \varphi'(0)$ olan, teğetten daha az dik doğrunun altında kalmasını ister. $\varphi(t) = \varphi(0) + t \varphi'(0) + o(t)$ ve $\varphi'(0) < c \varphi'(0)$ olduğundan, koşul bütün küçük $t > 0$ için sağlanır. @fig:gdes-armijo içindeki resim bunu gösterir.

$t_k$ adımını $f$'nin, bazen de $\nabla f$'nin ışın boyunca aldığı değerlerden seçen bir kurala **doğru araması** (line search) denir. En basit kural bir adım dener ve Armijo koşulu sağlanana kadar onu kısaltır.

::: algorithm alg:gdes-backtracking (Geri izlemeli doğru araması) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, $g = \nabla f(x) \ne 0$ olan bir $x$ noktası, bir $t_0 > 0$ deneme adımı, bir $\beta \in (0, 1)$ çarpanı ve bir $c \in (0, 1)$ sabiti.
1. $t = t_0$ olsun
2. $f(x - t g) > f(x) - c \, t \lVert g \rVert^2$ iken:
3. | $t = \beta t$ olsun
4. $t$'yi ve $x - t g$ yeni noktasını döndürün
:::

Geri izlemeli gradyan inişi, algoritmayı her yinelemede aynı $t_0$ ile çalıştırır. $\beta = \frac12$ ile bu, N2'deki @alg:gradient-descent algoritmasıdır ve o algoritma $c = 10^{-4}$ önerir. Paketteki `Backtracking` fonksiyonu algoritmayı izler:

```go file=examples/C4/gradient/gradient.go region=backtracking
t := t0
for {
    for i := range x {
        y[i] = x[i] - t*g[i]
    }
    if p.F(y) <= fx-c*t*gg { // the Armijo condition
        break
    }
    t *= beta // the step was too long: shrink it
}
```

::: figure fig:gdes-armijo {fig=c4-gdes-armijo width=0.8}
$g = (10, 10)$ olan $(10, 1)$ noktasında $\frac12 (x^2 + 10 y^2)$ vadisi üzerinde Armijo koşulu. Eğri $\varphi(t) = f(x - t g) = 55 - 200 t + 550 t^2$'dir. İnce düz çizgi $55 - 200 t$ teğetidir, kesikli çizgi ise $c = \frac12$ için $55 - 100 t$ Armijo doğrusudur. Kabul edilen adımlar $[0, \frac{2}{11}]$ aralığını oluşturur. $t_0 = 1$ ve $\beta = \frac12$ ile geri izleme $1$, $\frac12$ ve $\frac14$ adımlarını reddeder, $\frac18$ adımını kabul eder.
:::

## Adımlar çok kısa değildir

Armijo koşulu tek başına çok küçük adımlara izin verir. Geri izleme bunları önler, çünkü bir adımı yalnızca başarısızlıktan sonra kısaltır ve başarısızlık adımın uzun olduğunu gösterir.

::: proposition prop:gdes-armijo-step-bound (Geri izleme yeterince uzun bir adım bulur)
$f$ L-pürüzsüz olsun, $g = \nabla f(x) \ne 0$ ve $c \in (0, 1)$ olsun.

1. $0 < t \le 2(1 - c)/L$ olan her $t$ adımı, $d = -g$ için Armijo koşulunu sağlar.
2. @alg:gdes-backtracking sonlu sayıda küçültmeden sonra durur ve döndürdüğü $t$ adımı şunu sağlar:
$$ t \ge \min \Big( t_0 , \frac{2 \beta (1 - c)}{L} \Big) . $$
$c = \frac12$ için sınır $t \ge \min(t_0, \beta/L)$ olur.
:::

::: proof
1. @prop:gdes-one-step gereğince $f(x - t g) \le f(x) - t (1 - Lt/2) \lVert g \rVert^2$ olur. $t \le 2(1 - c)/L$ ise $Lt/2 \le 1 - c$ olur, yani $1 - Lt/2 \ge c$ ve Armijo koşulu sağlanır.
2. Algoritma $t_0, \beta t_0, \beta^2 t_0, \dots$ adımlarını dener. $\beta^j t_0 \to 0$ olduğundan denemelerden biri en çok $2(1 - c)/L$ olur ve madde 1 gereğince döngü o denemede ya da daha önce durur. $t_0$ kabul edilirse sınır sağlanır. Aksi hâlde $j \ge 1$ için $t = \beta^j t_0$ kabul edilir ve ondan önceki $t/\beta$ denemesi başarısız olmuştur. Madde 1 gereğince $t/\beta > 2(1 - c)/L$ olur, yani $t > 2 \beta (1 - c)/L$.
:::

::: lean prop:gdes-armijo-step-bound
:::

Kabul edilen adım $2/L$'den uzun olabilir, çünkü gerçek ışın boyunca eğrilik $L$'den çok daha az olabilir. $\kappa = 10$ olan vadide $(10, 1)$ noktasından başlanınca, $t_0 = 1$ ve $\beta = c = \frac12$ ile adımlar $0.125, 0.5, 0.0625$ örüntüsünü tekrarlar ve hepsi en az $\beta/L = 0.05$'tir (`TestBacktracking`). Değer $k = 18$'de $10^{-3}$'ün altına düşer; sabit $1/L$ adımıyla bu $52$ adım sürer.

::: theorem thm:gdes-backtracking (Geri izlemeyle hızlar) {lean="none: Mathlib has no convergence rates for gradient methods with line search"}
$f$ L-pürüzsüz olsun ve $c = \frac12$, bir $t_0$ deneme adımı ve bir $\beta$ çarpanı ile her yinelemede @alg:gdes-backtracking algoritmasını kullanan gradyan inişini çalıştırın. $t_{\min} = \min(t_0, \beta/L)$ ve $g_k = \nabla f(x_k)$ olsun.

1. Her adım $t_k \ge t_{\min}$ ve $f(x_{k+1}) \le f(x_k) - \frac{t_{\min}}{2} \lVert g_k \rVert^2$ eşitsizliklerini sağlar.
2. $f$, $f_{\inf}$ ile alttan sınırlıysa şu eşitsizlik geçerlidir:
$$ \min_{0 \le j < k} \lVert g_j \rVert^2 \le \frac{2 \big( f(x_0) - f_{\inf} \big)}{t_{\min} \, k} . $$
3. $f$, $\mu$-kuvvetli dışbükey ise şu eşitsizlik geçerlidir:
$$ f(x_k) - f^* \le (1 - \mu t_{\min})^k \big( f(x_0) - f^* \big) . $$
4. $f$ dışbükeyse ve bir $x^*$ minimum noktası varsa şu eşitsizlik geçerlidir:
$$ f(x_k) - f^* \le \frac{\lVert x_0 - x^* \rVert^2}{2 t_{\min} \, k} . $$
:::

::: proof
1. $t_k$ üzerindeki sınır, $c = \frac12$ ile @prop:gdes-armijo-step-bound önermesinin 2. maddesidir. Armijo koşulu $f(x_{k+1}) \le f(x_k) - \frac{t_k}{2} \lVert g_k \rVert^2$ verir ve $t_k \ge t_{\min}$ olur.
2. Madde 1'deki eşitsizliği $j = 0, \dots, k - 1$ için toplayın. Toplam teleskopik olarak sadeleşir:
$$ \frac{t_{\min}}{2} \sum_{j = 0}^{k - 1} \lVert g_j \rVert^2 \le f(x_0) - f(x_k) \le f(x_0) - f_{\inf} . $$
$k$ terimin en küçüğü en çok ortalamalarına eşittir.
3. @eq:cvxf-pl gereğince $\lVert g_k \rVert^2 \ge 2 \mu \big( f(x_k) - f^* \big)$ olur. Bunu madde 1'deki eşitsizlikte yerine koyun ve $f^*$'yi çıkarın:
$$ f(x_{k+1}) - f^* \le (1 - \mu t_{\min}) \big( f(x_k) - f^* \big) . $$
$\mu \le L$ olduğundan $0 < \mu t_{\min} \le \mu \beta / L < 1$ olur. $k$ üzerinden tümevarım iddiayı verir.
4. İspat, değişen adımlara dikkat edilerek @thm:gdes-convex-rate ispatını izler; bu, @exr:gdes-backtracking-proof alıştırmasıdır.
:::

$t_0 \ge \beta/L$ olduğunda sınırlar, @thm:gdes-nonconvex-rate, @thm:gdes-strong-rate ve @thm:gdes-convex-rate teoremlerindeki sınırların $L$ yerine $L/\beta$ konmuş hâlidir. $\beta = \frac12$ için sınırlar en çok $2$ çarpanıyla kötüleşir ve hiçbir sabitin bilinmesi gerekmez. Bir adımdaki deneme sayısı en çok $1 + \log_{1/\beta} (t_0/t_{\min})$'dir. Genel bir $c$ için hızlar yalnızca sabitlerinde değişir; @exr:gdes-armijo-rule, Armijo'nun analizini izler [@armijo1966].

Boyd ve Vandenberghe geri izlemeyi şu fonksiyon üzerinde dener:
$$ f(x, y) = e^{x + 3y - 0.1} + e^{x - 3y - 0.1} + e^{-x - 0.1} , $$
burada $f^* = 2 \sqrt2 \, e^{-0.1}$'dir [@boyd2004, Kısım 9.3]. Fonksiyon her sınırlı küme üzerinde kuvvetli dışbükey ve L-pürüzsüzdür. Bu yüzden madde 3'ün analizi, yinelemeleri ve deneme noktalarını içeren bir yuvarın sabitleriyle uygulanabilir. $(-1, 1)$ noktasından başlanınca $t_0 = 1$ ve $\beta = c = \frac12$ ile $f(x_k) - f^*$ farkı $k = 0$'da $6.6$, $k = 10$'da $7.9 \cdot 10^{-5}$ ve $k = 30$'da $9.7 \cdot 10^{-14}$'tür. Bu, madde 3'ün öngördüğü gibi çarpanı yaklaşık $0.36$ olan doğrusal bir hızdır.

## Diğer adımlar

J. Barzilai ve J. Borwein 1988'de son iki yinelemeden gelen bir adım önerdi [@barzilai1988]. $s = x_k - x_{k-1}$ ve $y = g_k - g_{k-1}$ ile adım şudur:
$$ t_k = \frac{s^{\mathsf T} s}{s^{\mathsf T} y} . $$
Kuadratik bir fonksiyonda $1/t_k$, $A$'nın bir Rayleigh bölümüdür, yani son adım boyunca eğriliktir. Bu adım $f$'yi her adımda düşürmez ve bu bölümün hızları ona uygulanmaz, ama birçok problemde çok daha hızlıdır. Geri izleme yapmayan yöntemler, Armijo koşuluna $\varphi'(t)$ eğiminin yeterince yükseldiğini sınayan bir test ekler; bu iki teste Wolfe koşulları denir [@nocedal2006].

::: check chk:gdes-line-search
$\mathbb{R}$ üzerinde $f(x) = x^2$, $x_0 = 1$, $t_0 = 1$ ve $\beta = c = \frac12$ olsun. @alg:gdes-backtracking hangi deneme adımlarını reddeder, hangisini kabul eder? $x_1$'i bulun ve adımı @prop:gdes-armijo-step-bound sınırıyla karşılaştırın.
:::
