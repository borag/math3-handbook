---
title: Hesaplama
source: content/G17-geometric-group-theory/09-cat-zero-spaces/09-catz-computing.md
source_hash: "c681a7a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir kompleks için link koşulunu ve sonlu bir kümenin merkezini hesaplıyoruz.

::: algorithm alg:catz-links (Boyut 2'de link koşulu)
Girdi: her biri kompleksin yönlendirilmiş ayrıtlarında bir kelime olarak verilen, kenarı $1$ olan düzgün çokgenlerin sonlu bir listesi. Çıktı: linklerdeki en kısa birebir ilmeklerden birinin uzunluğu ya da $\infty$.

1. $n$ kenarlı bir çokgenin ardışık iki kenarı $s$ ile $t$ arasındaki her köşe için, $s$'nin sonunu $t$'nin başlangıcına uzunluğu $(1 - \frac2n)\pi$ olan bir ayrıtla birleştirin.
2. Bu çizgenin her ayrıtı için, ayrıtı çıkarın ve geri kalan kısımda ayrıtın iki ucu arasındaki en kısa yolu hesaplayın. Ayrıtın uzunluğunu ekleyin.
3. Bu toplamların en küçüğünü döndürün. Kompleks link koşulunu ancak ve ancak sonuç en az $2\pi$ ise sağlar.
:::

Adım 1'deki çizge, bütün linklerin birleşimidir. Bir kelimedeki büyük harf, sonundan başlangıcına doğru geçilen bir ayrıtı gösterir. Uzunluklar $\pi$'nin katlarıdır. Aynı dosyadaki `ShortestLoop` fonksiyonu adım 2 ve 3'ü yapar.

```go file=examples/G17/catzero/links.go region=links
// Edge is an edge of a link. Its length is an angle, in multiples of pi.
type Edge struct {
    U, V   int
    Length float64
}

// Links returns the edges of all links. The start of a is the vertex 0, its end is 1, the start of b is 2, and so on.
func Links(polygons []string) []Edge {
    var link []Edge
    for _, w := range polygons {
        n := len(w)
        for i := range w {
            s, t := w[i], w[(i+1)%n]
            end, start := 2*int(s|0x20-'a')+1, 2*int(t|0x20-'a')
            if s < 'a' {
                end--
            }
            if t < 'a' {
                start++
            }
            link = append(link, Edge{end, start, 1 - 2/float64(n)})
        }
    }
    return link
}
```

| Kompleks | Kelimeler | Köşeler | En kısa ilmek | Link koşulu |
|---|---|---|---|---|
| simit | $abAB$ | $4$ | $2\pi$ | sağlanır |
| bir küpün yüzeyi | altı kare | $24$ | $\frac{3\pi}{2}$ | sağlanmaz |
| yedi üçgen | @ex:catz-seven | $21$ | $2\pi$ | sağlanır |
| cins $2$, üç kareden | $abAP$, $pBqD$, $cdCQ$ | $12$ | $6\pi$ | sağlanır |
| beşgen olarak $BS(1, 2)$ | $taTAA$ | $5$ | $\frac{9\pi}{5}$ | sağlanmaz |

## Sonlu bir kümenin merkezi

Sonlu bir $Y$ kümesi için $R(x)$, $x$'ten $Y$'nin bir noktasına olan en büyük uzaklık olsun. $c_Y$ merkezi, $R$'nin en küçük olduğu noktadır.

::: algorithm alg:catz-centre (En uzak noktaya doğru adımlar)
Girdi: uzaklıkları ve jeodeziklerin noktalarını hesaplayabildiğimiz bir tam CAT(0) uzayında sonlu bir $Y$ kümesi ve bir $n$ sayısı. Çıktı: bir $x_n$ noktası.

1. $x_1$, $Y$'nin herhangi bir noktası olsun.
2. $i = 1, \dots, n - 1$ için: $y$, $Y$'nin $x_i$'den en uzak olan bir noktası olsun. $x_{i+1}$, $[x_i, y]$ üzerinde $\frac{1}{i+1}$ kesrine karşılık gelen nokta olsun.
:::

::: proposition prop:catz-farthest (Algoritmanın hatası)
@alg:catz-centre ile elde edilen noktalar için $d(x_i, c_Y) \leq \frac{r_Y}{\sqrt i}$ olur, dolayısıyla $R(x_i) \leq r_Y \bigl( 1 + \frac{1}{\sqrt i} \bigr)$ olur.
:::

::: proof
$c = c_Y$ ve $r = r_Y$ olsun. Önce şunu gösterelim:
$$ R(x)^2 \geq r^2 + d(x, c)^2 \qquad \text{bütün noktalar için: } x . $$ {#eq:catz-far}
$z$, $[c, x]$ üzerinde $t > 0$ kesrine karşılık gelen nokta olsun ve $y \in Y$, $z$'den en uzak nokta olsun. O zaman @eq:catz-fraction gereğince $r^2 \leq d(y, z)^2 \leq (1 - t)r^2 + tR(x)^2 - t(1 - t)d(x, c)^2$ olur. Dolayısıyla $R(x)^2 \geq r^2 + (1 - t)d(x, c)^2$ olur. $t \to 0$ alalım.

Şimdi $y$, $x_i$'den en uzak nokta olsun; $t = \frac{1}{i+1}$ ve $\delta_i = d(x_i, c)^2$ olsun. $c$ köşesi için @eq:catz-fraction gereğince ve @eq:catz-far gereğince şu elde edilir:
$$ \delta_{i+1} \leq (1 - t)\delta_i + tr^2 - t(1 - t)(r^2 + \delta_i) = (1 - t)^2\delta_i + t^2r^2 . $$
$\delta_1 \leq r^2$ olduğunu biliyoruz. $\delta_i \leq \frac{r^2}{i}$ ise $\delta_{i+1} \leq \frac{ir^2}{(i+1)^2} + \frac{r^2}{(i+1)^2} = \frac{r^2}{i+1}$ olur.
:::

Bir ağaçta cevap kesindir: $c_Y$, aralarındaki uzaklık en büyük olan iki $y, z \in Y$ noktasının orta noktası $m$'dir. Aksi hâlde bir $w \in Y$ için $d(m, w) > \frac12 d(y, z)$ olur. $m$'den $w$'ye giden yol, $m$'den $[m, y]$'nin ya da $[m, z]$'nin yönünden başka bir yönde ayrılır, bu yüzden $w$, $y$'ye ya da $z$'ye fazla uzaktır. Düzlemde bu kural geçerli değildir. Kenarı $1$ olan bir düzgün üçgen için yarıçap $\frac{1}{\sqrt3} = 0.577$'dir, $\frac12$ değildir.

```go file=examples/G17/catzero/centre.go region=centre
// Space is a geodesic space. Along(x, y, t) is the point at the fraction t of [x, y].
type Space[P any] interface {
    Dist(x, y P) float64
    Along(x, y P, t float64) P
}

// Farthest returns a farthest point of ys from x, and its distance.
func Farthest[P any](s Space[P], x P, ys []P) (P, float64) {
    far, r := ys[0], 0.0
    for _, y := range ys {
        if d := s.Dist(x, y); d > r {
            far, r = y, d
        }
    }
    return far, r
}

// Centre starts in ys[0] and moves toward the farthest point.
func Centre[P any](s Space[P], ys []P, steps int) P {
    x := ys[0]
    for i := 1; i <= steps; i++ {
        far, _ := Farthest(s, x, ys)
        x = s.Along(x, far, 1/float64(i+1))
    }
    return x
}
```

Aşağıdaki tablo @alg:catz-centre sonuçlarını, $5000$ köşeli rastgele bir ağacın $1000$ rastgele köşesi için ve $\mathbb{H}^2$ içinde yarıçapı $3$ olan bir diskin $1000$ rastgele noktası için gösterir.

| Adımlar | Ağaçta $R$ | $c_Y$ noktasına uzaklık | Sınır | $R$, $\mathbb{H}^2$ içinde |
|---|---|---|---|---|
| $10$ | $15.364$ | $0.364$ | $4.523$ | $3.207$ |
| $100$ | $15.040$ | $0.040$ | $1.493$ | $3.007$ |
| $1000$ | $15.004$ | $0.004$ | $0.474$ | $3.000$ |

Ağaçtaki kesin yarıçap $15$'tir. Bu örneklerde algoritma, sınırından çok daha iyidir.

::: check chk:catz-computing
1. @alg:catz-links içindeki adım 1, tek kelime $aaa$ için hangi çizgeyi verir ve en kısa ilmek nedir?
2. @alg:catz-centre algoritmasını $Y = \{0, 1\} \subset \mathbb{R}$ için $x_1 = 0$ ile elle çalıştırın. $x_2$, $x_3$ ve $x_4$ nedir?
:::
