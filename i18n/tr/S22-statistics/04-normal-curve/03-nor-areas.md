---
title: "Standart normal eğrinin altındaki alanlar"
source: content/S22-statistics/04-normal-curve/03-nor-areas.md
source_hash: "9467fd85"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yoğunluk eğrisinin altındaki alan bir orandır. Standart normal eğri için bu alanların, okul düzeyindeki fonksiyonlarla yazılmış bir formülü yoktur. Bu yüzden alanları bir tablodan okuruz. Soldaki alanları veren tek bir tablo yeter, çünkü eğrinin simetrisi diğer bütün alanları bu tablodan verir.

## $\Phi$ fonksiyonu

::: definition def:nor-cdf (Soldaki alan)
Bir $z$ gerçek sayısı için $\Phi(z)$ sayısı, standart normal eğrinin altında $z$'nin solunda kalan alandır. $\Phi$ değerlerinin tablosuna **standart normal tablo** denir. $\Phi$ harfi, Yunan alfabesinin büyük fi harfidir.
:::

@fig:nor-areas (a) içindeki resimde $\Phi(1)$ boyalı bir alan olarak gösteriliyor. @prop:nor-point gereğince $z$ noktasının kendisinin bölgeye ait olup olmaması fark etmez. Aşağıdaki tablo, $z$ için 0'dan 2.9'a kadar 0.1'lik adımlarla $\Phi(z)$ değerlerini verir. Bu değerleri bir bilgisayar hesapladı. Hesap makineleri ve hesap tabloları herhangi bir $z$ için $\Phi(z)$ değerini verir. Bunu çoğunlukla ortalaması 0 ve standart sapması 1 olan “normal dağılım” adıyla sunarlar.

| $z$ | $\Phi(z)$ | $z$ | $\Phi(z)$ | $z$ | $\Phi(z)$ |
| --- | --- | --- | --- | --- | --- |
| 0.0 | 0.5000 | 1.0 | 0.8413 | 2.0 | 0.9772 |
| 0.1 | 0.5398 | 1.1 | 0.8643 | 2.1 | 0.9821 |
| 0.2 | 0.5793 | 1.2 | 0.8849 | 2.2 | 0.9861 |
| 0.3 | 0.6179 | 1.3 | 0.9032 | 2.3 | 0.9893 |
| 0.4 | 0.6554 | 1.4 | 0.9192 | 2.4 | 0.9918 |
| 0.5 | 0.6915 | 1.5 | 0.9332 | 2.5 | 0.9938 |
| 0.6 | 0.7257 | 1.6 | 0.9452 | 2.6 | 0.9953 |
| 0.7 | 0.7580 | 1.7 | 0.9554 | 2.7 | 0.9965 |
| 0.8 | 0.7881 | 1.8 | 0.9641 | 2.8 | 0.9974 |
| 0.9 | 0.8159 | 1.9 | 0.9713 | 2.9 | 0.9981 |

Üç değer daha sık kullanılır: $\Phi(1.645) = 0.9500$, $\Phi(1.96) = 0.9750$ ve $\Phi(3) = 0.9987$.

::: figure fig:nor-areas {fig=s22-nor-areas width=0.95}
(a) $z = 1$'in solundaki $\Phi(1) = 0.8413$ alanı. (b) $-1$'in solundaki alan ile $1$'in sağındaki alan birbirinin ayna görüntüsüdür, bu yüzden ikisi de $1 - \Phi(1) = 0.1587$'dir.
:::

## Alan kuralları

Tabloda $z$'nin negatif değerleri yoktur. Onlara ihtiyacımız da yok.

::: proposition prop:nor-rules (Alan kuralları)
$z$ bir gerçek sayı ve $a < b$ olsun. O zaman:

1. $z$'nin sağındaki alan $1 - \Phi(z)$'dir;
2. $a$ ile $b$ arasındaki alan $\Phi(b) - \Phi(a)$'dır;
3. $\Phi(-z) = 1 - \Phi(z)$ ve $\Phi(0) = \frac12$'dir;
4. $z > 0$ için $-z$ ile $z$ arasındaki alan $2\Phi(z) - 1$'dir.
:::

::: proof
@rem:nor-area-one içindeki 1 olan toplam alanı ve bir doğrunun alanının 0 olduğunu (@prop:nor-point) kullanırız.

1. $z$ noktasındaki düşey doğru, eğrinin altındaki bölgeyi $z$'nin solundaki parçaya ve sağındaki parçaya ayırır. Bu parçaların alanları toplamı 1'dir. Demek ki sağdaki alan $1 - \Phi(z)$'dir.

2. $b$'nin solundaki bölge, $a$'nın solundaki bölgeden ve $a$ ile $b$ arasındaki bölgeden oluşur. Yani $\Phi(b) = \Phi(a) + (a \text{ ile } b \text{ arasındaki alan})$.

3. $y$ eksenine göre yansıma, $(x, y)$ noktasını $(-x, y)$ noktasına gönderir. @thm:nor-shape teoreminin 2. maddesi gereğince bu yansıma eğriyi kendi üzerine gönderir. Eğrinin altında $-z$'nin solunda kalan bölgeyi, eğrinin altında $z$'nin sağında kalan bölgeye gönderir. Yansıma alanları korur. Bu yüzden $\Phi(-z)$, $z$'nin sağındaki alandır ve bu alan 1. madde gereğince $1 - \Phi(z)$'dir. $z = 0$ için bu, $\Phi(0) = 1 - \Phi(0)$ demektir, yani $\Phi(0) = \frac12$.

4. Önermenin 2. ve 3. maddeleri gereğince alan $\Phi(z) - \Phi(-z) = \Phi(z) - \big(1 - \Phi(z)\big) = 2\Phi(z) - 1$'dir.
:::

$\Phi(0) = \frac12$ değeri, 0'ın eğrinin ortancası olduğunu bir kez daha söyler. $z$ büyüdükçe $z$'nin solundaki bölge büyür, bu yüzden $\Phi$ artandır. Değerleri 0 ile 1 arasındadır.

::: example ex:nor-areas (Dört alan)
(a) $1.3$'ün solundaki alan $\Phi(1.3) = 0.9032$'dir.

(b) $0.8$'in sağındaki alan $1 - \Phi(0.8) = 1 - 0.7881 = 0.2119$'dur.

(c) $-1.5$'in solundaki alan $\Phi(-1.5) = 1 - \Phi(1.5) = 1 - 0.9332 = 0.0668$'dir.

(d) $-0.5$ ile $2$ arasındaki alan $\Phi(2) - \Phi(-0.5) = 0.9772 - (1 - 0.6915) = 0.9772 - 0.3085 = 0.6687$'dir.
:::

Hesaplamadan önce kabaca bir çizim yapın. İstediğiniz alanı boyayın ve bu alanın $\frac12$'den büyük mü küçük mü olduğuna karar verin. (b) şıkkında alan pozitif bir sayının sağındadır, bu yüzden $\frac12$'den küçük olmalıdır ve 0.2119 bu kontrolden geçer.

::: example ex:nor-middle (Eğrinin ortası)
Kuralların 4. maddesi gereğince $-1$ ile 1 arasındaki alan $2 \times 0.8413 - 1 = 0.6826$'dır. $-2$ ile 2 arasındaki alan $2 \times 0.9772 - 1 = 0.9544$'tür. $-3$ ile 3 arasındaki alan ise $2 \times 0.9987 - 1 = 0.9974$'tür. $\Phi$'nin daha fazla basamağıyla bu alanlar $0.6827$, $0.9545$ ve $0.9973$ olur. Yani alanın yaklaşık üçte ikisi merkezden en çok 1 uzaklıktadır ve alanın yalnızca yaklaşık %0.3'ü $[-3, 3]$ aralığının dışındadır. $-1.96$ ile $1.96$ arasındaki alan $2 \times 0.975 - 1 = 0.95$'tir. Bu sayı Bölüm 9'da yeniden karşımıza çıkacak.
:::

::: pitfall pit:nor-right-tail (Sol mu, sağ mı)
Tablo soldaki alanı verir. $z = 1.2$'nin sağındaki alanı isteyen bir öğrenci $0.8849$ değerini okur ve durur. Oysa bu değer soldaki alandır ve cevap $1 - 0.8849 = 0.1151$'dir. Kabaca çizim bu hatayı yakalar: pozitif bir sayının ötesindeki sağ kuyruk yarıdan küçüktür.
:::

Tablodaki değerlerin arasında $\Phi$ yavaş değişir, bu yüzden tablodaki en yakın değer çoğu zaman yeterince iyidir. $z = 1.25$ için tablo, 1.2'de 0.8849 ve 1.3'te 0.9032 değerini verir. Bu iki sayının ortası yaklaşık 0.894'tür ve tam değer 0.8944'tür.

::: check chk:nor-areas
1. Standart normal eğrinin altında $-0.4$'ün solundaki alanı, $-0.4$'ün sağındaki alanı ve $-0.4$ ile $1.1$ arasındaki alanı bulun.
2. $[-2.5, 2.5]$ aralığının dışında kalan alanı bulun.
3. Tabloyu kullanmadan, $\Phi(0.3) + \Phi(-0.3) = 1$ olduğunu açıklayın.
:::
