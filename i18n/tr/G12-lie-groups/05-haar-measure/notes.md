---
title: "Notlar"
source: content/G12-lie-groups/05-haar-measure/notes.md
source_hash: "0a1e719a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hurwitz 1897'de sürekli bir grubun değişmezlerini, ana örneği dönme grupları olmak üzere, grup üzerinde integral alarak kurdu [@hurwitz1897]. Weyl bu tür integralleri yarı basit grupların temsilleri için kullandı [@weyl1925]. Haar, sayılabilir tabanlı her yerel kompakt grup üzerinde değişmez bir ölçü kurdu [@haar1933]. Weil, bütün yerel kompakt gruplar için varlığı ve biricikliği ispatladı [@weil1940].

Crofton düzlemde rastgele çizilen doğruları inceledi [@crofton1868]. Stewart rastgele ortogonal matrisleri Householder yansımalarının çarpımları olarak yazdı [@stewart1980]. Diaconis ve Shahshahani, kompakt bir grubun bir alt grup zincirini kullanan bir algoritma verdi [@diaconisshahshahani1987]. Weingarten, büyük $n$ için elemanların çarpımlarının ortalamalarını bağımsız normal sayılarınkilerle karşılaştırdı [@weingarten1978]. Collins ve Śniady, rastgele bir üniter matrisin elemanlarının polinomları için, her $n$'de geçerli kesin formüller verir [@collinssniady2006].

## Başka kitaplar

[@knapp2023, Bölüm VIII] ve [@lee2013, Bölüm 16], Lie grupları ve manifoldlar üzerinde integrali ele alır. Kompakt gruplar için [@broeckertomdieck1985, Bölüm I] ve [@duistermaatkolk2000, Bölüm 3] kaynaklarına bakın.

Bazı yazarlar modüler fonksiyon adını bizim $\Delta_G$'mizin tersi için kullanır. Mathlib `MeasureTheory.Measure.modularCharacter` içinde böyle yapar [@mathlib2026]. Mathlib'de `MeasureTheory.Measure.haarMeasure` ve `haarMeasure_unique` de, `Haar/Quotient.lean` içinde bölüm uzayları üzerindeki ölçüler de vardır.

Bölüm 6 ortalamaları $SU(2)$ için, Bölüm 7 bütün kompakt gruplar için kullanır.
