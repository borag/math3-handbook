---
title: "Kirchhoff formülü"
source: content/N9-partial-differential-equations/06-wave-equation/05-pwv-kirchhoff.md
source_hash: "cdd42300"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Formül

$n = 3$ ve $c = 1$ olsun. @cor:pwv-string gereğince $v = rM_u$ fonksiyonu, $rM_g$ ve $rM_h$ verileriyle bir tel gibi hareket eder. d'Alembert formülü $v$'yi verir ve $v_r(0, t)$, $u(x, t)$'dir. Bu bize $u$'nun ne olması gerektiğini söyler. Teorem, sonucun bir çözüm olduğunu söyler. N8 formülü ifade eder (@eq:fpde-kirchhoff) ve yalnızca Schwartz fonksiyonları için, bir alıştırmada, ispatlar.

::: theorem thm:pwv-kirchhoff (Kirchhoff formülü) {lean="none: Mathlib has no spherical means and no surface integrals on spheres in R^3 with derivatives in the radius"}
$g \in C^3(\mathbb{R}^3)$ ve $h \in C^2(\mathbb{R}^3)$ olsun. $x \in \mathbb{R}^3$ ve $t \ge 0$ için şunu alın:
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_g(x, t) \big) + t \, M_h(x, t) . $$ {#eq:pwv-kirchhoff}

1. $u$ fonksiyonu $\mathbb{R}^3 \times [0, \infty)$ üzerinde $C^2$ sınıfındandır ve $u_{tt} = \Delta u$'yu $u(x, 0) = g(x)$ ve $u_t(x, 0) = h(x)$ ile çözer.
2. $T > 0$ olsun. $\mathbb{R}^3 \times [0, T]$ üzerinde bu verilerle $C^2$ sınıfından başka çözüm yoktur.
3. $t > 0$ için şu geçerlidir:
$$ u(x, t) = \frac{1}{4\pi t^2} \int_{\partial B(x, t)} \Big( g(y) + \nabla g(y) \cdot (y - x) + t \, h(y) \Big) \, dS(y) . $$ {#eq:pwv-kirchhoff-surface}
:::

İki biçimiyle bu formüle **Kirchhoff formülü** (Kirchhoff's formula) denir.

::: proof
Plan: önce $tM_h$'nin, sonra $\partial_t(tM_g)$'nin denklemi çözdüğünü gösteririz, sonra iki başlangıç değerini kontrol ederiz. Teklik, $rM$ fonksiyonu için d'Alembert formülüdür.

*Adım 1: $tM_w$ fonksiyonu.* $k \ge 2$ ile $w \in C^k(\mathbb{R}^3)$ ve $N_w(x, t) = tM_w(x, t)$ olsun. @prop:pwv-epd gereğince $\mathbb{R}^3 \times \mathbb{R}$ üzerinde $C^k$ sınıfındandır. $M = M_w$ ve $n = 3$ için @eq:pwv-darboux ile şu elde edilir:
$$ \partial_t^2 N_w = 2M_t + tM_{tt} = t \Big( M_{tt} + \frac2t M_t \Big) = t \, \Delta_x M = \Delta_x N_w \qquad (t \ne 0) . $$
İki taraf da $t$'ye göre süreklidir, dolayısıyla denklem, iki tarafın da $0$ olduğu $t = 0$'da da geçerlidir. Demek ki $N_h$, $C^2$ sınıfındandır ve denklemi çözer.

*Adım 2: $\partial_t N_g$ fonksiyonu.* $g \in C^3$ olduğundan $N_g$, $C^3$ sınıfından, $\partial_t N_g$ ise $C^2$ sınıfındandır. $3$. mertebeye kadar türevlerin yerlerini değiştirebiliriz, dolayısıyla $\partial_t^2 (\partial_t N_g) = \partial_t \Delta N_g = \Delta (\partial_t N_g)$'dir. Demek ki $u = \partial_t N_g + N_h$, $C^2$ sınıfındandır ve denklemi çözer.

*Adım 3: başlangıç değerleri.* $w = g$ ve $w = h$ için $\partial_t N_w = M_w + t \, \partial_t M_w$'dir ve bu, $t = 0$'da $w(x)$'tir. Ayrıca $N_w(x, 0) = 0$'dır ve Adım 1 gereğince $\partial_t^2 N_w(x, 0) = 0$'dır. Demek ki şu geçerlidir:
$$ \begin{aligned} u(x, 0) &= \partial_t N_g(x, 0) + N_h(x, 0) = g(x) + 0 , \\ u_t(x, 0) &= \partial_t^2 N_g(x, 0) + \partial_t N_h(x, 0) = 0 + h(x) . \end{aligned} $$

*Adım 4: teklik.* $w$ iki çözümün farkı olsun ve $x$'i sabitleyin. @cor:pwv-string gereğince $v(r, t) = rM_w(x, r, t)$ fonksiyonu $\mathbb{R} \times [0, T]$ üzerinde $C^2$ sınıfındandır ve $v_{tt} = v_{rr}$'yi $0$ verileriyle çözer. @thm:pwv-dalembert teoreminin 2. maddesi gereğince $v = 0$'dır. Demek ki $w(x, t) = v_r(0, t) = 0$'dır.

*Adım 5: yüzey integrali.* $M_g(x, t) = \frac{1}{4\pi} \int_{S^2} g(x + tz) \, d\sigma(z)$'dir ve integral altında türev alabiliriz. Demek ki $\partial_t (tM_g)$, $g(x + tz) + t \nabla g(x + tz) \cdot z$'nin $S^2$ üzerindeki ortalamasıdır. $y = x + tz$ alın. O zaman $tz = y - x$ ve $dS(y) = t^2 \, d\sigma(z)$'dir.
:::

Yine $u$'nun büyümesi üzerinde hiçbir koşul gerekmedi. Nedeni Adım 4'tedir. Küçük $r$ için $v(r, t)$ değeri yalnızca $|s| \le r + t$ için $v(s, 0)$ verilerini kullanır, dolayısıyla $w(x, t)$ değeri yalnızca $\bar B(x, t)$ yuvarındaki verileri kullanır. $w$'nin çok uzaklarda yaptıklarının $x$'e ulaşacak zamanı yoktur. Hızı sonsuz olan ısı denklemi için Bölüm 5 böyle bir koşul gerektirdi.

$c$ hızı için @eq:pwv-scale şunu verir:
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_g(x, ct) \big) + t \, M_h(x, ct) . $$ {#eq:pwv-kirchhoff-speed}

Buradaki verilerin d'Alembert teoremindekinden bir fazla türevi olmalıdır, çünkü formül $\nabla g$'yi içerir. @sec:pwv-focus kısmı, $g$'nin üçüncü türevlerinin varsayımdan çıkarılamayacağını gösterir. @eq:pwv-kirchhoff-surface ile $u$'nun verilere nasıl bağlı olduğunu da görürüz:
$$ |u(x, t)| \le \sup |g| + t \sup |\nabla g| + t \sup |h| . $$ {#eq:pwv-kirchhoff-bound}

::: example ex:pwv-plane-wave (Düzlem dalgalar)
$e \in \mathbb{R}^3$ bir birim vektör ve $F \in C^3(\mathbb{R})$ olsun. $u = F(x \cdot e - t)$ fonksiyonu, $e$'ye dik düzlemler üzerinde sabittir ve $e$ yönünde ilerler. $u_{tt} = F''$ ve $\Delta u = |e|^2 F''$'dür, dolayısıyla $g(x) = F(x \cdot e)$ ve $h(x) = -F'(x \cdot e)$ için çözümdür. Teklik gereğince formül onu vermelidir. $F = \cos$ ve $x = 0$ için formül, $\cos(tz_1) - tz_1 \sin(tz_1) + t \sin(tz_1)$'in küre üzerindeki ortalamasının $\cos t$ olduğunu söyler. Son terim $z_1$'e göre tek fonksiyondur ve ortalaması $0$'dır. Ötekilerin ortalaması $\frac{d}{dt} \big( t \cdot \frac{\sin t}{t} \big) = \cos t$'dir.
:::

## Bir yuvardan çıkan ses

::: example ex:pwv-sound (Birim yuvardan çıkan bir ses)
$g = 0$ olsun; $B(0, 1)$ birim yuvarı üzerinde $h = 1$, başka yerlerde $h = 0$ olsun. Bu, $C^2$ sınıfından bir fonksiyon değildir, dolayısıyla önce formülün ne demek olduğunu söyleriz. $t > 0$ için $u(x, t) = tM_h(x, t)$ olsun. $0 \le h_k \le 1$ ve $|y| \ne 1$ için $h_k(y) \to h(y)$ olan $h_k \in C^2(\mathbb{R}^3)$ alın. $\partial B(x, t)$ birim kürenin kendisi değilse birim küreyle en çok bir çemberde kesişir ve bunun alanı $0$'dır. Baskın yakınsaklık gereğince $tM_{h_k}(x, t) \to tM_h(x, t)$ olur. Demek ki $u$, $x = 0$, $t = 1$ dışındaki her noktada, $h_k$ için çözümlerin limitidir.

Şimdi $u(x, t)$, $\partial B(x, t)$ küresinin birim yuvar içinde kalan parçasının $t$ katıdır. $d = |x| > 0$ olsun ve $\theta$, $x$'te $y - x$ ile $-x$ arasındaki açı olsun (@fig:pwv-kirchhoff). O zaman $|y|^2 = d^2 + t^2 - 2dt \cos\theta$'dır ve $|y| < 1$, $\cos \theta > \frac{d^2 + t^2 - 1}{2dt}$ demektir. Bir kürenin $\cos \theta > \kappa$ olan parçasının alandaki payı, $|\kappa| \le 1$ için, $\frac{1 - \kappa}{2}$'dir. Demek ki şu geçerlidir:
$$ u(x, t) = \frac t2 \Big( 1 - \frac{d^2 + t^2 - 1}{2dt} \Big) = \frac{1 - (d - t)^2}{4d} \qquad \text{eğer } |d - t| \le 1 \le d + t . $$ {#eq:pwv-sound}
$d > 1$ için öteki bütün anlarda değer $0$'dır. $d = 5$ uzaklığında ses $t = 4$'te başlar ve $t = 6$'da biter. $t = 5$'te en büyük değeri olan $u = \frac{1}{20} = 0.05$'i alır.
:::

::: figure fig:pwv-kirchhoff {fig=n9-pwv-kirchhoff width=0.8}
Birim yuvarın merkezinden $5$ uzaklığındaki $x$ noktasından geçen bir kesit. $\partial B(x, 5)$ küresinin yuvarın içindeki parçasının alandaki payı $\frac{1 - 0.98}{2} = 0.01$'dir. Demek ki $u(x, 5) = 5 \cdot 0.01 = 0.05$'tir.
:::

## Kuadratürle Kirchhoff formülü

Genel veriler için küre üzerindeki ortalamayı bir çarpım kuralıyla hesaplarız: $z_3$ yüksekliğinde Gauss noktaları ve üçüncü eksen etrafındaki açıda eşit adımlar.

::: algorithm alg:pwv-kirchhoff (Bilgisayarda Kirchhoff formülü)
Girdi: $g$, $\nabla g$, $h$, bir $x$ noktası, bir $t > 0$ anı ve bir $m$ sayısı. Çıktı: $c = 1$ için $u(x, t)$'nin bir yaklaşık değeri.

1. $[-1, 1]$ üzerindeki Gauss-Legendre kuralının $a_1, \dots, a_m$ düğümlerini ve $\sum_i w_i = 2$ olan $w_1, \dots, w_m$ ağırlıklarını alın.
2. $1 \le i \le m$ ve $0 \le j < 2m$ için $z = \big( \sqrt{1 - a_i^2} \cos \frac{j\pi}{m}, \, \sqrt{1 - a_i^2} \sin \frac{j\pi}{m}, \, a_i \big)$ ve $y = x + tz$ olsun.
3. $\frac{w_i}{4m} \big( g(y) + t \nabla g(y) \cdot z + t \, h(y) \big)$'nin bütün $i$ ve $j$'ler üzerinden toplamını döndürün.
:::

Programda ilk iki adımı Bölüm 3'ün `laplace.Mean` fonksiyonu yapar.

```go file=examples/N9/wave/wave.go region=kirchhoff
// Kirchhoff returns u(x, t) in R^3 for the data g and h, with the gradient
// of g, by a rule with m heights and 2m angles.
func Kirchhoff(g func(Point) float64, grad func(Point) Point,
    h func(Point) float64, x Point, t float64, m int) float64 {
    return laplace.Mean(func(y Point) float64 {
        d := grad(y)
        s := g(y) + t*h(y)
        for i := range y {
            s += d[i] * (y[i] - x[i])
        }
        return s
    }, x, t, m)
}
```

$x = (0.3, -0.2, 0.5)$ ve $t = 2$'de, $e = \frac13 (1, 2, 2)$ ile $\cos(x \cdot e - t)$ düzlem dalgası için, $m = 12$ ile kuralın hatası $10^{-9}$'dan küçüktür. @ex:pwv-sound içindeki ses için integrant sıçrar ve kural yavaştır. $x = (0, 0, 5)$ ve $t = 5$'te $m = 400$ ile kural $0.05$ yerine $0.0489$ verir.

::: check chk:pwv-kirchhoff
1. @eq:pwv-kirchhoff formülünü $g = 0$ ve $h(x) = |x|^2$ için kullanın. Denklemi ve verileri kontrol edin.
2. İspatın 3. adımında neden $t = 0$'da $\partial_t^2 N_g = 0$'dır?
3. @ex:pwv-sound içinde $t \ne 1$ için $u(0, t)$'yi bulun. $u$ nerede sürekli değildir?
:::
