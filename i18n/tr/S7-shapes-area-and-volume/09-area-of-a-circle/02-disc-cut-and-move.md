---
title: Daireyi daire dilimlerine kesin
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/02-disc-cut-and-move.md
source_hash: "49862bc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kareleri saymak bir tahmin verir ama bir kural vermez. Bölüm 7'de bir şekli keserek ve parçaları taşıyarak kurallar buldunuz. Şimdi aynısını bir daireyle yapacaksınız.

## Daire dilimleri

Yuvarlak bir keki merkezden kenara doğru tekrar tekrar keserseniz dilimler elde edersiniz. **Daire dilimi**, bir dairenin merkezden kenara giden iki doğru arasında kalan parçasıdır. İki düz kenarı dairenin yarıçaplarıdır, üçüncü kenarı ise çemberin bir parçasıdır (yay).

@fig:disc-sectors içindeki (a) resminde bir daire, birbirinin aynısı olan 8 daire dilimine kesilmiş. Bunlardan biri çerçevelenmiş. Her daire diliminin merkezdeki açısı $360^\circ \div 8 = 45^\circ$'dir. (b) resminde daire 16 daire dilimine kesilmiş ve her birinin açısı $22.5^\circ$'dir.

::: figure fig:disc-sectors {fig=s7-disc-sectors width=0.75}
(a) 8 daire dilimine kesilmiş bir daire. Bir daire dilimi çerçevelenmiş. (b) Aynı daire 16 daire dilimine kesilmiş. Üst yarı koyu, alt yarı açık renklidir.
:::

## Daire dilimlerini yan yana dizin

Şimdi 8 daire dilimini kesin ve bir sıra hâlinde dizin. Açık renkli bir daire dilimini ucu yukarıda, eğri kenarı aşağıda olacak şekilde koyun. Onun yanına koyu renkli bir daire dilimini ucu aşağıda, eğri kenarı yukarıda olacak şekilde koyun. Böyle sürdürün: sırayla bir açık, bir koyu. Komşu daire dilimlerinin düz kenarları birbirine oturur, çünkü bütün düz kenarlar yarıçaptır ve bir dairenin bütün yarıçapları aynı uzunluktadır. @fig:disc-rearrange içindeki ilk sıraya bakın.

::: figure fig:disc-rearrange {fig=s7-disc-rearrange width=0.75}
Bir dairenin daire dilimleri, uçları sırayla yukarı ve aşağı bakacak biçimde yan yana dizilmiş. Üst sıra: 8 daire dilimi. Orta sıra: 16 daire dilimi. Alt sıra: 32 daire dilimi.
:::

Yeni şeklin alanı dairenin alanıyla aynıdır, çünkü biz yalnızca parçaları kesip taşıdık. 8 daire diliminde şeklin üstü ve altı dalgalıdır. Ne kadar çok daire dilimi keserseniz şekil bir paralelkenara o kadar yaklaşır.

::: example ex:disc-paper (Kâğıtla yapın)
Sert bir kâğıda yarıçapı 6 cm olan bir daire çizin. Açıölçerle (Bölüm 2) merkezden geçen, birbirinden $22.5^\circ$ uzakta 8 doğru çizin. Bunlar daireyi 16 daire dilimine keser. Üst yarıyı boyayın, daire dilimlerini kesin ve bir kâğıt tabakasına, uçları sırayla yukarı ve aşağı bakacak biçimde bir sıra hâlinde yapıştırın. Sırayı ölçün. Tabanı 19 cm'den biraz kısadır ve yüksekliği 6 cm'ye yakındır.
:::

## Yeni şeklin kenarları

Yeni şeklin tabanı ne kadar uzundur? @fig:disc-rearrange içindeki bir sıranın altına bakın. Taban, açık renkli daire dilimlerinin eğri kenarlarından oluşur. Bunlar dairenin alt yarısından gelmiştir. Yani taban, çemberin uzunluğunun yarısıdır. Üst kenar ise koyu renkli daire dilimlerinin eğri kenarlarından, yani dairenin üst yarısından oluşur. Bu da çemberin uzunluğunun öbür yarısıdır.

Şeklin yüksekliği nedir? Her daire dilimi ucundan eğri kenarına kadar uzanır, bu yüzden yükseklik neredeyse yarıçap $r$'dir. Daha çok daire diliminde eğri kenarlar daha düz olur ve yükseklik $r$'ye daha çok yaklaşır. @fig:disc-limit, daha çok daire diliminde şeklin neye dönüştüğünü gösteriyor: yüksekliği yarıçap, uzunluğu çemberin uzunluğunun yarısı olan bir dikdörtgene.

::: figure fig:disc-limit {fig=s7-disc-limit width=0.85}
(a) Yarıçapı $r$ olan bir daire. Kenarının üst yarısı koyu, alt yarısı gridir. (b) Daha çok daire diliminde şekil, yüksekliği $r$ olan bir dikdörtgene dönüşür. Üst kenarı kenarın koyu yarısı, alt kenarı kenarın gri yarısıdır.
:::

Bölüm 8'de çemberin uzunluğunun $2 \times \pi \times r$ olduğunu öğrendiniz. Yarısı $\pi \times r$'dir. Yani dikdörtgenin uzunluğu $\pi \times r$, yüksekliği $r$'dir ve alanı $\pi \times r \times r$'dir. $\pi$ yerine 3.14 alırsak bu yaklaşık $3.14 \times r \times r$ eder.

::: proposition prop:disc-area (Dairenin alanı)
Yarıçapı $r$ olan bir dairenin alanı şudur:
$$\text{alan} = \pi \times r \times r.$$
$\pi$ yerine 3.14 alınırsa alan yaklaşık $3.14 \times r \times r$ olur.
:::

::: proof (Neden işe yarar)
Daireyi birbirinin aynısı olan çok sayıda daire dilimine kesin ve bunları uçları sırayla yukarı ve aşağı bakacak biçimde yan yana dizin. Parçalar alanlarını korur, bu yüzden yeni şeklin alanı dairenin alanıdır. Tabanı çemberin uzunluğunun yarısı, yani $\pi \times r$'dir; yüksekliği neredeyse $r$'dir. Ne kadar çok daire dilimi kesersek şekil, tabanı ve yüksekliği bunlar olan bir paralelkenara o kadar yaklaşır. Bu yüzden dairenin alanı, taban çarpı yüksekliğe, yani $\pi \times r \times r$'ye istediğimiz kadar yakındır (Bölüm 7). Alan bundan büyük ya da küçük olamaz, bu yüzden ona eşittir.
:::

Kural, @fig:disc-radius-squares içindeki (b) resminde olduğu gibi, bir dairenin yaklaşık 3.14 yarıçap karesi kapladığını söyler.

::: example ex:disc-check-count (Sayımı kontrol edin)
@fig:disc-grid içindeki dairenin yarıçapı 5 cm'dir. Kurala göre alanı $3.14 \times 5 \times 5 = 3.14 \times 25 = 78.5\ \text{cm}^2$'dir. Karelerin sayımı yaklaşık 80 vermişti. Kural sayımla uyuşur ve daha kesindir. Ayrıca @prop:disc-trap ile de uyuşur, çünkü 78.5, 50 ile 100 arasındadır.
:::

::: note {for=history}
Yunan bilim insanı Arşimet buna benzer bir kuralı yaklaşık 2200 yıl önce ispatladı. Bir dairenin alanının, bir dik kenarı yarıçap kadar, öbür dik kenarı çemberin uzunluğu kadar olan bir dik üçgenin alanına eşit olduğunu gösterdi [@heath1897]. Bu üçgenin alanı $r \times \text{çemberin uzunluğu} \div 2$'dir ve bu, bizim dikdörtgenimizin alanıdır.
:::

::: check chk:disc-cut
1. Bir daire, birbirinin aynısı olan 12 daire dilimine kesiliyor. Her daire diliminin merkezdeki açısı kaçtır?
2. Bir dairenin yarıçapı 10 cm ve çemberinin uzunluğu 62.8 cm'dir. Daire dilimleri yan yana dizilir. Yeni şeklin uzunluğu ve yüksekliği yaklaşık kaçtır? Alanı kaçtır?
3. Komşu iki daire diliminin düz kenarları neden birbirine oturur?
:::
