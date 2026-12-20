---
title: "Eş olasılıklı çıktılarla olasılık"
source: content/S21-counting-and-probability/07-equally-likely/index.md
source_hash: "108206e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sınıfta 23 öğrenci var. İkisinin doğum gününün aynı olması olası mıdır? Çoğu kişi bunun olası olmadığını tahmin eder. Bir yılda 365 gün vardır ve 23, 365'in yanında küçük bir sayıdır. Ama olasılık $\frac{1}{2}$'den biraz fazladır. 30 kişilik bir sınıfta olasılık yaklaşık 0.71'dir. 57 kişilik bir grupta ise 0.99'dan fazladır.

::: figure fig:eql-opening {fig=s21-eql-opening width=0.9}
$n = 1$ ile 60 arasında, $n$ kişilik bir grupta en az iki kişinin doğum gününün aynı olma olasılığı. Eğri $\frac{1}{2}$ değerini $n = 22$ ile $n = 23$ arasında geçer ve $n = 57$ için 1'e yakındır.
:::

@fig:eql-opening, 60'a kadar her grup büyüklüğü için olasılığı gösteriyor. S13'te olasılıkları, bütün çıktıların bir listesi ya da tablosuyla bulmuştunuz. Burada liste yazmak mümkün değildir. 23 kişinin doğum günleri $365^{23}$ çıktı verir ve bu 59 basamaklı bir sayıdır. Bu bölümde Bölüm 1 ile 3'teki saymayı işe koşarız ve bu tür olasılıkları birkaç satırlık bir hesapla buluruz. Ayrıca S13'teki sözcükleri kesinleştiririz: çıktı, olay ve bir olayın olasılığı.

::: note {for=teachers}
@sec:eql-space sonlu bir örnek uzayı ve onun bir alt kümesi olarak olayı tanımlar. “Veya”, “ve” ve “değil” sözcükleri, Bölüm 6'daki birleşim, kesişim ve tümleyen olur. @sec:eql-rules olasılık kurallarını sayımlardan ispatlar: ayrık olaylar için toplama kuralı, herhangi iki olayın birleşimi için kural ve tümleyen kuralı. @sec:eql-counting kartlar, kurullar ve doğum günleri için permütasyon ve kombinasyonu kullanır. @sec:eql-model her çıktıya bir ağırlık verir; böylece çıktıların eş olasılıklı olması gerekmez ve bütün kuralların doğru kaldığı gösterilir. Bu bölümde sık yapılan hata, çıktıları eş olasılıklı olmayan bir örnek uzay kullanmaktır; iki zarın 11 toplamı bunun bir örneğidir. Öğrencilerden saymadan önce çıktıları adlandırmalarını ve neden eş olasılıklı olduklarını söylemelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir deneyin örnek uzayını ve içindeki olayları küme olarak yazmak;
2. “A veya B”, “A ve B” ve “A değil” ifadelerini birleşim, kesişim ve tümleyenle yazmak;
3. toplama kuralını, iki olayın birleşimi için kuralı ve tümleyen kuralını ispatlamak ve kullanmak;
4. bir olayın çıktılarını permütasyon ve kombinasyonla saymak ve olasılığını bulmak;
5. bir örnek uzayın çıktılarının eş olasılıklı olduğunu kontrol etmek ve değilse bir olasılık modeli kullanmak.

## Başlamadan önce

S13, Bölüm 7'den, çıktıları [[equally-likely-outcomes|eş olasılıklı]] olan bir olayın [[probability-of-event|olasılığını]] ve [[complementary-event|tümleyen olayı]] bilmeniz gerekir. S13, Bölüm 9'dan iki aşamalı bir deneyin [[table-of-outcomes|çıktı tablosunu]] bilmeniz gerekir. Bölüm 1 ile 3'ten [[multiplication-principle|çarpma yoluyla sayma ilkesini]], [[k-permutation|permütasyonları]] ve $\binom{n}{k}$ [[binomial-coefficient-school|binom katsayılarını]] bilmeniz gerekir. Bölüm 6'dan iki kümenin [[count-union|birleşimini]] ve [[count-intersection|kesişimini]], ayrıca iki küme için [[inclusion-exclusion-school|içerme-dışlama ilkesini]] bilmeniz gerekir.
