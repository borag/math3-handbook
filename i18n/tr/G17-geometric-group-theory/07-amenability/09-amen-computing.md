---
title: Hesaplama
source: content/G17-geometric-group-theory/07-amenability/09-amen-computing.md
source_hash: "2f7723ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$h(G, S)$, $\|A\|$ ve $p_{2n}(1)$ sayılarının üçü de sonsuz bir çizgeye aittir. Bir bilgisayar bu çizgenin sonlu parçalarını ele alabilir. Bu durumda gerçek değerin hangi tarafında kalırız?

::: proposition prop:amen-finite-bounds (Sonlu parçalardan sınırlar)
1. $\lambda_R$, $\|f\| = 1$ olan ve $B(R)$ yuvarının dışında $0$ olan $f$ fonksiyonları için $\langle Af, f \rangle$ ifadesinin en büyük değeri olsun. O zaman $\lambda_R$, $R$ ile birlikte artar ve $\lambda_R \to \|A\|$ olur.
2. $p_{2n}(1)^{1/2n}$ kökleri $n$ ile birlikte artar ve limitleri $\|A\|$'dır.
3. Boş olmayan her sonlu $F$ kümesi $h(G, S) \leq |\partial F| / |F|$ ve $\|A\| \geq 1 - |\partial F| / (|S| \, |F|)$ sınırlarını verir.
:::

::: proof
*1.* Daha büyük bir yuvar daha çok fonksiyona izin verir. Sonlu destekli her $f$, bir yuvarın dışında $0$'dır ve $|\langle Af, f \rangle| \leq \langle A|f|, |f| \rangle$ olur. Kısım 7.6'da gördüğümüz gibi, norm için bu $f$ fonksiyonları yeterlidir. *2.* @thm:amen-return teoreminin ispatında $p_{2n}(1)^{1/2n}$, ilk $n$ oranın geometrik ortalamasıdır ve oranlar artar. *3.* Bu, $h$'nin tanımı ve @eq:amen-indicator eşitsizliğidir.
:::

Demek ki üç yöntemin hepsi $\|A\|$ için bir alt sınır verir. Bir grup amenabl ise bu yöntemler $\|A\|$'nın $1$'e yakın olduğunu gösterebilir. Bir grubun amenabl olmadığını ise hiçbir zaman ispatlamazlar. Bunun için bütün grubu ele alan bir akıl yürütmeye ihtiyacımız vardır, örneğin @thm:amen-two-to-one içindeki gibi bir dönüşüme.

::: algorithm alg:amen-returns (Kesin dönüş sayıları)
Girdi: elemanlar için bir normal biçim, $S$ üreteçleri ve $n$. Çıktı: $k \leq n$ için, uzunluğu $2k$ ve değeri $1$ olan kelimelerin $c_{2k}$ sayısı.

1. $w_0 = \delta_1$ fonksiyonuyla başlayın. Bu fonksiyon, uzunluğu $0$ olan kelimeleri değerlerine göre sayar.
2. $k = 1, \dots, n$ için $w_k(y) = \sum_{s \in S} w_{k-1}(ys^{-1})$ ve $c_{2k} = \sum_x w_k(x)^2$ değerlerini hesaplayın.
:::

Adım 2 doğrudur, çünkü uzunluğu $2k$ ve değeri $1$ olan bir kelime, değeri $x$ olan bir kelime ile değeri $x^{-1}$ olan bir kelimeden oluşur ve her iki türden eşit sayıda kelime vardır. Bu yüzden $2n$'ye kadar olan dönüş sayıları için yalnızca $B(n)$ yuvarına ihtiyacımız vardır.

```go file=examples/G17/amenable/amenable.go region=returns
// Returns gives, for k = 0, ..., n, the number of words of length 2k over
// gens whose product is 1. It needs len(gens)^n < 2^64. The list gens
// contains the inverse of each of its elements.
func Returns[E comparable](one E, gens []E, mul func(g, s E) E, n int) []*big.Int {
    words := map[E]uint64{one: 1} // the number of words of length k that end at x
    counts := []*big.Int{big.NewInt(1)}
    for k := 1; k <= n; k++ {
        next := map[E]uint64{}
        for x, c := range words {
            for _, s := range gens {
                next[mul(x, s)] += c
            }
        }
        words = next
        sum, sq := new(big.Int), new(big.Int)
        for _, c := range words {
            sq.SetUint64(c)
            sum.Add(sum, sq.Mul(sq, sq))
        }
        counts = append(counts, sum)
    }
    return counts
}
```

::: algorithm alg:amen-ratio (Bir ailedeki en küçük oran)
Girdi: boş olmayan sonlu $F_1, \dots, F_m$ kümeleri ve üreteçler. Çıktı: $|\partial F_i| / |F_i|$ oranını en küçük yapan bir $i$ ve kesir olarak bu oran.

1. Her $i$ için, @eq:amen-count içindeki gibi, $x \in F_i$ ve $xs \notin F_i$ olan $(x, s)$ ikililerini sayın.
2. Kesirleri kesin olarak karşılaştırın.
:::

```go file=examples/G17/amenable/amenable.go region=ratio
// Boundary counts the edges of the Cayley graph that leave the finite set f.
func Boundary[E comparable](f map[E]bool, gens []E, mul func(g, s E) E) int {
    edges := 0
    for x := range f {
        for _, s := range gens {
            if !f[mul(x, s)] {
                edges++
            }
        }
    }
    return edges
}

// Least returns the index of a set with the least ratio of boundary to size
// in a family of finite nonempty sets, and this ratio as a fraction.
func Least[E comparable](sets []map[E]bool, gens []E, mul func(g, s E) E) (int, *big.Rat) {
    best, least := -1, new(big.Rat)
    for i, f := range sets {
        r := big.NewRat(int64(Boundary(f, gens, mul)), int64(len(f)))
        if best < 0 || r.Cmp(least) < 0 {
            best, least = i, r
        }
    }
    return best, least
}
```

@ex:amen-lamplighter örneğindeki $F_1, \dots, F_{10}$ kümeleri için program sonuncuyu ve $\frac15$ oranını döndürür. Heisenberg grubunda, $(p, q, r) = z^ry^qx^p$ elemanlarından $0 \leq p, q < n$ ve $0 \leq r < n^2$ koşullarını sağlayanların oluşturduğu kutuyu alın. $x^{\pm 1}$ üreteçleri $p$'yi değiştirir ve bu yönlerde $2n^3$ ayrıt kutudan çıkar. $y$ üreteci $q$'yu $q + 1$ yapar, $r$'yi de $r + p$ yapar. Bu üreteç, $q = n - 1$ olan $n^3$ elemandan ve başka $(n - 1) \sum_p p = \frac12n(n - 1)^2$ elemandan kutunun dışına çıkar. $y^{-1}$ ile kutunun öbür tarafından aynı sayıda ayrıt sayarız. Hepsi birlikte şunu verir:
$$ \frac{|\partial F|}{|F|} = \frac{4n^3 + n(n - 1)^2}{n^4} < \frac5n . $$ {#eq:amen-heisenberg}
$n = 10$ için bu, $4810$ ayrıt ve $10\,000$ eleman demektir. Aşağıdaki tabloda @alg:amen-returns ile bulunan kökler ve yuvar üzerinde $f \mapsto \frac12(f + Af)$ yinelemesiyle bulunan $\lambda_R$ sınırları vardır.

| $\lVert A \rVert$ için alt sınır | $\mathbb{Z}^2$ | Heisenberg | $L_2$ | $F_2$ |
| --- | --- | --- | --- | --- |
| $p_{10}(1)$ için kök | 0.7555 | 0.6793 | 0.7565 | 0.6726 |
| $p_{20}(1)$ için kök | 0.8406 | 0.7672 | 0.8218 | 0.7336 |
| $p_{40}(1)$ için kök | 0.9014 | 0.8460 | 0.8741 | 0.7798 |
| $\lambda_5$ | | 0.8623 | | 0.7958 |
| $\lambda_{10}$ | | 0.9604 | | 0.8404 |
| $\lVert A \rVert$ | 1 | 1 | 1 | 0.8660 |

Aynı yarıçap için yuvar, köklerden daha iyi bir sınır verir, çünkü en iyi $f$ bu yuvar için seçilir. $40$ adımdan sonra Heisenberg grubunun kökü hâlâ $\frac{\sqrt3}{2}$ değerinin altındadır, yani bu sayı serbest grubun normunu bile dışlamaz. $\lambda_{10}$ sınırı ise dışlar.

::: pitfall
Bir grubun bağıntıları uzun olabilir. Heisenberg grubu ilk üç dönüş sayısı için, $F_2$ gibi, $4$, $28$ ve $232$ verir, çünkü $ss^{-1} = 1$ bağıntısının sonucu olmayan en kısa bağıntısının uzunluğu $8$'dir. Küçük yuvarlar bir grubun amenabl olup olmadığını belirlemez.
:::

::: check chk:amen-computing
1. $\lambda_{10} = 0.9604$ değeri, @thm:amen-cheeger gereğince Heisenberg grubunun $h$ sabiti için hangi sınırı verir? $n = 10$ olan kutu daha mı iyidir?
2. $\mathbb{Z}$ için $c_2$ ve $c_4$ değerlerini @alg:amen-returns ile elle hesaplayın.
3. Bir program bir grup için $p_{2n}(1)^{1/2n} = 0.97$ buluyor. Bu grup amenabl olmayan bir grup olabilir mi?
:::
