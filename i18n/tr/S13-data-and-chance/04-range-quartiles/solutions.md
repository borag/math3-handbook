---
title: Çözümler
source: content/S13-data-and-chance/04-range-quartiles/solutions.md
source_hash: "6d9b14c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:spr-range
1. En büyük değer 19, en küçük değer 3'tür, bu yüzden açıklık $19 - 3 = 16$'dır.
2. En büyük değer en küçük değere eşittir, bu yüzden bütün değerler eşittir.
3. Her kütle 1 kg artar, bu yüzden @prop:spr-range-shift gereğince açıklık yine 4 kg'dır.
4. Örneğin 1, 4, 7 ve 2, 3, 3, 5, 6, 8.
:::

::: answer chk:spr-quartiles
1. 8 değer var, bu yüzden ortanca $(10 + 12) \div 2 = 11$'dir. Alt yarı 4, 7, 8, 10'dur, bu yüzden $Q_1 = (7 + 8) \div 2 = 7.5$. Üst yarı 12, 15, 16, 19'dur, bu yüzden $Q_3 = (15 + 16) \div 2 = 15.5$.
2. 9 değer var, bu yüzden ortanca beşinci değer olan 6'dır. Alt yarı 2, 3, 3, 5'tir, bu yüzden $Q_1 = 3$. Üst yarı 8, 9, 11, 14'tür, bu yüzden $Q_3 = (9 + 11) \div 2 = 10$.
3. Evet. 1, 1, 1, 1, 5 verisinin ortancası 1'dir ve alt yarı olan 1, 1'in ortancası da 1'dir.
4. Verinin yaklaşık yarısı.
:::

::: answer chk:spr-iqr
1. Önceki kontrolün ilk sorusundan $Q_1 = 7.5$ ve $Q_3 = 15.5$'tir, bu yüzden çeyrekler açıklığı $15.5 - 7.5 = 8$'dir.
2. $Q_3 = 35 + 18 = 53$.
3. Açıklık 8'den 48'e çıkar. Çeyrekler 3 ve 9 olarak kalır, bu yüzden çeyrekler açıklığı 6 olarak kalır.
4. @prop:spr-order gereğince $Q_1$ en küçük değerden küçük değildir ve $Q_3$ en büyük değerden büyük değildir.
:::

::: answer chk:spr-mad
1. Aritmetik ortalama 7'dir. Uzaklıklar 4, 2, 0, 2, 4'tür ve toplamları 12'dir. Ortalama mutlak sapma $12 \div 5 = 2.4$'tür.
2. Aritmetik ortalama 10'dur ve bütün uzaklıklar 0'dır, bu yüzden ortalama mutlak sapma 0'dır.
3. 1.5 olan grup. Ortalama olarak değerleri aritmetik ortalamadan 1.5 uzaktadır.
4. İşaretli farklar her zaman toplamda 0 eder, bu yüzden ortalamaları da her zaman 0'dır. Bu bize yayılım hakkında hiçbir şey söylemez.
:::

::: solution exr:spr-range-find
En büyük değer 52, en küçük değer 18'dir. Açıklık $52 - 18 = 34$'tür.
:::

::: solution exr:spr-quart-odd
7 değer var, bu yüzden ortanca dördüncü değer olan 6'dır. Alt yarı 1, 3, 4'tür, bu yüzden $Q_1 = 3$. Üst yarı 7, 9, 12'dir, bu yüzden $Q_3 = 9$. Çeyrekler açıklığı $9 - 3 = 6$'dır.
:::

::: solution exr:spr-quart-even
8 değer var, bu yüzden ortanca $(12 + 14) \div 2 = 13$'tür. Alt yarı 5, 8, 9, 12'dir, bu yüzden $Q_1 = (8 + 9) \div 2 = 8.5$. Üst yarı 14, 15, 18, 21'dir, bu yüzden $Q_3 = (15 + 18) \div 2 = 16.5$. Çeyrekler açıklığı $16.5 - 8.5 = 8$'dir.
:::

::: solution exr:spr-unsorted
Sıralı hâli: 3, 4, 6, 8, 9, 11, 12, 15, 17, 20. Açıklık $20 - 3 = 17$'dir. Ortanca $(9 + 11) \div 2 = 10$'dur. Alt yarı 3, 4, 6, 8, 9'dur, bu yüzden $Q_1 = 6$. Üst yarı 11, 12, 15, 17, 20'dir, bu yüzden $Q_3 = 15$.
:::

::: solution exr:spr-mad-small
Toplam 35'tir, bu yüzden aritmetik ortalama 7'dir. 7'ye olan uzaklıklar 4, 2, 1, 2, 5'tir ve toplamları 14'tür. Ortalama mutlak sapma $14 \div 5 = 2.8$'dir.
:::

::: solution exr:spr-bonus
1. Her nota 5 eklemek her değeri 5 kaydırır, bu yüzden @prop:spr-range-shift gereğince açıklık 35 olarak kalır. Çeyrekler de 5 kayar, bu yüzden çeyrekler açıklığı 14 olarak kalır.
2. Her notu iki katına çıkarmak, herhangi iki not arasındaki uzaklığı iki katına çıkarır. Yeni açıklık $2 \times 35 = 70$, yeni çeyrekler açıklığı $2 \times 14 = 28$'dir.
:::

::: solution exr:spr-which-more
İki toplam da 72'dir, bu yüzden iki aritmetik ortalama da $72 \div 6 = 12$'dir. A grubunun açıklığı $14 - 10 = 4$, B grubunun açıklığı $18 - 6 = 12$'dir. Aritmetik ortalamalar eşit olsa da B grubu daha çok yayılmıştır.
:::

::: solution exr:spr-make
Örneğin 2, 5, 7, 9, 12. Ortanca üçüncü değer olan 7'dir ve açıklık $12 - 2 = 10$'dur.
:::

::: solution exr:spr-same-range
Örneğin 0, 10, 10, 10, 12, 12, 12, 20. Açıklık 20'dir, $Q_1 = 10$ ve $Q_3 = 12$'dir, bu yüzden çeyrekler açıklığı 2'dir.

Örneğin 0, 0, 0, 0, 20, 20, 20, 20. Açıklık 20'dir, $Q_1 = 0$ ve $Q_3 = 20$'dir, bu yüzden çeyrekler açıklığı 20'dir.
:::

::: solution exr:spr-table
20 öğrenci var. 35 numara 1. ile 3. sıraları, 36 numara 4. ile 7. sıraları, 37 numara 8. ile 13. sıraları, 38 numara 14. ile 18. sıraları, 39 numara 19. ve 20. sıraları doldurur.

Açıklık $39 - 35 = 4$'tür. Ortanca 10. ve 11. sıraları kullanır, ikisi de 37 numaradır, bu yüzden ortanca 37'dir.

Alt yarı 1. ile 10. sıralardır. Bunun ortancası 5. ve 6. sıraları kullanır, ikisi de 36 numaradır, bu yüzden $Q_1 = 36$. Üst yarı 11. ile 20. sıralardır. Bunun ortancası 15. ve 16. sıraları kullanır, ikisi de 38 numaradır, bu yüzden $Q_3 = 38$. Çeyrekler açıklığı $38 - 36 = 2$'dir.
:::

::: solution exr:spr-outlier-effect
1. Toplam 148'dir, bu yüzden aritmetik ortalama $148 \div 8 = 18.5$'tir. Açıklık $25 - 12 = 13$'tür. Alt yarı 12, 15, 16, 18'dir ve $Q_1 = 15.5$; üst yarı 19, 21, 22, 25'tir ve $Q_3 = 21.5$. Çeyrekler açıklığı 6'dır.
2. Toplam şimdi 184'tür, bu yüzden aritmetik ortalama 23'tür. Açıklık $61 - 12 = 49$'dur. Çeyrekler 15.5 ve 21.5 olarak kalır, bu yüzden çeyrekler açıklığı hâlâ 6'dır.
3. Aritmetik ortalama ve açıklık değişti. En büyük değer 36 arttı, bu yüzden @prop:spr-iqr-resists ile söylendiği gibi açıklık da 36 arttı. 8 değer var, bu da en az 6'dır, bu yüzden çeyrekler açıklığı değişmedi. Bölüm 3'teki gibi aritmetik ortalama aykırı değere doğru kayar: burada $36 \div 8 = 4.5$ kadar.
:::

::: solution exr:spr-players
Kim: toplam 50'dir, bu yüzden aritmetik ortalama 10'dur. Uzaklıklar 2, 0, 2, 0, 0'dır, bu yüzden ortalama mutlak sapma $4 \div 5 = 0.8$'dir.

Eren: toplam 50'dir, bu yüzden aritmetik ortalama 10'dur. Uzaklıklar 8, 8, 4, 4, 0'dır, bu yüzden ortalama mutlak sapma $24 \div 5 = 4.8$'dir.

Aritmetik ortalamalar eşittir ama Kim'in puanları kendi aritmetik ortalamasına çok daha yakın kalır. Kim daha güvenilir oyuncudur.
:::

::: solution exr:spr-five
1. Açıklık $48 - 12 = 36$, çeyrekler açıklığı $31 - 20 = 11$'dir.
2. Verinin yaklaşık yarısı 20 ile 31 arasındadır ve yaklaşık dörtte biri 31'in üstündedir.
3. Evet. Üst dörtte bir 31'den 48'e uzanır, genişliği 17'dir. Alt dörtte bir 12'den 20'ye uzanır, genişliği 8'dir.
:::

::: solution exr:spr-fourth
Dördüncü paket 8 kg'dan ağırsa açıklık onun kütlesi eksi 3'tür, bu yüzden kütlesi $3 + 9 = 12$ kg'dır. Kütlesi 3 kg ile 8 kg arasındaysa açıklık $8 - 3 = 5$ kg olur, 9 kg değil. 3 kg'dan hafifse açıklık 8 eksi kütlesidir, bu yüzden $8 - 9 = -1$ kg gelirdi. Bir kütle negatif olamaz. Demek ki dördüncü paket 12 kg'dır.
:::

::: solution exr:spr-mad-shift
2, 4, 6, 8, 10 için aritmetik ortalama 6'dır ve uzaklıklar 4, 2, 0, 2, 4'tür. Ortalama mutlak sapma $12 \div 5 = 2.4$'tür.

6, 8, 10, 12, 14 için aritmetik ortalama 10'dur ve uzaklıklar 4, 2, 0, 2, 4'tür. Ortalama mutlak sapma yine 2.4'tür.

Her değere $k$ eklemek aritmetik ortalamaya da $k$ ekler, Bölüm 3'te olduğu gibi. Her $(x + k) - (m + k)$ farkı $x - m$'ye eşittir, bu yüzden her uzaklık aynı kalır ve ortalamaları da aynı kalır.
:::

::: solution exr:spr-choose
1. Çeyrekler açıklığı. Ev fiyatları sık sık çarpıktır, birkaç yüksek fiyat diğerlerinin çok üstünde kalır ve çeyrekler açıklığı bunlardan etkilenmez. Ortanca ile de iyi gider.
2. Ortalama mutlak sapma. Aritmetik ortalamadan olan uzaklıkları ölçer ve aykırı değer yokken her notu adil biçimde kullanır.
3. Açıklık. En yüksek ve en düşük sıcaklık arasındaki fark bulması kolay ve anlaşılması kolaydır.
:::

::: solution exr:spr-quarter
7 değer var, bu yüzden ortanca 4'tür ve alt yarı 1, 2, 3'tür. Yani $Q_1 = 2$. 2'nin altında yalnızca bir değer, 1, vardır ve bu verinin yedide biridir, dörtte biri değil. 7 değerin dörtte biri 1.75 değerdir ve bu bir doğal sayı değildir. Çeyrekler veriyi yaklaşık aynı sayıda değer içeren dört parçaya böler ama her zaman tam olarak dörtte bir değildir.
:::

::: hint exr:spr-quartile-shift
$k$ eklemek değerlerin sırasını değiştirmez. Alt yarıyı hangi değerler oluşturur?
:::

::: solution exr:spr-quartile-shift
Her değere $k$ eklemek değerleri aynı sırada tutar, bu yüzden alt yarı öncekiyle aynı sıralardan oluşur, üst yarı da öyle. Alt yarının her değeri $k$ kadar artmıştır. Bu değerlerin ortancası ortadaki değerdir ya da ortadaki iki değerin aritmetik ortalamasıdır. İki durumda da o da $k$ kadar artar, Bölüm 3'te olduğu gibi. Yani yeni alt çeyrek $Q_1 + k$'dır ve aynı biçimde yeni üst çeyrek $Q_3 + k$'dır. Yeni çeyrekler açıklığı $(Q_3 + k) - (Q_1 + k) = Q_3 - Q_1$'dir, öncekiyle aynı.
:::

::: hint exr:spr-small-n
5 değerle üst yarıda kaç değer vardır? Onun ortancası hangi sıraları kullanır?
:::

::: solution exr:spr-small-n
1, 2, 3, 4, 5'i alın. Üst yarı 4, 5'tir, bu yüzden $Q_3 = 4.5$. En büyük değer 15 olursa üst yarı 4, 15 olur ve $Q_3 = 9.5$. Üst çeyrek değişti.

5 değerle üst yarıda yalnızca 2 değer vardır ve onun ortancası son sırayı kullanır. 6 ya da daha çok değerle üst yarıda en az 3 değer vardır. Onun ortancası yalnızca ortadaki sırayı ya da sıraları kullanır ve bunlar hiçbir zaman son sıra değildir. Yani en büyük değer hiç kullanılmaz ve $Q_3$ değişmez.
:::

::: hint exr:spr-two-values
Önce aritmetik ortalama $m$'yi bulun. Sonra $a$'dan $m$'ye ve $b$'den $m$'ye olan uzaklığı bulun.
:::

::: solution exr:spr-two-values
Toplamı $p \times a + q \times b$ olan $p + q$ değer vardır, bu yüzden aritmetik ortalama şudur:
$$
m = \frac{p \times a + q \times b}{p + q}.
$$
Aritmetik ortalama $a$ ile $b$ arasındadır. $a$'dan $m$'ye uzaklık $m - a = \dfrac{q \times (b - a)}{p + q}$, $m$'den $b$'ye uzaklık $b - m = \dfrac{p \times (b - a)}{p + q}$ olur. Bütün uzaklıkların toplamı $p \times (m - a) + q \times (b - m) = \dfrac{2 \times p \times q \times (b - a)}{p + q}$ olur. Bunu değer sayısı olan $p + q$'ye bölünce formül bulunur.

$p + q = 10$ ve $b - a = 1$ için ortalama mutlak sapma $\dfrac{2 \times p \times q}{100}$'dür. $p = 1, 2, 3, 4, 5$ için $p \times q$ çarpımları 9, 16, 21, 24, 25'tir ve daha büyük $p$ aynı çarpımları yeniden verir. Yani $p = 5$ onu en büyük yapar, değeri 0.5'tir. Değerlerin yarısının her uçta olması en çok yayılmış durumdur.
:::
