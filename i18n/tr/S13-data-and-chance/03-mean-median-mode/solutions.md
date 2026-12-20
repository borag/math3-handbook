---
title: Çözümler
source: content/S13-data-and-chance/03-mean-median-mode/solutions.md
source_hash: "b5f8853d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:mid-mean
1. Toplam $0 \times 4 + 1 \times 3 + 2 \times 2 + 3 \times 1 = 10$'dur ve 10 öğrenci var. Aritmetik ortalama $10 \div 10 = 1$ evcil hayvandır.
2. Aritmetik ortalama, 36 golü 20 maça eşit olarak paylaştırır. Bir pay, olası bir gol sayısı olmak zorunda değildir.
3. En küçük değer 0, en büyük değer 4'tür ve 1.8 olan aritmetik ortalama bu ikisinin arasında yer alır.
4. Aralıkların ortaları 1 kg ve 3 kg'dır. Tahmin $(1 \times 4 + 3 \times 6) \div 10 = 22 \div 10 = 2.2$ kg olur.
:::

::: answer chk:mid-median
1. Sıralı hâli: 3, 4, 6, 8, 10. Ortanca 6'dır.
2. Sıralı hâli: 3, 4, 6, 7, 8, 10. Ortanca $(6 + 7) \div 2 = 6.5$'tir.
3. 18 öğrenci var, bu yüzden ortadaki sıralar 9 ve 10'dur. 36 numara 1 ve 2. sıraları, 37 numara 3 ile 7. sıraları, 38 numara 8 ile 13. sıraları doldurur. Ortanca 38'dir.
4. Evet. 1 ile 2'nin ortancası 1.5'tir.
:::

::: answer chk:mid-mode
1. Sıklığı 3 olan kırmızı.
2. 4 ve 7 değerlerinin ikisinin de sıklığı 2'dir, bu yüzden iki tepe değer vardır: 4 ve 7.
3. Numaralar kategoridir. Onları sayabiliriz ama toplayamayız.
4. $k = -5$ ile @prop:mid-shift uyarınca yeni aritmetik ortalama 7 derece, yeni ortanca 6 derece olur.
:::

::: answer chk:mid-outliers
1. Toplam 50'dir, bu yüzden aritmetik ortalama 10'dur. Ortanca 5'tir. 30 değeri bir aykırı değerdir.
2. Veri 3, 4, 5, 5, 6 olur. Aritmetik ortalama $23 \div 5 = 4.6$'dır ve ortanca yine 5'tir.
3. @prop:mid-symmetric uyarınca aritmetik ortalama 7'dir.
4. Ortanca. Gelirler sağa çarpıktır: birkaç aile diğerlerinden çok daha fazla kazanır ve aritmetik ortalamayı yukarı çeker.
:::

::: solution exr:mid-three
Toplam 30'dur, bu yüzden aritmetik ortalama $30 \div 5 = 6$'dır. Sıralı hâli: 3, 3, 7, 8, 9, yani ortanca 7'dir. Tepe değer 3'tür.
:::

::: solution exr:mid-even
Sıralı hâli: 15, 16, 18, 21, 25, 30. Ortanca $(18 + 21) \div 2 = 19.5$'tir.
:::

::: solution exr:mid-table-mean
$12 + 5 + 2 + 1 = 20$ araba ve $12 + 10 + 6 + 4 = 32$ kişi var. Aritmetik ortalama, bir arabada $32 \div 20 = 1.6$ kişidir. Ortadaki 10 ve 11. sıraların ikisi de 1'dir, bu yüzden ortanca 1'dir. Tepe değer 1'dir.
:::

::: solution exr:mid-colours
Yalnızca tepe değer, çünkü renkler kategoridir. Tepe değer mavidir.
:::

::: solution exr:mid-not-value
Örneğin 1, 2, 3, 5 verisinin toplamı 11, aritmetik ortalaması $11 \div 4 = 2.75$'tir. Ortancası $(2 + 3) \div 2 = 2.5$'tir. İki cevap da aynı veriden çıkar.
:::

::: solution exr:mid-plus
$k = 6$ ile @prop:mid-shift uyarınca yeni aritmetik ortalama 138 cm, yeni ortanca 136 cm olur.
:::

::: solution exr:mid-outlier-spot
95 saniyelik süre bir aykırı değerdir: diğer süreler 58 ile 64 saniye arasındadır. Onunla birlikte süreler sıralı olarak 58, 59, 60, 61, 62, 63, 64, 95 olur ve ortanca $(61 + 62) \div 2 = 61.5$ saniyedir. Onsuz 7 süre vardır ve ortanca dördüncüsü olan 61 saniyedir.
:::

::: solution exr:mid-missing
Beş not toplam $5 \times 14 = 70$ eder. Bilinen dört notun toplamı 54'tür, bu yüzden beşinci not $70 - 54 = 16$'dır. Sıralı hâli: 10, 12, 15, 16, 17, yani ortanca 15'tir.
:::

::: solution exr:mid-make
Toplam $5 \times 6 = 30$, ortadaki değer 5 olmalı ve 4 diğer her değerden daha sık görülmelidir. 4, 4, 5, $a$, $b$ deneyin; $a$ ve $b$, 5'ten büyük ve birbirinden farklı olsun. O zaman $a + b = 30 - 13 = 17$ olur, örneğin $a = 8$ ve $b = 9$. 4, 4, 5, 8, 9 listesi uygundur.
:::

::: solution exr:mid-grouped
Aralıkların ortaları 110, 130, 150 ve 170 g'dır. Tahmin:
$$\frac{110 \times 6 + 130 \times 15 + 150 \times 14 + 170 \times 5}{40} = \frac{5{,}560}{40} = 139 \text{ g}.$$
Ortadaki sıralar 20 ve 21'dir. İlk grup aralığı 1 ile 6. sıraları, ikincisi 7 ile 21. sıraları doldurur. Bu yüzden ortanca, 120 g'dan 140 g'ın altına kadar olan aralıktadır.
:::

::: solution exr:mid-salaries
1. Toplam $9 \times 300 + 2700 = 5400$'dür, bu yüzden aritmetik ortalama 540 madenî paradır. 10 tutardan 9'u 300 olduğu için ortanca 300 madenî paradır.
2. Doğrudur ama adil değildir. On kişiden dokuzu, 540'tan çok daha az olan 300 madenî para kazanır. Patronun ücreti, aritmetik ortalamayı yukarı çeken bir aykırı değerdir.
3. Ortanca olan 300 madenî para ya da yine 300 madenî para olan tepe değer. Bunlar olağan bir işçinin ne kazandığını anlatır.
:::

::: solution exr:mid-add-one
Altı sayının toplamı $6 \times 10 = 60$'tır. 17 ile toplam 77 olur ve yeni aritmetik ortalama $77 \div 7 = 11$'dir.
:::

::: solution exr:mid-two-classes
A sınıfının notları toplam $20 \times 70 = 1400$, B sınıfınınkiler $30 \times 60 = 1800$ eder. 50 öğrencinin tamamının aritmetik ortalaması $3200 \div 50 = 64$'tür. Ben, iki sınıfı aynı büyüklükteymiş gibi ele alıyor. B sınıfı daha büyüktür, bu yüzden onun aritmetik ortalaması daha çok sayılır.
:::

::: solution exr:mid-which
1. Ortanca, çünkü ev fiyatları sağa çarpıktır.
2. Tepe değer, yani en sık görülen numara.
3. Aritmetik ortalama, çünkü aritmetik ortalamanın 12 katı yıllık toplamdır.
4. Ortanca, çünkü iki kısa süre aritmetik ortalamayı aşağı çeken aykırı değerlerdir.
:::

::: solution exr:mid-move-median
1. Herhangi bir miktar kadar. Ortanca dördüncü değer olan 9'dur ve @prop:mid-outlier uyarınca daha büyük bir en büyük değer onu oynatmaz.
2. Örneğin 9'u 10 yapın. Sıralı veri 3, 5, 8, 10, 12, 14, 20 olur ve ortanca 10'dur.
3. Toplam $7 \times 11 = 77$ olmalıdır ve şimdi 71'dir. 20'yi 26 yapın. Ortanca 9 kalır.
:::

::: solution exr:mid-skew-read
Sağa çarpık. Aritmetik ortalama ortancadan çok büyüktür, bu yüzden birkaç uzun bekleme aritmetik ortalamayı yukarı çeker. Bir bekleme 0'dan az olamaz ama bazı hastalar uzun süre bekler.
:::

::: solution exr:mid-times
Önce: toplam 300'dür, bu yüzden aritmetik ortalama 60, ortanca 50 ve tepe değer 50'dir. $\%20$'lik artış her fiyatı 1.2 ile çarpar, bu yüzden artıştan sonra aritmetik ortalama 72, ortanca 60 ve tepe değer 60 olur.
:::

::: hint exr:mid-sym-median
Önce $c$'nin altındaki değerlerin sayısının $c$'nin üstündeki değerlerin sayısına eşit olduğunu gösterin. Sonra ortadaki sıralara bakın.
:::

::: solution exr:mid-sym-median
$c$'nin altındaki her $c - d$ değerini, $c$'nin üstündeki $c + d$ değeriyle eşleştirin. Bunların sıklığı aynıdır, bu yüzden $c$'nin altında ve üstünde aynı sayıda değer vardır. Bu sayıya $b$ deyin. Sıralı hâlde 1 ile $b$ arasındaki sıralar $c$'nin altındaki değerleri, $n - b + 1$ ile $n$ arasındaki sıralar $c$'nin üstündeki değerleri tutar, aradaki sıralar ise $c$'yi tutar.

$n$ tek ve $n - 2 \times b \geq 1$ ise ya da $n$ çift ve $n - 2 \times b \geq 2$ ise ortadaki sıralar aradadır ve ortanca $c$'dir.

Son durum, $n$ çift olduğunda ve $c$'ye eşit hiç değer bulunmadığında ortaya çıkar. O zaman ortadaki iki sıra $b$ ve $b + 1$'dir. $b$ numaralı sıradaki değer $c$'nin altındaki en büyük değerdir. Bu değere $c - d$ deyin. Simetri gereği $c + d$ de bir değerdir. $c$ ile $c + d$ arasında (uçlar hariç) hiçbir değer yoktur: $e$, $d$'den küçük olmak üzere $c + e$ bir değer olsaydı, $c - e$ de $c$'nin altında ve $c - d$'den büyük bir değer olurdu. Bu yüzden $b + 1$ numaralı sıra $c + d$'yi tutar ve ortanca $\dfrac{(c - d) + (c + d)}{2} = c$ olur.
:::

::: hint exr:mid-close
Yeni değerlerden kaçı $x_3$'ten küçük olabilir?
:::

::: solution exr:mid-close
Sıralı yeni veri $y_1 \leq y_2 \leq \cdots \leq y_7$ olsun. Yeni ortanca $y_4$'tür.

$x_3$'ten küçük eski değerler en çok $x_1$ ve $x_2$'dir. Değiştirilen değer bir tane daha ekleyebilir. Bu yüzden yeni değerlerden en çok 3'ü $x_3$'ten küçüktür. $y_4$, $x_3$'ten küçük olsaydı $y_1, y_2, y_3, y_4$ böyle 4 değer olurdu. Bu yüzden $y_4 \geq x_3$.

Aynı şekilde $x_5$'ten büyük eski değerler en çok $x_6$ ve $x_7$'dir ve yeni değerlerden en çok 3'ü $x_5$'ten büyüktür. Bu yüzden $y_4 \leq x_5$.
:::

::: hint exr:mid-least
2 ile 6 arasındaki $t$ için $t$'yi 2 ile karşılaştırın: iki uzaklık büyür, biri küçülür.
:::

::: solution exr:mid-least
$t = 0$ için: $1 + 2 + 6 = 9$. $t = 1$ için: $0 + 1 + 5 = 6$. $t = 2$ için: $1 + 0 + 4 = 5$. $t = 3$ için: $2 + 1 + 3 = 6$. $t = 6$ için: $5 + 4 + 0 = 9$. Toplam en küçük değerini verinin ortancası olan $t = 2$ için alır. Aritmetik ortalama olan 3 ise 6 verir.

Şimdi 2'den büyük herhangi bir $t$ alın ve 2'den $t$'ye $s = t - 2$ adımıyla ilerleyin. $t \leq 6$ ise 1'e ve 2'ye olan uzaklıkların her biri $s$ kadar büyür, 6'ya olan uzaklık $s$ kadar küçülür, bu yüzden toplam $s$ kadar artar. $t$ 6'dan büyükse üç uzaklık da büyür ve toplam daha da artar. $t$, 2'den küçükse $s = 2 - t$ alın. 2'ye ve 6'ya olan uzaklıkların her biri $s$ kadar büyür, 1'e olan uzaklık en çok $s$ kadar küçülür. Bu yüzden toplam en az $s$ kadar artar. Her durumda toplam 5'ten büyüktür.
:::
