---
title: Serpilme grafikleri
source: content/S14-linear-functions/09-trend-lines/01-trd-scatter.md
source_hash: "94b7e5c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doktor birçok çocuğun yaşını ve boyunu ölçüyor. Bir dükkân her gün havanın sıcaklığını ve sattığı soğuk içecek sayısını yazıyor. Her iki durumda da veriler sayı ikilileridir. Bir ikilideki iki sayının birbirine nasıl bağlandığını görmek için her ikiliyi bir nokta olarak çizeriz.

## İkililer için noktalar

::: definition def:trd-scatter (Serpilme grafiği) {lean="none: a drawing of a data set, with one point in a coordinate plane for each pair of values"}
$(x, y)$ ikililerinden oluşan bir veri kümesinin **serpilme grafiği**, her ikili için bir nokta içeren bir koordinat düzlemidir. Noktalar birleştirilmez.
:::

S6'da bir çizgi grafiği, her saatteki sıcaklık gibi noktalarını zamanın sırasına göre birleştirir. Bir serpilme grafiğinde noktaların bir sırası yoktur, bu yüzden onları birleştirmeyiz. Noktalar çizimi doldursun diye, serpilme grafiğinin eksenleri çoğu zaman 0'dan başka bir sayıdan başlar.

Bir serpilme grafiğinin noktaları bir örüntü gösterebilir. @fig:trd-patterns üç örüntü gösteriyor. Noktalar soldan sağa yükselebilir: daha büyük bir $x$, daha büyük bir $y$ ile birlikte gider. Noktalar alçalabilir: daha büyük bir $x$, daha küçük bir $y$ ile birlikte gider. Ya da noktalar hiçbir eğilim göstermeyebilir.

::: figure fig:trd-patterns {fig=s14-trd-patterns width=0.95}
Üç serpilme grafiği. Solda: noktalar yükselir, boy ile kulaç uzunluğu gibi. Ortada: noktalar alçalır, ikinci el bir bisikletin fiyatı ile yaşı gibi. Sağda: noktalar hiçbir eğilim göstermez, bir öğrencinin boyu ile doğum gününün ayın kaçıncı günü olduğu gibi.
:::

::: example ex:trd-arm (Kulaç uzunluğu ve boy)
Girişteki sekiz öğrenci yükselen bir serpilme grafiği verir: daha uzun bir kulaç, daha büyük bir boy ile birlikte gider. Noktalar bir doğruya yakın durduğu için örüntü güçlüdür. Ama bu bir kural değildir. Kulaç uzunluğu 162 cm olan öğrenci, kulaç uzunluğu 158 cm olan öğrenciden daha kısadır.
:::

::: example ex:trd-line-graph (Örnek olmayan bir durum: noktaları birleştirmek)
Bao, @fig:trd-opening içindeki sekiz noktayı soldan sağa birleştirir ve bir zikzak elde eder. Bu çizim, kulaç uzunluğu 158 ile 162 arasındayken boyun azaldığını düşündürür. Oysa hiçbir öğrencinin kulaç uzunluğu bu değerlerin arasında değildir ve zikzak yeni bir şey söylemez. Serpilme grafiği noktaları ayrı tutar ve biz bulutun bütününe bakarız.
:::

## Ortalama noktası

S13'teki gibi, bir sayı listesinin aritmetik ortalaması, sayıların toplamının kaç sayı olduğuna bölümüdür. İkililerden oluşan bir veri kümesi için birinci sayıların aritmetik ortalamasını ve ikinci sayıların aritmetik ortalamasını alırız.

Sekiz öğrenci için kulaç uzunlukları toplamı 1296'dır ve boyların toplamı da 1296'dır. İki ortalama da $1296 \div 8 = 162$ eder. Yani ortalama noktası $(162, 162)$'dir. Bu nokta, noktaların oluşturduğu bulutun ortasında yer alır. Sıradaki önerme, bu noktanın her zaman verinin aralığı içinde kaldığını söyler.

::: proposition prop:trd-middle (Aritmetik ortalama ortadadır)
$x_1, x_2, \dots, x_n$ birer sayı olsun. En küçük değerleri $s$, en büyük değerleri $t$ olsun ve $p$ bunların aritmetik ortalaması olsun. O hâlde $s \le p \le t$.
:::

::: proof
Her sayı en az $s$'dir, bu yüzden toplamları en az $n \times s$'dir. $n$'ye bölün: $p \ge s$. Her sayı en çok $t$'dir, bu yüzden toplamları en çok $n \times t$'dir ve $p \le t$.
:::

Demek ki ortalama noktası $(p, q)$, serpilme grafiğinin bütün noktalarını içeren dikdörtgenin içinde kalır. Yine de, $(162, 162)$ gibi, verinin içinde olmayan bir nokta olabilir.

::: pitfall pit:trd-mean-point (İkililerin aritmetik ortalaması)
Canan, $(1, 5)$, $(2, 3)$ ve $(6, 4)$ ikililerinin ortalama noktasını istiyor. Altı sayının hepsini toplar, $1 + 5 + 2 + 3 + 6 + 4 = 21$, ve 6'ya böler. Ama birinci sayılar ile ikinci sayılar farklı şeyleri anlatır. İki ortalamayı ayrı alın: $(1 + 2 + 6) \div 3 = 3$ ve $(5 + 3 + 4) \div 3 = 4$. Ortalama noktası $(3, 4)$'tür.
:::

::: check chk:trd-scatter
1. $(1, 3)$, $(2, 5)$, $(4, 6)$ ve $(5, 10)$ noktaları yükseliyor mu, alçalıyor mu? Ortalama noktasını bulun.
2. Beş öğrenci, bir okul gününde televizyon izledikleri saat sayısını ve 10 üzerinden bir testteki puanlarını veriyor: $(0, 9)$, $(1, 9)$, $(2, 7)$, $(3, 6)$, $(4, 4)$. Örüntüyü anlatın ve ortalama noktasını bulun.
3. Bir veri kümesinin birinci sayıları 3, 5, 6 ve 10'dur. Aritmetik ortalamaları 11 olabilir mi? Açıklayın.
4. Bir serpilme grafiğinin noktalarını neden birleştirmeyiz?
:::
