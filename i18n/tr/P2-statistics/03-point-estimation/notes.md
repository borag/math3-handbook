---
title: Notlar
source: content/P2-statistics/03-point-estimation/notes.md
source_hash: "6122fe5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Karl Pearson momentler yöntemini 1894'te, bir sıklık eğrisinin iki normal bileşene ayrılması üzerine yazdığı bir makalede ortaya koydu [@pearson1894]. Verileri, Napoli Körfezi'nden toplanan yengeçlerin ölçümleriydi. Beş momenti eşleştirdi, problemi dokuzuncu dereceden bir denkleme indirdi, kabul edilebilir iki çözüm buldu ve ikisi arasında altıncı momentle seçim yaptı. Améndola, Faugère ve Sturmfels bu hesabı yeniden ele alır [@amendola2016].

R. A. Fisher bu bölümün dilini 1922'de, kuramsal istatistiğin temelleri üzerine yazdığı uzun bir makalede kurdu [@fisher1922]. Kestirimin üç ölçütünü adlandırdı: tutarlılık, etkinlik ve yeterlilik. Onun tutarlılığı bizimkinden farklıdır (@pit:pest-fisher-consistency).

Rao-Blackwell teoremi, C. R. Rao'nun 1945 tarihli ve David Blackwell'in 1947 tarihli makalelerinde ortaya çıktı [@rao2008; @blackwell1947]. 1950'de Erich Lehmann ve Henry Scheffé tam istatistikleri tanıttı, adlarını taşıyan teoremi ispatladı ve daha önceki sonuca Rao-Blackwell teoremi adını verdi [@lehmann1950; @rao2008].

Seri numarası probleminin iyi bilinen bir kullanımı vardır. İkinci Dünya Savaşı'nda Richard Ruggles, Henry Brodie ve Londra'daki meslektaşları, ele geçirilen malzemelerin üzerindeki seri numaralarından Almanya'nın lastik, tank ve öbür teçhizat üretimini kestirdi [@ruggles1947]. Savaştan sonra bu kestirimler Alman kayıtlarıyla karşılaştırıldı ve geleneksel istihbaratın kestirimlerinden daha yakın çıktı [@simon2023].

## Buradan nereye

Bölüm 4, ikinci genel tarifi, yani en çok olabilirlik yöntemini ve yansız bir kestiricinin varyansı için Cramér ve Rao'nun alt sınırını kurar. Bölüm 5, kestiricileri ve standart hatalarını güven aralıklarına dönüştürür. Bölüm 7 Bayes kestiricilerini verir, Bölüm 9 ise yanlılığı ve varyansı yeniden örneklemeyle kestirir. P7, yeterliliği, tamlığı, kabul edilebilirliği ve minimaks kestiricileri genel olarak ele alır. P15 ve makine öğrenmesi, @thm:pest-bias-variance içindeki yanlılık ve varyans arasındaki dengeye dayanır: düzenlileştirme, varyansı azaltmak için bir miktar yanlılığı kabul eder.

## Başka kitaplar

Lehmann ve Casella (1998), nokta kestirimi için standart kaynaktır [@lehmann1998]. Wasserman (2004) bu bölümü birkaç kısa kısımda işler [@wasserman2004]. Blitzstein ve Hwang (2019) yanlılık ve hata kareler ortalaması üzerine pek çok alıştırma verir [@blitzstein2019], Grimmett ve Stirzaker (2020) ise bunların ardındaki olasılığı verir [@grimmett2020].

## Lean

Mathlib ilk teoremler için gerekli parçalara sahiptir ama yeterlilik içermez. @thm:pest-bias-variance, $T - g(\theta)$ üzerine uygulanan `ProbabilityTheory.variance_eq_sub` ve `ProbabilityTheory.variance_sub_const` ile elde edilir. @thm:pest-rao-blackwell, $T$'nin σ-cebiriyle birlikte toplam varyans kuralına, yani `ProbabilityTheory.integral_condVar_add_variance_condExp` sonucuna dayanır. Hata kareler ortalaması, kare kayıp ve $\theta$ noktasındaki nokta kütle ile `Mathlib/Probability/Decision/Risk/Defs.lean` dosyasındaki `ProbabilityTheory.avgRisk` riskidir; aynı dosya `bayesRisk` ve `minimaxRisk` kavramlarını da tanımlar. @def:pest-estimator, @thm:pest-factorization, @thm:pest-lehmann-scheffe ve @def:pest-exponential-family Mathlib'de yoktur ve `Math3/P2/Ch03PointEstimation.lean` modülü bunları ifade edecektir.
