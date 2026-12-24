---
title: Toplam diferansiyel denklemler
source: content/G4-manifolds/11-frobenius/05-frb-pde.md
source_hash: "426edba1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$u_x = yu$, $u_y = xu$ ve $u(0, 0) = 1$ koşullarını sağlayan bir $u(x, y)$ fonksiyonu arayın. $x$ ekseni boyunca $u_x = 0 \cdot u$ olur, bu yüzden $u(x, 0) = 1$ bulunur. $(x, 0)$ noktasından geçen ve $y$ eksenine paralel olan doğru boyunca $u_y = xu$ eşitliği $u(x, y) = e^{xy}$ sonucunu verir. Bu fonksiyon $u_x = y e^{xy} = yu$ eşitliğini de sağlar, yani iki denklemi birden çözer. Kontak düzlemler için aynı yöntem @sec:frb-plane-fields kısmında işe yaramadı: iki sıra farklı değerler verdi. Bu kısım farkın nedenini açıklıyor.

## Uyumluluk koşulu

$f$ ve $g$, $W \subseteq \mathbb{R}^3$ açık kümesi üzerinde pürüzsüz olsun. Bir toplam diferansiyel denklem şu sistemdir:
$$ \frac{\partial u}{\partial x} = f(x, y, u) , \qquad \frac{\partial u}{\partial y} = g(x, y, u) . $$ {#eq:frb-total}
$(x_0, y_0, u_0) \in W$ noktasından geçen bir çözüm, $(x_0, y_0)$ yakınında tanımlı, $u(x_0, y_0) = u_0$ koşulunu sağlayan ve @eq:frb-total denklemini sağlayan pürüzsüz bir $u$ fonksiyonudur. Grafiği, teğet düzlemleri şu formun düzlemleri olan bir yüzeydir:
$$ \theta = du - f \, dx - g \, dy . $$
Tersine, $\ker\theta$ için bir integral yüzeyi, her noktasının yakınında bir grafiktir, çünkü $\partial/\partial u$ vektörü $\ker\theta$ içinde yer almaz. Yani çözümler integral yüzeyleridir. $u$, @eq:frb-total denklemini çözerse zincir kuralı $u_{xy} = f_y + f_u u_y$ ve $u_{yx} = g_x + g_u u_x$ eşitliklerini verir. Bunlar eşit olmalıdır, dolayısıyla şu eşitlik sağlanır:
$$ f_y + f_u \, g = g_x + g_u \, f . $$ {#eq:frb-compatibility}

::: proposition prop:frb-total-equation (Toplam denklemler) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
Ancak ve ancak @eq:frb-compatibility eşitliği $W$ üzerinde sağlanıyorsa @eq:frb-total sisteminin $W$ içindeki her noktadan geçen bir çözümü vardır. Bir noktadan geçen çözüm, o noktanın yakınında tektir.
:::

::: proof
$(x_0, y_0, u_0)$ noktasından geçen bir çözüm varsa yukarıdaki hesap o noktada @eq:frb-compatibility eşitliğini verir. Tersini göstermek için $df = f_x dx + f_y dy + f_u du$ ve $g$ için aynısını kullanarak hesaplayalım:
$$ d\theta = -df \wedge dx - dg \wedge dy , \qquad \theta \wedge d\theta = \big( f_y + f_u g - g_x - g_u f \big) \, dx \wedge dy \wedge du . $$
Yani @eq:frb-compatibility eşitliği $\theta \wedge d\theta = 0$ demektir ve @prop:frb-form-criterion gereğince $\ker\theta$ involütiftir. @thm:frb-frobenius gereğince her noktadan geçen bir integral yüzeyi vardır ve bu yüzey bir çözümün grafiğidir.

Teklik: $(x_0, y_0)$ noktasından $(x, y_0)$ noktasına giden doğru parçası üzerinde bir çözüm $u' = f(t, y_0, u)$ adi denklemini, $(x, y_0)$ noktasından $(x, y)$ noktasına giden doğru parçası üzerinde ise $u' = g(x, t, u)$ denklemini sağlar. İkisinin de verilen başlangıç değerleriyle tek bir çözümü vardır, bu yüzden $u(x, y)$ belirlidir.
:::

Teklik ispatı aynı zamanda bir yöntemdir: önce $x$ boyunca, sonra $y$ boyunca çözün. @eq:frb-compatibility eşitliği sağlanmadığında sonuç sıraya bağlıdır. `examples/G4/frobenius` paketi, Bölüm 5'teki Runge-Kutta akışlarıyla düzlem alanını iki sırada da izler.

```go file=examples/G4/frobenius/frobenius.go region=surface
// Slope is the right side f(x, y, u) or g(x, y, u) of the total equation u_x = f, u_y = g.
type Slope func(x, y, u float64) float64

// lift returns the field (1, 0, f) or (0, 1, g) on R^3 whose integral curves run along x or along y and stay
// tangent to the plane field du = f dx + g dy.
func lift(h Slope, alongX bool) flow.Field {
    return func(p []float64) []float64 {
        v := h(p[0], p[1], p[2])
        if alongX {
            return []float64{1, 0, v}
        }
        return []float64{0, 1, v}
    }
}

// SolveXY returns u(a, b) from u(0, 0) = u0 by following the plane field first along the x-axis to (a, 0) and then
// along the line x = a to (a, b), with n Runge-Kutta steps on each leg.
func SolveXY(f, g Slope, u0, a, b float64, n int) float64 {
    p := flow.Flow(lift(f, true), []float64{0, 0, u0}, a, n)
    return flow.Flow(lift(g, false), p, b, n)[2]
}

// SolveYX returns u(a, b) by following the plane field first along the y-axis and then along the line y = b.
func SolveYX(f, g Slope, u0, a, b float64, n int) float64 {
    p := flow.Flow(lift(g, false), []float64{0, 0, u0}, b, n)
    return flow.Flow(lift(f, true), p, a, n)[2]
}
```

$u_x = yu$, $u_y = xu$ için iki sıra da, her parçada $200$ adımla, $10^{-10}$ doğrulukla $u(1, 0.5) = e^{0.5} \approx 1.6487$ değerini verir. Kontak düzlemler için, yani $z_x = y$ ve $z_y = 0$ için koşul $1 = 0$ olur. Önce $x$ boyunca giderseniz program $z(a, b) = 0$ verir, önce $y$ boyunca giderseniz $z(a, b) = ab$ verir. @fig:frb-total-equation ilk örneğin çözüm yüzeyini gösteriyor.

::: figure fig:frb-total-equation {fig=g4-frb-total-equation width=1.0}
$u_x = yu$, $u_y = xu$ denkleminin $(0, 0, 1)$ noktasından geçen $u = e^{xy}$ çözümü. (a) $\lvert x \rvert, \lvert y \rvert \le 1$ üzerindeki yüzey ve birkaç noktada yüzeye teğet olan $du = yu \, dx + xu \, dy$ düzlemlerinin küçük kareleri. (b) Yöntemin $(0, 0, 1)$ noktasından $(1, 0.5)$ noktasının üstündeki noktaya giden iki yolu: önce $x$ sonra $y$ boyunca ve önce $y$ sonra $x$ boyunca. İkisi de $e^{0.5}$ yüksekliğinde biter.
:::

## Tam formlar

$f$ ve $g$, $u$'ya bağlı değilse sistem, düzlemdeki $\omega = f \, dx + g \, dy$ $1$-formu için $du = \omega$ der. @eq:frb-compatibility koşulu $f_y = g_x$ olur, yani $d\omega = 0$. Böylece @prop:frb-total-equation, kapalı bir $1$-formun her noktanın yakınında tam olduğunu söyler. Yıldız biçimli bir açık kümede Poincaré lemması (@thm:drc-poincare-lemma) daha fazlasını verir: bütün küme üzerinde bir çözüm, yani ışın integrali @eq:drc-ray-primitive. $\mathbb{R}^2 \setminus \{0\}$ üzerinde açı formu kapalıdır ve yerel ilkelleri vardır, ama global bir ilkeli yoktur. Frobenius teoremi yereldir ve yerelden globale geçiş Bölüm 10'un konusudur.

::: check chk:frb-pde
1. $u_x = u$, $u_y = x$ sistemi uyumlu mudur?
2. $u_x = 2x$, $u_y = 2y$ sistemini $u(0, 0) = 0$ ile ışın integraliyle çözün.
3. $u_x = u$, $u_y = 0$ sistemini $u(0, 0) = 2$ ile ispattaki yöntemle çözün.
:::
