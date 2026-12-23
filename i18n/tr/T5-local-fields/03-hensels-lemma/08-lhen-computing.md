---
title: "Bilgisayarla çarpanlara ayırma"
source: content/T5-local-fields/03-hensels-lemma/08-lhen-computing.md
source_hash: "f5a60f86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:lhen-factorization teoreminin ispatı her adımda tek bir basamak belirler. Bir bilgisayar, $ag + bh = 1$ bağıntısını da yükseltirse, her adımda basamakların sayısını iki katına çıkarabilir.

::: algorithm alg:lhen-lift (Bir çarpanlara ayrılışı, iki katına çıkan duyarlıkla yükseltmek)
Girdi: $f \in \mathbb{Z}[x]$, bir $p$ asalı, $p$ modülünde aralarında asal olan ve $g$ monik, $f \equiv gh \pmod p$ ve $\deg h \leq \deg f - \deg g$ olan $g, h$ polinomları ve $n \geq 1$. Çıktı: @thm:lhen-factorization teoremindeki $g, h$ yükseltmeleri, $p^n$ modülünde.

1. Öklid algoritmasıyla $ag + bh \equiv 1 \pmod p$ olan $a, b$ bulun. $c = p$ koyun.
2. $p^n$, $c$'yi bölüyorsa 4. adıma gidin. Aksi hâlde $c^2$ modülünde çalışın: $r = f - gh$ koyun ve $\deg u < \deg g$ ile $br = sg + u$ biçiminde bölün. $g$ yerine $g + u$, $h$ yerine $h + ar + sh$ koyun.
3. Yeni $g, h$ ile $\varepsilon = ag + bh - 1$ koyun ve $b\varepsilon = sg + u$ biçiminde bölün. $b$ yerine $b - u$, $a$ yerine $a - a\varepsilon - sh$ koyun. $c$ yerine $c^2$ koyun ve 2. adıma gidin.
4. $p^n$ modülünde $g, h$'yi döndürün.

```go file=examples/T5/hensel/hensel.go region=lift
// Lift takes f = g h modulo the prime p with g monic and g, h coprime, and
// returns the lifted factors modulo p^n.
func Lift(f, g, h Poly, p int64, n int) (Poly, Poly) {
    q := big.NewInt(p)
    _, a, b := GCD(g, h, q) // a g + b h = 1 modulo p
    for e := 1; e < n; e *= 2 {
        q = new(big.Int).Mul(q, q)
        r := f.Add(g.Mul(h), -1)
        s, u := b.Mul(r).DivMod(g, q)
        g, h = g.Add(u, 1).Mod(q), h.Add(a.Mul(r), 1).Add(s.Mul(h), 1).Mod(q)
        d := a.Mul(g).Add(b.Mul(h), 1).Add(New(1), -1)
        s, u = b.Mul(d).DivMod(g, q)
        a, b = a.Add(a.Mul(d), -1).Add(s.Mul(h), -1).Mod(q), b.Add(u, -1).Mod(q)
    }
    q = new(big.Int).Exp(big.NewInt(p), big.NewInt(int64(n)), nil)
    return g.Mod(q), h.Mod(q)
}
```
:::

2\. adım $c^2$ modülünde neden doğrudur? $r$ polinomu $c$'ye bölünür; $g$ monik olduğundan $u$ ve $s$ de bölünür. @eq:lhen-step gereğince yeni çarpım şudur:
$$ (g + u)(h + ar + sh) = gh + (ag + bh)r + u(ar + sh) \equiv gh + r = f \pmod{c^2} . $$
3\. adımda yeni bağıntı şudur:
$$ (a - a\varepsilon - sh)g + (b - u)h = (1 + \varepsilon) - \varepsilon(ag + bh) = 1 - \varepsilon^2 \equiv 1 \pmod{c^2} . $$ {#eq:lhen-bezout-step}
Burada $sg + u = b\varepsilon$ eşitliğini kullandık. Demek ki $n$ basamak için yaklaşık $\log_2 n$ adım gerekir.

## p-adik tam sayılardan tam sayılara

$f \in \mathbb{Z}[x]$, çok katlı çarpanı olmayan monik bir polinom olsun. Onun $\mathbb{Z}$ üzerindeki çarpanlarını istiyoruz. Gauss lemması (@thm:pring-gauss-lemma) gereğince bunlar $\mathbb{Q}$ üzerindeki monik çarpanlardır. $\bar f \in \mathbb{F}_p[x]$'in hiçbir çok katlı çarpanı olmayacak biçimde bir $p$ asalı seçin, $\bar f$'yi çarpanlarına ayırın ve yükseltin. $f$'nin diskriminantını bölmeyen her asal uygundur. Bu, şunu verir:
$$ f = g_1g_2 \cdots g_r \qquad \text{şurada: } \mathbb{Z}_p[x] , $$ {#eq:lhen-local-factors}
burada her $g_i$ indirgenemezdir. $\mathbb{Q}_p[x]$'te tek türlü çarpanlama gereğince $\mathbb{Z}$ üzerindeki her monik çarpan, bazı $g_i$'lerin çarpımıdır. $g_i$'leri $p^n$ modülünde biliyoruz. Bu, bir tam sayı katsayıyı bilmek için ne zaman yeterlidir?

::: lemma lem:lhen-coefficient-bound (Bir çarpanın katsayılarının büyüklüğü) {lean="none: the proof needs bounds for the roots of a polynomial, which this library has not stated yet"}
$f(x) = x^d + a_{d - 1}x^{d - 1} + \dots + a_0 \in \mathbb{Z}[x]$ ve $M = \max \lvert a_i \rvert$ olsun. O zaman $f$'nin $\mathbb{Z}$ üzerindeki her monik çarpanının her katsayısının mutlak değeri, çarpanın derecesi en az $1$ ise, $(M + 2)^d$'den küçüktür.
:::

::: proof
$z \in \mathbb{C}$, $f$'nin bir kökü olsun. O zaman $\lvert z \rvert < M + 1$'dir. $\lvert z \rvert \leq 1$ ve $M \geq 1$ için bu geçerlidir, $M = 0$ için ise biricik kök $0$'dır. $\lvert z \rvert > 1$ ise
$$ \lvert z \rvert^d \leq M(1 + \lvert z \rvert + \dots + \lvert z \rvert^{d - 1}) = M\,\frac{\lvert z \rvert^d - 1}{\lvert z \rvert - 1} < \frac{M\lvert z \rvert^d}{\lvert z \rvert - 1} , $$
olur, dolayısıyla $\lvert z \rvert - 1 < M$'dir. Bir $\prod_{i = 1}^m(x - z_i)$ monik çarpanının katsayıları, $s_j$'ler $z_i$'lerin temel simetrik fonksiyonları olmak üzere, $\pm s_j$'dir. $\lvert s_j \rvert \leq \binom mj(M + 1)^j$'dir. Bu sayıların $j$ üzerinden toplamı $(M + 2)^m$'dir ve $m \geq 1$ için bu toplamın birden çok pozitif terimi vardır.
:::

$p^n > 2(M + 2)^d$ ise bir tam sayı katsayı, sınıfının $-p^n/2$ ile $p^n/2$ arasındaki biricik temsilcisidir. Demek ki yükseltilmiş çarpanların çarpımlarını, önce tek çarpandan, sonra iki çarpandan oluşanları ve böyle devam ederek deniyoruz. Her çarpımı bu aralığa indirgiyor ve $\mathbb{Z}$ üzerinde $f$'yi bölüp bölmediğini test ediyoruz.

::: algorithm alg:lhen-factor ($\mathbb{Z}$ üzerindeki çarpanlar)
Girdi: $p$ modülündeki indirgemesinin çok katlı çarpanı olmayan monik bir $f \in \mathbb{Z}[x]$ ve $p$ modülündeki indirgenemez çarpanlarının $q = p^n > 2(M + 2)^d$ modülündeki çarpanlara yükseltmeleri. Çıktı: $f$'nin $\mathbb{Z}$ üzerindeki indirgenemez çarpanları.

```go file=examples/T5/hensel/hensel.go region=recombine
// Recombine returns the irreducible monic factors over Z of the monic f. The
// list fs holds its factors modulo q, and q is larger than twice each
// coefficient of a factor over Z.
func Recombine(f Poly, fs []Poly, q *big.Int) (out []Poly) {
    for size := 1; 2*size <= len(fs); {
        g, rest := pick(f, fs, size, New(1), nil, q)
        if g == nil {
            size++
            continue
        }
        out, fs = append(out, g), rest
        f, _ = f.DivMod(g, nil)
    }
    return append(out, f)
}

// pick looks for size factors from fs whose product with g divides f over Z.
func pick(f Poly, fs []Poly, size int, g Poly, skipped []Poly, q *big.Int) (Poly, []Poly) {
    if size == 0 {
        g = g.Centered(q)
        if _, r := f.DivMod(g, nil); len(r) > 0 {
            return nil, nil
        }
        return g, append(append([]Poly{}, skipped...), fs...)
    }
    for i := 0; i+size <= len(fs); i++ {
        left := append(append([]Poly{}, skipped...), fs[:i]...)
        if d, rest := pick(f, fs[i+1:], size-1, g.Mul(fs[i]).Mod(q), left, q); d != nil {
            return d, rest
        }
    }
    return nil, nil
}
```
:::

::: example ex:lhen-recombine (5 modülünde üç çarpan, $\mathbb{Z}$ üzerinde iki)
$f(x) = x^6 - x^5 + 2x^4 + x^2 - x + 2$ olsun. $5$ modülünde bu, $x^2 + 2$, $x^2 + 3$ ve $x^2 - x + 2$'nin çarpımıdır ve üçü de indirgenemezdir. Burada $M = 2$ ve $2 \cdot 4^6 = 8192$'dir, dolayısıyla $5^6 = 15625$'e yükseltiyor ve şunları elde ediyoruz:
$$ x^2 - 1068 , \qquad x^2 + 1068 , \qquad x^2 - x + 2 . $$
İlk ikisi $f$'yi bölmez, çünkü $1068$, $2$ sabit terimini bölmez. Üçüncüsü böler. Kalan $x^4 + 1$ için öteki iki çarpan denenmiştir, dolayısıyla $x^4 + 1$, $\mathbb{Z}$ üzerinde indirgenemezdir ve $f(x) = (x^4 + 1)(x^2 - x + 2)$'dir. $1068$ sayısı, $5^6$ modülünde $-1$'in bir kareköküdür (@fig:lhen-recombine).
:::

::: figure fig:lhen-recombine {fig=t5-lhen-recombine width=0.95}
$x^6 - x^5 + 2x^4 + x^2 - x + 2$'nin çarpanları. Üstte: $5$ modülündeki indirgenemez çarpanlar. Ortada: bunların $5^6$ modülündeki, katsayıları en küçük büyüklükte olan yükseltmeleri. Altta: $\mathbb{Z}$ üzerindeki, her biri yükseltilmiş çarpanların bir çarpımı olan indirgenemez çarpanlar.
:::

Test edilecek çarpımların sayısı $2^r$ gibi büyüyebilir. $x^4 + 1$ polinomu $\mathbb{Z}$ üzerinde indirgenemezdir, ama her asal modülünde en az iki çarpanı vardır (@exr:lhen-quartic-every-prime). Her $s \geq 2$ için, derecesi $2^s$ olan ve her asal modülündeki çarpanlarının derecesi en çok $2$ olan indirgenemez polinomlar vardır. $s$ farklı asalın kareköklerinin bir toplamının minimal polinomu bir örnektir. Bunlar için arama yavaştır. Lenstra, Lenstra ve Lovász'ın yöntemi doğru çarpımları bir kafesin kısa vektörleriyle polinom zamanda bulur [@lenstralenstralovasz1982].

::: pitfall pit:lhen-precision (Bir ispat için yeterli basamak)
$\mathbb{Z}$ üzerinde $f$'yi bölen bir çarpım, duyarlık ne olursa olsun, bir çarpandır. Ama $f$'nin indirgenemez olduğu iddiası sınıra dayanır. $5^6$ yerine $5^1$ ile $x^2 - 6$ çarpanı için aday $x^2 - 1$ olurdu ve gerçek bir çarpanı kaçırırdık.
:::

::: check chk:lhen-computing
1. @alg:lhen-lift algoritması $n = 1000$ için kaç adım gerektirir? @thm:lhen-factorization teoreminin ispatı $c = p$ ile kaç adım gerektirir?
2. $\mathbb{Z}$ üzerinde derecesi $5$ olan monik bir polinom, $3$ modülünde dereceleri $2$ ve $3$ olan indirgenemez çarpanların, $7$ modülünde ise dereceleri $1$ ve $4$ olan indirgenemez çarpanların çarpımıdır. İki indirgemenin de çok katlı çarpanı yoktur. $\mathbb{Z}$ üzerinde ne çıkar?
3. $x^4 + 4$'ün $5$ modülündeki çarpanlarını bulun ve bunları birleştirerek $\mathbb{Z}$ üzerindeki çarpanları elde edin.
:::
