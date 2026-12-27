---
title: Sonlu bir cismin cebirsel kapanışı
source: content/A5-galois-theory/12-infinite-galois/01-igal-closure-fp.md
source_hash: "aaf5638b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'te her $n$ için bir $\mathbb{F}_{p^n}$ cismi kurduk ve onun alt cisimlerini bulduk. Bu kısım hepsini tek bir cisimde, bir kulenin birleşiminde toplar. Bu cismin otomorfizmaları, bölümün ilk sonsuz Galois grubunu oluşturur.

## Sonlu cisimlerden bir kule

@thm:ffld-subfields gereğince $\mathbb{F}_{p^m}$, ancak ve ancak $m$, $n$'yi böler ise $\mathbb{F}_{p^n}$ içinde yer alır. $1!, 2!, 3!, \dots$ sayılarının her biri bir sonrakini böler ve $n \geq d$ olduğunda her $d$, $n!$'i böler. Bu yüzden büyüklükleri $p^{n!}$ olan bir cisim zinciri her dereceye ulaşır.

$K_1 = \mathbb{F}_p$ olsun. $n \geq 2$ için $K_n$, $K_{n-1}$ üzerinde $x^{p^{n!}} - x$ polinomunun bir parçalanma cismi olsun. $K_{n-1}$'in her elemanı $a^{p^{(n-1)!}} = a$ eşitliğini sağlar. Bunu $n$ kez uygulamak $a^{p^{n!}} = a$ verir, yani $K_{n-1}$ köklerin arasındadır. O zaman $K_n$, $\mathbb{F}_p$ üzerinde bu köklerle üretilir ve @thm:ffld-existence, $K_n$'nin tam olarak $p^{n!}$ elemanı olduğunu söyler.

$K_1 \subseteq K_2 \subseteq \cdots$ cisimleri bir zincir oluşturur. Birleşimleri $\Omega$ bir cisimdir: iki eleman ortak bir $K_n$ içinde yer alır ve toplamları, çarpımları ve bölümleri orada hesaplanır.

::: proposition prop:igal-closure-fp (Sonlu bir cismin cebirsel kapanışı) {lean="none: the statement is about the union of a chosen tower of finite fields, which is left to a later pass"}
$\Omega = \bigcup_n K_n$ yukarıdaki gibi olsun.

1. Her $d \geq 1$ için $\Omega$'nın $p^d$ elemanlı tek bir alt cismi vardır: $\{a \in \Omega : a^{p^d} = a\}$ kümesi. Ona $\mathbb{F}_{p^d}$ deyin.
2. $\Omega$'nın her elemanı bir $\mathbb{F}_{p^d}$ içinde yer alır ve $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$ bağıntısı ancak ve ancak $m \mid d$ ise sağlanır.
3. Katsayıları $\Omega$ içinde olan ve derecesi en az 1 olan her polinomun $\Omega$ içinde bir kökü vardır.
:::

::: proof
1. $d \mid n!$ olacak şekilde $n \geq d$ alın. @thm:ffld-subfields gereğince $K_n$'nin $p^d$ elemanlı bir alt cismi vardır: $x^{p^d} - x$ polinomunun $K_n$ içindeki kökleri. $p^d$ elemanlı bir alt cismin her $a$ elemanı, tersinir elemanlar grubunda Lagrange teoremi gereğince $a^{p^d} = a$ eşitliğini sağlar. Bu polinomun $\Omega$ içinde en çok $p^d$ kökü vardır, bu yüzden $\Omega$'nın $p^d$ elemanlı her alt cismi bu kök kümesidir.

2. $\Omega$'nın bir elemanı bir $K_n = \mathbb{F}_{p^{n!}}$ içinde yer alır. $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$ ise @thm:ffld-subfields gereğince $m \mid d$ olur. $m \mid d$ ise $x^{p^m} - x$ polinomunun her kökü $x^{p^d} - x$ polinomunun da köküdür.

3. $f$'nin katsayıları bir $K_n$ içinde yer alır. $g$, $f$'nin $K_n$ üzerinde $e$ dereceli indirgenemez bir çarpanı olsun ve $\alpha$, $g$'nin $K_n$'nin bir genişlemesindeki bir kökü olsun. O zaman $N = n!\,e$ için $K_n(\alpha)$ cisminin $p^N$ elemanı vardır. Yukarıdaki argümana göre bu cisim, $K_n$ üzerinde $x^{p^N} - x$ polinomunun bir parçalanma cismidir. $\Omega$'nın $\mathbb{F}_{p^N}$ alt cismi, $n! \mid N$ olduğundan $K_n$'yi içerir ve o da böyle bir parçalanma cismidir. @thm:splf-uniqueness gereğince $K_n$'yi sabit bırakan bir $K_n(\alpha) \to \mathbb{F}_{p^N}$ izomorfizması vardır. Bu izomorfizma $\alpha$'yı, $g$'nin ve dolayısıyla $f$'nin $\Omega$ içindeki bir köküne gönderir.
:::

Madde 3, $\Omega$'nın cebirsel kapalı olduğunu söyler ve $\Omega$'nın her elemanı $\mathbb{F}_p$ üzerinde cebirseldir. Böyle bir cisme $\mathbb{F}_p$'nin bir [[algebraic-closure|cebirsel kapanışı]] denir ve herhangi ikisi $\mathbb{F}_p$ üzerinde izomorftur (@thm:aclo-uniqueness). Burada bir tanesini elle kurduk ve bundan sonra $\Omega$ için $\overline{\mathbb{F}}_p$ yazacağız. @fig:igal-opening, alt cisimler kafesinin sonlu bir parçasını çizer.

Sayma, 2. madde için bir kontrol verir. $N_d$, $\mathbb{F}_p$ üzerinde $d$ dereceli monik indirgenemez polinomların sayısı olsun. @thm:ffld-factor-xq gereğince $x^{p^n} - x$, $d \mid n$ olanların çarpımıdır. Dereceleri karşılaştırınca
$$ \sum_{d \mid n} d\, N_d = p^n . $$
$p = 2$ için $N_1, \dots, N_6$ sayıları $2, 1, 2, 3, 6, 9$'dur. $n = 6$ için toplam $1 \cdot 2 + 2 \cdot 1 + 3 \cdot 2 + 6 \cdot 9 = 64 = 2^6$ olur. $d$ dereceli her indirgenemez polinomun $d$ kökü $\mathbb{F}_{p^d}$ içindedir ve daha küçük hiçbir cisimde değildir. `CountIrreducible` fonksiyonu $N_d$'yi Möbius ters çevirmesiyle hesaplar ve test onu doğrudan bir sayımla kontrol eder.

```go file=examples/A5/profinite/profinite.go region=count
// Mobius returns the Mobius function of n >= 1.
func Mobius(n int) int {
    mu := 1
    for l := 2; l*l <= n; l++ {
        if n%l == 0 {
            n /= l
            if n%l == 0 {
                return 0
            }
            mu = -mu
        }
    }
    if n > 1 {
        mu = -mu
    }
    return mu
}

func ipow(b, e int) int {
    r := 1
    for ; e > 0; e-- {
        r *= b
    }
    return r
}

// CountIrreducible returns the number of monic irreducible polynomials of
// degree n over F_p, (1/n) sum over d | n of mu(d) p^(n/d).
func CountIrreducible(p, n int) int {
    s := 0
    for d := 1; d <= n; d++ {
        if n%d == 0 {
            s += Mobius(d) * ipow(p, n/d)
        }
    }
    return s / n
}

// BruteIrreducible counts the monic irreducible polynomials of degree n over
// F_p by striking out every product of two monic polynomials of lower degree.
// A monic polynomial of degree d is coded as the integer p^d + sum c_i p^i.
func BruteIrreducible(p, n int) int {
    reducible := map[int]bool{}
    for d := 1; 2*d <= n; d++ {
        for f := ipow(p, d); f < 2*ipow(p, d) && f < ipow(p, d+1); f++ {
            for g := ipow(p, n-d); g < ipow(p, n-d+1); g++ {
                if g/ipow(p, n-d) != 1 {
                    continue
                }
                reducible[code(mul(poly(f, p), poly(g, p), p), p)] = true
            }
        }
    }
    return ipow(p, n) - len(reducible)
}

// poly decodes an integer into its coefficients, the constant term first.
func poly(c, p int) []int {
    var f []int
    for ; c > 0; c /= p {
        f = append(f, c%p)
    }
    return f
}

func code(f []int, p int) int {
    c := 0
    for i := len(f) - 1; i >= 0; i-- {
        c = c*p + f[i]
    }
    return c
}
```

## Uyumlu aileler olarak otomorfizmalar

$G = \operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$ olsun. $\operatorname{Fr}(a) = a^p$ Frobenius dönüşümü $\overline{\mathbb{F}}_p$'nin bir otomorfizmasıdır. Birebirdir ve @thm:ffld-galois-cyclic gereğince her $\mathbb{F}_{p^n}$'yi kendisi üzerine gönderir, dolayısıyla örtendir. Her $\sigma \in G$, $x^{p^n} - x$ polinomunun köklerini köklere gönderir, bu yüzden $\mathbb{F}_{p^n}$'yi kendisi üzerine gönderir. @thm:ffld-galois-cyclic gereğince $\sigma$'nın $\mathbb{F}_{p^n}$ üzerindeki kısıtlaması, tek bir $a \in \mathbb{Z}/n$ için $\operatorname{Fr}^{a}$'dır. Ona $a_n(\sigma)$ deyin.

::: definition def:igal-zhat (Profinit tam sayılar)
Uyumlu bir aile, $a_n \in \mathbb{Z}/n$ olan ve $m \mid n$ olduğunda her zaman $a_n \equiv a_m \pmod m$ sağlayan bir $(a_n)_{n \geq 1}$ dizisidir. Düzey düzey toplanan ve çarpılan uyumlu ailelere **profinit tam sayılar** (profinite integers) denir ve bunların kümesi $\widehat{\mathbb{Z}}$ ile gösterilir.
:::

::: lean def:igal-zhat
:::

$k$ tam sayısı $(k \bmod n)_n$ ailesini verir ve farklı tam sayılar farklı aileler verir, dolayısıyla $\mathbb{Z} \subseteq \widehat{\mathbb{Z}}$. @sec:igal-limits kısmı, $\widehat{\mathbb{Z}}$'nin çok daha fazla elemanı olduğunu gösterir.

::: theorem thm:igal-galois-fp (Sonlu bir cismin cebirsel kapanışının Galois grubu) {lean="none: Mathlib has no isomorphism from the Galois group of the algebraic closure of a finite field to the profinite integers"}
$\sigma \mapsto (a_n(\sigma))_{n \geq 1}$ dönüşümü şu grup izomorfizmasıdır:
$$ \operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \to \widehat{\mathbb{Z}} , $$
burada sağ taraftaki işlem toplamadır. Bu dönüşüm $\operatorname{Fr}^k$'yi $k$ tam sayısının ailesine gönderir.
:::

::: proof
Uyumluluk: $m \mid n$ olsun, yani $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$. $\mathbb{F}_{p^m}$ üzerinde $\operatorname{Fr}^m$ dönüşümü birim dönüşümdür, bu yüzden $\operatorname{Fr}^{a_n}$ kısıtlanınca $\operatorname{Fr}^{a_n \bmod m}$ olur. Böylece $a_m = a_n \bmod m$.

Homomorfizma: $\mathbb{F}_{p^n}$ üzerinde $\sigma\tau$, $\operatorname{Fr}^{a_n(\sigma)}\operatorname{Fr}^{a_n(\tau)} = \operatorname{Fr}^{a_n(\sigma) + a_n(\tau)}$ olur. Birebirlik: her $a_n(\sigma)$ sıfırsa $\sigma$ her $\mathbb{F}_{p^n}$'yi sabit bırakır ve bunlar $\overline{\mathbb{F}}_p$'yi kaplar.

Örtenlik: $(a_n)$ uyumlu olsun. $x \in \mathbb{F}_{p^n}$ için $\sigma(x) = \operatorname{Fr}^{a_n}(x)$ olarak tanımlayın. Ayrıca $x \in \mathbb{F}_{p^{n'}}$ ise iki değer de $\operatorname{Fr}^{a_{nn'}}(x)$'e eşittir, çünkü $a_{nn'} \equiv a_n \pmod n$ ve $\operatorname{Fr}^n$, $\mathbb{F}_{p^n}$'yi sabit bırakır. Yani $\sigma$ iyi tanımlıdır. Herhangi iki eleman ortak bir $\mathbb{F}_{p^n}$ içinde yer alır ve orada $\sigma$ bir cisim otomorfizmasıdır. Bu yüzden $\sigma$ bir homomorfizmadır ve $(-a_n)$ ailesi onun tersini verir.

Son olarak, $\mathbb{F}_{p^n}$ üzerinde $\operatorname{Fr}^k$, $\operatorname{Fr}^{k \bmod n}$'dir.
:::

Böylece $\operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \cong \widehat{\mathbb{Z}}$ olur ve Frobenius, $(1, 1, 1, \dots)$ ailesidir. Bölüm 5'te $\mathbb{F}_{p^n}$'nin her otomorfizması Frobenius'un bir kuvvetiydi. Kulenin tamamında bu geçerli değildir.

```go file=examples/A5/profinite/profinite.go region=compat
// A Family gives one residue a(n) in 0..n-1 for each level n >= 1.
type Family func(n int) int

// Compatible reports whether a(n) = a(m) mod m for all m | n <= N, the
// condition for the levels 1..N of a family to come from the inverse limit.
func Compatible(a Family, N int) bool {
    for n := 1; n <= N; n++ {
        for m := 1; m <= n; m++ {
            if n%m == 0 && Mod(a(n), m) != a(m) {
                return false
            }
        }
    }
    return true
}

// Power returns the family of the integer k, the residues k mod n. It is the
// family of the k-th power of the Frobenius in the Galois group of the
// algebraic closure of F_p.
func Power(k int) Family {
    return func(n int) int { return Mod(k, n) }
}

// TwoPart splits n = 2^e m with m odd, and returns 2^e and m.
func TwoPart(n int) (int, int) {
    t := 1
    for n%2 == 0 {
        n /= 2
        t *= 2
    }
    return t, n
}

// CRT returns the x in 0..m1*m2-1 with x = r1 mod m1 and x = r2 mod m2,
// for coprime m1 and m2.
func CRT(r1, m1, r2, m2 int) int {
    for x := Mod(r1, m1); x < m1*m2; x += m1 {
        if Mod(x, m2) == Mod(r2, m2) {
            return x
        }
    }
    panic("profinite: moduli not coprime")
}

// Odd is the family e with e(n) = 0 modulo the 2-part of n and e(n) = 1
// modulo the odd part. It is compatible, and it is not the family of any
// integer k: k would be divisible by every power of 2 and also 1 mod 3.
func Odd(n int) int {
    t, m := TwoPart(n)
    return CRT(0, t, 1, m)
}
```

::: example ex:igal-not-power (Frobenius'un kuvveti olmayan bir otomorfizma)
$n = 2^j m$ yazın, burada $m$ tek sayıdır. Çin kalan teoremi (@cor:rcrt-f1) gereğince şu koşulları sağlayan tek bir $e_n \in \mathbb{Z}/n$ vardır:
$$ e_n \equiv 0 \pmod{2^j}, \qquad e_n \equiv 1 \pmod m . $$
$n = 1, \dots, 12$ için değerler $0, 0, 1, 0, 1, 4, 1, 0, 1, 6, 1, 4$'tür. Örneğin $e_{12} = 4$, çünkü $4 \equiv 0 \pmod 4$ ve $4 \equiv 1 \pmod 3$.

Aile uyumludur. $m' \mid n$ ise $m'$'nin 2-kısmı $2^j$'yi, tek sayı olan kısmı da $m$'yi böler, bu yüzden $e_n$ indirgenince $e_{m'}$ olur. Örneğin $e_{12} = 4$ indirgenince $e_6 = 4$, $e_4 = 0$ ve $e_3 = 1$ olur.

Bu, hiçbir $k$ tam sayısının ailesi değildir. Böyle bir $k$ her $j$ için $2^j$'ye bölünürdü, yani $k = 0$ olurdu ve ayrıca $k \equiv 1 \pmod 3$ olması gerekirdi. $\sigma_e$, ailesi $e$ olan otomorfizma olsun (@thm:igal-galois-fp). Her $\mathbb{F}_{p^{2^j}}$ üzerinde birim dönüşümdür ve $m$ tek sayı olmak üzere her $\mathbb{F}_{p^m}$ üzerinde $\operatorname{Fr}$'dir.
:::

Sonlu sayıda düzeyde $\sigma_e$, Frobenius'un bir kuvvetiyle gerçekten örtüşür. $k$ kuvveti, seçilen her $n$ düzeyinde $k \equiv e_n \pmod n$ koşulunu sağlamalıdır ve Çin kalan teoremi böyle bir kuvvet bulur. 4 ve 3 düzeylerinde en küçük böyle $k$ 4'tür. 4, 3 ve 5 düzeylerinde 16'dır; 16, 9, 5 ve 7 düzeylerinde 4096'dır. 1'den 15'e kadar bütün düzeylerde aynı anda 135 136'dır ve bu sayı, bu düzeylerin ekoku olan 360 360 modülünde tektir. 2'nin her yeni kuvveti $k$'yi büyümeye zorlar, bu yüzden bütün düzeylere birden uyan bir $k$ yoktur (@fig:igal-match).

::: figure fig:igal-match {fig=a5-igal-match width=0.95}
0'dan 80'e kadar, @ex:igal-not-power içindeki $e$ ailesiyle bir düzeyde örtüşen $k$ tam sayıları: $k \equiv 0 \pmod 4$, $k \equiv 1 \pmod 3$ ve $k \equiv 1 \pmod 5$. $\sigma_e$ ile $\mathbb{F}_{p^4}$, $\mathbb{F}_{p^3}$ ve $\mathbb{F}_{p^5}$ üzerinde aynı anda örtüşen $\operatorname{Fr}^k$ kuvvetleri, $k = 16$ ve $k = 16 + 60 = 76$ olanlardır ve bu böyle sürer.
:::

```go file=examples/A5/profinite/profinite.go region=match
// Match returns the least k >= 0 with k = a(n) mod n for each n in levels,
// and the lcm L of the levels: the integers that agree with a on the levels
// are the k + jL. A power of the Frobenius agrees with a on any finite set
// of levels, and this is why the powers are dense.
func Match(a Family, levels []int) (int, int) {
    k, L := 0, 1
    for _, n := range levels {
        g := Gcd(L, n)
        l := L / g * n
        x := k
        for Mod(x, n) != a(n) {
            x += L
            if x >= l {
                panic("profinite: levels not compatible")
            }
        }
        k, L = x, l
    }
    return k, L
}
```

::: check chk:igal-closure-fp
1. $\mathbb{F}_{p^4}$, $\mathbb{F}_{p^6}$ ve $\mathbb{F}_{p^{9}}$ cisimlerinden hangileri $\mathbb{F}_{p^{12}}$ içinde yer alır? $\overline{\mathbb{F}}_p$'nin hem $\mathbb{F}_{p^4}$'ü hem de $\mathbb{F}_{p^6}$'yı içeren en küçük alt cismi hangisidir?
2. @ex:igal-not-power içindeki $e$ ailesi için $e_{20}$ ve $e_{24}$'ü bulun ve ikisinin de $e_4$'e indirgendiğini kontrol edin.
3. $\operatorname{Fr}^{-1}$'in ailesi nedir? $n = 1, \dots, 6$ için terimlerini yazın.
:::
