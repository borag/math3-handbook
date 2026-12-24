---
title: Hesaplama
source: content/G9-differential-topology/10-exotic-spheres/08-exot-computing.md
source_hash: "5287c80a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İspatlar bitti; geriye tam sayılar ve kesirlerle aritmetik kaldı. Bunu bir programa yaptırırız. Program bir $W$ manifoldunun iki sayısını alır ve sınırının iki sayısını verir. İkinci bir program $bP_{4k}$ gruplarının mertebelerini hesaplar.

## Bir sınırın sayıları

::: algorithm alg:exot-numbers (7 ve 28 modülüne göre sayılar)
Girdi: sınırı $\Sigma$ bir homotopi küresi olan, kompakt, yönlendirilmiş bir 8-manifold $W$ için $p = p_1^2[W]$ ve $\sigma = \sigma(W)$ tam sayıları. $W_{h,1-h}$ demeti için $k = 2h - 1$, $p = 4k^2$ ve $\sigma = 1$ alın.

1. $\ell$, $2p - \sigma$ sayısının $7$ modülüne göre kalanıdır.
2. $p - 4\sigma$ sayısını $32$'ye bölün. Bölme bir kalan bırakırsa durun: $W$ 3-bağlantılı değildir ya da girdi yanlıştır.
3. Bölümü $28$ modülüne göre alın.

Çıktı: $\ell(\Sigma)$ ve $28\mu(\Sigma)$.
:::

*Neden doğrudur.* Adım 1, @eq:exot-invariant eşitliğidir. 3-bağlantılı bir $W$ için @thm:exot-eells-kuiper, $28\mu = (p - 4\sigma)/32$ sayısının bir tam sayı olduğunu söyler; Adım 2 ve 3 bu sayıyı $28$ modülüne göre hesaplar. Demetler için $p$ ve $\sigma$, @thm:exot-seven-spheres teoreminin ispatından gelir. Go dilinde negatif bir sayının kalanı negatif olabilir, bu yüzden `mod` fonksiyonu onu düzeltir.

```go file=examples/G9/spheres/numbers.go region=numbers
// Bounding holds the two numbers of a compact oriented 8-manifold W whose
// boundary is a homotopy sphere: the square of the first Pontryagin class
// and the signature.
type Bounding struct {
    P1Square, Signature int64
}

// Bundle returns the numbers of the disc bundle with the boundary M(h, 1-h).
func Bundle(h int64) Bounding {
    k := 2*h - 1
    return Bounding{P1Square: 4 * k * k, Signature: 1}
}

// Mod7 returns Milnor's invariant 2 p - s modulo 7.
func (w Bounding) Mod7() int64 {
    return mod(2*w.P1Square-w.Signature, 7)
}

// Mod28 returns (p - 4 s)/32 modulo 28, which is 28 times the number of Eells
// and Kuiper. It returns false if 32 does not divide p - 4 s.
func (w Bounding) Mod28() (int64, bool) {
    d := w.P1Square - 4*w.Signature
    return mod(d/32, 28), d%32 == 0
}

func mod(a, n int64) int64 { return (a%n + n) % n }
```

Sayılar küçüktür, bu yüzden `int64` yeterlidir. Sonraki fonksiyon $|h| \leq 100$ olan bütün $h$ sayılarını dolaşır ve değerleri sayar. Ondan sonraki fonksiyon her $m$, $-m$ ikilisinden bir sayı tutar.

```go file=examples/G9/spheres/numbers.go region=classes
// Values returns the set of all Mod28 values of the bundles with |h| <= top
// in increasing order, and how often each value occurs.
func Values(top int64) ([]int64, map[int64]int) {
    count := map[int64]int{}
    for h := -top; h <= top; h++ {
        m, _ := Bundle(h).Mod28()
        count[m]++
    }
    var list []int64
    for m := range count {
        list = append(list, m)
    }
    sort.Slice(list, func(i, j int) bool { return list[i] < list[j] })
    return list, count
}

// WithoutOrientation returns one number for each pair m, -m modulo 28 that
// meets the list: the smaller one of the two.
func WithoutOrientation(list []int64) []int64 {
    seen := map[int64]bool{}
    var out []int64
    for _, m := range list {
        if r := min(m, mod(-m, 28)); !seen[r] {
            seen[r] = true
            out = append(out, r)
        }
    }
    sort.Slice(out, func(i, j int) bool { return out[i] < out[j] })
    return out
}
```

$201$ demet için aşağıdaki sayıları elde ederiz. Üçüncü satır bu değeri veren en küçük $h \geq 1$ sayısını verir; son satır $201$ tane $h$ sayısından kaçının bu değeri verdiğini söyler.

| $28\mu$ | 0 | 1 | 3 | 6 | 7 | 8 | 10 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | 0 | 1 | 3 | 6 | 0 | 1 | 3 | 6 |
| en küçük $h \geq 1$ | 1 | 2 | 3 | 4 | 14 | 9 | 5 | 18 |
| $h$ sayısı | 12 | 14 | 14 | 6 | 16 | 14 | 13 | 8 |

| $28\mu$ | 14 | 15 | 17 | 20 | 21 | 22 | 24 | 27 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | 0 | 1 | 3 | 6 | 0 | 1 | 3 | 6 |
| en küçük $h \geq 1$ | 21 | 6 | 10 | 25 | 7 | 13 | 17 | 11 |
| $h$ sayısı | 16 | 14 | 14 | 8 | 14 | 16 | 16 | 6 |

Bunlar @eq:exot-sixteen içindeki $16$ değerdir. $h(h-1)/2$ fonksiyonunun $28$ modülüne göre periyodu $56$'dır, bu yüzden daha büyük $h$ sayıları yeni değer vermez. Yönlendirme dikkate alınmazsa, @ex:exot-sixteen örneğindeki gibi, geriye $11$ sınıf kalır.

Demek ki $201$ demetten $12$'si standart küre $S^7$'dir. Bunlar $h = -63, -56, -55, -48, -7, 0, 1, 8, 49, 56, 57$ ve $64$ sayılarına karşılık gelir. Başka $46$ demet için $\ell = 0$ olur ve $28\mu$ sayısı $7$, $14$ ya da $21$'dir. Bunlar egzotiktir ve Milnor'un sayısı bunu görmez. Kalan $143$ demet için $\ell \neq 0$ olur ve @thm:exot-seven-spheres bunların egzotik olduğunu ispatlar. Onlar için, @thm:exot-pontryagin-facts içindeki olgular dışında, ispatsız ifade edilmiş hiçbir teoreme ihtiyacımız yoktur.

*Borulama.* Programın testi $E_8$'i de içerir. Test, determinantın $1$ olduğunu, bütün baş minörlerin pozitif olduğunu ve ters matrisin elemanlarının tam sayı olduğunu bulur. $p = 0$ ve $\sigma = 8$ ile algoritma $\ell = 6$ ve $28\mu = 27$ verir.

## Sınır gruplarının mertebeleri

@eq:exot-bp-order eşitliği Bernoulli sayılarını gerektirir. Bunlar $B_0 = 1$ ile başlar ve $m \geq 1$ için kural şudur:
$$ B_m = -\frac{1}{m+1} \sum_{i=0}^{m-1} \binom{m+1}{i} B_i . $$ {#eq:exot-bernoulli}

::: algorithm alg:exot-boundary-orders ($bP_{4k}$ grubunun mertebesi)
Girdi: bir $K \geq 2$ tam sayısı.

1. $B_0 = 1$ alın. $m = 1, \dots, 2K$ için $B_m$ sayısını @eq:exot-bernoulli ile hesaplayın.
2. $k = 2, \dots, K$ için $4|B_{2k}|/k$ sayısını en sade biçimde bir kesir olarak yazın. Payını $2^{2k-2}(2^{2k-1} - 1)$ ile çarpın.

Çıktı: $bP_8, bP_{12}, \dots, bP_{4K}$ gruplarının mertebeleri.
:::

*Neden doğrudur.* Bernoulli sayıları $x/(e^x - 1) = \sum B_m x^m/m!$ ile tanımlanır. Bunu $e^x - 1 = \sum_{r \geq 1} x^r/r!$ ile çarpın ve iki taraftaki $x^{m+1}$ katsayılarını karşılaştırın. $m \geq 1$ için bu, $\sum_{i=0}^{m} \binom{m+1}{i} B_i = 0$ verir. $i = m$ olan terim $(m+1)B_m$'dir ve buradan @eq:exot-bernoulli eşitliği çıkar. Adım 2, @eq:exot-bp-order eşitliğidir.

Pay için kesin kesirler gerekir: yuvarlanmış bir sayının payı yoktur. Go dilinin `big.Rat` tipi her kesri en sade biçimde tutar.

```go file=examples/G9/spheres/orders.go region=bernoulli
// Bernoulli returns the numbers B_0, B_1, ..., B_top with B_1 = -1/2. They
// come from the rule that binom(m+1, 0) B_0 + ... + binom(m+1, m) B_m = 0 for
// all m >= 1.
func Bernoulli(top int) []*big.Rat {
    b := []*big.Rat{big.NewRat(1, 1)}
    for m := 1; m <= top; m++ {
        sum := new(big.Rat)
        for i, bi := range b {
            c := new(big.Int).Binomial(int64(m+1), int64(i))
            sum.Add(sum, new(big.Rat).Mul(new(big.Rat).SetInt(c), bi))
        }
        b = append(b, sum.Mul(sum, big.NewRat(-1, int64(m+1))))
    }
    return b
}
```

```go file=examples/G9/spheres/orders.go region=orders
// BoundaryOrder returns the order of the group of homotopy spheres of
// dimension 4k-1 that bound a parallelizable manifold, for k >= 2. The
// argument b2k is the Bernoulli number B_2k.
func BoundaryOrder(k int, b2k *big.Rat) *big.Int {
    c := new(big.Rat).Mul(big.NewRat(4, int64(k)), new(big.Rat).Abs(b2k))
    one := big.NewInt(1)
    order := new(big.Int).Lsh(one, uint(2*k-1))
    order.Sub(order, one)
    order.Lsh(order, uint(2*k-2))
    return order.Mul(order, c.Num())
}

// BoundaryOrders returns the orders for k = 2, ..., top. Entry i belongs to
// k = i + 2, and so to the dimension 4i + 7.
func BoundaryOrders(top int) []*big.Int {
    b := Bernoulli(2 * top)
    var list []*big.Int
    for k := 2; k <= top; k++ {
        list = append(list, BoundaryOrder(k, b[2*k]))
    }
    return list
}
```

| $k$ | boyut $4k - 1$ | $2^{2k-2}(2^{2k-1} - 1)$ | $4\lvert B_{2k} \rvert/k$ sayısının payı | $bP_{4k}$ grubunun mertebesi |
| --- | --- | --- | --- | --- |
| 2 | 7 | 28 | 1 | 28 |
| 3 | 11 | 496 | 2 | 992 |
| 4 | 15 | 8128 | 1 | 8128 |
| 5 | 19 | 130816 | 2 | 261632 |
| 6 | 23 | 2096128 | 691 | 1448424448 |
| 7 | 27 | 33550336 | 2 | 67100672 |
| 8 | 31 | 536854528 | 3617 | 1941802827776 |
| 9 | 35 | 8589869056 | 87734 | 753623571759104 |
| 10 | 39 | 137438691328 | 174611 | 23998307331473408 |

İlk dört satır @ex:exot-bp-orders örneğindekilerdir. $k = 6$ için $691$ asal sayısı ortaya çıkar. Bu, $|B_{12}| = \frac{691}{2730}$ sayısının payıdır. Büyük $k$ için mertebe, sabit bir sayının her kuvvetinden daha hızlı büyür, çünkü Bernoulli sayıları da öyle büyür. Daha $39$ boyutunda bile $10^{16}$'dan fazla egzotik küre vardır.

::: check chk:exot-computing
1. @alg:exot-numbers algoritmasını $M_{5,-4}$ için kullanın. İki sonuç birbiriyle uyuşuyor mu?
2. Bütün $W_{h,1-h}$ demetleri için $32$'nin $p - 4\sigma$ sayısını böldüğünü doğrudan gösterin.
3. Bir arkadaşınız @alg:exot-boundary-orders algoritmasının Adım 2'sindeki payı unutuyor. Tablodaki hangi $k$ sayıları için sonuç yine de doğrudur? $k = 3$ için ne bulur?
:::
