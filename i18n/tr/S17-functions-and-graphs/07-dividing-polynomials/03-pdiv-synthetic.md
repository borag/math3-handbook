---
title: Horner yöntemi
source: content/S17-functions-and-graphs/07-dividing-polynomials/03-pdiv-synthetic.md
source_hash: "b6d3c119"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S15, Bölüm 3'te $p(x) = 2x^3 - 5x^2 + x - 4$ polinomunun $x = 3$ için değerini Horner şemasıyla bulmuştuk (@ex:poly-value). 2 ile başlayın, 3 ile çarpın ve sonraki katsayıyı ekleyin, bunu tekrar tekrar yapın:
$$ 2, \qquad 2 \cdot 3 - 5 = 1, \qquad 1 \cdot 3 + 1 = 4, \qquad 4 \cdot 3 - 4 = 8. $$
Şimdi aynı $p(x)$ polinomunu $x - 3$'e yazılı bölmeyle bölün. Bölüm $2x^2 + x + 4$, kalan 8'dir:
$$ 2x^3 - 5x^2 + x - 4 = (x - 3)\left(2x^2 + x + 4\right) + 8. $$
Horner şemasındaki 2, 1, 4 ve 8 sayıları bölümün ve kalanın katsayılarıdır (@fig:pdiv-compare). Bu kısımda bunun nedenini görüyoruz ve $x - a$ ile bölmek için kısa bir yol elde ediyoruz.

::: figure fig:pdiv-compare {fig=s17-pdiv-compare width=1}
$2x^3 - 5x^2 + x - 4$ polinomunun $x - 3$'e iki ayrı yolla bölünmesi. (a) Yazılı bölme: işaretli terimler, ara kalanların baş terimleridir; katsayılar 2, 1, 4 ve kalan 8'dir. (b) Horner yöntemi yalnızca bu sayıları tek satırda tutar.
:::

## $x - a$ ile yazılı bölmenin bir adımı

$x - a$ ile yazılı bölmenin bir adımına bakın. Ara kalan $c\,x^k + e\,x^{k-1} + (\text{daha düşük terimler})$ olsun. Bölümün yeni terimi $c\,x^{k-1}$'dir ve çarpım $c\,x^{k-1}(x - a) = c\,x^k - ac\,x^{k-1}$ olur. Bunu çıkarırız:
$$ \left(c\,x^k + e\,x^{k-1} + \cdots\right) - \left(c\,x^k - ac\,x^{k-1}\right) = (e + ac)\,x^{k-1} + \cdots. $$
Daha düşük terimler değişmez. Yani her adımda $x^{k-1}$ teriminin yeni katsayısı, eski katsayısı ile eski baş katsayının $a$ katının toplamıdır. Bu sayı 0 da olabilir. Bu, Horner şemasının adımıdır: $a$ ile çarpın ve sonraki katsayıyı ekleyin. Yazılı bölmenin geri kalanı yalnızca terimleri kopyalar, bu yüzden onu atlayabiliriz.

## Yöntem

::: definition def:pdiv-synthetic (Horner yöntemi)
$p(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0$, derecesi $n \ge 1$ olan bir polinom ve $a$ bir sayı olsun. $p$ polinomunun $x - a$ polinomuna bölünmesinde **Horner yöntemi**, $b_{n-1}, b_{n-2}, \ldots, b_0$ ve $r$ sayılarını şu kuralla hesaplar:
$$ b_{n-1} = a_n, \qquad b_{k-1} = a_k + a\,b_k \ \text{ burada } k = n - 1, \ldots, 1, \qquad r = a_0 + a\,b_0. $$
:::

Bu yönteme sentetik bölme de denir.

Kâğıt üzerinde $p$'nin katsayılarını bir satıra, $a$'yı da soluna yazarız (@fig:pdiv-synthetic). İlk sayı aşağı iner. Sonra alt satırdaki her sayıyı $a$ ile çarpar, çarpımı sonraki katsayının altına yazar ve sütunu toplarız.

::: figure fig:pdiv-synthetic {fig=s17-pdiv-synthetic width=0.8}
$2x^3 - 5x^2 + x - 4$ polinomunun $x - 3$'e Horner yöntemiyle bölünmesi. Alt satırdaki her sayı 3 ile çarpılır ve sonraki sütuna gider (eğik oklar), her sütun toplanır. 2, 1, 4 alt satırı $2x^2 + x + 4$ bölümünü verir, son sayı olan 8 kalandır.
:::

::: theorem thm:pdiv-synthetic (Horner yöntemi bölümü ve kalanı verir)
$b_{n-1}, \ldots, b_0$ ve $r$ sayıları, $p(x) = a_nx^n + \cdots + a_0$ polinomunun $x - a$'ya Horner yöntemiyle bölünmesinden gelsin. O zaman
$$ p(x) = (x - a)\left(b_{n-1}x^{n-1} + \cdots + b_1x + b_0\right) + r. $$
Yani $q(x) = b_{n-1}x^{n-1} + \cdots + b_0$ bölüm, $r$ sayısı da $p$'nin $x - a$ ile bölümünden kalandır.
:::

::: proof
$(x - a)\,q(x)$ çarpımını açarız. $x \cdot q(x)$ çarpımı $k = 1, \ldots, n$ için $b_{k-1}x^k$ terimlerini, $-a \cdot q(x)$ ise $k = 0, \ldots, n - 1$ için $-a\,b_kx^k$ terimlerini verir. Böylece $(x - a)\,q(x)$ içinde:

- $x^n$'nin katsayısı $b_{n-1} = a_n$'dir;
- $1 \le k \le n - 1$ için $x^k$'nin katsayısı $b_{k-1} - a\,b_k$'dir ve $b_{k-1} = a_k + a\,b_k$ kuralı bunu $a_k$ yapar;
- sabit terim $-a\,b_0$'dır ve $r = a_0 + a\,b_0$ kuralı bunu $a_0 - r$ yapar.

Yani $(x - a)\,q(x) = p(x) - r$, başka bir deyişle $p(x) = (x - a)\,q(x) + r$ olur. Kalan $r$ bir sayıdır; o hâlde 0'dır ya da derecesi 0'dır ve bu, $x - a$'nın 1 olan derecesinden küçüktür. @thm:pdiv-division gereği $q$ bölüm, $r$ kalandır.
:::

::: example ex:pdiv-synthetic-examples
(a) $x^4 - 16$ polinomunu $x - 2$ ile bölün. Katsayılar $1, 0, 0, 0, -16$ ve $a = 2$'dir. Alt satır şudur:
$$ 1, \quad 0 + 2 \cdot 1 = 2, \quad 0 + 2 \cdot 2 = 4, \quad 0 + 2 \cdot 4 = 8, \quad -16 + 2 \cdot 8 = 0. $$
Yani $x^4 - 16 = (x - 2)\left(x^3 + 2x^2 + 4x + 8\right)$ ve kalan 0'dır.

(b) Şekil 7.1 içindeki iki bölme. $x^3 - 2x^2 - 5x + 6$ ve $a = 3$ için alt satır $1, 1, -2, 0$'dır: bölüm $x^2 + x - 2$, kalan 0'dır. $a = 2$ için alt satır $1, 0, -5, -4$'tür: bölüm $x^2 + 0x - 5 = x^2 - 5$, kalan $-4$'tür.
:::

## $ax - b$ ile bölme

$2x - 1$ ile bölmek için $2x - 1 = 2\left(x - \frac{1}{2}\right)$ yazın. Önce $x - \frac{1}{2}$'ye Horner yöntemiyle böleriz, sonra bulduğumuz bölümü 2'ye böleriz. Kalan değişmez.

::: proposition prop:pdiv-linear-divisor (Birinci dereceden bir polinomla bölme)
$a \ne 0$ olsun ve $Q$ ile $r$, $p$'nin $x - \frac{b}{a}$ ile bölümünden bölüm ve kalan olsun. O zaman $p$'nin $ax - b$ ile bölümü $\frac{1}{a}Q$'dur ve kalan aynı $r$ sayısıdır.
:::

::: proof
$p = \left(x - \frac{b}{a}\right)Q + r$ olduğunu biliyoruz. $x - \frac{b}{a} = \frac{1}{a}(ax - b)$ olduğundan bu, $p = (ax - b) \cdot \frac{1}{a}Q + r$ olur. $r$ sayısı 0'dır ya da derecesi 0'dır ve bu, $ax - b$'nin 1 olan derecesinden küçüktür. @thm:pdiv-division gereği $\frac{1}{a}Q$ bölüm, $r$ kalandır.
:::

::: example ex:pdiv-synthetic-linear
$6x^3 + x^2 - 4x + 1$ polinomunu $2x - 1$ ile bölün. $x - \frac{1}{2}$ ile Horner yöntemi şu alt satırı verir:
$$ 6, \quad 1 + \tfrac{1}{2} \cdot 6 = 4, \quad -4 + \tfrac{1}{2} \cdot 4 = -2, \quad 1 + \tfrac{1}{2}(-2) = 0. $$
Yani $Q = 6x^2 + 4x - 2$ ve $r = 0$. $2x - 1$ ile bölümün sonucu $\frac{1}{2}Q = 3x^2 + 2x - 1$'dir.
:::

Horner yöntemi yalnızca $x - a$ biçimindeki bir bölenle ya da yukarıdaki adımla $ax - b$ biçimindeki bir bölenle çalışır. $x^2 + 1$ gibi derecesi 2 olan bir bölen için yazılı bölme kullanırız.

::: pitfall pit:pdiv-synthetic-sign
$x + 2$ böleni için soldaki sayı 2 değil $-2$'dir, çünkü $x + 2 = x - (-2)$. 2 ile $x - 2$'ye bölmüş olursunuz. Ayrıca eksik her kuvvet için bir 0 yazın. $x^4 - 16$ için üst satır $1, -16$ değil, $1, 0, 0, 0, -16$'dır.
:::

Alt satırın son sayısı $r = a_0 + a\,b_0$'dır. Horner şemasında bu, $p(a)$ değeridir. Yani $p$'nin $x - a$ ile bölümünden kalan, $p$'nin $a$'daki değeridir. Bölüm 8 bu sonuçla başlar.

::: check chk:pdiv-synthetic
1. $x^3 + 4x^2 - 3x - 10$ polinomunu $x - 2$'ye Horner yöntemiyle bölün.
2. $x + 5$ ile bölerken hangi sayı sola yazılır?
3. $2x^3 - x + 3$ polinomunu $x + 1$'e Horner yöntemiyle bölün.
4. $3x^2 + 5x - 2$ polinomunu $3x - 1$ ile bölün.
:::
