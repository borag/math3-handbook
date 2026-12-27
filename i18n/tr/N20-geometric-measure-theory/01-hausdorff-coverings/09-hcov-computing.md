---
title: Aileleri hesaplamak
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/09-hcov-computing.md
source_hash: "b9bcc61d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Açgözlü seçim

Sonlu sayıda yuvar için @thm:hcov-besicovitch ispatı bir programdır. Her seferinde en büyük yarıçapı alabiliriz, bu yüzden bir kez sıralarız.

::: algorithm alg:hcov-greedy (Ayrık yuvarlardan oluşan açgözlü aileler)
Girdi: sonlu sayıda $\overline{B}(x_i, r_i)$ kapalı yuvarı. Çıktı: birlikte her $x_i$ merkezini içeren, ayrık yuvarlardan oluşan aileler.
1. Yuvarları yarıçaplarına göre, en büyüğü başta olacak şekilde sıralayın.
2. Listeyi baştan sona izleyin. Bir yuvarın merkezi seçilmiş bir yuvarın içindeyse o yuvarı atlayın.
3. Değilse onu seçin ve onunla kesişen hiçbir yuvarı olmayan ilk aileye koyun. Böyle bir aile yoksa yeni bir aile başlatın.
:::

$m$ yuvar için bu, en çok $m^2$ uzaklık testi gerektirir. `meets` fonksiyonu bir diskin bir aileyle kesişip kesişmediğini söyler.

```go file=examples/N20/covering/covering.go region=greedy
// Disc is the closed disc with the center (X, Y) and the radius R.
type Disc struct{ X, Y, R float64 }

func dist(a, b Disc) float64 { return math.Hypot(a.X-b.X, a.Y-b.Y) }

// Greedy returns families of disjoint discs, as indices into d. The discs of
// all families together contain every center.
func Greedy(d []Disc) (families [][]int) {
    order := make([]int, len(d))
    for i := range order {
        order[i] = i
    }
    sort.SliceStable(order, func(a, b int) bool { return d[order[a]].R > d[order[b]].R })
next:
    for _, i := range order {
        for _, f := range families {
            for _, k := range f {
                if dist(d[i], d[k]) <= d[k].R {
                    continue next // the center i is covered already
                }
            }
        }
        for j, f := range families {
            if !meets(d, i, f) {
                families[j] = append(f, i)
                continue next
            }
        }
        families = append(families, []int{i})
    }
    return families
}
```

::: example ex:hcov-random-discs (Rastgele diskler)
Birim karede, yarıçapları $0.05$ ile $0.2$ arasında rastgele olan $m$ rastgele merkez alın. Program bir çalıştırmada şu sayıları bulur.

| $m$ | $60$ | $100$ | $1000$ | $10\,000$ |
| --- | --- | --- | --- | --- |
| seçilen diskler | $18$ | $19$ | $22$ | $22$ |
| aileler | $4$ | $4$ | $5$ | $6$ |

İlk sütun @fig:hcov-colors ile gösterilen durumdur. Seçilen disklerin sayısı sınırlı kalır, çünkü yarıçapları $\frac49 r_i$ olan diskler ayrıktır. Ailelerin sayısı ispattaki $81$ sınırının çok altındadır.
:::

## Açılıştaki sayılar

Programın ikinci parçası, bir ızgaranın alanı $1$ olan $D$ diskiyle kesişen karelerini ve altıgenlerini sayar ve bunların çaplarının karelerini toplar.

| Kenar $h$ | $\frac1{10}$ | $\frac1{100}$ | $\frac1{1000}$ | limit |
| --- | --- | --- | --- | --- |
| kareler | $2.4000$ | $2.0464$ | $2.0045$ | $2$ |
| altıgenler | $2.2000$ | $1.5940$ | $1.5448$ | $1.5396$ |

Hata, çemberle kesişen parçalardan gelir. @thm:hcov-lebesgue gereğince, hangi biçimde olursa olsun küçük kümelerle yapılan hiçbir örtünün limiti $\frac4\pi = 1.2732$ değerinin altında değildir.

::: check chk:hcov-computing
1. @alg:hcov-greedy içindeki 2. adım neden hiçbir zaman bir merkezi örtülmemiş bırakmaz?
2. Adım 1'i en küçük yarıçap başta olacak şekilde değiştirin. @eq:hcov-choice içindeki iki eşitsizlikten hangisi bozulur?
:::
