---
title: Sonraki adım
source: content/P3-probability-theory/99-back/02-p3-where-next.md
source_hash: "98adb40d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir olasılık modelini ölçü zemini üzerine kurabilir, dağılımlar, beklenen değerler ve bir σ-cebire göre koşullu beklenen değerlerle hesap yapabilirsiniz. Güçlü yasayı üç seri teoremiyle, merkezî limit teoremini de Lindeberg koşulu altında ispatlayabilirsiniz. Cramér teoreminin oran fonksiyonunu hesaplayabilirsiniz. Martingalleri, durma zamanlarını ve Doob yakınsaklık teoremlerini kullanabilirsiniz. Poisson sürecini, sürekli zamanlı zincirleri ve Brown hareketini de tanıdınız. Bu beceriler birkaç yolu açar.

## P4 Stokastik Süreçler

Bölüm 12 ve 13 zaman içindeki süreçlere ilk bir bakış attı ve P4 bunların üzerine kurulur. Markov zincirleri için ergodik teoremi ispatlar, bir zincirin ne kadar hızlı karıştığını bağlaşım ve spektral aralıkla ölçer, yenileme teorisini, dallanma süreçlerini ve kuyrukları işler. Dönüm noktası Donsker değişmezlik ilkesidir. @sec:brown-next bu ilkeyi ifade eder: ölçeklenmiş bir rastgele yürüyüş, sürekli fonksiyonlar uzayında dağılım olarak Brown hareketine yakınsar. Başlıca araçları Bölüm 5'teki sıkılık, Bölüm 13'teki Gauss süreçleri ve Bölüm 10 ile 11'deki martingallerdir.

## D4 Olasılıksal Yöntem

Belli bir özelliğe sahip bir çizgenin var olduğunu göstermek için rastgele bir çizge seçilir ve özelliğin pozitif olasılıkla geçerli olduğu ispatlanır. D4 bu yöntemi öğretir. Bölüm 2'deki birinci ve ikinci momentleri, Bölüm 3'teki Borel ve Cantelli lemmalarını, Bölüm 8'deki seyrek olaylara ilişkin sınırları kullanır. Maruz bırakma martingalleri ve sınırlı farklar eşitsizliği Kısım 10.8'den gelir. Dönüm noktası, monoton özelliklerin eşikleri üzerine Park ve Pham (2022) teoremidir. D3 Çizge Teorisi de gerekir.

## P7 Matematiksel İstatistik ve P8 Yüksek Boyutlu Olasılık

P7, hangi kestiricinin en iyi olduğunu sorar ve cevabı karar teorisi ve asimptotikle verir. Bölüm 5'teki zayıf yakınsamayı, Slutsky lemmasını ve delta yöntemini, Bölüm 6 ve 7'deki vektörler için merkezî limit teoremini, Kısım 11.8'deki olabilirlik oranlarını kullanır. Dönüm noktası Hájek ve Le Cam'ın evrişim teoremidir. P2 İstatistik de gerekir.

P8, birçok bağımsız değişkenin bir fonksiyonunun hemen hemen sabit olduğunu gösterir. Bölüm 8'deki Chernoff sınırından ve üstel eğmeden, ayrıca Kısım 10.8'deki sınırlı farklar eşitsizliğinden başlar. Dönüm noktası, bir Gauss sürecinin supremumu hakkındaki Talagrand teoremidir. N7 Fonksiyonel Analiz de gerekir.

## N16 Ergodik Teori

Güçlü yasa, bağımsız kopyaların ortalamasının beklenen değere yerleştiğini söyler. N16 aynısını, bir ölçüyü koruyan dönüşümün yörüngesi için ispatlar ve bu, Birkhoff'un noktasal ergodik teoremidir. Bölüm 3'teki sıfır-bir yasaları ve Kısım 11.7'deki geriye doğru martingaller orada yeniden karşınıza çıkar, Bölüm 12'deki değişmez dağılımlar da ilk örnekleri arasındadır. Dönüm noktası, aritmetik dizilere ilişkin Szemerédi teoremiyle birlikte Furstenberg'in çoklu geri dönüş teoremidir. N10 Dinamik Sistemler ve N7 de gerekir.

## Daha ileride

Başka kitaplar da bu kitaptan yola çıkar. C19 İstatistiksel Mekanik, Gibbs ölçülerini kurar ve düzlemdeki Ising modelinin bir faz geçişi olduğunu ispatlar. C21 Oyun Teorisi, karma stratejileri ve oyuncuların bütün olguları bilmediği oyunları kullanır. F21 Algoritmik Rastgelelik, hiçbir hesaplanabilir bahis stratejisinin üzerinden para kazanamadığı bir yazı tura dizisine rastgele der. F21'in bahis stratejileri, Bölüm 10'daki adil oyunlardır.

## Kitaplar

Durrett, Probability: Theory and Examples, bu kitabın tamamını aynı düzeyde, çok daha fazla örnek ve alıştırmayla kapsar [@durrett2019]. Williams, Probability with Martingales, kısa bir kitapta Kesim III'ün martingallerine ulaşır [@williams1991]. Billingsley, Probability and Measure, ölçü teorisini ve olasılığı birlikte kurar [@billingsley1995]. Onun Convergence of Probability Measures kitabı, Kesim II'den metrik uzaylardaki dağılımlara devam eder [@billingsley1999]. Norris, Markov Chains, Bölüm 12'yi sürdürür [@norris1997], Mörters ve Peres, Brownian Motion ise Bölüm 13'ü sürdürür [@morters2010].
