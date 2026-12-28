---
title: Eş üçgenler
source: content/S16-euclidean-geometry/02-congruent-triangles/index.md
source_hash: "87b0d75b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç tahta çubuğu uçlarından, eklemler dönebilecek biçimde, pimlerle birleştirin. Çerçeveyi istediğiniz gibi itip çekin: şeklini korur. Dört çubuğu aynı biçimde birleştirip bir kare yapın: kare, @fig:cgr-opening içindeki gibi hemen bir eşkenar dörtgene katlanır. Ustalar bunu iyi bilir. Vinçler, köprüler ve ahır çatıları üçgenlerden yapılır; dört çubuklu bir bahçe kapısına da çapraz bir beşinci çubuk gerekir.

::: figure fig:cgr-opening {fig=s16-cgr-opening width=0.83}
(a) Üç çubuktan oluşan üçgen şeklini korur. (b) Aynı uzunlukta dört çubuk bir kare yapar ve aynı dört çubuk birçok eşkenar dörtgen de yapar.
:::

Üçgen neden biçimini korur da dörtgen korumaz? Üç çubuk üç kenarı belirler. O hâlde soru şudur: üç kenar bütün üçgeni, yani açılarını da belirler mi? Bu bölümün cevabı “evet”tir ve bölüm bunu @sec:cgr-sss kısmında KKK teoremi olarak ispatlar. Bu yolda iki kural daha ispatlar: KAK ve AKA. Bu kurallar, bir üçgenin iyi seçilmiş üç elemanının öbür üç elemanı belirlediğini söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. iki üçgenin ne zaman eş olduğunu söylemek ve eşliği köşeleri eşleme sırasıyla yazarak ifade etmek;
2. KAK kuralının neden bir aksiyom olduğunu açıklamak ve onu ispatlarda kullanmak;
3. bir ikizkenar üçgenin taban açılarının eşit olduğunu ispatlamak;
4. AKA ve KKK kurallarını KAK kuralından ve Bölüm 1'in aksiyomlarından ispatlamak;
5. uzunluklar ve açılar hakkındaki önermeleri eş üçgenlerle, iki sütunlu ispatla ve cümlelerle ispatlamak;
6. KKA'nın bir eşlik kuralı olmadığını bir örnekle göstermek ve bir resme dayanan bir ispattaki hatayı bulmak.

## Başlamadan önce

Bölüm 1'den cetvel, düzlemin ayrılması ve açıölçer aksiyomlarına ve ters açılar teoremine ihtiyacınız var. S12 Geometri ve Dönüşümler kitabının Bölüm 5'inden eş şekiller fikrine ihtiyacınız var: düzlemin bir hareketi şekillerden birini öbürünün üzerine getiriyorsa iki şekil eştir. Bu bölüm, bu fikrin yerine yalnızca uzunlukları ve açıları kullanan bir tanım koyar.

::: note {for=teachers}
Bölüm tek bir aksiyoma dayanır: KAK (@def:cgr-axiom-sas). Öğrenciler aksiyomlardan işe yarar bir araca uzanan bütün zinciri görsün diye öbür bütün kurallar ondan ispatlanır. @sec:cgr-sss içindeki KKK ispatı üç durumdan oluşur. Sınıf ilk durumu birlikte yapabilir, diğerlerini okuyabilir. En sık görülen hata, köşeleri yanlış sırayla yazılmış bir eşliktir (@pit:cgr-letter-order). Çoğu alıştırmada olduğu gibi, sonuçtan önce eşlemeyi isteyin. İkinci hata, KKA'nın bir kural gibi kullanılmasıdır (@pit:cgr-ssa). @pit:cgr-all-isosceles, hatası resimde olan yanlış bir ispat gösterir. Bir ispatın hangi noktanın hangi noktalar arasında olduğunu şekilden okuyamayacağını gösterdiği için tam bir ders saatine değer. Kısım 1, 2 ve 3 iki derse, Kısım 4 ve 5 iki derse daha, Kısım 6 bir derse sığar.
:::
