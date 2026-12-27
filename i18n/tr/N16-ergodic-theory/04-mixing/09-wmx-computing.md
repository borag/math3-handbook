---
title: "Korelasyonları hesaplama"
source: content/N16-ergodic-theory/04-mixing/09-wmx-computing.md
source_hash: "8d5b2f3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazı korelasyonlar kesin sonlu toplamlardır: @eq:wmx-markov-correlation içinde bir matrisin kuvvetleri, @ex:wmx-cat örneğinde dalgalar. Chacon dönüşümü ve her $n$ anı için sonlu bir kelime, $B = [0, \frac23)$'ün korelasyonunu kesin olarak verir.

$n \ge 1$ olsun ve $h_k \ge n$ olan bir $k$ kulesi seçin. $x$, bu kulenin $i$ katında olsun. $i + n < h_k$ ise $T^n x$, $i + n$ katındadır. Değilse $x$ tepeden bir kez geçer. @ex:wmx-chacon gereğince katın bir yarısı orada ara kata rastlamaz ve $i + n - h_k$ katına gelir; öbür yarısı bir ara kata rastlar ve bunun altındaki yere gelir.

::: algorithm alg:wmx-correlation (Korelasyonlar, kesin olarak ve örneklemlerle)
Girdi: bir $n \ge 1$ anı. Örneklem için ayrıca sonlu bir nokta kümesi üzerinde kesin olan bir $T$ dönüşümü, bir $A$ kümesi, bir $N$ sayısı ve rastgele sayılar.

1. Kesin, Chacon dönüşümü için: $B_0, B_1, \dots$ kelimelerini, uzunluğu $h_k \ge n$ olan ilk $B_k$'ye kadar kurun. $p = 0$ olsun.
2. $B_k(i) = 0$ olan her $i$ için $i + n$ yerine bakın. Bu yer $B_k$'nin içindeyse ve sembolü $0$ ise $p$'ye $2$ ekleyin. Dışındaysa $B_k$'nin $i + n - h_k$ ve $i + n - h_k - 1$ yerlerindeki her $0$ sembolü için $1$ ekleyin; $-1$ yeri bir ara kat sayılır.
3. $p / 3^{k+1}$ kesrini çıktı olarak verin.
4. Örneklem, herhangi bir sistem için: $N$ rastgele $x$ noktası seçin ve bunlardan $x \in A$ ve $T^n x \in A$ olanların $\hat p$ oranını, $\sqrt{\hat p (1 - \hat p) / N}$ standart hatasıyla çıktı olarak verin.
:::

Payda $w_k = 2 / 3^{k+1}$'den gelir.

```go file=examples/N16/mixing/mixing.go region=chacon-correlation
// Correlation returns p and q such that the set of the x with x and T^n x in
// [0, 2/3) has the measure p/q, where T is Chacon's map.
func Correlation(n int) (p, q int) {
    k := 0
    for len(Word(k)) < n {
        k++
    }
    w := Word(k)
    h := len(w)
    for i, s := range w {
        j := i + n
        switch {
        case s == 1:
        case j < h:
            p += 2 * int(1-w[j])
        case j == h:
            p += int(1 - w[0])
        default:
            p += int(1-w[j-h]) + int(1-w[j-h-1])
        }
    }
    return p, int(math.Round(math.Pow(3, float64(k+1))))
}
```

Sonuç her $n$ için kesindir (@fig:wmx-correlations, sağda). Yüksekliklerde $\frac49 = 0.4444$'e uzaklık $\frac1{18}$'e yakınsar. $3$'ün $9, 27, 81, 243, 729$ kuvvetlerinde bu uzaklık, $13, 40, 121, 364, 1093$ yüksekliklerindekinden daha büyüktür:

| $n$ | $1$ | $3$ | $4$ | $9$ | $13$ | $27$ | $40$ | $729$ | $1093$ | $1095$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $m(B \cap T^{-n}B)$ | 0.3333 | 0.4444 | 0.4444 | 0.5185 | 0.4815 | 0.5432 | 0.4938 | 0.5551 | 0.4998 | 0.3890 |

$1 \le n \le 2000$ için en büyük değer, $n = 729$'da $\frac{1214}{2187}$'dir. Ama uzaklığın büyük olduğu anlar seyrektir. $\frac49$'a uzaklığın $n < N$ üzerinden ortalaması $N = 10$, $100$ ve $1000$ için $0.0519$, $0.0257$ ve $0.0164$'tür. @eq:wmx-weak gereğince $0$'a yakınsar.

Kedi dönüşümü ve bir $A$ diski için rastgele noktalardan bir örneklem alırız. Noktaların koordinatları $a / 2^{64}$'tür. Program, $2^{64}$ modülünde $a$ tam sayılarıyla hesaplar, dolayısıyla yörünge kesindir. Merkezi $(\frac12, \frac12)$ ve yarıçapı $0.3$ olan disk ve $N = 10^6$ nokta için şunu elde ederiz:

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $6$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\hat p$ | 0.2826 | 0.0000 | 0.0893 | 0.0743 | 0.0786 | 0.0798 | 0.0801 |
| standart hata | 0.0005 | 0.0000 | 0.0003 | 0.0003 | 0.0003 | 0.0003 | 0.0003 |

Çarpım $m(A)^2 = 0.0799$'dur. Bir adımdan sonra diskin hiçbir noktası diskte değildir ve $n = 6$'dan itibaren değerler çarpımdan en çok bir standart hata uzaktadır.

Bir örneklem bir limitin var olduğunu ispatlayamaz.

## Şimdiye kadarki sistemler

| Sistem | Ergodik | Zayıf karıştırıcı | Karıştırıcı |
| --- | --- | --- | --- |
| irrasyonel bir $\alpha$ kadar dönme | evet, @thm:mps-rotation | hayır, @ex:wmx-rotation-square | hayır |
| ikiye katlama dönüşümü | evet | evet | evet, @thm:wmx-mixing-examples |
| Bernoulli kaydırması | evet | evet | evet, @thm:wmx-mixing-examples |
| kedi dönüşümü | evet, @thm:wmx-toral | evet | evet, @thm:wmx-mixing-examples |
| Chacon dönüşümü | evet | evet, @thm:wmx-chacon | hayır |

::: check chk:wmx-computing
1. Chacon dönüşümü için $m(B \cap T^{-2}B)$'yi @alg:wmx-correlation ve $k = 1$ ile hesaplayın.
2. Herhangi bir $\hat p$ için standart hatanın en çok $10^{-4}$ olması için bir örneklemin kaç noktası olmalıdır?
:::
