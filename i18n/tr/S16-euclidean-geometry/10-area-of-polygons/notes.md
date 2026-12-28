---
title: Notlar
source: content/S16-euclidean-geometry/10-area-of-polygons/notes.md
source_hash: "9b44bb74"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid bir alana hiçbir zaman sayı vermedi. *Elemanlar*'ın I. Kitabında iki şekil, aynı büyüklükte olduklarında “eşit”tir ve bu eşitlik için koyduğu kurallar Aksiyom 7 (b) ve (c)'ye yakındır [@heath1908]. Eş şekiller eşittir, eşitlere eşitler eklenirse sonuçlar eşittir, eşitlerden eşitler çıkarılırsa sonuçlar eşittir. I. Kitabın 35'ten 41'e kadar olan önermeleri, @sec:ara-formulas ve @sec:ara-same-base içindeki teoremlerdir ve bu dille yazılmıştır. Aynı tabanlı ve aynı paralellerin arasındaki paralelkenarlar eşittir. Aynı tabanlı ve aynı paralellerin arasındaki üçgenler eşittir. Bir üçgen, aynı tabanlı ve aynı paralellerin arasındaki bir paralelkenarın yarısıdır [@joyce1996c]. 42'den 45'e kadar olan önermeler, verilen bir çokgene eşit bir paralelkenar çizer ve II. Kitabın 14. önermesi ona eşit bir kare çizer. Bu, bir çokgenden bir kareye giden adımdır ve @sec:ara-bolyai bu adımı parçalarla yapar.

Öklid, 35. önermenin ispatında çıkarma kullanır: eşit iki şekilden ortak bir parçayı çıkarır [@joyce1996i35]. 37. önerme bundan çıkar [@joyce1996i37]. @thm:ara-parallelogram ispatı da budur, ancak orada ortak bir üçgeni çıkarmak yerine ekledik. Bu ispat iki şeklin alanlarının eşit olduğunu gösterir ama birinin parçalara kesilip öbürünü oluşturabileceğini göstermez. Hilbert bu farkı *Geometrinin Temelleri* adlı kitabında özenle inceledi [@hilbert1902]. Eş parçalara kesilebilen şekillere eş parçalanabilir dedi. Her ikisine de eş parçalar eklenerek eş parçalanabilir hâle getirilebilen şekillere ise “içerik bakımından eşit” dedi. Düzlemde, bizim aksiyomlarımızla bu iki fikir örtüşür ve bu, Bolyai ile Gerwien'in teoremidir. Hilbert ayrıca, bir kesimin üçgenleri üzerinden alınan “tabanın yarısı çarpı yükseklik” toplamının kesime bağlı olmadığını da ispatladı. Böylece bir alan fonksiyonunun var olduğu görülür.

@sec:ara-bolyai içindeki soru, onu 1807'de soran William Wallace'a kadar uzanır ve ilk ispatı 1814'te John Lowry verdi [@ciesielska2018]. Bölüm 3'ün notlarındaki János Bolyai'nin babası Farkas Bolyai, 1832'de bir ispat yayımladı [@oconnor2004b] ve Paul Gerwien 1833'te bir başkasını yayımladı [@gerwien1833]. Hilbert'in 1900 tarihli konuşması aynı soruyu uzayda, üçüncü problemi olarak sordu [@hilbert1902b] ve Max Dehn onu hemen cevapladı [@oconnor2014d; @dehn1901]. Dehn'in değişmezi, bir cismin ayrıtlarının uzunluklarını ve yüzleri arasındaki açıları kullanır. 1965'te Jean-Pierre Sydler, hacimleri ve Dehn değişmezleri aynı olan iki cismin eş parçalanabilir olduğunu ispatladı [@sydler1965].

Bizimkine benzer alan aksiyomları, yani her çokgensel bölge için bir sayı veren ve dikdörtgen formülünü aksiyom olarak alan aksiyomlar, 1960'ların Amerika Birleşik Devletleri'ndeki okul geometrisi derslerinden gelir [@smsg1961]. Kiselev [@kiselev2006], dikdörtgen formülünü @rem:ara-rectangle-axiom içindeki gibi bir sıkıştırmayla ispatlar ve öbür formülleri ondan çıkarır. Jacobs [@jacobs2003], bizim yaptığımız gibi alanın özelliklerini postülat olarak alır. Hadamard [@hadamard2008], alanı aynı sırayla ele alır ve pek çok problem ekler.

## Buradan nereye

Bölüm 11, bir cetvel ve bir pergelle hangi uzunlukların çizilebileceğini sorar. Öklid'in bir çokgene eşit bir kare çizimi bir cevaptır: karenin kenarı çizilebilir bir uzunluktur. Daire ise başka bir konudur. Hiçbir sonlu kesim bir daireyi kareye çeviremez ve sonraki bir ciltte $\pi$'nin çizilebilir bir sayı olmadığının ispatıyla karşılaşacaksınız. Bu yüzden cetvel ve pergelle yapılan hiçbir çizim, verilen bir dairenin alanına sahip bir kare vermez.

Bölüm 12, alanları koordinatlarla hesaplar. @exr:ara-shoelace içindeki formül, köşelerinin koordinatlarından herhangi bir çokgenin alanı olur. S23'te $x_1 y_2 - x_2 y_1$ sayısı bir $2 \times 2$ matrisin determinantıdır ve birim karenin bir doğrusal dönüşüm altındaki görüntüsünün alanı, determinantın mutlak değeridir. Kenarları eğri olan bölgeler için alan, bir limit gerektirir. @rem:ara-rectangle-axiom içindeki sıkıştırma, yani bir bölgenin içinde ve dışında kalan dikdörtgenlerle yapılan yaklaşım, analizde integralin başlangıcıdır.
