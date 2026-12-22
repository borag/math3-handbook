---
title: "Notlar"
source: content/P4-stochastic-processes/01-kolmogorov-extension/notes.md
source_hash: "7293ca71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Percy John Daniell, 1918 ve 1919'da, sonsuz sayıda boyuttaki integralleri sonlu sayıda boyuttaki tutarlı integrallerden kurdu [@daniell1918; @daniell1919]. Andrey Kolmogorov, genişleme teoremini gerçek koordinatlar ve herhangi bir indis kümesi için, olasılığı ölçü teorisinin bir parçası yapan 1933 tarihli kitabında ispatladı [@kolmogorov1933]. Cassius Ionescu Tulcea, 1949'da, çekirdeklerin diziler üzerinde bir dağılım tanımladığını, hiçbir topoloji kullanmadan ispatladı [@ionescutulcea1949]. Joseph Doob'un 1953 tarihli kitabı sürekli zamanlı süreçlerin teorisini bu zemin üzerine kurdu ve @sec:kext-countable kısmının problemini ayrılabilir versiyonlarla karşıladı [@doob1953]. Bruno de Finetti teoremini 1937 tarihli makalesinde verdi [@definetti1937]. Bir Polonya uzayı üzerindeki her dağılımın sıkı olduğunu söyleyen Ulam lemması, Billingsley'nin kitabındadır [@billingsley1999, Bölüm 1].

## Buradan nereye

Bölüm 2, Markov zincirlerini Ionescu-Tulcea teoremiyle kurar, Bölüm 9 ise Gauss süreçlerini inceler. Bölüm 10, @prop:kext-continuous-not-measurable ile ortaya çıkan engeli sürekli modifikasyonlarla aşar.

## Başka kitaplar

Patrick Billingsley (1995) genişleme teoremini ispatlar ve çarpım σ-cebirinin neyi göremediğini inceler [@billingsley1995, Kısım 36-38]. Rick Durrett (2019) teoremi gerçek diziler için ispatlar ve değiştirilebilir dizileri geriye doğru martingallerle ele alır [@durrett2019, Ek A ve Bölüm 4].

## Lean

Mathlib'de projektif aileler, @def:kext-projective-family tanımı için, `MeasureTheory.IsProjectiveMeasureFamily` olarak vardır. @thm:kext-extension, `isProjectiveLimit_projectiveLimit` ile birlikte, `MeasureTheory.projectiveLimit`'tir ve tekliği, @exr:kext-lean-unique alıştırmasının kullandığı `IsProjectiveLimit.unique`'tir. Dağılımların çarpımı, `isProjectiveLimit_infinitePi` ile birlikte, `Measure.infinitePi`'dir. Sonlu boyutlu dağılımların bir dağılımı belirlediği ifadesi, @prop:kext-fdd-determine önermesi için, `isProjectiveLimit_map` ile birlikte, `ProbabilityTheory.map_eq_iff_forall_finset_map_restrict_eq`'tir. Ionescu-Tulcea teoremi, @thm:kext-ionescu-tulcea için, `Kernel.isProjectiveLimit_trajFun` ve `Kernel.condExp_traj` ile birlikte, `ProbabilityTheory.Kernel.traj`'dır. @thm:kext-countable-coordinates, @prop:kext-continuous-not-measurable ve de Finetti teoremi Mathlib'de yoktur.
