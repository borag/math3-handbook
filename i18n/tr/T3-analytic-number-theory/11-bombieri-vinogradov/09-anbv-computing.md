---
title: "Hataları hesaplamak"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/09-anbv-computing.md
source_hash: "e3ac626c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün tabloları, bütün $q \le Q$ modülleri için bütün sınıfların hatalarını gerektirir. Asalların üzerinden bir kez geçmek yeter.

## Bütün sınıflar bir arada

::: algorithm alg:anbv-error-table (Bütün modüller için hatalar)
**Girdi:** $x$ ve $Q$ sınırları.

1. Her $q \le Q$ için, $q$ modülündeki her sınıfa bir tane olmak üzere, hepsi 0 olan $q$ sayaç kurun.
2. Her $p \le x$ asalı ve her $q \le Q$ için, $q$'nun $p \bmod q$ sınıfının sayacına 1 ekleyin.
3. Her $q \le Q$ için $s = \frac{\operatorname{li}(x)}{\varphi(q)}$ payını hesaplayın. $q$ ile aralarında asal her $a$ sınıfı için $e_a$, onun sayacı eksi $s$ olsun. $\max_a |e_a|$, $\sum_a e_a$ ve $\sum_a e_a^2$ sayılarını bulun.

**Çıktı:** her $q \le Q$ için bu üç sayı.
:::

İş $Q \, \pi(x)$ bölmedir ve bellek $\frac{Q(Q + 1)}{2}$ sayaç tutar. $Q = 3200$ için bunlar 5 milyondur. Program, 2. adımdaki iki döngünün yerlerini değiştirir. Asalları saklar ve $q$'leri birbiri ardına ele alır, dolayısıyla yalnızca tek bir modülün sayaçlarına gereksinimi vardır. Asallar için 1 yerine asal kuvvetleri için $\Lambda(n)$ ağırlıkları kullanılınca aynı fonksiyon, $\psi$'nin hatalarını verir.

```go file=examples/T3/average/errors.go region=table
// Errors returns the rows of the moduli q = 0, ..., Q. The row 0 is empty.
func Errors(s Sequence, Q int) []Row {
    rows := make([]Row, Q+1)
    for q := 1; q <= Q; q++ {
        sum := make([]float64, q)
        for i, n := range s.N {
            sum[n%uint32(q)] += s.Weight[i]
        }
        share := s.Main / float64(characters.Phi(q))
        for a := 1; a <= q; a++ {
            if characters.GCD(a, q) > 1 {
                continue
            }
            e := sum[a%q] - share
            if math.Abs(e) > rows[q].Largest {
                rows[q].Largest, rows[q].Class = math.Abs(e), a
            }
            rows[q].Total += e
            rows[q].Squares += e * e
        }
    }
    return rows
}
```

$\sum_a e_a$ sayısı programın bir testidir. @sec:anbv-opening kısmındaki kontrole göre bu sayı $q \le x$ için $\pi(x) - \operatorname{li}(x) - \omega(q)$'dur.

## Ölçülen düzey

@fig:anbv-sum, en büyük hataların toplamını $Q$'nun fonksiyonu olarak gösteriyor. Bu toplam $\pi(x)$'in verilen bir payına nerede ulaşır? $Q_s$, toplamın en çok $s \, \pi(x)$ olduğu en büyük $Q$ olsun. $\frac{\log Q_s}{\log x}$ sayısı, bu $x$ ve $s$ için ölçülen bir düzeydir.

::: figure fig:anbv-sum {fig=t3-anbv-sum width=0.85}
$q \le Q$ için en büyük hataların toplamı bölü $\pi(x)$. Düz: $x = 10^6$. Kesikli: $x = 10^5$. Noktalı: $x = 10^4$. Yatay doğru $0.1$ payıdır.
:::

| $x$ | $s = 0.05$ için $Q_s$ | $\frac{\log Q_s}{\log x}$ | $s = 0.1$ için $Q_s$ | $\frac{\log Q_s}{\log x}$ | $s = 0.2$ için $Q_s$ | $\frac{\log Q_s}{\log x}$ |
| --- | --- | --- | --- | --- | --- | --- |
| $10^4$ | 4 | 0.151 | 10 | 0.250 | 28 | 0.362 |
| $10^5$ | 22 | 0.268 | 54 | 0.346 | 125 | 0.419 |
| $10^6$ | 79 | 0.316 | 198 | 0.383 | 482 | 0.447 |
| $10^7$ | 362 | 0.366 | 883 | 0.421 | 2218 | 0.478 |
| $10^8$ | 1634 | 0.402 | 4190 | 0.453 | 11 224 | 0.506 |

Ölçülen düzey $x$ ile büyür. Toplam, rastgele hatalarda olduğu gibi, logaritma çarpanları farkıyla $\sqrt{xQ}$ büyüklüğündeyse, $Q_s$ yaklaşık olarak $x$ bölü $\log x$'in bir kuvvetidir ve ölçülen düzey 1'e yakınsar. $x = 10^8$ ve $s = 0.2$ için daha şimdiden $\frac12$'nin üstündedir. Hiçbir tablo bir düzeyi ispatlayamaz, çünkü düzey $x \to \infty$ üzerine bir önermedir.

Son iki satır uzun çalıştırmalardır. `examples` klasöründeki `go test -v ./T3/average -run TestLevel -args -level 10000000` komutu yaklaşık bir dakikalık işlemci süresi alır. Son satır için `go test -v -timeout 3h ./T3/average -run TestLevel -args -level 100000000 -upto 11500` gerekir; bu, yaklaşık 11 dakikalık işlemci süresi alır.

## Bölenler üzerinden toplam

::: algorithm alg:anbv-titchmarsh-sum ($p - 1$'in bölen sayılarının toplamı)
**Girdi:** bir $x$ sınırı.

1. Bütün $n \le x$ için $\tau(n)$'yi, $\sqrt x$'e kadar olan asalları bölerek çıkaran bir elekle, bloklar hâlinde hesaplayın.
2. $n$ artarken $\tau(n - 1)$'i saklayın. $\tau(n) = 2$ ise $n$ bir asaldır ve toplama $\tau(n - 1)$'i ekleriz.

**Çıktı:** $\sum_{p \le x} \tau(p - 1)$.
:::

```go file=examples/T3/average/shifted.go region=titchmarsh
// ShiftedDivisors returns the sum of τ(p-1) over the primes p <= x.
func ShiftedDivisors(x int) int {
    sum, before := 0, 0 // before is τ(n-1)
    arith.Blocks(x, 1<<16, func(b *arith.Block) {
        for _, tau := range b.Tau {
            if tau == 2 {
                sum += before
            }
            before = tau
        }
    })
    return sum
}
```

İş $O(x \log\log x)$'tir. `before` değişkeni değerini bir bloktan sıradakine taşır. $x = 20$ için sonuç, @sec:anbv-titchmarsh kısmındaki gibi 31'dir.

::: check chk:anbv-computing
1. @alg:anbv-error-table, $x = 10^6$ ve $Q = 1000$ için kaç bölme yapar?
2. $p$'nin $q$ modülündeki sınıfı, $p \mid q$ asalları dışında $q$ ile aralarında asaldır. Program bu asallarla ne yapar?
:::
