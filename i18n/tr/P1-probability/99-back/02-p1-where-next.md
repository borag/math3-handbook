---
title: Sonraki adım
source: content/P1-probability/99-back/02-p1-where-next.md
source_hash: "d280d347"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir rastgele deneyi bir olasılık uzayıyla betimleyebilir; rastgele değişkenlerle, dağılımlarıyla, beklenen değerleriyle ve koşullu beklenen değerleriyle hesap yapabilirsiniz. Kuyrukları Markov, Chebyshev, Chernoff ve Hoeffding eşitsizlikleriyle sınırlayabilirsiniz. Zayıf büyük sayılar yasasını ve moment üreten fonksiyonu olan değişkenler için merkezî limit teoremini ispatlayabilirsiniz. Bir Markov zincirinin durağan dağılımını bulabilir, bir simülasyon yazabilir ve kestiriminin hatasını verebilirsiniz. Bu beceriler birkaç yol açar. P2, P3 ve D12 yazılmıştır; P5, C9 ve T20 daha sonra yazılacaktır.

## P2 İstatistik

Bu kitap bir modelden başlar ve verinin nasıl görüneceğini hesaplar. P2 öbür yönde gider: veriden başlar ve onu hangi modelin ürettiğini sorar. Bölüm 5 ve 6'nın dağılımlarını, Kısım 6.5'in ki-kare dağılımıyla birlikte, Bölüm 4'ün beklenen değerini ve eşitsizliklerini ve Bölüm 8'in koşullu beklenen değerini kullanır. Güven aralıkları Bölüm 11'in merkezî limit teoreminden gelir; bootstrap yöntemi ise Kısım 10.4'ün güçlü yasasını ve Kısım 11.8'in Berry ve Esseen sınırını kullanır. Permütasyon testleri Kısım 13.6'nın Monte Carlo kestirimlerini kullanır. Dönüm noktası, F istatistiğinin kesin dağılımını veren Gauss ve Markov teoremi ve Cochran teoremiyle birlikte normal doğrusal modeldir. N2 Çok Değişkenli Analiz'i ve A2 İleri Doğrusal Cebir'i de gerektirir.

## P3 Olasılık Teorisi

Bu kitap genel teoremlerini kesikli dağılımlar, yoğunluğu olan dağılımlar ya da dördüncü momenti olan değişkenler gibi özel durumlarda ispatlar. Genel ispatın nerede beklediğini söyler. P3 bu ispatları ölçü teorisi temelinde verir. Güçlü yasayı ortalaması olan her dağılım için, merkezî limit teoremini de Lindeberg koşulu altında karakteristik fonksiyonlarla ispatlar. Kısım 8.6'nın, bir σ-cebir verildiğindeki koşullu beklenen değerinin var olduğunu ispatlar ve ondan martingaller kurar. Dönüm noktası Doob'un martingal yakınsaklık teoremidir. P3, Kısım 1.8'in Vitali kümesinden Kısım 12.7'nin Markov zincirlerinin yakınsamasına kadar, bu kitabın dört kesiminin hepsinden kısımlara gönderme yapar. N6 Ölçü'yü de gerektirir.

## D12 Algoritmalar

D12 bir problemin ne kadar hızlı çözülebileceğini sorar ve cevaplarını ispatlar. Bu kitap onun tek ön koşuludur. Rastgele pivotlu hızlı sıralama ya da bir özet tablosu gibi rastgele bir algoritmanın beklenen çalışma süresi bir beklenen değerdir ve D12 onu göstergelerle ve Kısım 4.4'ün doğrusallığıyla hesaplar. Dönüm noktası Cook ve Levin teoremidir: Boole formüllerinin sağlanabilirliği NP-tamdır. D1'i de, en çok Bölüm 9 ile 13 arasını, 15'i ve 16'yı kullanır; bu kitap da D1'i bildiğinizi varsayar.

## P5 Bilgi Teorisi

P5 bilgiyi entropiyle ölçecektir. Bir dağılımın entropisi Bölüm 4'teki anlamıyla bir beklenen değerdir ve uzun bir mesajın tipik kümeleri Kısım 10.2'nin zayıf yasasından gelir. Dönüm noktası Shannon'ın kanal kodlama teoremi olacaktır: gürültülü bir kanalın kapasitesinin altındaki her hıza, 0'a yakınsayan bir hata olasılığıyla ulaşılabilir ve kapasitenin üstündeki hiçbir hıza böyle ulaşılamaz. N3 Gerçek Analiz'i de gerektirecektir.

## C9 Kriptografi

C9 bir şifrenin güvenliğini bir teorem olarak ifade edecektir: şemayı kırmak, bilinen zor bir problemi çözmek kadar zordur. Tahmin etme ve iki dağılımı birbirinden ayırt etme olasılıkları Bölüm 2'nin koşullu olasılıklarıdır; kafes şemalarındaki gürültünün dağılımı ise Bölüm 6'nın normal dağılımına yakındır. Dönüm noktası, güvenliği kafesler üzerindeki problemlerin en kötü durumdaki zorluğundan gelen, Regev'in hatalarla öğrenmeye dayanan şifreleme şeması olacaktır. T4 Eliptik Eğriler'i de gerektirecektir.

## T20 Aritmetik İstatistik

T20, bir eliptik eğrinin ortalama rankı ve bir sınıf grubunun ne sıklıkla 3'e bölündüğü gibi, sayılar hakkında ortalama soruları soracaktır. Dönüm noktası Bhargava ve Shankar teoremi olacaktır: $\mathbb{Q}$ üzerindeki bir eliptik eğrinin 2-Selmer grubunun ortalama büyüklüğü 3'tür, dolayısıyla ortalama rank 1.5'ten küçüktür. Araştırma düzeyinde bir kitaptır ve T16 Eliptik Eğrilerin Aritmetiği'ni de gerektirecektir.

## Bu kitabın yanında

N6 Ölçü Lebesgue integralini kurar ve yazılmıştır. Kısımlarından on biri bu kitaba bağlantıdır. Bunlar bu kitabın olasılıklarını, rastgele değişkenlerini ve beklenen değerlerini ölçü diliyle yazar. Bunlardan biri, N6'nın Kısım 7.8'i, güçlü yasayı ortalaması olan her dağılım için ispatlar. A1 Doğrusal Cebir, Kısım 8.5 ve 12.2'yi sürdürür: bir koşullu beklenen değer bir ortogonal izdüşümdür, bir durağan dağılım ise bir matrisin bir özvektörüdür.

## Daha sonra

Bazı kitaplar bu kitabı P2 ya da P3 aracılığıyla gerektirir. D4 Olasılıksal Yöntem yazılmıştır. Bir nesnenin var olduğunu, rastgele bir nesne seçerek ispatlar. Bölüm 4'ün birinci ve ikinci momentlerini, Kısım 2.5'in Borel ve Cantelli lemmalarını ve Kısım 10.3'ün sınırlarını kullanır. D3 Çizge Teorisi'ni ve P3'ü gerektirir. C5 Veri Analizi yazılmıştır ve P2'yi gerektirir. P4 Stokastik Süreçler yazılmıştır. P3'ten sonra Bölüm 12'yi, yeniden ölçeklenmiş bir rastgele yürüyüşün dağılımda Brown hareketine yakınsadığını söyleyen Donsker teoremine kadar sürdürür.

## Kitaplar

Grimmett ve Stirzaker'ın Probability and Random Processes kitabı bu kitabı kapsar ve martingallere ve süreçlere geçer [@grimmett2020]. Blitzstein ve Hwang'ın Introduction to Probability kitabında çok daha fazla çözümlü örnek ve hikâye vardır [@blitzstein2019]. Feller'in birinci cildi, kesikli olasılık üzerine klasik metindir [@feller1968]. Grinstead ve Snell'in Introduction to Probability kitabında birçok simülasyon vardır [@grinstead1997]. Norris'in Markov Chains kitabı Bölüm 12'yi sürdürür [@norris1997]; Levin, Peres ve Wilmer'ın Markov Chains and Mixing Times kitabı ise bir zincirin ne kadar hızlı yakınsadığını sorar [@levin2017]. Billingsley'nin Probability and Measure kitabı bu kitabı N6'ya bağlar [@billingsley1995].
