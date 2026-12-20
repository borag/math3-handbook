---
title: Notlar
source: content/P1-probability/01-probability-spaces/notes.md
source_hash: "8719acd8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Olasılık şans oyunlarıyla başladı ve iki yüzyıl boyunca sonlu örnek uzaylar ile alanların geometrisi üzerinde yaşadı. 1777 tarihli Buffon'un iğnesi, bir olayın şansının alanlar oranı olduğu geometrik olasılığın ilk problemlerinden biridir [@buffon1777]. William Feller'in (1968) klasik kitabı bu erken hikâyenin büyük bölümünü kesikli örneklerle anlatır [@feller1968].

1900 dolaylarında, sonsuz sayıda sonucu olan problemler “eşit olasılıklı” ifadesinin güvenli bir rehber olmadığını gösterdi. Henri Lebesgue 1902'de, sayılabilir toplamsallıkla, aralıklardan çok daha fazla küme için bir uzunluk tanımladı [@lebesgue1902]. Üç yıl sonra Giuseppe Vitali, @sec:ps-vitali içindeki kümeyle, böyle bir uzunluğun doğrunun bütün alt kümelerini ölçemeyeceğini gösterdi [@vitali1905].

Andrey Kolmogorov 1933'te bu iki akımı birleştirdi [@kolmogorov1933]. Kısa kitabı, @def:probability-space içindeki gibi, olasılık uzayını toplam kütlesi 1 olan bir ölçü uzayı olarak tanımlar ve rastgele değişkenler ile sonsuz deneme dizileri teorisini bu zemin üzerine kurar. Patrick Billingsley (1995), bu çerçevenin ardındaki ölçü teorisini olasılıkla birlikte verir [@billingsley1995].

## Başka kitaplar

Charles Grinstead ve Laurie Snell (1997) simülasyondan ve sonlu modellerden başlar, birçok program içerir [@grinstead1997]. Joseph Blitzstein ve Jessica Hwang (2019), bu bölümün düzeyinde birçok çözümlü problem ve hikâye sunar [@blitzstein2019]. Geoffrey Grimmett ve David Stirzaker (2020), aksiyomları burada olduğu gibi ifade eder ve geniş bir örnek yelpazesinde kullanır [@grimmett2020]. Bir aralık üzerindeki düzgün olasılığın kurulması için N6 analiz dersini bekleyin ya da Billingsley'in (1995) ilk bölümlerini okuyun [@billingsley1995].

## Lean

Mathlib, Kolmogorov'un çerçevesini izler. Olasılık uzayı, σ-cebir olan `MeasurableSpace Ω` örneğine sahip bir `Ω` tipi ve `P univ = 1` diyen `IsProbabilityMeasure P` özelliğine sahip bir `P : Measure Ω` ölçüsüdür. @sec:ps-rules içindeki kurallar `MeasureTheory.measure_union`, `MeasureTheory.measure_mono` ve `MeasureTheory.measure_iUnion_le` gibi teoremlerdir ve @exr:ps-lean-union-bound sonuncusunu kullanır. Bir fark önemlidir: bir Mathlib ölçüsü, dış ölçüsü aracılığıyla her alt kümeye $[0, \infty]$ içinde bir değer verir ve sayılabilir toplamsallık ölçülebilir kümeler için geçerlidir.
