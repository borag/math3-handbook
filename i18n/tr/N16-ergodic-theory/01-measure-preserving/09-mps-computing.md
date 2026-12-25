---
title: "Sistemlerle hesap"
source: content/N16-ergodic-theory/01-measure-preserving/09-mps-computing.md
source_hash: "0322cd18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:mps-tenth içindeki program kesin kesirlere ihtiyaç duyar. Tek sayı olan bir $q$ paydasını sabit tutarız. $2 \cdot \frac aq \bmod 1 = \frac{2a \bmod q}{q}$ olduğundan yörünge, paydası bu olan kesirler arasında kalır ve her adım kesindir.

::: algorithm alg:mps-exact-orbit (İkiye katlama dönüşümünün kesin yörüngeleri)
Girdi: bir $x \in [0, 1)$ noktası, bir $N$ uzunluğu ve büyük bir $q < 2^{63}$ tek sayısı.

1. $a$, $qx$'e en yakın tam sayının $q$ modülünde indirgenmişi olsun.
2. $\frac aq$'yu çıktı olarak verin. $a$'nın yerine $2a$ koyun ve sonuç en az $q$ ise $q$'yu çıkarın.
3. $N$ nokta olana kadar adım 2'yi tekrarlayın.
:::

```go file=examples/N16/systems/systems.go region=exact-orbit
// ExactOrbit returns n points of the orbit of a/q under x -> 2x mod 1.
// It returns the numerators. It needs a < q < 1<<63.
func ExactOrbit(a, q uint64, n int) []uint64 {
    orbit := make([]uint64, n)
    for i := range orbit {
        orbit[i] = a
        a *= 2
        if a >= q {
            a -= q
        }
    }
    return orbit
}
```

Çıktı, $x$'e uzaklığı en çok $\frac{1}{2q}$ olan bir noktanın kesin yörüngesidir. $n$ adım sonra $x$'in yörüngesine uzaklık $\frac{2^n}{2q}$ olabilir, dolayısıyla $q \approx 2^{62}$ için iki yörünge yaklaşık $60$ adım sonra birbirinden ayrılır. Ama $a \ne 0$ için yörünge $0$'da bitmez. Periyodiktir ve $a$ ile $q$'nun ortak çarpanı yoksa periyodu $2$'nin $q$ modülündeki mertebesidir.

$p$ asal olmak üzere bir $q = 2p + 1$ asalı alın. @thm:fermat-little gereğince mertebe $2p$'yi böler ve $q > 3$ ise $1$ ya da $2$ değildir. Demek ki en az $p$'dir. $q = 2^{62} - 10565 = 4611686018427377339$ sayısı böyle bir asaldır ve periyot $2 \cdot 10^{18}$'den büyüktür. $x = 0.1$ için ilk $10^6$ noktanın $[0, 1)$'in dört çeyreğindeki oranları $0.2504$, $0.2500$, $0.2500$ ve $0.2496$'dır.

::: pitfall pit:mps-modulus (Periyodu kısa olan büyük bir asal)
$q = 2^{61} - 1$ sayısı da büyük bir asaldır. Ama $2^{61} \equiv 1 \pmod q$'dur, dolayısıyla her yörüngenin $61$'i bölen bir periyodu vardır.
:::

## Ulam yöntemi

$[0, 1)$'in bir $T$ dönüşümünün değişmez yoğunluğunu istiyoruz ve $\mathcal{L}\rho = \rho$ denklemini çözemiyoruz. $T$'nin yerine küçük aralıklar üzerinde bir Markov zinciri koyun. **Ulam yöntemi** (Ulam's method), $[0, 1)$'i eşit uzunlukta $n$ hücreye, $I_1, \dots, I_n$'ye böler ve kütleyi hücreden hücreye şu oranlarla taşır:
$$ P_{ij} = \frac{m(I_i \cap T^{-1}I_j)}{m(I_i)} . $$ {#eq:mps-ulam}

::: algorithm alg:mps-ulam (Ulam yöntemi)
Girdi: $T$ dönüşümü, hücrelerin $n$ sayısı ve adımların sayısı.

1. @eq:mps-ulam ile verilen $P$ stokastik matrisini hesaplayın.
2. $p = (\frac1n, \dots, \frac1n)$ kütleleriyle başlayın ve her adımda $p$'nin yerine $pP$ koyun.
3. $I_j$ üzerinde değeri $n p_j$ olan yoğunluğu çıktı olarak verin.
:::

$g$ her hücre üzerinde sabitse ve kütleleri $p_i$ ise $pP$, $\mathcal{L}g$'nin hücrelerdeki kütlelerini verir. Demek ki bir adım $\mathcal{L}$'yi uygular, sonra her hücre üzerinde ortalama alır. $x \mapsto \beta x \bmod 1$ için $I_i$ hücresi, uzunluğu $\beta$ hücre olan bir aralığa gider ve matrisin saklanması gerekmez.

```go file=examples/N16/systems/systems.go region=ulam
// Ulam returns the density of Ulam's method for x -> beta*x mod 1 on n cells.
func Ulam(beta float64, n, steps int) []float64 {
    p := make([]float64, n)
    for i := range p {
        p[i] = 1 / float64(n)
    }
    for ; steps > 0; steps-- {
        next := make([]float64, n)
        for i, mass := range p {
            u, v := beta*float64(i), beta*float64(i+1)
            for j := math.Floor(u); j < v; j++ {
                part := math.Min(v, j+1) - math.Max(u, j)
                next[int(j)%n] += mass * part / beta
            }
        }
        p = next
    }
    for i := range p {
        p[i] *= float64(n)
    }
    return p
}
```

Altın dönüşüm için kesin yoğunluk @eq:mps-golden ile verilir. $200$ adımdan sonra programın ona $L^1$'deki uzaklıkları şunlardır (@fig:mps-ulam):

| Hücre | 16 | 64 | 256 | 1024 |
| --- | --- | --- | --- | --- |
| Hata | 0.0297 | 0.0247 | 0.0058 | 0.0013 |

::: figure fig:mps-ulam {fig=n16-mps-ulam width=1.0}
$16$, $64$ ve $256$ hücreyle altın dönüşüm için Ulam yöntemi (düz çizgi) ve kesin yoğunluk (kesikli). En büyük hatalar $\frac1\varphi$ sıçramasında ve onu içeren hücrenin görüntülerindedir.
:::

Hatalar küçülür, ama düzenli bir hızla değil, çünkü $\frac1\varphi$'deki sıçrama her seferinde hücresinin farklı bir yerindedir. Li, yöntemin $\lvert T' \rvert > 2$ olan ve tek bir değişmez yoğunluğu olan parça parça pürüzsüz dönüşümler için yakınsadığını ispatladı [@li1976]; ispatı @exr:mps-ulam-converges verir. Altın dönüşümün eğimi $1.618\ldots$'dir, dolayısıyla bu teorem onu olduğu hâliyle kapsamaz.

::: check chk:mps-computing
1. $\frac{1}{23}$'ün yörüngesi nedir ve periyodu kaçtır? Burada $23 = 2 \cdot 11 + 1$'dir.
2. İkiye katlama dönüşümü ve $n = 4$ için @eq:mps-ulam ile verilen $P$ matrisini hesaplayın. Hangi dağılım durağandır?
3. Kesin yörünge programı neden $q < 2^{63}$ gerektirir?
:::
