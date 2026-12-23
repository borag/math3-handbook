---
title: "Asalları sınıflara göre hesaplama"
source: content/T3-analytic-number-theory/05-primes-in-progressions/09-anpr-computing.md
source_hash: "c03fae77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sayma

Bölüm 1'deki elek blok blok çalışır, bu yüzden az bellek gerektirir. Biz yalnızca her sınıf için bir sayaç ekliyoruz.

::: algorithm alg:anpr-class-count (Sınıflara göre asallar)
**Girdi:** $x \ge 1$ ve $q \ge 1$ tam sayıları ve bir $H$ blok uzunluğu.

1. $\sqrt x$'e kadar olan asalları bulun ve $0 \le a < q$ için $C(a) = 0$ alın
2. 1'den $x$'e kadar, uzunluğu $H$ olan her $[u, v]$ bloğu için
   | $u \le n \le v$ için $\tau(n)$'yi @alg:ands-segmented-sieve ile hesaplayın
   | blokta $\tau(n) = 2$ olan her $n$ için $C(n \bmod q)$'ya 1 ekleyin

**Çıktı:** $0 \le a < q$ için $C(a) = \pi(x; q, a)$.
:::

```go file=examples/T3/progressions/count.go region=count
// EachPrime calls f for the primes up to x in increasing order.
func EachPrime(x int, f func(p int)) {
    arith.Blocks(x, 1<<16, func(b *arith.Block) {
        for i, tau := range b.Tau {
            if tau == 2 { // a prime has two divisors
                f(b.Lo + i)
            }
        }
    })
}

// ClassCount returns the counts π(x; q, a) for a = 0, ..., q-1.
func ClassCount(x, q int) []int {
    count := make([]int, q)
    EachPrime(x, func(p int) { count[p%q]++ })
    return count
}
```

Adım sayısı elek için $O(x \log\log x)$'tir ve $q$'ya bağlı değildir, bellek ise $O(\sqrt x + H + q)$'dur. İyi bir test, $\gcd(a, q) = 1$ olan bütün $C(a)$'ların toplamıdır. Bu toplam, $\pi(x)$'ten $q$'yu bölen $p \le x$ asallarının sayısı çıkarılınca elde edilen sayı olmalıdır. $\pi(x)$ değeri @alg:anpt-prime-count algoritmasından gelir.

## Lider

@sec:anpr-races kısmındaki yarış, her asaldan sonra sayılara bakar. Naif bir program bunların hepsini saklardı. Son lideri tutmak yeterlidir. `race.go` dosyasındaki `RunRace` fonksiyonu bunu yapar.

::: algorithm alg:anpr-race (Bütün lider değişimleri)
**Girdi:** bir $x$ tam sayısı, bir $q$ modülü ve $q$ modülünde sınıfların bir listesi.

1. listedeki her sınıf için $C(a) = 0$ alın ve son lider olmasın
2. artan sırada her $p \le x$ asalı için, onun $a$ sınıfı listede ise
   | $C(a)$'ya 1 ekleyin ve en büyük sayıyı bulun
   | en az iki sınıfta en büyük sayı varsa bir beraberlik kaydedin ve sonraki asala geçin
   | en büyük sayı tek bir $b$ sınıfında ise $b$'nin önde olduğu asalların sayısına 1 ekleyin
   | $b$ son lider değilse $(p, b)$'yi yazın ve son lider $b$ olsun

**Çıktı:** $(p, b)$ çiftlerinin listesi, her lider için asalların sayısı ve beraberliklerin sayısı.
:::

$q = 4$ ve $x = 10^6$ için listenin 49 elemanı vardır. Liste $(3, 3)$, $(26\,861, 1)$, $(26\,879, 3)$, $(616\,841, 1)$ ve $(617\,039, 3)$ ile başlar.

## Sabitler

$x = 10^5$'e kadar olan asallar üzerinden bir toplam, $B(q, a)$'yı ancak yaklaşık $3 \cdot 10^{-4}$ hatayla verir. @prop:ands-mertens-series içindeki Mertens sabiti için olduğu gibi, L-fonksiyonlarının tam sayılardaki değerleri çok daha iyidir.

$\chi \ne \chi_0$ ve $s > 1$ olsun. $\chi^k$ karakterinin $p$'deki değeri $\chi(p)^k$'dir. @eq:anpr-log-l gereğince
$$ \sum_{k = 1}^\infty \frac{\mu(k)}{k} \log L(ks, \chi^k) = \sum_p \sum_{n = 1}^\infty \frac{\chi(p)^n}{n\, p^{ns}} \sum_{k \mid n} \mu(k) = \sum_p \frac{\chi(p)}{p^s} . $$ {#eq:anpr-moebius-log}
Sıranın önemi yoktur, çünkü @prop:ands-mertens-series önermesinin ispatındaki gibi, çift katlı toplam mutlak yakınsar. Şimdi $s \to 1$ olsun. $k \ge 2$ için $|\log L(ks, \chi^k)| \le \sum_{n \ge 2} n^{-k} \le 3 \cdot 2^{-k}$'dir, dolayısıyla $k \ge 2$ olan terimler düzgün yakınsar. $k = 1$ olan terimin, @prop:anpr-reduction önermesinin ispatı gereğince bir limiti vardır ve ona $\log L(1, \chi)$ diyoruz. $\sum \frac{\chi(p)}{p}$ serisi yakınsar (@exr:anpr-chi-sum), dolayısıyla @thm:ands-convergence gereğince sağ taraf onun değerine yakınsar. Bu şunu verir:
$$ \sum_p \frac{\chi(p)}{p} = \sum_{k = 1}^\infty \frac{\mu(k)}{k} \log L(k, \chi^k) . $$ {#eq:anpr-prime-sum}

Terimleri küçültmek için $p \le y$ asallarını çıkarın. Onların $\frac{\chi(p)}{p}$ terimleri tek tek eklenir ve $L(k, \chi^k)$ onların Euler çarpanlarına bölünür. O zaman kalanın logaritması yaklaşık $y^{1 - k}$'dir. Program $y = 100$ ve $k \le 20$ kullanır. Logaritmayı, sanal kısmı $(-\pi, \pi]$'de olacak biçimde alır. $k \ge 2$ için doğru olan budur, çünkü seri 1'den küçüktür. $k = 1$ için $2\pi i$'nin bir katı kadar farklı olabilirdi ve test, asallar üzerinden doğrudan bir toplamla karşılaştırır.

Şimdi karakterler üzerinden toplayın. Diklik gereğince, $\gcd(a, q) = 1$ için
$$ B(q, a) = \frac{1}{\varphi(q)} \Big( B - \sum_{p \mid q} \frac1p + \sum_{\chi \ne \chi_0} \overline{\chi(a)} \sum_p \frac{\chi(p)}{p} \Big) . $$ {#eq:anpr-b-formula}
Burada $B = 0.2614972128\ldots$ Mertens sabitidir.

| $q$ | $a$ | $B(q, a)$ | $q$ | $a$ | $B(q, a)$ |
| --- | --- | --- | --- | --- | --- |
| 3 | 1 | $-0.35689048$ | 5 | 3 | $0.13865040$ |
| 3 | 2 | $0.28505436$ | 5 | 4 | $-0.26441522$ |
| 4 | 1 | $-0.28674206$ | 8 | 1 | $-0.28641774$ |
| 4 | 3 | $0.04823927$ | 8 | 3 | $0.16232335$ |
| 5 | 1 | $-0.20883445$ | 8 | 5 | $-0.00032432$ |
| 5 | 2 | $0.39609648$ | 8 | 7 | $-0.11408408$ |

5 modülündeki 2 sınıfı $\frac12$ ile başlar ve tablonun en büyük sabiti ona aittir. Kontrol olarak, $B(8, 1) + B(8, 5) = B(4, 1)$'dir.

## 1'deki bütün değerler

$q$ modülündeki bütün karakterler için $L(1, \chi)$'yi bulmak üzere @alg:anch-l-value algoritmasını $s = 1$'de kullanın. Algoritmanın $\frac aq$ sayıları için toplamları $\chi$'ye bağlı değildir, dolayısıyla onları bir kez hesaplamak yeterlidir. $q = 5$ için bu, $0.864806 \pm 0.204153 i$ ve $0.430409$ verir.

::: check chk:anpr-computing
1. @alg:anpr-class-count, $q = 4$ için 2 asalını neden 2 sınıfında bulur ve bu asal neden yarışta değildir?
2. Bütün $B(5, a)$'ların toplamının $B - \frac15$ olduğunu tabloyla kontrol edin.
3. $\chi_{-4}$ için @eq:anpr-prime-sum eşitliğinin 0 olmayan ilk üç terimini yazın. Hangi L-fonksiyonları ortaya çıkar?
:::
