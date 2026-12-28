---
title: Notlar
source: content/S16-euclidean-geometry/05-parallelograms/notes.md
source_hash: "00eb51f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid, *Elemanlar*'ın I. Kitabında paralelkenarın özelliklerini ispatlar. 33. önerme, iki eşit ve paralel doğru parçasının uçlarını birleştiren doğru parçalarının kendilerinin de eşit ve paralel olduğunu söyler. Bu, (d) koşulumuzdur. 34. önerme, paralelkenarın karşılıklı kenarlarının ve açılarının eşit olduğunu ve köşegenin, paralelkenarın alanını iki eşit parçaya ayırdığını söyler [@heath1908, Cilt 1]. Öklid paralelkenar için “paralelkenarsal alan” sözünü kullanır. Heath, 34. önermenin bu sözün ilk geçtiği yer olduğunu belirtir. Öklid köşegenlerin birbirini ortaladığını söylemez ve köşegenlerin kesiştiğini ispatlamaz. On dokuzuncu yüzyıldan önceki yazarların çoğu gibi, konuma ilişkin bu tür bilgileri şekilden almıştır.

Moritz Pasch, 1882'de konuma ilişkin bu bilgilerin gerek duyduğu aksiyomları ayrıntılı olarak inceleyen ilk kişiydi [@hilbert1902]. Onun aksiyomu, bir üçgene bir kenarından giren doğrunun üçgenden başka bir kenarından çıkması gerektiğini söyler. Hilbert bu aksiyomu *Geometrinin Temelleri* adlı kitabında kullandı [@hilbert1902]. Bir doğrunun iki tarafına ilişkin Aksiyom 3'ümüz Pasch aksiyomuna denktir ve @lem:pgm-diagonals bu aksiyomun verdiği sonuçlardan biridir.

Orta taban teoremi Öklid'de bu biçimde yoktur. Öklid'in alanlar ve oranlarla ispatladığı, bir üçgenin bir kenarına paralel doğruya ilişkin VI. Kitaptaki 2. önermeden hemen çıkar. Sonraki okul kitapları onu tek başına verir, çoğu kez bu bölümde kullanılan paralelkenarla ispatı ile birlikte. Pierre Varignon (1654-1722) Paris'te matematik öğretti ve mekanik üzerinde çalıştı. Orta noktalar paralelkenarına ilişkin teoremi, ölümünden sonra 1731'de basılan *Matematiğin Temelleri* (*Éléments de mathématique*) adlı kitabında yer aldı [@oconnor2007v]. Coxeter ve Greitzer onu orta taban teoremiyle birkaç satırda ispatlar ve dörtgenlere ilişkin başka sonuçlar için kullanır [@coxeter1967].

## Buradan nereye

Bölüm 6, bir üçgenin bir kenarına paralel bir doğrunun diğer iki kenarı aynı oranda böldüğünü ispatlamak için @thm:pgm-equal-intercepts teoremini kullanır. Bu, benzer üçgenler teorisini başlatır. Aynı bölüm orta taban teoremini genelleştirir: iki kenarı aynı $1 : k$ oranında bölen bir doğru üçüncü kenara paraleldir (ayrıca bakınız: @exr:pgm-third). Bir üçgenin, @exr:pgm-centroid alıştırmasına göre tek noktada kesişen kenarortayları, üçgenin diğer merkezleriyle birlikte Bölüm 9'da yeniden karşımıza çıkar. Bölüm 10, Öklid'in öbür iddiasını, yani köşegenin paralelkenarı eşit alanlı iki parçaya ayırdığını ispatlar ve paralelkenarın alanını bulur.

Bölüm 12'de $(x_1, y_1)$ noktasından $(x_2, y_2)$ noktasına giden doğru parçasının orta noktası $\left(\tfrac{x_1 + x_2}{2}, \tfrac{y_1 + y_2}{2}\right)$ olur. Bu formülle (c) koşulu ve Varignon teoremi kısa hesaplara dönüşür. S23'ün vektör dilinde, $A$'dan $B$'ye ve $D$'den $C$'ye giden vektörler eşitse $ABCD$ bir paralelkenardır. Orta taban teoremi, $M$'den $N$'ye giden vektörün $B$'den $C$'ye giden vektörün yarısı olduğunu söyler.

## Başka kitaplar

Kiselev [@kiselev2006], paralelkenarların özelliklerini ve koşullarını üçgenler ve yamuklar için orta taban teoremiyle ve birçok çizim problemiyle birlikte birkaç sayfada verir. Hadamard [@hadamard2008], özel dörtgenlere ilişkin daha zor problemler ekler. Jacobs [@jacobs2003], dörtgenlere ispatları iki sütunlu olarak vererek tam bir bölüm ayırır ve yanlış karşıtları özenle ele alır. Hiçbiri paralelkenarın köşegenlerinin kesiştiğini ispatlamaz.
