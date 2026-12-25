---
title: Çözümler
source: content/S10-integers-and-rational-numbers/07-prime-factorization/solutions.md
source_hash: "08635e7d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

::: answer chk:prm-primes-again
1. $p \times p \le 143$ koşulunu sağlayan asal sayılar 2, 3, 5, 7 ve 11'dir, çünkü $13 \times 13 = 169$. Ayrıca $143 = 11 \times 13$ olduğundan 143 asal değildir.
2. Evet. 2, 3, 5, 7 ve 11'i deneyin, çünkü $11 \times 11 = 121$ ve $13 \times 13 = 169$. Bunların hiçbiri 127'yi bölmez.
3. 7'den sonraki asal sayı 11'dir ve $11 \times 11 = 121$, 100'den büyüktür. Bu yüzden @prop:prm-test uyarınca 11 ve sonrasındaki hiçbir asal sayıya gerek yoktur.
4. 51, 55 ve 57. (51 $= 3 \times 17$, 55 $= 5 \times 11$, 57 $= 3 \times 19$.)
:::

::: answer chk:prm-factor-trees
1. Örneğin, $72 = 8 \times 9$, $8 = 2 \times 4$, $4 = 2 \times 2$, $9 = 3 \times 3$. Böylece $72 = 2^3 \times 3^2$.
2. $210 = 2 \times 3 \times 5 \times 7$ ve $243 = 3^5$.
3. $8 \times 25 = 200$.
4. Uçtaki 9 asal değildir. Onu ayırın: $9 = 3 \times 3$. Böylece $90 = 2 \times 3^2 \times 5$.
:::

::: answer chk:prm-only-one-way
1. Örneğin, $180 = 10 \times 18 = (2 \times 5) \times (2 \times 3 \times 3)$ ve $180 = 4 \times 45 = (2 \times 2) \times (3 \times 3 \times 5)$. İkisi de $2^2 \times 3^2 \times 5$ verir.
2. Hayır. İkinci sayının asal çarpanları arasında 7 vardır, birinci sayınınkiler arasında yoktur. @thm:prm-fundamental uyarınca birbirine eşit iki sayı aynı asal sayıları içerir.
3. 14 $= 2 \times 7$ bu sayıyı böler, çünkü 2 ve 7 bu sayının asal çarpanları arasındadır. 21 $= 3 \times 7$ bölmez, çünkü 3 bunların arasında değildir.
4. 16 bir dünya asalı değildir, çünkü $16 = 4 \times 4$. 28 de dünya asalı değildir, çünkü $28 = 4 \times 7$.
:::

::: answer chk:prm-using-the-factorization
1. 1, 2, 4, 7, 14 ve 28.
2. $(4 + 1) \times (3 + 1) = 20$.
3. Evet, 6 ve 2 üsleri çifttir. Bu sayı, $2^3 \times 5 = 40$ sayısının karesidir ve $40 \times 40 = 1600$.
4. 2 ve 5'in üsleri tek sayıdır. $2 \times 5 = 10$ ile çarpınca $2^2 \times 3^2 \times 5^2 = 900 = 30 \times 30$ elde edilir.
:::

::: solution exr:prm-test-list
57 $= 3 \times 19$, 87 $= 3 \times 29$ ve 119 $= 7 \times 17$ bileşik sayılardır. 59, 89 ve 131 asaldır: 7'ye kadar olan asal sayıların hiçbiri 59'u ya da 89'u bölmez, 11'e kadar olan asal sayıların hiçbiri de 131'i bölmez.
:::

::: solution exr:prm-which-primes
1. 2, 3, 5 ve 7, çünkü $7 \times 7 = 49$ ve $11 \times 11 = 121$.
2. 2, 3, 5, 7 ve 11, çünkü $11 \times 11 = 121$ ve $13 \times 13 = 169$.
3. 2, 3, 5, 7, 11, 13, 17 ve 19, çünkü $19 \times 19 = 361$ ve $23 \times 23 = 529$.
:::

::: solution exr:prm-trees
1. $48 = 6 \times 8 = (2 \times 3) \times (2 \times 2 \times 2) = 2^4 \times 3$.
2. $75 = 3 \times 25 = 3 \times 5^2$.
3. $98 = 2 \times 49 = 2 \times 7^2$.
:::

::: solution exr:prm-ladder
1. $252 \div 2 = 126$, $126 \div 2 = 63$, $63 \div 3 = 21$, $21 \div 3 = 7$. Böylece $252 = 2^2 \times 3^2 \times 7$.
2. $990 \div 2 = 495$, $495 \div 3 = 165$, $165 \div 3 = 55$, $55 \div 5 = 11$. Böylece $990 = 2 \times 3^2 \times 5 \times 11$.
:::

::: solution exr:prm-back
1. 60.
2. 54.
3. 315.
4. 400.
:::

::: solution exr:prm-powers
1. $2^2 \times 3^3 \times 5$.
2. $5^3 \times 7^2$.
:::

::: solution exr:prm-sieve
2, 3, 5, 7, 11 ve 13'ün katları. Sonraki asal sayı 17'dir ve $17 \times 17 = 289$, 200'den büyüktür. @prop:prm-test içindeki ispata göre, 200'e kadar olan bileşik bir sayının $p \times p \le 200$ koşulunu sağlayan bir $p$ asal böleni vardır; bu yüzden o sayının üstü zaten çizilmiştir.
:::

::: solution exr:prm-two-trees
$120 = 10 \times 12 = (2 \times 5) \times (2 \times 2 \times 3)$ ve $120 = 2 \times 60 = 2 \times (2 \times 30) = 2 \times 2 \times (2 \times 15) = 2 \times 2 \times 2 \times 3 \times 5$. İki çarpan ağacı da 2, 2, 2, 3 ve 5 ile biter, böylece $120 = 2^3 \times 3 \times 5$.
:::

::: solution exr:prm-divides
$8 = 2^3$, $25 = 5^2$, $12 = 2^2 \times 3$ ve $50 = 2 \times 5^2$ sayıları $n$'yi böler. $9 = 3^2$ bölmez, çünkü $n$'nin çarpanları arasında yalnızca bir tane 3 vardır. $16 = 2^4$ bölmez, çünkü $n$'nin çarpanları arasında yalnızca üç tane 2 vardır.
:::

::: solution exr:prm-count
1. $5 + 1 = 6$.
2. $3 \times 3 = 9$.
3. $2 \times 2 \times 2 \times 2 = 16$.
4. $100 = 2^2 \times 5^2$ olduğundan $3 \times 3 = 9$.
:::

::: solution exr:prm-squares
1. Tam karedir: $m = 2^2 \times 3 = 12$.
2. Tam kare değildir: üsler tek sayıdır.
3. $196 = 2^2 \times 7^2$ bir tam karedir: $m = 2 \times 7 = 14$.
4. $252 = 2^2 \times 3^2 \times 7$ tam kare değildir: 7'nin üssü 1'dir.
:::

::: solution exr:prm-make-square
1. $12 = 2^2 \times 3$: 3 ile çarpınca $36$ elde edilir.
2. $45 = 3^2 \times 5$: 5 ile çarpınca $225$ elde edilir.
3. $360 = 2^3 \times 3^2 \times 5$: $2 \times 5 = 10$ ile çarpınca $3600 = 60 \times 60$ elde edilir.
:::

::: solution exr:prm-chairs
$96 = 2^5 \times 3$ sayısının $6 \times 2 = 12$ böleni vardır. 1 sıra ve 96 sıra seçeneklerini dışarıda bırakın, çünkü her biri bir koşulu bozar. Böylece sıra sayısı için 10 olasılık kalır: 2, 3, 4, 6, 8, 12, 16, 24, 32 ve 48.
:::

::: solution exr:prm-world
1. $22 = 3 \times 7 + 1$ ve $55 = 3 \times 18 + 1$.
2. 1'den büyük ve 55'ten küçük dünya sayıları 4, 7, 10, 13, 16, 19, 22, 25, 28, 31, 34, 37, 40, 43, 46, 49 ve 52'dir. Bunlardan hiçbir ikisinin çarpımı 4, 10, 22 ya da 55 değildir. Örneğin, 55'in 1'den büyük bölenleri yalnızca 5, 11 ve 55'tir; 5 ve 11 ise bu dünyada yoktur.
3. $220 = 10 \times 22 = 4 \times 55$ ve 220 bu dünyada yer alır, çünkü $220 = 3 \times 73 + 1$.
:::

::: solution exr:prm-six
Yalnızca $6k + 1$ ve $6k + 5$. $6k$, $6k + 2$ ve $6k + 4$ sayıları çifttir, bu yüzden 2'ye eşit ya da bileşiktirler. $6k + 3 = 3 \times (2k + 1)$ sayısı 3'ün katıdır, bu yüzden 3'e eşit ya da bileşiktir.
:::

::: solution exr:prm-errors
1. $51 = 3 \times 17$, bu yüzden 51 bileşik bir sayıdır.
2. 9 asal değildir. Asal çarpanlarına ayrılmış hâli $2^2 \times 3^2$ biçimindedir.
3. Üsler 3 ve 1 olduğundan bölen sayısı $(3 + 1) \times (1 + 1) = 8$ olur.
4. Bir asal sayı 1'den büyük olmalıdır. 1 sayısının yalnızca bir böleni vardır, bu yüzden asal değildir.
:::

::: solution exr:prm-odd-divisors
$360 = 2^3 \times 3^2 \times 5$. Tek sayı olan bir bölende 2 çarpanı yoktur, bu yüzden $3^2 \times 5 = 45$ sayısını böler. Tek sayı olan bölenler 1, 3, 5, 9, 15 ve 45'tir.
:::

::: hint exr:prm-endless
1\. maddede 2, 3, 5 ve 7 asal sayılarının her biri çarpımı böler; bu yüzden çarpımın 1 fazlasını böldüğünde kalan 1 olur. 2. maddede @prop:prm-prime-divisor kullanın.
:::

::: solution exr:prm-endless
1. $2 \times 3 \times 5 \times 7 + 1 = 211$. 2, 3, 5 ve 7'nin her biri 210'u böler, bu yüzden her biri 211'i böldüğünde kalan 1 olur.
2. Listedeki bütün asal sayıları çarpın ve 1 ekleyin. Sonuca $N$ deyin. 1. maddede olduğu gibi, listedeki hiçbir asal sayı $N$'yi bölmez. Ama $N$, 1'den büyüktür; bu yüzden @prop:prm-prime-divisor uyarınca bir asal böleni vardır. Bu asal sayı listede yoktur.
3. Hayır. Bu gerekçe $N$'nin asal olduğunu söylemez. $N$'nin, listede olmayan bir asal böleni olduğunu söyler. Burada 59 ve 509 asal sayıları 2, 3, 5, 7, 11, 13 listesinde yoktur.
:::

::: hint exr:prm-twelve
12'yi, 1'den büyük sayıların çarpımı olarak bütün yollarla yazın: 12, $6 \times 2$, $4 \times 3$ ve $3 \times 2 \times 2$. Her yol, sayının asal çarpanlarına ayrılmış hâli için $p^2 \times q \times r$ gibi bir biçim verir.
:::

::: solution exr:prm-twelve
@prop:prm-count uyarınca üslerin birer fazlasının çarpımı 12 olmalıdır. Yollar 12, $6 \times 2$, $4 \times 3$ ve $3 \times 2 \times 2$'dir. Bu yüzden sayı $p^{11}$, $p^5 \times q$, $p^3 \times q^2$ ya da $p^2 \times q \times r$ biçimlerinden birindedir. Her biçimdeki en küçük sayı için en büyük üsler en küçük asal sayılara verilir: $2^{11} = 2048$, $2^5 \times 3 = 96$, $2^3 \times 3^2 = 72$ ve $2^2 \times 3 \times 5 = 60$. Bunların en küçüğü 60'tır. 12 böleni olan her sayı bu biçimlerden birinde olduğundan, 60'tan küçük hiçbir sayının 12 böleni yoktur.
:::

::: hint exr:prm-odd-count
$(a + 1) \times (b + 1) \times \dots$ ne zaman tek sayıdır? İkililer için: bir bölen ne zaman kendi eşi olur?
:::

::: solution exr:prm-odd-count
Tam kareler ve yalnızca tam kareler. Birinci gerekçe: bölen sayısı, her $a$ üssü için bir tane olmak üzere $a + 1$ sayılarının çarpımıdır. Çarpım, her $a + 1$ çarpanı tek sayı olduğunda ve yalnızca bu durumda tek sayıdır; yani her üs çift sayı olduğunda. @prop:prm-square uyarınca bu, sayının tam kare olduğu anlamına gelir. İkinci gerekçe: $n$'nin bölenleri $d$ ve $n \div d$ ikilileri oluşturur. $d \times d = n$ olduğu durum dışında her ikilide iki farklı bölen vardır. Bu yüzden bölen sayısı, $n$ tam kare olduğunda ve yalnızca bu durumda tek sayıdır. 1'in bir böleni vardır ve 1 de tam karedir.
:::
