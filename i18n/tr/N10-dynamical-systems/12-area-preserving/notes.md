---
title: Notlar
source: content/N10-dynamical-systems/12-area-preserving/notes.md
source_hash: "6819ca16"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré'nin üç cisim problemi üzerine uzun makalesi [@poincare1890], akışların kesitlerini, tekrarlamayı ve homoklinik noktaları ortaya koydu. Son makalesi [@poincare1912], dairesel halkanın burulma dönüşümleri için sabit nokta teoremini ifade etti. Bu teoremi Birkhoff ispatladı [@birkhoff1913a]. Birkhoff'un kitabı [@birkhoff1927], çevre uzunluğunu maksimum yaparak periyodik bilardo yörüngelerini buldu. Kolmogorov [@kolmogorov1954] değişmez simitlerin kalıcılığını duyurdu. Arnold [@arnold1963] bunu analitik Hamilton fonksiyonları için, Moser [@moser1962] ise pürüzsüz burulma dönüşümleri için ispatladı. Hénon ve Heiles [@henon1964], simitlerin dağılmasını bilgisayarda gördü. Chirikov [@chirikov1979], standart dönüşümü ve rezonansların örtüşmesini inceledi. Greene [@greene1979], son altın çemberin yerini belirledi. MacKay ve Percival [@mackay1985] ile Mather [@mather1984], ötesinde hiçbir değişmez çemberin bulunmadığı sınırları ispatladı. Bunimovich [@bunimovich1979], stadyumun ergodik olduğunu ispatladı. Meiss konunun bir derlemesini verir [@meiss1992].

## Buradan nereye

C20, Yerin ve Göğün Matematiği, KAM teoremini gezegenlerin hareketine uygular. Stadyumun ve hiperbolik bilardoların ergodik teorisi N16'nın konusudur.

## Başka kitaplar

[@arnold1989], Hamilton mekaniğini, simplektik geometriyi ve KAM teoremini ele alır. [@moser1973], burulma teoremini kararlı ve rastgele hareketlerle birlikte ispatlar. [@katok1995] burulma dönüşümlerini ve bilardoları, [@tabachnikov2005] bilardoları, [@guckenheimer1983] ise zorlanmış osilatörlerin Poincaré dönüşümlerini ele alır.

Mathlib'de [@mathlib2026], `Matrix.symplecticGroup`, @def:apm-symplectic-matrix tanımındaki gruptur; yalnızca $J$'nin işareti zıttır. `SymplecticGroup.mem_iff'`, $M^{\mathsf T} J M = J$ koşulunu verir. `SymplecticGroup.symplectic_det`, $\det M$'nin tersinir bir eleman olduğunu söyler. `Matrix.det_fin_two` ve `Matrix.det_fin_two_of`, $2 \times 2$ determinantları hesaplar (@exr:apm-lean). @thm:apm-recurrence teoremi `MeasureTheory.MeasurePreserving.exists_mem_iterate_mem` ifadesidir. $n$ üzerindeki sınırı ise `MeasureTheory.MeasurePreserving.exists_mem_iterate_mem_of_measure_univ_lt_mul_measure` ifadesidir. @thm:apm-generating-function ve @thm:apm-kam henüz Mathlib'de yoktur.
