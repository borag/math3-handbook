---
title: Notlar
source: content/P7-mathematical-statistics/01-models-sufficiency/notes.md
source_hash: "832b87e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ronald Fisher yeterliliği 1922'de adlandırdı: aynı örneklemden elde edilen başka hiçbir istatistik parametre hakkında daha çok bilgi vermez [@fisher1922]. Jerzy Neyman 1935'te bir çarpanlara ayırma teoremi yayımladı [@neyman1935]. Georges Darmois, Edwin Pitman ve Bernard Koopman, hangi ailelerin her örneklem büyüklüğü için kısa bir yeterli istatistiği olduğunu sordu [@darmois1935; @pitman1936; @koopman1936]. Paul Halmos ve Leonard Savage genel biçimi ölçü teorisiyle ispatladı [@halmossavage1949]. Erich Lehmann ve Henry Scheffé tamlığı tanıttı [@lehmann1950]. Debabrata Basu ve Raghu Raj Bahadur'un adlarını taşıyan teoremler 1955 ve 1957 tarihli makalelerle ilişkilendirilir [@basu1955; @bahadur1957].

## Buradan nereye

Bölüm 2 yeterli istatistikleri karar problemlerinde, Bölüm 3 tam istatistikleri yansız kestiriciler için, Bölüm 4 ise @sec:smod-conditional kısmındaki koşullu dağılımları testler için kullanır.

## Başka kitaplar

Lehmann ve Casella aynı konuları kestiricilere yönelik olarak [@lehmann1998], Lehmann ve Romano ise testlere yönelik olarak ele alır [@lehmannromano2022].

## Lean

Mathlib'de düzenli koşullu dağılımlar `ProbabilityTheory.condDistrib`, tek parametre için log-normalleştirici ise `ProbabilityTheory.cgf` adıyla vardır [@mathlib2026]. Yeterli, tam ya da yardımcı istatistikler yoktur.
