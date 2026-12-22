---
title: "Notlar"
source: content/G6-riemann-surfaces/02-branched-coverings/notes.md
source_hash: "b68b71e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann'ın Abel fonksiyonları üzerine 1857 tarihli makalesi [@riemann1857], cebirsel bir fonksiyonu, yaprakları dal noktalarındaki kesimler boyunca birleştirilmiş, düzlemin üzerine yayılmış bir yüzey olarak resmetti. Böyle bir yüzeyin cinsini dallanmasından saydı; Kısım 2.4'ün ispatladığı sayım budur. Puiseux, cebirsel bir fonksiyonun dallarını kritik bir noktanın yakınında 1850'de incelemişti [@puiseux1850]; @eq:brc-puiseux içindeki kesirli kuvvet serilerini ve köklerin her noktanın çevresindeki devirlerini kullandı.

Hurwitz sayımı 1891'de kesinleştirdi [@hurwitz1891a]. Küre üzerindeki, dal noktaları verilmiş bir yüzeyi, yapraklarının bu noktaların çevresindeki permütasyonlarıyla betimledi ve her tipten yüzeyleri saydı. Bu, varlık teoreminin @thm:brc-existence teoreminden sonra belirtilen biçimidir. 1893'te, cinsi $g \ge 2$ olan bir yüzeyin en çok $84 (g - 1)$ otomorfizması olduğunu ispatladı [@hurwitz1893]. Klein, Kısım 2.7'deki kuartiği ve onun $168$ simetrisini 1879'da [@klein1879], eliptik fonksiyonların $7$ mertebeli dönüşümü üzerine bir incelemede bulmuştu. Fricke, sınıra ulaşan ikinci bir yüzey buldu; cinsi $7$'dir ve $504$ otomorfizması vardır [@fricke1899]. Macbeath 1961'de sınıra sonsuz sayıda cins için ulaşıldığını ispatladı [@macbeath1961] ve 1965'te cinsi $7$ olan yüzeyi inceledi [@macbeath1965]. Levy'nin Klein kuartiği üzerine derlemesindeki denemeler [@levy1999] onun öyküsünü anlatır, Elkies [@elkies1999] ise aritmetiğini verir.

## Buradan nereye

Bölüm 3 bir yüzeyin üzerine diferansiyel formlar koyar ve meromorf bir diferansiyelin sıfırlarının sayısı eksi kutuplarının sayısının $2g - 2$ olduğunu göstermek için Riemann-Hurwitz formülünü kullanır. Bölüm 8 her kompakt Riemann yüzeyinin cebirsel bir fonksiyonun yüzeyi olduğunu ispatlar; bu, Kısım 2.6'nın varlık teoremini tamamlar. Bölüm 10 Klein kuartiğini yedigenlerle döşer ve onun $168$ otomorfizmalı grubu, $(2, 3, 7)$ üçgen grubunun bir bölüm grubu olarak yeniden ortaya çıkar.

Mathlib'de [@mathlib2026] bir örtü dönüşümü `IsCoveringMap`'tir. $\mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$ üstel fonksiyonu `Complex.isCoveringMap_exp` gereğince bir örtü dönüşümüdür. Yol yükseltme `IsCoveringMap.liftPath`'tir ve yol sınıflarının bir lif üzerindeki etkisi, yani @def:brc-monodromy tanımındaki monodromi, `IsCoveringMap.monodromy`'dir. Dallanmış örtüler, dereceleri ve Riemann-Hurwitz formülü henüz Mathlib'de değildir.

## Başka kitaplar

Ahlfors [@ahlfors1979, Bölüm 8], Kısım 2.5 ve 2.8'deki gibi, cebirsel bir fonksiyonun yüzeyini filizlerden ve devamdan kurar. Hatcher [@hatcher2002, Kısım 1.3], Kısım 2.6'da kullanılan örtü sınıflandırmasını ispatlar.
