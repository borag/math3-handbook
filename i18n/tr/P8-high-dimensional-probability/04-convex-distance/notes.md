---
title: Notlar
source: content/P8-high-dimensional-probability/04-convex-distance/notes.md
source_hash: "4688dfbd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Michel Talagrand dışbükey uzaklığı ve eşitsizliği 1995'te, çarpım uzayları üzerine uzun bir makalede yayımladı [@talagrand1995]. Oradaki uygulamalar arasında kutu paketleme, artan alt diziler, ilk geçiş zamanları ve rastgele toplamların normları vardır. 1996 tarihli daha kısa bir makale fikirleri açıklar [@talagrand1996]. Bu bölümdeki ispat onun tümevarımıdır.

Talagrand 1988'de işaretler küpü için bir ilk biçim elde etmişti [@talagrand1988]. Turlar ve kutular için önceki sınırlar martingallerden, Wansoo T. Rhee ile Talagrand'ın 1987 tarihli bir makalesinden geliyordu [@rheetalagrand1987]. @lem:tcd-squares içindeki $4$ sabiti, Donald Newman'ın kitabında Problem 57'de yer alır [@newman1982].

En uzun artan alt dizi hakkındaki soru Stanislaw Ulam'a aittir. Jinho Baik, Percy Deift ve Kurt Johansson limit dağılımını 1999'da buldu [@baikdeiftjohansson1999].

@sec:tcd-computing kısmındaki algoritma B. F. Mitchell, V. F. Dem'yanov ve V. N. Malozemov'a aittir [@mitchell1974].

## Buradan nereye

Bölüm 5 yoğunlaşmayı entropi ile ispatlar, en uzun artan zincir için de. Bölüm 6 rastgele bir matrisin normunun büyüklüğünü sınırlar.

## Başka kitaplar

Stéphane Boucheron, Gábor Lugosi ve Pascal Massart dışbükey uzaklığı ve uygulamalarını ayrıntılı olarak ele alır [@boucheron2013, Bölüm 7]. Michael Steele'in dersleri turların, eşlemelerin ve alt dizilerin olasılık teorisi üzerinedir [@steele1997].

## Lean

Mathlib'de Hamming uzaklığı `hammingDist` olarak, dışbükey örtüler `convexHull` olarak vardır [@mathlib2026]. Dışbükey uzaklık ve Talagrand eşitsizliği orada bulunamadı. @lem:tcd-exponent ve @prop:tcd-hull yeni bağlar olarak planlanmaktadır.
