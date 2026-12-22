---
title: Asal sayılar yeniden
source: content/S10-integers-and-rational-numbers/07-prime-factorization/01-primes-again.md
source_hash: "79faff45"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

51, 91 ve 97 sayılarından hangileri asaldır? Üçü de tek sayıdır ve hiçbiri $10 \times 10$'a kadar olan çarpım tablolarında yer almaz. Ama $51 = 3 \times 17$ ve $91 = 7 \times 13$'tür. Yalnızca 97 asaldır. Bundan emin olmak için şansa bağlı olmayan bir yönteme ihtiyacımız var.

Önceki kitaplardan hatırlayın: asal sayı, 1'den büyük olan ve 1 ile kendisinden başka böleni olmayan bir doğal sayıdır. Bileşik sayı ise 1'den büyük ve asal olmayan bir doğal sayıdır. Böylece bileşik bir $n$ sayısı, $a$ ve $b$'nin ikisi de 1'den büyük olmak üzere $n = a \times b$ biçiminde yazılabilir. 1 sayısı ne asaldır ne de bileşiktir. @sec:only-one-way bu seçim için iyi bir gerekçe verir.

## Eratosthenes kalburu

100'e kadar olan bütün asal sayıları bulmak için 2'den 100'e kadar olan sayıları yazın. 2'yi daire içine alın ve 2'nin kendisinden büyük bütün katlarının üstünü çizin. Üstü çizilmemiş bir sonraki sayıyı, yani 3'ü, daire içine alın ve 3'ün kendisinden büyük bütün katlarının üstünü çizin. 5 ve 7 ile de bu şekilde devam edin. Geriye kalan bütün sayılar asaldır. @fig:prm-sieve sonucu gösteriyor: 100'e kadar 25 asal sayı vardır.

::: figure fig:prm-sieve {fig=s10-prm-sieve width=0.6}
100'e kadar olan asal sayılar daire içindedir. 2'den 100'e kadar olan diğer bütün sayılar 2, 3, 5 veya 7'nin katıdır.
:::

Neden 7'den sonra durabiliriz? Sonraki asal sayı 11'dir ve $11 \times 11 = 121$, 100'den büyüktür. Aşağıdaki iki önerme bunun nedenini açıklar.

::: proposition prop:prm-prime-divisor (Bir asal bölen)
1'den büyük her doğal sayının bir asal böleni vardır. 1'den büyük en küçük böleni bir asal sayıdır.
:::

::: proof
$n$, 1'den büyük olsun ve $d$, $n$'nin 1'den büyük en küçük böleni olsun. $d$'nin asal olmadığını varsayalım. O zaman $1 < u < d$ olmak üzere $d = u \times v$ yazılabilir. Ama $u$, $d$'yi böler ve $d$ de $n$'yi böler, dolayısıyla $u$, $n$'yi böler. Böylece $u$, $n$'nin 1'den büyük ve $d$'den küçük bir böleni olur. Bu mümkün değildir, demek ki $d$ asaldır.
:::

::: proposition prop:prm-test (Asallık testi)
$n$, 1'den büyük bir doğal sayı olsun. $p \times p \le n$ olan hiçbir $p$ asal sayısı $n$'yi bölmüyor olsun. Bu durumda $n$ asaldır.
:::

::: proof
$n$'nin bileşik olduğunu varsayalım. O zaman $a$ ve $b$ 1'den büyük olmak üzere $n = a \times b$ yazılabilir. $a$, iki çarpandan küçük olanı olsun. Böylece $a \le b$ olur. O zaman $a \times a \le a \times b = n$ olur. @prop:prm-prime-divisor gereği, $a$'nın bir $p$ asal böleni vardır ve $p \le a$ olur. Böylece $p \times p \le a \times a \le n$ olur ve $p$, $a$'yı böldüğü için $n$'yi de böler. Demek ki bu koşulu sağlayan hiçbir asal sayı $n$'yi bölmüyorsa $n$ bileşik olamaz, yani asaldır.
:::

@fig:prm-pairs bu düşünceyi 36 için gösteriyor. 36'nın bölenleri, çarpımları 36 olan ikililer oluşturur. Her ikilideki bölenlerden biri en fazla 6'dır, çünkü $6 \times 6 = 36$. Bu yüzden bir sayının bölenini bulmak için yalnızca $p \times p$ çarpımının sayıdan büyük olmaya başladığı yere kadar bakmanız yeterlidir.

::: figure fig:prm-pairs {fig=s10-prm-pairs width=0.8}
36'nın bölenleri ikililer hâlinde: $1 \times 36$, $2 \times 18$, $3 \times 12$, $4 \times 9$ ve $6 \times 6$. Her ikilide küçük olan bölen en fazla 6'dır.
:::

::: example ex:prm-test (Testi kullanmak)
1. 97: $p \times p \le 97$ koşulunu sağlayan asal sayılar 2, 3, 5 ve 7'dir. Hiçbiri 97'yi bölmez. Demek ki 97 asaldır.
2. 91: 2, 3, 5 ve 7'yi deneyin. $91 = 7 \times 13$ olduğu için 7, 91'i böler. Demek ki 91 bileşiktir.
3. 113: $11 \times 11 = 121$ olduğundan $p \times p \le 113$ koşulunu sağlayan asal sayılar 2, 3, 5 ve 7'dir. Hiçbiri 113'ü bölmez. Demek ki 113 asaldır.
4. 2 asaldır. Çift olan tek asal sayıdır, çünkü 2'den büyük her çift sayının bölenlerinden biri 2'dir.
:::

::: example ex:prm-test-non (Örnek olmayan bir durum)
Leo, 1'in asal olduğunu söylüyor, çünkü 1'in bölenleri yalnızca 1 ve kendisidir. Ama bir asal sayı 1'den büyük olmalı ve iki farklı böleni olmalıdır. 1 sayısının yalnızca bir böleni vardır. Demek ki 1 asal değildir.
:::

## Bir yöntem: sayı asal mı?

::: example ex:prm-method-test (221 asal mı?)
221'in asal olup olmadığına karar verin.

Adım 1. $p \times p \le 221$ koşulunu sağlayan $p$ asal sayılarını bulun. $13 \times 13 = 169$ ve $17 \times 17 = 289$ olduğundan bunlar 2, 3, 5, 7, 11 ve 13'tür.

Adım 2. Her asal sayıyı deneyin. 221 tek sayıdır, bu yüzden 2 onu bölmez. Rakamlarının toplamı 5'tir, bu yüzden 3 onu bölmez. 0 veya 5 ile bitmez, bu yüzden 5 onu bölmez. 7'ye ve 11'e bölündüğünde kalan sıfır olmaz.

Adım 3. 13'ü deneyin: $221 \div 13 = 17$, kalan yoktur.

Adım 4. Demek ki $221 = 13 \times 17$ ve 221 bileşiktir.
:::

::: pitfall pit:prm-odd (Tek sayı olmak asal olmak demek değildir)
Birçok tek sayı bileşiktir: 9, 15, 21, 25, 27, 33, 35, 39, 45, 49, 51 ve başkaları. Bir sayıya tek olduğu ya da çarpım tablolarında yer almadığı için asal demeyin. @prop:prm-test içindeki testi kullanın.
:::

::: check chk:prm-primes-again
1. 143'ü test etmek için hangi asal sayıları denemelisiniz? 143 asal mıdır?
2. 127 asal mıdır? Bir gerekçe gösterin.
3. 100'e kadar olan sayıları test ederken neden 7'de durabileceğinizi açıklayın.
4. 50 ile 60 arasında, hem tek sayı hem de bileşik olan üç sayı verin.
:::
