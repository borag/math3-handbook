---
title: "İstatistikle yapılan hatalar"
source: content/S22-statistics/11-mistakes/index.md
source_hash: "873e2c2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1973 sonbaharında Berkeley'deki Kaliforniya Üniversitesinin lisansüstü okulunun en büyük altı bölümüne 4526 kişi başvurdu. 2691 erkeğin %44.5'i kabul edildi. 1835 kadının ise yalnızca %30.4'ü kabul edildi [@bickel1975]. 14 yüzde puanlık bir fark, bölümlerin erkekleri tercih ettiğini gösteren güçlü bir kanıt gibi görünür. Ama her bölüm kendi adaylarına kendi başına karar verdi. Bu yüzden bölümlere tek tek bakmalıyız.

::: figure fig:mis-opening {fig=s22-mis-opening width=1}
Berkeley'in en büyük altı bölümünde 1973'te erkeklerin (boş noktalar) ve kadınların (dolu noktalar) kabul oranları [@bickel1975]. Kesikli çizgiler, altı bölümün hepsi birlikte alındığında oranları gösterir.
:::

@fig:mis-opening içindeki resim her bölümün oranlarını gösteriyor. Altı bölümün dördünde kadınların oranı daha yüksekti. A bölümünde kadınların %82'si, erkeklerin ise yalnızca %62'si kabul edildi. Yani toplamların karşılaştırması bir yönü gösterir, bölümlerin içindeki karşılaştırma ise ters yönü gösterir ya da neredeyse hiç fark göstermez. İki karşılaştırma da aynı doğru sayıları kullanır. Bu bölüm bunun nasıl olabildiğini açıklar. Ayrıca doğru sayıların yanlış sonuçlara götürdüğü başka yaygın yolları da bir araya getirir ve her birinin neden yanılttığını ispatlar.

::: note {for=teachers}
Her kısım, öğrencilerin gazetelerde bulabileceği bir hatadan başlar, sonra onu açıklayan kısa bir önermeyi ispatlar. İspatlar yalnızca ağırlıklı ortalamayı, S21'in olasılık kurallarını ve kesirlerin cebirini kullanır. Berkeley verileri gerçektir; öteki veri kümeleri örnek için hazırlanmıştır ve bu yanlarında belirtilir. Bölüm 7 ve 10, regresyonun ve testlerin teorisini verir; bu bölüm onların yanlış okunma biçimlerine bakar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir grafikte kesik bir ekseni ya da bir şekil grafiğini bulmak ve bunların bir değişimi ne kadar büyük gösterdiğini hesaplamak;
2. Simpson paradoksunu, bir oranın ağırlıklı ortalama olarak yazılan formülüyle açıklamak ve grupları eşit ağırlıklarla karşılaştırmak;
3. bir korelasyonu ya da zaman içindeki bir sırayı bir nedenden ayırt etmek ve ortalamaya dönüşü açıklamak;
4. anlamlı bir sonucun, doğru bir sıfır hipotezinden $\alpha$ düzeyinin gösterdiğinden neden daha sık çıkabildiğini açıklamak ve çok sayıda test için düzeyi düzeltmek;
5. yüzde puan cinsinden bir değişimi yüzde değişimden ayırt etmek ve art arda gelen yüzde değişimlerini birleştirmek.

## Başlamadan önce

Bölüm 1'den [[confounding-variable|karıştırıcı değişkenleri]] (@def:sty-confounding), bir grubun oranının ağırlıklı ortalama olarak yazılışını (@prop:sty-rate-mix) ve [[randomized-controlled-experiment|rastgele kontrollü deneyleri]] (@def:sty-rce) bilmeniz gerekir. Bölüm 2'den [[weighted-mean|ağırlıklı ortalamayı]] (@def:dst-weighted) bilmeniz gerekir. Bölüm 6'dan korelasyon ve nedeni (@sec:crr-cause), Bölüm 7'den [[regression-effect|regresyon etkisini]] (@def:lsl-regression-effect) bilmeniz gerekir. Bölüm 10'dan [[p-value-school|p-değerini]] ve [[significance-level-school|anlamlılık düzeyini]] (@def:tst-pvalue, @def:tst-level) bilmeniz gerekir. S21'den [[base-rate|temel oranı]] (@ex:bay-table) ve bir birleşimin olasılığını (@prop:eql-at-most), S9'dan ise [[percent-change|yüzde değişimi]] bilmeniz gerekir.
