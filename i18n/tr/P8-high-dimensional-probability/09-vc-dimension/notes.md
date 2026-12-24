---
title: Notlar
source: content/P8-high-dimensional-probability/09-vc-dimension/notes.md
source_hash: "7f99d0d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Vladimir Vapnik ve Alexey Chervonenkis 1971'de büyüme fonksiyonunu tanıttı ve düzgün yasayı ispatladı [@vapnikchervonenkis1971]. İspatlarında ikinci örneklem ve @thm:vcu-sauer teoreminin daha zayıf bir biçimi vardır. Keskin sayıyı Norbert Sauer bir kombinatorik sorusu için [@sauer1972], Saharon Shelah ise bir mantık sorusu için buldu [@shelah1972]. Parçalanan kümelerin sayısı hakkındaki lemma Alain Pajor'un bir kitabındadır [@pajor1985]. Richard Dudley bu sınıfların adını koydu ve onların örtme sayılarını sınırladı [@dudley1978], David Haussler ise keskin mertebeyi buldu [@haussler1995].

Haussler ve Emo Welzl, @prop:vcu-net önermesini geometrideki arama problemleri için ispatladı [@hausslerwelzl1987]. Yarı doğrular için Aryeh Dvoretzky, Jack Kiefer ve Jacob Wolfowitz 1956'da her $N$ için geçerli üstel bir sınır ispatladı [@dvoretzky1956], Pascal Massart ise 1990'da en iyi sabiti buldu [@massart1990]. Büzülme ilkesi Michel Ledoux ve Michel Talagrand'ın kitabındadır [@ledouxtalagrand1991].

## Buradan nereye

Bölüm 10 bütün ölçekler için aynı anda ağlar kurar ve $\log N$ çarpanını @thm:vcu-uniform teoreminden kaldırır. C12 (Makine Öğrenmesinin Matematiği) @prop:vcu-learning önermesinden başlar.

## Başka kitaplar

Vershynin'in kitabında Bölüm 8 aynı konuyu işler [@vershynin2018]. Luc Devroye ve Gábor Lugosi kısa ve kesin bir anlatım verir [@devroyelugosi2001]. Aad van der Vaart ve Jon Wellner ampirik süreçlerin limit yasalarını ve supremumları ölçülebilir olmayan sınıfları işler [@vandervaartwellner1996].

## Lean

Mathlib'de sonlu aileler için parçalama `Finset.Shatters` olarak, boyut `Finset.vcDim` olarak ve Kısım 9.4'teki her iki sayma sonucu vardır [@mathlib2026]. Radon teoremi de vardır, ama Mathlib'de sonsuz bir sınıfın VC boyutu yoktur.
