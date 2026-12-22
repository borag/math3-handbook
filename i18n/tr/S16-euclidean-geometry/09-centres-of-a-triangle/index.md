---
title: "Üç doğru neden bir noktada kesişir? Üçgenin merkezleri"
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/index.md
source_hash: "56b247c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitabın ön sözü bir soru sormuştu. Kâğıttan bir üçgen kesin. Onu bir köşesinden, karşı kenar kendi üzerine düşecek biçimde katlayın. Açın ve aynı işlemi öbür iki köşede de yapın. Üç kat izi tek bir noktada kesişir (@fig:ctr-opening (a)). Geniş açılı, uzun ve ince bir üçgende kat izleri kâğıt üzerinde birbirine ulaşmaz. Masanın üzerine çizilen kat izi doğruları ise yine tek bir noktada kesişir (@fig:ctr-opening (b)).

::: figure fig:ctr-opening {fig=s16-ctr-opening width=0.87}
Kâğıttan bir üçgenin üç katı. Her kat bir köşeden geçer ve karşı kenara diktir. Noktalı doğru parçaları bir kenarı kâğıdın dışına uzatır. Her üçgende üç kat $H$ noktasında kesişir.
:::

Paralel olmayan iki doğru her zaman kesişir. Üç doğru ise genellikle kesişmez: ikisi kesişir, üçüncü doğru bu noktayı kaçırır. Demek ki katların arkasında bir neden var. Bir çizim, bir kurşun kalem çizgisinin kalınlığı kadar bir hata payıyla, noktayı tek bir üçgen için gösterebilir. Her üçgen için gösteremez.

Bir üçgenin bu türden dört noktası vardır ve her biri aynı türden bir soruyu cevaplar. Üç kenarın orta dikmeleri tek bir noktada kesişir, açıortaylar tek bir noktada kesişir, köşelerden karşı kenarların orta noktalarına giden doğrular da tek bir noktada kesişir. Kâğıdın katları dördüncü durumdur. Her ispat önceki bir bölümden bir teorem kullanır: Bölüm 4'teki geometrik yerleri, Bölüm 5'teki orta taban teoremini ve Bölüm 6'daki benzer üçgenleri. @sec:ctr-orthocentre kısmında katların sorusunu cevaplıyoruz, @sec:ctr-euler-line kısmında da dört noktadan üçünün her zaman bir doğru üzerinde olduğunu buluyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. üç doğrunun noktadaş olmasının ne demek olduğunu söylemek ve bunu, noktayı doğrulardan ikisi üzerinde bulup üçüncü doğru üzerinde kontrol ederek ispatlamak;
2. bir üçgenin orta dikmelerinin köşelerden geçen çemberin merkezinde kesiştiğini ispatlamak ve bu noktayı dar, dik ve geniş açılı üçgenler için bulmak;
3. açıortayların üç kenara teğet olan çemberin merkezinde kesiştiğini ispatlamak ve bu çemberin yarıçapını alandan bulmak;
4. kenarortayların, her birini $2 : 1$ oranında bölen bir noktada kesiştiğini ispatlamak;
5. yüksekliklerin tek bir noktada kesiştiğini ispatlamak ve ön sözdeki kâğıt katlarını açıklamak;
6. çevrel çemberin merkezinin, ağırlık merkezinin ve diklik merkezinin Euler doğrusu üzerinde olduğunu ve $GH = 2\,OG$ olduğunu ispatlamak.

## Başlamadan önce

Bölüm 1'den Pasch teoremine (@exr:prf-pasch) ve bir doğrunun iki tarafına (@lem:prf-ray-one-side) ihtiyacınız var. Bölüm 3'ten paralellik aksiyomuna (@def:pll-axiom-parallel) ve onun paralel ve dik doğrularla ilgili sonuçlarına ihtiyacınız var. Bölüm 4'ten orta dikme teoremine (@thm:iso-perp-bisector), açıortay teoremine (@thm:iso-angle-bisector) ve bir doğruya en kısa uzaklığa (@thm:iso-shortest) ihtiyacınız var. Bölüm 5'ten orta taban teoremine (@thm:pgm-midpoint) ve paralelkenarın özelliklerine (@thm:pgm-properties), Bölüm 6'dan da benzer üçgenler için AA ve KAK kurallarına (@thm:smr-aa ve @thm:smr-sas) ihtiyacınız var.

::: note {for=teachers}
Bölümün tek bir yöntemi vardır ve bu yöntem @rem:ctr-method içinde belirtilmiştir: noktayı doğrulardan ikisi üzerinde bulun ve üçüncü doğruyu tanımlayan özelliğe sahip olduğunu gösterin. Dört ana teoremin her biri bu yöntemi kullanır. İspatlar kısadır, çünkü işi Bölüm 4, 5 ve 6 yaptı. @sec:ctr-concurrent, bir üçgenin içinde kesişen doğrularla ilgili iki lemma ekler. Bu lemmalar, çoğu okul kitabının açık bıraktığı bir boşluğu kapatır, ama bir sınıf onları kabul edip ispatlara sonra dönebilir. İç teğet çemberin merkezinin ispatı, Bölüm 4'te söz verildiği gibi, @thm:iso-angle-bisector (b) içindeki dikme ayaklarıyla ilgili koşulu kontrol eder. Daha büyük bir üçgenle yapılan diklik merkezi ispatı (@thm:ctr-orthocentre) çoğu öğrencinin hoşuna gider; onlardan önce sonucu doğrudan ispatlamayı denemelerini istemeye değer. Açılış için kâğıt, makas ve gönye yeterlidir ve bir sınıf dört tür doğrunun hepsini katlayabilir (@exr:ctr-folds). Kısım 1 ve 2 birer derse, Kısım 3, 4 ve 5 birer derse, Kısım 6 da ek konu olarak dokuz nokta çemberiyle birlikte bir derse sığar.
:::
