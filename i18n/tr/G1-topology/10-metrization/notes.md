---
title: Notlar
source: content/G1-topology/10-metrization/notes.md
source_hash: "0d00613d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pavel Urysohn 1924'te, sayılabilir tabanlı normal bir uzayın Hilbert küpüne gömüldüğünü ispatladı. Makale, ölümünden sonra 1925'te yayımlandı [@urysohn1925a]. Andrey Tychonoff 1926'da, sayılabilir tabanlı regüler bir uzayın normal olduğunu fark etti. Dolayısıyla regülerlik yeterlidir [@tychonoff1926]. Jean Dieudonné 1944'te parakompakt uzayları tanımladı ve parakompakt Hausdorff uzaylarının normal olduğunu ispatladı [@dieudonne1944]. A. H. Stone 1948'de her metrik uzayın parakompakt olduğunu ispatladı [@stone1948para]. İspatı uzundu. Mary Ellen Rudin, 1969'da bir sayfalık bir notta Kısım 4'teki kısa ispatı verdi [@rudin1969].

Üç matematikçi genel metriklenebilirlik problemini kısa bir sürede çözdü. Jun-iti Nagata 1950'de [@nagata1950] ve Yuri Smirnov 1951'de [@smirnov1951dokl], σ-yerel sonlu tabanlarla teoremi ayrı ayrı ispatladı. R. H. Bing ise σ-ayrık tabanlarla kendi teoremini 1951'de ispatladı [@bing1951]. Bing'in makalesi, @exr:metz-bing-paper içindeki koleksiyon bakımından normal uzayları da tanımladı. Smirnov, yerel teoremi 1951'de metriklenebilirlik problemi üzerine yazdığı bir derlemede ispatladı [@smirnov1951].

## Buradan nereye

@thm:metz-countable-product içindeki metrik, $\mathbb{N}^{\mathbb{N}}$ kümesini tam metrik uzay yapar. Bu, betimleyici küme teorisinin Baire uzayıdır ve Bölüm 11 tam metrikleri inceler. G4 Manifoldlar cildinde bir manifold, @exr:metz-manifold gereğince metriklenebilirdir. Parakompakt uzaylar üzerindeki birimin ayrışımları, bir manifold üzerindeki yerel yapıları Riemann metriği gibi global yapılara yapıştırır. Uzun doğru, bir manifold tanımındaki ikinci sayılabilirliğin bir formalite olmadığını gösterir. Fonksiyonel analizde, sonsuz boyutlu bir Banach uzayının zayıf topolojisi metriklenebilir değildir. Ayrılabilir bir uzayın dualinin birim yuvarında zayıf-$*$ topolojisi metriklenebilirdir. Bu, Kısım 2'de kullanılan türden bir gömme ile gösterilir.

## Başka kitaplar

[@munkres2000, Bölüm 4 ve 6], Urysohn metriklenebilirlik teoremini, Nagata-Smirnov teoremini, Stone teoremini ve Smirnov teoremini ispatlar. Regüler ve parakompakt uzayların tanımları burada kullandıklarımızla aynıdır. [@engelking1989, Kısım 4.4 ve 5.1], bu bölümün metriklenebilirlik teoremlerini tam ispatlarıyla ve parakompakt uzayların teorisiyle birlikte verir. Orada parakompakt bir uzay, tanım gereğince Hausdorff'tur. Mathlib'de metriklenebilir bir uzay `TopologicalSpace.MetrizableSpace` ile gösterilir. Urysohn metriklenebilirlik teoremi `TopologicalSpace.metrizableSpace_of_t3_secondCountable` adını taşır ve uzayı sınırlı dizilerin bir uzayına gömer. Parakompaktlık ise `ParacompactSpace` ile gösterilir [@mathlib2026]. Stone teoremi `Metric.instParacompactSpace` örneğidir, yerel sonluluk `LocallyFinite` ile gösterilir ve @lem:metz-closure-union, `LocallyFinite.closure_iUnion` olarak geçer.
