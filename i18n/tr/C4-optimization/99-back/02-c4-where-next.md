---
title: Bundan sonra nereye
source: content/C4-optimization/99-back/02-c4-where-next.md
source_hash: "94118afe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir kümenin ya da bir fonksiyonun dışbükey olduğunu ispatlayabilir, dışbükey kümeleri hiperdüzlemlerle ayırabilir ve bir minimumun, kısıtlı ya da kısıtsız, sağlaması gereken koşulları yazabilirsiniz. Bir problemin dualini kurabilir, Slater koşulu altında güçlü dualiteyi ispatlayabilir ve çarpanları fiyat olarak okuyabilirsiniz. Bir doğrusal programı simpleks yöntemiyle çözebilir ve dualini son tablodan okuyabilirsiniz. Gradyan inişi, Nesterov yöntemi, Newton yöntemi ve BFGS arasında seçimi problemin $L$ ve $\mu$ sabitlerine göre yapabilirsiniz. Bir iç nokta yönteminin merkezi yolunu izleyebilir ve pürüzsüz olmayan bir problemi proksimal adımlara bölebilirsiniz. Çok sayıda terimin toplamı üzerinde stokastik gradyan inişi çalıştırabilir ve fonksiyon dışbükey olmadığında bunun neyi garanti ettiğini söyleyebilirsiniz. Bu beceriler birkaç yol açar.

## C5 Veri Analizi

En küçük kareler, ridge regresyonu, lasso ve lojistik regresyon bu kitabın problemleridir ve Bölüm 6, 8, 10 ve 11'in yöntemleriyle çözülür. C5, bunların çözümlerinin veri hakkında ne söylediğini sorar: bir cezanın ağırlığı çapraz doğrulamayla nasıl seçilir ve iki model nasıl karşılaştırılır. Temel bileşenler, yani Bölüm 12'nin zararsız dışbükey olmayan problemi, bir veri tablosunun ana yönlerini bulan yönteme dönüşür. C5'in dönüm noktası olan Eckart, Young ve Mirsky teoremi, kesilmiş tekil değer ayrışımının tablonun neden en iyi özeti olduğunu söyler. C5, bu kitabın yanı sıra P2 İstatistik, C3 Sayısal Doğrusal Cebir ve D3 Çizge Teorisi'ni gerektirir.

## C7 Kombinatoryal Optimizasyon

Bölüm 5, değişkenleri herhangi bir gerçek değer alabilen doğrusal programları çözdü. Planlamanın birçok problemi tam sayı ister: bir güzergâh bir şehre uğrar ya da uğramaz, bir işçi bir iş alır ya da almaz. C7 bu problemleri inceler: yollar, akışlar, eşlemeler, matroidler ve turlar. Bölüm 1'in çokyüzlülerinden ve Bölüm 5'in dualitesinden başlar. Bazı çokyüzlülerin yalnızca koordinatları tam sayı olan köşeleri olduğunu, böylece bir doğrusal programın problemi tam sayılarla çözdüğünü gösterir. Gezgin satıcı problemi gibi zor problemlerde bir doğrusal ya da yarı tanımlı programın çözümünü yuvarlar. Dönüm noktası, en kısa turdan en çok $3/2$ kat uzun olan Christofides ve Serdyukov turudur. C7, bu kitabın yanı sıra D3 Çizge Teorisi ve D12 Algoritmalar'ı gerektirir.

## C12 Makine Öğreniminin Matematiği

Bir modelin eğitimi, büyük bir örnek kümesi üzerindeki bir kaybın minimumudur ve Bölüm 11'in stokastik gradyan yöntemleriyle bulunur. C12, eğitim örneklerine uyan bir modelin yeni örnekleri de neden öngördüğünü sorar. Bu kitap bu soruya dokunmaz. PAC öğreniminin temel teoremini ispatlar, Bölüm 4'ün destek vektör makinesini marjlı bir yöntem olarak ele alır ve öğrenme için optimizasyon üzerine bir bölümde optimizasyona döner. C12, C5 Veri Analizi ve P8 Yüksek Boyutlu Olasılık ile başlar.

## C17 Dışbükey Analiz

Bölüm 1, 2, 4 ve 10 $\mathbb{R}^n$ içinde çalışır. C17 dışbükeyliği sonsuz boyutlu uzaylara taşır ve Bölüm 1'in ayırma teoremleri orada Hahn ve Banach teoremi olur. Bölüm 2'nin dışbükey eşleniği, Bölüm 4'ün Fenchel dualitesi ve Bölüm 10'un proksimal operatörleri orada genel biçimde, tam ispatlarla geri gelir ve monoton operatörler bunları birleştirir. Dönüm noktası Bölüm 9'u tamamlar: $\nu$ parametreli öz-uyumlu bir engel kullanan yol izleme yöntemi, $\varepsilon$ doğruluğuna $O(\sqrt{\nu} \log(\nu/\varepsilon))$ Newton adımında ulaşır. C17, bu kitabın yanı sıra N7 Fonksiyonel Analiz'i gerektirir.

## Oyunlar, finans ve kontrol

C21 Oyun Teorisi, Bölüm 5'in doğrusal programların dualitesiyle ispatladığı von Neumann'ın minimaks teoremiyle başlar. Sonra çok oyunculu oyunların ve bütün ekonomilerin dengelerine geçer. C22 Matematiksel Finans, sözleşmeleri arbitrajın yokluğuyla fiyatlar. Bu, Bölüm 1'deki Farkas lemması gibi bir alternatif teoremidir. Bölüm 3 ve 4'ün Markowitz portföyü için yaptığı gibi, portföyleri dualiteyle kurar. C24 Kontrol Teorisi noktalar yerine eğriler üzerinde optimizasyon yapar. Doğrusal kuadratik düzenleyicisi, Bölüm 6'dakiler gibi bir kuadratik problemdir. Pontryagin'in maksimum ilkesi, eğriler için Karush, Kuhn ve Tucker koşullarının noktalar için oynadığı rolü oynar. C21, P3 Olasılık Teorisi'ni; C22, P6 Stokastik Analiz'i; C24 ise N10 Dinamik Sistemler ve P4 Stokastik Süreçler'i bu kitabın yanı sıra gerektirir.

## Bu kitabın yanında

C3 Sayısal Doğrusal Cebir aynı yılın bir kitabıdır. Newton yönteminin ve bir iç nokta yönteminin her adımı, bir doğrusal denklem sistemini, çoğu kez pozitif tanımlı ya da eyer noktası sistemini, C3'ün ayrışımlarıyla çözer. C3'teki eşlenik gradyan sınırı ile Bölüm 7'deki Nesterov yönteminin hızı, $\kappa$ koşul sayısına aynı biçimde bağlıdır. İkisinde de adım sayısı $\kappa$ gibi değil, $\sqrt{\kappa}$ gibi büyür.

## Başka kitaplar

Bu kitabın arkasındaki klasik kitaplar şunlardır: Boyd ve Vandenberghe'nin dışbükey optimizasyon ders kitabı, Nocedal ve Wright'ın sayısal optimizasyon kitabı, Nesterov'un dışbükey optimizasyon dersleri ve Rockafellar'ın Convex Analysis kitabı. Dantzig'in doğrusal programlama kitabı simpleks yönteminin nasıl başladığını anlatır. Schrijver'in taşıma ve maksimum akış problemlerinin tarihi üzerine makalesi ise ondan önceki yıllara gider. Her bölümün notları, yöntemlerin ilk göründüğü makalelerin adını verir.
