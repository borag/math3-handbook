---
title: Hesaplama
source: content/G17-geometric-group-theory/04-hyperbolic-groups/09-hypg-computing.md
source_hash: "96758c0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aşağıdaki fonksiyon @alg:hypg-dehn-algorithm ile verilen algoritmayı Kısım 4.4'teki iki yığınla ve bir $r$ bağıntı sözcüğüyle çalıştırır. Büyük harf bir tersin yerine geçer. Tablo, $rr$ kelimesi ile onun tersidir.

```go file=examples/G17/hyperbolic/dehn.go region=dehn
// Dehn shortens the word w with the relator r and counts the replacements. It replaces a part u with at least run
// letters if uv is a cyclic conjugate of r or of its inverse. The inverse of the letter s is s^0x20.
func Dehn(w, r string, run int) (string, int) {
    table := r + r + "|" + Inverse(r+r)
    left, right := []byte{}, []byte{} // the tops of both stacks are at the end
    for i := len(w) - 1; i >= 0; i-- {
        right = append(right, w[i])
    }
    count := 0
    for len(right) > 0 {
        s := right[len(right)-1]
        right = right[:len(right)-1]
        if n := len(left); n > 0 && left[n-1] == s^0x20 {
            left = left[:n-1]
            continue
        }
        left = append(left, s)
        for k := min(len(r), len(left)); k >= run; k-- {
            cut := len(left) - k
            i := strings.Index(table, string(left[cut:]))
            if i < 0 {
                continue
            }
            for _, x := range []byte(table[i+k : i+len(r)]) {
                right = append(right, x^0x20)
            }
            left = left[:cut]
            count++
            break
        }
    }
    return string(left), count
}
```

Yüzey grubu için $r$ bağıntı sözcüğü `abABcdCD`, `run` ise $5$'tir. Bir test, $r$ ve $r^{-1}$'in eşleniklerinin $1000$ rastgele çarpımını oluşturur ve her biri boş kelimeye iner. @lem:hypg-surface-dehn gereğince bu, `run` $= 6$ için bile geçerlidir ve test bunu doğrular.

::: algorithm alg:hypg-four-points (Dört nokta koşulunun sabiti)
Girdi: sonlu bir metrik uzayın noktaları arasındaki uzaklıklar. Çıktı: @eq:hypg-four-sums içindeki en küçük $\eta$.

1. Her dört noktalı küme için, iki ikili oluşturmanın üç yoluna karşılık gelen üç uzaklık toplamını hesaplayın.
2. En büyük toplamdan ikinci en büyük toplamı çıkarın.
3. Adım 2'de bulunan en büyük farkın yarısını döndürün.
:::

```go file=examples/G17/hyperbolic/fourpoints.go region=fourpoints
// FourPoints returns the least constant in the condition with four points for the distance table d.
func FourPoints(d [][]int) float64 {
    worst := 0
    for x := range d {
        for y := range x {
            for z := range y {
                for t := range z {
                    a, b, c := d[x][y]+d[z][t], d[x][z]+d[y][t], d[x][t]+d[y][z]
                    a, b = max(a, b), min(a, b)
                    a, b = max(a, c), max(b, min(a, c))
                    worst = max(worst, a-b)
                }
            }
        }
    }
    return float64(worst) / 2
}
```

Süre, nokta sayısının dördüncü kuvveti gibi büyür. Bazı değerler:

| Uzay | Nokta sayısı | En küçük $\eta$ |
| --- | --- | --- |
| rastgele bir ağaç | $40$ | $0$ |
| $n \times n$ noktalı ızgara, $n = 2, \dots, 7$ | $n^2$ | $n - 1$ |
| $12$ ve $24$ ayrıtlı döngüler | $12$, $24$ | $3$, $6$ |
| sekizgen grubundaki $B(1)$ ve $B(2)$ yuvarları | $9$, $65$ | $0$, $0$ |
| sekizgen grubundaki $B(3)$ yuvarı | $457$ | $2$ |

Sekizgen grubu, üreteçleri sekiz $t_k$ kenar eşleştirmesi olmak üzere, @thm:qiso-octagon içindeki $\Gamma$ grubudur. Izgaralarda sabit, çapla birlikte büyür; @ex:hypg-lattice gereğince böyle olmak zorundadır. Bir grubun sonlu bir parçası, bütün grubun $\eta$ sabiti için yalnızca bir alt sınır verir. Bağıntı sözcükleri $8$ harflidir, bu yüzden $B(2)$ hâlâ bir ağacın uzaklıklarına sahiptir, $B(3)$ ise değildir.

::: check chk:hypg-computing
1. Program, $B(2)$'nin $65$ noktası için kaç tane dört noktalı kümeyi denetler?
2. Program $2 \times 2$ noktalı ızgara için $\eta = 1$ döndürür. Bu değeri hangi dört nokta verir?
3. `Dehn` fonksiyonu `acAC` kelimesi ve `run` $= 5$ için ne döndürür? Bu, $a$ ve $c$ hakkında ne söyler?
:::
