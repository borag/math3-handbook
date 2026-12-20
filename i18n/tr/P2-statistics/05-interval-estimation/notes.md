---
title: Notlar
source: content/P2-statistics/05-interval-estimation/notes.md
source_hash: "b78e3878"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bir parametrenin belirli bir olasılıkla bir aralıkta bulunduğunu söyleyen ifadeler, güven aralığı adından çok daha eskidir. Anders Hald, bu türden Bayesçi bir çözümlemeyi Laplace'ın 1774 tarihli bir makalesinde, Bayesçi olmayan bir çözümlemeyi ise Lagrange'ın 1776 tarihli bir makalesinde bulur [@miller2026c]. İkisi de Bernoulli denemelerinde başarı olasılığı ile ilgilidir. R. A. Fisher, fidüsyal aralığı 1930 tarihli “Inverse Probability” başlıklı bir makalede ortaya attı [@fisher1930].

Jerzy Neyman terimi 1934'te, temsilî örnekleme yöntemi üzerine yazdığı bir makalede getirdi. Bazı aralıklara “güven aralıkları” demeyi önerdi ve seçilen olasılığa “güven katsayısı” adını verdi [@neyman1934; @miller2026c]. 1937'de genel teoriyi verdi. Bu teoride güven düzeyi, bütün örneklemler üzerinden yöntemin bir özelliğidir [@neyman1937]. @pit:cint-probability-of-mu içindeki okuma budur.

Oran için kurulan aralıkların kendi tarihi vardır. Edwin Wilson, @def:cint-wilson içindeki aralığı 1927'de, $p$ cinsinden ikinci dereceden bir eşitsizliği çözerek buldu [@wilson1927]. C. J. Clopper ve E. S. Pearson, @def:cint-clopper-pearson içindeki kesin aralığı 1934'te, binom için “güven ya da fidüsyal sınırlar” üzerine yazdıkları bir makalede yayımladı [@clopper1934]. Alan Agresti ve Brent Coull 1998'de, kesin aralığın gereğinden sık, Wald aralığının ise gereğinden seyrek kapsadığını buldu. Wilson'ın skor aralığı düzeye yakın kapsar. İki başarı ve iki başarısızlık eklendikten sonra Wald aralığı da düzeye yakın kapsar [@agresti1998]. Lawrence Brown, Tony Cai ve Anirban DasGupta 2001'de, Wald aralığının düzensiz kapsamasının bilinenden çok daha kalıcı olduğunu gösterdi. Küçük $n$ için Wilson aralığını ya da Jeffreys önseline dayanan bir aralığı, daha büyük $n$ için ise Agresti ve Coull aralığını önerdiler [@brown2001].

Varyanslar eşit olmadığında iki örneklem problemi, Student'in sorusuna uzanır. F. E. Satterthwaite 1946'da varyans bileşenleri kestirimlerinin yaklaşık bir dağılımını yayımladı [@satterthwaite1946]. B. L. Welch ise 1947'de Student'in probleminin birbirinden farklı çeşitli evren varyanslarına genellenmesini ele aldı [@welch1947]. @prop:cint-welch içindeki $\nu$ formülüne çoğu kez Welch-Satterthwaite formülü denir. Bu bölümdeki uyku verileri Student'in 1908 tarihli makalesinden [@student1908], at tekmeleri ise Bortkiewicz'in 1898 tarihli kitabından [@bortkiewicz1898] gelir.

## Buradan nereye

Bölüm 6, aralıkları testlere, testleri de yeniden aralıklara dönüştürür: bir $\theta$ değeri ancak ve ancak $\alpha$ düzeyindeki bir test onu kabul ediyorsa bir güven kümesinde bulunur. Aynı bölüm, olabilirlik aralığındaki 1.92 sayısının kaynağı olan Wilks teoremini de verir. Teorem bir parametre için ispatlanır, birkaç parametre için yalnızca ifade edilir. Bölüm 7, Bayesçi inanılır aralıkları verir. Bunlar, veri verildiğinde $\theta$ hakkında olasılık ifadeleridir. @pit:cint-probability-of-mu bu okumayı güven aralıkları için yasaklar. Düz bir önselle, normal bir ortalama için inanılır aralık bu bölümdeki $t$ aralığına eşittir. Bölüm 9, hiçbir pivot bilinmediğinde aralıkları bootstrap ile kurar. P7, asimptotik aralıkları genel olarak ele alır.

## Başka kitaplar

Wasserman (2004), bu bölümdeki aralıkları kısa kısımlarda, DKW bandıyla birlikte ele alır [@wasserman2004]. Brown, Cai ve DasGupta (2001), oran için aralıkları ayrıntılı olarak karşılaştırır [@brown2001]. Van der Vaart (1998), @sec:cint-wald ve @sec:cint-likelihood içindeki asimptotik sonuçları genel olarak ispatlar [@vandervaart1998]. Efron ve Hastie (2016), güven aralıklarını Bayesçi ve bootstrap alternatifleriyle yan yana koyar [@efron2016]. Neyman'ın 1937 tarihli makalesi uzundur ama ilk kısımları fikri açıkça anlatır [@neyman1937].

## Lean

Mathlib'de binom dağılımı `PMF.binomial` olarak ve `ProbabilityTheory.binomial` ölçüsü olarak, normal dağılım `ProbabilityTheory.gaussianReal` olarak, gama dağılımı `ProbabilityTheory.gammaMeasure` olarak ve beta dağılımı `ProbabilityTheory.betaMeasure` olarak bulunur. $\mathbb R$ üzerindeki bir dağılımın dağılım fonksiyonu `ProbabilityTheory.cdf` ile verilir. @prop:cint-bonferroni ispatındaki birleşim sınırı `MeasureTheory.measure_biUnion_finset_le` ile verilir. Mathlib'de $t$, ki-kare ya da $F$ dağılımı yoktur, bu yüzden @thm:cint-t-interval için önce bunlar gerekir. Bir Lean modülü, güven kümesini örneklemlerden kümelere giden ve kapsama için bir alt sınır taşıyan bir fonksiyon olarak tanımlar ve @thm:cint-pivot-interval, @thm:cint-clopper-pearson-coverage ve @prop:cint-bonferroni sonuçlarını ispatlar.
