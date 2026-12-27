---
title: "Bir daireye ne kadar boya gider?"
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/index.md
source_hash: "3c80a6d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınıf, okul bahçesine bir oyun dairesi çizmek istiyor. Kim daireyi bir ip ve bir parça tebeşirle çiziyor. İpin bir ucunu ortada tutuyor, Eren de ipin öbür ucundaki tebeşirle çevresinde yürüyor. İp 3 m uzunluğunda, bu yüzden dairenin kenarındaki her nokta ortaya 3 m uzaklıkta. Şimdi dairenin içini boyamaları gerekiyor. @fig:disc-opening içindeki resme bakın.

::: figure fig:disc-opening {fig=s7-disc-opening width=0.7}
Bahçedeki oyun dairesi. Ortadan kenara uzaklık 3 m'dir. Bir kutu boya 5 metrekare yeri boyar.
:::

“Bir kutu $5\ \text{m}^2$ boyuyor” diyor Canan. “O hâlde dairenin alanını bulmamız gerekiyor.” Eren dikdörtgenin, paralelkenarın ve üçgenin alanını bulmayı biliyor. Ama dairenin düz kenarı, tabanı ve köşesi yok. “Uzunluk çarpı genişlik kuralını kullanamayız” diyor. “Ortada ne uzunluk var ne genişlik.”

Bu bölümde önce kareleri sayacaksınız. Sonra daireyi bir kek gibi ince dilimlere kesip dilimleri yan yana dizeceksiniz. Dilimler neredeyse bir paralelkenar olan bir şekil oluşturur ve Bölüm 7'deki kural bu şeklin alanını verir.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- kareleri sayarak bir dairenin alanını tahmin etmek;
- bir dairenin alanının, kenarı yarıçap kadar olan 2 karenin alanından büyük, 4 karenin alanından küçük olduğunu göstermek;
- bir daireyi daire dilimlerine kesip bu dilimlerle kuralı bulmak: alan $= 3.14 \times r \times r$;
- bir dairenin alanını yarıçapından ya da çapından bulmak;
- yarım dairelerin, çeyrek dairelerin, halkaların ve dikdörtgenlerle daire parçalarından oluşan şekillerin alanını bulmak;
- yarıçap iki katına çıkınca alana ne olduğunu söylemek.

## Başlamadan önce

[[circle|Daireyi]] S1'den biliyorsunuz, Bölüm 8'de de elemanlarıyla tanıştınız. Merkezden kenara uzaklık [[radius|yarıçaptır]]: $r$. Merkezden geçerek bir yandan öbür yana uzaklık [[diameter|çaptır]] ve $2 \times r$'ye eşittir. Etrafı tam dolanan uzunluk [[circumference|çemberin uzunluğudur]]. Bu uzunluk [[pi-ratio|pi sayısı]] çarpı çaptır: $C = 2 \times \pi \times r$. $\pi$ yerine 3.14 kullanırız. Dikdörtgenin [[area|alanını]] (Bölüm 6) ve [[parallelogram|paralelkenarın]] alanını biliyorsunuz: [[base-of-shape|taban]] çarpı [[height-of-shape|yükseklik]] (Bölüm 7). Bir [[composite-shape|bileşik şekilin]] parçalara ayrılabileceğini de biliyorsunuz. S6'da $3.14 \times 25$ gibi ondalık gösterimleri çarpmayı öğrendiniz. Yanınızda kareli kâğıt, pergel, makas ve yapıştırıcı bulundurun.

::: note {for=parents}
Çocuk $3.14 \times r \times r$ kuralını kareleri sayarak ve kâğıttan bir daireyi daire dilimlerine keserek bulur. Lütfen çocuğun gerçek bir kâğıt daireyi 16 dilime kesmesine fırsat verin. En sık yapılan hata, $r \times r$ yerine $r \times 2$ hesaplamaktır. Bir başka hata, kuralın yarıçap istediği yerde çapı kullanmaktır. Çocuktan her hesaptan önce yarıçapı yüksek sesle söylemesini isteyin.
:::
