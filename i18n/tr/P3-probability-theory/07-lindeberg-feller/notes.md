---
title: Notlar
source: content/P3-probability-theory/07-lindeberg-feller/notes.md
source_hash: "6b5ba720"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Aleksandr Lyapunov, 1901'de farklı dağılımlara sahip bağımsız terimler için merkezî limit teoremini, $2 + \delta$ mertebesindeki momentlere koyduğu koşul altında ispatladı [@lyapunov1901]. Jarl Waldemar Lindeberg, bugün onun adını taşıyan daha zayıf koşulu 1922'de buldu [@lindeberg1922]. İspatında karakteristik fonksiyonları kullanmadı: @thm:lind-replacement teoremindeki gibi terimleri birer birer normal terimlerle değiştirdi. William Feller 1936'da, her terim küçük olduğunda koşulun gerekli de olduğunu ispatladı [@feller1936]. Paul Lévy aynı sonucu yaklaşık aynı sıralarda buldu.

Karl Pearson, verilerin bir modele uyup uymadığını test etmek için ki-kare istatistiğini 1900'de tanıttı [@pearson1900]. @prop:lind-pearson ile verilen limit dağılımı, onun testinin nedeniydi. Andrew Berry 1941'de ve Carl-Gustav Esseen 1942'de, birbirinden bağımsız olarak, normal yaklaşımın hatası için sınırı ispatladı [@berry1941] [@esseen1942]. Sabit, Esseen'in $7.59$ değerinden Irina Shevtsova'nın $0.4748$ değerine kadar indi [@shevtsova2011].

Lévy, 1925 tarihli kitabında kararlı dağılımları inceledi [@levy1925]. Boris Gnedenko ile Andrey Kolmogorov, bağımsız değişkenlerin toplamlarının limitleri teorisini, çekim bölgeleri ve sonsuz bölünebilir dağılımlarla birlikte, 1949 tarihli bir kitapta topladı [@gnedenkokolmogorov1954]. John Chambers, Colin Mallows ve Bernhard Stuck, Go programının kararlı dağılımları simüle etmek için kullandığı yöntemi verdi [@chambersmallowsstuck1976].

## Buradan nereye

Bölüm 8 aynı toplamlar hakkında farklı bir soru sorar. Merkezî limit teoremi $\sqrt{n}$ mertebesindeki sapmaları, Cramér teoremi ise $n$ mertebesindeki sapmaların üstel olarak küçük olasılıklarını anlatır. Martingal farkları gibi bağımlı terimler için merkezî limit teoremleri, @thm:lind-lindeberg-feller ispatının yapısını korur ve bağımsızlığı koşullu varyanslar üzerine bir koşulla değiştirir. Bölüm 13'teki Brown hareketi rastgele yürüyüşlerin limitidir ve artımları Gauss vektörleridir. P2'de @thm:lind-multivariate ve @prop:lind-pearson, büyük örneklem testlerinin temelidir.

## Başka kitaplar

Rick Durrett (2019), Lindeberg-Feller teoremini, Berry-Esseen teoremini ve kararlı dağılımlara yakınsamayı çok sayıda örnekle ispatlar [@durrett2019, Kısım 3.4 ve 3.8]. Patrick Billingsley (1995), Lindeberg ve Lyapunov teoremlerini ve çok değişkenli teoremi verir [@billingsley1995, Kısım 27 ve 29]. William Feller'in ikinci cildi, farklı dağılımlara sahip terimler için düzleştirme eşitsizliğini ve Berry-Esseen sınırını ispatlar, kararlı ve sonsuz bölünebilir dağılımları derinlemesine ele alır [@feller1971].

## Lean

Mathlib, aynı dağılıma sahip bağımsız gerçek değişkenler için merkezî limit teoremini `CentralLimitTheorem.lean` dosyasında `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum` olarak ispatlar ve @exr:lind-lean bunu kullanır. Karakteristik fonksiyonlarla yapılan adım `charFun_inv_sqrt_mul_sum` teoremidir. Gauss vektörleri, `EuclideanSpace ℝ ι` üzerinde `ProbabilityTheory.multivariateGaussian μ S` ile gösterilir. Pozitif yarı tanımlı bir `S` için karakteristik fonksiyon `charFun_multivariateGaussian` ile verilir. `IsGaussian` sınıfı, @prop:lind-gaussian-linear önermesinin 3. maddesindeki gibi her sürekli doğrusal formun normal dağılıma sahip olmasını ister. Cramér-Wold yöntemi `tendstoInDistribution_iff_tendstoInDistribution_inner` teoremidir. Pareto ve Cauchy dağılımları `paretoMeasure` ve `cauchyMeasure` ile gösterilir. Lindeberg koşulu, Berry-Esseen teoremi ve kararlı dağılımlar Mathlib'de bulunamadı.
