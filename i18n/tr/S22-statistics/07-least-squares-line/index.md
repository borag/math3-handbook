---
title: "En küçük kareler doğrusu"
source: content/S22-statistics/07-least-squares-line/index.md
source_hash: "d25c5b83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6'daki dükkân, sıcak günlerde daha fazla soğuk içecek sattı ve korelasyon katsayısı $r = 0.97$ çıktı. Dükkân sahibi, hava tahmininin 30 derece dediği yarın için kaç içecek sipariş etmesi gerektiğini bilmek istiyor. S14'te bir eğilim doğrusunu gözle çizmiştik. İki kişi iki farklı doğru çizer ve iki farklı cevap bulur. Hangi doğru en iyi doğrudur ve hangi anlamda?

::: figure fig:lsl-opening {fig=s22-lsl-opening width=0.6}
Bölüm 6'daki uydurma 12 gün ve en küçük kareler doğrusu. Her düşey doğru parçası bir noktayı doğruya bağlar. İşaretiyle birlikte uzunluğu, noktanın artığıdır.
:::

Bu bölüm bu soruyu cevaplar. Her doğru için noktaların ona olan düşey uzaklıklarını ölçer, bu uzaklıkların karesini alır ve kareleri toplarız. En iyi doğru bu toplamı olabildiğince küçük yapar. Doğruyu, S15'te olduğu gibi tam kareye tamamlama ile buluruz ve analize gerek duymayız. @fig:lsl-opening içindeki doğru bu en iyi doğrudur. 30 derecelik bir gün için yaklaşık 150 içecek tahmin eder.

::: note {for=teachers}
Kısım 1, artıkları ve artık kareler toplamını tanımlar ve en iyi yatay doğrunun ortalama olduğunu ispatlar. Kısım 2, en küçük kareler doğrusunu bulur: eğimi $r \frac{\sigma_y}{\sigma_x}$ olur ve doğru ortalamalar noktasından geçer. Kısım 3, Galton'ın anne babaların ve çocukların boylarında bulduğu regresyon etkisini açıklar. Kısım 4, doğrunun $y$ varyansının $1 - r^2$ payını açıklanmamış bıraktığını ispatlar ve biçimi değerlendirmek için artık grafiklerini kullanır. Kısım 5, tahmin, ekstrapolasyon ve $y$'den $x$'i tahmin etmek için kullanılan ikinci doğru hakkındadır. Öğrenciler çoğu zaman en iyi doğrunun artıkların toplamını olabildiğince küçük yaptığını düşünür. Onlardan toplamı 0 olan birkaç doğru bulmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir doğrunun artıklarını ve artık kareler toplamını bulmak ve en iyi sabitin ortalama olduğunu ispatlamak;
2. en küçük kareler doğrusunun eğiminin $r \frac{\sigma_y}{\sigma_x}$ olduğunu ve doğrunun ortalamalar noktasından geçtiğini ispatlamak ve doğruyu hesaplamak;
3. regresyon etkisini z puanlarıyla açıklamak ve regresyon yanılgısını fark etmek;
4. doğrunun ne kadar iyi uyduğunu söylemek için $r^2$ değerini ve artıkların standart sapmasını kullanmak ve bir artık grafiğini okumak;
5. doğruyla tahmin yapmak ve bir tahminin ne zaman ekstrapolasyon olduğunu söylemek;
6. $y$'yi $x$'ten tahmin eden doğruyu, $x$'i $y$'den tahmin eden doğrudan ayırt etmek.

## Başlamadan önce

Bölüm 6'dan korelasyon katsayısı $r$ (@def:crr-r), onun ikinci formülü (@prop:crr-formula) ve değer aralığı (@thm:crr-range) gerekir. Bölüm 5'ten z puanları (@def:zsc-score) gerekir. S14'ten [[trend-line|eğilim doğruları]] ve bir doğrunun hataları (@prop:trd-means) gerekir. S15'ten tam kareye tamamlama (@thm:cs-complete) ve $a(x - h)^2 + k$ ifadesinin en küçük değeri (@prop:cs-least) gerekir. S20'den toplamlar için kurallar (@prop:sig-constant, @prop:sig-factor, @prop:sig-add) gerekir.
