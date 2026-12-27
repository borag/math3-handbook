---
title: "Daha ince ızgaralarda yollar"
source: content/P4-stochastic-processes/10-brownian-construction/01-bmc-opening.md
source_hash: "d0a761e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Brown hareketinin sonlu boyutlu dağılımları basittir: $B_0 = 0$'dır ve ayrık aralıklar üzerindeki artımlar bağımsızdır, dağılımları da $N(0, t - s)$'dir (@prop:brown-increments). Dolayısıyla bir ızgara üzerindeki bir yol, her adım için tek bir normal değişken gerektirir.

::: algorithm alg:bmc-random-walk (Bir ızgara üzerinde bir Brown yolu) {lean="none: this library has only the covariances, not the joint law"}
$k/n$'deki değer, dağılımı $N(0, 1/n)$ olan $k$ bağımsız adımın toplamıdır. Sonucun ortak dağılımı tam olarak $(B_0, B_{1/n}, \ldots, B_1)$'inkidir.

```go file=examples/P4/brownian/brownian.go region=walk
// WalkPath returns a Brownian path at the times k/n for k = 0, ..., n. The
// steps are independent with the law N(0, 1/n).
func WalkPath(rng *rand.Rand, n int) []float64 {
    b := make([]float64, n+1)
    for k := 1; k <= n; k++ {
        b[k] = b[k-1] + rng.NormFloat64()/math.Sqrt(float64(n))
    }
    return b
}
```
:::

Bu program ızgara anlarında hiçbir hata yapmaz, ama aralarındaki anlar hakkında hiçbir şey söylemez. Bu yüzden şunu sorarız: sonlu boyutlu dağılımları Brown hareketininkiler olan bir sürecin yolları sürekli midir?

@fig:bmc-opening içindeki resim biraz umut verir. Komşular arasındaki en büyük adım, $16$ adımlı ızgarada $0.723$, $256$ adımla $0.153$ ve $65\,536$ adımla $0.0179$'dur. $2^{-n}$ süresi boyunca bir adımın standart sapması $2^{-n/2}$'dir ve $2^n$ adımın en büyüğü bundan $\sqrt n$ mertebesinde bir çarpanla daha büyüktür. İki etki birlikte yine de $0$'a yakınsar.

Çabuk bir cevabın karşısında iki olgu durur. Birincisi, yolun sayılamaz sayıda anı vardır ve bir ızgara bunlardan sonlu sayıda an görür. Kısım 1.6, $\mathbb{R}^{[0, \infty)}$ üzerindeki çarpım σ-cebirinin bir olayının sayılabilir sayıda andaki değerlerle belirlendiğini gösterdi (@thm:kext-countable-coordinates). Dolayısıyla sürekli yolların kümesi orada bir olay değildir ve Bölüm 1'in süreci, bunun olasılığını sormamıza bile izin vermez (@prop:kext-continuous-not-measurable).

İkincisi, sonlu boyutlu dağılımlar bu soruyu karara bağlamaz. $U$, $[0, 1]$ üzerinde düzgün ve bir $B$ Brown hareketinden bağımsızsa $B_t + \mathbf{1}_{\{t = U\}}$'nun sonlu boyutlu dağılımları $B$'ninkilerle aynıdır, ama yollarının bir sıçraması vardır. Dolayısıyla şundan fazlasını umamayız: aynı olasılık uzayı üzerindeki en az bir sürecin yolları süreklidir ve bu süreç, sabit tutulan her bir anda, $1$ olasılıkla verilen sürece eşittir.

P3, Lévy'nin orta noktalarıyla bir cevap verdi (@thm:brown-levy-construction). O inşa, Gauss dağılımlarının özel biçimini kullanır. Bu bölümde artımlar üzerine, herhangi bir süreç için işleyen bir koşul ararız. @fig:bmc-map içindeki resim yolu gösterir.

::: figure fig:bmc-map {fig=p4-bmc-map width=1.0}
Bölümün planı. Kolmogorov-Chentsov teoremi merkezdir. Brown hareketi ondan Kısım 10.4'te, onsuz ise Kısım 10.6'da Wiener serisinden elde edilir.
:::

::: check chk:bmc-opening
1. $2^{-16}$ süresi boyunca bir adımın standart sapması nedir? Bunu metindeki $65\,536$ adımın en büyüğüyle karşılaştırın.
2. Bir yol $k/n$ anlarında hesaplanıyor ve doğru parçalarıyla birleştiriliyor. Birleştirilmiş yol bir Brown hareketi midir? Bir adımın içindeki artımlarına bakın.
3. $\{B_q = 0 \text{, bütün rasyonel } q \in [0, 1] \text{ için}\}$ olayı çarpım σ-cebirine neden aittir ve $\{B_t = 0 \text{, bütün } t \in [0, 1] \text{ için}\}$ olayı neden ait değildir?
:::
