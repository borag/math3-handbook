---
title: Çözümler
source: content/S4-big-numbers/09-prime-numbers/solutions.md
source_hash: "7402f5bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:prime-rectangles
1. $1 \times 10$ ve $2 \times 5$. 10'un çarpanları 1, 2, 5 ve 10'dur.
2. 5 ve 11 asal sayıdır. $4 = 2 \times 2$ ve $9 = 3 \times 3$ bileşik sayıdır.
3. Bir asal sayının tam olarak iki çarpanı vardır. 1 sayısının yalnızca bir çarpanı vardır: 1'in kendisi.
:::

::: answer chk:prime-test
1. $23 \div 2$, $23 \div 3$ ve $23 \div 4$ işlemlerinin hepsinde kalan var ve $5 \times 5 = 25$, 23'ten büyüktür. Yani 23 asal sayıdır.
2. $51 \div 3 = 17$ ve kalan yok, yani $51 = 3 \times 17$ bileşik sayıdır.
3. 74 çifttir ve 2'den büyüktür, yani $74 = 2 \times 37$ bileşik sayıdır.
:::

::: answer chk:prime-sieve
1. 31, 37, 41, 43 ve 47.
2. Hayır. $77 = 7 \times 11$. 7'nin katlarının üstünü çizdiğiniz adımda onun da üstü çizilir.
3. Hayır. Yani kalbur onun üstünü çizmez ve 97 asal sayıdır.
:::

::: answer chk:prime-break
1. $18 = 2 \times 9 = 2 \times 3 \times 3$.
2. $100 = 10 \times 10 = 2 \times 2 \times 5 \times 5$.
3. Hayır, çünkü 6 ve 8 asal sayı değildir. $6 = 2 \times 3$ ve $8 = 2 \times 2 \times 2$, yani $48 = 2 \times 2 \times 2 \times 2 \times 3$.
:::

::: answer chk:prime-game
1. 14 ve 41. Yalnızca 41 asal sayıdır, çünkü $14 = 2 \times 7$.
2. Örneğin 2 ve 2 (yalnızca 22), 2 ve 5 (25 ve 52). Ayrıca 4 ve 4, 5 ve 5, 6 ve 6, 1 ve 5 (15 ve $51 = 3 \times 17$).
:::

::: solution exr:prime-rect-list
8: $1 \times 8$ ve $2 \times 4$; çarpanları 1, 2, 4 ve 8'dir. 14: $1 \times 14$ ve $2 \times 7$; çarpanları 1, 2, 7 ve 14'tür. 16: $1 \times 16$, $2 \times 8$ ve $4 \times 4$; çarpanları 1, 2, 4, 8 ve 16'dır.
:::

::: solution exr:prime-factors-list
2: 1 ve 2. 17: 1 ve 17. 29: 1 ve 29. 21: 1, 3, 7 ve 21. Yani 2, 17 ve 29 asal sayıdır, 21 ise değildir, çünkü $21 = 3 \times 7$.
:::

::: solution exr:prime-or-not
11, 19 ve 31 asal sayıdır. 6, 25 ve 27 bileşik sayıdır: $6 = 2 \times 3$, $25 = 5 \times 5$, $27 = 3 \times 9$.
:::

::: solution exr:prime-sieve-read
1'den 10'a kadar dört asal sayı var: 2, 3, 5 ve 7. 41'den 50'ye kadar üç tane: 41, 43 ve 47. 91'den 100'e kadar bir tane: 97.
:::

::: solution exr:prime-fill
(a) $18 = 2 \times 9$ ve $9 = 3 \times 3$, yani $18 = 2 \times 3 \times 3$. (b) $45 = 5 \times 9$ ve $9 = 3 \times 3$, yani $45 = 3 \times 3 \times 5$. (c) Her 10, $2 \times 5$'tir, yani $100 = 2 \times 2 \times 5 \times 5$.
:::

::: solution exr:prime-test-numbers
37: 2'ye, 3'e, 4'e, 5'e ve 6'ya bölünce hep kalan var ve $7 \times 7 = 49$, 37'den büyüktür, yani 37 asal sayıdır. 39: $39 = 3 \times 13$, bileşik sayıdır. 49: $49 = 7 \times 7$, bileşik sayıdır. 53: 2'ye, 3'e, 4'e, 5'e, 6'ya ve 7'ye bölünce hep kalan var ve $8 \times 8 = 64$, 53'ten büyüktür, yani 53 asal sayıdır.
:::

::: solution exr:prime-break-list
$12 = 2 \times 2 \times 3$. $30 = 2 \times 3 \times 5$. $45 = 3 \times 3 \times 5$. $64 = 2 \times 2 \times 2 \times 2 \times 2 \times 2$.
:::

::: solution exr:prime-riddle
20 ile 30 arasındaki asal sayılar 23 ve 29'dur. 23'ün rakamlarının toplamı 5, 29'un rakamlarının toplamı 11'dir. Yani sayı 29'dur.
:::

::: solution exr:prime-odd-composite
9, 15, 21, 25, 27, 33, 35, 39, 45 ve 49. On tane var.
:::

::: solution exr:prime-chairs
Hayır. 23 asal sayıdır, yani tek dikdörtgeni 23 sandalyelik 1 sıradır. 24 sandalyeyle on ikişer sandalyeli 2 sıra, sekizer sandalyeli 3 sıra ya da altışar sandalyeli 4 sıra yapabilir. Bu dikdörtgenleri çevirebilir de: dörder sandalyeli 6 sıra, üçer sandalyeli 8 sıra ya da ikişer sandalyeli 12 sıra.
:::

::: solution exr:prime-ends-in-1
Örneğin $21 = 3 \times 7$, $51 = 3 \times 17$, $81 = 9 \times 9$ ve $91 = 7 \times 13$.
:::

::: solution exr:prime-gap-2
3 ve 5, 5 ve 7, 11 ve 13, 17 ve 19, 29 ve 31, 41 ve 43.
:::

::: solution exr:prime-two-choices
Yalnızca 1 ve 3 atışı: hem 13 hem 31 asal sayıdır. Diğer her atışta iki sayıdan en çok biri asal sayıdır. Örneğin 1 ve 4 ile 14 ve 41'i yapabilirsiniz ve yalnızca 41 asal sayıdır.
:::

::: hint exr:prime-211
211, (a) şıkkındaki sayıdan 1 fazladır. 211'i 2'ye böldüğünüzde kalan kaç olur? 3'e böldüğünüzde?
:::

::: solution exr:prime-211
(a) $2 \times 3 \times 5 \times 7 = 210$. (b) 210, 2'nin, 3'ün, 5'in ve 7'nin katıdır. 2'nin 210'dan sonraki katı 212'dir; 3'ün, 5'in ve 7'nin sonraki katları da 213, 215 ve 217'dir. Yani 210'dan 1 fazla olan 211 bunların hiçbirinin katı değildir: her bölmede kalan 1'dir. (c) Sonra 11 ve 13'ü deneyin: $211 = 11 \times 19 + 2$ ve $211 = 13 \times 16 + 3$. 14'e kadar olan diğer sayılar, örneğin 4, 6, 9 ve 10, 2'nin, 3'ün ya da 5'in katıdır ve 211 bunların katı değildir. Sonra $15 \times 15 = 225$, 211'den büyüktür, yani durabiliriz. Bu yüzden 211 asal sayıdır.
:::

::: hint exr:prime-sums
11 için iki asal sayıdan biri çift olmalıdır. Hangi asal sayı çifttir?
:::

::: solution exr:prime-sums
$4 = 2 + 2$, $6 = 3 + 3$, $8 = 3 + 5$, $10 = 5 + 5$, $12 = 5 + 7$, $14 = 7 + 7$, $16 = 5 + 11$, $18 = 7 + 11$, $20 = 7 + 13$. Bazı sayıların birden fazla yolu vardır, örneğin $10 = 3 + 7$. 11 için: iki tek sayının toplamı çifttir, yani iki asal sayıdan biri çift olmalıdır. Çift olan asal sayı yalnızca 2'dir ve $11 = 2 + 9$. Ama 9 asal sayı değildir. Yani 11, iki asal sayının toplamı değildir.
:::

::: hint exr:prime-most-rectangles
Çarpan çiftlerini sayın. 2, 3 ve 4 gibi çok sayıda küçük çarpanı olan sayıları denemek iyi olur.
:::

::: solution exr:prime-most-rectangles
36 ve 48; her biri 5 dikdörtgen oluşturur. 36 için: $1 \times 36$, $2 \times 18$, $3 \times 12$, $4 \times 9$ ve $6 \times 6$. 48 için: $1 \times 48$, $2 \times 24$, $3 \times 16$, $4 \times 12$ ve $6 \times 8$. 24, 30, 40 ve 42 gibi sayılar yalnızca 4 dikdörtgen oluşturur.
:::
