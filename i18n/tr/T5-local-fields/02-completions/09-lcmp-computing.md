---
title: "Belli bir duyarlıkla hesaplamak"
source: content/T5-local-fields/02-completions/09-lcmp-computing.md
source_hash: "d3eca9cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki halka için bir tür

Bir bilgisayar $x \in \mathcal{O}_K$'yi ilk $N$ basamağı olarak, yani $\pi^N$ modülünde bir sınıf olarak saklar. @prop:lcmp-limit gereğince sınıfların toplamları ve çarpımları tanımlıdır. $\mathbb{Z}_p$ ve $\mathbb{F}_p[[t]]$ için ikisini de tek bir program yapar. Program $\sum_{i + j = n} x_iy_j$ toplamlarını hesaplar ve onları basamaklara dönüştürür. Aralarında yalnızca bir fark vardır: @fig:lcmp-opening içindeki gibi, elde.

```go file=examples/T5/completion/completion.go region=ring
// Ring is Z_p if Carry is true and F_p[[t]] if it is false.
type Ring struct {
    P     int
    Carry bool
}

// Elem holds the first digits of an element. Its length is the precision.
type Elem []int

// digits turns a list of sums, one for each power of the uniformizer, into digits.
func (r Ring) digits(sums []int) Elem {
    x, carry := make(Elem, len(sums)), 0
    for n, s := range sums {
        s += carry
        x[n] = ((s % r.P) + r.P) % r.P
        if r.Carry {
            carry = (s - x[n]) / r.P
        }
    }
    return x
}

// Mul returns the product to the smaller of the two precisions.
func (r Ring) Mul(x, y Elem) Elem {
    sums := make([]int, min(len(x), len(y)))
    for i := range sums {
        for j := range len(sums) - i {
            sums[i+j] += x[i] * y[j]
        }
    }
    return r.digits(sums)
}
```

$q = p^d$ olan $\mathbb{F}_q[[t]]$ için yalnızca tek tek basamakların aritmetiği değişir: bunlar $p$ modülünde sayılar yerine $\mathbb{F}_q$'nun elemanlarıdır.

Ya ters? @eq:lcmp-inverse-distance gereğince $\lvert x - y \rvert \leq \lvert \pi \rvert^N$ olan birimler için $\lvert x^{-1} - y^{-1} \rvert = \lvert x - y \rvert \leq \lvert \pi \rvert^N$'dir. Demek ki bir birimin ilk $N$ basamağı, tersinin ilk $N$ basamağını belirler ve hiçbir basamak kaybolmaz.

## İkiye katlayarak ters

$u^{-1}$'in basamaklarını, @sec:lcmp-opening kısmındaki gibi, birer birer bulabilirdik. Her adımda basamak sayısını ikiye katlamak daha hızlıdır.

::: algorithm alg:lcmp-inverse (Bir birimin tersi)
1. bir $u \in \mathcal{O}_K$ biriminin ilk $N$ basamağı verilsin
2. $uw \equiv 1 \pmod \pi$ olan $w \in S$'yi bulun ve $n = 1$ koyun
3. $n < N$ olduğu sürece: $n$ yerine $\min(2n, N)$ ve sonra $w$ yerine $\pi^n$ modülünde $w(2 - uw)$ koyun
4. çıktı olarak $u^{-1}$'in ilk $N$ basamağı olan $w$'yi verin
:::

::: proposition prop:lcmp-inverse (Basamak sayısı ikiye katlanır)
$uw \equiv 1 \pmod{\pi^n}$ ise $w' = w(2 - uw)$, $uw' \equiv 1 \pmod{\pi^{2n}}$ denkliğini sağlar. Demek ki algoritma doğrudur ve 3. adım $\lceil \log_2 N \rceil$ kez çalışır.
:::

::: proof
$\lvert h \rvert \leq \lvert \pi \rvert^n$ olmak üzere $uw = 1 + h$ olsun. O zaman $uw' = (1 + h)(1 - h) = 1 - h^2$ ve $\lvert h^2 \rvert \leq \lvert \pi \rvert^{2n}$ olur. 3. adımdaki $\pi^n$ modülünde indirgeme, $uw$'yi yalnızca $\pi^n$'nin bir katı kadar değiştirir. $r$ turdan sonra $n = \min(2^r, N)$'dir.
:::

::: lean prop:lcmp-inverse
:::

```go file=examples/T5/completion/completion.go region=inverse
// Inverse returns 1/u to the precision of u. Each round doubles the number of correct digits.
func (r Ring) Inverse(u Elem) (Elem, error) {
    if len(u) == 0 || u[0] == 0 {
        return nil, errors.New("not a unit")
    }
    w := Elem{invMod(u[0], r.P)}
    for len(w) < len(u) {
        n := min(2*len(w), len(u))
        w = append(w, make(Elem, n-len(w))...)
        uw := r.Mul(u[:n], w)
        w = r.Mul(w, r.Add(r.Int(2, n), r.Neg(uw)))
    }
    return w, nil
}
```

::: example ex:lcmp-inverse (Her halkada bir ters)
$\mathbb{Z}_5$'te $u = 3$ olsun. $w = 2$ ile başlarız, çünkü $3 \cdot 2 = 6 = 1 + 5$'tir. Bir sonraki değer $2(2 - 6) = -8 \equiv 17 \pmod{25}$'tir ve $3 \cdot 17 = 51 = 1 + 2 \cdot 25$'tir. Ondan sonraki $17(2 - 51) = -833 \equiv 417 \pmod{625}$'tir ve $3 \cdot 417 = 1251 = 1 + 2 \cdot 625$'tir. 417'nin basamakları, @ex:lcmp-digit-sets örneğindeki gibi, $2, 3, 1, 3$'tür.

$\mathbb{F}_2[[t]]$'de $u = 1 + t + t^2$ olsun. Karakteristik 2'de adım $w \mapsto -uw^2 = uw^2$'dir. Bu $1$'i, sonra $t^2$ modülünde $1 + t$'yi, sonra $t^4$ modülünde $(1 + t + t^2)(1 + t^2) \equiv 1 + t + t^3$'ü verir. Bunlar @ex:lcmp-fibonacci örneğinin $1, 1, 0, 1$ basamaklarıdır.
:::

@fig:lcmp-inverse, algoritmayı her adımda tek bir basamak bulan yöntemle karşılaştırır.

::: figure fig:lcmp-inverse {fig=t5-lcmp-inverse width=0.8}
Her adımdan sonra $\mathbb{Z}_5$'te $\frac13$'ün doğru basamaklarının sayısı, logaritmik bir ölçekte. Her iki yöntem de $w = 2$ ile başlar. Düz doğru üzerindeki noktalar @alg:lcmp-inverse algoritmasına, alttaki eğri üzerindekiler her adımda tek bir basamak bulan yönteme aittir.
:::

1000 basamak için ikiye katlama 10 adım gerektirir. Son adımda 1000 basamaklı elemanların iki çarpması vardır ve ondan önceki bütün adımlar birlikte sonuncusundan daha az tutar. $x = \pi^mu$ için $m$'yi ve $u$'nun basamaklarını saklarız. O zaman $x^{-1} = \pi^{-m}u^{-1}$'in bilinen basamak sayısı $x$'inki kadardır.

::: pitfall pit:lcmp-cancel (Çıkarmada basamak kaybolur)
$x$ ve $y$, $\pi^N$ modülünde bilinen ve ilk $m$ basamağı aynı olan birimler olsun. O zaman $x - y = \pi^mz$'dir ve $z$ yalnızca $\pi^{N - m}$ modülünde bilinir. $\mathbb{Q}_5$'te $x = 1 + 5^3$ ve $y = 1$, $5^4$ modülünde bilinsin. Fark $5^3z$'dir ve $z$'nin tek bir basamağını biliriz. Demek ki $x$ ve $y$'nin dört bilinen basamağı olduğu hâlde $\frac{1}{x - y}$'nin bilinen tek bir basamağı vardır.
:::

::: check chk:lcmp-computing
1. $\mathbb{Z}_3$'te $3^4$ modülünde $\frac17$'yi bulmak için algoritmayı kullanın.
2. 50 basamak için 3. adım kaç tur gerektirir?
3. $u$ bir birim değilse algoritma ne yapar?
:::
