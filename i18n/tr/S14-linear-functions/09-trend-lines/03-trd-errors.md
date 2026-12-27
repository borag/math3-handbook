---
title: Bir eğilim doğrusu ne kadar iyidir?
source: content/S14-linear-functions/09-trend-lines/03-trd-errors.md
source_hash: "8da3dc32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek verilerin bütün noktalarından geçen bir eğilim doğrusu yoktur. Her nokta doğrunun biraz yukarısında ya da altındadır. Bir doğruyu değerlendirmek için her noktanın ondan $y$ yönünde ne kadar uzak olduğunu ölçeriz. Bu kısımda bu uzaklıkları işaretleriyle toplayacak ve hangi doğruların toplamı 0 yaptığını bulacağız.

## Bir noktanın hatası

$y = mx + b$ bir eğilim doğrusu olsun ve $(x_i, y_i)$ verinin bir noktası olsun. Doğru, $x_i$ için $mx_i + b$ tahminini verir. Noktanın hatası, veri değerinden tahminin çıkarılmasıyla bulunur:
$$e_i = y_i - (mx_i + b).$$
Nokta doğrunun yukarısındaysa hata pozitif, altındaysa negatiftir. Hatanın mutlak değeri, noktadan doğruya olan düşey uzaklıktır. @fig:trd-errors, sekiz öğrencinin $y = x$ doğrusuna göre hatalarını gösteriyor.

::: figure fig:trd-errors {fig=s14-trd-errors width=0.6}
$y = x$ eğilim doğrusu ve sekiz öğrenci. Düşey bir doğru parçası her noktayı doğruya bağlar. Uzunluğu hatanın mutlak değeridir. Hatalar $2, 0, 2, -4, -1, 4, -2, -1$'dir ve toplamları 0'dır.
:::

::: example ex:trd-errors (y = x doğrusunun hataları)
$y = x$ doğrusu için her kulaç uzunluğundaki tahmin, kulaç uzunluğunun kendisidir. Kulaç uzunluğu 150 cm ve boyu 152 cm olan öğrencinin hatası $152 - 150 = 2$'dir. Kulaç uzunluğu 162 cm ve boyu 158 cm olan öğrencinin hatası $158 - 162 = -4$'tür. Sekiz hatanın hepsi şunlardır:
$$2, \quad 0, \quad 2, \quad -4, \quad -1, \quad 4, \quad -2, \quad -1.$$
Toplamları $8 - 8 = 0$'dır. Pozitif hatalar negatif hataları dengeler.
:::

## Hataların toplamı ne zaman 0 olur

Örnekteki 0 toplamı bir tesadüf değildir. Sıradaki önerme bunun tam olarak ne zaman olduğunu söyler.

::: proposition prop:trd-means (Toplamı 0 olan hatalar)
$(x_1, y_1), \dots, (x_n, y_n)$ noktalarının ortalama noktası $(p, q)$ olsun. $y = mx + b$ doğrusu için hataların toplamı şudur:
$$e_1 + e_2 + \dots + e_n = n \times (q - (mp + b)).$$
Yani hataların toplamı, ancak ve ancak doğru ortalama noktasından geçiyorsa 0 olur.
:::

::: proof
Hataların toplamı $(y_1 + \dots + y_n) - m(x_1 + \dots + x_n) - nb$ olur. Ortalamaların tanımına göre $y_i$'lerin toplamı $nq$, $x_i$'lerin toplamı $np$'dir. Böylece hataların toplamı $nq - mnp - nb = n(q - (mp + b))$ olur. $n$ 0 olmadığından bu toplam ancak ve ancak $q = mp + b$ ise, yani $(p, q)$ doğru üzerindeyse 0'dır.
:::

@prop:trd-groups ile birlikte bu, iki grubun doğrusunun hatalarının toplamının her zaman 0 olduğunu gösterir. $(162, 162)$ noktasından geçen başka bir doğru, örneğin $y = \frac{1}{2}x + 81$, aynı özelliği taşır. Ortalama noktasından geçmeyen bir doğru bu özelliği taşımaz. $y = x + 2$ doğrusu için her hata $y = x$ doğrusundakinden 2 eksiktir, bu yüzden toplam $-16$ olur. Bu, önermeyle uyumludur: $8 \times (162 - 164) = -16$.

::: example ex:trd-flat (Örnek olmayan bir durum: toplamın 0 olması yetmez)
Bao, ortalama noktasından geçen yatay $y = 162$ doğrusunu alıyor. Bu doğrunun hataları şunlardır:
$$-10, \quad -8, \quad -2, \quad -4, \quad 1, \quad 8, \quad 4, \quad 11,$$
ve bunların toplamı da 0'dır. Ama Bao'nun doğrusu örüntüyü yok sayar: kulaç uzunluğu ne olursa olsun her öğrencinin yaklaşık 162 cm boyunda olduğunu söyler. Hatalarının mutlak değerlerinin toplamı 48'dir, $y = x$ doğrusununki ise 16'dır. İyi bir eğilim doğrusu hem ortalama noktasından geçer hem de hataları küçüktür.
:::

::: pitfall pit:trd-sign (Bir hatanın işareti)
Tuan, $(162, 158)$ noktasının $y = x$ doğrusuna göre hatasını $162 - 158 = 4$ diye hesaplıyor. Oysa hata, veri değerinden tahminin çıkarılmasıdır: $158 - 162 = -4$. Nokta doğrunun altında olduğu için hata negatiftir. İşaret yanlış olursa hataların toplamı artık 0 olmaz ve @prop:trd-means ile yapılan kontrol tutmaz.
:::

::: check chk:trd-errors
1. $(1, 4)$, $(2, 4)$ ve $(3, 7)$ noktalarının $y = 2x + 1$ doğrusuna göre hatalarını bulun. Toplamları kaçtır?
2. $(1, 3)$, $(3, 4)$ ve $(5, 8)$ noktalarının ortalama noktası $(3, 5)$'tir. Tek tek hataları bulmadan, $y = x + 1$ doğrusu için hataların toplamını bulun.
3. Bir veri kümesinin ortalama noktası $(4, 10)$'dur. Hangi $b$ için $y = 2x + b$ doğrusunun hatalarının toplamı 0 olur?
4. $(1, 1)$, $(2, 5)$ ve $(3, 9)$ noktaları için $y = 5$ ve $y = 4x - 3$ doğrularını karşılaştırın. Hangisi daha iyi bir eğilim doğrusudur?
:::
