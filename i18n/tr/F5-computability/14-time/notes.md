---
title: Notlar
source: content/F5-computability/14-time/notes.md
source_hash: "c78bdcb1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hartmanis ve Stearns, zaman hiyerarşisi teoremini 1965'te ispatladı [@hartmanis1965]. Aynı yıl Cobham polinom zaman sınıfını önerdi [@cobham1965] ve Edmonds polinom algoritmalara iyi algoritmalar dedi [@edmonds1965]. Cook 1971'de sağlanabilirlik probleminin tam olduğunu ispatladı [@cook1971], Karp 1972'de bu problemi birçok kombinatoryal probleme indirgedi [@karp1972] ve Levin teoremi bağımsız olarak buldu [@levin1973]. Fischer ve Rabin, Presburger aritmetiği için sınırlarını 1974'te ispatladı [@fischer1974]; Baker, Gill ve Solovay ise @thm:pnp-baker-gill-solovay ile verilen kâhinleri 1975'te buldu [@baker1975].

## Buradan nereye

D14, zaman hiyerarşisi teoremini ispatlar. Ayrıca alanı (bellek), rastgeleliği ve polinom hiyerarşisini ele alır. Polinom hiyerarşisi, Bölüm 10'daki aritmetik hiyerarşinin sınırlı biçimidir.

## Başka kitaplar

[@sipser2013, Bölüm 7 ve 9], Cook-Levin teoremini bir tabloyla ispatlar. [@arora2009, Bölüm 1 ile 3 arası], simülasyonları, hiyerarşileri ve göreceleştirmeyi daha yüksek bir düzeyde ele alır. [@mathlib2026] içinde birden çok yığınlı makineler olan `Turing.FinTM2` ve polinom zaman olan `Turing.TM2ComputableInPolyTime` vardır (@exr:pnp-lean).
