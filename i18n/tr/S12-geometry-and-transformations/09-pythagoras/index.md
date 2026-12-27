---
title: Pisagor bağıntısı
source: content/S12-geometry-and-transformations/09-pythagoras/index.md
source_hash: "504c3ddc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir park, 40 m uzunluğunda ve 30 m genişliğinde bir dikdörtgen biçimindedir. @fig:pyth-opening içindeki gibi bir yol, parkın iki kenarı boyunca $A$ kapısından $C$ kapısına gider. Yol boyunca gidince $40 + 30 = 70$ m yürünür. Birçok kişi bunun yerine çimenlerin üzerinden dosdoğru geçer. Çimenlerin üzerinden geçen yol kaç metredir? 50 m mi, 60 m mi, yoksa başka bir uzunluk mu?

::: figure fig:pyth-opening {fig=s12-pyth-opening width=0.55}
40 m × 30 m boyutlarında bir park. Yol alt kenar boyunca gidip sağ kenardan yukarı çıkar, toplam 70 m. $A$'dan $C$'ye çimenlerin üzerinden geçen kesikli çizgili yolun uzunluğu bilinmiyor.
:::

Parkı ölçekli çizip köşegeni ölçebilirsiniz. Çizim yaklaşık 50 m verir ama bir çizim, uzunluğun tam olarak 50 m olup olmadığını söyleyemez. Bu bölümde iki kenardan tam uzunluğu veren bir kuralı ispatlayacaksınız. Bu kural Pisagor bağıntısıdır ve geometrinin en eski teoremlerinden biridir. Bölüm 7'deki kareleri S7'deki dik üçgenlere bağlar.

::: note {for=teachers}
Bölüm, Pisagor bağıntısını bir karenin içine yerleştirilmiş bir dik üçgenin dört kopyasıyla ispatlar. Öğrenciler bu ispatı kâğıttan kesip yapabilir. Sonra iç şeklin bir kare olduğunu üçgenin iç açıları toplamıyla gösterir. Birçok kitap bu adımı atlar. Karşıtını KKK eşlik kuralıyla, dar ve geniş açı testini ise bağıntıyı iki kez kullanarak ispatlar. İki hata sık görülür: öğrenciler kuralı dik açısı olmayan bir üçgende kullanır ve $\sqrt{a^2 + b^2}$ ifadesini $a + b$ diye yazar. Her biri için bir “Dikkat” kutusu vardır. Kodaira [@kodaira1992b] bu bağıntıyı Japon müfredatının 9. sınıfına koyar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dik üçgenin dik kenarlarını ve hipotenüsünü, üçgen döndürülmüş olsa bile adlandırmak;
- kareli kâğıt üzerinde eğik duran bir karenin alanını bulmak;
- Pisagor bağıntısını söylemek ve ispatlamak, ispatın her adımını açıklamak;
- bir dik üçgenin üçüncü kenarını diğer iki kenardan bulmak ve cevabı bir kökle tam olarak vermek;
- üç kenarına bakarak bir üçgenin dik açılı, geniş açılı ya da yalnızca dar açılı olduğuna karar vermek;
- Pisagor üçlüleri üretmek ve her $n$ doğal sayısı için $\sqrt{n}$ uzunluğunu çizmek.

## Başlamadan önce

S7'den [[right-triangle|dik üçgenleri]] ve bir dikdörtgenle bir üçgenin [[area|alanını]] bilmeniz gerekir. Dik kenarları $a$ ve $b$ olan bir dik üçgen, $a \times b$ boyutlarındaki bir dikdörtgenin yarısıdır, bu yüzden alanı $\frac{1}{2}ab$ olur. Bölüm 7'den [[square-number|kare sayıları]] ve [[square-root|karekökü]] bilmeniz gerekir (@sec:sqr-roots). @thm:sqr-one-root uyarınca karesi aynı olan iki uzunluk eşittir. Bölüm 8, $\sqrt{2}$ gibi bazı köklerin kesir olmadığını gösterdi (@thm:irr-root-two). Bölüm 2'den [[angle-sum-of-triangle|üçgenin iç açıları toplamını]] bilmeniz gerekir: $180^\circ$ (@thm:asum-triangle-sum). Bölüm 5'ten KKK eşlik kuralını bilmeniz gerekir (@thm:cng-sss): üç kenarı aynı olan iki üçgen eştir.
