---
title: "Birkaç yerde hesaplama"
source: content/T5-local-fields/01-absolute-values/09-labs-computing.md
source_hash: "1ac7393e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Verilen sayılara yakın bir sayı

@thm:labs-weak-approximation teoreminin ispatı bir algoritmadır, ama uzun kesirler verir. $\mathbb{Q}$ için @ex:labs-2657 örneğindeki yöntem daha iyidir. Farklı $p_i$ asalları, $a_i$ rasyonel sayıları, $k_i \geq 1$ tam sayıları, bir $a$ rasyonel sayısı ve $\varepsilon > 0$ verilmiştir. Şunu sağlayan bir $x \in \mathbb{Q}$ istiyoruz:
$$ \lvert x - a_i \rvert_{p_i} \leq p_i^{-k_i} \quad \text{her indis için: } i , \qquad \lvert x - a \rvert_\infty \leq \varepsilon . $$ {#eq:labs-task}

1. *Paydaları giderin.* $d$, $a_i$'lerin paydalarındaki $p_i$ kuvvetlerinin çarpımı olsun. O zaman $da_i$, $p_i$'de tamdır. $e_i = k_i + v_{p_i}(d)$ olmak üzere $\lvert y - da_i \rvert_{p_i} \leq p_i^{-e_i}$ olan bir $y = dx$ arıyoruz.
2. *Denklikleri çözün.* $M = \prod_i p_i^{e_i}$ olsun. Çin kalan teoremi, bütün $i$'ler için $n \equiv da_i \pmod{p_i^{e_i}}$ olan bir $n$ verir.
3. *Bir payda seçin.* Bir $j \geq \frac{1}{2\varepsilon d}$ tam sayısıyla $e = 1 + jM$ olsun. $l \equiv n \pmod M$ ise $y = \frac le$ asallardaki bütün koşulları sağlar, çünkü $e \equiv 1 \pmod M$'dir.
4. *$a$'nın yakınına gidin.* Bu kesirlerin birinden sonrakine uzaklığı $\frac Me < 2\varepsilon d$'dir. $da$'ya en yakın olanın uzaklığı en çok $\varepsilon d$'dir ve $x = \frac yd$'nin $a$'ya uzaklığı en çok $\varepsilon$'dur.

::: algorithm alg:labs-approximate ($\mathbb{Q}$'nun birkaç yerinde yaklaşım)
Girdi: farklı $p_i$ asalları ve $k_i \geq 1$ ile $(p_i, a_i, k_i)$ koşulları, bir $a$ hedefi ve $\varepsilon > 0$. Çıktı: @eq:labs-task koşullarını sağlayan bir $x$ rasyonel sayısı.

```go file=examples/T5/places/places.go region=approximate
// Cond asks for |x - A|_P <= P^-K with a prime P and K >= 1.
type Cond struct {
    P int64
    A *big.Rat
    K int
}

// Approximate returns a rational number x that satisfies all conditions, for
// different primes, and |x - a| <= eps on the real line, for eps > 0.
func Approximate(conds []Cond, a, eps *big.Rat) *big.Rat {
    d := big.NewInt(1) // d times each c.A has no c.P in the denominator
    for _, c := range conds {
        d.Mul(d, pow(c.P, order(c.A.Denom(), c.P)))
    }
    dr := new(big.Rat).SetInt(d)
    n, m := big.NewInt(0), big.NewInt(1) // d*x = n mod m is the congruence so far
    for _, c := range conds {
        q := pow(c.P, c.K+order(d, c.P))
        y := new(big.Rat).Mul(dr, c.A)
        u := new(big.Int).Sub(new(big.Int).Mul(y.Num(), inverse(y.Denom(), q)), n)
        u.Mod(u.Mul(u, inverse(m, q)), q)
        n.Add(n, u.Mul(u, m))
        m.Mul(m, q)
    }
    // the fractions l/e with l = n mod m have the distance m/e <= 2*eps*d
    half := new(big.Rat).Quo(big.NewRat(1, 2), new(big.Rat).Mul(eps, dr))
    e := ceil(half)
    e.Add(e.Mul(e, m), big.NewInt(1)) // e = 1 mod m
    w := new(big.Rat).Mul(new(big.Rat).Mul(a, dr), new(big.Rat).SetInt(e))
    w.Quo(w.Sub(w, new(big.Rat).SetInt(n)), new(big.Rat).SetInt(m))
    l := nearest(w)
    l.Add(l.Mul(l, m), n)
    return new(big.Rat).SetFrac(l, e.Mul(e, d))
}
```
:::

`order` fonksiyonu bir asalın bir tam sayıdaki üssünü, `inverse` $q$ modülünde bir tersi, `nearest` ise en yakın tam sayıyı döndürür.

::: example ex:labs-approximate (Daha küçük bir payda)
@eq:labs-three-wishes içindeki koşullar için $d = 1$, $M = 72$, $n = 65$ ve $\varepsilon = \frac{1}{100}$'dür. Demek ki $j = 50$ ve $e = 1 + 50 \cdot 72 = 3601$'dir. $1800.5$'e yakın bir $l \equiv 65 \pmod{72}$ gerekir ve bu $l = 65 + 24 \cdot 72 = 1793$'tür. Cevap $\frac{1793}{3601} = 0.4979\dots$'dur ve paydası, @ex:labs-2657 örneğindeki $5329$'dan küçüktür.
:::

Payda yaklaşık $\frac{M}{2\varepsilon}$'dur. Demek ki doğruluğun her basamağı cevapta bir basamağa mal olur.

## Bir fonksiyonun mertebeleri

$\frac gh \in \mathbb{F}_p(t)$ için $g$ ve $h$'yi, derecesi $1$ olan, sonra derecesi $2$ olan bütün monik polinomlara ve böyle devam ederek, olabildiğince çok kez bölüyoruz. Geriye kalanı bölen bir $q$ polinomu indirgenemezdir, çünkü derecesi daha küçük olan bütün çarpanlar gitmiştir. $2d$, geriye kalanın derecesinden büyük olduğunda geriye kalan ya sabittir ya da indirgenemezdir.

::: algorithm alg:labs-orders (Bir rasyonel fonksiyonun mertebeleri)
Girdi: $\mathbb{F}_p$ üzerinde sıfırdan farklı $g, h$ polinomları. Çıktı: $\frac gh$'nin mertebesinin $0$'dan farklı olduğu yerler, dereceleri ve mertebelerle birlikte. $g$ ve $h$'yi aşağıdaki programla çarpanlarına ayırıyoruz. $P$'deki mertebe, $g$'deki üs eksi $h$'deki üstür, $\infty$'daki mertebe ise $\deg h - \deg g$'dir.

```go file=examples/T5/places/places.go region=orders
// Place is a place of F_p(t) with the order of a function there. The place at
// infinity has P = nil and the degree 1.
type Place struct {
    P        Poly
    Deg, Ord int
}

// Factor returns the monic irreducible factors of g != 0 with their exponents.
func Factor(g Poly, p int) []Place {
    var places []Place
    for d := 1; 2*d < len(g); d++ { // while 2d <= deg g
        for k := 0; ; k++ {
            q := monic(d, k, p)
            if q == nil {
                break
            }
            n := 0
            for quo, r := divmod(g, q, p); len(r) == 0; quo, r = divmod(g, q, p) {
                g, n = quo, n+1
            }
            if n > 0 {
                places = append(places, Place{q, d, n})
            }
        }
    }
    if len(g) > 1 { // no factor of degree <= deg(g)/2 is left
        c := inverseMod(g[len(g)-1], p)
        places = append(places, Place{Mul(g, Poly{c}, p), len(g) - 1, 1})
    }
    return places
}
```
:::

`monic` fonksiyonu derecesi $d$ olan monik polinomları listeler, `divmod` ise kalanlı böler. Süre, $n$ derecesi için $p^{n/2}$ gibi büyür, dolayısıyla bu, küçük örnekler için bir yöntemdir. Test, çarpım formülünü $\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerinde $200$ rastgele fonksiyon için kontrol eder.

::: check chk:labs-computing
1. $e$ yalnızca $M$ ile aralarında asalsa ve $M$ modülünde $1$ değilse üçüncü adım neden geçersizdir?
2. Dört adımı $\lvert x - 1 \rvert_3 \leq \frac13$ ve $\lvert x - 10 \rvert_\infty \leq \frac12$ için kullanın.
3. @alg:labs-orders neden $q$ polinomunun indirgenemez olup olmadığını test etmez?
:::
