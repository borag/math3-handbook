---
title: Notlar
source: content/P3-probability-theory/02-expectation-integral/notes.md
source_hash: "5106a090"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Henri Lebesgue integralini 1902 tarihli tezinde ve 1904 tarihli derslerinde kurdu [@lebesgue1904] ve sınırlı diziler için baskın yakınsaklık teoremini ispatladı. Beppo Levi 1906'da negatif olmayan fonksiyonlardan oluşan bir serinin integralinin, integrallerin serisi olduğunu ispatladı [@levi1906]. Bu, monoton yakınsaklık teoremidir. Pierre Fatou lemmasını 1906'da, Taylor serileri üzerine yazdığı tezde ekledi. Giuseppe Vitali 1907'de, integrallerin limitinin limitin integrali olması için gereken düzgün mutlak süreklilik koşulunu buldu. Charles de la Vallée Poussin bu koşula, $G$ fonksiyonlu biçimini 1915 tarihli uzun makalesinde verdi [@vallee1915].

Aleksandr Lyapunov, @prop:pexp-lyapunov içindeki momentler arası eşitsizliği 1901'de, merkezî limit teoremini $2$'den yüksek mertebeli momentlerle ispatlarken bir adım olarak ispatladı [@lyapunov1901]. Kolmogorov 1933'te beklenen değeri, olasılığa göre alınan Lebesgue integrali olarak tanımladı [@kolmogorov1933]. O tarihten sonra ölçü teorisinin yakınsaklık teoremleri olasılığın teoremleri oldu. Yakınsaklık türlerinin diyagramı 1950'lerin kitaplarında standart hâle gelmişti. Henry Scheffé lemmasını 1947'de, istatistiğin dağılımları için yayımladı [@scheffe1947]. Bir yoğunlukla olasılık değişimi, 1913 ve 1930 tarihli Radon-Nikodym teoreminin olasılık dilindeki biçimidir. Üstel eğme, Esscher'in 1932'de sigortacılık üzerine çalışmasına ve Cramér'in 1938 tarihli büyük sapmalar çalışmasına dayanır.

## Buradan nereye

Bölüm 3, bağımsız değişkenlerin çarpımının ortalamasının ortalamaların çarpımı olduğunu ispatlamak için çarpım uzaylarında değişken değiştirme formülünü kullanır. Bölüm 4, sonlu ortalamayla güçlü yasayı ispatlar. @exr:pexp-ui-sums alıştırmasındaki örneklem ortalamalarının düzgün integrallenebilirliği de onu $L^1$'de yakınsamaya çevirir. Bölüm 5, diyagramın en zayıf türü olan dağılımda yakınsamayı inceler. Bölüm 7, karelere ilişkin bir düzgün integrallenebilirlik koşulu olan Lindeberg koşuluyla merkezî limit teoremini ispatlar. Bölüm 8, Cramér teoremini ispatlamak için üstel eğmeyi kullanır. Bölüm 9, koşullu beklenen değeri Radon-Nikodym teoremiyle tanımlar. Bölüm 10 ve 11 ise bir martingalin ne zaman $L^1$ içinde yakınsadığına ve isteğe bağlı durdurmanın ortalamayı ne zaman koruduğuna karar vermek için düzgün integrallenebilirliği kullanır.

## Başka kitaplar

Rick Durrett (2019) ilk bölümünde integrali, eşitsizlikleri ve yakınsaklık teoremlerini ele alır. Düzgün integrallenebilirlik ise martingaller üzerine olan Kısım 4.6'dadır [@durrett2019, Bölüm 1 ve Kısım 4.6]. David Williams (1991) düzgün integrallenebilirlik üzerine kısa ve açık bir bölüm yazmıştır. Bu bölümde Vitali teoremi sınırlı durumdan ispatlanır [@williams1991, Bölüm 13]. Patrick Billingsley (1995) integrali, yakınsaklık türlerini ve Scheffé lemmasını çok sayıda örnekle işler [@billingsley1995, Kısım 15 ile 21 arası].

## Lean

Mathlib'de `P : Measure Ω` ölçüsü altında `X : Ω → ℝ` değişkeninin beklenen değeri Bochner integrali `∫ ω, X ω ∂P` ile verilir ve olasılık gösterimi bunu `P[X]` diye yazar. @thm:pexp-change-variables teoremindeki değişken değiştirme formülü `MeasureTheory.integral_map` teoremidir ve @exr:pexp-lean alıştırmasında kullanılır. Markov eşitsizliği `MeasureTheory.mul_meas_ge_le_integral_of_nonneg`, Hölder eşitsizliği `integral_mul_le_Lp_mul_Lq_of_nonneg`, Jensen eşitsizliği ise `ConvexOn.map_integral_le` ile verilir. Kuyruk formülü `MeasureTheory.Integrable.integral_eq_integral_meas_lt` ile, alt integral için de `MeasureTheory.lintegral_eq_lintegral_meas_lt` ile verilir.

Yakınsaklık teoremleri şunlardır: monoton yakınsaklık için `MeasureTheory.lintegral_iSup`, Fatou lemması için `MeasureTheory.lintegral_liminf_le` ve baskın yakınsaklık için `MeasureTheory.tendsto_integral_of_dominated_convergence`. Düzgün integrallenebilirlik `MeasureTheory.UniformIntegrable` ile verilir. Bu, ölçülebilirliği, $L^p$ içinde bir sınırı ve @prop:pexp-ui-forms önermesindeki ikinci biçim olan `MeasureTheory.UnifIntegrable` yapısını birleştiren bir yapıdır. Vitali teoremi `MeasureTheory.tendstoInMeasure_iff_tendsto_Lp_finite` ile verilir. `MeasureTheory.tendsto_Lp_finite_of_tendstoInMeasure` ise @thm:pexp-vitali teoreminde ispatlanan yöndür. Olasılıkta yakınsama `MeasureTheory.TendstoInMeasure` ile verilir ve `MeasureTheory.TendstoInMeasure.exists_seq_tendsto_ae` @prop:pexp-subsequence önermesidir. Bir olasılık değişimi `MeasureTheory.Measure.withDensity` ile verilir ve `integral_withDensity_eq_integral_smul` @prop:pexp-change-law önermesinin madde 1'idir.
