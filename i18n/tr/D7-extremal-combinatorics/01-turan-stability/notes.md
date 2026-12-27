---
title: Notlar
source: content/D7-extremal-combinatorics/01-turan-stability/notes.md
source_hash: "0e39027d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

H. Rademacher @thm:tstb-rademacher sonucunu 1941'de ispatladı ve yayımlamadı. P. Erdős kısa bir ispat verdi ve ayrıt sayısı $\frac{n^2}{4}$ sayısından birkaç fazla olan çizgelere geçti [@erdos1962]. J. W. Moon ve L. Moser eşitsizliklerini 1962'de yayımladı [@moonmoser1962]. L. Lovász ve M. Simonovits, ayrıt sayısı Turán sayısının birkaç üstünde olan çizgeler için tam alt çizgelerin en küçük sayısını buldu [@lovaszsimonovits1983].

@sec:tstb-majorization kısmındaki inşa Erdős'e aittir. Erdős ve Simonovits ekstremal çizgelerin kararlılığını 1966 dolaylarında buldu ve Simonovits bunu kesin ekstremal çizgeleri bulan bir yönteme dönüştürdü [@simonovits1968]. Z. Füredi @sec:tstb-furedi kısmındaki kısa ispatı 2015'te yayımladı [@furedi2015]. B. Andrásfai, P. Erdős ve V. T. Sós en küçük derece hakkındaki teoremi 1974'te ispatladı [@andrasfai1974]. @sec:tstb-minimum-degree kısmındaki ispat S. Brandt'ı izler [@brandt2003]. A. E. Brouwer, $K_{r+1}$ içermeyen ve $r$-parçalı olmayan bir çizgenin en büyük ayrıt sayısını loto sayıları üzerine bir raporda buldu [@brouwer1981].

Erdős, üçgen içermeyen bir çizgenin iki parçalı bir çizgeden ne kadar uzak olabileceğini sordu ve $\frac{n^2}{25}$ sanısını ortaya attı. @sec:tstb-bipartite-distance kısmındaki sınırları R. Faudree, J. Pach ve J. Spencer ile birlikte 1988'de ispatladı [@erdosfaudree1988]. J. Balogh, F. C. Clemen ve B. Lidický $\frac{n^2}{23.5}$ sınırını 2021'de ispatladı [@balogh2021]. @exr:tstb-pentagon-map alıştırmasındaki sonuç R. Häggkvist'e aittir [@haggkvist1982]. @exr:tstb-large-cut alıştırmasındaki sınır C. S. Edwards'a aittir [@edwards1973].

## Buradan nereye

Bölüm 2 tam çizgelerden bütün yasaklı çizgelere geçer. Her yasaklı çizge ve hiperçizge için aşırı doygunluğu gösterir ve Erdős, Stone ve Simonovits'in teoremini ispatlar. Bölüm 5, bütün yasaklı çizgeler için kararlılık teoremini @thm:tstb-stability sonucundan çıkarma lemmasıyla elde eder. Bölüm 10'da, @sec:tstb-bipartite-distance kısmındaki en iyi sınırların bulunmasını sağlayan bayrak cebirleri yöntemi vardır. Bölüm 11 kararlılığı çizgelerin limitleriyle yeniden ispatlar. Bölüm 12, üçgen içermeyen çizgelerin hemen hemen hepsinin iki parçalı olmaya yakın olduğunu göstermek için @lem:tstb-far sonucunu kullanır.

## Başka kitaplar

[@bondy2008, Bölüm 12] Turán teoremini bağımsız kümeler ve klikler hakkındaki sonuçlar arasında ele alır, [@zhao2023, Bölüm 1] ise yasaklı alt çizge problemini başlangıcından güncel araştırmalara kadar ele alır. Füredi'nin makalesi [@furedi2015] kısadır ve okunacak ilk araştırma makalesi olarak iyi bir seçimdir.

Mathlib'de Turán teoremi eşitlik durumuyla birlikte vardır: $0 < r$ koşulunu gerektiren `SimpleGraph.isTuranMaximal_iff_nonempty_iso_turanGraph`; ayrıt sayısı için sınır da vardır: `SimpleGraph.CliqueFree.card_edgeFinset_le` [@mathlib2026]. Andrásfai-Erdős-Sós teoremi `SimpleGraph.colorable_of_cliqueFree_lt_minDegree` adını taşır. İspatı, @sec:tstb-minimum-degree kısmındaki konfigürasyonu `SimpleGraph.IsFiveWheelLike` adıyla kullanır. Füredi'nin kararlılık hakkındaki teoremi ile Erdős ve Simonovits'in kararlılık hakkındaki teoremi Mathlib'de yoktur.
