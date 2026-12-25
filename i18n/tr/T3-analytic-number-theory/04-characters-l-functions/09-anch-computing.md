---
title: "L-fonksiyonlarını hesaplamak"
source: content/T3-analytic-number-theory/04-characters-l-functions/09-anch-computing.md
source_hash: "aa1ff4c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karakterlerin tablosu

::: algorithm alg:anch-character-table (q modülünde bütün karakterler)
**Girdi:** bir $q \ge 1$ tam sayısı.

1. $2$'den farklı bir asalın $q$'daki her $P = p^k$ kuvveti için $P$ modülünde bir $g$ ilkel kökü bulun ve her tersinir $g^j$ elemanının indeksini saklayın. $P = 4$ için $g = 3$ kullanın ve $P = 2$'yi atlayın. $k \ge 3$ ile $P = 2^k$ için, $n \equiv (-1)^i 5^j$ olan $i$ ve $j$ sayılarının ikisini de saklayın.
2. Bu indekslerin değerlerinin sayıları $m_1, \dots, m_r$ olsun ve $m$, bu sayıların en küçük ortak katı olsun.
3. $0 \le j_i < m_i$ olan her $(j_1, \dots, j_r)$ vektörü ve $q$ ile aralarında asal olan her $n$ için $h(n) = \sum_i j_i \operatorname{ind}_i(n) \frac{m}{m_i}$ sayısını $m$ modülünde saklayın.

**Çıktı:** @eq:anch-index-form gereğince, $\chi(n) = e(\frac{h(n)}{m})$ olan $\varphi(q)$ tablo.
:::

Program $h(n)$ tam sayılarını tutar, dolayısıyla çarpımlar ve kondüktörler yuvarlama gerektirmez. Listelemede `Axes(q)`, her indeks için bir eleman döndürür; bu elemanda `P` asal kuvveti modülünde `Ind` tablosu vardır ve $-1$, $P$ ile aralarında asal olmayan $n$'leri işaretler.

```go file=examples/T3/characters/characters.go region=all
axes := Axes(q)
m := 1
for _, a := range axes {
    m = m / GCD(m, a.Order) * a.Order
}
roots := make([]complex128, m)
for k := range roots {
    roots[k] = E(k, m)
}
var list []*Character
for i := 0; i < Phi(q); i++ {
    c := &Character{Modulus: q, Exponent: m, Index: make([]int, len(axes)), phase: make([]int, q), roots: roots}
    for r, rest := 0, i; r < len(axes); r++ {
        c.Index[r], rest = rest%axes[r].Order, rest/axes[r].Order
    }
    for n := range c.phase {
        for r, a := range axes {
            if a.Ind[n%a.P] < 0 {
                c.phase[n] = -1
                break
            }
            c.phase[n] = (c.phase[n] + c.Index[r]*a.Ind[n%a.P]*(m/a.Order)) % m
        }
    }
    list = append(list, c)
}
return list
```

Kondüktör için, $d$ modülünde $n \equiv 1$ olan bütün tersinir $n$'ler için $\chi(n) = 1$ oluncaya kadar, $q$'nun $d$ bölenlerini artan sırayla deneyin (@lem:anch-induced).

## Değerler

::: algorithm alg:anch-l-value (Bir L-fonksiyonunun, sınırıyla birlikte bir değeri)
**Girdi:** $q$ modülünde bir $\chi \neq \chi_0$ karakteri, bir $s$ karmaşık sayısı ve $\sigma > -2K - 1$ olmak üzere $N \ge 0$ ve $K \ge 0$ tam sayıları.

1. $1 \le a \le q$ ve $\gcd(a, q) = 1$ olan her $a$ için, $\zeta(s, \frac aq)$'ya ait @eq:anch-hurwitz-em içindeki toplamı ve onun hatası için sınırı hesaplayın. $\frac{x^{1 - s}}{s - 1}$ yerine $\frac{x^{1 - s} - 1}{s - 1}$ kullanın.
2. Bu toplamları $\chi(a)$ ağırlıklarıyla toplayın ve sınırları toplayın.
3. İlk sonucu $q^{-s}$ ile, ikincisini $q^{-\sigma}$ ile çarpın.

**Çıktı:** $L(s, \chi)$ ve, yuvarlama dışında, hata için bir sınır.
:::

Adım 1, her Hurwitz zeta fonksiyonundan $\frac{1}{s - 1}$ çıkarır. $\sum_a \chi(a) = 0$ olduğundan bu, sonucu değiştirmez. Yeni terimin $s = 1$'deki limiti $-\log x$'tir.

```go file=examples/T3/characters/lfunc.go region=lvalue
q := c.Modulus
for a := 1; a <= q; a++ {
    if c.Phase(a) >= 0 {
        v, b := Hurwitz(s, float64(a)/float64(q), N, K)
        value += c.At(a) * v
        bound += b
    }
}
p := zeta.Power(float64(q), s)
return p * value, cmplx.Abs(p) * bound
```

$L(1, \chi_{-4}) = \frac\pi4 = 0.785398163397\ldots$ ve $N = K = 5$ için program, $1.6 \cdot 10^{-11}$ sınırıyla $0.785398163404$ verir. Maliyet yaklaşık $\varphi(q) (N + K)$ adımdır ve $N$, Kısım 2.9'daki gibi, $\frac{|t|}{2}$'den biraz büyük olmalıdır.

## Sıfırlar

Kritik doğru üzerinde @eq:anch-xi-reflection, $\xi(\frac12 + it, \chi) = W(\chi) \, \overline{\xi(\frac12 + it, \chi)}$ der. $w^2 = W(\chi)$ olan bir $w$ seçin. O zaman $w^{-1} \xi(\frac12 + it, \chi)$ gerçektir. @eq:anch-xi içinde $L$'nin önündeki çarpanın mutlak değerine bölün:
$$ Z(t, \chi) = \frac{w^{-1} \, \xi(\frac12 + it, \chi)}{\big| (\frac q\pi)^{(s + a)/2} \, \Gamma(\frac{s + a}{2}) \big|} , \quad s = \tfrac12 + it , \qquad |Z(t, \chi)| = |L(\tfrac12 + it, \chi)| . $$ {#eq:anch-hardy}
Bu gerçek fonksiyon, bir işaret dışında tanımlıdır ve işaretinin her değişmesi $L(s, \chi)$'nin kritik doğru üzerinde bir sıfırıdır. Programda `logFactor`, çarpanın logaritmasıdır.

```go file=examples/T3/characters/lfunc.go region=hardy
w := cmplx.Sqrt(RootNumber(c))
return func(t float64) float64 {
    s := complex(0.5, t)
    f := cmplx.Exp(complex(0, imag(logFactor(s, c)))) // the factor of ξ(s, χ), without its absolute value
    return real(f * L(s, c) / w)
}
```

| $D$ | $L(1, \chi_D)$ | $L(\frac12, \chi_D)$ | $\gamma > 0$ olan ilk $\frac12 + i\gamma$ sıfırları |
|---|---|---|---|
| $-3$ | $0.604600$ | $0.480868$ | $8.039737$, $11.249206$ |
| $-4$ | $0.785398$ | $0.667691$ | $6.020949$, $10.243770$ |
| $5$ | $0.430409$ | $0.231751$ | $6.648453$, $9.831444$ |
| $-163$ | $0.246069$ | $0.068532$ | $0.202901$, $2.368534$, $4.055069$ |

$D = -163$ için ilk sıfır $0$'a yakındır (@fig:anch-real-line) ve bir arama onu kaçırabilir. $t = -\frac14$'ten başlayan $\frac12$ uzunluğunda adımlarla $\pm 0.202901$ sıfırları aynı adımdadır ve $Z$'nin iki uçtaki işareti aynıdır. Bu yüzden $t = 0$'dan başlayın.

::: figure fig:anch-real-line {fig=t3-anch-real-line width=0.85}
$0 \le \sigma \le 2$ ve $D = -4$ (düz çizgi), $-3$ (kesikli), $5$ (noktalı) ve $-163$ (noktalı kesikli) için $L(\sigma, \chi_D)$. Noktalar $\sigma = 1$'deki değerlerdir. $\sigma > 0$ için hiçbir eğri $0$'a ulaşmaz, ama sonuncusu $\frac12$'den $1$'e kadar $0.25$'in altında kalır.
:::

@thm:argp-argument-principle gereğince $\xi(s, \chi)$'nin bir dikdörtgendeki sıfırlarının sayısı, $\xi(s, \chi)$'nin sınır boyunca $0$'ın çevresinde yaptığı dolanımların sayısıdır. $\chi_{-4}$ ve $-\frac12 \le \sigma \le \frac32$, $0 \le t \le 30$ dikdörtgeni için program $10$ dolanım sayar ve $Z$, $0 < t < 30$ için $10$ kez işaret değiştirir. Demek ki $30$ yüksekliğine kadar bütün sıfırlar kritik doğru üzerindedir ve basittir. Bu bir ispat değildir, çünkü yuvarlama hataları sınırlanmamıştır. Kısım 7.3'te sıfırların sayısı için bir formül vardır.

::: check chk:anch-computing
1. $q = 100$ ile $L(\frac12 + 100i, \chi)$ için @alg:anch-l-value kabaca kaç adım gerektirir?
2. Karmaşık $\chi$ için bir sıfır araması neden negatif $t$'leri de kullanmak zorundadır?
:::
