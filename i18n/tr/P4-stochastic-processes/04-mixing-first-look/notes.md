---
title: "Notlar"
source: content/P4-stochastic-processes/04-mixing-first-look/notes.md
source_hash: "f0017c32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bir zincirin iki kopyasının bağlaşımı Wolfgang Doeblin'e dayanır ve P1'in notları bu hikâyeyi anlatır. David Aldous ve Persi Diaconis 1986'da, örneklerden biri üstten rastgele yere karma olmak üzere, durma zamanlarını kart karmaya getirdi [@aldousdiaconis1986]. Dave Bayer ve Persi Diaconis 1992'de, herhangi bir sayıda iki desteli karmadan sonra her sıranın kesin olasılığını buldu [@bayerdiaconis1992].

Jeff Cheeger 1970'te, kompakt bir manifold üzerindeki Laplasyenin en küçük pozitif özdeğerini izoperimetrik bir sabitle alttan sınırladı [@cheeger1970]. Gregory Lawler ve Alan Sokal 1988'de Markov zincirleri için bir biçimini ispatladı [@lawlersokal1988], Alistair Sinclair ve Mark Jerrum ise 1989'da böyle bir eşitsizliği, belirli örnekleyicilerin hızlı olduğunu göstermek için kullandı [@sinclair1989]. Metropolis algoritması, sıvıların simülasyonu üzerine 1953 tarihli bir makaledendir [@metropolis1953] ve genel biçimini 1970'te Keith Hastings verdi [@hastings1970].

## Buradan nereye

Bu cildin sonraki bölümleri sonlu kümeleri ve kesikli zamanı geride bırakır. Sürekli zamanlı zincirler bölümü $P^t$'nin yerine bir yarıgrup koyar; orada hiçbir zincir periyodik değildir ve tembelliğe gerek yoktur. P14 bu bölümü sürdürür: daha keskin bağlaşımlar, zincirlerin karşılaştırılması ve iki desteli karmanın gösterdiği, uzaklıktaki ani düşüş.

## Başka kitaplar

David Levin, Yuval Peres ve Elizabeth Wilmer (2017), çok daha fazla zincirle, konunun standart ders kitabını yazdı [@levin2017]. Aldous ve Diaconis'in (1986) makalesi American Mathematical Monthly'de çıktı [@aldousdiaconis1986].

## Lean

Mathlib'de iki ölçünün toplam varyasyon uzaklığı, simetrisi ve üçgen eşitsizliğiyle birlikte, `MeasureTheory.tvDist` olarak vardır ve @exr:mixt-lean-tv onu kullanır. Tersinir çekirdekler `ProbabilityTheory.Kernel.IsReversible`, simetrik bir matrisin gerçek özdeğerleri `Matrix.IsHermitian.eigenvalues`'dur. Mathlib'de bir zincirin karışma zamanı, güçlü durağanlık zamanı ya da iletkenliği olduğunu bilmiyoruz [@mathlib2026].
