---
title: Zsigmondy teoremi
source: content/T1-elementary-number-theory/12-olympiad-methods/04-oly-zsigmondy.md
source_hash: "0aeb9359"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n = 1, 2, 3, \dots$ için $2^n - 1$ sayıları $1, 3, 7, 15, 31, 63, 127, 255, \dots$ olur ve bunların hemen hepsi, öncekilerin hiçbirinde bulunmayan bir asal getirir: 3, 7, 5, 31, sonra $63 = 3^2 \cdot 7$ içinde yeni bir şey yok, sonra 127 ve 17.

::: definition def:oly-primitive-divisor (İlkel asal bölen)
$a > b \geq 1$ aralarında asal tam sayılar ve $n \geq 1$ olsun. $p \mid a^n - b^n$ ve $1 \leq k < n$ için $p \nmid a^k - b^k$ ise $p$ asalına $a^n - b^n$ sayısının bir **ilkel asal bölen**i (primitive prime divisor) denir.
:::

::: lean def:oly-primitive-divisor
:::

$b = 1$ için bu, $a$'nın $p$ modülündeki mertebesinin $n$ olduğunu söyler. O zaman $n \mid p - 1$ olur, yani $p \equiv 1 \pmod n$ ve $p > n$.

::: theorem thm:oly-zsigmondy (Zsigmondy teoremi)
$a > b \geq 1$ aralarında asal tam sayılar ve $n \geq 2$ olsun. O zaman iki durum dışında $a^n - b^n$ sayısının bir ilkel asal böleni vardır: $a + b$'nin 2'nin bir kuvveti olduğu $n = 2$ durumu ve $a = 2$, $b = 1$, $n = 6$ durumu.
:::

Bang $b = 1$ durumunu 1886'da [@bang1886], Zsigmondy genel durumu 1892'de ispatladı [@zsigmondy1892]. Sonuca çoğu zaman **Zsigmondy teoremi** (Zsigmondy's theorem) denir. $n = 2$ durumu bir istisnadır, çünkü $a^2 - b^2 = (a - b)(a + b)$ ve $a + b$ 2'nin kuvveti olduğunda her asal çarpan zaten $a - b$'yi böler. Örneğin $3^2 - 1 = 8$. $2^6 - 1$ durumu yukarıdaki listede gördüğümüz durumdur. @fig:oly-zsigmondy içindeki resim, $n \leq 24$ için $2^n - 1$ sayısının ilkel asal bölenlerini gösteriyor.

::: figure fig:oly-zsigmondy {fig=t1-oly-zsigmondy width=0.85}
$2 \leq n \leq 24$ için $2^n - 1$ sayısının ilkel asal bölenleri $p$, $\log_{10} p$ olarak çizilmiştir. $n = 6$ dışında her $n$ için en az bir tane vardır. $p \equiv 1 \pmod n$ olduğundan, hiçbiri kesikli $p = n + 1$ doğrusunun altında değildir. $n = 11$ için bunlar 23 ve 89, $n = 23$ için 47 ve 178 481'dir.
:::

## $a \geq 3$ için bir ispat

$b = 1$ ve $a \geq 3$ durumunu, @def:cheb-cyclotomic tanımındaki siklotomik polinomlarla ispatlıyoruz. $a^n - 1$ sayısının ilkel asal bölenleri $\Phi_n(a)$'yı böler. Gerçekten $x^n - 1$, $n$'nin bölenleri $k$ için $\Phi_k(x)$ polinomlarının çarpımıdır. Bir $k$ has böleni için $\Phi_k(a)$ sayısı $a^k - 1$'i böler; ilkel bir asal bölen ise $a^k - 1$'i bölmez. @prop:cheb-cyclotomic-divisors gereğince, $\Phi_n(a)$'nın $q \nmid n$ olan bir asal çarpanı $q$ ilkeldir. Öbür asal çarpanlar azdır.

::: proposition prop:oly-zsigmondy-weak ($\Phi_n(a)$'nın ilkel olmayan asal çarpanları)
$a \geq 2$ ve $n \geq 3$ olsun ve $q$, $\Phi_n(a)$'nın $a^n - 1$ sayısının ilkel asal böleni olmayan bir asal çarpanı olsun. O zaman $q$, $n$'nin en büyük asal çarpanıdır ve $q^2 \nmid \Phi_n(a)$ olur. $a \geq 3$ ise $a^n - 1$ sayısının bir ilkel asal böleni vardır.
:::

::: proof
$d$, $a$'nın $q$ modülündeki mertebesi olsun. O zaman $d \mid n$ ve $d < n$ olur, ayrıca @prop:cheb-cyclotomic-divisors gereğince $q \mid n$. $m > 1$ olmak üzere $n = dm$ yazın. $m$'nin bir $r$ asal çarpanı için $n/r$'nin her böleni $n$'nin bir has bölenidir, bu yüzden $\Phi_n(x)(x^{n/r} - 1)$, $x^n - 1$'i böler. Dolayısıyla $q$ şu sayıyı böler:
$$
Q_r = \frac{a^n - 1}{a^{n/r} - 1} .
$$
$q$ tek sayı ise @thm:oly-lte teoremini $A = a^d$ ve $1$ için uygulayın. Bu, $v_q(Q_r) = v_q(m) - v_q(m/r)$ verir. Bu değer $r = q$ ise 1, aksi hâlde 0'dır. Yani $m$'nin her asal çarpanı $q$'dur ve $n = d q^j$ olur. $d \mid q - 1$ olduğundan $d$'nin bütün asal çarpanları $q$'dan küçüktür, bu yüzden $q$, $n$'nin en büyük asal çarpanıdır. Ayrıca $v_q(\Phi_n(a)) \leq v_q(Q_q) = 1$.

$q = 2$ ise $a$ tek sayıdır ve $d = 1$ olur. Tek sayı olan bir $r$ asalı için $Q_r$, $a$'nın $r$ tane kuvvetinin toplamıdır. Bu kuvvetlerin hepsi tek sayıdır, dolayısıyla $Q_r$ de tek sayıdır. Bu yüzden $m$ ve $n$ 2'nin kuvvetleridir. O zaman $n \geq 4$ ve $\Phi_n(a) = a^{n/2} + 1 \equiv 2 \pmod 4$ olur, çünkü $a^{n/2}$ tek sayı olan bir karedir.

Şimdi $a \geq 3$ olsun ve $P$, $n$'nin en büyük asal çarpanı olsun. $a^n - 1$ sayısının ilkel asal böleni olmasaydı, ilk kısım gereğince $\Phi_n(a)$, $P$'yi bölerdi. Ama her ilkel $n$. dereceden $\zeta \neq 1$ birim kökü için $|a - \zeta| > a - 1 \geq 2$ olduğundan $|\Phi_n(a)| > 2^{\varphi(n)}$ olur. $P \mid n$ olduğundan $\varphi(n) \geq P - 1$ ve $2^{P-1} \geq P$ olur. Yani $|\Phi_n(a)| > P$ olur ve bu bir çelişkidir.
:::

$a = 2$ için $|\Phi_n(2)| > 1$ sınırı fazla zayıftır ve gerçekten de $\Phi_6(2) = 3$, 6'nın en büyük asal çarpanıdır. Tam ispat $\Phi_n(2)$'yi daha sıkı sınırlar [@zsigmondy1892].

## Teoremi kullanmak

$2^n - 1 = 3^k$ eşitliğini sağlayan bütün $n \geq 1$ ve $k \geq 1$ değerlerini bulun. 3 asalı $2^2 - 1$'i böler, bu yüzden yalnızca $n = 2$ için ilkeldir. $n \neq 6$ olan $n \geq 3$ için $2^n - 1$ sayısının 3 olmayan bir ilkel asal böleni vardır. $n = 6$ için $63$, 3'ün kuvveti değildir ve $n = 1$ için sayı $1$ olur. Yani tek çözüm $n = 2$, $k = 1$'dir.

@alg:oly-zsigmondy algoritması, $a^n - b^n$ sayısını tamamen çarpanlarına ayırmadan ilkel asal bölenleri bulur.

::: algorithm alg:oly-zsigmondy (İlkel asal bölenler)
1. girdi: aralarında asal $a > b \geq 1$ ve $n \geq 1$; $m = a^n - b^n$ olsun
2. $n$'nin her has böleni $k$ için:
3. | $g = \gcd(m, a^k - b^k) > 1$ olduğu sürece $m$ yerine $m/g$ yazın
4. $m$'nin asal çarpanlarını döndürün
:::

```go file=examples/T1/olympiad/olympiad.go region=zsigmondy
// Primitive returns the primitive prime divisors of a^n - b^n for
// a > b >= 1 with gcd(a, b) = 1: the primes that divide a^n - b^n and no
// a^k - b^k with 1 <= k < n. It divides out the common factors with
// a^k - b^k for every proper divisor k of n; what is left has only
// primitive prime factors, which it finds with factor.Factor. The part left
// must be below 2^63.
func Primitive(a, b int64, n int) []uint64 {
    m := diff(a, b, n)
    g := new(big.Int)
    for k := 1; k < n; k++ {
        if n%k != 0 {
            continue
        }
        d := diff(a, b, k)
        for g.GCD(nil, nil, m, d).Cmp(big.NewInt(1)) != 0 {
            m.Quo(m, g)
        }
    }
    if !m.IsUint64() || m.Uint64() >= 1<<63 {
        panic("olympiad: primitive part too large")
    }
    ps := factor.Factor(m.Uint64())
    return slices.Compact(ps)
}
```

Test, aralarında asal bütün $1 \leq b < a \leq 10$ ve $a^n - b^n < 2^{62}$ olan bütün $n \geq 2$ için çalıştırılır. İstisnaları bulur: $2^6 - 1$, $3^2 - 1$, $5^2 - 3^2$, $7^2 - 1$ ve $9^2 - 7^2$. Bunların hepsi @thm:oly-zsigmondy teoremindeki iki türdendir.

::: check chk:oly-zsigmondy
1. $2^{10} - 1$ ve $3^4 - 1$ sayılarının ilkel asal bölenlerini bulun.
2. $n \geq 2$ için 2 neden hiçbir zaman $a^n - 1$ sayısının ilkel asal böleni değildir?
3. $5^2 - 3^2$ sayısının ilkel asal böleni olmadığını gösterin.
:::
