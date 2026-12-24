---
title: Alıştırmalar
source: content/S13-data-and-chance/04-range-quartiles/exercises.md
source_hash: "e4dd9387"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:spr-range-find {level=1}
34, 18, 52, 27, 45 sayılarının açıklığını bulun.
:::

::: exercise exr:spr-quart-odd {level=1}
1, 3, 4, 6, 7, 9, 12 sayılarının ortancasını, çeyreklerini ve çeyrekler açıklığını bulun.
:::

::: exercise exr:spr-quart-even {level=1}
5, 8, 9, 12, 14, 15, 18, 21 sayılarının ortancasını, çeyreklerini ve çeyrekler açıklığını bulun.
:::

::: exercise exr:spr-unsorted {level=1}
17, 4, 9, 12, 6, 20, 15, 11, 8, 3 sayılarının açıklığını, ortancasını ve çeyreklerini bulun.
:::

::: exercise exr:spr-mad-small {level=1}
3, 5, 6, 9, 12 sayılarının ortalama mutlak sapmasını bulun.
:::

::: exercise exr:spr-bonus {level=1}
Bir sınavın notlarının açıklığı 35, çeyrekler açıklığı 14'tür.

1. Her öğrenci 5 puan ek alıyor. Yeni açıklığı ve çeyrekler açıklığını bulun.
2. Bunun yerine öğretmen her notu iki katına çıkarıyor. Yeni açıklığı ve çeyrekler açıklığını bulun.
:::

::: exercise exr:spr-which-more {level=1}
A grubunun değerleri 10, 11, 12, 12, 13, 14, B grubunun değerleri 6, 9, 12, 12, 15, 18'dir. Her grubun aritmetik ortalamasını ve açıklığını bulun. Hangi grup daha çok yayılmıştır?
:::

::: exercise exr:spr-make {level=2}
Açıklığı 10 ve ortancası 7 olan 5 doğal sayılık bir liste yazın.
:::

::: exercise exr:spr-same-range {level=2}
İkisinin de açıklığı 20 olan, 8 değerlik iki liste yazın. Birinci listenin çeyrekler açıklığı 2, ikincisinin çeyrekler açıklığı 15'ten büyük olsun.
:::

::: exercise exr:spr-table {level=2}
20 öğrencinin ayakkabı numaraları şöyledir: 35 numara: 3 öğrenci, 36 numara: 4, 37 numara: 6, 38 numara: 5, 39 numara: 2. Açıklığı, ortancayı, çeyrekleri ve çeyrekler açıklığını bulun.
:::

::: exercise exr:spr-outlier-effect {level=2}
Veriler 12, 15, 16, 18, 19, 21, 22, 25'tir.

1. Aritmetik ortalamayı, açıklığı ve çeyrekler açıklığını bulun.
2. 25 değeri, 61 yerine yapılmış bir yazım hatasıdır. Yanlış veriler için üç sayıyı bulun.
3. Üçünden hangisi değişti? Bu bölümdeki önermelerle açıklayın.
:::

::: exercise exr:spr-players {level=2}
Kim beş oyunda 8, 10, 12, 10, 10 puan, Eren ise 2, 18, 6, 14, 10 puan aldı. Her oyuncunun aritmetik ortalamasını ve ortalama mutlak sapmasını bulun. Hangi oyuncu daha güvenilirdir?
:::

::: exercise exr:spr-five {level=2}
Bir veri için en küçük değer 12, $Q_1 = 20$, ortanca 25, $Q_3 = 31$ ve en büyük değer 48'dir.

1. Açıklığı ve çeyrekler açıklığını bulun.
2. Verilerin yaklaşık kaçta kaçı 20 ile 31 arasındadır? Yaklaşık kaçta kaçı 31'in üstündedir?
3. Verilerin üst çeyreği, alt çeyreğinden daha çok yayılmış mıdır?
:::

::: exercise exr:spr-fourth {level=2}
Üç paketin kütlesi 3 kg, 7 kg ve 8 kg'dır. Dördüncü bir paketle birlikte dört kütlenin açıklığı 9 kg olur. Dördüncü paketin kütlesini bulun. Neden yalnızca bir cevap vardır?
:::

::: exercise exr:spr-mad-shift {level=2}
2, 4, 6, 8, 10 sayılarının, sonra da 6, 8, 10, 12, 14 sayılarının ortalama mutlak sapmasını bulun. Her değere aynı sayıyı eklemenin ortalama mutlak sapmayı neden hiç değiştirmediğini açıklayın.
:::

::: exercise exr:spr-choose {level=2}
Her durumda hangi yayılım ölçüsünü verirdiniz? Nedenini söyleyin.

1. Bir şehirdeki evlerin fiyatları, ortancalarıyla birlikte veriliyor.
2. Aykırı değeri olmayan bir sınavın notları, aritmetik ortalamalarıyla birlikte veriliyor.
3. Sıcaklığın bir gün içinde ne kadar değiştiğine dair hızlı bir fikir.
:::

::: exercise exr:spr-quarter {level=2}
Kim şöyle diyor: “Verilerin tam dörtte biri alt çeyreğin altındadır.” Bu iddiayı 1, 2, 3, 4, 5, 6, 7 üzerinde deneyin. Kitap neden “yaklaşık dörtte bir” diyor?
:::

::: exercise exr:spr-quartile-shift {level=3}
Her veri değerine aynı $k$ sayısını eklemenin iki çeyreğe de $k$ eklediğini ispatlayın. Sonra çeyrekler açıklığının değişmediğini ispatlayın.
:::

::: exercise exr:spr-small-n {level=3}
@prop:spr-iqr-resists önermesi $n \geq 6$ ister. 5 değerli, en büyük değeri büyütmenin üst çeyreği değiştirdiği bir veri bulun. Sonra 6 değerin neden yeterli olduğunu açıklayın.
:::

::: exercise exr:spr-two-values {level=3}
Bir verinin $p$ değeri $a$'ya, $q$ değeri $b$'ye eşittir ve $a < b$'dir. Ortalama mutlak sapmanın $\dfrac{2 \times p \times q \times (b - a)}{(p + q) \times (p + q)}$ olduğunu gösterin. $p + q = 10$ ve $b - a = 1$ için hangi $p$ bunu en büyük yapar?
:::

## Konuşalım

- İki sınıfın not ortalaması aynı. Eşit başarılı olduklarını söylemeden önce başka neyi bilmek istersiniz?
- Tek ve çift sayıda değerin çeyreklerinin nasıl bulunacağını, her biri için bir örnekle bir arkadaşınıza öğretin.
- Ortanca neden çeyrekler açıklığının, aritmetik ortalama da ortalama mutlak sapmanın iyi bir eşidir?
- Küçük proje: 12 sınıf arkadaşınızın, alfabeyi yazmak gibi basit bir işi yapma süresini ölçün. Açıklığı, çeyrekleri ve çeyrekler açıklığını bulun ve bunların size ne söylediğini yazın.
