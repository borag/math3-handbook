---
title: Notlar
source: content/A1-linear-algebra/14-data-pca/notes.md
source_hash: "e8c78876"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Karl Pearson, @sec:best-subspace kısmındaki problemi 1901'de, uzaydaki noktalara en iyi uyan doğrular ve düzlemler üzerine yazdığı bir makalede ortaya koydu [@pearson1901]. Kendi çağının regresyon doğrularının aksine, bütün koordinatlara aynı davranan bir doğru istiyordu. Bu doğruyu, noktaların ikinci momentlerinden kurulan elipsoidin eksenleri yoluyla buldu. Otuz yıl sonra okul sınavlarının puanları üzerinde çalışan Harold Hotelling, birçok değişkenin, bu değişkenlerin varyansının büyük bölümünü taşıyan bileşimlerini aradı [@hotelling1933]. Bunlara temel bileşen adını verdi, korelasyon matrisiyle çalıştı ve onları hesaplamak için @sec:power-method kısmındaki kuvvet yöntemine yakın yinelemeli bir yöntem verdi. En yakın alt uzay ve en büyük varyans problemlerinin cevabı aynıdır; @eq:pca-distance bunu gösterir.

1936'da, Psychometrika dergisinin ilk cildinde Carl Eckart ve Gale Young, kesilmiş SVD'nin daha düşük rankta en iyi yaklaşım olduğunu ispatladı [@eckart1936]. Amaçları Hotelling'inkiyle aynıydı: bir sınav puanları tablosunu birkaç etkenle açıklamak. Aynı yıl Fisher, Edgar Anderson'ın iris ölçümlerini [@anderson1935] diskriminant analizi üzerine bir makalede [@fisher1936] yayımladı. Orada temel bileşenleri kullanmadı; en iyi ayıran bileşimi bulmak için tür etiketlerini kullandı. Bu tablo istatistikte ve makine öğrenmesinde en çok kullanılan veri kümelerinden biri oldu ve elektronik kopyalarına sızan küçük hatalar [@bezdek1999] içinde kayıtlıdır.

PCA bilgisayarla birlikte yayıldı. 1970'lerden beri merkezlenmiş verinin kararlı bir biçimde hesaplanan SVD'si standart yol olmuştur. 1991'de Matthew Turk ve Alex Pentland, her piksel için bir özellik alarak PCA'yı yüz resimlerine uyguladı ve insanları tanımak için ilk skorları kullandı [@turk1991]. Resim olarak çizilen temel doğrultuları, @exr:pca-eigenfaces içindeki özyüzlerdir.

## Buradan nereye

PCA'nın istatistiği olasılık ve istatistik ciltlerine aittir. Orada veri, bir rastgele vektörden alınmış bir örneklemdir, $S$ onun kovaryans matrisini kestirir ve soru, hesaplanan doğrultuların gerçek doğrultulardan ne kadar uzak olduğuna dönüşür. @def:sample-covariance içindeki $1/(N - 1)$ çarpanının gerekçesi orada ortaya çıkar.

Sayısal doğrusal cebir cildi, büyük veri matrislerinin SVD'sini ele alır. Golub ve Kahan'ın yöntemini, seyrek matrisler için yöntemleri ve yalnızca ilk $k$ doğrultuyu hesaplayan, Bölüm 13'teki rastgele yöntemleri verir. Makine öğrenmesinin birçok yöntemi PCA'dan başlar ya da onun bir parçasını değiştirir. Çekirdek PCA, örneklerin iç çarpımlarını başka bir fonksiyonla değiştirir ve böylece @fig:pca-fails içindeki eğri yapının bir kısmını bulur. Temel bileşen takibi (principal component pursuit), aynı resimdeki aykırı değerlere karşı, veriyi düşük rankta bir matrise ve birkaç büyük hataya ayırır. Psikolojiden gelen bir akrabası olan faktör analizi, her özelliğe ayrı bir hata ekler.

## Başka kitaplar

Standart monografi Jolliffe'in kitabıdır [@jolliffe2002]. İlk bölümleri temel bileşenlerin özelliklerini verir, sonraki bölümler $k$ seçimini, aykırı değerleri ve birçok uygulamayı ele alır. Jolliffe ve Cadima, ücretsiz okunabilen kısa bir derleme yazdı [@jolliffe2016]. Strang, PCA'yı ve SVD'yi birlikte, çevrelerindeki veri bilimi doğrusal cebiriyle sunar [@strang2019].
