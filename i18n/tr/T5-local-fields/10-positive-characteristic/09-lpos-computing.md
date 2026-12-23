---
title: "Sağ sütunda hesap"
source: content/T5-local-fields/10-positive-characteristic/09-lpos-computing.md
source_hash: "510e4ddc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesin hesap $\mathbb{F}_q[t]$'de $\mathbb{Z}$'dekinden kolaydır, çünkü elde yoktur ve katsayılar büyümez. Bu kısımda iki algoritma vardır: @sec:lpos-artin-schreier kısmının indirgenmiş biçimi ve @sec:lpos-zeta kısmının L-fonksiyonu. Programlar $q = p$ içindir. $q = p^f$ için yalnızca sabitlerin aritmetiği değişir.

## İndirgenmiş biçim

::: algorithm alg:lpos-reduce (Bir sağ tarafın indirgenmiş biçimi)
Girdi: kutbunun mertebesi en çok $N$ olan bir $a \in \mathbb{F}_q((t))$. Çıktı: $a$'nın $K/\wp(K)$'deki sınıfının indirgenmiş elemanı.

1. $t$'nin pozitif kuvvetlerini içeren bütün terimleri atın.
2. $i = N, N - 1, \dots, 1$ için: $p \mid i$ ise $c^p = a_{-i}$ olan $c$'yi $t^{-i/p}$'nin katsayısına ekleyin ve $a_{-i} = 0$ koyun. $q = p^f$ için $c = a_{-i}^{p^{f - 1}}$'dir.
3. $a_0$ sabitinin yerine $\operatorname{Tr}(a_0)c_0$ koyun.
:::

Algoritma, @thm:lpos-artin-schreier teoreminin ispatıdır. Döngü büyük $i$'den küçüğe doğru gider, dolayısıyla $i$'den $\frac ip$'ye taşınan bir terime yeniden bakılır. $q = p$ için $c = a_{-i}$ ve $\operatorname{Tr}(a_0) = a_0$'dır.

```go file=examples/T5/funcfield/funcfield.go region=reduce
// Reduce returns the reduced element in the class of a modulo z^p - z over
// F_p((t)). The entry i of a and of the result is the coefficient of t^(-i).
// The terms with positive powers of t do not change the class.
func Reduce(p int, a []int) []int {
    r := append([]int{0}, a...)[1:]
    for i := len(r) - 1; i > 0; i-- {
        if i%p == 0 {
            r[i/p] = (r[i/p] + r[i]) % p
            r[i] = 0
        }
    }
    return trim(r)
}

// Break returns the break m of y^p - y = a and the exponent of the different.
// It returns -1, 0 for an unramified extension of degree p, and ok = false if
// the equation has its roots in F_p((t)).
func Break(p int, a []int) (m, d int, ok bool) {
    r := Reduce(p, a)
    switch len(r) {
    case 0:
        return 0, 0, false
    case 1:
        return -1, 0, true
    }
    m = len(r) - 1
    return m, (p - 1) * (m + 1), true
}
```

Dallanmamış bir genişleme için sıçrama $-1$'dir, çünkü o zaman $G_{-1} = G$ grubunun ilk sıçraması $-1$'dedir. İndirgenmiş biçim $0$ ise denklemin kökleri $K$'dedir ve genişleme yoktur.

## Semboller ve L-fonksiyonları

@cor:lpos-jacobi, $\left(\frac ab\right)$ için, bir polinomu hiç çarpanlarına ayırmayan bir algoritma verir. Bu, işaretli en büyük ortak bölen algoritmasıdır.

::: example ex:lpos-symbol-steps (Bir sembolün adımları)
$q = 5$, $a = t^3 + 2$ ve $b = t^4 + t + 1$ olsun. Şimdi $\frac{q - 1}2 = 2$ çift sayıdır, dolayısıyla karşılıklılıktan işaret gelmez. Yalnızca, alttaki elemanın derecesi tek sayıyken başkatsayılar önemlidir.

1. $a$'nın derecesi $b$'ninkinden küçüktür ve $a$ moniktir. Demek ki $\left(\frac ab\right) = \left(\frac ba\right)$'dır. $a$ modülünde $t^4 = t \cdot t^3 \equiv -2t$'dir. Demek ki $b \equiv -t + 1 = -(t - 1)$'dir.
2. Alttaki $a$ elemanının derecesi tek sayı olan $3$'tür ve $\chi(-1) = 1$'dir. Demek ki $\left(\frac ba\right) = \left(\frac{t - 1}{t^3 + 2}\right) = \left(\frac{t^3 + 2}{t - 1}\right)$'dir.
3. $t = 1$'de $t^3 + 2$'nin değeri $3$'tür ve $\chi(3) = -1$'dir.

Demek ki $\left(\frac ab\right) = -1$'dir. $b$'nin indirgenemez olup olmadığını sormadık. İndirgenemezse $a$, $b$ modülünde bir kare değildir. Değilse bu yine geçerlidir, çünkü sembol $b$'nin bir asal çarpanı için $-1$'dir.
:::

::: algorithm alg:lpos-l-function (Sayarak L-fonksiyonu)
Girdi: tek sayı olan bir $q$ ve derecesi $n \geq 1$ olan karesiz bir $g \in \mathbb{F}_q[t]$. Çıktı: $L(u, g)$'nin $a_0, \dots, a_{n - 1}$ katsayıları.

1. $m = 0, \dots, n - 1$ için derecesi $m$ olan $q^m$ monik $a$ polinomunu dolaşın.
2. $\left(\frac ga\right)$'yı hesaplayın: üstteki elemanı alttakine kalanlı bölün, başkatsayıyı @eq:lpos-constant ile dışarı alın, @cor:lpos-jacobi ile iki elemanın yerlerini değiştirin ve alttaki eleman $1$ olana kadar yineleyin. Bir kalan $0$ ise sembol $0$'dır.
3. $a_m$ bu sembollerin toplamıdır.
:::

```go file=examples/T5/funcfield/funcfield.go region=symbol
// Chi returns 1, -1 or 0 if c is a nonzero square, no square, or 0 in F_p.
func Chi(p, c int) int {
    if c = power(p, c, (p-1)/2); c == p-1 {
        return -1
    }
    return c
}

// Symbol returns the quadratic symbol (a/b) for a monic polynomial b.
func Symbol(p int, a, b Poly) int {
    s := 1
    for b.Deg() > 0 {
        a = Rem(p, a, b)
        if len(a) == 0 {
            return 0
        }
        c := a[len(a)-1]
        if b.Deg()%2 == 1 {
            s *= Chi(p, c)
        }
        if (p-1)/2%2 == 1 && a.Deg()%2 == 1 && b.Deg()%2 == 1 {
            s = -s
        }
        a, b = b, Mul(p, a, Poly{inverse(p, c)})
    }
    return s
}
```

```go file=examples/T5/funcfield/funcfield.go region=lfunction
// LFunction returns the coefficients of L(u, g) for a squarefree polynomial g
// of degree n >= 1 over F_p with odd p.
func LFunction(p int, g Poly) []int {
    l := make([]int, max(1, g.Deg()))
    for m := range l {
        Monic(p, m, func(a Poly) { l[m] += Symbol(p, g, a) })
    }
    return l
}

// Monic calls f for each monic polynomial of degree m. The argument is valid
// only during the call.
func Monic(p, m int, f func(Poly)) {
    a := make(Poly, m+1)
    a[m] = 1
    for {
        f(a)
        i := 0
        for i < m && a[i] == p-1 {
            a[i] = 0
            i++
        }
        if i == m {
            return
        }
        a[i]++
    }
}
```

@prop:lpos-zeta gereğince $n$'den başlayarak katsayılar $0$'dır, dolayısıyla toplam sonlu ve kesindir. Adım sayısı yaklaşık $q^{n - 1}$'dir. Büyük bir cisim üzerindeki bir $y^2 = g(x)$ eğrisi için bu çok yavaştır. Çok daha hızlı yollar vardır ve T4 onlara geri döner.

::: example ex:lpos-all-cubics (Bütün kübik polinomlar)
$\mathbb{F}_3$ üzerinde derecesi $3$ olan $27 - 9 = 18$, $\mathbb{F}_5$ üzerinde $125 - 25 = 100$ monik karesiz polinom vardır. Bütün durumlarda $a_2 = q$'dur. Tablo her $a_1$'in kaç kez ortaya çıktığını gösterir.

| $a_1$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{F}_3$ üzerinde | $0$ | $1$ | $3$ | $3$ | $4$ | $3$ | $3$ | $1$ | $0$ |
| $\mathbb{F}_5$ üzerinde | $5$ | $10$ | $15$ | $10$ | $20$ | $10$ | $15$ | $10$ | $5$ |

Tablo simetriktir. $c$ bir kare değilse ve $g$ monik ve derecesi $3$ ise $g^*(x) = c^3g(\frac xc)$ de moniktir ve $\chi(g^*(x)) = -\chi(g(\frac xc))$'dir. Demek ki $a_1$ işaret değiştirir.

Kuadratik bir $1 + a_1u + qu^2$ polinomunun iki sıfırı da ancak ve ancak $a_1^2 \leq 4q$ ise yarıçapı $q^{-1/2}$ olan çemberin üzerindedir. Bu, $q = 3$ için $\lvert a_1 \rvert \leq 3$, $q = 5$ için $\lvert a_1 \rvert \leq 4$ demektir. Tablo iki sınıra da ulaşır ve onları hiç geçmez.
:::

## Carlitz polinomları

Pakette $C_a(x)$ için de bir fonksiyon vardır. Bir $\sum g_ix^{q^i}$ polinomu, $t$'nin $g_i$ polinomlarının bir listesidir. Bileşke için yalnızca $(gx^{q^j})^{q^i} = g^{q^i}x^{q^{i + j}}$ kuralı gerekir.

```go file=examples/T5/funcfield/funcfield.go region=carlitz
// Carlitz returns the coefficients of C_a(x) over F_p[t]. The entry i belongs
// to x^(p^i).
func Carlitz(p int, a Poly) []Poly {
    sum := make([]Poly, len(a))
    pow := []Poly{{1}} // C_1(x) = x
    for i, c := range a {
        for j, g := range pow {
            sum[j] = Add(p, sum[j], Mul(p, Poly{c}, g))
        }
        if i < a.Deg() {
            pow = Compose(p, []Poly{{0, 1}, {1}}, pow)
        }
    }
    return sum
}

// Compose returns f(g(x)) for two polynomials in x, x^p, x^(p^2), ...
func Compose(p int, f, g []Poly) []Poly {
    r := make([]Poly, len(f)+len(g)-1)
    for i, a := range f {
        for j, b := range g {
            for range i {
                b = Frobenius(p, b)
            }
            r[i+j] = Add(p, r[i+j], Mul(p, a, b))
        }
    }
    return r
}

// Frobenius returns a^p.
func Frobenius(p int, a Poly) Poly {
    if len(a) == 0 {
        return nil
    }
    r := make(Poly, p*a.Deg()+1)
    for i, c := range a {
        r[p*i] = c
    }
    return r
}
```

Testler, $\mathbb{F}_3$ ve $\mathbb{F}_5$ üzerinde derecesi en çok $3$ olan monik indirgenemez polinomların bütün ikilileri için karşılıklılık yasasını, Euler ölçütünden gelen sembollerle kontrol eder. $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerinde derecesi en çok $2$ olan bütün monik $a$ ve $b$'ler için $C_{ab}(x) = C_a(C_b(x))$'i ve derece $4$'e kadar @lem:lpos-carlitz lemmasının 3. maddesini kontrol ederler. Bir test daha, Terjanian'ın $h$ formunda $16$ modülündeki bütün kalanları dolaşır.

::: check chk:lpos-computing
1. @alg:lpos-reduce, $\mathbb{F}_2$ üzerinde $t^{-8} + t^{-6} + t^{-5} + t^{-4}$ için ne verir? Sıçramayı ve diferentin üssünü bulun.
2. $\mathbb{F}_3$ üzerinde $\left(\frac{t^2 + t + 2}{t^3 + 2t + 1}\right)$'i @alg:lpos-l-function algoritmasının adımlarıyla hesaplayın.
3. Derecesi $3$ olan monik karesiz bir $g$ için $y^2 = g(x)$'in $\mathbb{F}_5^2$'deki en büyük ve en küçük çözüm sayısını tablodan bulun.
:::
