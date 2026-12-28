---
title: Hangi ispat daha iyi? Geriye bakış
source: content/S16-euclidean-geometry/12-coordinate-proofs/06-cop-compare.md
source_hash: "5ef18645"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık düzlem geometrisinin bir teoremini ispatlamak için iki yolumuz var. Sentetik bir ispat şekille çalışır: eş üçgenler, benzer üçgenler, paralel doğrular ve çemberler. Analitik bir ispat ise şekli eksenlere yerleştirir ve hesap yapar. İkisi de aynı aksiyomlara dayanır, bu yüzden ikisi de doğru teoremler verir. Soru, verilen bir teorem için hangisinin daha kısa ve daha açık olduğudur.

## Koordinatların daha iyi araç olduğu durumlar

Orta noktalar, bir doğru üzerindeki oranlar, paralel doğrular, dik doğrular ve uzunluklarla ilgili teoremlerde koordinatlar çok işe yarar. Bu bilgiler kısa formüllere dönüşür: orta nokta bir ortalamadır, paralel doğruların eğimleri eşittir ve dik doğruların eğimlerinin çarpımı $-1$'dir. Orta taban teoreminin (@ex:cop-midpoint-theorem), Varignon teoreminin (@thm:cop-varignon) ve kenarortay teoreminin (@thm:cop-apollonius) ispatları birkaç satırdır.

Koordinatlar durumları da ortadan kaldırır. Sentetik bir ispat çoğu zaman noktaların bir doğru üzerindeki sırasına ya da bir doğrunun hangi tarafında olduklarına bağlıdır ve o zaman her durumu ayrı ayrı incelemek gerekir. Bölüm 9'daki Euler doğrusunun ispatı, $O$ bir kenarortay üzerindeyken ayrı bir akıl yürütme gerektirmişti. Bölüm 5'teki Varignon teoreminin ispatı ise yalnızca dışbükey dörtgenler içindi. Analitik ispatlar (@thm:cop-euler-line ve @thm:cop-varignon) bütün durumlar için aynı anda geçerlidir.

Koordinatlar bir yöntem verir ve bu yöntem her yeni problem için yeni bir fikir istemez. Diklik merkezini bulmak için Bölüm 9'daki büyük üçgene ihtiyaç duymadık; iki denklem yazdık ve onları çözdük.

## Sentetik ispatın daha iyi araç olduğu durumlar

Açılarla ilgili teoremlerde ise sentetik ispat çok işe yarar. Çevre açı teoremi (@thm:cir-inscribed), aynı yayı gören bütün çevre açıların eşit olduğunu söyler. Koordinatlarla bir açıyı yazmak zordur: bu kitapta yalnızca bir açının dik açı olup olmadığını söyleyebiliriz. Bölüm 8'deki sentetik ispat ikizkenar üçgenleri ve iç açılar toplamını kullanır ve kısadır.

Karekökler hesapları uzatır. Bir üçgenin iç teğet çemberinin merkezi açıortayların üzerindedir. Koordinatlarında kenar uzunlukları vardır ve bunlar kareköklü ifadelerdir (@exr:cop-incentre). Bölüm 9'daki @thm:ctr-incentre teoreminin ispatı yalnızca eş üçgenleri kullanır.

Sentetik bir ispat çoğu zaman bir teoremin neden doğru olduğunu gösterir. Bölüm 9'daki Euler doğrusunun ispatı, oranı 2 olan $GAH$ ve $GDO$ üçgenlerini gösterir ve bu, $GH = 2\,OG$ içindeki 2 sayısını açıklar. Analitik ispat 2 sayısının doğru olduğunu gösterir, ama cebir onun nereden geldiğini göstermez.

@pit:cop-special-position uyarısındaki kötü eksen seçimi, yöntemin bir riskidir. Sentetik ispatın da kendi riski vardır: yalnızca bir durumu gösteren bir şekil, örneğin teorem geniş açılı üçgenleri de kapsarken çizilmiş bir dar açılı üçgen.

::: remark rem:cop-both (İkisini de kullanın)
Birçok güzel ispat iki aracı da kullanır. Eksenleri sentetik bir fikirle seçerler; örneğin @sec:cop-centres kısmında $A$'dan inen yüksekliği $y$ ekseni yaparlar. Ya da bir bilgiyi hesapla bulur, sonra onun için kısa bir sentetik gerekçe ararlar. Koordinatlarla bulunan bir sonuç çoğu zaman sentetik ispatı akla getirir, bir şekil de çoğu zaman iyi eksenleri akla getirir.
:::

## Koordinatlar ve aksiyomlar

@sec:cop-axes kısmında, Bölüm 1 ile 3 arasındaki aksiyomlardan eksenler kurduk. Her noktaya bir sayı çifti düştü (@thm:cop-coordinates) ve iki noktanın uzaklığı uzaklık formülüyle (@eq:cop-distance) verilir. Yani aksiyomlarımızı sağlayan bir düzlem, uzaklığı uzaklık formülü olan, bütün gerçek sayı çiftlerinin kümesinin bir kopyasıdır.

Karşıtı da doğrudur. Noktalar olarak gerçek sayı çiftlerini, doğrular olarak $px + qy = r$ denklemlerinin çözüm kümelerini, uzaklık olarak da uzaklık formülünü alın. Burada yapmadığımız biraz işle, bu modelin bu kitaptaki sekiz aksiyomun hepsini sağladığı kontrol edilebilir. Hilbert, geometri için yazdığı aksiyomların, gerçek sayılar çelişki içermediği sürece birbiriyle çelişmediğini göstermek için böyle bir model kullandı [@hilbert1902]. Demek ki aksiyomlar, eksen seçimi bir yana bırakılırsa, tek bir düzlemi anlatır ve S10'daki koordinat düzlemi o düzlemdir.

## Geriye bakış

Bu kitap sekiz aksiyomla başladı. Bölüm 1 noktaları ve doğruları, cetveli, bir doğrunun iki tarafını ve açıölçeri verdi. Bölüm 2 KAK aksiyomunu ekledi ve AKA ile KKK kurallarını ispatladı. Bölüm 3 paralellik aksiyomunu ve onunla birlikte üçgenin iç açıları toplamını ekledi. Bunlardan yola çıkarak Bölüm 4 ikizkenar üçgenler, orta dikme ve üçgen eşitsizliği hakkındaki bilgileri, Bölüm 5 de paralelkenarın özelliklerini, koşullarını ve orta taban teoremini ispatladı.

Bölüm 6, benzerlik kurallarını ispatlamak için temel orantı teoremini kullandı; Bölüm 7 ise Pisagor bağıntısını üç yolla ispatladı ve uzaklık formülü bunun bir sonucu oldu. Bölüm 8 çemberler hakkındaki teoremleri ispatladı, Bölüm 9 üçgenin dört merkezini ve Euler doğrusunu buldu. Bölüm 10 alana kendi aksiyomunu verdi ve alan formüllerini ispatladı. Bölüm 11, iki çemberin kesiştiğini söyleyen aksiyomu ekledi ve cetvel ile pergelin hangi şekilleri çizebildiğini sordu. Bu bölüm aksiyomları koordinatlara çevirdi ve böylece bu kitabın geometrisini S14 ve S15'in cebirine bağladı.

Bu kitabın her teoremi, aksiyomlara kadar uzanan bir zincirin bir halkasıdır. Önceki ciltlerde ölçerek bulunan şekil bilgileri artık ispatlanmıştır.

## Fikirler buradan nereye gider

Koordinatlar sonraki ciltlerin temelidir. S17'de fonksiyonların grafikleri koordinat düzleminde çizilir. S23'te bir nokta orijinden çıkan bir oka dönüşür ve iki okun iç çarpımı, dik doğrular için açıları da ölçen kısa bir koşul verir. Bu, koordinatların açılardaki zayıflığına cevap verir. Analizde bir eğrinin teğeti, @sec:cop-circles kısmında çemberin teğetini bulduğumuz gibi, eğrinin denkleminden bulunur. Lineer cebirde boyut, yani eksen sayısı istenildiği kadar büyük olabilir.

::: check chk:cop-compare
1. Bu kitaptan, analitik ispatın daha iyi olduğunu düşündüğünüz bir teoremi ve sentetik ispatın daha iyi olduğunu düşündüğünüz bir teoremi söyleyin. Her biri için bir gerekçe verin.
2. Çevre açı teoremini bu bölümün araçlarıyla ispatlamak neden zordur?
3. Paralellik aksiyomunu hangi bölüm ekledi ve bu bölüm onu nerede kullandı?
:::
