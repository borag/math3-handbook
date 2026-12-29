---
title: Notlar
source: content/C7-combinatorial-optimization/07-total-unimodularity/notes.md
source_hash: "e55a2f23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dantzig, Fulkerson ve Johnson 1954'te büyük bir gezgin satıcı problemini çözmek için fazladan eşitsizlikleri olan doğrusal programlar kullandı [@dantzigfulkersonjohnson1954]. 1956 tarihli aynı ciltteki iki makale, programlarının köşeleri tam sayılı olan matrisler üzerinedir. Hoffman ve Kruskal Kısım 7.3'ün teoremini ispatladı [@hoffmankruskal1956], Heller ve Tompkins ise iki satır sınıflı bir koşulu inceledi [@hellertompkins1956]. Bütün satır kümeleri için boyama testi, Ghouila-Houri'nin 1962 tarihli bir notundandır [@ghouilahouri1962]. Camion 1965'te başka karakterizasyonlar verdi [@camion1965]. Seymour ayrışımını 1980'de yayımladı [@seymour1980].

Gomory algoritmasını 1958'de duyurdu [@gomory1958]. Chvátal'ın 1973 tarihli makalesi aynı kesmelere eşitsizlikleri ispatlamanın bir yolu olarak bakar ve turlar üzerine teoremi içerir [@chvatal1973a]. Land ve Doig dallanmayı 1960'ta betimlemişti [@land1960]. Geoffrion'un Lagrange gevşetmesi üzerine makalesi 1974 tarihlidir [@geoffrion1974]. Crowder, Johnson ve Padberg 1983'te büyük 0/1 programlarını örtü eşitsizlikleriyle çözdü [@crowderjohnsonpadberg1983]. Padberg ve Rinaldi 1991'de gezgin satıcı problemi için yazdıkları programda dal ve kesme adını kullandı [@padbergrinaldi1991].

## Buradan nereye

C33, kesmeler ve turlar teorisini ve dal ve kesme yöntemini sürdürür. Kafesleri ve bilinmeyen sayısı sabitken Lenstra'nın algoritmasını da içerir. D24 kesme düzlemlerini ispatlar olarak inceler: yuvarlanmış eşitsizliklerle bir ispat ne kadar uzun olmak zorundadır? Bu ciltte Bölüm 8, iki matroidin kesişimi için iki küme zincirinin matrisini kullanır. Kısım 12.6, Lagrange fiyatlarını turlara uygular: kolay problem, bir ayrıtı fazla olan bir kapsayan ağaçtır ve her köşenin bir fiyatı vardır. Kısım 12.9, turları dal ve kesme yöntemiyle çözer.

## Başka kitaplar

[@schrijver1986] tümüyle unimodülerliği Bölüm 19-21'de, kesme düzlemlerini Bölüm 23'te, dal ve sınır yöntemi ile Lagrange gevşetmesini Bölüm 24'te işler. [@kortevygen2018] tümüyle unimodülerliği, kesme düzlemlerini ve Lagrange gevşetmesini Bölüm 5'te içerir. Wolsey'in kitabı, Bölüm 7-10'da dal ve sınır yöntemini, kesme düzlemlerini, güçlü eşitsizlikleri ve Lagrange dualitesini, uygulamadan birçok modelle kapsar [@wolsey2020].

Mathlib'de `Matrix.IsTotallyUnimodular` tanımı ve @lem:tuni-operations içindeki işlemler vardır, örneğin `Matrix.IsTotallyUnimodular.transpose` ve `Matrix.fromRows_one_isTotallyUnimodular_iff` [@mathlib2026]. Bulabildiğimiz kadarıyla Hoffman ve Kruskal teoremi ile Ghouila-Houri teoremi orada yoktur.
