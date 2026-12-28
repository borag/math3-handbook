---
title: Asal sayılar ve Öklid lemması
source: content/F1-proofs/09-primes-congruences/01-primes.md
source_hash: "13ea0b22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

12 sayma pulu alın ve onları bir dikdörtgen biçiminde dizin. Bunu birkaç yolla yapabilirsiniz: 12'lik bir sıra, 6'şarlık iki sıra veya 4'erlik üç sıra. Şimdi 7 sayma pulu alın. Tek dikdörtgen, 7'lik tek bir sıradır. 7 gibi, iki veya daha fazla sıradan oluşan ve her sırada iki ya da daha fazla pul bulunan bir dikdörtgen oluşturamayan sayıya asal sayı denir.

## Asal sayılar

::: definition def:prime (Asal sayılar)
$p \geq 2$ ise ve $p$'nin pozitif bölenleri yalnızca 1 ve $p$ ise $p$ doğal sayısına **asal** (prime) denir. Asal olmayan bir $n \geq 2$ doğal sayısına **bileşik** (composite) denir.
:::

::: lean def:prime
:::

Demek ki $n \geq 2$ sayısı ancak ve ancak $1 < a < n$ ve $1 < b < n$ olan $a$ ve $b$ doğal sayıları için $n = ab$ ise bileşiktir. $n$'nin 1'den ve $n$'den farklı bir $a$ pozitif böleni varsa $n = ab$ olur ve $b = n / a$ için de $1 < b < n$ olur.

::: example ex:pc-small-primes (Küçük asal sayılar)
- 30'dan küçük asal sayılar 2, 3, 5, 7, 11, 13, 17, 19, 23 ve 29'dur.
- 2'den başka çift asal sayı yoktur: $n > 2$ olan her çift $n$ sayısının 2 böleni vardır ve $1 < 2 < n$ olur.
- $91 = 7 \cdot 13$ bileşiktir, ilk bakışta asal gibi görünse de.
- 1 ne asaldır ne de bileşiktir. Tanım $p \geq 2$ ister.
:::

97 gibi bir sayının asal olup olmadığını nasıl test edersiniz? 2'den 96'ya kadar her böleni deneyebilirsiniz. Sonraki önerme, çok daha erken durabileceğinizi gösterir.

::: proposition prop:pc-trial-division (Deneme bölmesi)
$n \geq 2$ bileşikse $n$'nin $p^2 \leq n$ olan bir asal böleni $p$ vardır.
:::

::: proof
$1 < a \leq b < n$ olacak biçimde $n = ab$ yazın. O zaman $a^2 \leq ab = n$ olur. $a \geq 2$ sayısının bir asal böleni $p$ vardır (@ex:ind-prime-divisor) ve $p \leq a$ olduğundan $p^2 \leq a^2 \leq n$ bulunur. $p \mid a$ ve $a \mid n$ olduğundan $p \mid n$ de olur.
:::

::: lean prop:pc-trial-division
:::

97 için $p^2 \leq 97$ olan asal sayılar 2, 3, 5 ve 7'dir, çünkü $11^2 = 121$ eder. Hiçbiri 97'yi bölmez, bu yüzden 97 asaldır. 91 için test, dördüncü denemede $7 \mid 91$ olduğunu bulur.

## Eratosthenes kalburu

$n$'ye kadar bütün asal sayıları listelemek için her sayıyı test etmektense bileşik sayıların üstünü çizmek daha hızlıdır. Bu, bölümün başında karşılaştığınız **Eratosthenes kalburu**dur (sieve of Eratosthenes).

::: algorithm alg:sieve (Eratosthenes kalburu)
1. girdi: $n \geq 2$
2. $2, 3, \dots, n$ sayılarını hiçbirinin üstünü çizmeden yazın
3. $p = 2, 3, \dots, n$ için:
4. | $p$'nin üstü çizili değilse $p$ asaldır; $p^2, p^2 + p, p^2 + 2p, \dots$ sayılarının $n$'ye kadar üstünü çizin
5. üstü çizili olmayan sayıları döndürün
:::

::: lean alg:sieve
:::

Üstünü çizme neden $p^2$'den başlar? $2 \leq k < p$ olan daha küçük bir $kp$ katının $p$'den küçük bir asal çarpanı vardır, bu yüzden önceki bir tur onun üstünü çoktan çizmiştir. Aynı nedenle $p^2 > n$ olan turlar hiçbir şeyin üstünü çizmez. $n = 100$ için işlem $p = 7$'den sonra biter, @fig:sieve-100 bunu gösterir. Algoritma doğrudur. Bir sayının üstü yalnızca $k \geq 2$ olan bir $kp$ katı olduğunda çizilir, yani bileşiktir. Her bileşik $n$ sayısının üstü, en küçük asal çarpanının turunda çizilir. Go dilinde:

```go file=examples/F1/sieve/sieve.go region=sieve
// Primes returns the primes p with 2 <= p <= n, in increasing order.
func Primes(n int) []int {
    crossed := make([]bool, n+1)
    var primes []int
    for p := 2; p <= n; p++ {
        if crossed[p] {
            continue
        }
        primes = append(primes, p)
        for m := p * p; m <= n; m += p {
            crossed[m] = true
        }
    }
    return primes
}
```

Aynı paket, bir sayıyı deneme bölmesiyle çarpanlarına ayırır:

```go file=examples/F1/sieve/sieve.go region=factor
// Factor returns the prime factors of n >= 2, in increasing order and with
// repeats: Factor(360) is [2 2 2 3 3 5]. It tries the divisors d with
// d*d <= n, since a number with no such divisor is prime.
func Factor(n int) []int {
    var fs []int
    for d := 2; d*d <= n; d++ {
        for n%d == 0 {
            fs = append(fs, d)
            n /= d
        }
    }
    if n > 1 {
        fs = append(fs, n)
    }
    return fs
}
```

## Öklid lemması

İşte bölümün geri kalanının dayandığı asal sayı özelliği. Önce asal olmayan bir sayıyla başlayın. 6 sayısı $4 \cdot 9 = 36$'yı böler ama ne 4'ü ne de 9'u böler: 6'nın 2 çarpanı 4'te, 3 çarpanı 9'dadır. Bir asal sayı bu biçimde parçalanamaz.

::: theorem thm:euclid-lemma (Öklid lemması)
$p$ bir asal sayı, $a$ ve $b$ tam sayılar olsun. $p \mid ab$ ise $p \mid a$ veya $p \mid b$ olur.
:::

::: proof
$p \mid ab$ ve $p \nmid a$ olduğunu varsayalım. $\gcd(p, a)$ sayısı $p$'nin bir pozitif böleni olduğundan 1 veya $p$'dir. $p \nmid a$ olduğundan $p$ olamaz. Böylece $\gcd(p, a) = 1$ olur ve @lem:div-coprime-divides sonucu $p \mid b$ verir.
:::

::: lean thm:euclid-lemma
:::

Bu, Elemanlar'ın VII. kitabının 30. önermesi olan **Öklid lemması**dır (Euclid's lemma). İspat kısadır, çünkü işi Bölüm 8'de Bézout özdeşliği yapmıştı. Bir test: $7 \mid 8 \cdot 35$ ve 7, 35'i böler. Lemma, iki çarpandan birinin 7'nin katı olması gerektiğini söyler ve öyledir.

Öklid lemması asal sayıları betimler: asal olmayan bir $n \geq 2$ sayısı bu özelliği sağlamaz. $1 < a, b < n$ olacak biçimde $n = ab$ yazın. O zaman $n \mid ab$ olur ama $0 < a, b < n$ olduğundan $n \nmid a$ ve $n \nmid b$ olur. Bu, 6, 4 ve 9 örneğinin genel hâlidir.

Lemma ikiden çok çarpanlı çarpımlara genişler.

::: corollary cor:pc-euclid-many (Asal sayılar ve uzun çarpımlar)
$p$ bir asal sayı olsun. $p \mid a_1 a_2 \cdots a_k$ ise bir $i$ için $p \mid a_i$ olur. Özel olarak, $p$ asal sayıların bir $q_1 q_2 \cdots q_k$ çarpımını bölüyorsa bir $i$ için $p = q_i$ olur.
:::

::: proof
$k$ üzerinden tümevarımla. $k = 1$ için ispatlanacak bir şey yoktur. $k \geq 1$ olsun ve $p \mid (a_1 \cdots a_k) a_{k+1}$ olduğunu varsayalım. @thm:euclid-lemma gereğince $p \mid a_1 \cdots a_k$ veya $p \mid a_{k+1}$ olur. İlk durumda tümevarım hipotezi, $p \mid a_i$ olan bir $i \leq k$ verir. Sonucun ikinci parçası için $q_i$ asal olmak üzere $p \mid q_i$ ve $p \geq 2$ olduğundan $p = q_i$ olur.
:::

::: lean cor:pc-euclid-many
:::

::: pitfall pit:pc-one-not-prime
1'i asal saymayın. Bunun nedeni bir keyfîlik değildir. 1 asal olsaydı $6 = 2 \cdot 3 = 1 \cdot 2 \cdot 3 = 1 \cdot 1 \cdot 2 \cdot 3$ ifadeleri asal çarpanlara ayırmanın üç farklı yolu olurdu ve @sec:unique-factorization kısmındaki teklik bozulurdu. Bu kitaptaki asal sayıların pozitif olduğuna da dikkat edin. $-7$ sayısı Öklid lemmasının özelliğini taşır ama biz ona bir asal sayının negatifi deriz.
:::

::: check chk:pc-primes
1. 51, 53, 57 ve 59 sayılarından hangileri asaldır?
2. 199'un asal olduğunu ispatlamak için hangi asal sayıları denemeniz gerekir?
3. $10 \mid ab$, $10 \nmid a$ ve $10 \nmid b$ olan $a$ ve $b$ tam sayılarını bulun. Bu neden @thm:euclid-lemma ile çelişmez?
4. $p$ asal olsun. $p \mid a^2$ ise $p \mid a$ olduğunu ispatlayın.
:::
