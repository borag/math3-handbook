---
title: Notlar
source: content/N6-measure/09-radon-nikodym/notes.md
source_hash: "890c4562"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Camille Jordan, 1881'de sınırlı değişimli bir fonksiyonu iki artan fonksiyonun farkı olarak yazdı [@jordan1881]. @prop:radn-distribution-jordan, bunun bir işaretli ölçünün Jordan ayrışımı olduğunu gösterir. Johann Radon, 1913'te $\mathbb{R}^n$ üzerindeki Borel kümelerinde sayılabilir toplamsal bir küme fonksiyonuna göre integrali kurdu [@radon1913]. Başka bir küme fonksiyonunun sıfır kümelerinde sıfır olan bir küme fonksiyonunun, ona göre bir yoğunluğu olduğunu ispatladı. Hans Hahn, 1921 tarihli kitabında uzayı bir pozitif ve bir negatif parçaya ayırdı [@hahn1921].

Otton Nikodym, 1930'da Radon'un teoremini soyut bir σ-cebire genişletti [@nikodym1930] ve teorem bugün her iki adı da taşır. Andrey Kolmogorov, 1933'te bir rastgele değişkene göre koşullu olasılığı ve beklenen değeri tanımlamak için bu teoremi kullandı [@kolmogorov1933]. Joseph Doob teoremi @sec:radn-conditional içindeki σ-cebir biçimine soktu [@doob1953]. @sec:radn-theorem içindeki $L^2$ ile yapılan kısa ispat John von Neumann'a aittir [@vonneumann1940].

## Buradan nereye

Bölüm 10, Lebesgue türev teoremini ispatlar; böylece @fig:radn-ratios içindeki oranlar hemen her yerde yoğunluğa yakınsar. P3, @sec:radn-conditional içindeki koşullu beklenen değer üzerine martingaller kurar.

## Başka kitaplar

[@folland1999, Bölüm 3], işaretli ölçüleri, Radon-Nikodym teoremini ve $\mathbb{R}^n$ üzerinde türev almayı ele alır. [@steinshakarchi2005, Bölüm 6] aynı sonuçları soyut bir ölçü uzayında verir. [@tao2011, Kısım 1.6], Bölüm 10'un ele aldığı doğru üzerindeki türev alma teoremlerini ispatlar. [@billingsley1995, Kısım 32 ve 34], teoremi ispatlar ve olasılık için koşullu beklenen değeri kurar.

Mathlib'de [@mathlib2026] bir işaretli ölçü `MeasureTheory.SignedMeasure` ile, Hahn ayrışımı `MeasureTheory.SignedMeasure.exists_compl_positive_negative` ile, Jordan ayrışımı `MeasureTheory.SignedMeasure.toJordanDecomposition` ile ve $|\nu|$ ise `MeasureTheory.SignedMeasure.totalVariation` ile gösterilir. $\perp$ ve $\ll$ bağıntıları `MeasureTheory.Measure.MutuallySingular` ve `MeasureTheory.Measure.AbsolutelyContinuous` ile gösterilir. $\frac{d\nu}{d\mu}$ türevi `MeasureTheory.Measure.rnDeriv` ile gösterilir ve `MeasureTheory.Measure.withDensity_rnDeriv_eq` Radon-Nikodym teoremidir. Lebesgue ayrışımı, `MeasureTheory.Measure.singularPart` ile birlikte `MeasureTheory.Measure.HaveLebesgueDecomposition` sınıfıdır ve $\mathbb{E}[f \mid \mathcal{G}]$ ise `MeasureTheory.condExp` ile gösterilir.
