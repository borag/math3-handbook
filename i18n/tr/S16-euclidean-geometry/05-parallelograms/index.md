---
title: Paralelkenarlar ve orta taban teoremi
source: content/S16-euclidean-geometry/05-parallelograms/index.md
source_hash: "536172ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kâğıda rastgele dört nokta çizin ve onları sırayla birleştirerek bir dörtgen yapın. Her kenarın orta noktasını işaretleyin ve dört orta noktayı sırayla birleştirin. @fig:pgm-opening iki deneme gösteriyor. Yeni dörtgen her seferinde bir paralelkenardır. Uzun ve ince bir dörtgen deneyin ya da içe doğru çöküntüsü olan bir dörtgen deneyin. Sonuç yine bir paralelkenardır.

::: figure fig:pgm-opening {fig=s16-pgm-opening width=0.83}
İki $ABCD$ dörtgeni ve kenarlarının orta noktalarından oluşan $PQRS$ dörtgenleri. (a) Dışbükey bir dörtgen. (b) $D$ köşesinde çöküntüsü olan bir dörtgen. İkisinde de $PQRS$ bir paralelkenara benziyor.
:::

Bir çizim bunun neden böyle olduğunu gösteremez ve her dörtgen için geçerli olduğunu da gösteremez. Bu yüzden bir ispata ihtiyacımız var. İspat kısadır ama henüz elimizde olmayan iki araç ister. Birincisi, bir dörtgenin ne zaman paralelkenar olduğunu söyleyen bir dizi testtir. İkincisi orta taban teoremidir: bir üçgenin iki kenarının orta noktalarını birleştiren doğru parçası üçüncü kenara paraleldir ve onun yarısı kadar uzundur. Bu bölüm iki aracı kurar ve sonucu @sec:pgm-intercepts kısmında ispatlar.

S7, paralelkenarı, dikdörtgeni, eşkenar dörtgeni ve kareyi tanıttı ve kenarlarını ve açılarını ölçtü. Burada bunların özelliklerini aksiyomlardan ispatlıyoruz ve her karşıtı sınıyoruz. Bazı karşıtlar doğru, bazıları yanlıştır ve bir ispat hangisinin hangisi olduğunu bilmelidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir paralelkenarın karşılıklı kenarlarının eşit, karşılıklı açılarının eşit ve köşegenlerinin birbirini ikiye böldüğünü ispatlamak;
2. bir dörtgenin paralelkenar olduğunu dört testten biriyle ispatlamak;
3. bir dikdörtgeni, bir eşkenar dörtgeni ve bir kareyi köşegenlerinden ayırt etmek ve yanlış olan her karşıt için bir karşı örnek vermek;
4. orta taban teoremini ve karşıtını ispatlamak ve bunları uzunlukları bulmak için kullanmak;
5. bir kesen üzerinde eşit parçalar ayıran paralel doğruların her kesen üzerinde eşit parçalar ayırdığını ispatlamak ve bunu bir doğru parçasını eşit parçalara bölmek için kullanmak;
6. bir dörtgenin kenarlarının orta noktalarının bir paralelkenar oluşturduğunu ispatlamak.

## Başlamadan önce

Bölüm 1'den düzlemin ayrılması ve açıölçer aksiyomlarına ihtiyacınız var (@def:prf-axiom-plane ve @def:prf-axiom-protractor). Bölüm 2'den KAK, AKA ve KKK kurallarına ihtiyacınız var. Bölüm 3'ten paralel doğrular için testlere (@thm:pll-alternate-parallel ve @cor:pll-corresponding-parallel) ve paralel doğruların eşit iç ters açılar oluşturduğu bilgisine (@thm:pll-parallel-alternate) ihtiyacınız var. Ayrıca Aksiyom 6'ya (@def:pll-axiom-parallel), dışbükey çokgenlere (@def:pll-convex) ve bir dörtgenin iç açıları toplamına (@thm:pll-polygon-sum) ihtiyacınız var. S7, Bölüm 3'ten özel dörtgenlerin adlarını bilmeniz gerekir.

::: note {for=teachers}
Bu bölüm karşıtlar hakkındadır. Bir paralelkenarın her özelliğinin, bir test olan bir karşıtı vardır. Bir dikdörtgenin ya da bir eşkenar dörtgenin her testinin de öğrencilerin resimlerden tahmin ettiği yanlış akrabaları vardır. @pit:pgm-false-converses karşı örnekleri toplar ve @exr:pgm-true-false bunları çalıştırır. İspatlar, doğruların hangi tarafta kaldığına da dikkat ister. Bir şekil paralelkenarın köşegenlerinin kesiştiğini gösterir ama bir ispat bunu göstermelidir ve @lem:pgm-diagonals bunu açıölçer aksiyomuyla yapar. Bir sınıf lemmayı kabul edip ispatını sonra okuyabilir. Orta taban teoreminin (@thm:pgm-midpoint) ispatı bölümün en uzun ispatıdır; tahtada iki sütunla yapmaya değer. Kısım 1 ve 2 iki derse, Kısım 3 bir derse, Kısım 4 bir derse ve Kısım 5 bir ya da iki derse sığar. Bölüm 6, benzer üçgenler teorisini başlatmak için eşit kesişim parçaları teoremini (@thm:pgm-equal-intercepts) kullanır.
:::
