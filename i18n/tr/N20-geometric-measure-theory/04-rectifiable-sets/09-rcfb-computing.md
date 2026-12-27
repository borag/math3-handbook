---
title: Beta sayılarını ve izdüşümleri hesaplama
source: content/N20-geometric-measure-theory/04-rectifiable-sets/09-rcfb-computing.md
source_hash: "df942f12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sonlu bir kümenin beta sayıları

Düzlemdeki sonlu bir nokta kümesi için @eq:rcfb-beta içindeki infimum, sonlu sayıda doğru üzerinden alınan bir minimumdur. Bir şerit noktaları ancak ve ancak onların dışbükey örtüsünü içeriyorsa içerir. Dışbükey bir çokgenin çevresindeki en ince şeridin sınırında çokgenin bir kenarı bulunur. Çünkü iki sınır doğrusunun her biri çokgene yalnızca bir köşede değiyorsa, iki yönden birinde küçük bir dönme şeridi daha ince yapar. En iyi $\Lambda$ doğrusu şeridin orta doğrusudur.

::: algorithm alg:rcfb-beta (Dyadik kareler üzerinde beta sayıları)
Girdi: sonlu bir $P \subset \mathbb{R}^2$ kümesi ve bir $k$ düzeyi. Çıktı: $k$ düzeyindeki, $P \cap 3Q \ne \emptyset$ olan bütün $Q$ dyadik kareleri için $\beta_P(Q)$ sayıları.
1. Her nokta için $k$ düzeyindeki karesini bulun. Noktayı bu karenin ve sekiz komşusunun listelerine ekleyin.
2. Her liste için dışbükey örtüyü hesaplayın.
3. Örtünün her kenarı için bir köşenin bu kenarın doğrusuna olan en büyük uzaklığını hesaplayın. Bu sayıların en küçüğü $w$ genişliğidir.
4. $\beta_P(Q) = \frac{w}{2 \ell(Q)}$ değerini döndürün. Listenin bütün noktaları bir doğru üzerindeyse $0$ döndürün.
:::

`Hull` fonksiyonu dışbükey örtünün köşelerini sıralarıyla bulur. Adım 1, 3 ve 4 aşağıdaki iki parçadır.

```go file=examples/N20/rectifiable/rectifiable.go region=hull
// Point is a point of the plane.
type Point struct{ X, Y float64 }

// cross is twice the signed area of the triangle a, b, c.
func cross(a, b, c Point) float64 {
    return (b.X-a.X)*(c.Y-a.Y) - (b.Y-a.Y)*(c.X-a.X)
}

// Width returns the least width of a strip that holds the corners h of a
// convex polygon. The best strip has one edge of h on its boundary.
func Width(h []Point) float64 {
    if len(h) < 3 {
        return 0
    }
    best := math.Inf(1)
    for i, a := range h {
        b, far := h[(i+1)%len(h)], 0.0
        for _, c := range h {
            far = max(far, math.Abs(cross(a, b, c)))
        }
        best = min(best, far/math.Hypot(b.X-a.X, b.Y-a.Y))
    }
    return best
}
```

```go file=examples/N20/rectifiable/rectifiable.go region=beta
// Beta returns the beta number of p for each half-open dyadic square of the
// side 2^-k whose triple meets p. The key is the lower left corner times 2^k.
func Beta(p []Point, k int) map[[2]int]float64 {
    scale := math.Ldexp(1, k)
    near := map[[2]int][]Point{}
    for _, v := range p {
        i, j := int(math.Floor(v.X*scale)), int(math.Floor(v.Y*scale))
        for a := -1; a <= 1; a++ {
            for b := -1; b <= 1; b++ {
                q := [2]int{i + a, j + b}
                near[q] = append(near[q], v)
            }
        }
    }
    beta := map[[2]int]float64{}
    for q, s := range near {
        beta[q] = Width(Hull(s)) / 2 * scale
    }
    return beta
}

// LevelSum returns the sum of beta^2 times the side over the squares of level k.
func LevelSum(p []Point, k int) float64 {
    sum := 0.0
    for _, b := range Beta(p, k) {
        sum += b * b
    }
    return math.Ldexp(sum, -k)
}
```

::: example ex:rcfb-level-sums (İki düzey toplamı)
Program, $k$ düzeyindeki kareler üzerinden $S_k = \sum_Q \beta_P(Q)^2 \ell(Q)$ toplamını hesaplar. Birinci kümede birim çember üzerinde eşit uzaklıklarla duran $2048$ nokta vardır. İkinci kümede $F$'nin $5$ düzeyindeki karelerinin $4096$ köşesi vardır.

| $k$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| çember | $6.0790$ | $2.6775$ | $0.4217$ | $0.0959$ | $0.0219$ | $0.0052$ | $0.0011$ |
| dört köşe | $2.2476$ | $2.3721$ | $2.7432$ | $2.3633$ | $2.7228$ | $2.3285$ | $2.6436$ |

Çember için satırdaki iki komşunun oranı $\frac14$'e yaklaşır; bu, @ex:rcfb-beta-circle içindeki çarpandır. Bütün $k \ge 0$ düzeyleri üzerinden toplam yaklaşık $9.30$'dur. Dört köşe için azalma yoktur ve her yeni düzey $2$'den fazlasını ekler.
:::

Sonlu bir küme için her durumda $\beta^2(P) < \infty$ olur, bu yüzden tablo $F$ hakkında hiçbir şey ispatlamaz. Noktalar $F$'yi yalnızca $4^{-5} = 2^{-10}$'dan büyük ölçeklerde temsil eder. Aynı şekilde, çember üzerindeki noktaların uzaklığı yaklaşık $0.003$'tür ve $2^{-k}$ değeri bu sayıya yakın olan düzeyler çember hakkında hiçbir şey söylemez.

## Kesin izdüşümler

$p, q \ge 0$, ikisi birden $0$ olmayan doğal sayılar olsun. $F_k$ aşaması, sol alt köşeleri $4^{-k}(a, b)$ olan $4^k$ kareden oluşur; burada $a$ ve $b$'nin $4$ tabanındaki basamakları $0$ ya da $3$'tür. $(x, y) \mapsto 4^k (px + qy)$ dönüşümü böyle bir kareyi, uçları doğal sayı olan $[pa + qb, \, pa + qb + p + q]$ aralığına gönderir. Böylece birleşimin uzunluğu bir doğal sayıdır ve program onu yuvarlama yapmadan bulur. $F_k$'nin $(p, q)$ yönündeki izdüşümünün uzunluğu, bu sayının $4^k \sqrt{p^2 + q^2}$ ile bölümüdür.

```go file=examples/N20/rectifiable/rectifiable.go region=shadow
// Shadow returns the length of the projection of the stage F_k in the direction
// (p, q), with p, q >= 0, times the whole number 4^k and times |(p, q)|.
func Shadow(k, p, q int) int {
    digits := []int{0} // the corners of the k-th stage of C, times 4^k
    for i := 0; i < k; i++ {
        var next []int
        for _, a := range digits {
            next = append(next, 4*a, 4*a+3)
        }
        digits = next
    }
    var left []int // the left ends of the projected squares
    for _, a := range digits {
        for _, b := range digits {
            left = append(left, p*a+q*b)
        }
    }
    sort.Ints(left)
    total, end := 0, 0
    for _, x := range left {
        total += x + p + q - max(x, end)
        end = x + p + q
    }
    return total
}
```

::: example ex:rcfb-projection-table (Dört yön)
Tablo, $F_k$'nin dört yöndeki izdüşümünün uzunluğunu verir.

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $(1, 0)$ | $0.5000$ | $0.2500$ | $0.1250$ | $0.0625$ | $0.0313$ | $0.0156$ |
| $(1, 1)$ | $1.0607$ | $0.7955$ | $0.5966$ | $0.4475$ | $0.3356$ | $0.2517$ |
| $(1, 3)$ | $1.1068$ | $0.9487$ | $0.8103$ | $0.6917$ | $0.5905$ | $0.5040$ |
| $(1, 2)$ | $1.3416$ | $1.3416$ | $1.3416$ | $1.3416$ | $1.3416$ | $1.3416$ |

Birinci satır $2^{-k}$, ikincisi $\sqrt2 \, (\frac34)^k$, sonuncusu ise her aşamada $\frac{3}{\sqrt5}$'tir. Bütün açılar üzerinden ortalama yavaşça azalır. $1$ ile $6$ arasındaki aşamalar için bu ortalama $1.050$, $0.928$, $0.844$, $0.779$, $0.726$ ve $0.683$'tür.
:::

@thm:rcfb-four-corner gereğince uzunluklar hemen her $\theta$ için $|p_\theta(F)| = 0$ değerine yakınsar ve böylece ortalama, baskın yakınsaklık (@thm:mct-dominated) ile $0$'a yakınsar. Teorem bir hız vermez ve tablo hızın küçük olduğunu düşündürür.

::: check chk:rcfb-computing
1. @alg:rcfb-beta neden her noktayı dokuz listeye koyar?
2. $F_k$'nin izdüşümünün uzunluğu neden $|p_\theta(F)|$ değerine yakınsar?
3. Program $(0, 0), (1, 1), (2, 2), (3, 3)$ dört noktası için $\beta = 0$ verir. Bu, adım 4'ün hangi satırıdır?
:::
