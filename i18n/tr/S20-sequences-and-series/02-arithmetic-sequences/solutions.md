---
title: Çözümler
source: content/S20-sequences-and-series/02-arithmetic-sequences/solutions.md
source_hash: "46429271"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ari-same-step
1. (a) Aritmetik, $d = 4$. (b) Aritmetik değil: farklar $-2, 2, -2, \dots$ olur. (c) Aritmetik, $d = 0.3$.
2. $4, 1, -2, -5, -8$.
3. Hayır. Üç terim bir diziyi belirlemez. Örneğin $a_n = 5n + (n - 1)(n - 2)(n - 3)$ dizisinin sonraki terimi $20 + 6 = 26$'dır.
4. Sabit 5 dizisinde $d = 0$, $-2a_n$ dizisinde $d = -6$'dır. Bu yüzden $5 - 2a_n$ dizisinin ortak farkı $-6$'dır.
:::

::: answer chk:ari-nth-term
1. $a_{25} = -6 + 24 \cdot 5 = 114$.
2. $d = \frac{30 - 10}{7 - 3} = 5$, $a_1 = 10 - 2 \cdot 5 = 0$ ve $a_{20} = 19 \cdot 5 = 95$.
3. $a_n = 7n - 5$. $7n - 5 = 200$ denkleminden $n = \frac{205}{7}$ bulunur. Bu bir doğal sayı değildir, bu yüzden 200 bir terim değildir. $7n - 5 = 205$ denkleminden $n = 30$ bulunur, bu yüzden 205, 30. terimdir.
4. $\frac{1 - 100}{-3} + 1 = 33 + 1 = 34$ terim.
:::

::: answer chk:ari-graphs
1. $a_n = 4n + 3$. Eğim 4'tür.
2. Evet, @thm:ari-linear gereğince aritmetiktir ve $d = -0.5$'tir. Dizi azalır.
3. $a_n = 4n + 1 > 1000$ eşitsizliği $n > 249.75$ olduğunda sağlanır. Yani $a_{250} = 1001$ ve sonrasındaki terimler.
4. Hayır. $a_2 - a_1 = 3$ ve $a_3 - a_2 = 5$ farkları eşit değildir.
:::

::: answer chk:ari-middle
1. $x = \frac{7 + 21}{2} = 14$.
2. Evet: $\frac12 = \frac{1}{2}\left(\frac13 + \frac23\right)$, $d = \frac16$ ile.
3. $3 + 15 = 9 + 9 = 7 + 11$ olduğundan @prop:ari-pairs gereğince $2a_9 = 50$ ve $a_9 = 25$ olur, ayrıca $a_7 + a_{11} = 50$'dir.
4. $d = \frac{10 - (-2)}{4} = 3$: sayılar $1, 4, 7$'dir.
:::

::: answer chk:ari-uses
1. $80 + 9 \cdot 6 = 134$ cm.
2. $5150, 5300, 5450$, $d = 150$ ile.
3. $23 - 2 = 21 = 3 \cdot 7$ olduğundan 23'ü bir pazartesidir. $29 - 2 = 27 = 3 \cdot 7 + 6$ olduğundan 29'u, bir pazartesiden 6 gün sonradır: bir pazar.
4. Liste $1, 7, \dots, 499$'dur, çünkü $499 = 6 \cdot 83 + 1$. Listede $\frac{499 - 1}{6} + 1 = 84$ terim vardır.
:::

## Alıştırmalar

::: solution exr:ari-which
(a) Aritmetik, $d = 5$. (b) Aritmetik değil: farklar $4, 12, 36, \dots$ olur. (c) Aritmetik, $d = -3$. (d) Aritmetik değil: $a_2 - a_1 = -\frac12$ ama $a_3 - a_2 = -\frac16$. (e) $a_{n+1} - a_n = \frac15$, bu yüzden dizi aritmetiktir ve $d = \frac15$'tir.
:::

::: solution exr:ari-terms
(a) $-7, -3, 1, 5, 9$ ve $a_{20} = -7 + 19 \cdot 4 = 69$. (b) $12, 9.5, 7, 4.5, 2$ ve $a_{20} = 12 - 19 \cdot 2.5 = -35.5$.
:::

::: solution exr:ari-formula
$a_1 = 5$ ve $d = 7$, bu yüzden $a_n = 5 + 7(n - 1) = 7n - 2$ ve $a_{50} = 348$.
:::

::: solution exr:ari-from-two
$d = \frac{39 - 14}{8 - 3} = 5$, $a_1 = 14 - 2 \cdot 5 = 4$ ve $a_{20} = 4 + 19 \cdot 5 = 99$.
:::

::: solution exr:ari-is-term
$a_n = 7n - 5$. $7n - 5 = 100$ denkleminden $n = 15$ bulunur, bu yüzden 100, 15. terimdir. $7n - 5 = 300$ denkleminden $n = \frac{305}{7}$ bulunur. Bu bir doğal sayı değildir, bu yüzden 300 bir terim değildir.
:::

::: solution exr:ari-count
$\frac{405 - 13}{4} + 1 = 99$ terim ve $\frac{70 - (-20)}{3} + 1 = 31$ terim.
:::

::: solution exr:ari-lamps
Lambalar $0, 40, 80, \dots, 1200$ m noktalarında durur. $\frac{1200}{40} + 1 = 31$ lamba vardır.
:::

::: solution exr:ari-cans
Sıralarda $5, 6, \dots, 24$ kutu vardır, bu yüzden $\frac{24 - 5}{1} + 1 = 20$ sıra vardır.
:::

::: solution exr:ari-insert
6 adım vardır, bu yüzden $d = \frac{20 - (-4)}{6} = 4$ ve sayılar $0, 4, 8, 12, 16$'dır. 20'den $-4$'e giderken $d = -4$ bulunur ve aynı sayılar ters sırayla gelir.
:::

::: solution exr:ari-squares-sum
Sayıları $a - d, a, a + d$ diye yazın. O zaman $3a = 21$ ve $a = 7$ olur. Kareler $(7 - d)^2 + 49 + (7 + d)^2 = 147 + 2d^2 = 155$ verir, bu yüzden $d^2 = 4$ ve $d = \pm 2$. Sayılar $5, 7, 9$'dur.
:::

::: solution exr:ari-meet
$120 - 4n = 3 + 5n$ denkleminden $9n = 117$ ve $n = 13$ bulunur: iki terim de 68'dir. O zaman $b_n > a_n$ koşulu $9n > 117$ demektir, yani $n \ge 14$.
:::

::: solution exr:ari-triangle
Açıları $a - d, a, a + d$ diye yazın. Toplamları $3a = 180^\circ$ olduğundan $a = 60^\circ$ olur. $60 + d = 2(60 - d)$ ise $d = 20$ ve açılar $40^\circ, 60^\circ, 80^\circ$'dir.
:::

::: solution exr:ari-every-other
Her $k$ için $a_{2k+1} - a_{2k-1} = (a_{2k+1} - a_{2k}) + (a_{2k} - a_{2k-1}) = 2d$ olur, bu yüzden tek indisli terimler ortak farkı $2d$ olan bir aritmetik dizi oluşturur. Aynı biçimde, @prop:ari-two-terms gereğince $a_{3k+3} - a_{3k} = 3d$ olur.
:::

::: solution exr:ari-product
(a) $a_n = b_n = n$ için $1, 4, 9, \dots$ elde edilir ve bu aritmetik değildir. (b) $a_n = pn + q$ ve $b_n = rn + s$ yazın. O zaman $a_{n+1}b_{n+1} - a_n b_n = pr(2n + 1) + ps + qr$ olur. Bu, tüm $n$ için ancak ve ancak $pr = 0$ olduğunda aynıdır. Yani $a_n b_n$ dizisi, ancak ve ancak iki diziden biri sabit olduğunda aritmetiktir.
:::

::: solution exr:ari-plans
Maliyetler $600 + 240n$ ve $300n$'dir. Birinci spor salonu, $600 + 240n < 300n$ olduğunda, yani $n > 10$ olduğunda daha ucuzdur. 10 girişte ikisi de 3000 lira tutar.
:::

::: hint exr:ari-swap
@prop:ari-two-terms gereğince $d = \frac{a_n - a_m}{n - m} = \frac{m - n}{n - m} = -1$. Sonra $a_{m+n} = a_m + n \cdot d$ olur.
:::

::: hint exr:ari-primes
$a_{1 + a_1} = a_1 + a_1 d$ terimine bakın ve onu çarpanlarına ayırın.
:::

::: hint exr:ari-right-triangle
Kenarları $d > 0$ olmak üzere $a - d, a, a + d$ diye yazın. En uzun kenar hipotenüstür. $(a + d)^2 = a^2 + (a - d)^2$ eşitliğini açarak $a = 4d$ bulun.
:::
