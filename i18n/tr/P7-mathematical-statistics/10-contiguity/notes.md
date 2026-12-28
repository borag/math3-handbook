---
title: Notlar
source: content/P7-mathematical-statistics/10-contiguity/notes.md
source_hash: "b949b720"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bu tarihçe, Aad van der Vaart'ın Le Cam'ın çalışmaları üzerine derlemesini izler [@vandervaart2002]. Lucien Le Cam yerel asimptotik normalliği ve bitişikliği 1960 tarihli bir makalede tanıttı [@lecam1960a]. Makale birinci ve üçüncü lemmayı içerir, ama ayrı lemmalar olarak değil. Bunlar, Jaroslav Hájek ve Zbyněk Šidák'ın 1967 tarihli kitabıyla yaygın olarak tanındı [@hajeksidak1967]; yazarlar onları rank testlerinin gücü için kullandı. Deneylerin limitleri, Le Cam'ın 1972 tarihli makalesinin konusudur [@lecam1972]. Van der Vaart, [@vandervaart1997] içinde anlattığı gibi, onun ana sonucunu rastgeleleştirilmiş kestiricilerle 1991'de ifade etti [@vandervaart1991].

## Buradan nereye

Bölüm 11 bitişikliği sonsal dağılımlar için, Bölüm 12 ise limit deneyi kestiriciler üzerindeki sınırlar için kullanır.

## Başka bir kitap

Van der Vaart'ın kitabında [@vandervaart1998] bitişiklik, yerel asimptotik normallik, deneylerin limitleri ve testlerin etkinliği üzerine bölümler vardır. Le Cam'ın kitabı [@lecam1986] deneyleri çok daha genel bir biçimde ele alır [@vandervaart2002].

## Lean

Mathlib'de `MeasureTheory.Measure.rnDeriv` yoğunluğu, düzgün integrallenebilirlik `MeasureTheory.UniformIntegrable` ve olasılıkta yakınsaklık `MeasureTheory.TendstoInMeasure` vardır [@mathlib2026]. Bitişiklik, Le Cam'ın lemmaları ve yerel asimptotik normallik orada yoktur.
