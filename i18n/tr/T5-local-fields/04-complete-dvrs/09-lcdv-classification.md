---
title: "Bütün yerel cisimler"
source: content/T5-local-fields/04-complete-dvrs/09-lcdv-classification.md
source_hash: "ea8b0532"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki yerel cisim ailesiyle karşılaştık: sonlu genişlemeleriyle birlikte $\mathbb{Q}_p$ ve $\mathbb{F}_q((t))$. Başkası yoktur.

::: theorem thm:lcdv-classification (Yerel cisimlerin sınıflandırılması) {lean="none: Mathlib has local fields, but not their classification"}
$K$, karakteristiği $p$ olan $\mathbb{F}_q$ kalan sınıfı cismiyle bir yerel cisim olsun.

1. $K$'nin karakteristiği $0$ ise $K$, $\mathbb{Q}_p$'nin sonlu bir genişlemesidir. Derecesi, $q = p^f$ ile, $e_Kf$'dir.
2. $K$'nin karakteristiği pozitifse bu karakteristik $p$'dir ve $K \cong \mathbb{F}_q((t))$'dir.

Karakteristik $p$ ise $q$ sayısı ve $K$'nin karakteristiği $K$'yi izomorfizma farkıyla belirler.
:::

::: proof
Madde 1, @prop:lcdv-over-qp önermesidir. Madde 2'de $K$'nin karakteristiği $k$'ninkidir, dolayısıyla $K$ eşit karakteristiklidir ve $k$ sonludur, bu yüzden de mükemmeldir. Şimdi @thm:lcdv-equal-characteristic $K \cong k((t))$ verir. Sonlu bir cismi elemanlarının sayısı belirlediğinden son iddia 2. maddeden çıkar.
:::

Tersine, her $\mathbb{F}_q((t))$ bir yerel cisimdir (@prop:lcmp-laurent-field). $\mathbb{Q}_p$'nin her sonlu genişlemesi de bir yerel cisimdir. Bunun için mutlak değeri genişletmek gerekir ve Bölüm 5 bunu yapar. $0$ karakteristiğinde $(e_K, f)$ çifti $K$'yi belirlemez: $\mathbb{Q}_3(\sqrt3)$ ve $\mathbb{Q}_3(\sqrt{-3})$ cisimlerinin çifti aynı $(2, 1)$'dir ve bunların yalnızca birinin mertebesi $3$ olan bir elemanı vardır. Bölüm 6, her dereceden sonlu sayıda cisim olduğunu gösterir.

| | karakteristik $0$ | karakteristik $p$ |
| --- | --- | --- |
| cisim | $\mathbb{Q}_p$'nin sonlu genişlemesi | $\mathbb{F}_q((t))$ |
| $e_K$ | $\geq 1$ | $\infty$ |
| yüksek düzeylerde $p$-inci kuvvet | $n \mapsto n + e_K$ | $n \mapsto pn$ |
| $\mathbb{Z}_p$-modül olarak $U_K^{(1)}$ | $\mu_{p^r} \times \mathbb{Z}_p^d$ | sayılabilir çoklukta $\mathbb{Z}_p$'nin çarpımı |
| $K^\times/K^{\times p}$ | sonlu | sonsuz |
| $U_K^{(1)}$ üzerinde logaritma | var | yok |

$q$ sabit tutulurken $e_K$ büyüsün. O zaman @lem:lcdv-p-power gereğince, $0$ karakteristiğinde ilk düzeylerin davranışı $p$ karakteristiğindekidir. Daha fazlasını söyleyebiliriz. $p$ modülünde $(x + y)^{p^n} \equiv x^{p^n} + y^{p^n}$'dir, dolayısıyla @thm:lcdv-teichmuller gereğince $[a + b] \equiv [a] + [b] \pmod p$ olur. Demek ki $p$ modülünde basamaklar bir cisim oluşturur ve $\mathcal{O}_K/p\mathcal{O}_K \cong \mathbb{F}_q[t]/(t^{e_K})$'dir. Bu anlamda $\mathbb{F}_q((t))$, $0$ karakteristikli cisimlerin bir limitidir. Bölüm 10 bu düşünceyi kullanır.

## Sonlu bir duyarlıkla hesap yapmak

Bir bilgisayar $x \in \mathbb{Z}_p$'yi $p^N$ modülünde bilir. $[a]$ temsilcisi kolaydır: $p$-inci kuvveti yineleyin.

::: algorithm alg:lcdv-teichmuller (Teichmüller basamakları)
Girdi: bir $p$ asalı, bir $x$ tam sayısı ve $N \geq 1$. Çıktı: $x \equiv \sum [a_i]p^i \pmod{p^N}$ olan $a_0, \dots, a_{N - 1} \in \{0, \dots, p - 1\}$ basamakları.

1. Bir $a$ tam sayısı için, $p^N$ modülünde $[a]$'yı $a^{p^{N - 1}}$ olarak, üssü $p$ olan $N - 1$ kuvvetle hesaplayın.
2. $i = 0, \dots, N - 1$ için $a_i$, $x$'in $p$ modülündeki kalanı olsun. $x$ yerine $(x - [a_i])/p$ koyun.

```go file=examples/T5/units/units.go region=teichmuller
// Teichmuller returns the representative [a] in Z_p modulo p^n.
func Teichmuller(a, p int64, n int) *big.Int {
    q := Pow(p, n)
    x := new(big.Int).Mod(big.NewInt(a), q)
    for i := 1; i < n; i++ {
        x.Exp(x, big.NewInt(p), q)
    }
    return x
}

// TeichmullerDigits returns a_0, ..., a_(n-1) with x = sum [a_i] p^i mod p^n.
func TeichmullerDigits(x *big.Int, p int64, n int) []int64 {
    bp, digits := big.NewInt(p), make([]int64, n)
    x = new(big.Int).Mod(x, Pow(p, n))
    for i := range digits {
        digits[i] = new(big.Int).Mod(x, bp).Int64()
        x.Sub(x, Teichmuller(digits[i], p, n-i))
        x.Div(x, bp)
    }
    return digits
}
```
:::

1\. adım, $\mathbb{F}_p$'de $a^{1/p^n} = a$ olduğundan, @thm:lcdv-teichmuller teoreminin 2. maddesi gereğince doğrudur. $i$ adımdan sonra $x$, $p^{N - i}$ modülünde bilinir ve bu, geri kalan basamaklar için yeterlidir.

Logaritma için paydalar basamak kaybettirir. $x^n/n$'yi $p^N$ modülünde bilmek için $x^n$'yi $p^{N + v_p(n)}$ modülünde bilmemiz gerekir.

::: algorithm alg:lcdv-log ($p^N$ modülünde logaritma)
Girdi: bir $p$ asalı, $p \mid x$ olan bir $u = 1 + x$ tam sayısı ve $N \geq 1$. Çıktı: $p^N$ modülünde $\log u$.

1. $m = v_p(x)$ olsun. $x = 0$ ya da $m \geq N$ ise çıktı $0$'dır. Aksi hâlde $nm - v_p(n) < N$ olan en büyük $n$'yi bulun ve ona $T$ deyin.
2. $g$, $p^g \leq T$ olan en büyük tam sayı olsun. $N + g$ basamakla hesap yapın.
3. $n \leq T$ için $\pm x^n/n$'leri toplayın. $p \nmid b$ ile $n = p^ab$ için $x^n$ tam sayısını $p^a$'ya kalansız bölün ve $b$'nin $p^N$ modülündeki tersiyle çarpın.

```go file=examples/T5/units/units.go region=log
// Log returns log(u) modulo p^n for u = 1 modulo p.
func Log(u *big.Int, p int64, n int) *big.Int {
    x := new(big.Int).Sub(u, big.NewInt(1))
    sum, q := new(big.Int), Pow(p, n)
    if x.Sign() == 0 {
        return sum
    }
    last := LastTerm(Valuation(x, p), p, n)
    guard, power := Pow(p, n+Guard(last, p)), big.NewInt(1)
    for k := 1; k <= last; k++ {
        power.Mul(power, x).Mod(power, guard)
        term := Divide(power, int64(k), p, q)
        if k%2 == 0 {
            term.Neg(term)
        }
        sum.Add(sum, term)
    }
    return sum.Mod(sum, q)
}

// LastTerm returns the largest k with k m - v_p(k) < n, or 0. For k > 2 n + 1
// we have k - log_2(k) >= n, so the search can stop there.
func LastTerm(m int, p int64, n int) (last int) {
    for k := 1; k <= 2*n+1; k++ {
        if k*m-Valuation(big.NewInt(int64(k)), p) < n {
            last = k
        }
    }
    return last
}
```
:::

::: example ex:lcdv-precision (Paydaların bedeli)
$\mathbb{Q}_5$'te $\log 6$'yı $N = 100$ basamakla bulmak için $T = 100$ terim gerekir, çünkü $n = 100$ teriminin değerlemesi $98$'dir. Paydalar en çok $5^2$ içerir, dolayısıyla $g = 2$'dir ve $102$ basamakla çalışırız. $\mathbb{Q}_2$'de $u = 3$ ve $N = 100$ ile $T = 100$ ve $g = 6$ gerekir. @fig:lcdv-precision $g$'yi $T$'nin bir fonksiyonu olarak gösterir. Kayıp $\log_pT$ gibi büyür, dolayısıyla küçüktür.
:::

::: figure fig:lcdv-precision {fig=t5-lcdv-precision width=0.95}
$p = 2$ ve $p = 5$ için, @alg:lcdv-log algoritmasındaki fazladan basamakların $g$ sayısı, terimlerin $T$ sayısına karşı. $p$'nin her kuvvetinde bir sıçrama olur.
:::

Bir başka düşünce terim tasarrufu sağlar. $\log u = p^{-s}\log(u^{p^s})$'dir ve $u^{p^s}$'nin düzeyi daha yüksektir. $\sqrt N$'ye yakın bir $s$ ile terimlerin sayısı yaklaşık $N$'den yaklaşık $\sqrt N$'ye düşer ve $s$ basamak kaybederiz.

Üstel fonksiyon daha çok dikkat gerektirir, çünkü $v_p(n!)$ bir logaritma gibi değil, $\frac n{p - 1}$ gibi büyür.

::: algorithm alg:lcdv-exp ($p^N$ modülünde üstel fonksiyon)
Girdi: bir $p$ asalı, $v_p(x) > \frac1{p - 1}$ olan bir $x$ tam sayısı ve $N \geq 1$. Çıktı: $p^N$ modülünde $\exp x$.

1. $m = v_p(x)$ olsun. $x = 0$ ya da $m \geq N$ ise çıktı $1$'dir. Aksi hâlde $nm - \lfloor \frac{n - 1}{p - 1} \rfloor < N$ olan en büyük $n$'yi bulun ve ona $T$ deyin.
2. $x^n$ kuvvetlerini $N + \lfloor \frac T{p - 1} \rfloor + 1$ basamakla hesaplayın. $n! = p^{l_n}b_n$'yi, $l_n$ üssü ile $p^N$ modülündeki $b_n$'nin çifti olarak saklayın.
3. $0 \leq n \leq T$ için $\frac{x^n}{p^{l_n}} \cdot b_n^{-1}$'leri toplayın.

```go file=examples/T5/units/units.go region=exp
// Exp returns exp(x) modulo p^n for v_p(x) > 1/(p-1).
func Exp(x *big.Int, p int64, n int) *big.Int {
    if x.Sign() == 0 {
        return big.NewInt(1)
    }
    m, last := Valuation(x, p), 0
    for k := 1; k*m-(k-1)/int(p-1) < n; k++ {
        last = k
    }
    q := Pow(p, n)
    guard := Pow(p, n+last/int(p-1)+1)
    sum, power, fact, lost := big.NewInt(1), big.NewInt(1), big.NewInt(1), 0
    for k := 1; k <= last; k++ {
        power.Mul(power, x).Mod(power, guard)
        r := int64(k)
        for ; r%p == 0; r /= p {
            lost++
        }
        fact.Mul(fact, big.NewInt(r)).Mod(fact, q)
        term := new(big.Int).Quo(power, Pow(p, lost))
        sum.Add(sum, term.Mul(term, new(big.Int).ModInverse(fact, q)))
    }
    return sum.Mod(sum, q)
}
```
:::

@eq:lcdv-denominators gereğince $l_n \leq \frac{n - 1}{p - 1}$'dir, dolayısıyla $n > T$ olan terimler $p^N$'ye bölünür ve 2. adım yeterince basamak saklar. $\mathbb{Q}_5$, $x = 5$ ve $N = 100$ için $T = 131$ ve $33$ fazladan basamak elde ederiz, logaritma ise $2$ tane gerektirir. Paketin testi $\exp(\log u)$'yu hesaplar ve $u$'yu $40$ basamağa kadar yeniden bulur.

::: pitfall pit:lcdv-precision (Orada olmayan basamaklar)
$u$ yalnızca $p^N$ modülünde biliniyorsa, @thm:lcdv-log-exp teoreminin 2. maddesi gereğince, $\log u$ da yalnızca $p^N$ modülünde bilinir. $p = 2$ için bu, $N \geq 2$ gerektirir. Hiçbir daha büyük çalışma duyarlığı daha fazlasını veremez. 2. adımdaki fazladan basamaklar, sabit tutulan tek bir $x$ tam sayısının $x^n$ kuvvetleri içindir, $u$'nun bilinmeyen basamakları için değildir.
:::

::: check chk:lcdv-classification
1. Bir $K$ yerel cisminin kalan sınıfı cisminde $25$ eleman vardır ve $5$, $K$'de $0$ değildir ve değerlemesi $3$'tür. $K$ hakkında ne biliyorsunuz?
2. $\mathbb{Q}(\sqrt[3]7)$'nin $7$'nin üstündeki bir asaldaki tamlaması $\mathbb{F}_7((t))$'ye izomorf mudur?
3. @alg:lcdv-log, $\mathbb{Q}_3$'te $3^{10}$ modülünde $\log 4$ için kaç terim ve kaç fazladan basamak gerektirir?
:::
