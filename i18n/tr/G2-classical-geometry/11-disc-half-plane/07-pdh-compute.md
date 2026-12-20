---
title: Bilgisayarla resimler
source: content/G2-classical-geometry/11-disc-half-plane/07-pdh-compute.md
source_hash: "c3587d61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün resimleri birkaç formülle çizilir: bir üçlüye göre evirtim, iki noktadan geçen doğru ve uzaklık. examples/G2/disc paketi bunları Go ile içerir; hiperboloit için Bölüm 10'daki examples/G2/hyper paketini kullanır. Paketin testleri, hiperboloidin, diskin ve yarı düzlemin aynı uzaklıkları verdiğini test eder.

## Bir üçlüye göre evirtim

Bir genelleştirilmiş çember $(A, B, C)$ üçlüsü olarak saklanır; böylece çemberler ve doğrular için ayrı durumlar gerekmez. @sec:pdh-inversion kısmındaki formül evirtimi ve yansımayı birlikte verir.

::: algorithm alg:pdh-inversion (Genelleştirilmiş bir çembere göre evirtim)
1. $(A, B, C)$ üçlüsü ve bir $z$ noktası verilince $w = \overline{z}$ olsun
2. $A w + \overline{B}$ paydasını hesaplayın; payda $0$ ise $z$ merkezdir ve görüntü $\infty$ olur
3. $-(B w + C) / (A w + \overline{B})$ değerini döndürün
:::

```go file=examples/G2/disc/disc.go region=invert
// Invert returns the image of z under the inversion in g, or under the
// reflection in g when g is a line: z -> -(B conj(z) + C)/(A conj(z) + conj(B)).
// The centre of a circle goes to infinity, returned as cmplx.Inf().
func Invert(g GCircle, z complex128) complex128 {
    zc := cmplx.Conj(z)
    den := complex(g.A, 0)*zc + cmplx.Conj(g.B)
    if den == 0 {
        return cmplx.Inf()
    }
    return -(g.B*zc + complex(g.C, 0)) / den
}

// Value returns A|z|^2 + conj(B) z + B conj(z) + C, which is zero exactly on g.
func (g GCircle) Value(z complex128) float64 {
    return g.A*real(z*cmplx.Conj(z)) + 2*real(cmplx.Conj(g.B)*z) + g.C
}
```

Value fonksiyonu sol taraftaki $A|z|^2 + \overline{B} z + B \overline{z} + C$ ifadesini verir; testler bir noktanın bir çember üzerinde olduğunu bununla test eder. Testler ayrıca her evirtimin bir involüsyon olduğunu ve kendi çemberine dik her çemberi sabit tuttuğunu test eder (@thm:pdh-orthogonal-fixed).

## İki noktadan geçen doğru

$\mathbb{D}$'nin bir doğrusunun üçlüsü $(A, B, A)$ biçimindedir ve $z$ noktası ancak ve ancak şu eşitlik sağlanırsa bu doğru üzerindedir:
$$A (1 + |z|^2) + 2 \operatorname{Re} B \operatorname{Re} z + 2 \operatorname{Im} B \operatorname{Im} z = 0.$$
Bu, $(A, \operatorname{Re} B, \operatorname{Im} B)$ vektörünün $\lambda(z) = (1 + |z|^2, 2 \operatorname{Re} z, 2 \operatorname{Im} z)$ yükseltmesine standart iç çarpıma göre dik olduğunu söyler. Bu yüzden $z$ ve $w$ noktalarından geçen doğru bir vektörel çarpımdan gelir. $1 - |z|^2$ çarpanı ve koordinatların sırası farkıyla, yükseltme hiperboloidin $\sigma^{-1}(z)$ noktasıdır ve vektörel çarpım @prop:hyb-unique-line önermesindeki $n$ normalidir.

::: algorithm alg:pdh-geodesic (Diskte iki noktadan geçen doğru)
1. $\mathbb{D}$'nin farklı $z$ ve $w$ noktaları verilince $c = \lambda(z) \times \lambda(w)$ vektörünü hesaplayın
2. $(c_1, c_2 + i c_3, c_1)$ üçlüsünü döndürün; $c_1 = 0$ ise bu bir çaptır
3. yayı çizmek için $A \ne 0$ iken $-B/A$ merkezini ve $\sqrt{|B|^2 - A^2}/|A|$ yarıçapını alın, çemberin $\mathbb{D}$ içinde kalan, iki nokta arasındaki yayını çizin
:::

```go file=examples/G2/disc/disc.go region=geodesic
// lift returns the vector (1 + |z|^2, 2 Re z, 2 Im z). A generalized circle
// with A = C passes through z when (A, Re B, Im B) is orthogonal to it.
func lift(z complex128) [3]float64 {
    return [3]float64{1 + real(z*cmplx.Conj(z)), 2 * real(z), 2 * imag(z)}
}

// Geodesic returns the line of the disc through the distinct points z and w:
// the generalized circle with A = C, orthogonal to the unit circle, whose
// vector (A, Re B, Im B) is the cross product of the lifts of z and w.
func Geodesic(z, w complex128) GCircle {
    u, v := lift(z), lift(w)
    c := hyper.Cross(hyper.Vec(u), hyper.Vec(v))
    return GCircle{c[0], complex(c[1], c[2]), c[0]}
}
```

$z$ ya da $w$ birim çember üzerinde olduğunda da aynı formül çalışır, çünkü bir ideal noktanın yükseltmesi tanımlıdır. Resimler, doğrunun tamamını uçtan uca çizmek için bunu kullanır.

## Döşeme

$\{p, q\}$ döşemesi, @thm:pdh-tilings ispatında olduğu gibi, tek bir karodan kenarlara göre yansımalarla kurulur. Program Poincaré teoremini bilmez; yalnızca tekrar eden karoları, onları merkezlerinden bularak ayıklar.

::: algorithm alg:pdh-tiling (Yansımalarla döşeme)
1. $1/p + 1/q < 1/2$ olan $p$ ve $q$ verilince $\cosh R = \cot(\pi/p) \cot(\pi/q)$ olan $R$ sayısını hesaplayın ve ilk karoyu, köşeleri $\tanh(R/2) e^{2\pi i k/p}$ olacak biçimde $0$'a yerleştirin
2. cephe, $k$ derinliğindeki karoların listesi olsun; ilk karoyla başlayın
3. cephenin her karosu ve onun her kenarı için kenarın doğrusunu @alg:pdh-geodesic ile hesaplayın ve karonun merkezini bu doğruya göre evirin
4. hiçbir karonun merkezi görüntüye $10^{-6}$'dan yakın değilse, evrilmiş karoyu listeye ve bir sonraki cepheye ekleyin
5. $k + 1$ derinliği için bir sonraki cepheyle Adım 3'ten başlayarak, toplam $k + 1$ kez tekrarlayın
:::

```go file=examples/G2/disc/disc.go region=tiling
// A Tile is a regular polygon of the tiling: its vertices and its centre.
type Tile struct {
    V      []complex128
    Centre complex128
}

// Tiling builds the tiling {p, q} of the disc, with 1/p + 1/q < 1/2, to the
// given depth. The first tile has its centre at 0. A tile of depth k + 1 is
// the reflection of a tile of depth k in one of its sides. Counts[k] is the
// number of tiles of depth at most k.
func Tiling(p, q, depth int) (tiles []Tile, counts []int) {
    coshR := 1 / (math.Tan(math.Pi/float64(p)) * math.Tan(math.Pi/float64(q)))
    rho := math.Tanh(math.Acosh(coshR) / 2) // the vertices in the disc
    first := Tile{Centre: 0}
    for k := range p {
        first.V = append(first.V, cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(p)))
    }
    tiles = []Tile{first}
    counts = []int{1}
    front := tiles
    for range depth {
        var next []Tile
        for _, t := range front {
            for k := range p {
                side := Geodesic(t.V[k], t.V[(k+1)%p])
                c := Invert(side, t.Centre)
                if seen(tiles, c) {
                    continue
                }
                n := Tile{Centre: c}
                for _, v := range t.V {
                    n.V = append(n.V, Invert(side, v))
                }
                tiles = append(tiles, n)
                next = append(next, n)
            }
        }
        front = next
        counts = append(counts, len(tiles))
    }
    return tiles, counts
}

// seen reports whether a tile of the list has its centre at c.
func seen(tiles []Tile, c complex128) bool {
    for _, t := range tiles {
        if DistDisc(t.Centre, c) < 1e-6 {
            return true
        }
    }
    return false
}
```

$\{7, 3\}$ için program $0$'dan $5$'e kadar olan derinliklerde $1$, $8$, $29$, $85$, $232$ ve $617$ karo bulur. Katmanlarda $7$, $21$, $56$, $147$ ve $385$ karo vardır; bunlar $1$, $3$, $8$, $21$, $55$ Fibonacci sayılarının $7$ katıdır. Her katman bir öncekinin yaklaşık $2.6$ katıdır; bu, @prop:pdh-circumference önermesindeki üstel büyümenin karolarda görünmesidir. Test bu sayıları ve bütün karoların bütün kenarlarının aynı hiperbolik uzunlukta olduğunu test eder. Tekrar eden karo testi her yeni merkezi bütün karolarla karşılaştırır, bu yüzden maliyet karo sayısının karesi gibi artar; birkaç bin karo için bu yine de hızlıdır.

Birim çembere yakın merkezler dikkat ister. $|z| = 1 - \varepsilon$ olan iki noktanın hiperbolik uzaklığını @prop:pdh-distance-disc önermesindeki formül $1 - |z|^2 \approx 2\varepsilon$ değerinden hesaplar ve $|z|^2$ içindeki $10^{-16}$'lık bir yuvarlama hatası orada $10^{-16}/\varepsilon$'luk bir bağıl hatadır. $5$ derinliğinde merkezlerin $\varepsilon$ değeri $10^{-3}$'ün üzerindedir, bu yüzden tekrar testi güvenlidir. Büyük derinlikli döşemeler için bir program, Bölüm 10'daki gibi karoları $\mathrm{O}^+(2,1)$ matrisleri olarak saklamalı ve yalnızca çizerken izdüşüm almalıdır.

::: check chk:pdh-compute
1. @alg:pdh-geodesic ile $\mathbb{D}$'nin $0$ ve $1/2$ noktalarından geçen doğrusunu bulun.
2. @alg:pdh-geodesic ile $\mathbb{D}$'nin $1/2$ ve $i/2$ noktalarından geçen doğrusunu bulun ve merkezini ve yarıçapını verin.
:::
