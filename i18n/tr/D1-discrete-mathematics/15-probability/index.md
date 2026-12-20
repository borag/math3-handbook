---
title: Ayrık olasılık
source: content/D1-discrete-mathematics/15-probability/index.md
source_hash: "a3f3fdac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1654 yılında bir kumarbaz, B. Pascal'a yarıda kesilmesi gereken bir zar oyununun bahislerinin nasıl paylaşılacağını sordu. Pascal ve P. Fermat problemi birkaç mektupta çözdü ve bunu oyunun devam edebileceği yolları sayarak yaptı. Sonlu bir sonuç kümesi üzerindeki olasılık, ağırlıklarla saymaktır. Bu bölüm olasılığı bu bakış açısıyla kurar ve her olasılık sonlu bir toplam olur. @fig:sample-space-dice, kırmızı bir zarla mavi bir zarın düşebileceği 36 yolu gösteriyor. Pascal ve Fermat'nın saydığı liste de bu türdendi.

::: figure fig:sample-space-dice {fig=d1-sample-space-dice width=0.9}
Kırmızı ve mavi bir zarın atılmasındaki 36 sonuç. Her sonucun olasılığı $1/36$'dır. Köşegendeki altı boyalı hücre “toplam 7'dir” olayını oluşturur ve bu olayın olasılığı $6/36 = 1/6$'dır. Çerçevenin içindeki hücreler “kırmızı zar 6 gelir” olayını oluşturur.
:::

İlk üç kısım dili kurar. Sonlu bir olasılık uzayı, ağırlıklarının toplamı 1 olan sonlu bir kümedir; bir olay ise bir alt kümedir. Bir bilgi parçası, koşullandırma yoluyla ağırlıkları değiştirir ve Bayes kuralı bir koşullu olasılığı tersine çevirir. Bağımsız olayların olasılıkları çarpılır ve bağımsız denemeler bir çarpım uzayı oluşturur. Sonraki iki kısım rastgele değişkenleri, yani bir deneyin ürettiği sayıları ele alır. Bunların beklenen değeri doğrusaldır ve bu basit gerçek, gösterge değişkenleriyle birlikte, dağılımlardan bulunması zor olacak ortalamaları hesaplar. Varyans yayılımı ölçer ve Chebyshev eşitsizliği büyük bir sapmanın olasılığını sınırlar.

Son iki kısım bu araçları uygular. Doğum günü problemi, $N$ değer arasından yaklaşık $\sqrt{N}$ rastgele çekilişten sonra çakışmaların geldiğini gösterir ve kupon toplayıcının $n$ değerin hepsini görmesi için yaklaşık $n \ln n$ çekiliş gerekir. Bölüm, bir nesnenin var olduğunu onu rastgele seçerek ispatlayan olasılıksal yöntemle sona erer. Bu yöntem her çizgede büyük bir kesim verir. Bölüm 14'ün duyurduğu gibi, ne büyük bir klik ne de büyük bir bağımsız küme içeren çizgeleri de verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir deney için sonlu bir olasılık uzayı kurmak ve düzgün bir uzayda sayarak olasılıkları hesaplamak;
- koşullu olasılıkları hesaplamak, bir olasılık ağacı ya da bir sayım tablosuyla toplam olasılık kuralını ve Bayes kuralını kullanmak;
- olayların bağımsız olup olmadığına karar vermek ve bağımsız denemeler için çarpım uzaylarını kullanmak;
- beklenen değerleri doğrusallık ve gösterge değişkenleriyle, bağımsız rastgele değişkenlerin toplamlarının varyanslarını da hesaplamak;
- olasılıkları Markov ve Chebyshev eşitsizlikleriyle sınırlamak ve bir simülasyonun hatasını değerlendirmek;
- doğum günü problemini ve kupon toplayıcı problemini çözmek;
- bir nesnenin var olduğunu olasılıksal yöntemle ispatlamak.

## Ön koşullar

Bölüm 1'den 3'e kadar olan sayma konularına ihtiyacınız var: [[product-rule|çarpma ilkesi]] (@thm:product-rule), alt kümeler ve kelimeler (@thm:count-subsets, @thm:count-functions), [[permutation|permütasyonlar]] ve [[falling-factorial|azalan faktöriyeller]] (@thm:count-injections), [[multinomial-coefficient|multinom katsayıları]] (@thm:multinomial-count) ve binom teoremi (@prop:bin-expansion). Kısım 1, Bölüm 5'teki içerme ve dışlama ilkesini kullanır (@thm:inclusion-exclusion). Kısım 7, Bölüm 9'daki [[simple-graph|çizgeleri]] (@def:simple-graph) ve Bölüm 14'teki Ramsey sayılarını (@def:ramsey-number) kullanır. F1'den [[function|fonksiyonlar]], [[indicator-function|gösterge fonksiyonları]] ve $\sum$ gösterimiyle toplamlar gerekir. Kısım 6, gerçek $x$ için $1 - x \le e^{-x}$ eşitsizliğini ve logaritmayı kullanır. İkisi de analizden gelir.
