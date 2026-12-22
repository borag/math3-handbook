---
title: İki yoldan sayma ve geliş matrisleri
source: content/D11-olympiad-combinatorics/06-counting-twice/index.md
source_hash: "5b1dd3ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yedi nokta ve yedi doğru, @fig:dbc-opening içindeki sol taraftaki küçük çizimi oluşturur. Her doğru üç nokta içerir ve her nokta üç doğru üzerindedir. Herhangi iki nokta, onları birleştiren kenar, kenarortay ya da çember olmak üzere tek bir doğru üzerinde bulunur. Sağdaki tablo aynı bilgileri 0 ve 1'lerle yazar: her doğru için bir satır, her nokta için bir sütun. Satırların toplamı $7 \cdot 3 = 21$ eder, sütunların toplamı da öyle. Ayrıca $\binom{7}{2} = 21$ nokta ikilisi vardır ve her ikili bir doğru üzerinde bulunur. Bu üçüncü 21, aynı tablonun başka bir yolla yapılmış sayımıdır.

::: figure fig:dbc-opening {fig=d11-dbc-opening}
Solda: yedi noktalı ve yedi doğrulu Fano düzlemi. Doğrular üçgenin üç kenarı, üç kenarortayı ve kenarların orta noktalarından geçen çemberdir. Sağda: her doğru için bir satır ve her nokta için bir sütun içeren geliş matrisi. Her satırda ve her sütunda üç tane 1 vardır ve tabloda toplam 21 tane 1 bulunur.
:::

İki yoldan sayma, D1 Bölüm 1'de özdeşlikleri ispatlamanın bir yolu olarak gelmişti. Olimpiyat düzeyinde eşitsizlikleri ispatlar. Sayımın bir yanı kesindir, öbür yanı bir sınırdır. Her jüri üyesi ikilisi en çok $k$ kez aynı fikirde olur. Her nokta ikilisinin en çok bir ortak komşusu vardır. Her zincir bir ailenin en çok bir kümesini içerir. İki yanı bir araya getirdiğimizde, bir yandaki sınır bütün problemin sınırı olur.

Kısım 1 yöntemi hatırlatır ve bir küme sistemini 0 ve 1'lerden oluşan bir tablo olarak yazar. Kısım 2 kümelerin içindeki ikilileri sayar ve IMO 1998'in jüri üyeleri için $\binom{x}{2}$ fonksiyonunun dışbükeyliğini kullanır. Kısım 3 tablonun her hücresine bir ağırlık verir; bu, IMO 1987'nin sabit noktaları içindir. Kısım 4 bir çizgedeki uzunluğu 2 olan yolları sayar ve 4 uzunluklu döngü içermeyen bir çizgenin ayrıtlarını sınırlar. Kısım 5 zincirleri ve çemberleri sayar; bunlar Sperner ve Erdős, Ko, Rado teoremleri içindir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir küme sistemini geliş matrisi olarak yazmak ve 1'lerini satırlara, sütunlara ve ikililere göre saymak;
- bir küme sisteminin $nr = mk$ ve $\lambda \binom{n}{2} = m \binom{k}{2}$ sayımlarını çıkarmak ve bunları bir sistemin var olamayacağını göstermek için kullanmak;
- IMO 1998, Problem 2'deki gibi, bir ikili sayımını sınıra çevirmek için $\binom{x}{2}$ fonksiyonunun dışbükeyliğini kullanmak;
- IMO 1987, Problem 1'i bir permütasyon ile bir sabit noktadan oluşan ikilileri sayarak çözmek ve sayımı bir beklenen değer olarak okumak;
- bir çizgenin uzunluğu 2 olan yollarını iki yoldan saymak ve Mantel sınırı ile 4 uzunluklu döngü içermeyen çizgeler için sınırı ispatlamak;
- LYM eşitsizliğini zincirlerle, Erdős-Ko-Rado teoremini Katona çemberiyle ispatlamak.

## Ön koşullar

D1 Bölüm 1'den [[double-counting|iki yoldan sayma]] ve F1 Bölüm 7'den [[binomial-coefficient|binom katsayıları]] gerekir. Kısım 3, D1 Bölüm 2, 5 ve 8'deki [[permutation|permütasyonları]], [[derangement|düzensiz sıralamaları]] ve [[cycle-decomposition|devir ayrışımını]], ayrıca D1 Bölüm 15'teki [[expectation-finite|beklenen değeri]] ve [[indicator-variable|gösterge değişkenlerini]] kullanır. Kısım 4, bir köşenin [[vertex-degree|derecesini]], el sıkışma lemmasını ve D1 Bölüm 9'daki [[complete-bipartite-graph|tam iki parçalı çizgeleri]] kullanır. Kısım 5, F1 Bölüm 4'teki [[power-set|kuvvet kümesini]] kullanır.
