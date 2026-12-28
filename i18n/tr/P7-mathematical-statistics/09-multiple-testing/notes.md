---
title: Notlar
source: content/P7-mathematical-statistics/09-multiple-testing/notes.md
source_hash: "277ed0bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Marcus, Peritz ve K. R. Gabriel kapanış ilkesini 1976'da [@marcus1976], Holm yöntemini 1979'da [@holm1979] yayımladı. Benjamini ve Yekutieli, Seeger'in Simes eşitliğini daha 1968'de ispatladığını bildirir [@benjaminiyekutieli2001]; Simes onu 1986'da yayımladı [@simes1986]. 1988'de Hochberg ve Hommel, tek tek hipotezler için en az Holm'unki kadar, bazen de daha çok reddeden kurallar yayımladı [@hochberg1988; @hommel1988]. Sarkar eşitsizliği, pozitif bağımlı değişkenlerin bir sınıfı için ispatladı [@sarkar1998]. Simes, $\frac{q k}{m}$ sayılarıyla yukarı adımlı kuraldan da, veriyi araştırmanın bir yolu olarak söz etmişti. Benjamini ve Hochberg 1995'te onun yanlış keşif oranını denetlediğini gösterdi [@benjaminihochberg1995]. İki yönlü testler için Reiner-Benaim 2007'de bu oran için üst sınırlar verdi [@reinerbenaim2007].

## Buradan nereye

Kısım 10.7 zayıf etkilere geri döner: örneklem büyüdükçe küçülen etkiler karşısındaki gücü bulur. P18 kitabı e-değerlerini, çevrimiçi testleri ve oranı yapay değişkenlerle denetleyen knockoff yöntemini ele alır [@barbercandes2015]. Testlerin bağımlılığı biliniyorsa kritik sayılar ona uyarlanabilir [@fithianlei2022].

## Başka kitaplar

Lehmann ve Romano kapalı testi, Holm yöntemini ve yanlış keşif oranını ele alır [@lehmannromano2022].

## Lean

Mathlib'de `MeasureTheory.measure_mono` ve birleşim sınırı `MeasureTheory.measure_iUnion_le` vardır [@mathlib2026]. Birçok test için kurallar ve bunların hata oranları orada yoktur.
