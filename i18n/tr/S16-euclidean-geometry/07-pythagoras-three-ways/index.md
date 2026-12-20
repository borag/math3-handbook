---
title: Pisagor bağıntısının üç ispatı
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/index.md
source_hash: "04f15634"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ip alın ve üzerine eşit aralıklarla 12 düğüm atın. İpi bir halka hâline getirdiğinizde 12 eşit parçası olsun. İpi üç düğümden tutun, öyle ki üçgenin kenarları 3, 4 ve 5 parça olsun, sonra ipi gerin (@fig:pyt-opening). 3 ile 4 kenarları arasındaki açı bir dik açıdır. Yapı ustaları bugün de aynı yöntemi şerit metreyle kullanır. Bir duvar boyunca 3 m, öbür duvar boyunca 4 m işaretlerler. İki işaret 5 m aralıkta olduğunda duvarlar dik açıyla buluşur. Bu neden işe yarıyor? Ve neden 3, 4 ve 5 için işe yarıyor da 4, 5 ve 6 için yaramıyor?

::: figure fig:pyt-opening {fig=s16-pyt-opening width=0.6}
12 eşit parçalı bir ip halkası. Üç düğümden gerilerek kenarları 3, 4 ve 5 olan bir üçgen hâline getirilmiştir. 3 ile 4 kenarları arasındaki açı bir dik açıdır.
:::

Cevap, Pisagor bağıntısı ve onun karşıtıdır. S12, Bölüm 9'da bu bağıntıyla tanışmıştınız: bir dik üçgende hipotenüsün karesi, iki dik kenarın kareleri toplamına eşittir. Orada bağıntıyı kâğıttan karelerle denemiş ve bir ispat görmüştünüz. Bu bölüm bağıntıyı aksiyomlarımızdan üç yolla ispatlar. Birincisi, Bölüm 6'daki benzer üçgenleri kullanır. İkincisi, kareler ve alanlarla yapılan Öklid ispatıdır. Üçüncüsü, sonradan başkan olan bir Amerikalı kongre üyesine aittir ve bir yamuk kullanır. Sonra bölüm, ipin sırrını açıklayan karşıt teoremi ispatlar ve bağıntıyı uzaklıklara, özel üçgenlere ve kenarları doğal sayı olan üçgenlere uygular.

Neden bir teorem üç kez ispatlanır? Her ispat olgunun farklı bir nedenini gösterir ve her biri teorinin farklı bir parçasını kullanır. Benzer üçgenlerle yapılan ispat, bağıntının oranlarla ilgili bir olgu olduğunu gösterir. Alanlarla yapılan ispat, bağıntının düzlemin parçalarıyla ilgili bir olgu olduğunu gösterir. Üç ispat da sonraki bölümlerde farklı genellemelere götürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. Pisagor bağıntısını benzer üçgenlerle ispatlamak; bir dik üçgenin kenarları, yüksekliği ve hipotenüsün parçaları arasındaki bağıntıları kullanmak;
2. Öklid'in kareli ispatını ve Garfield'in yamuklu ispatını izlemek; her birinin alanla ilgili hangi olguları kullandığını söylemek;
3. bağıntının karşıtını ispatlamak; üç kenardan bir üçgenin dar açılı, dik ya da geniş açılı olduğuna karar vermek;
4. iki noktanın uzaklığını koordinatlarından bulmak;
5. açıları $45^\circ$, $45^\circ$, $90^\circ$ ve $30^\circ$, $60^\circ$, $90^\circ$ olan üçgenlerin kenarlarını bulmak; Öklid formülüyle Pisagor üçlüleri üretmek.

## Başlamadan önce

Bu kitaptan KAK ve KKK eşlik kurallarına (@def:cgr-axiom-sas ve @thm:cgr-sss), üçgenin iç açıları toplamına (@thm:pll-angle-sum) ve sonuçlarına (@cor:pll-angle-facts) ihtiyacınız var. Ayrıca eşkenar üçgenlerle ilgili olgulara (@cor:iso-equilateral), paralelkenarın özelliklerine (@thm:pgm-properties) ve AA benzerlik kuralına (@thm:smr-aa) ihtiyacınız var. S7, Bölüm 7'den dikdörtgenin, üçgenin ve yamuğun alanlarını bilmeniz gerekir. S10, Bölüm 11'den koordinatlı noktaları, S12, Bölüm 7, 8 ve 9'dan da karekökleri ve bir olgu olarak Pisagor bağıntısını bilmeniz gerekir.

::: note {for=teachers}
Üç ispat teorinin farklı parçalarına dayanır. @sec:pyt-similar içindeki ispat Bölüm 6'daki AA benzerlik kuralını kullanır ve temel orantı teoreminin ispatı dışında hiç alan gerektirmez. @sec:pyt-euclid içindeki Öklid ispatı ve @sec:pyt-garfield içindeki Garfield ispatı S7, Bölüm 7'deki alan formüllerini kullanır. Bölüm 10 bu formülleri alan aksiyomlarından ispatlar ve ispatları bu bölümü kullanmaz, bu yüzden sıra güvenlidir. Bunu derste söyleyin: öğrenciler bir ispatın, dayandığı olgular kadar sağlam olduğunu görmelidir. @sec:pyt-converse içindeki karşıt teorem, açılıştaki ipin ardındaki teoremdir ve @pit:prf-converse-used konusunu hatırlamak için iyi bir yerdir. Kısım 1 ve 4'ün her biri bir ders gerektirir. Öğrenciler Öklid ispatının şeklini önce cetvel ve gönyeyle çizerlerse Kısım 2 ve 3 tek derse sığar. Kısım 5 ve 6 tek derse sığar.
:::
