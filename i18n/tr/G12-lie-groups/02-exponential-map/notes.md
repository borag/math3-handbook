---
title: "Notlar"
source: content/G12-lie-groups/02-exponential-map/notes.md
source_hash: "393355af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Formülün hikâyesi [@achillesbonfiglioli2012] kaynağında anlatılır. Schur'un 1890'da çarpım için, terimleri bir özyinelemeyle bulunan yakınsak bir serisi vardı. Campbell [@campbell1897], Baker [@baker1905] ve Hausdorff (1906), gittikçe daha tam ispatlarla, $\log(e^x e^y)$'nin parantezlerin bir toplamı olduğunu gösterdi. Açık seri @eq:gexp-dynkin, 1947'de Dynkin'e aittir [@dynkin1947b]. Goldberg her kelimenin katsayısını buldu [@goldberg1956]. Onun sonucu @exr:gexp-goldberg alıştırmasıdır.

Hilbert'in beşinci problemi 1900'deki konuşmasındandır [@hilbert1902b]. Von Neumann 1929'da, matrislerin kapalı bir grubunun bir Lie grubu olduğunu gösterdi [@vonneumann1929] ve 1933'te problemi kompakt gruplar için çözdü [@vonneumann1933]. 1952'de Gleason [@gleason1952] ile Montgomery ve Zippin [@montgomeryzippin1952] onu yerel olarak Öklidyen olan bütün gruplar için çözdü. Gleason'ın makalesi küçük alt grupları olmayan gruplar hakkındadır. Yamabe, yerel kompakt gruplar için teoremi 1953'te tamamladı [@yamabe1953].

@exr:gexp-zassenhaus alıştırmasının komütatör argümanı, Zassenhaus'un ayrık matris grupları hakkındaki bir makalesine dayanır [@zassenhaus1938].

## Buradan nereye

Bölüm 3, kapalı bir alt grubun bir Lie grubu olduğunu ispatlamak için bu bölümün koordinatlarını kullanır. Bölüm 4, Lie cebirlerinin bir homomorfizmasını grupların bir homomorfizmasına çevirir ve orada @cor:gexp-local-group yerel kısımdır. Bölüm 6, @thm:gexp-continuous-smooth teoremini temsiller için kullanır. Bölüm 11, @prop:gexp-nilpotent önermesini, üstel dönüşümü bir difeomorfizma olan gruplar için kullanır.

## Başka kitaplar

[@hall2015, Bölüm 5], formülü matris grupları için, önce integral biçiminde ispatlar. [@duistermaatkolk2000, Bölüm 1], $\exp$'in türevini ve logaritmik koordinatlarda çarpımı bütün Lie grupları için ele alır. [@knapp2023, Ek B], onu Lie'nin üçüncü teoremine giden yolda kullanır. [@tao2014, Bölüm 2-6], Gleason ve Yamabe'nin teoreminin tam bir ispatıyla, Kısım 2.7'nin kaynağıdır. Mathlib'de [@mathlib2026] normlu bir cebirin üsteli `NormedSpace.exp`'tir ve `NormedSpace.exp_add_of_commute`, böyle cebirler için @lem:gexp-commuting lemmasıdır.
