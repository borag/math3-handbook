---
title: Notlar
source: content/P3-probability-theory/13-brownian-motion/notes.md
source_hash: "d0fe3a37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Louis Bachelier, 1900'de Paris borsasındaki fiyatları adil oyunların bir limiti olarak modelledi ve normal artımları ile maksimumun dağılımını buldu [@bachelier1900]. Albert Einstein, 1905'te Brown hareketini moleküler çarpışmalarla açıkladı [@einstein1905]. Norbert Wiener, 1923'te sürekli yollar üzerindeki ölçüyü inşa etti [@wiener1923]. Raymond Paley, Wiener ve Antoni Zygmund, 1933'te yolların hiçbir yerde türevi olmadığını ispatladı [@paley1933b]. Paul Lévy, 1948 tarihli kitabında orta nokta inşasını ve süreklilik modülünü verdi [@levy1948]. Monroe Donsker, 1951'de değişmezlik ilkesini ispatladı [@donsker1951]. Aryeh Dvoretzky, Paul Erdős ve Shizuo Kakutani, 1961'de hiçbir yerde türevlenemezliğin kısa ispatını buldu [@dvoretzky1961].

## Buradan nereye

P4, Brown hareketini genel olarak inşa eder. Güçlü Markov özelliğini, hareketin kendisi için yansıma ilkesini, Blumenthal yasasını ve Donsker teoremini ispatlar. Lévy süreçlerine ilk bir bakış atar. P6, Itô integralini @thm:brown-quadratic-variation üzerine kurar ve difüzyonları inceler. P7, Kolmogorov-Smirnov testi için Brown köprüsünü kullanır. P8, Gauss süreçlerinin supremumlarını inceler. N16 ise Wiener ölçüsü üzerindeki kaydırmayı inceler.

## Başka kitaplar

Peter Mörters ve Yuval Peres (2010), bu bölümün yaptığı gibi Lévy inşasından başlayan, Brown hareketi üzerine tam bir derstir [@morters2010, Bölüm 1 ve 2]. Rick Durrett (2019), Brown hareketini ve rastgele yürüyüşlerle bağlantılarını tek bir bölümde ele alır [@durrett2019]. Patrick Billingsley (1999), Donsker teoremini ispatlar ve $C[0, 1]$ uzayını inceler [@billingsley1999]. William Feller (1968), yürüyüşler için yansıma ilkesini ve arksinüs yasalarını verir [@feller1968, Bölüm III].

## Lean

Mathlib'de Brown hareketi `Mathlib/Probability/BrownianMotion/Basic.lean` dosyasındadır. `ProbabilityTheory.IsPreBrownianReal`, @def:brown-brownian tanımının 1. maddesidir ve `IsBrownianReal` sürekli yolları ekler. `IsPreBrownianReal.hasIndepIncrements` ve `HasIndepIncrements.isPreBrownianReal_of_hasLaw`, @prop:brown-increments önermesinin iki yönüdür. `IsPreBrownianReal.covariance_eval`, $\min(s, t)$ kovaryansını verir. Ön Brown hareketleri için `neg`, `smul`, `shift` ve `inv`, zaman terslemesinin $0$'daki sürekliliği hariç tutulursa, @thm:brown-invariance teoreminin dört maddesidir. `ProbabilityTheory.IsGaussianProcess`, @def:brown-gaussian-process tanımıdır ve Gauss dağılımları `ProbabilityTheory.gaussianReal` ile `multivariateGaussian` olarak geçer. Lévy inşası, karesel değişim, hiçbir yerde türevlenemezlik ve yürüyüş için yansıma ilkesi (@thm:brown-levy-construction, @thm:brown-quadratic-variation, @thm:brown-nowhere-differentiable, @thm:brown-walk-reflection) henüz Mathlib'de yoktur.
