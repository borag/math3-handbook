---
title: "Sıçramaları bir polinomdan okumak"
source: content/T5-local-fields/07-ramification-groups/09-lrmg-computing.md
source_hash: "83341cb9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dallanma gruplarının tanımı otomorfizmalardan söz eder. Uygulamada bir cisim bir polinomla verilir ve otomorfizmalar bilinmez. Tam dallanan bir genişleme için Newton çokgeni yine de bütün sıçramaları gösterir.

$L/K$, derecesi $n$ olan tam dallanan bir genişleme olsun ve $g(x) = \sum_i a_ix^i$, bir $\Pi$ yerel üretecinin minimal polinomu olsun. Bu bir Eisenstein polinomudur. Şunu düşünüyoruz:
$$ h(x) = \frac{g(\Pi x + \Pi)}{\Pi^n} = \sum_{j = 1}^n c_jx^j . $$ {#eq:lrmg-shifted}
Bunun kökleri, $\Pi$'nin $\Pi'$ eşlenikleri için $\frac{\Pi'}\Pi - 1$ sayılarıdır. Demek ki $0$ bir köktür ve $L/K$ ayrılabilir ise basit bir köktür. $1 \leq j \leq n$ olmak üzere $(j, v_L(c_j))$ noktalarının Newton çokgeni, $g(x)$'in *dallanma çokgeni*dir.

::: proposition prop:lrmg-ramification-polygon (Dallanma çokgeni) {lean="none: the statement uses the ramification polygon, which this library has not stated yet"}
$L/K$, derecesi $n$ olan, tam dallanan ayrılabilir bir genişleme olsun.

1. $1 \leq j \leq n$ için
$$ v_L(c_j) = \min_{j \leq i \leq n} \Bigl( n\,v_K\bigl( \tbinom ij a_i \bigr) + i - n \Bigr) . $$ {#eq:lrmg-polygon-points}
2. $L/K$, grubu $G$ olan bir Galois genişlemesi ise çokgenin bütün eğimleri $\leq 0$ olan tam sayılardır. $m \geq 0$ için eğimi $-m$ olan kenarın uzunluğu $\lvert G_m \rvert - \lvert G_{m + 1} \rvert$'dir. Böyle bir kenar yoksa $G_m = G_{m + 1}$'dir.
:::

::: proof
*Madde 1.* $a_i(\Pi x + \Pi)^i = a_i\Pi^i(x + 1)^i$'yi açıyoruz ve şunu elde ediyoruz:
$$ c_j = \sum_{i = j}^n \binom ij a_i\Pi^{i - n} . $$
$\binom ij a_i$ sayısı $K$'dedir, dolayısıyla $v_L$ değerlemesi $n$'nin bir katıdır ya da $\infty$'dur. O hâlde $0$ olmayan terimlerin değerlemeleri $n$ modülünde farklı sınıflardadır. En küçüğü toplamın değerlemesidir.

*Madde 2.* $h(x)$'in sıfırdan farklı kökleri, $\sigma \neq 1$ olmak üzere $n - 1$ tane $\frac{\sigma(\Pi)}\Pi - 1$ sayısıdır. @eq:lrmg-i-uniformizer gereğince böyle bir sayının değerlemesi $i_G(\sigma) - 1$'dir. @thm:lext-newton-polygon gereğince $\frac{h(x)}x$'in çokgeninin eğimi $-m$ olan kenarının uzunluğu, değerlemesi $m$ olan köklerin sayısıdır. $h(x)$'in çokgeni bunun $1$ sağa taşınmış hâlidir. $i_G(\sigma) - 1 = m$ ise $\sigma \in G_m$ ve $\sigma \notin G_{m + 1}$ demektir.
:::

Demek ki $L$'de aritmetik yapmak gerekmez: katsayıların ve binom katsayılarının değerlemeleri yeter.

::: example ex:lrmg-polygon-eight ($\mathbb{Q}_2(\zeta_8)$'in çokgeni)
$\zeta - 1$'in minimal polinomu $(x + 1)^4 + 1 = x^4 + 4x^3 + 6x^2 + 4x + 2$'dir. Burada $n = 4$ ve $v_L(2) = 4$'tür. $j = 2$ için terimler şunlardır: $4 + 2 - 4 = 2$ ile $a_2 = 6$, $8 + 3 - 4 = 7$ ile $3a_3 = 12$ ve $4$ ile $6a_4 = 6$. Demek ki $v_L(c_2) = 2$'dir. Aynı biçimde dört nokta şunlardır:
$$ (1, 5), \quad (2, 2), \quad (3, 7), \quad (4, 0) . $$
Çokgenin, uzunluğu $1$ ve eğimi $-3$ olan bir kenarı ve uzunluğu $2$ ve eğimi $-1$ olan bir kenarı vardır. Demek ki $\lvert G_4 \rvert = 1$, $\lvert G_3 \rvert = \lvert G_2 \rvert = 2$ ve $\lvert G_1 \rvert = \lvert G_0 \rvert = 4$'tür.
:::

$L/K$ Galois değilse çokgenin yine bir anlamı vardır, ama eğimleri kesir olabilir.

::: example ex:lrmg-polygon-cubic ($\mathbb{Q}_3$ üzerinde iki kübik cisim)
$g(x) = x^3 - 3$ için yalnızca $a_3$ ve $a_0$, $0$'dan farklıdır. Demek ki $c_1 = c_2 = 3$ ve $c_3 = 1$'dir; noktalar $(1, 3)$, $(2, 3)$, $(3, 0)$'dır. @fig:lrmg-polygon içindeki çokgenin, eğimi $-\frac32$ olan tek bir kenarı vardır. İki kökün $L = \mathbb{Q}_3(\sqrt[3]3)$'ün normalleştirmesindeki değerlemesi $\frac32$'dir. $M$ Galois kapanışı için $e(M/L) = 2$'dir. Demek ki değerlemeleri $v_M = 3$'tür ve bu, @ex:lrmg-s3 örneğindeki $3$ sıçramasıdır.

$g(x) = (x + 2)^3 - 2 = x^3 + 6x^2 + 12x + 6$ için noktalar $(1, 1)$, $(2, 2)$ ve $(3, 0)$'dır. Eğim $-\frac12$'dir. $M$'de bu, yine @ex:lrmg-s3 örneğindeki gibi, $1$ değerlemesini verir.
:::

::: figure fig:lrmg-polygon {fig=t5-lrmg-polygon width=0.8}
$x^3 - 3$'ün $\mathbb{Q}_3$ üzerindeki dallanma çokgeni. Noktalar $(1, 3)$, $(2, 3)$ ve $(3, 0)$'dır. Biricik kenarın uzunluğu $2$ ve eğimi $-\frac32$'dir. Demek ki $x^3 - 3$, $\mathbb{Q}_3$'ün bir Galois genişlemesini vermez.
:::

::: algorithm alg:lrmg-breaks (Dallanma gruplarının mertebeleri)
Girdi: derecesi $n$ olan ve kökü bir $L/K$ Galois genişlemesini üreten bir $g(x) = \sum_i a_ix^i$ Eisenstein polinomu. Çıktı: ilk $1$'e kadar $G_0, G_1, \dots$'in mertebeleri.

1. $j = 1, \dots, n$ için $v_L(c_j)$'yi @eq:lrmg-polygon-points ile hesaplayın.
2. $(j, v_L(c_j))$ noktalarının alt dışbükey örtüsünün kenarlarını @alg:lext-newton-polygon ile bulun.
3. Bir eğim tam sayı değilse durun: genişleme Galois değildir.
4. $m = 0, 1, 2, \dots$ için $\lvert G_m \rvert$, $1$ ile eğimi $\leq -m$ olan bütün kenarların uzunluklarının toplamı olsun. İlk $1$'den sonra durun.
:::

3\. adımdaki test, girdideki hataların bazılarını bulur, hepsini bulmaz. $\mathbb{Q}_2(\sqrt[4]2)$ cismi $\mathbb{Q}_2$ üzerinde Galois değildir, ama $x^4 - 2$'nin noktaları $(1, 8)$, $(2, 4)$, $(3, 8)$, $(4, 0)$'dır ve eğimleri $-4$ ve $-2$ tam sayılarıdır.

$L/K$ tam dallanmıyorsa $L_0$ cismi üzerinde bir Eisenstein polinomu kullanırız. $m \geq 0$ olan $G_m$ grupları değişmez.

```go file=examples/T5/ramify/ramify.go region=polygon
// Side is a side of the ramification polygon. Its slope is -Num/Den, and Len
// roots of the polynomial g(Pi x + Pi) have the valuation Num/Den.
type Side struct{ Num, Den, Len int }

// Points returns the valuations v_L(c_j) for j = 1, ..., n, where c_j is the
// coefficient of x^j in g(Pi x + Pi)/Pi^n. The polynomial g has the
// coefficients a[0], ..., a[n], and it is an Eisenstein polynomial for p.
func Points(p int64, a []*big.Int) []int {
    n := len(a) - 1
    c := make([]int, n+1)
    for j := 1; j <= n; j++ {
        c[j] = inf
        for i := j; i <= n; i++ {
            b := new(big.Int).Binomial(int64(i), int64(j))
            if v := val(b.Mul(b, a[i]), p); v < inf {
                c[j] = min(c[j], n*v+i-n)
            }
        }
    }
    return c[1:]
}

// Polygon returns the sides of the lower convex hull, from left to right.
func Polygon(c []int) []Side {
    var out []Side
    for j := 0; j+1 < len(c); {
        k := j + 1
        for i := k + 1; i < len(c); i++ { // the smallest slope, and the longest side
            if (c[i]-c[j])*(k-j) <= (c[k]-c[j])*(i-j) {
                k = i
            }
        }
        out = append(out, Side{c[j] - c[k], k - j, k - j})
        j = k
    }
    return out
}
```

```go file=examples/T5/ramify/ramify.go region=orders
// Orders returns the orders of G_0, G_1, ..., up to the first group of order 1.
// It fails if a slope is not a whole number: then the field is not Galois.
func Orders(p int64, a []*big.Int) ([]int, error) {
    g := []int{len(a) - 1}
    sides := Polygon(Points(p, a))
    for m := 1; g[m-1] > 1; m++ {
        order := 1
        for _, s := range sides {
            if s.Num%s.Den != 0 {
                return nil, fmt.Errorf("ramify: slope -%d/%d, not a Galois extension", s.Num, s.Den)
            }
            if s.Num >= m*s.Den {
                order += s.Len
            }
        }
        g = append(g, order)
    }
    return g, nil
}
```

İkinci algoritma, Herbrand fonksiyonunu mertebelerden hesaplar. Kesin kesirler kullanıyoruz.

::: algorithm alg:lrmg-herbrand (Herbrand fonksiyonu)
Girdi: $G_0, \dots, G_s$'nin $g_0 \geq g_1 \geq \dots \geq g_s = 1$ mertebeleri ve bir $u \geq 0$ kesri. Çıktı: $\varphi_{L/K}(u)$ ya da verilen bir $v \geq 0$ için $\psi_{L/K}(v)$.

1. $\varphi_{L/K}(u)$ için, $u$'ya ulaşılana kadar, $m = 1, 2, \dots$ olmak üzere $m - 1$'den $m$'ye olan aralıklardan geçin. Uzunluğu $\lambda$ olan bir parça $\lambda\frac{g_m}{g_0}$ ekler. Son gruptan sonra eğim $\frac1{g_0}$'dır.
2. $\psi_{L/K}(v)$ için aynı aralıklardan geçin. $v$'nin geri kalanı $\frac{g_m}{g_0}$'dan büyük ve $g_m > 1$ olduğu sürece onu çıkarın ve sonuca $1$ ekleyin. En sonda geri kalanın $\frac{g_0}{g_m}$ ile çarpımını ekleyin.
:::

```go file=examples/T5/ramify/ramify.go region=herbrand
// Phi returns Herbrand's function at u. The orders of G_0, G_1, ... are g, and
// the last one is 1.
func Phi(g []int, u *big.Rat) *big.Rat {
    if u.Sign() <= 0 {
        return new(big.Rat).Set(u)
    }
    sum, rest := new(big.Rat), new(big.Rat).Set(u)
    one := big.NewRat(1, 1)
    for m := 1; rest.Sign() > 0; m++ {
        step, slope := rest, big.NewRat(1, int64(g[0]))
        if m < len(g)-1 {
            slope = big.NewRat(int64(g[m]), int64(g[0]))
            if rest.Cmp(one) > 0 {
                step = one
            }
        }
        sum.Add(sum, new(big.Rat).Mul(step, slope))
        rest = new(big.Rat).Sub(rest, step)
    }
    return sum
}

// Psi returns the inverse of Phi at v.
func Psi(g []int, v *big.Rat) *big.Rat {
    if v.Sign() <= 0 {
        return new(big.Rat).Set(v)
    }
    u, rest := new(big.Rat), new(big.Rat).Set(v)
    for m := 1; ; m++ {
        order := 1
        if m < len(g) {
            order = g[m]
        }
        slope := big.NewRat(int64(order), int64(g[0]))
        if order == 1 || rest.Cmp(slope) <= 0 {
            return u.Add(u, new(big.Rat).Quo(rest, slope))
        }
        rest.Sub(rest, slope)
        u.Add(u, big.NewRat(1, 1))
    }
}
```

Testler, $p \leq 11$ ile bütün $p^n \leq 128$ için $\mathbb{Q}_p(\zeta_{p^n})$'nin mertebelerini @prop:lrmg-cyclotomic ile karşılaştırır. En büyük derecede, yani $p^n = 121$ için, polinomun derecesi $110$'dur. Ayrıca kuleler için formülü kontrol ederler ve $\mathbb{Q}_2$'nin yedi kuadratik genişlemesinin norm gruplarını, $2^{10}$ modülünde $x$ ve $y$ arayarak bulurlar.

::: check chk:lrmg-computing
1. $x^2 - 2x - 2$'nin $\mathbb{Q}_2$ üzerindeki dallanma çokgenini hesaplayın. Bu hangi cisimdir?
2. $c_n = 1$ ve $v_L(c_1) = v_L(g'(\Pi)) - (n - 1)$ olduğunu gösterin.
3. $\varphi(1) = 1$, $\varphi(3) = \frac32$ ve $3$'ten sonra $\frac18$ eğimi hangi $g_0, g_1, \dots$ mertebelerine aittir?
:::
