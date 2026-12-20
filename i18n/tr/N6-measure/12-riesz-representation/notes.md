---
title: Notlar
source: content/N6-measure/12-riesz-representation/notes.md
source_hash: "92a1c569"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Frigyes Riesz 1909'da, $C[a, b]$ üzerindeki her sınırlı doğrusal fonksiyonelin, $\alpha$ sınırlı değişimli olmak üzere $\int f \, d\alpha$ biçiminde bir Stieltjes integrali olduğunu gösterdi [@riesz1909]. Bu, N3'teki @thm:bv-riesz teoremidir. Johann Radon 1913'te, $\mathbb{R}^n$ üzerindeki Borel kümelerinde tanımlı bir küme fonksiyonuna göre integrali kurdu. $\mathbb{R}^n$'nin kompakt bir alt kümesi üzerindeki sürekli fonksiyonların fonksiyonellerini bu tür integrallerle temsil etti [@radon1913]. Bu bölümdeki ölçüler onun adını taşır.

Andrei Markov 1938'de teoremi normal uzaylara genişletti. Bunun için yalnızca sonlu toplamsal olan düzenli küme fonksiyonlarını kullandı [@markov1938]. Shizuo Kakutani 1941'de soyut (M)-uzaylarını incelerken teoremi kompakt Hausdorff uzayları için, sayılabilir toplamsal düzenli ölçülerle ispatladı [@kakutani1941]. Bugün kullanılan biçim, @thm:rmk-riesz teoremindeki yerel kompakt uzaylar için olan biçimdir.

Alfred Haar 1933'te, @exr:rmk-haar1933 alıştırmasındaki gibi ötelemeleri sayarak, sayılabilir tabanlı her yerel kompakt grup üzerinde değişmez bir ölçü kurdu [@haar1933]. André Weil 1940'ta bütün yerel kompakt gruplar için varlığı ve tekliği ispatladı [@weil1940].

## Buradan nereye

@thm:rmk-dual teoremi $C_0(X)$'in dual uzayını belirler. Fonksiyonel analiz üzerine sonraki bir cilt dual uzayları, zayıf yıldız topolojisini ve Banach ile Alaoglu teoremini ele alır. Bu teorem, kompakt bir uzay üzerindeki olasılık ölçüleri kümesini zayıf yakınsama bakımından kompakt yapar. Olasılıkta dağılımların zayıf yakınsaması, dağılımda yakınsamadır ve P3 Bölüm 5'in konusudur.

## Başka kitaplar

[@folland1999, Bölüm 7], pozitif fonksiyoneller için teoremi ve $C_0(X)$'in dualini, Radon ölçüsünün aynı tanımıyla ispatlar. [@folland1999, Bölüm 11], Haar ölçüsünün varlığını ve tekliğini ispatlar. [@billingsley1995, Kısım 25], @exr:rmk-weak-cdf alıştırmasındaki gibi dağılım fonksiyonlarıyla $\mathbb{R}$ üzerindeki olasılık ölçülerinin zayıf yakınsamasını işler.

Mathlib'de @thm:rmk-riesz teoremindeki ölçü `RealRMK.rieszMeasure` adıyla geçer ve `RealRMK.integral_rieszMeasure` onun fonksiyoneli temsil ettiğini söyler [@mathlib2026]. `RealRMK.regular_rieszMeasure` örneği, ölçünün `MeasureTheory.Measure.Regular` anlamında düzenli olduğunu söyler. `MeasureTheory.IsFiniteMeasureOnCompacts` ise @def:rmk-radon tanımının ilk koşuludur. $C_c(X)$ uzayı `CompactlySupportedContinuousMap`, $C_0(X)$ uzayı `ZeroAtInftyContinuousMap` adını taşır. @thm:rmk-urysohn-lch teoreminin 2. maddesi `exists_continuous_one_zero_of_isCompact` ifadesine yakındır, @prop:rmk-partition-unity ise `exists_continuous_sum_one_of_isOpen_isCompact` ifadesine yakındır. $p < \infty$ için @thm:rmk-cc-dense, `MeasureTheory.MemLp.exists_hasCompactSupport_eLpNorm_sub_le` ifadesidir. `MeasureTheory.ProbabilityMeasure` tipi zayıf yakınsama topolojisini taşır ve `MeasureTheory.ProbabilityMeasure.tendsto_iff_forall_integral_tendsto`, olasılık ölçüleri için @def:rmk-weak-convergence tanımıdır. Haar ölçüsü `MeasureTheory.Measure.haarMeasure` adını taşır ve `MeasureTheory.Measure.haarMeasure_unique`, `MeasureTheory.Measure.IsHaarMeasure` sınıfındaki ölçüler için bir çarpan farkıyla tekliği verir.
