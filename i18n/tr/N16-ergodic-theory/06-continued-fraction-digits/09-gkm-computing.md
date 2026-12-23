---
title: "Basamakların ve yasaların hesabı"
source: content/N16-ergodic-theory/06-continued-fraction-digits/09-gkm-computing.md
source_hash: "029aaffe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:gkm-lochs gereğince $16$ ondalık basamaklı bir kayan noktalı sayı yalnızca yaklaşık $16$ basamak belirler. Bu yüzden tam sayılarla ve bir nokta yerine bir aralıkla hesap yaparız.

$x$'in irrasyonel ve $\frac uv < x < \frac wz$ olduğunu varsayın. O zaman $\frac zw < \frac1x < \frac vu$'dur. Demek ki $a_1(x)$ en az $\lfloor \frac zw \rfloor$, en çok $\lceil \frac vu \rceil - 1$'dir. İki sınır aynı $k$ sayısıysa basamak kesindir ve $Gx$, $\frac zw - k$ ile $\frac vu - k$ arasındadır.

::: algorithm alg:gkm-digits (Kesin olan basamaklar)
Girdi: $0 \le a < d$ tam sayıları. Çıktı: $\frac ad < x < \frac{a+1}{d}$ olan irrasyonel $x$'lerin ortak olan bütün basamakları.

1. $(u, v) = (a, d)$ ve $(w, z) = (a + 1, d)$ alın.
2. $u = 0$ ise durun. $k = \lfloor z / w \rfloor$ ve $l = \lfloor (v - 1) / u \rfloor$ olsun. $k \ne l$ ise durun.
3. $k$'yi çıktı olarak verin. $(u, v)$'nin yerine $(z - k w, w)$, $(w, z)$'nin yerine $(v - k u, u)$ koyun; ikisini aynı anda yapın. Adım 2'ye gidin.
:::

```go file=examples/N16/gauss/gauss.go region=digits
// Digits returns the digits that all irrational x with a/d < x < (a+1)/d have
// in common, for 0 <= a < d.
func Digits(a, d *big.Int) []int64 {
    one := big.NewInt(1)
    u, v := new(big.Int).Set(a), new(big.Int).Set(d) // lower end u/v
    w, z := new(big.Int).Add(a, one), new(big.Int).Set(d)
    var out []int64
    for u.Sign() > 0 {
        k := new(big.Int).Div(z, w)
        l := new(big.Int).Sub(v, one)
        if l.Div(l, u); k.Cmp(l) != 0 {
            break
        }
        out = append(out, k.Int64())
        z.Sub(z, new(big.Int).Mul(k, w)) // 1/(w/z) - k = z/w
        v.Sub(v, new(big.Int).Mul(k, u)) // 1/(u/v) - k = v/u
        u, v, w, z = z, w, v, u
    }
    return out
}
```

$\pi$ için $d = 10^n$ ve noktadan sonraki ilk $n$ ondalık basamağı alırız.

| ondalık basamak sayısı $n$ | $5$ | $10$ | $20$ | $50$ | $100$ | $1000$ |
| --- | --- | --- | --- | --- | --- | --- |
| kesin basamaklar | 1 | 6 | 18 | 42 | 96 | 968 |

$5$ ondalık basamakla $0.14159 < x < 0.14160$ olduğunu biliriz ve ikinci basamak $15$ ya da $16$ olabilir.

## İterasyonların dağılımı

$\Phi_n(t) = m \{ x : G^n x < t \}$ olsun. Demek ki $\Phi_0(t) = t$'dir ve $[0, t)$'nin ters görüntüleri şunu verir:
$$ \Phi_{n+1}(t) = \sum_{k \ge 1} \Big( \Phi_n \Big( \frac1k \Big) - \Phi_n \Big( \frac{1}{k + t} \Big) \Big) . $$ {#eq:gkm-law-step}
$\Phi_n$'nin değerlerini bir ızgara üzerinde tutar ve kübik polinomlarla ara değer buluruz. İlk $K$ terim toplanır. $k > K$ üzerinden toplamın yerini bir integral alır. Bu, $\Phi_n(\frac1s)$'nin $K + \frac12 < s < K + \frac12 + t$ üzerindeki integralidir ve yaklaşık $t \, \Phi_n \big( \frac{1}{K + 1/2 + t/2} \big)$'dir.

```go file=examples/N16/gauss/gauss.go region=law
// Terms is the number of preimages that Next adds one by one.
const Terms = 200

// Next returns the values of the distribution function of Gx on an even grid
// of [0, 1], where f has the values for x on the same grid.
func Next(f []float64) []float64 {
    g := make([]float64, len(f))
    for i := range g {
        x := float64(i) / float64(len(f)-1)
        g[i] = x * at(f, 1/(Terms+0.5+x/2)) // the preimages k > Terms
        for k := 1.0; k <= Terms; k++ {
            g[i] += at(f, 1/k) - at(f, 1/(k+x))
        }
    }
    return g
}
```

$201$ ızgara noktasıyla bu, @sec:gkm-kuzmin kısmındaki tabloyu ve $n = 6, 7, 8$ için $7.5 \cdot 10^{-5}$, $2.3 \cdot 10^{-5}$ ve $6.9 \cdot 10^{-6}$ hatalarını verir. $401$ noktalı bir ızgara aynı basamakları verir. $n = 8$ için ispatlanmış sınır $\theta^8 \log 2 = 0.076$'dır.

::: check chk:gkm-computing
1. @alg:gkm-digits algoritmasını $a = 25$ ve $d = 100$'e uygulayın.
2. Algoritma neden $\lfloor v/u \rfloor$'yu değil de $\lfloor (v - 1)/u \rfloor$'yu kullanır?
3. @eq:gkm-law-step eşitliğini $[0, t)$'nin ters görüntülerinden türetin.
:::
