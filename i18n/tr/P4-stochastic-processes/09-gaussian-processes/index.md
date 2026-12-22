---
title: "Gauss süreçleri"
source: content/P4-stochastic-processes/09-gaussian-processes/index.md
source_hash: "520ac527"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Havadaki karbondioksit 1958'den beri Hawaii'deki Mauna Loa'da ölçülüyor (@fig:gpr-opening). Eğri yükselir, yukarı doğru bükülür ve mevsimsel bir bileşeni vardır. Onu 2015'in sonuna kadar bildiğinizi varsayın. Gelecek ayki ve on yıl sonraki değer ne olacak ve gerçek değer cevabınızdan ne kadar uzak olabilir?

::: figure fig:gpr-opening {fig=p4-gpr-opening width=1.0}
Mart 1958'den Aralık 2025'e kadar Mauna Loa'daki aylık ortalamalar, milyonda parçacık (ppm) olarak, NOAA'nın dosyasından. Kesikli çizgi 2015'in sonunu işaretler. Ondan sonraki aylar Kısım 9.7'de dışarıda tutulur.
:::

Bir Gauss süreci, eğriler üzerinde bir dağılımla yanıt verir. Onu ortalaması ve kovaryansı belirler; bazı değerler verildiğindeki dağılım ise doğrusal cebirle bulunur.

Mauna Loa kaydı ölçülmüş veridir. Öteki resimlerdeki bütün yollar simüle edilmiştir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun bir kovaryans olup olmadığına karar vermek ve eski kovaryanslardan yenilerini kurmak;
- bir sürecin ne zaman durağan olduğunu söylemek ve spektral ölçüsünü bulmak;
- durağan bir Gauss-Markov sürecini kovaryansından tanımak;
- Brown hareketini uç noktasına koşullamak ve bir süreci bağımsız normal değişkenlerle seriye açmak;
- bir eğriyi gürültülü değerlerden, bir bantla birlikte, öngörmek ve öngörüyü uyumun görmediği değerlerle test etmek.

## Ön koşullar

Bölüm 1'den, sonlu boyutlu dağılımları verilen bir sürecin varlığı gerekir. P3'ten [[gaussian-random-vector|Gauss vektörleri]] (Bölüm 7), bunların koşullu dağılımları (Bölüm 9), [[bochner-theorem|Bochner teoremi]] (Bölüm 6), [[gaussian-process|Gauss süreci]] ve [[brownian-motion|Brown hareketi]] (Bölüm 13) gerekir. A1'den Cholesky ayrışımı (Bölüm 12) gerekir.
