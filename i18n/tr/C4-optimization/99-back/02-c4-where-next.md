---
title: Bundan sonra nereye
source: content/C4-optimization/99-back/02-c4-where-next.md
source_hash: "f1a61a6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir kümenin ya da bir fonksiyonun dışbükey olduğunu ispatlayabilir, bir minimumun sağlaması gereken koşulları yazabilir, bir problemin dualini kurabilir ve çarpanlarını fiyat olarak okuyabilirsiniz. Bir doğrusal programı simpleks yöntemiyle çözebilir, problemin $L$ ve $\mu$ sabitlerine göre bir yöntem seçebilir ve fonksiyon dışbükey olmadığında bir yöntemin neyi garanti ettiğini söyleyebilirsiniz. Bu beceriler birkaç yol açar. Aşağıdaki C5, C7, C12, C17, C21, C22, C24 ve C3 kitaplarından yalnızca C3'ün tamamı ile C5'in bir kısmı yazılmıştır. Bu sayfa ötekilerin neyi ele alacağını söyler.

## C5 Veri Analizi

En küçük kareler, ridge regresyonu, lasso ve lojistik regresyon bu kitabın problemleridir ve Bölüm 6, 8, 10 ve 11'in yöntemleriyle çözülür. C5, bunların çözümlerinin veri hakkında ne söylediğini sorar: bir cezanın ağırlığı çapraz doğrulamayla nasıl seçilir ve iki model nasıl karşılaştırılır. Temel bileşenler, yani Bölüm 12'nin iyi huylu dışbükey olmayan problemi, bir veri tablosunun ana yönlerini bulan yönteme dönüşür. C5'in dönüm noktası olan Eckart, Young ve Mirsky teoremi, kesilmiş tekil değer ayrışımının tablonun neden en iyi özeti olduğunu söyler. C5, bu kitabın yanı sıra P2 İstatistik, C3 Sayısal Doğrusal Cebir ve D3 Çizge Teorisi'ni gerektirir.

## C7 Kombinatoryal Optimizasyon

Bölüm 5, değişkenleri herhangi bir gerçek değer alabilen doğrusal programları çözdü. Planlamanın birçok problemi tam sayı ister: bir güzergâh bir şehre uğrar ya da uğramaz, bir işçi bir iş alır ya da almaz. C7 bu problemleri inceleyecek: yollar, akışlar, eşlemeler, matroidler ve turlar. Bölüm 1'in çokyüzlülerinden, Bölüm 5'in dualitesinden ve Kısım 12.5'in gevşetmeyle elde edilen sınırlarından başlayacak. Bazı çokyüzlülerin yalnızca koordinatları tam sayı olan köşeleri olduğunu, böylece bir doğrusal programın problemi tam sayılarla çözdüğünü gösterecek. Gezgin satıcı problemi gibi zor problemlerde bir doğrusal ya da yarı tanımlı programın çözümünü yuvarlayacak. Dönüm noktası, uzunluğu en kısa turun en çok $3/2$ katı olan Christofides ve Serdyukov turu olacak. C7, bu kitabın yanı sıra D3 Çizge Teorisi ve D12 Algoritmalar'ı gerektirecek.

## C12 Makine Öğreniminin Matematiği

Bir modelin eğitimi, büyük bir örnek kümesi üzerindeki bir kaybın minimumudur ve Bölüm 11'in stokastik gradyan yöntemleriyle bulunur. C12, eğitim örneklerine uyan bir modelin yeni örnekleri de neden öngördüğünü soracak. Bu kitap bu soruya dokunmaz. C12, PAC öğreniminin temel teoremini ispatlayacak, Bölüm 4'ün destek vektör makinesini marjlı bir yöntem olarak ele alacak ve öğrenme için optimizasyon üzerine bir bölümde optimizasyona dönecek. C12, C5 Veri Analizi'nden ve kendisi de henüz yazılmamış olan P8 Yüksek Boyutlu Olasılık'tan yola çıkacak.

## C17 Dışbükey Analiz

Bölüm 1, 2, 4 ve 10 $\mathbb{R}^n$ içinde çalışır. C17 dışbükeyliği sonsuz boyutlu uzaylara taşıyacak ve Bölüm 1'in ayırma teoremleri orada Hahn ve Banach teoremi olacak. Bölüm 2'nin dışbükey eşleniği, Bölüm 4'ün Fenchel dualitesi ve Bölüm 10'un proksimal operatörleri orada genel biçimde, tam ispatlarla geri gelecek ve monoton operatörler bunları birleştirecek. Dönüm noktası Bölüm 9'u tamamlayacak: $\vartheta$ parametreli öz-uyumlu bir engel kullanan yol izleme yöntemi, $\varepsilon$ doğruluğuna $O(\sqrt{\vartheta} \log(\vartheta/\varepsilon))$ Newton adımında ulaşır. C17, bu kitabın yanı sıra N7 Fonksiyonel Analiz'i gerektirecek.

## Oyunlar, finans ve kontrol

C21 Oyun Teorisi, Bölüm 5'in doğrusal programların dualitesiyle ispatladığı von Neumann'ın minimaks teoremiyle başlayacak. Sonra çok oyunculu oyunların ve bütün ekonomilerin dengelerine geçecek. C22 Matematiksel Finans, sözleşmeleri arbitrajın yokluğuyla fiyatlayacak. Bu, Bölüm 1'deki Farkas lemması gibi bir alternatif teoremidir. Bölüm 3 ve 4'ün Markowitz portföyü için yaptığı gibi, portföyleri dualiteyle kuracak. C24 Kontrol Teorisi noktalar yerine eğriler üzerinde optimizasyon yapacak. Orada doğrusal kuadratik düzenleyici bir kuadratik problem olacak ve Pontryagin'in maksimum ilkesi, KKT koşullarının noktalar için oynadığı rolü eğriler için oynayacak. C21, P3 Olasılık Teorisi'ni; C22, P6 Stokastik Kalkülüs'ü; C24 ise N10 Dinamik Sistemler ve P4 Stokastik Süreçler'i bu kitabın yanı sıra gerektirecek. P4 ve P6 da henüz yazılmamıştır.

## Bu kitabın yanında

C3 Sayısal Doğrusal Cebir aynı yılın bir kitabıdır. Newton yönteminin ve bir iç nokta yönteminin her adımı, bir doğrusal denklem sistemini, çoğu kez pozitif tanımlı ya da eyer noktası sistemini, C3'ün ayrışımlarıyla çözer. C3'teki eşlenik gradyan sınırı ile Bölüm 7'deki Nesterov yönteminin hızı, $\kappa$ koşul sayısına aynı biçimde bağlıdır. İkisinde de adım sayısı $\kappa$ gibi değil, $\sqrt{\kappa}$ gibi büyür.

## Başka kitaplar

Bu kitabın arkasındaki klasik kitaplar şunlardır: Boyd ve Vandenberghe'nin dışbükey optimizasyon ders kitabı, Nocedal ve Wright'ın sayısal optimizasyon kitabı, Nesterov'un dışbükey optimizasyon dersleri ve Rockafellar'ın Convex Analysis kitabı. Dantzig'in doğrusal programlama kitabı simpleks yönteminin nasıl başladığını anlatır. Schrijver'in taşıma ve maksimum akış problemlerinin tarihi üzerine makalesi ise ondan önceki yıllara gider. Her bölümün notları, Hiriart-Urruty ve Lemaréchal'in, Polyak'ın ve Wright'ın kitapları gibi başka kitapların ve yöntemlerin ilk göründüğü makalelerin adını verir.
