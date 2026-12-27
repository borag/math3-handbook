---
title: Notlar
source: content/T8-diophantine-approximation/07-siegels-lemma/notes.md
source_hash: "ffec52cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Thue, teoremini 1909'da ispatladı [@thue1909] ve onu bugün kendi adını taşıyan denklemler için kullandı. Siegel, 1921'de basılan 1920 tarihli tezinde üssü düşürdü [@siegel1921a]. 1929'da lemmasını bizim kullandığımız biçimde ifade etti ve cinsi en az $1$ olan bir eğrinin yalnızca sonlu sayıda tam sayı noktası olduğunu gösterdi [@siegel1929]. Dyson [@dyson1947] ve Gelfond [@gelfond1960] $\sqrt{2n}$ değerine ulaştı. Roth 1955'te $2$ değerine ulaştı [@roth1955]. Bombieri ve Vaaler, Siegel lemmasının keskin biçimini 1983'te ispatladı [@bombierivaaler1983].

## Buradan nereye

Bölüm 8, Roth teoremini çok değişkenli polinomlarla ispatlar. Bölüm 10 Thue denklemlerini çözer ve @sec:dsie-polynomial kısmındaki açık polinomlar orada geri gelir. Mathlib'de [@mathlib2026] Siegel lemması `Int.Matrix.exists_ne_zero_int_vec_norm_le`, determinant ise `Polynomial.wronskian` adıyla bulunur; indeks ve Thue teoremi orada yoktur.

## Başka kitaplar

Schmidt [@schmidt1980, Bölüm V], Roth teoremini bu bölümdeki indeksle ispatlar. Bombieri ve Gubler [@bombierigubler2006, Bölüm 2 ve 6], sayı cisimleri üzerinde Siegel lemmasını ve yüksekliklerle Roth teoremini ele alır. Cassels'ta [@cassels1957, Bölüm VI] Roth teoreminin kısa bir ispatı vardır.
