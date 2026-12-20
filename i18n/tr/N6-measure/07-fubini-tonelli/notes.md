---
title: Notlar
source: content/N6-measure/07-fubini-tonelli/notes.md
source_hash: "89b51a85"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lebesgue'in 1902 tarihli tezi [@lebesgue1902], bir dikdörtgen üzerinde sınırlı ölçülebilir bir fonksiyon için çift integralin iki ardışık integrale eşit olduğunu ispatladı.

Guido Fubini bunu 1907'de, yedi sayfalık kısa bir notta her integrallenebilir fonksiyona genişletti [@fubini1907]. Leonida Tonelli 1909'da, $f \ge 0$ olan bir fonksiyon için integrallenebilirlik testine gerek olmadığını gösterdi [@tonelli1909]. Makalesi kısmi integrasyon üzerinedir; bunun iki ölçü için biçimi @exr:fub-parts alıştırmasıdır.

Wacław Sierpiński, @sec:fub-counterexamples kısmındaki kümesini 1920'de kurdu [@sierpinski1920]. Süreklilik hipotezi altında bu küme, ölçülebilir kesitlerin ve sonlu ardışık integrallerin bir kümeyi düzlemde ölçülebilir yapmadığını gösterir. Süreklilik hipotezi olmadan, küme teorisinin olağan aksiyomları böyle bir kümenin var olup olmadığına karar vermez.

Émile Borel 1909'da hemen her sayının normal olduğunu ispatladı [@borel1909] ve böylece bağımsız denemelerin sonsuz dizilerinin incelenmesini başlattı. @thm:fub-binary-digits teoremindeki basamaklar, Lebesgue ölçüsüyle $[0, 1)$ üzerinde bu tür denemeler için bir model verir. Kolmogorov'un 1933 tarihli kitabı [@kolmogorov1933], sonsuz dizilerin uzayları üzerindeki olasılıkları, sonlu boyutlu dağılımlarından kurdu. Nasrollah Etemadi, @thm:fub-strong-law için kısa ispatı 1981'de verdi [@etemadi1981]. Bu ispat yalnızca ikişerli bağımsızlığı gerektirir ve Mathlib onu izler.

## Buradan nereye

Bölüm 8, @prop:fub-convolution-l1 önermesini Young eşitsizliği $\|f * g\|_p \le \|f\|_1 \|g\|_p$ ifadesine genişletir ve fonksiyonları evrişimle yumuşatır. Bölüm 11, $\mathbb{R}^n$ içinde değişken değiştirir, $\int e^{-x^2} \, dx = \sqrt\pi$ eşitliğinin kutupsal ispatını verir ve bağımsız değişkenlerin toplamının yoğunluğunu bir evrişim olarak bulur. Olasılıkta P3, bağımsızlığı ve kuvvetli yasayı genel olarak ele alır.

## Başka kitaplar

[@folland1999, Bölüm 2], Fubini ve Tonelli teoremlerini monoton sınıflar yoluyla ispatlar. [@steinshakarchi2005, Bölüm 2], yalnızca Lebesgue ölçüsüyle $\mathbb{R}^n$ üzerinde çalışır. [@tao2011, Kısım 1.7], çarpım ölçülerini @exr:fub-rectangle-algebra alıştırmasındaki cebir üzerindeki ön ölçülerden kurar. [@billingsley1995, Kısım 18 ve 20], teoremleri olasılık kullanımı için ispatlar ve bağımsız dizileri @prop:fub-independent-sequences önermesindeki gibi kurar.

Mathlib'de çarpım ölçüsü `MeasureTheory.Measure.prod` ile verilir. `MeasureTheory.Measure.prod_apply` ve `MeasureTheory.Measure.prod_apply_symm`, @eq:fub-cavalieri eşitliğinin iki tarafıdır [@mathlib2026]. Tonelli teoremi `MeasureTheory.lintegral_prod` ve `MeasureTheory.lintegral_lintegral_swap` ile, Fubini teoremi ise `MeasureTheory.integral_prod` ve `MeasureTheory.integral_integral_swap` ile verilir. Mathlib, σ-sonlu ölçüleri içeren bir sınıf olan s-sonlu ölçüleri ister. Katmanlı pasta formülü `MeasureTheory.lintegral_eq_lintegral_meas_lt`, evrişim `MeasureTheory.convolution`, kuvvetli yasa `ProbabilityTheory.strong_law_ae`, olasılık ölçülerinin sonsuz çarpımları ise `MeasureTheory.Measure.infinitePi` ile verilir.
