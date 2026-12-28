---
title: Öklid algoritması bir sürekli kesir olarak
source: content/T1-elementary-number-theory/07-continued-fractions/01-cfr-finite.md
source_hash: "056dd0fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

67 ve 29 üzerinde Öklid algoritması şöyle işler:
$$
\begin{aligned} 67 &= 2 \cdot 29 + 9, & 29 &= 3 \cdot 9 + 2, & 9 &= 4 \cdot 2 + 1, & 2 &= 2 \cdot 1 + 0 . \end{aligned}
$$
Her adım $\frac{a}{b} = q + \frac{r}{b} = q + 1 \big/ \frac{b}{r}$ verir. Yani $\frac{67}{29} = 2 + 1 \big/ \frac{29}{9}$, sonra $\frac{29}{9} = 3 + 1 \big/ \frac{9}{2}$, sonra $\frac{9}{2} = 4 + \frac{1}{2}$. Bunları birleştirince bölümün başındaki açılımı elde ederiz.

::: definition def:cfr-continued-fraction (Sürekli kesir)
$a_0$ bir gerçek sayı, $a_1, \dots, a_n$ de $a_i \geq 1$ olan gerçek sayılar olsun. $[a_0; a_1, \dots, a_n]$ ifadesine **sürekli kesir** (continued fraction) denir; değeri $n$ üzerinden özyinelemeyle tanımlanır:
$$
[a_0] = a_0, \qquad [a_0; a_1, \dots, a_n] = a_0 + \frac{1}{[a_1; a_2, \dots, a_n]} .
$$
Bütün $a_i$ sayıları tam sayı ise buna basit sürekli kesir denir.
:::

::: lean def:cfr-continued-fraction
:::

Özyineleme, $n$ üzerinden tümevarımla $[a_0; a_1, \dots, a_n] = [a_0; \dots, a_{n-2}, a_{n-1} + 1/a_n]$ eşitliğini de verir. Yani $67/29 = [2; 3, 4, 2]$. Terimleri tam sayı olan bir sürekli kesir bir rasyonel sayıdır. Tersine, her gerçek sayının bir açılımı vardır. Bu açılım, tam kısmı alıp geri kalanı ters çevirerek bulunur.

::: definition def:cfr-partial-quotient (Kısmi bölümler)
$x$ bir gerçek sayı olsun. $x_0 = x$ olsun. $k \geq 0$ için $a_k = \lfloor x_k \rfloor$ olsun ve $x_k \neq a_k$ ise $x_{k+1} = 1/(x_k - a_k)$ olsun. $a_k$ tam sayılarına $x$'in **kısmi bölüm**leri (partial quotients), $x_k$ sayılarına da tam bölümleri denir. Bir $x_n$ tam sayıysa süreç orada durur.
:::

::: lean def:cfr-partial-quotient
:::

$0 < x_k - a_k < 1$ olduğundan her $x_{k+1} > 1$ olur, dolayısıyla $k \geq 1$ için $a_k \geq 1$'dir. Tanım $x_k = a_k + 1/x_{k+1}$ verir, bu yüzden $x_k$'nin tanımlı olduğu her $k$ için
$$
x = [a_0; a_1, \dots, a_{k-1}, x_k]
$$
olur. $b > 0$ olmak üzere $x = a/b$ rasyonel ise adımlar Öklid algoritmasının adımlarıdır. $a/b$'nin tam kısmı, $a = qb + r$ bölmesinin $q$ bölümüdür ve $1/(a/b - q) = b/r$ olur.

::: algorithm alg:cfr-expand (Bir rasyonel sayının açılımı)
1. girdi: $a$ ve $b > 0$ tam sayıları
2. $b \neq 0$ olduğu sürece
3. | $q = \lfloor a/b \rfloor$ ve $r = a - qb$ olsun
4. | $q$'yu çıktı olarak verin
5. | $(a, b)$ yerine $(b, r)$ koyun
:::

Tam değer negatif sayılarda önemlidir: $-7/3 = -3 + 2/3$, yani $-7/3 = [-3; 1, 2]$. Go paketi `contfrac` bu algoritmayı izler. Go tam sayı bölmesini sıfıra doğru yuvarlar, bu yüzden kod negatif bir $a$ için bölümü düzeltir.

```go file=examples/T1/contfrac/contfrac.go region=expand
// Expand returns the partial quotients of a/b for b > 0, by Euclid's
// algorithm. The last partial quotient is at least 2 unless a/b is an integer.
func Expand(a, b int64) []int64 {
    var out []int64
    for b != 0 {
        q := a / b
        if a%b != 0 && a < 0 {
            q-- // Go rounds toward zero; we want the floor
        }
        out = append(out, q)
        a, b = b, a-q*b
    }
    return out
}
```

::: proposition prop:cfr-rational-finite (Sonlu açılımlar rasyonel sayılardır)
Bir $x$ gerçek sayısının açılımı ancak ve ancak $x$ rasyonel ise durur. Bir rasyonel sayının sonlu basit sürekli kesir olarak tam olarak iki açılımı vardır: @def:cfr-partial-quotient ile bulunan açılım $a_n \geq 2$ ile biter ya da $n = 0$'dır, öbürü ise $[a_0; a_1, \dots, a_n - 1, 1]$'dir.
:::

::: proof
$x = a/b$ rasyonel ise adımlar $a$ ve $b$ üzerinde Öklid algoritmasıdır ve kalanlar azalır, bu yüzden 0'a ulaşır. $x$ irrasyonel ise $x_k = a_k + 1/x_{k+1}$ olduğundan her $x_k$ irrasyoneldir. Dolayısıyla hiçbir $x_k$ tam sayı değildir ve açılım hiç durmaz. $n \geq 1$ olmak üzere $x_n = a_n$ ile duruyorsa $a_n = x_n > 1$ olur, yani $a_n \geq 2$'dir. $a_n = (a_n - 1) + 1/1$ özdeşliği ikinci açılımı verir.

Teklik için $x = [b_0; b_1, \dots, b_m]$ olsun. Burada $b_i$ tam sayıdır, $i \geq 1$ için $b_i \geq 1$'dir ve $m \geq 1$ ise $b_m \geq 2$'dir. O zaman $m$ üzerinden tümevarımla $y = [b_1; \dots, b_m] > 1$ olur. Yani $0 < 1/y < 1$ olmak üzere $x = b_0 + 1/y$ yazılır ve $b_0 = \lfloor x \rfloor = a_0$ ile $y = x_1$ bulunur. $m$ üzerinden tümevarımla $(b_1, \dots, b_m) = (a_1, \dots, a_n)$ olur. 1 ile biten bir açılım, son iki terimi birleştirilince $\geq 2$ olan bir terimle biten açılıma dönüşür, bu yüzden başka açılım yoktur.
:::

::: lean prop:cfr-rational-finite
:::

::: check chk:cfr-finite
1. $43/19$ ve $19/43$ sayılarını sürekli kesir olarak açın. İki açılım arasındaki fark nedir?
2. $[1; 2, 3, 4]$ değerini hesaplayın.
3. $5/3$ için iki sonlu açılımı da yazın.
:::
