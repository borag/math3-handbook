---
title: Notlar
source: content/N6-measure/13-hausdorff/notes.md
source_hash: "f45fc1e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Constantin Carathéodory 1914'te dış ölçüleri aksiyomlarla tanımladı, ölçülebilir kümeler için kendi testini verdi ve uzaydaki kümelerin doğrusal ölçüsünü küçük çaplı örtülerle kurdu [@caratheodory1914]. Bu doğrusal ölçü $\mathcal{H}^1$'dir.

Felix Hausdorff 1918'de bu yapıyı, çapın kuvvetlerini kullanarak, her $s > 0$ mertebesindeki ölçülere genişletti [@hausdorff1918]. Cantor kümesinin $\log 2/\log 3$ mertebesinde pozitif ve sonlu bir ölçüsü olduğunu gösterdi. Böylece boyutların tam sayı olması gerekmediği anlaşıldı.

P. A. P. Moran 1946'da, birbiriyle fazla çakışmayan benzer parçalardan kurulan kümelerin boyutunu $\sum_i r_i^s = 1$ denkleminin kökü olarak buldu [@moran1946]. John Hutchinson 1981'de büzülme dönüşümlerinin çekicisinin var ve tek olduğunu gösterdi ve açık küme koşulu altında @thm:haus-self-similar sonucunu ispatladı [@hutchinson1981].

## Buradan nereye

İzodiametrik eşitsizlik ve Bölüm 10'da ispatlanan türden bir örtü teoremi, $\kappa_n = 2^n/\alpha_n$ kesin sabitini verir [@mattila1995, Bölüm 4]. Geometrik ölçü teorisi, $\mathbb{R}^n$ içindeki eğrileri ve yüzeyleri $\mathcal{H}^1$ ve $\mathcal{H}^2$ ile ölçer. Cantor kümeleri N10 Dinamik Sistemler'de, sembolik dinamikte yeniden karşımıza çıkar. Bu tür kümeler üzerindeki değişmez ölçüler ise ergodik teori üzerine sonraki bir ciltte işlenir.

## Başka kitaplar

[@falconer2014, Bölüm 2 ile 4 arası], burada olduğu gibi sabit kullanmadan Hausdorff boyutunu ve kutu sayma boyutunu ve kütle dağılımı ilkesini işler. [@falconer2014, Bölüm 9], @thm:haus-self-similar sonucunu ispatlar. [@mattila1995, Bölüm 4] normalleştirilmiş ölçüyü kullanır ve izodiametrik eşitsizliği ispatlar. [@folland1999, Bölüm 11] ve [@steinshakarchi2005, Bölüm 7], Hausdorff ölçüsünü ve kendine benzer kümeleri kapsayan standart kitaplardır.

Mathlib'de Hausdorff ölçüsü `MeasureTheory.Measure.hausdorffMeasure` ile verilir, `μH[d]` diye yazılır ve sabit içermez [@mathlib2026]. Ölçü, `MeasureTheory.OuterMeasure.mkMetric` ile kurulur. Bu, `MeasureTheory.OuterMeasure.IsMetric` anlamında bir metrik dış ölçü olur ve `MeasureTheory.OuterMeasure.IsMetric.borel_le_caratheodory` teoremi @thm:haus-metric-borel sonucudur. `MeasureTheory.hausdorffMeasure_pi_real` teoremi, uzaklığı $d_\infty$ olan `ι → ℝ` tipinde $\mathcal{H}^n$ ölçüsünün Lebesgue ölçüsü olduğunu söyler. Orada sabit $1$'dir. Öklid uzayı $\mathbb{R}^n$ üzerinde ise $2^n/\alpha_n$ sabiti kalır. `MeasureTheory.hausdorffMeasure_real` teoremi, @prop:haus-lebesgue-line önermesinin 1. maddesidir. Boyut `dimH` ile verilir ve `hausdorffMeasure_of_lt_dimH` ile `hausdorffMeasure_of_dimH_lt`, @thm:haus-jump sonucunu boyutun iki yanında verir. @prop:haus-countable-stability için `dimH_iUnion`, `Set.Countable.dimH_zero` ve `LipschitzOnWith.dimH_image_le` vardır. `Real.dimH_of_nonempty_interior` ise açık kümelerin boyutunu verir. Mathlib'de kendine benzer küme ve kutu sayma boyutu yoktur.
