---
title: Çözümler
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/solutions.md
source_hash: "28a70ba6"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

::: answer chk:gcl-common-divisors
1. 24 ve 36'nın ortak bölenleri 1, 2, 3, 4, 6 ve 12'dir. Buna göre $\operatorname{EBOB}(24, 36) = 12$.
2. 14 ve 25 aralarında asaldır: ortak bölenleri yalnızca 1'dir. 14 ve 21 aralarında asal değildir, çünkü 7 ikisini de böler.
3. 12'ye bölünerek $\tfrac{24}{36} = \tfrac{2}{3}$ bulunur. 15'e bölünerek $\tfrac{45}{60} = \tfrac{3}{4}$ bulunur.
4. $\operatorname{EBOB}(20, 30) = 10$ olduğundan en büyük karonun kenarı 10'dur.
:::

::: answer chk:gcl-common-multiples
1. 24, 48 ve 72. Buna göre $\operatorname{EKOK}(6, 8) = 24$.
2. $\operatorname{EKOK}(9, 12) = 36$ ve $\operatorname{EKOK}(7, 9) = 63$.
3. $\operatorname{EKOK}(8, 12) = 24$ olduğundan $\tfrac{3}{8} + \tfrac{5}{12} = \tfrac{9}{24} + \tfrac{10}{24} = \tfrac{19}{24}$.
4. $\operatorname{EKOK}(10, 15) = 30$ olduğundan 30 saniye sonra.
:::

::: answer chk:gcl-with-prime-factors
1. EBOB $2 \times 3^2 = 18$ olur. EKOK $2^3 \times 3^3 \times 5 = 1080$ olur.
2. $90 = 2 \times 3^2 \times 5$ ve $84 = 2^2 \times 3 \times 7$. Buna göre $\operatorname{EBOB}(90, 84) = 2 \times 3 = 6$ ve $\operatorname{EKOK}(90, 84) = 2^2 \times 3^2 \times 5 \times 7 = 1260$.
3. $\operatorname{EKOK}(a, b) = 960 \div 4 = 240$.
4. Ortak bir bölen iki sayıyı da bölmelidir. Bu yüzden bir asal çarpanın üssü, iki sayıdaki üslerin hiçbirini aşamaz. Küçük olan üs, ikisinin de izin verdiği en büyük üstür.
:::

::: answer chk:gcl-euclids-method
1. $\operatorname{EBOB}(45, 27) = \operatorname{EBOB}(18, 27) = \operatorname{EBOB}(18, 9) = \operatorname{EBOB}(9, 9) = 9$.
2. $252 = 1 \times 198 + 54$, $198 = 3 \times 54 + 36$, $54 = 1 \times 36 + 18$, $36 = 2 \times 18 + 0$. Buna göre $\operatorname{EBOB}(252, 198) = 18$.
3. $323 = 1 \times 221 + 102$, $221 = 2 \times 102 + 17$, $102 = 6 \times 17 + 0$. EBOB 17'dir, yani aralarında asal değildir.
4. @prop:gcl-subtract gereğince, $a, b$ ve $a - b, b$ ikililerinin ortak bölenleri tamamen aynıdır. Bu yüzden en büyük ortak bölenleri eşittir.
:::

::: solution exr:gcl-lists
1. 1, 2, 4 ve 8. EBOB 8'dir.
2. 1 ve 5. EBOB 5'tir.
3. Yalnızca 1. EBOB 1'dir.
:::

::: solution exr:gcl-coprime
1. Aralarında asal.
2. Aralarında asal değil: 3 ikisini de böler.
3. Aralarında asal değil: $51 = 3 \times 17$.
4. Aralarında asal: $25 = 5^2$ ve $36 = 2^2 \times 3^2$ sayılarının ortak asal çarpanı yoktur.
:::

::: solution exr:gcl-simplify
1. 6 ile sadeleştirilerek $\tfrac{3}{4}$.
2. 7 ile sadeleştirilerek $\tfrac{5}{7}$.
3. 24 ile sadeleştirilerek $\tfrac{2}{3}$.
:::

::: solution exr:gcl-multiples
1. 15.
2. 18.
3. 30.
4. 16.
:::

::: solution exr:gcl-add
1. $\operatorname{EKOK}(6, 8) = 24$: $\tfrac{4}{24} + \tfrac{9}{24} = \tfrac{13}{24}$.
2. $\operatorname{EKOK}(6, 10) = 30$: $\tfrac{25}{30} - \tfrac{9}{30} = \tfrac{16}{30} = \tfrac{8}{15}$.
:::

::: solution exr:gcl-primes
$\operatorname{EBOB}(a, b) = 2^2 \times 3 \times 5 = 60$ ve $\operatorname{EKOK}(a, b) = 2^3 \times 3^3 \times 5^2 = 5400$. Kontrol: $a = 600$, $b = 540$ ve $60 \times 5400 = 324\,000 = 600 \times 540$.
:::

::: solution exr:gcl-subtract
$\operatorname{EBOB}(56, 21) = \operatorname{EBOB}(35, 21) = \operatorname{EBOB}(14, 21) = \operatorname{EBOB}(14, 7) = \operatorname{EBOB}(7, 7) = 7$.
:::

::: solution exr:gcl-tiles
$360 = 2^3 \times 3^2 \times 5$ ve $504 = 2^3 \times 3^2 \times 7$ olduğundan $\operatorname{EBOB}(360, 504) = 2^3 \times 3^2 = 72$. En büyük karonun kenarı 72 cm'dir. $5 \times 7 = 35$ karo vardır, çünkü $360 \div 72 = 5$ ve $504 \div 72 = 7$.
:::

::: solution exr:gcl-bags
Torba sayısı 48'i ve 60'ı bölmelidir. Bu koşulu sağlayan en büyük sayı $\operatorname{EBOB}(48, 60) = 12$ olur. Her torbada $48 \div 12 = 4$ kurşun kalem ve $60 \div 12 = 5$ silgi vardır.
:::

::: solution exr:gcl-gears
İşaretler, geçen diş sayısı 12'nin ve 18'in katı olduğunda yeniden birbirine değer. Bu sayıların en küçüğü $\operatorname{EKOK}(12, 18) = 36$ diştir. Böylece küçük dişli $36 \div 12 = 3$ tur, büyük dişli de $36 \div 18 = 2$ tur yapar.
:::

::: solution exr:gcl-lights
$6 = 2 \times 3$, $8 = 2^3$ ve $10 = 2 \times 5$. En küçük ortak kat daha büyük üsleri alır: $2^3 \times 3 \times 5 = 120$. Buna göre 120 saniye sonra.
:::

::: solution exr:gcl-product
@prop:gcl-product gereğince, $36 \times b = 6 \times 180 = 1080$, yani $b = 1080 \div 36 = 30$. Kontrol: $36 = 2^2 \times 3^2$ ve $30 = 2 \times 3 \times 5$ olduğundan EBOB $2 \times 3 = 6$, EKOK da $2^2 \times 3^2 \times 5 = 180$ olur.
:::

::: solution exr:gcl-euclid
1. $1001 = 6 \times 165 + 11$ ve $165 = 15 \times 11 + 0$. Buna göre EBOB 11'dir.
2. $299 = 1 \times 247 + 52$, $247 = 4 \times 52 + 39$, $52 = 1 \times 39 + 13$, $39 = 3 \times 13 + 0$. Buna göre EBOB 13'tür.
:::

::: solution exr:gcl-hard-fraction
$391 = 1 \times 323 + 68$, $323 = 4 \times 68 + 51$, $68 = 1 \times 51 + 17$, $51 = 3 \times 17 + 0$. Buna göre $\operatorname{EBOB}(323, 391) = 17$. Sonra $323 \div 17 = 19$ ve $391 \div 17 = 23$ olduğundan kesir $\tfrac{19}{23}$ olur.
:::

::: solution exr:gcl-true-false
1. Doğru. Bir sayının böleni asla sayıdan büyük değildir.
2. Yanlış. $\operatorname{EKOK}(4, 6) = 12$, ama $4 \times 6 = 24$.
3. Doğru. 2 ikisini de böler, bu yüzden EBOB'ları en az 2'dir.
4. Yanlış. 5 ve 5 asal sayıları eşittir ve $\operatorname{EBOB}(5, 5) = 5$. Farklı iki asal sayı her zaman aralarında asaldır.
:::

::: solution exr:gcl-consecutive
@prop:gcl-subtract gereğince, $\operatorname{EBOB}(n + 1, n) = \operatorname{EBOB}(1, n) = 1$. Böylece $n$ ve $n + 1$ aralarında asaldır. Örneğin, $\operatorname{EBOB}(21, 20) = \operatorname{EBOB}(1, 20) = 1$. Aralarında asal sayıların EBOB'u 1 olduğundan, @prop:gcl-product gereğince $\operatorname{EKOK}(20, 21) = 20 \times 21 = 420$.
:::

::: solution exr:gcl-errors
1. EBOB daha küçük üsleri kullanır: $\operatorname{EBOB}(12, 18) = 2 \times 3 = 6$. 36 sayısı ise EKOK'tur.
2. 40 bir ortak kattır ama en küçüğü değildir: $\operatorname{EKOK}(4, 10) = 20$.
3. EBOB, 0 olmayan son kalandır: $\operatorname{EBOB}(30, 12) = 6$.
:::

::: hint exr:gcl-golden
Sığan en büyük kareyi kesin ve geriye kalan dikdörtgene bakın. Her yeni dikdörtgenin kenarlarını yazın.
:::

::: solution exr:gcl-golden
1. 13'e 8'lik dikdörtgenden kenarı 8 olan bir kare kesin. Geriye 5'e 8'lik dikdörtgen kalır. Sonra karelerin kenarları 5, 3, 2, 1 ve 1 olur. Liste: 8, 5, 3, 2, 1, 1.
2. Her kesim, $a, b$ kenar ikilisini $a - b, b$ ile değiştirir ve @prop:gcl-subtract gereğince EBOB değişmez. Yöntem, geriye kenarı $s$ olan bir kare kaldığında durur. O zaman karenin iki kenarının EBOB'u $\operatorname{EBOB}(s, s) = s$ olur. Böylece $s$, ilk iki kenarın EBOB'udur.
3. Kenarlar 13, 8, 5, 3, 2, 1 ve 1'dir. Bunlar, notlardaki kutuda verilen 1, 1, 2, 3, 5, 8, 13 listesinin sondan başa okunmuş hâlidir. Her kenar, kendinden sonraki iki kenarın toplamıdır.
:::

::: hint exr:gcl-three
Üç sayıdaki 2 asal çarpanına bakın. Üsleri 1, 2 ve 1'dir. Hangi üs EBOB'a, hangisi EKOK'a girer?
:::

::: solution exr:gcl-three
Hayır. 2, 4 ve 6 için $\operatorname{EBOB}(2, 4, 6) = 2$ ve $\operatorname{EKOK}(2, 4, 6) = 12$. Bunların çarpımı 24'tür ama $2 \times 4 \times 6 = 48$. Üslerle: EBOB her asal çarpanın üç üssünün en küçüğünü, EKOK ise en büyüğünü alır. Ortadaki üs dışarıda kalır. 2 için üsler 1, 2 ve 1'dir: EBOB 1'i, EKOK 2'yi alır. Bunların toplamı 3'tür ama çarpımda $1 + 2 + 1 = 4$ vardır. @prop:gcl-product kuralı iki sayı için işe yarar, çünkü iki üsten küçüğü ile büyüğünün toplamı, bu üslerin toplamıdır.
:::

::: hint exr:gcl-big-lcm
@prop:gcl-product kullanın: $\operatorname{EKOK}(a, b) = (a \times b) \div \operatorname{EBOB}(a, b)$. EBOB'u Öklid'in yöntemiyle bulun.
:::

::: solution exr:gcl-big-lcm
Öklid'in yöntemiyle, @ex:gcl-method-euclid içindeki gibi $\operatorname{EBOB}(391, 493) = 17$. @prop:gcl-product gereğince, $\operatorname{EKOK}(391, 493) = (391 \times 493) \div 17$. Sayıları küçük tutmak için önce bölün: $391 \div 17 = 23$, yani EKOK $23 \times 493 = 11\,339$. Kontrol: $11\,339 = 391 \times 29$ ve $493 = 17 \times 29$.
:::
