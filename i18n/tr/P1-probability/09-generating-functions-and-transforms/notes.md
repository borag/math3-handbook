---
title: Notlar
source: content/P1-probability/09-generating-functions-and-transforms/notes.md
source_hash: "847f66e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

1873'te Francis Galton bir dergide şu soruyu sordu: bir ailedeki her erkeğin 0, 1, 2, ... oğlu olma olasılığı sabitse, aile adının sönme olasılığı nedir? Henry William Watson soruyu yanıtladı ve 1875'te iki kişi yanıtı birlikte yayımladı [@watson1875]. Watson, oğul sayısının üreten fonksiyonunu $G$ ile yazdı ve $n$'inci kuşağın üreten fonksiyonunun $G_n$ olduğunu, yani $G$'nin $n$'inci yinelemesi olduğunu gördü. Ayrıca sönme olasılığının $G(s) = s$ denkleminin bir kökü olduğunu gördü. Ama kök olarak 1'i aldı ve her aile adının sonunda söndüğü sonucuna vardı. Bu hata onlarca yıl sürdü. En küçük kökü ve hayatta kalma koşulu olan $\mu > 1$ koşulunu içeren tam yanıt daha sonra ortaya çıktı. David Kendall (1966) bu tarihi anlatır ve dallanma sürecinin nasıl büyük bir alana dönüştüğünü açıklar [@kendall1966].

Üreten fonksiyonlar olasılık teorisinden daha eskidir. Yolları, bölüntüleri ve zar toplamlarını sayarlar ve @ex:gf-three-dice içindeki yöntem kombinatoriğin bir klasiğidir. Ronald Graham, Donald Knuth ve Oren Patashnik (1994) birçok örnek verir [@graham1994].

## Buradan nereye

Bölüm 10, @sec:gf-forward kısmındaki Chernoff sınırı üzerine kurulur ve Hoeffding eşitsizliğini ispatlar. Bölüm 11, 0 yakınında moment üreten fonksiyonu olan dağılımlar için merkezî limit teoremini ispatlar. İspat, @thm:mgf-moments içindeki seriyi ve moment üreten fonksiyonlar için bir süreklilik teoremini kullanır. P3'ün Bölüm 6'sı karakteristik fonksiyonu tanımlar, @thm:mgf-uniqueness teoremini ispatlar ve moment üreten fonksiyon üzerindeki koşulu kaldırır. Dallanma süreçleri, Bölüm 12'de Markov zincirlerinin incelenmesinde, ayrıca salgın modellerinde, nükleer zincir tepkimelerinde ve genlerin yayılmasında yeniden karşımıza çıkar.

## Başka kitaplar

William Feller (1968), üreten fonksiyonları ve dallanma süreçlerini Bölüm 11 ve 12'de ele alır [@feller1968]. Geoffrey Grimmett ve David Stirzaker (2020), bu bölümün teoremlerini aynı araçlarla ispatlar ve dallanma süreçleri üzerine birçok alıştırma ekler [@grimmett2020]. Joseph Blitzstein ve Jessica Hwang (2019), toplamların dağılımlarını bulmak için moment üreten fonksiyonları kullanır [@blitzstein2019]. Graham, Knuth ve Patashnik (1994), üreten fonksiyonların cebirini Bölüm 7'de öğretir [@graham1994].

## Lean

Mathlib, moment üreten fonksiyonu `ProbabilityTheory.mgf X μ t` olarak, yani $e^{tX}$'in $\mu$ ölçüsü altındaki integrali olarak, logaritmasını ise `ProbabilityTheory.cgf` olarak içerir. @thm:mgf-sum-independent içindeki çarpım kuralı `ProbabilityTheory.IndepFun.mgf_add` ile verilir ve `ProbabilityTheory.iIndepFun.mgf_sum` $n$ değişkeni ele alır. Momentler `ProbabilityTheory.deriv_mgf_zero` ve `ProbabilityTheory.iteratedDeriv_mgf_zero` ile elde edilir. Bunlar, @thm:mgf-moments içindeki gibi, 0'ın $e^{tX}$'in integrallenebilir olduğu kümenin iç noktası olmasını ister. @prop:mgf-normal önermesi `ProbabilityTheory.mgf_gaussianReal` olarak verilir ve @exr:gf-lean-mgf-normal alıştırmasında kullanılır. Mathlib, karmaşık moment üreten fonksiyonun $\mathbb{E}[e^{zX}]$ dağılımı belirlediğini `MeasureTheory.Measure.ext_of_complexMGF_eq` içinde ispatlar. @thm:mgf-uniqueness biçiminde gerçek moment üreten fonksiyon için bir sürüm bulamadık. Mathlib'de olasılık üreten fonksiyon yoktur, bu yüzden kitabın Lean kütüphanesi kendi tanımını yapar.
