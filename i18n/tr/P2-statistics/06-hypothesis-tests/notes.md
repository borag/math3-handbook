---
title: Notlar
source: content/P2-statistics/06-hypothesis-tests/notes.md
source_hash: "53d2c58a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Anlamlılık testleri kendi kuramlarından daha eskidir. 1710'da John Arbuthnot, 1629'dan 1710'a kadar geçen 82 yıl boyunca Londra'daki erkek ve kız çocuk vaftizlerini karşılaştırdı. Erkekler her yıl kızlardan çoktu ve Arbuthnot bunu şansın açıklayamayacağını savundu [@arbuthnot1710].

Karl Pearson 1900'de ki-kare uyum testini yayımladı. Bununla birlikte, en az o kadar büyük bir sapmanın olasılığını da yayımladı ve bunu “P değeri” diye adlandırdı [@pearson1900; @miller2026p]. R. A. Fisher, serbestlik derecesini 1922'de istatistiğe getirdi. Bu, ki-kare testinin çapraz tablolara uygulanmasını ele alan bir makalede oldu [@fisher1922b; @miller2026d]. 1925 tarihli kitabı p-değerini bir çalışma aracı hâline getirdi. Kitap, P = .05, yani 20'de 1 olasılığına karşılık gelen değerin 1.96 ya da yaklaşık 2 olduğunu ve bu noktayı bir sınır olarak almanın uygun olduğunu belirtir [@fisher1925]. 1935 tarihli kitabının ikinci bölümü, @ex:hyt-tea örneğindeki çay tadan hanımla başlar. Kitap sıfır hipotezi terimini kullanır: hiçbir zaman ispatlanmayan ya da kesinleştirilmeyen, ama olsa olsa çürütülebilen bir hipotez [@fisher1935; @miller2026h].

Jerzy Neyman ve Egon Pearson başka bir soru sordu: yanlış ret olasılığı verilmiş olan testler arasında hangisi en iyisidir? Alternatif hipotez ve hipotez testi terimleri, onların 1928 tarihli Biometrika makalesinden gelir [@miller2026h]. Philosophical Transactions'taki 1933 tarihli makaleleri birinci ve ikinci tür hataları adlandırdı ve basit bir hipotezin basit bir alternatife karşı en iyi testini buldu [@neyman1933]. Aynı yıl testin gücünü, 1936'da ise güç fonksiyonunu adlandırdılar [@miller2026p]. @thm:hyt-neyman-pearson sonucuna Neyman 1938'den itibaren lemma dedi [@miller2026n]. Fisher bir testi kanıtın ölçüsü olarak okudu. Neyman ile Pearson ise onu, hata oranları bilinen bir davranış kuralı olarak okudu. Aralarındaki tartışma onlarca yıl sürdü. Erich Lehmann 1993'te iki görüşün tek bir kuramda birleştirilebileceğini savundu [@lehmann1993].

Samuel Karlin ve Herman Rubin, 1956'da monoton olabilirlik oranlı aileleri inceledi [@karlin1956]. S. S. Wilks, 1938'de bileşik hipotezler için olabilirlik oranının limit dağılımını buldu [@wilks1938]. Sture Holm, sıralı ret yöntemini 1979'da yayımladı. Bu yöntem, Bonferroni düzeltmesinin güvencesini koruyan daha keskin bir biçimdir [@holm1979]. 2016'da Amerikan İstatistik Derneği, p-değerlerinin kullanımı ve kötüye kullanımı üzerine altı ilke içeren bir bildiri yayımladı [@wasserstein2016].

## Buradan nereye

Bölüm 7, veri verildiğinde bir hipotezin olasılığını hesaplar. Bir p-değeri bu olasılık değildir (@pit:hyt-p-not-probability). Bölüm 8 sıra ve permütasyon testlerini, Bölüm 9 bootstrap yöntemini verir. Bölüm 10'dan 12'ye kadar, doğrusal modellerin katsayıları $t$ ve $F$ istatistikleriyle test edilir. Bunlar, @sec:hyt-likelihood-ratio kısmındakiler gibi olabilirlik oranı testleridir. P7, Wilks teoremini birden çok parametre için ispatlar, iki yönlü t testinin yansız testler arasında en iyisi olduğunu gösterir ve yanlış keşif oranını denetler. Bu, @sec:hyt-duality kısmındaki aile bazında hata oranından daha zayıf bir hedeftir.

## Başka kitaplar

Amerikan İstatistik Derneği'nin bildirisi kısadır ve p-değerlerini kullanan herkes onu okumalıdır [@wasserstein2016].

## Lean

Mathlib'in sabitlenmiş sürümünde istatistiksel testler yoktur. $\mathbb R$ üzerindeki bir dağılımın dağılım fonksiyonu `ProbabilityTheory.cdf`'dir. @thm:hyt-p-uniform bunu, P1'deki kantil dönüşümünün yanında kullanırdı. Binom dağılımı `PMF.binomial`, normal dağılım `ProbabilityTheory.gaussianReal`'dir. @prop:hyt-holm önermesindeki birleşim sınırı ise `MeasureTheory.measure_biUnion_finset_le`'dir. `Math3/P2/Ch06HypothesisTests.lean` gibi bir modül, bir testi $[0, 1]$ aralığına giden ölçülebilir bir fonksiyon olarak tanımlayıp @thm:hyt-neyman-pearson, @thm:hyt-karlin-rubin, @thm:hyt-duality ve @prop:hyt-holm sonuçlarını ispatlayabilir; ki-kare dağılımı tanımlandığında @thm:hyt-wilks teoreminin 1. maddesini de ispatlayabilir.
