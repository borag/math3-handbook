---
title: Hesaplama
source: content/N20-geometric-measure-theory/03-area-coarea/09-arco-computing.md
source_hash: "e96bf128"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alan formülü, parametrize bir yüzeyin alanını düz bir bölge üzerinde bir integrale dönüştürür. Koalan formülü ise bir seviye kümesinin alanını hiçbir parametrizasyon olmadan verir.

## Bir parametrizasyondan alanlar

Aşağıdaki program $\sqrt{|a|^2 |b|^2 - (a \cdot b)^2}$ değerlerini bir ızgaranın hücreleri üzerinde toplar. $a$ ve $b$ vektörleri, $f$'nin hücrenin karşılıklı kenarlarının orta noktalarındaki değerlerinin farklarıdır. Böylece her terim, yüzeye neredeyse teğet olan bir paralelkenarın alanıdır.

```go file=examples/N20/areaformula/areaformula.go region=area
// Area integrates the Jacobian of f over the rectangle [a, b] x [c, d] by the
// midpoint rule with n x n cells. Difference quotients replace the derivative.
func Area(f func(s, t float64) [3]float64, a, b, c, d float64, n int) float64 {
    h, k := (b-a)/float64(n), (d-c)/float64(n)
    sum := 0.0
    for i := range n {
        for j := range n {
            s, t := a+(float64(i)+0.5)*h, c+(float64(j)+0.5)*k
            u := sub(f(s+h/2, t), f(s-h/2, t))
            v := sub(f(s, t+k/2), f(s, t-k/2))
            sum += Jacobian2(u, v)
        }
    }
    return sum
}
```

@ex:arco-torus içindeki simit için $R = 2$ ve $a = 1$ alındığında program $100 \times 100$ hücreyle $78.93$ döndürür; kesin değer $8 \pi^2 = 78.96$'dır. Sonuç, *katlılıkla sayılan* alandır. Parametreler $[0, 4\pi] \times [0, 2\pi]$ dikdörtgenini tararsa program alanın yaklaşık iki katını döndürür.

## Seviye kümelerinin alanları

$u \colon \mathbb{R}^n \to \mathbb{R}$ Lipschitz olsun ve $\varphi_\delta(\tau) = \frac1\delta \max \big( 0, 1 - \frac{|\tau|}{\delta} \big)$ olsun; bu, integrali $1$ olan bir şapka fonksiyonudur. $g(x) = \varphi_\delta(u(x) - t)$ ile @eq:arco-coarea-change formülü şudur:
$$ \int_{\mathbb{R}^n} \varphi_\delta(u(x) - t) \, |Du(x)| \, dx = \int_{-\infty}^\infty \varphi_\delta(\tau - t) \, \mathcal{H}^{n-1}(\{u = \tau\}) \, d\tau . $$ {#eq:arco-strip}
Sağ taraf, $t - \delta$ ile $t + \delta$ arasındaki seviye kümelerinin alanlarının bir ortalamasıdır. Sol taraf uzay üzerinde bir integraldir ve bir ızgara üzerindeki bir toplam ona yaklaşır.

::: algorithm alg:arco-level-area (Bir ızgaradan bir seviye kümesinin alanı)
Girdi: $u$'nun, ayrıtı $h$ olan bir ızgaranın küplerinin köşelerindeki değerleri, bir $t$ seviyesi ve bir $\delta > 0$ sayısı. Çıktı: ızgaranın bölgesinde $\mathcal{H}^{n-1}(\{u = t\})$ için bir kestirim.

1. Her küp için $\bar u$, küpün köşelerindeki $2^n$ değerin ortalaması olsun.
2. $|\bar u - t| < \delta$ ise $D_i$, $u$'nun $i$ yönündeki $2^{n-1}$ ayrıt boyunca farklarının ortalamasının $h$'ye bölümü olsun.
3. Bu küpler üzerinde $\varphi_\delta(\bar u - t) \, \big( D_1^2 + \dots + D_n^2 \big)^{1/2} \, h^n$ değerlerinin toplamını döndürün.
:::

```go file=examples/N20/areaformula/areaformula.go region=level
// LevelArea estimates the area of the level set {u = t} in the cube [-r, r]^n
// from the values of u on a grid with N cells on each edge. The weight of a
// cell is a hat function of the width delta.
func LevelArea(u func(x []float64) float64, n int, r, t, delta float64, N int) float64 {
    h := 2 * r / float64(N)
    x, cell := make([]float64, n), make([]int, n)
    val := make([]float64, 1<<n)
    sum := 0.0
    for {
        mean := 0.0
        for c := range val {
            for i := range x {
                x[i] = -r + h*float64(cell[i]+c>>i&1)
            }
            val[c] = u(x)
            mean += val[c] / float64(len(val))
        }
        if w := 1 - math.Abs(mean-t)/delta; w > 0 {
            grad := 0.0
            for i := range n {
                g := 0.0
                for c := range val {
                    g += val[c] * float64(2*(c>>i&1)-1)
                }
                grad += g * g
            }
            sum += w * math.Sqrt(grad) / (h * float64(len(val)/2))
        }
        i := 0
        for ; i < n; i++ {
            if cell[i]++; cell[i] < N {
                break
            }
            cell[i] = 0
        }
        if i == n {
            return sum * math.Pow(h, float64(n)) / delta
        }
    }
}
```

$u(x) = |x|$, $t = 1$ ve $\delta = 2h$ için kesin değerler düzlemde $2\pi = 6.283$, uzayda $4\pi = 12.566$'dır. Program $[-\frac32, \frac32]^n$ küpü üzerinde şu değerleri verir (yuvarlanmış):

| $h$ | $n = 2$ | $n = 3$ |
| --- | --- | --- |
| $\frac1{10}$ | 6.277 | 12.593 |
| $\frac1{20}$ | 6.295 | 12.581 |
| $\frac1{40}$ | 6.281 | 12.563 |

::: pitfall pit:arco-thin-strip (Fazla ince bir şerit)
$|u - t| < \delta$ şeridinin genişliği yaklaşık $\frac{2\delta}{|Du|}$ kadardır. Bu genişlik $h$'den küçükse şeridin bazı parçaları hiçbir küp merkezi içermez ve toplam düzensiz olur. $[-4, 4]^2$ üzerinde $u = (x^2 - 1)^2 + y^2$ ve $t = 9$ için seviye eğrisinin uzunluğu $17.67$'dir. $h = \frac1{25}$ ve $\delta = \frac1{20}$ ile program $11.48$ döndürür. Eğri üzerinde $|Du|$, $24$'e kadar çıkar. $\delta$'yı en az, seviye kümesinin yakınındaki $2h \max |Du|$ kadar alın ve bu $\delta$ fazla büyükse $h$'yi küçültün.
:::

Yöntem, seviye kümesinin parçalarının bir listesini gerektirmez. Parçaların birleştiği bir seviyede de çalışır, ama o zaman hata daha büyüktür. $|Du|$ integrallenebilir ise hemen her $t$ için @eq:arco-strip eşitliğinin sağ tarafı, $\delta \to 0$ iken $\mathcal{H}^{n-1}(\{u = t\})$ değerine yakınsar. Bu, Lebesgue türev teoremidir (@thm:ldiff-lebesgue-differentiation).

## Ortalama gölgeler

Dışbükey bir çokyüzlünün gölgesi, köşelerinin izdüşümlerinin dışbükey örtüsüdür. @ex:arco-archimedes gereğince $z$ yüksekliği ve $\theta$ açısı cinsinden düzgün bir ızgara, küre üzerine eşit biçimde yayılmış yönler verir. $50$ yükseklik ve $100$ açıyla bu bölümün programı, birim küpün ortalama gölgesi için $1.501$ döndürür. @ex:arco-cube gereğince kesin değer $\frac32$'dir.

::: check chk:arco-computing
1. İlk program neden $f$'nin kesin türevine ihtiyaç duymaz?
2. Düzlemde $u(x) = |x|$ ve $\delta < t$ için @eq:arco-strip eşitliğinin sağ tarafının kesin değeri nedir?
3. Hiçbir $\bar u$ değerinin $t$'ye uzaklığı $\delta$'dan küçük değilse @alg:arco-level-area ne döndürür?
:::
