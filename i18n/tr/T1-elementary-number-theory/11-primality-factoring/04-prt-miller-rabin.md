---
title: Miller-Rabin testi
source: content/T1-elementary-number-theory/11-primality-factoring/04-prt-miller-rabin.md
source_hash: "3fa8a071"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $p$ asalı modülünde 1'in yalnızca iki karekökü vardır, $\pm 1$, çünkü $p \mid (x - 1)(x + 1)$ ise $p \mid x - 1$ ya da $p \mid x + 1$ olmak zorundadır. Miller-Rabin testi, Fermat testinin zaten hesapladığı kuvvetler arasında 1'in başka bir karekökünü arar.

$n$ tek sayı olsun ve $n - 1 = 2^s d$ yazın, burada $d$ tek sayıdır. Bir $a$ tabanı için
$$
a^d, \ a^{2d}, \ a^{4d}, \ \dots, \ a^{2^s d} = a^{n-1} \pmod n
$$
zincirinin her terimi bir öncekinin karesidir. $n$ asalsa zincir Fermat'nın küçük teoremi gereğince 1'de biter ve ya $a^d \equiv 1$ olur ya da ilk 1'den önceki terim $-1$ olur (@exr:prt-chain-prime).

::: definition def:prt-strong-pseudoprime (Güçlü sahte asal)
$n$ bileşik bir tek sayı olsun, $n - 1 = 2^s d$ ve $d$ tek sayı olsun, ayrıca $1 \leq a \leq n - 1$ olsun. $a^d \equiv 1 \pmod n$ ise ya da $0 \leq r < s$ olan bir $r$ için $a^{2^r d} \equiv -1 \pmod n$ ise $n$'ye $a$ tabanına göre bir **güçlü sahte asal** (strong pseudoprime), $a$'ya da $n$ için bir güçlü yalancı denir.
:::

::: lean def:prt-strong-pseudoprime
:::

Bunu rastgele tabanlar için denetleyen teste **Miller-Rabin testi** (Miller-Rabin test) denir.

::: algorithm alg:prt-miller-rabin (Miller-Rabin testi)
1. girdi: bir $n \geq 5$ tek sayısı ve $t$ tur sayısı
2. $d$ tek sayı olmak üzere $n - 1 = 2^s d$ yazın
3. $t$ kez tekrarlayın:
4. | $2 \leq a \leq n - 2$ olan rastgele bir $a$ seçin ve $x = a^d \bmod n$ olsun
5. | $x = 1$ ya da $x = n - 1$ ise sonraki tura geçin
6. | $s - 1$ kez tekrarlayın: $x$ yerine $x^2 \bmod n$ koyun ve $x = n - 1$ ise sonraki tura geçin
7. | “bileşik” döndürün
8. “muhtemelen asal” döndürün
:::

Test “bileşik” cevabını verdiğinde, zincir ya $-1$'den geçmeden 1'e ulaşmıştır ya da 1'e hiç ulaşmamıştır. İlk durumda $x^2 \equiv 1$ ve $x \not\equiv \pm 1$ olan bir $x$ bulunmuştur, bu yüzden @fig:prt-opening içindeki 561 örneğinde olduğu gibi $\gcd(x - 1, n)$, $n$'nin bir has çarpanıdır. Aşağıdaki Go sürümü, bu kısmın sonunda açıklanan sabit tabanları kullanır.

```go file=examples/T1/primality/primality.go region=miller-rabin
// Strong reports whether the odd n >= 3 passes the Miller-Rabin test to the
// base a, with 1 <= a < n. Write n - 1 = 2^s d with d odd. Then n passes
// when a^d ≡ 1 or a^(2^r d) ≡ -1 (mod n) for some r < s.
func Strong(n, a uint64) bool {
    d, s := n-1, 0
    for d%2 == 0 {
        d /= 2
        s++
    }
    x := modarith.PowMod(a, d, n)
    if x == 1 || x == n-1 {
        return true
    }
    for r := 1; r < s; r++ {
        x = modarith.MulMod(x, x, n)
        if x == n-1 {
            return true
        }
        if x == 1 {
            return false // a square root of 1 that is not ±1
        }
    }
    return false
}

// bases are the first twelve primes. No composite n < 3.18 × 10^23 passes
// the test to all twelve, so they decide every n < 2^64.
var bases = []uint64{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}

// IsPrime reports whether n is prime, for every n < 2^64.
func IsPrime(n uint64) bool {
    if n < 2 {
        return false
    }
    for _, p := range bases {
        if n%p == 0 {
            return n == p
        }
    }
    for _, a := range bases {
        if !Strong(n, a) {
            return false
        }
    }
    return true
}
```

2 tabanına göre en küçük güçlü sahte asal $2047 = 23 \cdot 89$'dur. Burada $2046 = 2 \cdot 1023$ ve $2^{11} = 2048 \equiv 1$ olduğundan $2^{1023} = (2^{11})^{93} \equiv 1 \pmod{2047}$ olur. 3 tabanı onu ele verir.

## Testin ne sıklıkla yanıldığı

@sec:prt-fermat kısmındaki argüman, bir tersinir elemanın dürüst olduğu bilindiğinde yalancıları sınırlar. Güçlü yalancılar için dürüst bir tersinir eleman her zaman vardır.

::: lemma lem:prt-half (Tabanların yarısı bir bileşik sayıyı ele verir)
$n$ bileşik bir tek sayı olsun. O zaman $n$ modülündeki tersinir elemanların en çok $\varphi(n)/2$ tanesi güçlü yalancıdır. $n = p^e$ ve $e \geq 2$ ise bunların en çok $p - 1$ tanesi güçlü yalancıdır ve $p - 1 \leq (n - 1)/4$ olur.
:::

::: proof
$n = p^e$ ve $e \geq 2$ olsun. Bir güçlü yalancı $a$ için $a^{n-1} \equiv 1$ olur. $a \equiv g^i$ yazın; burada $g$, $p^e$ modülünde bir ilkel köktür (@thm:ord-which-n) ve mertebesi $\varphi = p^{e-1}(p - 1)$'dir. O zaman ancak ve ancak $\varphi \mid i(n - 1)$ ise $a^{n-1} \equiv 1$ olur. Bu da $0 \leq i < \varphi$ aralığındaki $\gcd(n - 1, \varphi)$ tane $i$ değeri için geçerlidir. $p \nmid n - 1$ olduğundan bu sayı $\gcd(n - 1, p - 1) \leq p - 1$'dir. Ayrıca $4(p - 1) \leq (p - 1)(p + 1) \leq n - 1$ olur.

Aksi durumda $n = n_1 n_2$ yazılır; burada $n_1, n_2 \geq 3$ aralarında asaldır. $(-1)^d = -1$ olduğundan, bir $j < s$ için $b^{2^j d} \equiv -1$ olan bir $b$ tersinir elemanı vardır; $j$'yi olabildiğince büyük seçin ve $m = 2^j d$ olsun. Her güçlü yalancı $a$ için $a^m \equiv \pm 1$ olur: ya $a^d \equiv 1$ olur ya da $r \leq j$ için $a^{2^r d} \equiv -1$ olur ve bu durumda $a^m$, $-1$'in bir kuvvetidir. @thm:zn-crt-map gereğince $c \equiv b \pmod{n_1}$ ve $c \equiv 1 \pmod{n_2}$ olan bir $c$ vardır. O zaman $c^m \equiv -1 \pmod{n_1}$ ve $c^m \equiv 1 \pmod{n_2}$ olur, yani $c^m \not\equiv \pm 1 \pmod n$. $a^m \equiv \pm 1$ ise $(ac)^m \equiv \pm c^m \not\equiv \pm 1$ olur. Böylece $a \mapsto ac$, $a^m \equiv \pm 1$ olan tersinir elemanları bu özelliği taşımayan tersinir elemanlara birebir olarak gönderir ve tersinir elemanların en çok yarısı bu özelliğe sahiptir.
:::

Gerçek daha iyidir. Rabin ve Monier 1980'de birbirinden bağımsız olarak sınırın dörtte bir olduğunu ispatladılar [@rabin1980; @monier1980]. İspat, $n$'nin her asal kuvveti modülünde $x^{2^r d} \equiv -1$ denkliğinin çözümlerini ilkel kökler yardımıyla sayar ve [@crandall2005] içinde yer alır.

::: theorem thm:prt-miller-rabin (Rabin ve Monier)
Bileşik bir $n$ tek sayısının en çok $(n - 1)/4$ güçlü yalancısı vardır.
:::

Sınıra $n = 9$ için ulaşılır; güçlü yalancıları 1 ve 8'dir. @fig:prt-liars içindeki resim, bileşik sayıların çoğunun çok daha az yalancısı olduğunu gösterir. Bu yüzden @alg:prt-miller-rabin algoritmasının $t$ turu, bileşik bir $n$ için en çok $4^{-t}$ olasılıkla “muhtemelen asal” cevabını verir. Carmichael sayısı 561'in 10 güçlü yalancısı vardır; Euler yalancıları 80, Fermat yalancıları 320'dir.

::: figure fig:prt-liars {fig=t1-prt-liars width=0.85}
$n < 2000$ olan bileşik tek sayılar için, $1 \leq a \leq n - 1$ tabanları arasındaki güçlü yalancıların payı. Hiçbir pay $1/4$'ü aşmaz; buna $n = 9$ ulaşır. Sonraki en büyük pay, $1891 = 31 \cdot 61$ için $5/21$'dir. Sayıların dörtte üçünün payı $1/100$'ün altındadır. Carmichael sayıları 561, 1105 ve 1729 işaretlenmiştir.
:::

## Sabit tabanlar

Bilinen bir sınırın altındaki $n$ sayıları için birkaç sabit taban asallığı belirler. 2047'den küçük hiçbir bileşik $n$, 2 tabanına göre güçlü sahte asal değildir ve $341\,550\,071\,728\,321$'den küçük hiçbir bileşik $n$, 17'ye kadar olan yedi asal tabanın hepsine göre güçlü sahte asal değildir [@jaeschke1993]. Sorenson ve Webster 2017'de, 37'ye kadar olan on iki asal tabanın $3.18 \times 10^{23}$'ten küçük her $n$ için, 41'e kadar olan on üç asal tabanın ise $3.31 \times 10^{24}$'ten küçük her $n$ için asallığı belirlediğini gösterdi [@sorenson2017]. Bu yüzden yukarıdaki `IsPrime` fonksiyonu, $2^{64}$'ten küçük her $n$ için asallığın bir ispatıdır.

Miller 1976'da, genelleştirilmiş Riemann hipotezi doğruysa, $(\log n)^2$ ile bir sabitin çarpımına kadar olan tabanların asallığı belirlediğini ispatladı [@miller1976]. Rabin, testi hipotez gerektirmeyen ama ispat vermeyen yukarıdaki rastgele algoritmaya dönüştürdü [@rabin1980].

::: check chk:prt-miller-rabin
1. $n = 1105$ ve $a = 2$ için zinciri hesaplayın ve onunla 1105'in bir has çarpanını bulun.
2. 1 ve 8'in 9 için güçlü yalancılar olduğunu kontrol edin.
3. @alg:prt-miller-rabin algoritmasının kaç turu, yanlış cevap olasılığını $2^{-128}$'in altına indirir?
:::
