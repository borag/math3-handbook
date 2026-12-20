---
title: Çözümler
source: content/S20-sequences-and-series/01-number-patterns/solutions.md
source_hash: "5fc2f40c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:npt-lists
1. $7, 14, 21, 28, 35$ ve $a_4 = 28$.
2. Asal sayılar $2, 3, 5, 7, 11, \dots$ olduğu için $a_5 = 11$ ve $n = 5$.
3. Hayır. Sayıları aynıdır ama ilk terimleri farklıdır, bu yüzden farklı dizilerdir.
4. İndis 0'dan başlarsa $a_n = 3^n$. İndis 1'den başlarsa $a_n = 3^{n-1}$.
:::

::: answer chk:npt-formulas
1. $2, 7, 12, 17$ ve $-1, \frac14, -\frac19, \frac1{16}$.
2. $a_n = 5n + 1$ ve $a_n = \frac{1}{2^n}$.
3. $4n - 3 = 200$ için $n = \frac{203}{4}$ bulunur, bu yüzden 200 bir terim değildir. $4n - 3 = 201$ için $n = 51$ bulunur, bu yüzden $201 = a_{51}$.
4. $a_{n+1} = (n + 1)^2 - (n + 1) = n^2 + n$ ve $a_{2n} = 4n^2 - 2n$.
:::

::: answer chk:npt-differences
1. Farklar $5, 7, 9, 11$, ikinci farklar $2, 2, 2$'dir.
2. Burada $s = 2$. $a_n - n^2$ sayıları $1, 3, 5, 7$'dir ve kuralları $2n - 1$'dir. Böylece $a_n = n^2 + 2n - 1$.
3. @prop:npt-linear gereğince $a_n = 30 - 4(n - 1) = 34 - 4n$ ve $a_{20} = -46$.
4. @prop:npt-quadratic gereğince hepsi $2 \cdot 5 = 10$'dur.
:::

::: answer chk:npt-many-rules
1. İki katına çıkarmak $2, 4, 8$ verir, 2 eklemek $2, 4, 6$ verir.
2. $g(n) = 5 + (n - 1)(n - 2)(n - 3)$. Burada $t \cdot 3! = 11 - 5$ olduğu için $t = 1$.
3. 1 nokta ile bir bölge, 2 nokta ile iki bölge.
4. Hayır. 31 terimi $2^4 = 16$ ile $2^5 = 32$ arasındadır, bu yüzden 2'nin bir kuvveti değildir.
:::

::: answer chk:npt-behaviour
1. $a_{n+1} - a_n = -3 < 0$ olduğu için dizi azalandır.
2. $\frac{a_{n+1}}{a_n} = \frac{3^{n+1}}{n + 2} \cdot \frac{n + 1}{3^n} = \frac{3n + 3}{n + 2} > 1$, çünkü $3n + 3 > n + 2$.
3. Terimler $-1, 2, -3, 4, \dots$ olduğu için dizi ne artandır ne de azalandır.
4. $\frac1n < 0.01$ olmalıdır, yani $n > 100$. Demek ki $n = 101$'den itibaren.
:::

## Alıştırmalar

::: solution exr:npt-first-terms
(a) $2, 5, 8, 11, 14$ (b) $2, 5, 10, 17, 26$ (c) $-1, 2, -3, 4, -5$ (d) $\frac12, \frac13, \frac14, \frac15, \frac16$
:::

::: solution exr:npt-find-formula
(a) $4n$ (b) $13 - 3n$ (c) $\frac{n}{n + 1}$ (d) $(-1)^n$ (e) $n^2 + 1$. Bu terimlere başka kurallar da uyabilir.
:::

::: solution exr:npt-step-formula
$7, 12, 17, 22, 27$. Farklar 5'tir, bu yüzden $a_n = 7 + 5(n - 1) = 5n + 2$ ve $a_{50} = 252$.
:::

::: solution exr:npt-is-term
(a) $4n + 2 = 150$ için $n = 37$ bulunur, bu yüzden $150 = a_{37}$. $4n + 2 = 152$ için $n = \frac{150}{4} = 37.5$ bulunur ve bu bir doğal sayı değildir, bu yüzden 152 bir terim değildir.

(b) $n^2 - n - 72 = (n - 9)(n + 8) = 0$ için $n = 9$ bulunur, bu yüzden $72 = b_9$. $b_9 = 72$, $b_{10} = 90$ olduğu ve terimler büyüdüğü için 80 bir terim değildir.
:::

::: solution exr:npt-table
Farklar $1, 3, 5, 7, 9$, ikinci farklar $2, 2, 2, 2$'dir. $a_n - n^2$ sayıları $2, 0, -2, -4, \dots$ olur ve kuralları $4 - 2n$'dir. Böylece $a_n = n^2 - 2n + 4$.
:::

::: solution exr:npt-dots-line
Noktalar $(1, 7)$, $(2, 4)$, $(3, 1)$, $(4, -2)$ ve $(5, -5)$'tir. Bunlar $y = 10 - 3x$ doğrusu üzerindedir. Doğrunun eğimi $-3$'tür ve bu, ortak farktır.
:::

::: solution exr:npt-up-down
(a) Azalan: farklar $-2$'dir. (b) Azalan: $(n + 1)^2 > n^2$ olduğu için $\frac{1}{(n+1)^2} < \frac{1}{n^2}$. (c) Ne artan ne azalan: $-3, -4, -3, 0$. (d) Artan: $\frac{n-1}{n} = 1 - \frac1n$ ve $\frac1n$ azalır.
:::

::: solution exr:npt-sticks
Farklar $6, 9, 12$, ikinci farklar 3'tür. $a_n - \frac32 n^2$ sayıları $\frac32, 3, \frac92, 6$ olur ve kuralları $\frac32 n$'dir. Böylece $a_n = \frac{3n(n + 1)}{2}$ ve kenarı 10 olan üçgen için 165 çöp gerekir.
:::

::: solution exr:npt-three
Farklar 5 ve 9, ikinci fark 4'tür, bu yüzden $p = 2$. $a_n - 2n^2$ sayıları $0, -1, -2$ olur ve kuralları $1 - n$'dir. Sistemle: $p + q + r = 2$, $4p + 2q + r = 7$, $9p + 3q + r = 16$ denklemlerinden $3p + q = 5$ ve $5p + q = 9$ bulunur, böylece $p = 2$, $q = -1$, $r = 1$. İki yolla da $a_n = 2n^2 - n + 1$ ve $a_{10} = 191$.
:::

::: solution exr:npt-cubes
(a) $1, 8, 27, 64, 125, 216$; farklar $7, 19, 37, 61, 91$; ikinci farklar $12, 18, 24, 30$; üçüncü farklar $6, 6, 6$.

(b) $(n + 1)^3 - n^3 = 3n^2 + 3n + 1$. $p = q = 3$ ile @prop:npt-quadratic gereğince bunun farkları $6n + 6$'dır. Bunların farkları @prop:npt-linear gereğince 6'dır.
:::

::: solution exr:npt-pancake
Farklar $2, 3, 4$, ikinci farklar 1'dir. $a_n - \frac12 n^2$ sayıları $\frac32, 2, \frac52, 3$ olur ve kuralları $\frac n2 + 1$'dir. Böylece $a_n = \frac{n^2 + n + 2}{2}$ ve 10 kesim 56 parça verir.
:::

::: solution exr:npt-hundred
@prop:npt-any-next içinde $f(5) = 25$ olan $f(n) = n^2$ alın. $t \cdot 24 = 75$ olmalıdır, bu yüzden $g(n) = n^2 + \frac{25}{8}(n - 1)(n - 2)(n - 3)(n - 4)$.
:::

::: solution exr:npt-big-term
990 için $n^2 - 3n - 990 = 0$ denkleminin diskriminantı $9 + 3960 = 3969 = 63^2$'dir, bu yüzden $n = \frac{3 + 63}{2} = 33$ ve $990 = a_{33}$. 1000 için diskriminant $4009$'dur ve $63^2$ ile $64^2$ arasındadır. Bu yüzden $n$ bir doğal sayı değildir ve 1000 bir terim değildir.
:::

::: solution exr:npt-towards-two
(a) $a_{n+1} - a_n = \frac{2n + 3}{n + 4} - \frac{2n + 1}{n + 3} = \frac{(2n + 3)(n + 3) - (2n + 1)(n + 4)}{(n + 3)(n + 4)} = \frac{5}{(n + 3)(n + 4)} > 0$.

(b) $2 - a_n = \frac{2n + 6 - 2n - 1}{n + 3} = \frac{5}{n + 3} > 0$.

(c) $\frac{5}{n + 3} < 0.01$ olmalıdır, yani $n + 3 > 500$. Demek ki $n = 498$'den itibaren.
:::

::: solution exr:npt-ratios
(a) Oran $\frac{n + 1}{3n}$'dir ve her $n \ge 1$ için $n + 1 < 3n$. Bu yüzden dizi ilk terimden itibaren azalır.

(b) Oran $\frac{2}{n + 1}$'dir. $n = 1$ için oran 1'dir, yani $a_1 = a_2 = 2$, ve $n \ge 2$ için 1'den küçüktür. Dizi ikinci terimden itibaren azalır.
:::

::: solution exr:npt-no-quadratic
$2^n$ dizisinin farkları $2^{n+1} - 2^n = 2^n$'dir, bu yüzden ikinci farklar yine $2^n$'dir: $2, 4, 8, \dots$ Bunlar sabit değildir. @prop:npt-quadratic gereğince her $pn^2 + qn + r$ formülünün ikinci farkları sabit ve $2p$'dir. Bu yüzden böyle bir formül $2^n$ değerlerini vermez.
:::

::: hint exr:npt-third
$\frac s6 n^3$ terimini çıkarın. @exr:npt-cubes gereğince bunun üçüncü farkları $s$'dir, bu yüzden kalanın üçüncü farkları 0'dır. O zaman kalanın ikinci farkları sabittir. @thm:npt-second teoremini kullanın.
:::

::: hint exr:npt-hexagons
$a_{n+1} - a_n$ farkı, $6n$ noktalı yeni halkadır. Bu yüzden ikinci farkların hepsi 6'dır. @thm:npt-second teoremini ve $a_1 = 1$, $a_2 = 7$ terimlerini kullanın.
:::

::: hint exr:npt-sums
$(S_n)$ dizisinin farkları $S_{n+1} - S_n = a_{n+1}$'dir. $a_n = n$ için toplamlar $1, 3, 6$ diye başlar.
:::
