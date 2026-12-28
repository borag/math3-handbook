---
title: "Dikdörtgenlerden herhangi bir çokgene alan"
source: content/S16-euclidean-geometry/10-area-of-polygons/index.md
source_hash: "f59c0b75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kenarları boyunca yapıştırılmış üç birim kare, alanı 3 olan L biçiminde bir şekil oluşturur. Kenarı $\sqrt3$ olan bir karenin alanı da 3 olmalıdır (@fig:ara-opening). Bu cümlede iki soru gizlidir. Birincisi, kenarı $\sqrt3$ olan bir karenin alanının 3 olması ne demektir? Ne bir birim kare ne de kenarı birimin bir kesri olan bir parçası bu karenin kenarı boyunca tam sayıda kez sığar, bu yüzden kareleri sayamayız. İkincisi, L'yi parçalara kesip bu parçaları yeniden dizerek kareyi oluşturabilir miyiz? Eşit alanlar bunun mümkün olduğunu düşündürür, ama bir düşünce ispat değildir.

::: figure fig:ara-opening {fig=s16-ara-opening width=0.6}
(a) Üç birim kare, alanı 3 olan bir L oluşturur. (b) Kenarı $\sqrt3 \approx 1.73$ olan bir kare. L, kareyi oluşturan parçalara kesilebilir mi?
:::

S3'te alanı kareleri sayarak ölçtünüz. S7'nin Bölüm 7'sinde ise parçaları keserek ve taşıyarak paralelkenarın, üçgenin ve yamuğun alanlarını buldunuz. Bu kitabın Bölüm 6 ve 7'si bu formülleri kullandı. Bu bölüm onları aksiyomlara dayandırır. Aksiyom 7 alanın dört özelliğini sıralar. Bu özelliklerden formülleri, paralel doğrular arasındaki üçgenler hakkındaki eski bilgileri ve yeni sonuçları ispatlarız. Sonunda ikinci soruyu cevaplarız. Alanları eşit olan iki çokgen her zaman aynı parçalara kesilebilir. Bu, Bolyai ve Gerwien teoremidir. Max Dehn'in 1900'de gösterdiği gibi bu teorem uzayda geçerli değildir [@oconnor2014d].

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. alanın aksiyomlarını söylemek ve dikdörtgenin alanının neden bir aksiyom olarak alındığını açıklamak;
2. paralelkenarın, üçgenin ve yamuğun alan formüllerini, benzer üçgenler kullanmadan aksiyomlardan ispatlamak;
3. aynı tabanlı ve aynı paraleller arasındaki üçgenlerin alanlarının eşit olduğunu ispatlamak ve bunun karşıtını kullanmak;
4. uzunluklar ve alanlarla ilgili sonuçları, örneğin bir kenarortayın üçgeni alanları eşit iki parçaya böldüğünü, alanlar yardımıyla ispatlamak;
5. herhangi bir çokgenin alanını onu üçgenlere keserek bulmak;
6. bir üçgeni, bir dikdörtgen oluşturan parçalara kesmek ve Bolyai ve Gerwien teoremini açıklamak.

## Başlamadan önce

Bu kitaptan eşlik kurallarına (@def:cgr-axiom-sas, @thm:cgr-asa, @thm:cgr-sss ve DHK kuralı, @thm:iso-rhs) ve bir noktanın bir doğruya uzaklığına (@def:iso-distance-to-line) ihtiyacınız var. Ayrıca paralelkenarın özelliklerine ve paralelkenar olma koşullarına (@thm:pgm-properties ve @thm:pgm-tests), paralel doğruların birbirinden her yerde eşit uzaklıkta olduğuna (@cor:pgm-parallel-segments) ve orta taban teoremine (@thm:pgm-midpoint) ihtiyacınız var. S7'nin Bölüm 7'sinden ispatsız kabul ettiğimiz alan formüllerine, S12'nin Bölüm 7'sinden de kareköklere ihtiyacınız var.

::: note {for=teachers}
Bölüm 6, temel orantı teoremini üçgenin alan formülüyle ispatladı, Bölüm 7 de bu formülü Öklid'in ve Garfield'in ispatlarında kullandı. İki bölüm de bu bölümün formülü, o bölümlere dayanmadan, alan aksiyomlarından ispatlayacağına söz verdi. Bu sözü sınıfta tutun. @sec:ara-formulas içindeki ispatlar yalnızca Bölüm 1 ile 5 arasını kullanır ve @sec:ara-same-base yalnızca bu ispatları kullanır. Bundan sonra benzer üçgenler ve Pisagor bağıntısı yeniden serbestçe kullanılabilir. Kısım 1 ve 2'nin her biri bir ders ister. Kısım 3 ve 4 bir derse sığar, Kısım 5 de öyle. @sec:ara-bolyai güçlü gruplar içindir: üçgenden dikdörtgene geçiş adımı herkes için güzel bir kâğıt kesme dersidir ve ispatın geri kalanı yazılmadan anlatılabilir.
:::
