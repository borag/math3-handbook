---
title: Notlar
source: content/N6-measure/01-riemann-not-enough/notes.md
source_hash: "7d2bda30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann integrali 1867'de, Riemann'ın trigonometrik seriler üzerine tezinde ortaya çıktı [@riemann1867]. Sınırları birkaç yıl içinde görüldü. Henry Smith 1875'te pozitif uzunlukta, hiçbir yerde yoğun olmayan bir küme kurdu [@smith1875]. Bu, @fig:riem-volterra ile gösterilen şişman Cantor kümesidir. Vito Volterra 1881'de böyle bir kümeyi, türevi sınırlı ama Riemann integrallenebilir olmayan bir fonksiyon için kullandı [@volterra1881]. Thomas Hawkins, bu örneklerin, trigonometrik seriler teorisinin ve içerik incelemesinin ölçüye nasıl yol açtığını izler [@hawkins1970].

Henri Lebesgue ölçüsünü ve integralini 1902 tarihli tezinde tanımladı [@lebesgue1902]. Ölçü problemini @exr:riem-lebesgue-problem ile verilen biçimde ortaya koydu ve onu ölçülebilir kümeler için çözdü. Her kümenin ölçülebilir olup olmadığı açık kaldı. 1904 tarihli dersleri integrali, @fig:riem-opening içindeki gibi, görüntü kümesini dilimleyerek açıklar ve Volterra'nın problemine çözümü verir [@lebesgue1904]. Giuseppe Vitali açık soruyu 1905'te @sec:riem-vitali ile ele alınan kümeyle yanıtladı [@vitali1905].

Felix Hausdorff 1914'te, sayılabilir bir küme çıkarıldığında kürenin dönmeler altında paradoksal olduğunu buldu [@hausdorff1914]. Stefan Banach 1923'te doğrunun ve düzlemin, bütün alt kümeler üzerinde sonlu toplamsal ve değişmez ölçüler taşıdığını gösterdi [@banach1923]. Alfred Tarski ile birlikte 1924'te @thm:riem-banach-tarski ile verilen paradoksu ispatladı [@banachtarski1924].

## Başka kitaplar

[@tao2011, Bölüm 1], N2 ve N3'te olduğu gibi Jordan içeriğinden başlar ve Vitali kümesiyle Lebesgue ölçüsünün neden bütün kümeler üzerinde tanımlanamayacağını gösterir. [@tomkowiczwagon2016] paradoksal ayrışımları ayrıntılı biçimde ele alır. Mathlib'de $\mathbb{R}$ üzerindeki Lebesgue ölçüsü `MeasureTheory.volume` ile, sayılabilir kümelerin sıfır ölçülü olması `Set.Countable.measure_zero` ile, öteleme altında değişmezlik ise `MeasureTheory.Measure.IsAddLeftInvariant` sınıfı ile ifade edilir [@mathlib2026].
