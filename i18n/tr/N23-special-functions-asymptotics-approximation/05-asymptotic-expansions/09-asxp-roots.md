---
title: Denklemlerin kökleri
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/09-asxp-roots.md
source_hash: "75f2f41c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bilinen bir noktanın yakınındaki kök

$x \tan x = 1$'in çözümleri nerededir? Denklemi $\tan x = \frac1x$ olarak yazarız. @fig:asxp-tangent iki grafiği gösteriyor. Her $k \ge 0$ tam sayısı için $(k\pi, k\pi + \frac\pi2)$ içinde bir $x_k$ çözümü vardır, çünkü $x \tan x$ orada 0'dan sonsuza artar. Büyük $k$ için $\frac1x$'in grafiği 0'a yakındır, dolayısıyla $x_k$, $k\pi$'ye yakındır. Ne kadar yakındır?

::: figure fig:asxp-tangent {fig=n23-asxp-tangent width=0.85}
$0 < x < 11$ için $\tan x$ ve $\frac1x$'in grafikleri. Noktalar $x \tan x = 1$'in $x_0, x_1, x_2, x_3$ çözümleridir. Bunlar tanjantın $\pi, 2\pi, 3\pi$ sıfırlarına (içi boş noktalar) gittikçe yaklaşır.
:::

Yöntem yinelemedir. Denklemi, $y$ değiştiğinde yalnızca çok az değişen bir $g$ fonksiyonuyla $y = g(y)$ biçiminde yazarız. Sonra $y$'nin kaba bir değeriyle başlar ve onu $g$'de yerine koyarız. Her adım hatayı $|g'|$ büyüklüğünde bir çarpanla küçültür. Asimptotik bir problemde bu çarpan 0'a yakınsar, dolayısıyla her adım açılımın yeni bir terimini de verir.

::: proposition prop:asxp-tangent-roots (x tan x = 1'in kökleri) {lean="none: Mathlib has no expansions of roots"}
$k \ge 1$ için $x_k$, $x \tan x = 1$'in $(k\pi, k\pi + \frac\pi2)$ içindeki çözümü olsun. O zaman
$$ x_k = k\pi + \frac{1}{k\pi} - \frac{4}{3 (k\pi)^3} + O(k^{-5}) \qquad (k \to \infty) . $$ {#eq:asxp-tangent-roots}
:::

::: proof
$p = k\pi$ ve $0 < y < \frac\pi2$ olmak üzere $x_k = p + y$ olsun. $\tan(p + y) = \tan y$ olduğundan denklem şunu söyler:
$$ y = g(y) , \qquad g(y) = \arctan \frac{1}{p + y} . $$ {#eq:asxp-tangent-iteration}
Aşağıdaki bütün $O$'lar $p \to \infty$ içindir. $u > 0$ için $\arctan u < u$ olduğundan $0 < y < \frac1p$'dir. Demek ki $u = \frac{1}{p + y}$ için $u = \frac1p + O(p^{-3})$'tür ve $\arctan u = u + O(u^3)$ ile $y = \frac1p + O(p^{-3})$ elde ederiz.

Bunu yeniden sağ tarafa koyarız. Şimdi
$$ u = \frac1p \cdot \frac{1}{1 + y/p} = \frac1p - \frac{y}{p^2} + O(p^{-5}) = \frac1p - \frac{1}{p^3} + O(p^{-5}) , $$
Ayrıca $\arctan u = u - \frac{u^3}{3} + O(u^5)$ eşitliği $y = \frac1p - \frac{1}{p^3} - \frac{1}{3p^3} + O(p^{-5})$ verir.
:::

| $k$ | $k\pi + \frac{1}{k\pi}$ | Üç terimle | $x_k$ |
| --- | --- | --- | --- |
| $1$ | $3.4599025$ | $3.4169005$ | $3.4256185$ |
| $2$ | $6.4423403$ | $6.4369650$ | $6.4372982$ |
| $5$ | $15.7716252$ | $15.7712812$ | $15.7712849$ |

Bir adım daha, sonraki terim olan $\frac{53}{15 (k\pi)^5}$'i verir. Bir sayı bulmak için açılıma hiç gerek yoktur. @eq:asxp-tangent-iteration eşitliğinin kendisini yineleyebiliriz. Burada $|g'(y)| = \frac{1}{1 + (p + y)^2} < \frac{1}{10}$'dur, dolayısıyla $k = 1$ için bile her adım birden fazla yeni ondalık basamak verir. Bu döngü `examples/N23/asymptotics` Go paketindedir.

```go file=examples/N23/asymptotics/asymptotics.go region=fixed
func Fixed(g func(float64) float64, y, tol float64, max int) (float64, int) {
    for n := 1; n <= max; n++ {
        next := g(y)
        if math.Abs(next-y) <= tol {
            return next, n
        }
        y = next
    }
    return y, max
}

// TangentRoot returns the root of x tan x = 1 between kπ and kπ + π/2.
func TangentRoot(k int) (x float64, steps int) {
    p := float64(k) * math.Pi
    y, steps := Fixed(func(y float64) float64 { return math.Atan(1 / (p + y)) }, 0, 1e-14, 60)
    return p + y, steps
}

// Lambert returns the solution W of W e^W = y for y > e.
func Lambert(y float64) (w float64, steps int) {
    l := math.Log(y)
    return Fixed(func(w float64) float64 { return l - math.Log(w) }, l, 1e-14*l, 1000)
}
```

## Lambert denklemi

$y > 0$ için $W(y) > 0$, $W e^W = y$'nin çözümü olsun. Sol taraf 0'dan sonsuza artar, dolayısıyla tam olarak bir çözüm vardır. $W$ fonksiyonuna Lambert $W$ fonksiyonu denir [@corless1996]. Bir bilinmeyen hem bir üste hem de üssün dışında bulunduğunda bu fonksiyon ortaya çıkar. Büyük $y$ için $W(y)$ ne kadar büyüktür? Denklemin logaritması $W + \ln W = \ln y$'dir. $\ln W$ sayısı $W$'den çok küçüktür. Demek ki $W = \ln y - \ln W$'yi yineleriz.

::: proposition prop:asxp-lambert (Büyük argümanlar için Lambert fonksiyonu) {lean="none: Mathlib has no expansion of this function"}
$y > e$ için $W(y)$, $W e^W = y$'nin çözümü olsun. $y \to \infty$ iken
$$ W(y) = \ln y - \ln \ln y + \frac{\ln \ln y}{\ln y} + O \Big( \Big( \frac{\ln \ln y}{\ln y} \Big)^2 \Big) . $$ {#eq:asxp-lambert}
:::

::: proof
$L = \ln y > 1$ ve $\ell = \ln L$ olsun. $1 \cdot e^1 < y$ olduğundan $W > 1$'dir. Demek ki $\ln W > 0$ ve $W = L - \ln W < L$'dir. Dolayısıyla $0 < \ln W < \ell$'dir. Yineleme buradan başlar.

*Birinci adım.* $\ln W = \ln (L - \ln W) = \ell + \ln \big( 1 - \frac{\ln W}{L} \big)$'dir. Burada $0 < \frac{\ln W}{L} < \frac\ell L \to 0$'dır, dolayısıyla $\ln W = \ell + O(\frac\ell L)$'dir.

*İkinci adım.* Bunu sağ tarafa koyarız:
$$ \ln W = \ell + \ln \Big( 1 - \frac{\ell}{L} + O \Big( \frac{\ell}{L^2} \Big) \Big) = \ell - \frac\ell L + O \Big( \frac{\ell}{L^2} \Big) + O \Big( \frac{\ell^2}{L^2} \Big) . $$
$y \ge e^e$ için $\ell \ge 1$'dir, dolayısıyla iki hata da $O(\ell^2 / L^2)$'dir. Şimdi $W = L - \ln W$, @eq:asxp-lambert açılımını verir.
:::

::: example ex:asxp-lambert (W'nin üç değeri)
| $y$ | $\ln y - \ln \ln y$ | Üç terimle | $W(y)$ | $\frac{\ln \ln y}{\ln y}$ |
| --- | --- | --- | --- | --- |
| $10^3$ | $4.9751$ | $5.2549$ | $5.2496$ | $0.28$ |
| $10^6$ | $11.1897$ | $11.3798$ | $11.3834$ | $0.19$ |
| $10^{100}$ | $224.8193$ | $224.8429$ | $224.8431$ | $0.024$ |

$\ln y$'den başlayarak $W \mapsto \ln y - \ln W$'nin yinelenmesi, $y = 1000$ için $6.9078$, $4.9751$, $5.3033$, $5.2394$, $5.2515$, $5.2492$ değerlerini ve $5.2496$ limitini verir. $-\frac1W$ türevi negatif olduğundan değerler limitin sırayla iki yanındadır. Hata her adımda yaklaşık $\frac1W \approx 0.19$ katına iner.
:::

$L = \ln y$ ve $\ell = \ln \ln y$ ile @eq:asxp-lambert içindeki terimlerin ölçeği $L, \ell, \frac\ell L, \frac{\ell^2}{L^2}, \dots$'dir. Bu, kuvvetlerden oluşan bir ölçek değildir. Daha çok adım, $\frac{\ell^2 - 2\ell}{2L^2}$ gibi başka terimler verir.

::: pitfall pit:asxp-loglog (İç içe logaritmalar yavaştır)
$\frac{\ln \ln y}{\ln y}$ oranı 0'a yakınsar, ama bunu beklemeyin. $y = 10^6$'da hâlâ $0.19$'dur ve $y = 10^{100}$'de $0.024$'tür. Bir hata terimi $\ln \ln y$ içeriyorsa, bilgisayarla yapılan bir test yanlış bir sanıyı destekleyebilir. Sayılar için yinelemeyi kullanın; açılımı yalnızca biçimi görmek için kullanın.
:::

::: check chk:asxp-roots
1. $x_{10}$'u bulmak için @eq:asxp-tangent-roots açılımını iki terimle kullanın. Üçüncü terim ne kadar büyüktür?
2. $x \mapsto \frac{1}{\tan x}$ yinelemesinin sabit noktaları arasında $x_k$ çözümleri de vardır. Bu yineleme büyük $k$ için neden işe yaramaz?
3. $W(y) = \ln \frac{y}{W(y)}$ olduğunu gösterin ve $W(e)$ ile $W(2 e^2)$'yi bulun.
:::
