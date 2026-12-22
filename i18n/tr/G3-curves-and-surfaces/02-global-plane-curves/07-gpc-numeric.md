---
title: Bilgisayarla düzlem eğrileri
source: content/G3-curves-and-surfaces/02-global-plane-curves/07-gpc-numeric.md
source_hash: "29ac3dda"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar kapalı bir eğriyi kapalı bir çokgen olarak saklar: bir örneğin $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$ noktaları ve $\mathbf{p}_n = \mathbf{p}_0$. Bu kısımda böyle bir çokgenin açı fonksiyonunu, işaretli eğriliğini, dönme indeksini, alanını ve izoperimetrik oranını hesaplıyoruz. Bir çokgen için bu bölümün teoremleri sonlu toplamlar hakkında tam ifadelere dönüşür ve programların testleri bunları bölümün örnekleri üzerinde kontrol eder.

## Dönme açıları

$\mathbf{p}_i$ köşesinde çokgen $\mathbf{a} = \mathbf{p}_i - \mathbf{p}_{i-1}$ kenarı boyunca gelir ve $\mathbf{b} = \mathbf{p}_{i+1} - \mathbf{p}_i$ kenarı boyunca çıkar. Çokgenin oradaki [dönme açısı]{.idx}, $\mathbf{a}$'dan $\mathbf{b}$'ye işaretli $\varepsilon_i \in (-\pi, \pi]$ açısıdır, yani @sec:gpc-turning-tangents kısmındaki dış açıdır. $\mathbf{a} \cdot \mathbf{b} = \lVert\mathbf{a}\rVert\lVert\mathbf{b}\rVert\cos\varepsilon_i$ ve $\det(\mathbf{a}, \mathbf{b}) = \lVert\mathbf{a}\rVert\lVert\mathbf{b}\rVert\sin\varepsilon_i$ sayıları açıyı belirler ve iki argümanlı arktanjant $\operatorname{atan2}(\det, \cdot)$ onu verir.

::: algorithm alg:gpc-angle (Kapalı bir çokgenin açı fonksiyonu ve işaretli eğriliği)
Girdi: kapalı bir çokgenin $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$ köşeleri; komşu iki köşe birbirine eşit değildir.

1. Her $i$ için, indisleri modulo $n$ alarak, $\varepsilon_i = \operatorname{atan2}(\det(\mathbf{a}, \mathbf{b}), \mathbf{a} \cdot \mathbf{b})$ dönme açısını hesaplayın; burada $\mathbf{a} = \mathbf{p}_i - \mathbf{p}_{i-1}$ ve $\mathbf{b} = \mathbf{p}_{i+1} - \mathbf{p}_i$.
2. $\theta_0$, ilk kenarın $(-\pi, \pi]$ içindeki açısı olsun ve $i = 1, \dots, n - 1$ için $\theta_i = \theta_{i-1} + \varepsilon_i$ alın. O zaman $\theta_i$, $\mathbf{p}_i$'den $\mathbf{p}_{i+1}$'e giden kenarın bir açısıdır.
3. $\mathbf{p}_i$ noktasındaki işaretli eğriliği $k_i = \varepsilon_i / \big( \tfrac12(\lVert \mathbf{a} \rVert + \lVert \mathbf{b} \rVert) \big)$ ile tahmin edin; bu, birim uzunluk başına dönmedir.
4. $\theta_0, \dots, \theta_{n-1}$ ve $k_0, \dots, k_{n-1}$ değerlerini döndürün.
:::

::: lean alg:gpc-angle
:::

```go file=examples/G3/planecurve/planecurve.go region=angle
// Turns returns the turning angles of the closed polygon p[0], ..., p[n-1]: turn[i] is the signed angle in
// (-pi, pi] from the edge that ends at p[i] to the edge that starts at p[i].
func Turns(p []Pt) []float64 {
    n := len(p)
    turn := make([]float64, n)
    for i := range p {
        a := p[i].Sub(p[(i+n-1)%n])
        b := p[(i+1)%n].Sub(p[i])
        turn[i] = math.Atan2(a.X*b.Y-a.Y*b.X, a.X*b.X+a.Y*b.Y)
    }
    return turn
}

// Angles returns a continuous angle function along the edges: theta[i] is an angle of the edge from p[i] to
// p[i+1], with theta[0] in (-pi, pi] and theta[i] = theta[i-1] + turn[i].
func Angles(p []Pt) []float64 {
    n := len(p)
    turn := Turns(p)
    theta := make([]float64, n)
    e := p[1%n].Sub(p[0])
    theta[0] = math.Atan2(e.Y, e.X)
    for i := 1; i < n; i++ {
        theta[i] = theta[i-1] + turn[i]
    }
    return theta
}

// Curvature returns the signed curvature at each vertex: the turning angle divided by the mean length of the
// two edges at the vertex.
func Curvature(p []Pt) []float64 {
    n := len(p)
    turn := Turns(p)
    k := make([]float64, n)
    for i := range p {
        a := p[i].Sub(p[(i+n-1)%n]).Norm()
        b := p[(i+1)%n].Sub(p[i]).Norm()
        k[i] = turn[i] / ((a + b) / 2)
    }
    return k
}
```

Adım 2, @thm:gpc-lifting içindeki yükseltmenin ayrık biçimidir. Örnekleme sıksa $(-\pi, \pi)$ içindeki bir dönme açısı doğal seçimdir, çünkü o zaman gerçek teğet iki köşe arasında az döner. Adım 3, @prop:gpc-angle-derivative sonucunun bir fark bölümüyle uygulanmasıdır. $(2\cos t, \sin t)$ elipsi için $n = 2000$ nokta ile $t = 0$ noktasında $k = 1.999988$ ve $t = \pi/2$ noktasında $k = 0.250000$ bulunur; @eq:gpc-ellipse-curvature içindeki kesin değerler $2$ ve $\frac14$'tür. $k_0, \dots, k_{n-1}$ değerlerinin döngüsel sıradaki yerel ekstremumları $0$, $n/4$, $n/2$ ve $3n/4$ indislerindedir; bunlar @ex:gpc-ellipse-vertices örneğindeki dört tepe noktasıdır.

## Bir çokgenin dönme indeksi

::: algorithm alg:gpc-rotation-index (Kapalı bir çokgenin dönme indeksi)
Girdi: kapalı bir çokgenin köşeleri. $\varepsilon_i$ dönme açılarını @alg:gpc-angle algoritmasındaki gibi hesaplayın ve $\frac{1}{2\pi}\sum_{i=0}^{n-1} \varepsilon_i$ değerini ve ona en yakın tam sayıyı döndürün.
:::

::: lean alg:gpc-rotation-index
:::

```go file=examples/G3/planecurve/planecurve.go region=rotation
// RotationIndex returns the sum of the turning angles divided by 2 pi, and the nearest integer. For a closed
// polygon the sum is an integer multiple of 2 pi, so the two agree up to rounding.
func RotationIndex(p []Pt) (float64, int) {
    sum := 0.0
    for _, a := range Turns(p) {
        sum += a
    }
    r := sum / (2 * math.Pi)
    return r, int(math.Round(r))
}
```

Kapalı bir çokgen için toplam, $2\pi$'nin tam katıdır. $\theta_0 + \varepsilon_1 + \dots + \varepsilon_{n-1}$ açısı son kenara aittir ve $\varepsilon_0$ eklemek onu yeniden ilk kenara çevirir. Yani $\theta_0 + \sum \varepsilon_i$, tıpkı $\theta_0$ gibi, ilk kenarın bir açısıdır. Bu, @thm:gpc-rotation-integer teoreminin ayrık biçimidir ve limite gerek duymaz. Basit bir çokgen için toplam, @thm:gpc-hopf-piecewise gereğince $\pm 2\pi$'dir. Program yalnızca kayan noktalı sayıların yuvarlama hatalarını gidermek için yuvarlar.

Testler eğrilerden $1000$ ya da $2000$ nokta örnekler. Bir kez, geriye doğru ve iki kez dolaşılan bir çember sırasıyla $1$, $-1$ ve $2$ verir. Sekiz şekli $0$, $r = \frac12 + \cos t$ limaçonu ise @ex:gpc-index-examples örneğindeki gibi $2$ verir. $e^{it} + a\,e^{3it}$ eğrisi $a = 0.2$ ve $a = 0.3$ için $1$, $a = 0.5$ için $3$ verir; burada $a\,e^{3it}$ terimi daha hızlı olandır (@exr:gpc-epicycle-proof). $a = 0.2$ için hesaplanan toplam, on iki basamağa kadar $2\pi$'nin $1.000000000000$ katıdır.

## Alan, uzunluk ve izoperimetrik oran

Bir çokgenin alanı, N2'deki ayakkabı bağı formülüdür (@prop:shoelace); bu formül, bir çokgen için @eq:gpc-area eşitliğidir. Çokgen saat yönünün tersine dolaşılıyorsa alan pozitiftir.

::: algorithm alg:gpc-isoperimetric (Kapalı bir çokgenin izoperimetrik oranı)
Girdi: kapalı basit bir çokgenin köşeleri.

1. İşaretli alanı hesaplayın: $A = \frac12 \sum_{i=0}^{n-1} (x_i y_{i+1} - x_{i+1} y_i)$.
2. Uzunluğu hesaplayın: $L = \sum_{i=0}^{n-1} \lVert \mathbf{p}_{i+1} - \mathbf{p}_i \rVert$.
3. $Q = 4\pi\lvert A \rvert/L^2$ değerini döndürün.
:::

::: lean alg:gpc-isoperimetric
:::

```go file=examples/G3/planecurve/planecurve.go region=iso
// Area returns the signed area of the closed polygon by the shoelace formula; it is positive when the polygon
// runs counterclockwise.
func Area(p []Pt) float64 {
    n := len(p)
    s := 0.0
    for i := range p {
        q := p[(i+1)%n]
        s += p[i].X*q.Y - q.X*p[i].Y
    }
    return s / 2
}

// Length returns the length of the closed polygon.
func Length(p []Pt) float64 {
    n := len(p)
    s := 0.0
    for i := range p {
        s += p[(i+1)%n].Sub(p[i]).Norm()
    }
    return s
}

// IsoRatio returns 4 pi |A| / L^2, which is at most 1 for a simple closed polygon.
func IsoRatio(p []Pt) float64 {
    l := Length(p)
    return 4 * math.Pi * math.Abs(Area(p)) / (l * l)
}
```

Testler @prop:gpc-polygons sonucunu doğrular: düzgün $n$-genler $n = 3$, $4$, $6$ ve $12$ için $Q = 0.604600$, $0.785398$, $0.906900$ ve $0.977049$ verir; bunlar on iki basamağa kadar @eq:gpc-polygon-ratio ile aynıdır ve $Q$, $n = 3$'ten $n = 12$'ye artar. Yarı eksenleri $2$ ve $1$ olan elips, $2000$ nokta ile örneklendiğinde alanı $6.28317497$ olur (kesin değer $2\pi = 6.28318531$) ve oranı $Q = 0.841164$ olur. Çokgen elipsin içinde kaldığı için alan biraz küçük çıkar.

Son test rastgele çokgenler üretir. $n$ kenar için $[0, 2\pi)$ içinden $n$ rastgele açı seçer, onları sıralar ve her yönde orijinden $0.5$ ile $1.5$ arasında rastgele bir uzaklığa bir köşe koyar. Komşu açılar arasındaki hiçbir boşluk $\pi$'yi aşmıyorsa çokgen orijine göre yıldız biçimlidir, dolayısıyla basittir. Test diğer çekilişleri atlar. $1000$ çekilişin en iyi oranları $n = 5$ için $0.8543$, $n = 8$ için $0.8901$ ve $n = 20$ için $0.6247$'dir. Düzgün çokgenlerde bu değerler $0.8648$, $0.9481$ ve $0.9918$'dir. Kenar sayısı arttıkça rastgele bir çokgen daha pürüzlü olur ve oranı çemberin oranının daha da altına düşer.

::: check chk:gpc-numeric
1. Köşeleri $(0, 0)$, $(1, 0)$, $(1, 1)$, $(0, 1)$ olan karenin dönme açılarını ve @alg:gpc-rotation-index çıktısını elle hesaplayın.
2. @alg:gpc-angle algoritması, yalnızca $n = 2$ noktayla örneklenen birim çember için neden yanlış bir açı fonksiyonu döndürür?
3. $2000$ nokta ile örneklenen elipsin alanı yaklaşık $1.0 \times 10^{-5}$ kadar eksik çıkar. $4000$ nokta için hatayı tahmin edin.
:::
