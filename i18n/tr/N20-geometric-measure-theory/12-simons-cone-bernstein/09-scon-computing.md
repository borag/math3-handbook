---
title: Hesaplama
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/09-scon-computing.md
source_hash: "d6e56436"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün programları `examples/N20/simonscone` içindedir. Çeyrek düzlemdeki en az maliyetli eğrileri ve ikinci varyasyonun bir halka üzerindeki birinci özdeğerini bulurlar.

## En kısa eğriler

@prop:scon-weight gereğince $(1, 1)$ noktasından bir eksene giden bir eğrinin maliyeti $\int_\gamma (uv)^k \, ds$ olur. En az maliyeti iki yolla hesaplarız. Birincisi bir ağdaki en kısa yoldur, ikincisi ise eğrinin denklemini izler.

::: algorithm alg:scon-geodesic (Bir noktadan eksenlere en az maliyet)
Girdi: bir $k \ge 1$ doğal sayısı, bir $N$ ızgara büyüklüğü ve bir $q$ erişimi.

1. Düğümler, $0 \le i, j \le N$ olmak üzere $(\frac{i}{N}, \frac{j}{N})$ noktalarıdır. İki düğümü, farkları $\frac1N (a, b)$ ise, $\lvert a \rvert, \lvert b \rvert \le q$ ise ve $a$ ile $b$ sayılarının ortak böleni yoksa birleştirin. Bir çiftin fiyatı, $(uv)^k$ fonksiyonunun doğru parçası boyunca integralidir.
2. $(1, 1)$ noktasından $0$ maliyetiyle başlayın. Her zaman bitirilmemiş düğümler arasından en az maliyetli olanı alın ve komşularını güncelleyin (Dijkstra algoritması).
3. Bir eksen üzerindeki ilk düğümde durun. Bu düğümün maliyeti, en az maliyet için bir üst sınırdır.
4. Sonucu iyileştirmek için $u' = \cos\theta$, $v' = \sin\theta$ ve @eq:scon-profile denklemlerini $(1, 0)$ noktasından $\theta = \frac{\pi}{2}$ ile başlayarak köşegen üzerindeki ilk $(b, b)$ noktasına kadar çözün. Bu eğrinin maliyetini $b^{2k+1}$ sayısına bölün. Eğri köşegenle buluşmazsa bu adım bir aday vermez.
:::

$k \le 3$ için bir doğru parçasının fiyatı, yuvarlama farkıyla, kesin olarak hesaplanır: $(uv)^k$ doğru parçası boyunca derecesi $2k \le 6$ olan bir polinomdur ve dört Gauss noktası $7$. dereceyi hatasız integraller.

```go file=examples/N20/simonscone/simonscone.go region=segment
// Point is a point (u, v) of the closed quarter plane.
type Point struct{ U, V float64 }

// Segment returns the integral of (uv)^k along the segment from p to q.
// It is exact up to rounding for k <= 3.
func Segment(p, q Point, k int) float64 {
    sum := 0.0
    for _, g := range gauss {
        u := p.U + g[0]*(q.U-p.U)
        v := p.V + g[0]*(q.V-p.V)
        sum += g[1] * math.Pow(u*v, float64(k))
    }
    return sum * math.Hypot(q.U-p.U, q.V-p.V)
}
```

```go file=examples/N20/simonscone/simonscone.go region=grid
// GridLeast returns the least cost of a path from (1, 1) to an axis on the
// grid with step 1/n in the unit square. A step of a path moves by at most
// reach cells in each direction. The second value is the end point.
func GridLeast(k, n, reach int) (float64, Point) {
    at := func(i, j int) Point {
        return Point{float64(i) / float64(n), float64(j) / float64(n)}
    }
    best := make([]float64, (n+1)*(n+1))
    for i := range best {
        best[i] = math.Inf(1)
    }
    q := &queue{{n, n, 0}}
    for q.Len() > 0 {
        x := heap.Pop(q).(item)
        if x.i == 0 || x.j == 0 {
            return x.cost, at(x.i, x.j)
        }
        if x.cost > best[x.i*(n+1)+x.j] {
            continue
        }
        for di := -reach; di <= reach; di++ {
            for dj := -reach; dj <= reach; dj++ {
                i, j := x.i+di, x.j+dj
                if gcd(di, dj) != 1 || i < 0 || j < 0 || i > n || j > n {
                    continue
                }
                c := x.cost + Segment(at(x.i, x.j), at(i, j), k)
                if c < best[i*(n+1)+j] {
                    best[i*(n+1)+j] = c
                    heap.Push(q, item{i, j, c})
                }
            }
        }
    }
    return math.Inf(1), Point{}
}
```

Izgara üzerindeki her yol gerçek bir eğridir. Bu yüzden sonuç, bir eğrinin sahip olduğu bir maliyettir ve infimumdan küçük olamaz. Köşegen her ızgara üzerinde bir yoldur. Bu yüzden sonuç, yuvarlama dışında, hiçbir zaman $\frac{\sqrt2}{2k+1}$ değerinden büyük değildir. $N = 40$ ve $q = 6$ için program $0.4628$ değerini $k = 1$ için, $0.2828$ ve $0.2020$ değerlerini ise $k = 2$ ve $k = 3$ için verir. Son iki durumda yol köşegendir. $k = 3$ için bu, @prop:scon-curves gereğince kesin cevaptır.

$k = 2$ için ızgara, başka bir eğrinin daha ucuz olduğunu göremeyecek kadar kabadır. Adım 4 bunu görür.

```go file=examples/N20/simonscone/simonscone.go region=shoot
// Shoot follows the curve of a minimal hypersurface from (1, 0) up to its
// first point on the diagonal, or up to the arc length limit. It scales the
// curve so that this point is (1, 1), and returns the cost and the end (a, 0).
func Shoot(k int, h, limit float64) (cost, a float64, ok bool) {
    kf := float64(k)
    f := func(y [4]float64) [4]float64 {
        sin, cos := math.Sincos(y[2])
        return [4]float64{cos, sin, kf * (cos/y[1] - sin/y[0]),
            math.Pow(y[0]*y[1], kf)}
    }
    // The first terms of the power series at the axis.
    e := h / 10
    y := [4]float64{1 + kf*e*e/(2*(kf+1)), e, math.Pi/2 - kf*e/(kf+1),
        math.Pow(e, kf+1) / (kf + 1)}
    for s := e; s < limit; {
        step := h * math.Max(math.Min(1, 20*y[1]), s)
        z := rk4(f, y, step)
        if z[0] <= z[1] {
            t := (y[0] - y[1]) / ((y[0] - y[1]) - (z[0] - z[1]))
            u := y[0] + t*(z[0]-y[0])
            c := y[3] + t*(z[3]-y[3])
            return c / math.Pow(u, 2*kf+1), 1 / u, true
        }
        y, s = z, s+step
    }
    return 0, 0, false
}
```

Eksende denklem $\frac{0}{0}$ biçimindedir. $\theta = \frac\pi2 - \beta v + \dots$ eşitliği $v = 0$ yakınında geçerliyse @eq:scon-profile denklemi $-\beta = k(\beta - 1)$ verir, dolayısıyla $\beta = \frac{k}{k+1}$ olur. Program, eksenden küçük bir uzaklıkta bu terimlerle başlar. $\lambda$ ile ölçekleme maliyeti $\lambda^{2k+1}$ ile çarpar, bu yüzden son satır köşegen üzerindeki noktayı $(1,1)$ noktasına taşır.

::: example ex:scon-geodesic-one ($k = 1$ için en az maliyetli eğri)
$(1, 0)$ noktasından çıkan eğri köşegenle $(b, b)$ noktasında buluşur, burada $b = 1.572$ olur. $b$ ile bölmeden sonra eğri $(0.636, 0)$ noktasından $(1, 1)$ noktasına gider ve maliyeti $0.46268$ olur. Köşegenin maliyeti $0.47140$, $(\frac12, 0)$ noktasına giden doğru parçasının maliyeti $0.46585$ olur. $k = 2$ için eğri $(0.314, 0)$ noktasında biter ve maliyeti $0.28281$ olur; köşegen için bu değer $0.28284$ olur. $k = 3$ için program $1000$ yay uzunluğuna kadar hiçbir kesişme bulmaz.
:::

Denklemi çözen eğri bir adaydır, bir ispat değildir: durağan bir eğri en ucuz eğri olmak zorunda değildir. $k = 1$ için değer, ızgaranın verdiği değerle en çok $0.0002$ farkla uyuşur ve ızgara değeri bir üst sınırdır.

## Birinci özdeğer

$S^k \times S^k$ üzerindeki koni $k \le 2$ için kararlı değildir. Bunu göstermek için koninin bir parçası ne kadar büyük olmalıdır? $1 < R$ olsun ve $M_R$, $\{ 1 < \lvert z \rvert < R \}$ halkası olsun; bu halka, $\lvert A \rvert^2 = \frac{c}{r^2}$ olan bir koninin halkasıdır. Şu oranın en küçük değerini alırız:

$$ \frac{Q(\varphi)}{\int_{M_R} \varphi^2 / r^2} $$

Burada $\varphi \ne 0$, $r = 1$ ve $r = R$ için $0$ olan bütün fonksiyonlar üzerinde değişir. Bu değere $\lambda_1(R)$ deriz. $r^{-2}$ ağırlığı onu ölçekleme altında değişmez kılar. @eq:scon-radial gereğince, uzunluğu $\log R$ olan bir aralıkta, iki uçta da $0$ değerini alan $\psi$ fonksiyonları için $\int \psi'^2$ integralinin $\int \psi^2$ integraline oranının en küçük değerine ihtiyacımız vardır. Bu oran $\bigl( \frac{\pi}{\log R} \bigr)^2$ olur ve $\psi$ bir sinüstür. $\sigma$ değişkenine de bağlı olan fonksiyonlar için oran, her ışın üzerindeki eşitsizlik gereğince, daha küçük değildir. Dolayısıyla şu elde edilir:

$$ \lambda_1(R) = \frac{(n-3)^2}{4} - c + \Bigl( \frac{\pi}{\log R} \Bigr)^2 . $$ {#eq:scon-eigenvalue}

Program bu formülü kullanmaz. $r$ yerine $s = \log r$ koyar, aralığı eşit hücrelere böler ve üç köşegenli matrisin negatif pivotlarını sayar. $4000$ hücre için sonuçlar ile @eq:scon-eigenvalue arasındaki fark $10^{-4}$ sayısından küçüktür. $c = n - 2$ için sonuçlar şunlardır:

| $n$ | $R = 10$ | $R = 100$ | $R = 1000$ | $R \to \infty$ için limit |
|---|---|---|---|---|
| $4$ | $0.1115$ | $-1.2846$ | $-1.5432$ | $-1.75$ |
| $6$ | $0.1115$ | $-1.2846$ | $-1.5432$ | $-1.75$ |
| $7$ | $0.8615$ | $-0.5346$ | $-0.7932$ | $-1$ |
| $8$ | $2.1115$ | $0.7154$ | $0.4568$ | $0.25$ |

```go file=examples/N20/simonscone/simonscone.go region=eigenvalue
// RingEigenvalue returns the least quotient of the second variation and the
// integral of phi^2/r^2 over functions on the ring 1 < r < R of a cone in R^n
// with |A|^2 = c/r^2 that are 0 for r = 1 and r = R. It uses cells equal
// steps in log r.
func RingEigenvalue(n int, c, R float64, cells int) float64 {
    h := math.Log(R) / float64(cells)
    weight := func(s float64) float64 { return math.Exp(float64(n-3) * s) }
    // below reports whether some eigenvalue is less than x: then a pivot of
    // the elimination for the tridiagonal matrix is negative.
    below := func(x float64) bool {
        pivot, left := math.Inf(1), 0.0
        for i := 1; i < cells; i++ {
            s := float64(i) * h
            right := weight(s+h/2) / h
            if i == 1 {
                left = weight(s-h/2) / h
            }
            pivot = left + right - (c+x)*h*weight(s) - left*left/pivot
            if pivot < 0 {
                return true
            }
            left = right
        }
        return false
    }
    lo, hi := -c-1, 1e6
    for range 100 {
        if mid := (lo + hi) / 2; below(mid) {
            hi = mid
        } else {
            lo = mid
        }
    }
    return (lo + hi) / 2
}
```

$n = 4$ ve $n = 6$ için özdeğer $R = e^{\pi / \sqrt{1.75}} = 10.75$ değerinde negatif olmaya başlar. Koninin tamamı kararlı olmadığı hâlde, koninin daha küçük bir halkası kararlıdır. Bu yüzden en büyük yarıçap ile en küçük yarıçap arasında yalnızca $10$ oranını kapsayan bir ızgara üzerindeki hesaplama, kararsızlığı küçük bir değişiklikle bulamaz. $n = 8$ için özdeğer her $R$ için pozitiftir.

::: check chk:scon-computing
1. Izgaranın sonucu neden hiçbir zaman gerçek infimumdan küçük değildir?
2. Program ızgara üzerinde $0.2828$ değerini $k = 2$ için verir. Bu, köşegenin en ucuz eğri olduğunu gösterir mi?
3. Hangi $R$ değerleri için koninin halkası $n = 7$, $c = 5$ durumunda kararsızdır?
:::
