---
title: Çözümler
source: content/S20-sequences-and-series/07-recursion-fibonacci/solutions.md
source_hash: "2bb8e715"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rcs-rules
1. 2, 4, 10, 28, 82.
2. $a_1 = 7$ ve $a_{n+1} = a_n + 4$. Açık formül $a_n = 4n + 3$'tür.
3. $b_n = 3^{n-1} + 1$ olsun. O zaman $b_1 = 1 + 1 = 2 = a_1$. Ayrıca $3b_n - 2 = 3^n + 3 - 2 = 3^n + 1 = b_{n+1}$, yani $(b_n)$ kurala uyar. @prop:rcs-same-start gereğince her $n$ için $a_n = b_n$ olur.
4. $p = \frac{6}{1 - 0.5} = 12$. @prop:rcs-linear gereğince $a_n = 12 + 8 \cdot 0.5^{n-1}$.
:::

::: answer chk:rcs-rabbits
1. $F_{21} = 4181 + 6765 = 10\,946$ ve $F_{22} = 6765 + 10\,946 = 17\,711$.
2. 2, 5, 7, 12, 19, 31.
3. 10\. aydaki yavru çiftler, 9. aydaki yetişkin çiftlerdir, bu yüzden bunların sayısı $A_9 = F_8 = 21$'dir.
4. $F_0 = 0$ ve $F_{-1} = 1$. $F_0 = F_{-1} + F_{-2}$ eşitliğinden $F_{-2} = -1$, $F_{-1} = F_{-2} + F_{-3}$ eşitliğinden $F_{-3} = 2$ bulunur.
:::

::: answer chk:rcs-counting
1. $c_6 = F_7 = 13$.
2. Üç kare; bir kare, sonra bir domino; bir domino, sonra bir kare.
3. $F_{11} = F_7 F_5 + F_6 F_4 = 13 \cdot 5 + 8 \cdot 3 = 65 + 24 = 89$.
4. 2 basamaklık iki adım 4 basamak eder, bu yüzden 1 basamaklık 3 adım kalır. Tırmanışta 5 adım vardır ve uzun adımların 2 yerini bu 5 yer arasından seçeriz. 10 yol vardır.
:::

::: answer chk:rcs-patterns
1. $F_{17} - 1 = 1597 - 1 = 1596$.
2. $F_7 F_8 = 13 \cdot 21 = 273$.
3. 100, 3'e bölünmez, bu yüzden $F_{100}$ tek sayıdır.
4. $F_{11} F_9 - F_{10}^2 = 89 \cdot 34 - 55^2 = 3026 - 3025 = 1 = (-1)^{10}$.
:::

::: answer chk:rcs-golden
1. $\frac{233}{144} \approx 1.6181$. Bu değer $\phi \approx 1.6180$'in üstündedir: $n$ çiftken $F_{n+1} / F_n$ oranları $\phi$'nin üstünde kalır.
2. $\left(\frac{1 + \sqrt5}{2}\right)^2 = \frac{1 + 2\sqrt5 + 5}{4} = \frac{6 + 2\sqrt5}{4} = \frac{3 + \sqrt5}{2} = 1 + \frac{1 + \sqrt5}{2}$.
3. $\phi^3 = \phi \cdot \phi^2 = \phi^2 + \phi = 2\phi + 1$ ve $\phi^4 = 2\phi^2 + \phi = 3\phi + 2$.
4. $\phi^{20} / \sqrt5 \approx 6765.00003$, bu yüzden $F_{20} = 6765$.
:::

## Alıştırmalar

::: solution exr:rcs-first-terms
(a) 3, 5, 9, 17, 33. (b) 1, 3, 7, 13, 21. (c) $1, \frac12, \frac23, \frac35, \frac58$. (c) şıkkındaki kesirler $\frac{F_n}{F_{n+1}}$ kesirleridir; yani @sec:rcs-golden kısmındaki oranların ters çevrilmişleridir.
:::

::: solution exr:rcs-to-rule
(a) $a_1 = 5$, $a_{n+1} = a_n + 3$ ve $a_n = 3n + 2$. (b) $a_1 = 3$, $a_{n+1} = 2a_n$ ve $a_n = 3 \cdot 2^{n-1}$. (c) $a_1 = 1$, $a_{n+1} = a_n + 2n + 1$ ve $a_n = n^2$, çünkü $(n + 1)^2 = n^2 + 2n + 1$.
:::

::: solution exr:rcs-fib-table
$F_{21}$ ile $F_{25}$ arası 10 946, 17 711, 28 657, 46 368 ve 75 025'tir. Toplam $F_{22} - 1 = 17\,710$'dur.
:::

::: solution exr:rcs-backwards
$F_0 = 0$, $F_{-1} = 1$, $F_{-2} = -1$, $F_{-3} = 2$, $F_{-4} = -3$, $F_{-5} = 5$, $F_{-6} = -8$. Demek ki tek $n$ için $F_{-n} = F_n$ ve çift $n$ için $F_{-n} = -F_n$ olur: $F_{-n} = (-1)^{n+1} F_n$.
:::

::: solution exr:rcs-stairs-five
İlk adım 1 ise beş yol vardır: 1+1+1+1+1, 1+1+1+2, 1+1+2+1, 1+2+1+1, 1+2+2. İlk adım 2 ise üç yol vardır: 2+1+1+1, 2+1+2, 2+2+1. Hepsi birlikte $5 + 3 = 8 = F_6$ eder.
:::

::: solution exr:rcs-pond-limit
Sabit nokta $p = \frac{50}{1 - 0.9} = 500$'dür. @prop:rcs-linear gereğince $a_n = 500 - 400 \cdot 0.9^{n-1}$ ve $a_{10} = 500 - 400 \cdot 0.9^9 \approx 345.0$ litre bulunur.
:::

::: solution exr:rcs-lucas
1, 3, 4, 7, 11, 18, 29, 47, 76, 123. Örneğin $L_5 = 11 = F_4 + F_6 = 3 + 8$ ve $L_6 = 18 = F_5 + F_7 = 5 + 13$.
:::

::: solution exr:rcs-odd-sum
Toplamlar 1, 3, 8, 21'dir, bu yüzden tahmin $F_{2n}$ olur. $F_0 = 0$ ile kural $F_{2k} = F_{2k-1} + F_{2k-2}$ verir, yani $F_{2k-1} = F_{2k} - F_{2k-2}$. $b_k = F_{2k-2}$ olsun. O zaman $F_{2k-1} = b_{k+1} - b_k$ olur ve @thm:sig-telescope gereğince toplam $b_{n+1} - b_1 = F_{2n} - F_0 = F_{2n}$ eder.
:::

::: solution exr:rcs-even-sum
$k = 1$'den $2n$'ye kadar bütün $F_k$ değerlerinin toplamı, @prop:rcs-sum gereğince $F_{2n+2} - 1$'dir. @exr:rcs-odd-sum alıştırmasına göre tek indisli terimler $F_{2n}$ verir. Bu yüzden çift indisli terimler $F_{2n+2} - 1 - F_{2n} = F_{2n+1} - 1$ verir.
:::

::: solution exr:rcs-three
Kalanlar 1, 1, 2, 0, 2, 2, 1, 0 olur, sonra yine 1, 1, 2, 0, 2, 2, 1, 0 gelir. $F_{n+2}$'nin kalanı yalnızca $F_{n+1}$ ve $F_n$'nin kalanlarına bağlıdır. $n = 9$ için ikili $n = 1$'deki gibi $(1, 1)$'dir, bu yüzden @prop:rcs-same-start gereğince kalanlar, @prop:rcs-parity önermesindeki gibi, periyodu 8 olacak biçimde tekrarlanır. Bir periyotta 0'lar 4. ve 8. yerdedir. Bu yüzden $F_n$ ancak ve ancak $n$, 4'e bölünüyorsa 3'e bölünür.
:::

::: solution exr:rcs-strings
Sayılar 2, 3, 5, 8'dir. Uzunluğu $n + 2$ olan iyi bir dizgi 0 ile ya da 10 ile başlar. 0'dan sonra uzunluğu $n + 1$ olan her iyi dizgi gelebilir. 10'dan sonra uzunluğu $n$ olan her iyi dizgi gelebilir. Yani $s_{n+2} = s_{n+1} + s_n$ olur ve $s_1 = 2 = F_3$, $s_2 = 3 = F_4$'tür. @prop:rcs-two-start gereğince $s_n = F_{n+2}$ bulunur.
:::

::: solution exr:rcs-three-steps
$t_1 = 1$, $t_2 = 2$ ve $t_3 = 4$ (1+1+1, 1+2, 2+1, 3). İlk adım 1, 2 ya da 3'tür, bu yüzden $t_{n+3} = t_{n+2} + t_{n+1} + t_n$. Sonra $t_4 = 7$, $t_5 = 13$, $t_6 = 24$ ve $t_7 = 44$ bulunur.
:::

::: solution exr:rcs-dose
Bir gün sonra $a_n$'nin %75'i kalır, sonra bir sonraki doz gelir. Yani $a_{n+1} = 0.75a_n + 100$. Sabit nokta $\frac{100}{0.25} = 400$'dür ve $a_n = 400 - 300 \cdot 0.75^{n-1}$. $300 \cdot 0.75^{n-1} < 10$, yani $0.75^{n-1} < \frac{1}{30}$ olmalıdır. Bu ilk kez $n - 1 = 12$ için sağlanır: $a_{12} \approx 387.3$ ve $a_{13} \approx 390.5$. Yani 13 doz gerekir.
:::

::: solution exr:rcs-golden-power
$\phi^3 = 2\phi + 1$, $\phi^4 = 3\phi + 2$ ve $\phi^5 = 5\phi + 3$. $\phi^n = F_n\phi + F_{n-1}$ ise
$$ \phi^{n+1} = F_n\phi^2 + F_{n-1}\phi = F_n(\phi + 1) + F_{n-1}\phi = (F_n + F_{n-1})\phi + F_n = F_{n+1}\phi + F_n. $$
Böylece $\phi^{10} = 55\phi + 34 \approx 122.992$.
:::

::: solution exr:rcs-puzzle-two
Karenin alanı 169, dikdörtgenin alanı $8 \cdot 21 = 168$'dir. $n = 7$ için Cassini özdeşliği $F_8 F_6 - F_7^2 = 168 - 169 = -1$ verir. Bu kez dikdörtgen kareden küçüktür, bu yüzden parçalar köşegen boyunca üst üste biner ve alanı 1 olan ince bir örtüşme oluşur.
:::

::: hint exr:rcs-gap
$d_{n+1} = F_{n+1} + F_n - \phi F_{n+1} = (1 - \phi)F_{n+1} + F_n$ ifadesini hesaplayın. Sonra $1 - \phi = \psi$ ve $1 = -\phi\psi$ olur. Son adım için $d_1 = 1 - \phi = \psi$ alın ve @prop:rcs-same-start önermesini kullanın.
:::

::: hint exr:rcs-gcd
$F_{n+1}$'i ve $F_n$'yi bölen bir sayı, onların farkı $F_{n-1}$'i de böler. Adım adım $F_2 = F_1 = 1$'e inin. Cassini özdeşliğini de kullanabilirsiniz.
:::

::: hint exr:rcs-pell
İlk karoya bakın: kırmızı bir kare, mavi bir kare ya da bir domino. $p_3 = 12$, $p_4 = 29$, $p_5 = 70$ ve $p_6 = 169$ bulursunuz. @sec:rcs-golden kısmındaki gibi, $x$ limiti $x = 2 + \frac1x$ eşitliğini sağlar.
:::
