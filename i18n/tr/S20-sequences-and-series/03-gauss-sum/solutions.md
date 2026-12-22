---
title: Çözümler
source: content/S20-sequences-and-series/03-gauss-sum/solutions.md
source_hash: "a11435eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gau-story
1. Yalnızca sınıfın bir aritmetik seriyi toplaması gerektiğini söyler. Sayıları ya da yöntemi vermez.
2. $\frac{60 \cdot 61}{2} = 1830$.
3. Fark olarak: $\frac{200 \cdot 201}{2} - \frac{100 \cdot 101}{2} = 20\,100 - 5050 = 15\,050$. İki satırla: 100 sayı vardır ve her sütunun toplamı $101 + 200 = 301$'dir, bu yüzden toplam $\frac{100 \cdot 301}{2} = 15\,050$'dir.
4. 7 ve $21 - 7 = 14$ sayıları.
:::

::: answer chk:gau-triangular
1. $T_{12} = 78$, $T_{13} = 91$ ve $78 + 91 = 169 = 13^2$.
2. $T_n$ kareden oluşan iki merdiven, $n$ sütunlu ve $n + 1$ satırlı bir dikdörtgeni doldurur, bu yüzden bir merdiven $n(n + 1)$'in yarısıdır.
3. $8 \cdot 300 + 1 = 2401 = 49^2$, bu yüzden $300 = T_{24}$. $8 \cdot 400 + 1 = 3201$ sayısı $56^2 = 3136$ ile $57^2 = 3249$ arasında yer alır, bu yüzden 400 bir üçgensel sayı değildir.
4. $289 = 17^2$ ve $\frac{17 - 1}{2} = 8$, bu yüzden $36 = T_8$.
:::

::: answer chk:gau-arith-series
1. Adım 4'tür ve $\frac{98 - 2}{4} = 24$, bu yüzden 25 terim vardır. Toplam $\frac{25 \cdot 100}{2} = 1250$'dir.
2. $S_{20} = \frac{20(14 + 19 \cdot 4)}{2} = 10 \cdot 90 = 900$.
3. $a_1 = S_1 = 7$ ve $d = 2 \cdot 2 = 4$, bu yüzden $a_{10} = 7 + 9 \cdot 4 = 43$.
4. $\frac{497 - 12}{5} + 1 = 97 + 1 = 98$ terim.
:::

::: answer chk:gau-odd
1. $30^2 = 900$ ve $30 \cdot 31 = 930$.
2. 51, 26. tek sayıdır ve 99, 50. tek sayıdır, bu yüzden toplam $50^2 - 25^2 = 2500 - 625 = 1875$'tir.
3. Toplamda $4.9 \cdot 25 = 122.5$ m ve beşinci saniyede $4.9 \cdot 9 = 44.1$ m.
4. Üstte 6 kare, yanda 6 kare ve köşede 1 kare vardır: 13 kare, yani 7. tek sayı.
:::

::: answer chk:gau-backwards
1. $T_{31} = 496$ ve $T_{32} = 528$, bu yüzden 32 terim.
2. $S_n = \frac{n(10 + 2(n - 1))}{2} = n(n + 4) = 192$ eşitliğinden $(n - 12)(n + 16) = 0$ bulunur, bu yüzden $n = 12$.
3. $n(n - 1) = 90$, bu yüzden 10 kişi.
4. $n(n - 3) = 60$ eşitliğinden $n^2 - 3n - 60 = 0$ bulunur ve diskriminant $249$'dur. Bu sayı bir kare değildir, bu yüzden 30 köşegenli çokgen yoktur.
:::

## Alıştırmalar

::: solution exr:gau-whole
(a) $\frac{80 \cdot 81}{2} = 3240$. (b) $\frac{250 \cdot 251}{2} = 31\,375$. (c) 40 terim ve sütun toplamı $41 + 80 = 121$: $\frac{40 \cdot 121}{2} = 2420$.
:::

::: solution exr:gau-series
(a) $\frac{99 - 4}{5} + 1 = 20$ terim, toplam $\frac{20 \cdot 103}{2} = 1030$. (b) $\frac{100 - 1}{3} + 1 = 34$ terim, toplam $\frac{34 \cdot 101}{2} = 1717$. (c) $\frac{40 + 12}{4} + 1 = 14$ terim, toplam $\frac{14 \cdot 28}{2} = 196$.
:::

::: solution exr:gau-step
$S_{25} = \frac{25(12 + 24 \cdot 5)}{2} = \frac{25 \cdot 132}{2} = 1650$. $S_{15} = \frac{15(-6 + 14 \cdot (-2))}{2} = \frac{15 \cdot (-34)}{2} = -255$.
:::

::: solution exr:gau-which-triangle
$8m + 1$ değerleri 841, 1225, 1601 ve 2601'dir. Kareler $29^2$, $35^2$ ve $51^2$'dir, bu yüzden $105 = T_{14}$, $153 = T_{17}$ ve $325 = T_{25}$. 1601 sayısı $40^2$ ile $41^2$ arasında yer alır, bu yüzden 200 bir üçgensel sayı değildir.
:::

::: solution exr:gau-odd-three
(a) 100 tek sayı: $100^2 = 10\,000$. (b) $100 \cdot 101 = 10\,100$. (c) $3(1 + 2 + \dots + 33) = 3 \cdot 561 = 1683$.
:::

::: solution exr:gau-stadium
Son sırada $30 + 24 \cdot 2 = 78$ koltuk vardır. Toplamda $\frac{25(30 + 78)}{2} = 1350$ koltuk vardır.
:::

::: solution exr:gau-clock
12 saatte $T_{12} = 78$ kez çalar, bu yüzden bir günde $2 \cdot 78 = 156$ kez çalar.
:::

::: solution exr:gau-two-terms
$a_5$'ten $a_{12}$'ye 7 adım vardır, bu yüzden $7d = 28$ ve $d = 4$. Sonra $a_1 = 17 - 4 \cdot 4 = 1$, $a_{20} = 77$ ve $S_{20} = \frac{20 \cdot 78}{2} = 780$.
:::

::: solution exr:gau-from-sums
$p = 5$ ve $q = -2$ ile @prop:gau-quadratic gereğince: $a_1 = 3$, $d = 10$ ve $a_n = 10n - 7$.
:::

::: solution exr:gau-constant
$a_1 = S_1 = 3$, $a_2 = S_2 - S_1 = 4$ ve $a_3 = S_3 - S_2 = 6$. Ardışık farklar 1 ve 2'dir, eşit değildir, bu yüzden dizi aritmetik değildir. @prop:gau-quadratic sabit terimi olmayan toplamlar ister. Burada $n \ge 2$ için $a_n = 2n$'dir ama $a_1 = 3$'tür, 2 değildir: 1 sabiti ilk terime girer.
:::

::: solution exr:gau-pass
$S_n = \frac{n(4 + 3(n - 1))}{2} = \frac{n(3n + 1)}{2}$. $3n^2 + n - 2000 = 0$ denkleminden pozitif kök $\frac{-1 + \sqrt{24\,001}}{6} \approx 25.6$ bulunur. Bu yüzden $n = 26$: $S_{25} = 950$ ve $S_{26} = 1027$.
:::

::: solution exr:gau-saving
$S_n = \frac{n(20 + 5(n - 1))}{2} = \frac{5n(n + 3)}{2}$. $n^2 + 3n - 400 = 0$ denkleminden pozitif kök $\frac{-3 + \sqrt{1609}}{2} \approx 18.6$ bulunur. Bu yüzden 19 hafta sonra: $S_{18} = 945$ ve $S_{19} = 1045$.
:::

::: solution exr:gau-league
$\frac{n(n - 1)}{2}$ takım çiftinin her biri iki kez oynar, bu yüzden $n(n - 1)$ maç vardır: 20 takım için 380. $n^2 - n - 240 = 0$ denkleminden $(n - 16)(n + 15) = 0$ bulunur, bu yüzden 16 takım.
:::

::: solution exr:gau-largest-sum
Terimler $a_n = 53 - 3n$'dir. $a_{17} = 2$'ye kadar pozitiftirler ve $a_{18} = -1$'dir. Bu yüzden $S_{17} = \frac{17(50 + 2)}{2} = 442$ en büyüğüdür. $S_n = \frac{n(103 - 3n)}{2}$, $3n > 103$ olduğunda negatiftir, yani ilk kez $n = 35$ için.
:::

::: solution exr:gau-middle
$n = 2m + 1$ terimle, $a_1$ ve $a_n$, $a_{m + 1}$'in $m$ adım altında ve üstündedir, bu yüzden $a_1 + a_n = 2a_{m + 1}$. @thm:gau-sum gereğince $S_n = \frac{n \cdot 2a_{m + 1}}{2} = n a_{m + 1}$. Orta terimi 13 olan 7 terim için toplam, @fig:gau-balance içindeki gibi $7 \cdot 13 = 91$'dir.
:::

::: hint exr:gau-consecutive
$a$'dan başlayan $k$ terimle toplam $\frac{k(2a + k - 1)}{2}$'dir. Bu yüzden $k(2a + k - 1) = 200$ olur ve iki çarpandan biri tek, öbürü çifttir. 64 için çarpım 128'dir ve 128'in 1'den büyük, tek sayı olan bir çarpanı yoktur.
:::

::: hint exr:gau-digits
0'dan 99'a kadar sayıları iki rakamla, 00'dan 99'a kadar yazın. Her sayıyı, onunla 99 yapan sayıyla eşleştirin, örneğin 27 ve 72. Her çiftin rakamları toplamı 18'dir.
:::

::: hint exr:gau-nine
$9T_n + 1 = T_{3n + 1}$ olduğunu gösterin. İkinci soru için $25T_n + 3$ ile $T_{5n + 2}$'yi karşılaştırın.
:::
