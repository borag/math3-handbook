---
title: Aritmetik ortalamadan ortalama uzaklık
source: content/S13-data-and-chance/04-range-quartiles/04-spr-mad.md
source_hash: "84858b7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açıklık iki değeri, çeyrekler açıklığı ise ortadaki yarıyı kullanır. Mai, her değeri kullanan bir yayılım ölçüsü istiyor. Fikri şu: her değerin aritmetik ortalamadan ne kadar uzak olduğunu ölçmek ve bu uzaklıkların ortalamasını almak. @fig:spr-mad, aritmetik ortalaması 6 olan iki küçük grup için uzaklıkları gösteriyor.

::: figure fig:spr-mad {fig=s13-spr-mad width=1}
Her değerin 6 olan aritmetik ortalamadan uzaklığı. A grubunun uzaklıkları 2, 1, 0, 1, 2'dir ve ortalamaları 1.2'dir. B grubunun uzaklıkları 4, 3, 0, 3, 4'tür ve ortalamaları 2.8'dir.
:::

## Aritmetik ortalamadan uzaklıklar

::: definition def:spr-mad (Ortalama mutlak sapma) {lean="none: the school name for the mean of the distances of the data values from their mean"}
Bir $x$ değerinin $m$ aritmetik ortalamasından uzaklığı, $x \geq m$ ise $x - m$, $x < m$ ise $m - x$ olur. Nicel verinin **ortalama mutlak sapma**sı, bütün değerlerin verinin aritmetik ortalamasından uzaklıklarının aritmetik ortalamasıdır.
:::

Uzaklık hiçbir zaman negatif olmaz. “Mutlak” sözcüğü işareti attığımızı söyler: ortalamanın 3 altındaki bir değer ile 3 üstündeki bir değer, ikisi de 3 uzaklıktadır.

::: example ex:spr-mad-buses (Otobüs hatları)
A hattının ve B hattının gecikmelerinin ortalama mutlak sapmasını bulun.

Adım 1. İki ortalama da 6'dır.

Adım 2. A hattı: 5, 5, 6, 6, 6, 6, 6, 7, 7. Uzaklıklar 1, 1, 0, 0, 0, 0, 0, 1, 1'dir. Toplamları 4, ortalamaları $4 \div 9 \approx 0.44$ dakikadır.

Adım 3. B hattı: 1, 2, 4, 5, 6, 8, 8, 10, 10. Uzaklıklar 5, 4, 2, 1, 0, 2, 2, 4, 4'tür. Toplamları 24, ortalamaları $24 \div 9 \approx 2.67$ dakikadır.

Adım 4. Olağan bir günde A hattındaki bir otobüs ortalama gecikmesinden yarım dakikadan az uzaktadır, B hattındaki bir otobüs ise ondan 2.5 dakikadan fazla uzaktadır.
:::

::: example ex:spr-not-signed (Örnek olmayan bir durum: işaretli farklar)
Sam, $x - m$ farklarını işaretleriyle alıyor. A grubu için bunlar $-2, -1, 0, 1, 2$'dir ve ortalamaları 0'dır. B grubu için bunlar $-4, -3, 0, 3, 4$'tür ve ortalamaları yine 0'dır. Bu bir yayılım ölçüsü değildir. S8'de öğrendiğimiz gibi, ortalamanın üstündeki değerler altındakileri dengeler, bu yüzden bu farkların toplamı her zaman 0'dır.
:::

::: proposition prop:spr-mad-zero (Ortalama mutlak sapma ne zaman 0 olur)
Ortalama mutlak sapma hiçbir zaman negatif olmaz ve hiçbir zaman açıklıktan büyük olmaz. Ortalama mutlak sapma, ancak ve ancak bütün veri değerleri eşit olduğunda 0'dır.
:::

::: proof
Her uzaklık 0 ya da pozitiftir, bu yüzden ortalamaları da 0 ya da pozitiftir. Ortalama en küçük ve en büyük değerin arasında yer alır, bu yüzden herhangi bir değerin ortalamaya uzaklığı en çok açıklık kadardır. Hepsi en çok açıklık kadar olan sayıların ortalaması da en çok açıklık kadardır.

Bütün değerler $a$'ya eşitse ortalama $a$'dır, her uzaklık 0'dır ve ortalamaları da 0'dır. Ters yönde, uzaklıkların ortalaması 0 ise toplamları 0'dır. 0 ya da pozitif sayıların toplamı ancak her biri 0 ise 0 olur. Demek ki her değerin ortalamaya uzaklığı 0'dır ve bütün değerler ortalamaya eşittir.
:::

## Hangi yayılım ölçüsü?

- Açıklık hızlıdır ve verinin tam genişliğini gösterir. Tek bir aykırı değer onu çok değiştirebilir.
- Çeyrekler açıklığı ortancayla birlikte kullanılır. Ortadaki yarıyı anlatır ve aykırı değerlere karşı dirençlidir, bu yüzden çarpık veriye uygundur.
- Ortalama mutlak sapma aritmetik ortalamayla birlikte kullanılır. Her değeri kullanır, bu yüzden aykırı değeri olmayan veriye uygundur.

Sonraki ciltlerde standart sapmayla karşılaşacaksınız. O da aritmetik ortalamayla birlikte kullanılır. Farkların işaretlerini atmak yerine karelerini alır.

::: pitfall pit:spr-mad-median (Yanlış merkezden uzaklıklar)
Minh, uzaklıkları aritmetik ortalama yerine ortancadan buluyor. Simetrik veride iki merkez aynıdır, cevaplar da aynı olur. Çarpık veride aynı olmazlar. Ortalama mutlak sapma, uzaklıkları aritmetik ortalamadan ölçer.
:::

::: check chk:spr-mad
1. 3, 5, 7, 9, 11 verisinin ortalama mutlak sapmasını bulun.
2. 10, 10, 10, 10 verisinin ortalama mutlak sapmasını bulun.
3. İki grubun ortalama mutlak sapmaları 1.5 ve 4'tür. Hangi grubun değerleri ortalamasına daha yakındır?
4. İşaretli $x - m$ farklarının ortalamasını neden kullanmayız?
:::
