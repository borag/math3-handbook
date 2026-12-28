---
title: "Bir değerin z puanı"
source: content/S22-statistics/05-z-scores/01-zsc-scores.md
source_hash: "dc7497de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir listenin bir değeri, listede nerede durduğunu bilmeden pek bir şey söylemez. Ortaya yakın mı, yoksa uzakta mı? Ortalama ortayı verir, standart sapma ise ortadan olağan uzaklığı verir. O hâlde bir değerin ortalamadan uzaklığını ölçeriz ve bunu standart sapma cinsinden sayarız.

## Ortalamadan uzaklık, standart sapma cinsinden

::: definition def:zsc-score (z puanı)
$x_1, x_2, \dots, x_n$ listesinin ortalaması $\bar{x}$ ve standart sapması $\sigma > 0$ olsun. Bir $x$ değerinin **z puanı** şu sayıdır:
$$ z = \frac{x - \bar{x}}{\sigma} . $$
:::

z puanı, değerin ortalamanın kaç standart sapma üstünde durduğunu söyler. Pozitif z puanı ortalamanın üstünde, negatif z puanı altında demektir. z puanı 0 olan değer ise ortalamanın kendisidir. Bazı kitaplar $x$ için “ortalamadan $z$ standart birim uzakta” der.

Geri de dönebiliriz. Tanımı $\sigma$ ile çarpın ve $\bar{x}$ ekleyin:
$$ x = \bar{x} + z\sigma . $$
Böylece z puanı $-1.5$ olan değer, ortalamanın bir buçuk standart sapma altındadır.

::: example ex:zsc-eight (Sekiz puan)
Sekiz öğrencinin puanları (örnek veri) 45, 55, 55, 55, 60, 60, 70, 80'dir. z puanlarını bulun.

Toplam 480 olduğu için ortalama $\bar{x} = 60$ olur. Ortalamadan sapmalar $-15, -5, -5, -5, 0, 0, 10, 20$ değerleridir. Karelerinin toplamı $225 + 3 \cdot 25 + 0 + 0 + 100 + 400 = 800$ eder. O hâlde $\sigma^2 = \frac{800}{8} = 100$ ve $\sigma = 10$ olur.

Her sapmayı 10'a bölün. z puanları $-1.5, -0.5, -0.5, -0.5, 0, 0, 1, 2$ olur. @fig:zsc-scale iki ölçeği gösteriyor: puan ölçeği ve altında z puanı ölçeği.
:::

::: figure fig:zsc-scale {fig=s22-zsc-scale width=0.9}
@ex:zsc-eight örneğindeki sekiz puan, puan ölçeğinde. Aşağıdaki z puanı ölçeğinde ortalama 60, 0'dadır ve 10 puanlık her adım, yani bir standart sapma, bir birimdir.
:::

Santimetre cinsinden uzunluklardan oluşan bir listede z puanı, bir uzunluğun bir uzunluğa bölünmesidir. Birimler birbirini götürür, bu yüzden z puanının birimi yoktur. Bu nedenle, @sec:zsc-change kısmındaki gibi, birimleri farklı listelerin z puanlarını karşılaştırabiliriz.

## Bütün bir listenin z puanları

@ex:zsc-eight örneğinde z puanlarının toplamı $-1.5 - 1.5 + 0 + 1 + 2 = 0$ eder ve karelerinin toplamı $2.25 + 0.75 + 1 + 4 = 8$ eder. Yani ortalamaları 0, karelerinin ortalaması 1'dir. Bu her liste için doğrudur.

::: proposition prop:zsc-mean-sd (z puanlarının ortalaması 0, standart sapması 1'dir)
$x_1, \dots, x_n$ listesinin ortalaması $\bar{x}$ ve standart sapması $\sigma > 0$ olsun, ayrıca $z_i = \frac{x_i - \bar{x}}{\sigma}$ olsun. O zaman $z_1, \dots, z_n$ listesinin ortalaması 0, standart sapması 1'dir.
:::

::: proof
Önce sapmaların toplamı 0'dır. @prop:sig-add ve @prop:sig-constant gereğince şu eşitlik geçerlidir:
$$ \sum_{i=1}^{n} (x_i - \bar{x}) = \sum_{i=1}^{n} x_i - n\bar{x} = n\bar{x} - n\bar{x} = 0 , $$
çünkü $\bar{x}$ toplamın $n$'ye bölünmesidir. @prop:sig-factor gereğince $\sum z_i = \frac{1}{\sigma} \sum (x_i - \bar{x}) = 0$ olur, yani $z_i$ değerlerinin ortalaması 0'dır.

$z_i$ değerlerinin ortalaması 0 olduğu için, $z_i$ değerlerinin ortalamalarından sapmaları $z_i$ değerlerinin kendisidir. Varyansları, karelerinin ortalamasıdır. @prop:sig-factor gereğince şu eşitlik geçerlidir:
$$ \frac{1}{n} \sum_{i=1}^{n} z_i^2 = \frac{1}{\sigma^2} \cdot \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2 = \frac{\sigma^2}{\sigma^2} = 1 . $$
Standart sapma varyansın karekökü olduğundan 1'dir.
:::

Demek ki değerlerden z puanlarına geçmek, ortalamayı 0'a taşır ve ölçeği, standart sapma 1 olacak biçimde uzatır ya da sıkıştırır. Listenin biçimi aynı kalır: @fig:zsc-scale içinde noktalar sıralarını ve birbirine göre uzaklıklarını korur. Bölüm 4'te aynı dönüşüm her normal eğriyi standart normal eğriye çevirmişti (@thm:nor-any).

::: pitfall pit:zsc-zero-sd (Yayılım yoksa z puanı yoktur)
Bir listenin bütün değerleri eşitse standart sapma 0'dır ve tanım 0'a bölmeyi gerektirir. Böyle bir listenin z puanları yoktur. Her değer ortalamanın kendisidir ve uzaklıkları ölçeceğimiz bir yayılım yoktur.
:::

::: pitfall pit:zsc-negative (Negatif z puanı kötü bir sonuç demek değildir)
Negatif z puanı yalnızca “ortalamanın altında” der. Koşu süreleri ya da fiyatlar listesinde ortalamanın altındaki bir değer daha iyi olan olabilir. İşareti listenin anlamıyla birlikte okuyun.
:::

::: check chk:zsc-scores
Bir kütle listesinin ortalaması 52 kg, standart sapması 4 kg'dır. (a) 58 kg ve 47 kg değerlerinin z puanını bulun. (b) Hangi kütlenin z puanı $-2.5$'tir?
:::
