---
title: "Buradan nereye"
source: content/D5-coding-theory/99-back/02-d5-where-next.md
source_hash: "2f0520b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık doğrusal bir kod kurabilir, uzaklığını bulabilir ve onu sendromlarla çözebilir, onun sınırlara ne kadar yaklaştığını söyleyebilirsiniz. Devirli bir kodu bir ideal olarak ele alabilir ve bir Reed-Solomon kodunu, kökleri hataları işaretleyen polinomu bularak, uzaklığının yarısına kadar çözebilirsiniz. Bir dual kodun ağırlıklarını MacWilliams özdeşliğiyle hesaplayabilir ve bir kodun kelimelerinde tasarımlar bulabilirsiniz. Bir genişletici kodu doğrusal zamanda çözebilirsiniz. Guruswami ve Sudan'ın, uzaklığın yarısının ötesine geçen ve kısa bir liste döndüren algoritmasının ispatını okudunuz. Bu beceriler birkaç yol açar.

## P19 Modern Kodlama Teorisi

Bölüm 1, ikili simetrik kanal için iyi kodların var olduğunu ispatladı, ama ispatı onları rastgele seçti. P19, uygulamada sınıra yaklaşan kodlar kurar. Bölüm 12'nin seyrek denetimli kodlarını, olasılıkları çizgenin ayrıtları boyunca ileten ve inanç yayılımı denen bir çözücüyle ele alır. Kısım 13.8'in andığı katlanmış Reed-Solomon kodlarını ve birkaç sembolden okunabilen ya da test edilebilen kodları işler. Dönüm noktası, Arıkan'ın (2009), kutupsal kodların her ikili simetrik belleksiz kanalın kapasitesine ulaştığını söyleyen teoremidir. P5 Bilgi Teorisi de gerekir.

## D16 Sözderastgelelik

Bölüm 12 genişletici çizgeleri kullandı, Bölüm 13 bir listeye çözdü. D16, genişleticilerin, listeyle çözülebilir kodların, rastgelelik çıkarıcılarının ve sözderastgele üreteçlerin, dört biçimde görülen bir tek nesne türü olduğunu gösterir. Trevisan'ın kuruluşuyla kodlardan çıkarıcılar ve zikzak çarpımıyla açık genişleticiler kurar. Dönüm noktası Reingold'un teoremidir (2008): yönsüz bir çizgenin iki köşesinin bağlantılı olup olmadığı, logaritmik bellekle ve hiç rastgele bit kullanmadan test edilebilir. D14 Hesaplama Karmaşıklığı da gerekir.

## D19 Tasarımlar ve Ayrışımlar

Bölüm 11, Golay kodunda $S(5, 8, 24)$ Steiner sistemini buldu. Cebirden gelen böyle küçük tasarımlar seyrektir ve kodlar, parametrelerin her seçimi için bir tasarım vermez. D19, bir tasarımın ne zaman var olduğunu sorar ve bunu rastgele seçimle ve soğurmayla yanıtlar. Sonlu geometrileri, fark kümelerini, Latin karelerini ve çizgelerin ayrışımlarını ele alır. Dönüm noktası, Keevash'ın 2014'te ispatladığı, tasarımların varlığıdır: büyüklüğü bölünebilme koşullarını sağlayan yeterince büyük her küme bir Steiner sistemi taşır. D7 Ekstremal Kombinatorik de gerekir.

## C38 Kuantum Hesaplama

Kısım 2.4, dual kodlarının içinde kalan kodları inceledi. Bir kuantum bilgisayarının, veriyi okumadan hataları düzelten kodlara ihtiyacı vardır ve her biri ötekinin dualini içeren klasik kod çiftleri böyle kodlar verir. C38 kübitleri, Shor ve Grover algoritmalarını ve kuantum hata düzeltmeyi ele alır. Dönüm noktası, seyrek denetimli iyi kuantum kodlarının varlığıdır; bunu Panteleev ile Kalachev ve Leverrier ile Zémor (2022) ispatladı. C14 ve D14 de gerekir.

## D22 ve D25

Sonraki iki cilt D16'dan yola çıkar. D22 Spektral Çizge Teorisi ve Genişleticiler, Kısım 12.6'nın özdeğerlerine döner. Özdeğerleri olabildiğince küçük olan çizgeler kurar ve Kadison-Singer probleminin Marcus, Spielman ve Srivastava'nın bulduğu çözümüyle biter. D25 Olasılıksal Olarak Denetlenebilir İspatlar, bir ispatı bir kodun kelimesi olarak yazar; böylece birkaç sembol okuyan bir doğrulayıcı bir hatayı iyi bir olasılıkla yakalar. Bölüm 9'un Hadamard ve Reed-Muller kodlarını kullanır. D9 Boole Fonksiyonları da gerekir.

## Bu kitapla birlikte

P5 Bilgi Teorisi entropiyi ve kanal kapasitesini ele alır ve Shannon teoremini her ayrık belleksiz kanal için ispatlar; Bölüm 1 onu bir kanal için ispatladı. D4 Olasılıksal Yöntem, Gilbert ve Varshamov sınırını rastgele bir koddan kelimeler silerek ispatlar; Bölüm 4 ise kelimeleri birer birer seçti. G2 Klasik Geometri sonlu projektif düzlemleri ele alır; Bölüm 3 ve 11 bunlarla Hamming kodunun yedi üçlüsü olarak karşılaştı. T1 Temel Sayı Teorisi karesel karşılıklılık yasasını ispatlar. Bu yasa, bir $q$ asalının bir $p$ asalı modülünde ne zaman kare olduğuna karar verir; Kısım 6.6 bu soruyu $q = 2$ için yanıtladı. A8 Sonlu Grupların Temsilleri her sonlu grubun karakterlerini ele alır; Bölüm 10 bir cismin toplamsal grubunun karakterlerini kullandı.

## Kitaplar

MacWilliams ve Sloane'un The Theory of Error-Correcting Codes kitabı, tabloları ve uzun sonuç listeleriyle Bölüm 3-11 için standart başvuru kitabıdır [@macwilliams1977]. Roth'un Introduction to Coding Theory kitabı, Reed-Solomon kodlarını, onların çözücülerini ve listeyle çözmeyi ele alışında bu kitaba en yakın olandır [@roth2006]. Huffman ve Pless'in Fundamentals of Error-Correcting Codes kitabı, doğrusal kodları, öz-dual kodları ve tasarımları, birçok alıştırmayla, tam olarak ele alır [@huffmanpless2003].
