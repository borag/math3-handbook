---
title: Yakınsayanlar
source: content/T1-elementary-number-theory/07-continued-fractions/02-cfr-convergents.md
source_hash: "65b2a141"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir açılımı kısa kesmek, sayıya yaklaşan bir kesir dizisi verir.

::: definition def:cfr-convergent (Yakınsayan)
$x = [a_0; a_1, a_2, \dots]$ sonlu ya da sonsuz bir açılım olsun. $a_n$ var olan her $n$ için $c_n = [a_0; a_1, \dots, a_n]$ sayısına $x$'in $n$. **yakınsayan**ı (convergent) denir.
:::

::: lean def:cfr-convergent
:::

$67/29 = [2; 3, 4, 2]$ için yakınsayanlar $2$, $2 + \frac13 = \frac73$, $[2; 3, 4] = \frac{30}{13}$ ve $\frac{67}{29}$'dir. Her birini içten dışa doğru hesaplamak yavaştır. Bir indirgeme bağıntısı hepsini tek geçişte verir.

::: theorem thm:cfr-recurrence (Yakınsayanlar için indirgeme bağıntısı)
$a_0, a_1, \dots$ gerçek sayılar olsun ve $i \geq 1$ için $a_i \geq 1$ olsun. $p_{-2} = 0$, $p_{-1} = 1$, $q_{-2} = 1$, $q_{-1} = 0$ olsun ve $n \geq 0$ için şu tanımları yapın:
$$
p_n = a_n p_{n-1} + p_{n-2}, \qquad q_n = a_n q_{n-1} + q_{n-2} .
$$
O zaman $n \geq 0$ ve her gerçek $t \geq 1$ için şu eşitlikler geçerlidir:
$$
[a_0; a_1, \dots, a_{n-1}, t] = \frac{t p_{n-1} + p_{n-2}}{t q_{n-1} + q_{n-2}}, \qquad\text{ve özel olarak}\qquad [a_0; a_1, \dots, a_n] = \frac{p_n}{q_n} .
$$
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 0$ için sol taraf $[t] = t$, sağ taraf $(t \cdot 1 + 0)/(t \cdot 0 + 1) = t$'dir. Formülün $n$ için doğru olduğunu varsayalım. O zaman
$$
\begin{aligned} [a_0; \dots, a_n, t] &= [a_0; \dots, a_{n-1}, a_n + 1/t] = \frac{(a_n + 1/t) p_{n-1} + p_{n-2}}{(a_n + 1/t) q_{n-1} + q_{n-2}} \\ &= \frac{p_n + p_{n-1}/t}{q_n + q_{n-1}/t} = \frac{t p_n + p_{n-1}}{t q_n + q_{n-1}} . \end{aligned}
$$
$t = a_n$ durumu $c_n = p_n/q_n$ verir.
:::

::: lean thm:cfr-recurrence
:::

$67/29$ için tablo $n = -2, -1$ sütunlarıyla başlar. Her yeni sütun, bir önceki sütunun $a_n$ katı artı ondan önceki sütundur:

| $n$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $a_n$ | | | 2 | 3 | 4 | 2 |
| $p_n$ | 0 | 1 | 2 | 7 | 30 | 67 |
| $q_n$ | 1 | 0 | 1 | 3 | 13 | 29 |

$a_n$ sayıları tam sayı olduğunda yineleme bir matris çarpımıdır. $n - 1$'den $n$'ye geçiş adımı, sağdan determinantı $-1$ olan bir matrisle çarpmaktır:
$$
\begin{pmatrix} p_n & p_{n-1} \\ q_n & q_{n-1} \end{pmatrix} = \begin{pmatrix} p_{n-1} & p_{n-2} \\ q_{n-1} & q_{n-2} \end{pmatrix} \begin{pmatrix} a_n & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} a_0 & 1 \\ 1 & 0 \end{pmatrix} \cdots \begin{pmatrix} a_n & 1 \\ 1 & 0 \end{pmatrix} .
$$

::: proposition prop:cfr-determinant (Determinant özdeşliği)
$n \geq -1$ için $p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$ olur. $n \geq 0$ için $p_n q_{n-2} - p_{n-2} q_n = (-1)^n a_n$ olur. $a_n$ sayıları tam sayı ise $\gcd(p_n, q_n) = 1$ olur, yani her $p_n/q_n$ yakınsayanı en sade biçimdedir ve
$$
\frac{p_n}{q_n} - \frac{p_{n-1}}{q_{n-1}} = \frac{(-1)^{n-1}}{q_n q_{n-1}} \qquad (n \geq 1) .
$$
:::

::: proof
$n = -1$ için $p_{-1} q_{-2} - p_{-2} q_{-1} = 1 = (-1)^{-2}$ olur. Yineleme $p_n q_{n-1} - p_{n-1} q_n = (a_n p_{n-1} + p_{n-2}) q_{n-1} - p_{n-1}(a_n q_{n-1} + q_{n-2}) = -(p_{n-1} q_{n-2} - p_{n-2} q_{n-1})$ verir, yani işaret her adımda değişir. Aynı yerine koyma $p_n q_{n-2} - p_{n-2} q_n = a_n (p_{n-1} q_{n-2} - p_{n-2} q_{n-1}) = (-1)^n a_n$ verir. $p_n$ ve $q_n$'nin bir ortak böleni $\pm 1$'i böler. Son iddia için ilk özdeşliği $q_n q_{n-1}$'e bölün.
:::

::: lean prop:cfr-determinant
:::

$67/29$ için $n = 3$'teki özdeşlik $67 \cdot 13 - 30 \cdot 29 = 1$ olarak okunur. Bu, 67 ve 29 için Bézout özdeşliği olup Öklid algoritmasını geriye doğru yürütmeden tablodan okunur. Böylece $x = 13$, $y = 30$ ikilisi $67x - 29y = 1$ denklemini sağlar. O zaman $x = 13c$, $y = 30c$ ikilisi $67x - 29y = c$ denklemini sağlar. $(x, y)$ başka bir çözümse $67(x - 13c) = 29(y - 30c)$ olur, dolayısıyla Öklid lemmasına göre $29 \mid x - 13c$ olur. Çözümler, $t \in \mathbb{Z}$ için $x = 13c + 29t$, $y = 30c + 67t$ biçimindedir.

Genel olarak, $b > 0$ olmak üzere $a/b = [a_0; \dots, a_n]$ en sade biçimdeyse $p_n = a$, $q_n = b$ ve $a q_{n-1} - b p_{n-1} = (-1)^{n-1}$ olur. $q_n$ en az Fibonacci sayıları kadar hızlı büyüdüğü için yakınsayanlar çok geçmeden büyük tam sayılar gerektirir. Go kodu `math/big` kullanır.

```go file=examples/T1/contfrac/contfrac.go region=convergents
// Convergents returns the numerators p_n and the denominators q_n of the
// convergents of [a_0; a_1, ...], from p_{-1} = 1, q_{-1} = 0, p_0 = a_0 and
// q_0 = 1 by p_n = a_n p_{n-1} + p_{n-2} and q_n = a_n q_{n-1} + q_{n-2}.
func Convergents(a []*big.Int) (p, q []*big.Int) {
    p0, q0 := big.NewInt(1), big.NewInt(0)
    p1, q1 := new(big.Int).Set(a[0]), big.NewInt(1)
    p, q = []*big.Int{p1}, []*big.Int{q1}
    for _, an := range a[1:] {
        p2 := new(big.Int).Add(new(big.Int).Mul(an, p1), p0)
        q2 := new(big.Int).Add(new(big.Int).Mul(an, q1), q0)
        p0, q0, p1, q1 = p1, q1, p2, q2
        p, q = append(p, p2), append(q, q2)
    }
    return p, q
}
```

::: check chk:cfr-convergents
1. $[2; 3, 1, 4]$ açılımının yakınsayanlarını tabloyla hesaplayın ve $n = 3$'te determinant özdeşliğini kontrol edin.
2. Sonucu kullanarak $43x - 19y = 1$ denklemini çözün.
3. $n \geq 1$ için neden $q_n \geq q_{n-1}$, $n \geq 2$ için neden $q_n > q_{n-1}$ olur?
:::
