---
title: "Ortalamaları hesaplamak"
source: content/T3-analytic-number-theory/01-dirichlet-series/09-ands-computing.md
source_hash: "eb64801c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün tabloları, $10^6$'ya kadar bütün $n$'ler için $\mu$, $\Lambda$ ve $\tau$'yu gerektirir. [[sieve-of-eratosthenes|Eratosthenes eleği]] bir $p$ asalı alır ve onun katlarını dolaşır. Bütün aralığın bir tablosu $x$ büyüklüğünde bellek ister, bu yüzden aralığı bloklara keser ve bir seferde bir bloğu ele alırız.

## Bloklar hâlinde bir elek

100'den 106'ya kadar olan bloğu alın. $\sqrt{106}$'ya kadar olan asallar 2, 3, 5 ve 7'dir. Her sayıyı bu asallara olabildiğince çok kez böler ve üsleri not ederiz. Geriye kalan 1 ya da bir asaldır, çünkü $\sqrt{106}$'nın üstündeki iki asalın çarpımı 106'dan büyüktür.

| $n$ | 100 | 101 | 102 | 103 | 104 | 105 | 106 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| geri kalan | 1 | 101 | 17 | 103 | 13 | 1 | 53 |
| $\tau(n)$ | 9 | 2 | 8 | 2 | 8 | 8 | 4 |
| $\mu(n)$ | 0 | $-1$ | $-1$ | $-1$ | 0 | $-1$ | 1 |

::: algorithm alg:ands-segmented-sieve (Bir blokta aritmetik fonksiyonlar için elek)
**Girdi:** bir $[u, v]$ bloğu ve $\sqrt v$'ye kadar olan asallar.

1. $u \le n \le v$ için $\operatorname{rest}(n) = n$, $\mu(n) = 1$, $\tau(n) = 1$ koyun
2. her $p \le \sqrt v$ asalı ve $p$'nin bloktaki her $n$ katı için
   | $\operatorname{rest}(n)$'yi $p$'ye olabildiğince çok kez, $e$ kez, bölün
   | $\tau(n)$'yi $e + 1$ ile, $\mu(n)$'yi de $e = 1$ ise $-1$ ile, $e \ge 2$ ise 0 ile çarpın
3. $q = \operatorname{rest}(n) > 1$ olan her $n$ için $q^1$ çarpanını aynı biçimde kullanın

**Çıktı:** $\mu$ ve $\tau$'nun blok üzerindeki değerleri. Program $n$'nin asallarını da sayar. Yalnız bir $p$ asalı varsa $\Lambda(n) = \log p$, aksi hâlde $\Lambda(n) = 0$'dır.
:::

```go file=examples/T3/arith/sieve.go region=block
// SieveBlock returns the block of lo..hi, for 1 <= lo <= hi. The list primes
// must contain every prime up to the square root of hi, in increasing order.
func SieveBlock(lo, hi int, primes []int) *Block {
    b := newBlock(lo, hi)
    rest := make([]int, hi-lo+1) // the part of n that is not factored yet
    for i := range rest {
        rest[i] = lo + i
    }
    for _, p := range primes {
        if p*p > hi {
            break
        }
        for n := (lo + p - 1) / p * p; n <= hi; n += p {
            i, e := n-lo, 0
            for rest[i]%p == 0 {
                rest[i], e = rest[i]/p, e+1
            }
            b.multiply(i, p, e)
        }
    }
    for i, q := range rest {
        if q > 1 { // one prime factor above the square root of hi
            b.multiply(i, q, 1)
        }
    }
    return b
}
```

Uzunluğu $L$ olan bir blok için 2. adımın dolaştığı katların sayısı en çok $\sum_{p \le \sqrt v} (\frac Lp + 1)$'dir. @thm:ands-mertens gereğince bu $L \log \log v + O(L + \sqrt v)$'dir. $L$ yaklaşık $\sqrt x$ iken bütün bloklar için yapılan iş $O(x \log \log x)$, bellek ise $O(\sqrt x)$'tir.

Bu programla, $M(x) = \sum_{n \le x} \mu(n)$ olmak üzere, $M(10^6) = 212$ buluruz. $\mu(n)$'nin işaretleri bir para atışından gelseydi, büyüklüğü $\sqrt{607\,926} = 780$ olan bir toplam beklerdik. $M(x)$'in genel olarak ne kadar küçük olduğu, Riemann hipotezinin biçimlerinden biridir (Bölüm 12).

## Mertens sabiti

@eq:ands-mertens-constant formülü kesindir, ama serisi yavaştır. $10^6$'ya kadar olan asallar yaklaşık $3.4 \cdot 10^{-8}$'lik bir hata bırakır. $\zeta$'nın tam sayılardaki değerleriyle çok daha iyisini yapabiliriz.

::: proposition prop:ands-mertens-series (B için hızlı bir seri)
$$ B = \gamma + \sum_{k = 2}^\infty \frac{\mu(k)}{k} \log \zeta(k) . $$ {#eq:ands-mertens-series}
Daha genel olarak $y \ge 1$ ve $\zeta_y(k) = \zeta(k) \prod_{p \le y} (1 - p^{-k})$ olsun. O zaman
$$ B = \gamma + \sum_{p \le y} \Big( \log \Big( 1 - \frac1p \Big) + \frac1p \Big) + \sum_{k = 2}^\infty \frac{\mu(k)}{k} \log \zeta_y(k) . $$ {#eq:ands-mertens-series-y}
:::

::: proof
Birinci formül, ikincinin $y = 1$ durumudur. $k \ge 2$ için $S(k) = \sum_{p > y} p^{-k}$ olsun. $\zeta_y(k)$'nin Euler çarpımında yalnızca $p > y$ asalları vardır, dolayısıyla, @eq:ands-log-zeta eşitliğindeki gibi, $\log \zeta_y(k) = \sum_{m \ge 1} \frac{S(mk)}{m}$'dir. O zaman
$$ \sum_{k = 2}^\infty \frac{\mu(k)}{k} \log \zeta_y(k) = \sum_{k = 2}^\infty \sum_{m = 1}^\infty \frac{\mu(k)}{mk}\, S(mk) = \sum_{n = 2}^\infty \frac{S(n)}{n} \sum_{k \mid n,\ k \ge 2} \mu(k) = -\sum_{n = 2}^\infty \frac{S(n)}{n} . $$
Son adım geçerlidir, çünkü $n \ge 2$'nin bütün bölenleri üzerinden $\mu(k)$'nin toplamı 0'dır ve $k = 1$ böleni 1 verir. Sırayı değiştirebiliriz, çünkü çift toplam mutlak yakınsar: $S(n) \le \zeta(n) - 1 \le 3 \cdot 2^{-n}$'dir ve $n$'nin en çok $n$ böleni vardır. Öte yandan
$$ \sum_{p > y} \Big( \log \Big( 1 - \frac1p \Big) + \frac1p \Big) = -\sum_{p > y} \sum_{n \ge 2} \frac{1}{n p^n} = -\sum_{n = 2}^\infty \frac{S(n)}{n} , $$
olur ve bu çift toplamın bütün terimleri aynı işaretlidir. Demek ki toplamlar eşittir ve @eq:ands-mertens-constant iddiayı verir.
:::

Burada $\zeta(n) - 1 \le 2^{-n} + \int_2^\infty t^{-n}\, dt = 2^{-n} \big( 1 + \frac{2}{n - 1} \big)$'dir. $y = 1$ ile, $k = 7$'ye kadar olan terimler $0.5772 - 0.2489 - 0.0613 - 0.0073 + 0.0029 - 0.0012 = 0.2614$ verir. Hata yaklaşık $5 \cdot 10^{-5}$'tir. Terimler $2^{-k}$ gibi azalır. 2, 3, 5 ve 7 asalları dışarı alınınca $11^{-k}$ gibi azalırlar.

::: algorithm alg:ands-mertens-constant (Mertens sabiti)
**Girdi:** asallar için bir $y$ sınırı, bir son $K$ indisi ve toplamlar için bir $n$ uzunluğu.

1. $\gamma$ için bir değer olan $b = \sum_{m \le n} \frac1m - \log(n + \frac12)$'yi koyun
2. her $p \le y$ asalı için $b$'ye $\log(1 - \frac1p) + \frac1p$ ekleyin
3. $\mu(k) \ne 0$ olan $k = 2, \dots, K$ için
   | $z = \big( \sum_{m \le n} m^{-k} + \int_{n + 1/2}^\infty t^{-k}\, dt \big) \prod_{p \le y} (1 - p^{-k})$'yi hesaplayın
   | $b$'ye $\frac{\mu(k)}{k} \log z$ ekleyin

**Çıktı:** $B$ için bir değer olan $b$.
:::

1\. adımda $\frac1t$ fonksiyonu dışbükeydir, dolayısıyla $\frac1m < \int_{m - 1/2}^{m + 1/2} \frac{dt}{t}$'dir ve değer $\gamma$'nın üstündedir. Fark en çok $\frac{1}{24 n^2}$'dir. $n = 10^5$, $y = 10$ ve $K = 10$ için programın hatası $4.5 \cdot 10^{-12}$'dir ve bunun hemen hemen tümü 1. adımdan gelir. Demek ki $B = 0.2614972128\ldots$

::: check chk:ands-computing
1. Blok eleğini $n = 120, 121, 122$ için elle kullanın. Hangi asallara ihtiyacınız vardır?
2. Program neden $\operatorname{rest}(n)$'yi böler ve yalnızca $p$'nin $n$'yi böldüğünü not etmekle yetinmez?
3. $\gamma$ kesinse, $10^{-12}$'nin altında bir hata için $y = 1000$ ile @eq:ands-mertens-series-y formülünde kaç $k$ terimine ihtiyacınız vardır?
:::
