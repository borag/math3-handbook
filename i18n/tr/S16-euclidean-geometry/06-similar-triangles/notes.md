---
title: Notlar
source: content/S16-euclidean-geometry/06-similar-triangles/notes.md
source_hash: "3835fef4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Miletli Tales, milattan yaklaşık 600 yıl önce yaşadı ve Yunanlılar onu ilk matematikçileri saydı. Yazdıklarından hiçbiri günümüze ulaşmadı [@oconnor1999ts]. Piramit hikâyesi çok daha sonraki yazarlardan gelir. Diogenes Laertios, Tales'in piramitleri, bir insanın gölgesinin kendi boyuna eşit olduğu saatte gölgelerinden ölçtüğünü aktarır. Plutarkhos, herhangi bir saatte bir çubukla yapılan ölçümü anlatır; bu ölçüm bu bölümdeki eşit oranları gerektirir [@heath1921v1]. Almancada temel orantı teoremine “ışınlar teoremi” (Strahlensatz) denir; Fransa'da ve Türkiye'de ise teorem Tales'in adını taşır [@mathlog2018].

Benzer üçgenler teorisi, Öklid'in *Elemanlar* adlı eserinin VI. Kitabıdır [@heath1908]. İlk önermesi @lem:smr-same-height ile aynıdır: yükseklikleri eşit olan üçgenlerin alanlarının oranı, tabanlarının oranına eşittir. İkinci önerme temel orantı teoremi ve karşıtıdır; @sec:smr-intercept kısmındaki gibi alanlarla ispatlanır [@joyce1996vi2]. Üçüncüsü açıortay teoremi, dördüncüsü AA kuralı [@joyce1996vi4], beşincisi KKK, altıncısı KAK kuralıdır. 19. önerme, benzer üçgenlerin alanlarının birbirine kenarlarının “ikilenmiş oranı” kadar olduğunu söyler. Bu, @thm:smr-area-ratio içindeki $k^2$ oranıdır.

Öklid bunu ancak oranlar teorisi olan V. Kitaptan sonra yapabildi [@joyce1996v]. Yunanlılar, bir karenin köşegeni ile kenarının ortak ölçüsü olmadığını bulmuştu: hiçbir parça ikisine de tam sayıda kez sığmaz. Yani iki uzunluğun oranı, iki doğal sayının oranı olmak zorunda değildir. Platon zamanında öğrenci olan Knidoslu Eudoksos [@oconnor1999eu], iki oranın ne zaman eşit olduğunu, onları doğal sayıların bütün oranlarıyla karşılaştırarak tanımladı. Bu, @rem:smr-not-fractions içindeki sıkıştırmadır. 2000 yıldan fazla sonra Richard Dedekind aynı fikri gerçek sayıları tanımlamak için kullandı [@oconnor1998de].

John Wallis 1663'te, her üçgen için istenen büyüklükte benzer bir üçgen bulunduğu varsayılırsa paralellik aksiyomunun çıktığını gösterdi [@oconnor1996ne]. Bölüm 3'ün notlarında anlatılan Lobaçevski ve Bolyai geometrisinde eş olanlar dışında benzer üçgen yoktur: orada üç açı bir üçgenin büyüklüğünü belirler.

Hilbert, aksiyomları için sıkıştırmaya da gerçek sayılara da ihtiyaç duymayan bir orantı teorisi kurdu. Bunda Pascal'ın iki doğru üzerindeki altı nokta hakkındaki teoremini kullandı [@hilbert1902]. Birkhoff ters yönde gitti. Aksiyomları gerçek sayıları cetvel ve açıölçer yoluyla içerir ve benzer üçgenler için KAK kuralını dört aksiyomundan biri olarak aldı [@birkhoff1932]. Bizim 1'den 6'ya kadar aksiyomlarımız ikisinin arasında durur: gerçek sayıları Birkhoff gibi cetvelden alırız ve benzer üçgenler için KAK kuralını paralellik aksiyomundan ispatlarız.

## Buradan nereye

Bölüm 7, @ex:smr-altitude içindeki iki eşitliği toplar ve Pisagor bağıntısını ispatlar. Bölüm 8, benzer üçgenleri kesişen kirişler ve kesenler için kullanır: parçalarının çarpımları eşittir. Bölüm 9, bir üçgenin kenarortaylarının her birini $2 : 1$ oranında bölen bir noktada kesiştiğini, orta taban ve bir çift benzer üçgenle gösterir. Bölüm 12 düzleme koordinatlar koyar. Orada orijinden $k$ çarpanıyla yapılan büyütme, $(x, y) \mapsto (kx, ky)$ dönüşümüdür.

S19'da bir dik üçgenin kenarlarının oranları, bir açının sinüsü, kosinüsü ve tanjantı olur. Bu oranlar yalnızca açıya bağlıdır, üçgenin büyüklüğüne bağlı değildir, çünkü eşit bir dar açısı olan iki dik üçgen @thm:smr-aa gereği benzerdir. Haritalar ve planlar, yani S9, Bölüm 10'daki ölçekli çizimler de aynı teoremlere dayanır.

## Başka kitaplar

Kiselev [@kiselev2006], temel orantı teoremini önce kesirler için, sonra bir limitle ispatlar. Bu, @rem:smr-not-fractions içindeki sıradır. Kitapta benzer çokgenler üzerine bir kısım da vardır. Jacobs [@jacobs2003], gölgeler, aynalar ve haritalarla ölçüm yapmaya dair pek çok problem verir. Hadamard [@hadamard2008] orantıyı özenle işler ve açıortay teoremi ile verilen bir oranda bölmeler üzerine zor alıştırmalar içerir. Rusczyk [@rusczyk2006], @exr:smr-poles ve @exr:smr-square-in-triangle tarzında, benzer üçgenlerle yarışma problemlerinden oluşan bir bölüm içerir.
