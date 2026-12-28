---
title: Sonraki adım
source: content/P7-mathematical-statistics/99-back/02-p7-where-next.md
source_hash: "d82bdcde"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir yöntemin hangi anlamda en iyi olduğunu söyleyebiliyor, bunu ispatlayabiliyor ve hiçbir yöntemin yapamayacağı şeyleri de ispatlayabiliyorsunuz. Pürüzsüz bir modelin bir noktanın yakınında normal bir modele dönüştüğünü gördünüz ve evrişim teoreminin ve yerel asimptotik minimaks teoreminin birer ispatı elinizde. Bu beceriler birkaç yol açar.

## P15 Yüksek Boyutlu İstatistik

Bu kitapta örneklem büyürken parametrelerin sayısı sabit kalır. P15'te verilerden çok parametre olabilir ve o zaman en çok olabilirlik kestiricisi tümüyle başarısız olabilir. Çıkış yolu yapıdır, örneğin yalnızca birkaç elemanı 0 olmayan bir vektör. Kısım 2.6 sorunun ilk belirtisini üç boyutta gösterir: orada en çok olabilirlik kestiricisi kabul edilebilir değildir. Bölüm 8'in yöntemleri alt sınırları verir. P15'in dönüm noktası, Berthet ve Rigollet'nin (2013) seyrek temel bileşenler üzerine bir teoremidir. Bu teorem, çizgeler üzerine belli bir problem zorsa, bir sinyalin yavaş bir arama için yeterince güçlü, her hızlı algoritma için ise fazla zayıf olabileceğini söyler.

## P16 Nedensel Çıkarım

Bu kitabın bir modeli veriyi olduğu gibi betimler. P16, biri nedenlerden birini değiştirseydi ne olacağını sorar. İlk kesimi, hangi varsayımların bu soruyu verinin dağılımı hakkında bir soruya dönüştürdüğünü söyler. O zaman soru yine etkin kestirim sorusudur; bu kez istediğiniz sayının yanında bilinmeyen bir fonksiyon vardır. Kısım 12.10 en basit durumu gösterir. Dönüm noktası, öteki parçalar herhangi bir iyi yöntemle öğrenildiğinde bir tedavinin ortalama etkisinin etkin kestirimidir (Chernozhukov ve başkaları, 2018).

## P17 Bayesçi Parametrik Olmayan Yöntemler

Bölüm 11, sonlu sayıda parametresi olan pürüzsüz modeller için, örneklem büyürken önselin etkisini yitirdiğini ispatlar. Parametre bir fonksiyon ya da bütün bir dağılımsa bu doğru olmayabilir ve ilk örnekler Kısım 11.8'dedir. P17 fonksiyonlar ve dağılımlar üzerinde önseller kurar. Sonsal dağılımın gerçeğe ne kadar hızlı yaklaştığını ve inanılır bir kümenin ne zaman bir güven kümesi de olduğunu sorar. Dönüm noktaları, Ghosal, Ghosh ve van der Vaart'ın (2000) hızlar üzerine teoremi ile Szabó, van der Vaart ve van Zanten'in (2015) inanılır kümeler üzerine teoremidir. P17 için P4 de gerekir.

## P18 Dağılımdan Bağımsız Çıkarım

Bölüm 9 yalnızca, bir p-değerinin kendi hipotezi altında fazla sık küçük olmamasını gerektirir. Yanlış keşif oranı için Benjamini-Hochberg yöntemi ayrıca bağımsız ya da birbirine pozitif yönde bağlı p-değerleri gerektirir. P18 bu türden zayıf varsayımlarla daha ileri gider. Verinin her dağılımı için geçerli öngörü kümeleri ve yapay değişkenlerle yanlış keşiflerin denetimi oradadır. Her yeni gözlemden sonra veriye baksanız da geçerli kalan testler de oradadır. Dönüm noktası Ville'in bir eşitsizliğine dayanır ve olabilirliği olan her modelde geçerli bir test verir (Wasserman, Ramdas ve Balakrishnan, 2020).

## P4 Stokastik Süreçler

Kısım 7.4'ün Brown köprüsü rastgele bir fonksiyondur ve böyle fonksiyonların teorisi P4'tedir. P4, uzaktan bakılan rastgele bir yürüyüşün Brown hareketine benzediğini ispatlar. Orada Markov zincirleri ve Poisson süreçleri de vardır; bunlar bağımsız olmayan veriler için modellerdir. P4 için bu kitap gerekmez.

## P5 Bilgi Teorisi

Göreli entropi burada, bir testin iki dağılımı ne kadar iyi ayırt edebildiğini ölçer. P5'te bir mesajın ne kadar kısa olabildiğini ve gürültülü bir hattın ne kadar çok şey taşıyabildiğini ölçer. Kısım 8.5'in bir biçimini ispatladığı Fano eşitsizliğinin yeri orasıdır. P5 için bu kitap gerekmez.

## C5 Veri Analizi ve C4 Optimizasyon

C5, modelleri gerçek veri kümelerine uydurur ve onları uydurmanın görmediği verilerle sınar. Limit dağılımlarını Bölüm 5 ve 6'nın ispatladığı birçok yöntem oradadır. C4'te, bir olabilirliğin maksimumunu ya da cezalı bir toplamın minimumunu bulan algoritmalar ve bunların hızlarının ispatları vardır. İkisi için de bu kitap gerekmez.

## Başka kitaplar

Beş kitap bu kitabın konularının çoğunu kapsar, her biri kendi sırası ve beğenisiyle.

- A. van der Vaart, *Asymptotic Statistics*, bu kitabın Kesim II ve IV'üne en yakın olandır. Bilinmeyen bir fonksiyonu olan modeller için etkinlikte daha ileri gider.
- E. Lehmann ve G. Casella, *Theory of Point Estimation*, yansız, eşdeğişken, Bayes ve minimaks kestiricileri, birçok problemle, ayrıntılı olarak işler.
- E. Lehmann ve J. Romano, *Testing Statistical Hypotheses*, Bölüm 4 ve 9 için standart kitaptır.
- A. Tsybakov, *Introduction to Nonparametric Estimation*, Bölüm 8'in hızlarını ve alt sınırlarını kısa ve açık bir biçimde verir.
- A. van der Vaart ve J. Wellner, *Weak Convergence and Empirical Processes*, Bölüm 7'nin ardındaki teorinin tamamını verir.

Kendi notlarınızı aklınızda tek bir soruyla yeniden okuyun. Her teorem için, teorem her parametre için mi, yoksa bir parametreler kümesi üzerinde düzgün olarak mı geçerlidir? Hodges'ın ilk sayfadaki kestirimi birinci anlamda iyi, ikinci anlamda kötüdür. Bu soruyu her limit teoremine soran bir okuru böyle bir örnek yanıltmaz.
