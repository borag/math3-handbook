---
title: "Notlar"
source: content/N15-several-complex-variables/09-coherent-sheaves/notes.md
source_hash: "074ceb6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Oka'nın ispatı 1950'de, bir dizinin yedinci makalesinde yayımlandı. Son sayfası, el yazmasının 15 Ekim 1948'de alındığını söyler [@oka1950]. Cartan'ın makalesi aynı ciltte onun ardından gelir. Cartan, 1944'te iki problem ortaya koyduğunu, Oka'nın bunların birincisini 1948'de çözdüğünü ve kendisinin bu problemin daha basit bir çözümünü verdiğini yazar. Birinci problem @thm:ochr-oka, ikincisi @thm:ochr-cartan teoremidir. Oka'nın ikincisinin de bir çözümüne sahip göründüğünü ekler [@cartan1950].

1955'te Serre, herhangi bir halka demeti üzerinde koherent modül demetlerini tanımladı ve bunları cebirsel varyeteler için kullandı. Makalesi @thm:ochr-serre teoremini içerir [@serre1955]. Grauert, has dönüşümler altındaki direkt görüntüler üzerine teoremi 1960'ta, halkalarında nilpotent elemanlar olabilen karmaşık analitik uzaylar için ispatladı [@grauert1960].

## Buradan nereye

Bölüm 10 koherent demetlerin kohomolojisini hesaplar ve birçok bölge üzerinde bunun sıfır olduğunu ispatlar. @sec:ochr-syzygies kısmındaki çözülümleri ve @sec:ochr-finite kısmındaki direkt görüntüleri kullanır. Bölüm 12 ideal demetlerini kullanır. G13, şemalar için koherent demetleri geliştirir. Noether şemaları için, afin açık kümeler üzerindeki fonksiyon halkaları Noether halkalarıdır ve bu bölümdeki sonluluk daha kolay elde edilir.

## Başka kitaplar

Grauert ve Remmert, kitaplarının ilk bölümlerinde koherent demetleri ve sonlu dönüşümleri ele alır [@grauertremmert1984]. Hörmander, yerel teori üzerine bölümünde Oka koherentlik teoremini alt modüller için ispatlar [@hormander1990]. Demailly'nin ikinci bölümünde Oka'nın ve Cartan'ın teoremleri ile karmaşık analitik uzaylar vardır [@demailly2012].

## Lean

Mathlib'de, `SheafOfModules.IsFinitePresentation` ve `SheafOfModules.IsQuasicoherent` yüklemleriyle, bir halka demeti üzerindeki modül demetleri vardır [@mathlib2026]. Sonlu üreteçli modüller `Module.Finite`'tir. Orada, @def:ochr-coherent anlamında koherent demetlerin bir tanımını ve Oka koherentlik teoreminin herhangi bir biçimini bilmiyoruz.
