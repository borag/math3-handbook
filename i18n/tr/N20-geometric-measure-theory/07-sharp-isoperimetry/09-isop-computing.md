---
title: Hesaplama
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/09-isop-computing.md
source_hash: "25c033a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Program bir çokgeni tekrar tekrar simetrikleştirir, sonra bazı çokgenler için @thm:isop-faber-krahn içindeki özdeğerleri hesaplarız.

## Bir çokgenin simetrizasyonu

::: algorithm alg:isop-steiner (Bir çokgenin Steiner simetrizasyonu)
Girdi: bir çokgenin saat yönünün tersine sıralanmış köşeleri. Çıktı: çokgenin $y$ ekseni yönündeki simetrizasyonunun köşeleri.

1. Köşelerin farklı apsislerini $x_0 < x_1 < \dots < x_m$ biçiminde sıralayın.
2. Her $x_{i-1} < x < x_i$ şeridi için onu kesen kenarları alın. $v(x)$, üst kenarların $x$'teki yüksekliklerinin toplamından alt kenarlar için olan toplamın çıkarılmasıyla elde edilen sayı olsun. $v$'nin şeridin iki ucundaki limitlerini hesaplayın.
3. Bir $x$ ucundaki her $v$ limiti için $(x, -\frac v2)$ ve $(x, \frac v2)$ noktalarını saklayın. Eşit komşuları atlayın.
4. Alt noktaları soldan sağa, sonra üst noktaları sağdan sola döndürün.
:::

Hiçbir köşe bir şeridin içinde bulunmaz, bu yüzden orada hiçbir iki kenar kesişmez ve $v$ kesitin uzunluğudur. Şeritte doğrusaldır. Demek ki çıktı kesin olarak $E^s$'dir ve tek hata yuvarlamadır. Bir üst kenar sağdan sola gider ve programdaki işareti bu verir. Başka bir yön için önce çokgeni döndürürüz. $k$ köşeden en çok $2k$ köşe elde ederiz.

```go file=examples/N20/isoperimetric/isoperimetric.go region=steiner
// Steiner symmetrizes a polygon in the direction of the y-axis. The corners
// are in counterclockwise order.
func Steiner(p []Point) []Point {
    xs := make([]float64, len(p))
    for i, a := range p {
        xs[i] = a.X
    }
    slices.Sort(xs)
    xs = slices.CompactFunc(xs, func(a, b float64) bool { return math.Abs(b-a) < 1e-12 })
    var low, high []Point
    for i := 1; i < len(xs); i++ {
        left, right := 0.0, 0.0 // the lengths at the ends of the strip
        for j, a := range p {
            b, sign := p[(j+1)%len(p)], -0.5
            if a.X > b.X {
                a, b, sign = b, a, 0.5
            }
            if mid := (xs[i-1] + xs[i]) / 2; a.X < mid && mid < b.X {
                m := (b.Y - a.Y) / (b.X - a.X)
                left += sign * (a.Y + m*(xs[i-1]-a.X))
                right += sign * (a.Y + m*(xs[i]-a.X))
            }
        }
        low = append(low, Point{xs[i-1], -left}, Point{xs[i], -right})
        high = append(high, Point{xs[i-1], left}, Point{xs[i], right})
    }
    slices.Reverse(high)
    same := func(a, b Point) bool { return math.Hypot(a.X-b.X, a.Y-b.Y) < 1e-12 }
    q := slices.CompactFunc(append(low, high...), same)
    if same(q[0], q[len(q)-1]) {
        q = q[1:]
    }
    return q
}
```

Köşeleri $(0, 0), (3, 0), (3, 1), (1, 1), (1, 3), (0, 3)$ olan L biçimindeki çokgeni alalım. Alanı $5$, çevresi $12$'dir. Rastgele açılar $\pi s_j / m$'dir; burada $m = 2^{31} - 1$ ve $s_{j+1} = 48271 \, s_j \bmod m$. Tohum $s_0$'dır ve $s_2, s_3, \dots$ sayılarını kullanırız. Çevreler şunlardır:

| Tur | 0 | 1 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tohum 1 | 12.000 | 11.184 | 9.584 | 8.569 | 8.091 | 7.989 | 7.949 |
| Tohum 3 | 12.000 | 9.675 | 8.717 | 8.006 | 7.947 | 7.930 | 7.928 |

@thm:isop-inequality gereğince hiçbir değer $2\sqrt{5\pi} = 7.927$'den küçük olamaz. Tablo, çevrelerin bu sayıya yaklaştığını düşündürür ama bu bir ispat değildir.

## Çokgenlerin özdeğerleri

Dışbükey bir çokgen için düzlemin üzerine genişliği $h$ olan bir ızgara koyarız ve bir ızgara noktasında $-\Delta u$ yerine dört komşuyla olan farkları yazarız. Bir komşu dışarıdaysa, ona giden yol üzerinde $d \le h$ uzaklığındaki, $u = 0$ olan sınır noktasını kullanırız. Bu nokta matrisin köşegenine $\frac{1}{hd}$ ekler, içerideki bir komşu ise $\frac{1}{h^2}$ ekler. Matris simetriktir ve en küçük özdeğerini ters yinelemeyle buluruz. Üçüncü satır, hatanın $h^2$'nin bir katı olduğunu varsayar ve bu yüzden $\frac13 (4 \lambda_{1/64} - \lambda_{1/32})$'dir. Düzgün çokgenlerin alanı $1$'dir:

| Kenar | 3 | 4 | 5 | 6 | 8 | 12 |
| --- | --- | --- | --- | --- | --- | --- |
| $h = \frac{1}{32}$ | 22.76 | 19.72 | 18.90 | 18.57 | 18.32 | 18.20 |
| $h = \frac{1}{64}$ | 22.78 | 19.74 | 18.91 | 18.58 | 18.34 | 18.21 |
| birleştirilmiş | 22.79 | 19.74 | 18.92 | 18.59 | 18.34 | 18.22 |

Kesin değerler üçgen için $\frac{4\pi^2}{\sqrt3} = 22.79$, kare için $2\pi^2 = 19.74$'tür. @thm:isop-faber-krahn ile söylendiği gibi, bütün değerler diskin değeri olan $18.17$'den büyüktür. @fig:isop-eigenvalue daha fazla çokgen gösterir.

::: figure fig:isop-eigenvalue {fig=n20-isop-eigenvalue width=0.75}
$k$ kenarlı ve alanı $1$ olan düzgün çokgenlerin birinci özdeğeri. Kesikli çizgi, diskin $18.17$ değeridir.
:::

::: check chk:isop-computing
1. @alg:isop-steiner, köşeleri $(0, 0), (1, 0), (2, 1), (1, 1)$ olan paralelkenar için ne döndürür? Çevreleri karşılaştırın.
2. Birinci tabloda hiçbir sayı kendinden öncekinden büyük değildir. Bunu hangi teorem söyler?
3. İkinci tabloyu kullanarak alanı $4$ olan bir düzgün altıgenin birinci özdeğerini bulun.
:::
