---
title: Notlar
source: content/N6-measure/06-convergence-theorems/notes.md
source_hash: "03a363f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lebesgue'in 1904 tarihli dersleri [@lebesgue1904], ortak bir sınıra sahip bir fonksiyon dizisi için integral işareti altında limite geçmeyi zaten yapar. Bu, yeni integralin Riemann'ın integraline göre ilk kazanımlarından biriydi. Beppo Levi 1906'da, negatif olmayan fonksiyonlardan oluşan bir serinin terim terim integralinin alınabileceğini ispatladı [@levi1906]. Bu, @prop:mct-series önermesidir ve dolayısıyla monoton yakınsaklık teoremidir. Aynı yıl Pierre Fatou, trigonometrik seriler ve kuvvet serileri üzerine yazdığı tezde @thm:mct-fatou ile verilen eşitsizliği ispatladı [@fatou1906].

Giuseppe Vitali 1907'de, terimler üzerinde hiçbir sınır olmadan bir serinin ne zaman terim terim integralinin alınabileceğini sordu [@vitali1907]. Yanıtı, integrallerin düzgün mutlak sürekliliği koşulu oldu. $\int |f|$ üzerindeki bir sınırla birlikte bu koşulun, sonlu bir ölçü uzayında düzgün integrallenebilirlik olduğunu @exr:mct-ui-equivalent alıştırması gösterir; Vitali'nin yakınsaklık sonucu da @thm:mct-vitali teoremidir.

Émile Borel, bugün onun adını taşıyan birinci lemmayı 1909'da bağımsız olaylar için ispatladı [@borel1909]. Francesco Paolo Cantelli ise bu lemmayı 1917'de bağımsızlık koşulu olmadan ispatladı [@cantelli1917].

## Buradan nereye

Bölüm 7, $f \ge 0$ olan bir fonksiyonun bir çarpım üzerindeki integralini iki sırayla da alan Tonelli teoremini ispatlamak için monoton yakınsaklık teoremini kullanır. Bölüm 8, $L^p$ uzaylarını incelemek için üç teoremi kullanır. Bölüm 9, hafif koşullar altında, $\mu$-sıfır kümelerine kütle vermeyen her ölçünün $g \cdot \mu$ biçiminde yoğunluklu bir ölçü olduğunu ispatlar. Bu, @prop:mct-density-measure içindeki gibidir.

## Başka kitaplar

[@folland1999, Bölüm 2] üç teoremi bu bölümle aynı sırayla ispatlar. [@steinshakarchi2005, Bölüm 2] bunları $\mathbb{R}^d$ üzerindeki Lebesgue ölçüsü için ispatlar. [@tao2011, Kısım 1.4 ve 1.5] bunları soyut ölçü uzayları için ispatlar ve düzgün integrallenebilirliği ele alır. [@billingsley1995] bunları olasılık göz önünde tutularak ele alır.

Mathlib'de $f \ge 0$ olan bir fonksiyonun integrali `MeasureTheory.lintegral` ile, monoton yakınsaklık teoremi `MeasureTheory.lintegral_iSup` ile verilir. Fatou lemması `MeasureTheory.lintegral_liminf_le`, baskın yakınsaklık teoremi ise `MeasureTheory.tendsto_integral_of_dominated_convergence` ile verilir. Terim terim integral alma `MeasureTheory.lintegral_tsum` ile yapılır. @def:mct-uniformly-integrable anlamında düzgün integrallenebilirlik, $p = 1$ için `MeasureTheory.UniformIntegrable` ile verilir. Vitali teoremi `MeasureTheory.tendsto_Lp_finite_of_tendsto_ae` ile verilir ve limitin integrallenebilir olduğunu varsayar. Yoğunluklu bir ölçü ise `MeasureTheory.Measure.withDensity` ile verilir [@mathlib2026].
