---
title: "Notlar"
source: content/P4-stochastic-processes/13-donsker/notes.md
source_hash: "ba5cc7f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Paul Erdős ve Mark Kac (1946), maksimum gibi, bağımsız değişkenlerin toplamlarının fonksiyonelleri için limit yasalarını inceledi [@erdoskac1946]. Bu bölümde “değişmezlik ilkesi” adını taşıyan planı izliyoruz: limitin bütün adımlar için aynı olduğunu gösterin ve onu tek bir adım türü için hesaplayın. Monroe Donsker (1951) yollar için bir limit teoremi ispatladı [@donsker1951]. Yuri Prokhorov (1956) metrik uzaylar üzerindeki zayıf yakınsaklığı kompaktlığa bağladı [@prokhorov1956] ve aynı yıl Anatoliy Skorokhod sıçramalı yolları ele aldı [@skorokhod1956].

Varyansı sonlu, bağımsız ve aynı dağılımlı adımlar için yinelenmiş logaritma yasası Philip Hartman ve Aurel Wintner'a (1941) aittir [@hartmanwintner1941]. Volker Strassen (1964) bunun için bir değişmezlik ilkesi ispatladı [@strassen1964]. @sec:dnsk-lil kısmındaki, bir gömmeyle yapılan ispat bu türdendir.

## Buradan nereye

P7, ampirik sürecin yakınsaklığını testler ve güven bantları için kullanır. P6, difüzyonların ayrık yaklaşımları için yolların limitlerine ihtiyaç duyar. Orada limit bir stokastik diferansiyel denklemin çözümüdür ve ispatın planı aynıdır: sıkılık, sonra sonlu boyutlu dağılımlar ya da limitin başka bir betimlemesi.

## Başka kitaplar

Patrick Billingsley'nin kitabı, $C[0, 1]$'de ve sıçramalı yolların $D[0, 1]$ uzayında zayıf yakınsaklık üzerine standart metindir [@billingsley1999]. Peter Mörters ve Yuval Peres'in kitabı Brown hareketini daha geniş ele alır [@morters2010].

## Lean

Mathlib'de sıkı ölçü kümeleri (`MeasureTheory.IsTightMeasureSet`) ve iki yönde de Prokhorov teoremi vardır: `isCompact_closure_of_isTightMeasureSet` ve `MeasureTheory.isTightMeasureSet_of_isCompact_closure`. Olasılık ölçülerinin zayıf yakınsaklığını `MeasureTheory.ProbabilityMeasure.tendsto_iff_forall_integral_tendsto`, fonksiyonların kompakt kümelerini `BoundedContinuousFunction.arzela_ascoli` betimler. Donsker teoreminin, Skorokhod gömmesinin ya da yinelenmiş logaritma yasasının Mathlib'de bir sürümünü bilmiyoruz [@mathlib2026].
