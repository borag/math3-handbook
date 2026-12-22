---
title: "Notlar"
source: content/P4-stochastic-processes/10-brownian-construction/notes.md
source_hash: "e3474241"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Louis Bachelier 1900'de bağımsız normal artımları fiyatlar için kullandı [@bachelier1900], Albert Einstein ise 1905'te onları bir sıvıdaki parçacıklar için kullandı [@einstein1905]. Norbert Wiener 1923'te sürekli yollar üzerindeki ölçüyü kurdu [@wiener1923]. Raymond Paley, Wiener ve Antoni Zygmund 1933'te hemen hemen hiçbir yolun türevi olmadığını ispatladı [@paley1933b]; bir ispat @exr:bmc-paley1933 alıştırmasındadır. Paul Lévy'nin 1948 tarihli kitabı yolların kendilerine bakar [@levy1948].

Kısım 10.3'ün teoremi Andrey Kolmogorov ve Nikolai Chentsov'un adlarını taşır. Chentsov'un 1956 tarihli makalesi, yolları sıçrayabilen süreçlerin zayıf yakınsaklığı üzerinedir [@chentsov1956]. @exr:bmc-chentsov1956, sürekli yollar için bir moment ölçütü ispatlar.

## Buradan nereye

Sonraki bölüm bu yolların sıfırlarını, maksimumlarını ve adımlarının kesin büyüklüğünü inceler. Kısım 10.7, rastgele yürüyüşlerin limitini yollar uzayı üzerinde bir ifade olarak hazırlar. Stokastik analiz üzerine olan ciltler, integraller ve denklemlerin çözümleri için sürekli modifikasyonlara ihtiyaç duyar.

## Başka kitaplar

Peter Mörters ve Yuval Peres (2010) Lévy inşasından başlar ve yolların içine çok ileri gider [@morters2010]. Patrick Billingsley (1999) yollar uzaylarında zayıf yakınsaklığı ele alır [@billingsley1999]. Rick Durrett'in (2019) kitabında momentlerle inşa vardır [@durrett2019].

## Lean

Mathlib'de sonlu boyutlu dağılımlar için `ProbabilityTheory.IsPreBrownianReal` ve hemen hemen kesin olarak sürekli yollar için `ProbabilityTheory.IsBrownianReal` vardır. Moment koşulu `ProbabilityTheory.IsKolmogorovProcess`'tir. @exr:bmc-lean alıştırmasının sürümünde hiçbir süreklilik teoremi ve bir Brown hareketinin var olduğuna ilişkin hiçbir ispat bulmadık [@mathlib2026].
