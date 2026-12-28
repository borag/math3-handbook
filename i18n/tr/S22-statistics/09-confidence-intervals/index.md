---
title: "Ne kadar eminiz? Güven aralıkları"
source: content/S22-statistics/09-confidence-intervals/index.md
source_hash: "f90f8f93"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kasaba yeni bir park yapmayı planlıyor ve beş şirket seçmenlere planı destekleyip desteklemediklerini soruyor. Anketler beş farklı sonuç veriyor: %55, %49, %50, %52 ve %51. Her anket ayrıca 2.5 ile 4.9 yüzde puan arasında bir hata payı yazıyor. Beş anketi hata paylarıyla birlikte görmek için @fig:cfi-opening içindeki resme bakın.

::: figure fig:cfi-opening {fig=s22-cfi-opening width=1}
Aynı kasaba için beş anket (örnek veri). Her nokta bir anketin tahminidir ve her çubuk iki yana bir hata payı kadar uzanır. Gri bant, beş çubuğun ortak kısmıdır.
:::

Beş tahmin birbirinden farklı ama çubuklar üst üste biniyor ve beşi de yaklaşık 0.50 ile 0.53 arasındaki değerleri içeriyor. Hangi anketin sonucu doğru? 3 puanlık bir hata payı ne anlama gelir? Bölüm 8, bir örneklem oranının gerçek değerden genellikle ne kadar uzak olduğunu gösterdi. Bu bölümde o sonucu tersine çeviriyoruz ve örneklemlerin %95'inde gerçek değeri içeren bir aralık elde ediyoruz.

::: note {for=teachers}
Kısım 1 hata payını tanımlar. Kısım 2, Bölüm 8'deki %95 kuralını tersine çevirir ve $\hat{p} \pm 1.96\sqrt{\hat{p}(1 - \hat{p})/n}$ aralığını kurar. Kısım 3, “%95”in ne anlama geldiğini simülasyonla üretilmiş 50 aralıkla açıklar ve başka düzeyleri verir. Kısım 4 örneklem büyüklüğü formülünü ispatlar. Kısım 5, küçük örneklemler için Gosset'in $t$ tablosuyla ortalama için aralığı verir. Kısım 6 iki oranı karşılaştırır. En sık yapılan hata, aralık hesaplandıktan sonra “$p$'nin bu aralıkta olma olasılığı %95'tir” demektir. Öğrencilerin Kısım 3'teki simülasyonu kendilerinin çalıştırmasını sağlayın.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir oran ve bir ortalama için hata payını ve %95 güven aralığını hesaplamak;
2. $\hat{p} \pm 1.96\operatorname{SE}$ aralığının $p$'yi ancak ve ancak $\hat{p}$, $p$'ye en fazla $1.96\operatorname{SE}$ uzaklıkta ise içerdiğini ispatlamak;
3. “%95 güven”in ne anlama geldiğini ve ne anlama gelmediğini kendi sözlerinizle açıklamak;
4. %90, %95 ve %99 düzeyleri için 1.645, 1.960 ve 2.576 kritik değerlerini kullanmak;
5. verilen bir hata payı için örneklem büyüklüğünü bulmak ve küçük örneklemlerde $t$ tablosunu kullanmak;
6. iki oranın farkı için bir aralık hesaplamak ve iki aralığın üst üste binmesinin neden bir test olmadığını açıklamak.

## Başlamadan önce

Bölüm 8'den [[sample-proportion|örneklem oranı]] $\hat{p}$, [[sampling-distribution-school|örnekleme dağılımı]], [[standard-error-school|standart hata]] ve [[central-limit-theorem-school|merkezî limit teoremi]] gerekir. Özellikle @prop:sdi-95 gerekir: normal örnekleme dağılımına sahip bir istatistik, örneklemlerin %95'inde merkezine en fazla $1.96\operatorname{SE}$ uzaklıktadır. Bölüm 4'ten [[normal-curve|normal eğri]] ve $\Phi(z)$ alanı gerekir. Bölüm 3'ten, böleni $n - 1$ olan örneklem standart sapması $s$ gerekir.
