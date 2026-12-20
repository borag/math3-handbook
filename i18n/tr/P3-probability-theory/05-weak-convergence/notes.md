---
title: Notlar
source: content/P3-probability-theory/05-weak-convergence/notes.md
source_hash: "9ae63988"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Eduard Helly, seçim teoremini 1912'de, bir aralıkta sınırlı değişimli fonksiyonlar için, doğrusal fonksiyoneller üzerine yazdığı bir makalede ispatladı [@helly1912]. Paul Lévy, 1925 tarihli kitabında dağılımların limitlerini incelemek için dağılım fonksiyonlarını ve karakteristik fonksiyonları kullandı; @def:wconv-levy-distance içindeki uzaklık onun adını taşır [@levy1925]. Evgeny Slutsky, 1925'te rastgele değişkenlerin fonksiyonlarının olasılıkta yakınsamasını inceledi [@slutsky1925]. Onun adını taşıyan lemma, sonuçlarının daha sonraki bir biçimidir.

Alexandr Aleksandrov, ölçülerin genel uzaylardaki zayıf yakınsamasını 1940 ile 1943 arasında bir dizi makalede, @thm:wconv-portmanteau içindeki kapalı ve açık kümelerle verilen biçimlerle birlikte geliştirdi [@aleksandrov1943]. Yuri Prokhorov 1956'da @thm:wconv-prokhorov teoremini tam ve ayrılabilir bir metrik uzayda ispatladı ve @def:wconv-levy-prokhorov içindeki metriği tanıttı [@prokhorov1956]. Anatoliy Skorokhod, aynı derginin aynı cildinde @thm:wconv-skorokhod teoremini ispatladı ve sıçramalı yolların uzayını tanıttı [@skorokhod1956]. Patrick Billingsley'in 1968 tarihli kitabı teoriyi bir araya getirdi ve onu süreçlerin limit teoremleri için standart araç yaptı [@billingsley1968].

## Buradan nereye

Bölüm 6, Lévy'nin süreklilik teoremini ispatlar: dağılımlar ancak ve ancak karakteristik fonksiyonları yakınsarsa zayıf yakınsar. İspatı @thm:wconv-helly ve @prop:wconv-tight-real sonuçlarını kullanır ve P1'de söz verilen @thm:clt teoreminin genel ispatını verir. Bölüm 7, Lindeberg ve Feller teoremini ve @prop:berry-esseen içindeki Berry-Esseen sınırını ispatlar; bu sınır @ex:wconv-distances içindeki Kolmogorov uzaklığını sınırlar. Bölüm 13 Brown hareketini kurar. P4, Donsker teoremini, yani rastgele yürüyüşlerin $C[0, 1]$ uzayında Brown hareketine dağılımda yakınsamasını ispatlar. Orada sıkılık, N3'teki Arzelà ve Ascoli teoremiyle kontrol edilir ve yakınsak alt dizileri Prokhorov teoremi verir.

## Başka kitaplar

Billingsley'in kitabının ikinci baskısı, bu bölümün bütün sonuçlarını metrik uzaylarda ispatlar; Skorokhod temsili ve Lévy-Prokhorov metriği Kısım 6'dadır [@billingsley1999]. Rick Durrett (2019), doğru üzerinde zayıf yakınsamayı, Helly teoremini, sıkılığı ve Lévy uzaklığını ele alır [@durrett2019, Kısım 3.2]. Billingsley (1995), aynı sonuçları doğru üzerinde verir ve Skorokhod temsilini kantillerle yapar [@billingsley1995, Kısım 25].

## Lean

Mathlib'de, bir $\Omega$ topolojik uzayı üzerindeki dağılımlar `MeasureTheory.ProbabilityMeasure Ω` tipini oluşturur ve bu tipin topolojisi zayıf yakınsama topolojisidir (@def:wconv-weak). `ProbabilityMeasure.tendsto_iff_forall_integral_tendsto`, bir dizinin ancak ve ancak sınırlı sürekli fonksiyonların integralleri yakınsıyorsa yakınsadığını söyler. Rastgele değişkenlerin dağılımda yakınsaması `MeasureTheory.TendstoInDistribution` ile verilir.

Portmanteau teoremi `Mathlib.MeasureTheory.Measure.Portmanteau` dosyasındadır: `ProbabilityMeasure.limsup_measure_closed_le_of_tendsto` (kapalı kümeler), `ProbabilityMeasure.le_liminf_measure_open_of_tendsto` (açık kümeler), `ProbabilityMeasure.tendsto_measure_of_null_frontier_of_tendsto` (süreklilik kümeleri) ve `tendsto_iff_forall_lipschitz_integral_tendsto` (Lipschitz fonksiyonları). @exr:wconv-lean bunlardan ilkini kullanır.

Sıkı aileler `MeasureTheory.IsTightMeasureSet` ile verilir. Prokhorov teoremi `isCompact_closure_of_isTightMeasureSet` ve `isTightMeasureSet_of_isCompact_closure` ile verilir; @def:wconv-levy-prokhorov içindeki metrik ise `LevyProkhorovMetric.lean` dosyasındaki `MeasureTheory.LevyProkhorov` ile verilir. Slutsky lemması `MeasureTheory.TendstoInDistribution.prodMk_of_tendstoInMeasure_const` olarak görünür. Helly seçim teoremi ve Skorokhod temsili Mathlib'de bulunamadı.
