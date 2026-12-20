---
title: Notlar
source: content/G4-manifolds/01-smooth-manifolds/notes.md
source_hash: "385adbd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann'ın 1854 tarihli ve 1868'de yayımlanan dersi, manifold sözcüğüne geometrideki anlamını verdi [@riemann1868]. Riemann, $n$ katlı yayılmış bir manifoldu, daha az boyutlu manifoldlardan adım adım kurar ve bir konumu $n$ sayıya indirger. Onda topoloji yoktur ve koordinat değişimleri üzerine hiçbir koşul yoktur (@exr:smf-riemann). Poincaré'nin 1895 tarihli Analysis situs'ü, bir Öklid uzayındaki manifoldları iki yolla anlatır: denklemler ve eşitsizliklerle, ve örtüştükleri yerde birbirine uyan, parametrelerle verilmiş parçalarla [@poincare1895]. İkinci yol bir atlasa yakındır, ama parçalar çevreleyen bir uzayın içinde yaşar.

Haritalar boyutu taşıyabilsin diye iki sorunun çözülmesi gerekiyordu. Brouwer 1911'de, $m \ne n$ olduğunda $\mathbb{R}^n$'nin bir açık kümesinin ve $\mathbb{R}^m$'nin bir açık kümesinin homeomorf olmadığını ispatladı [@brouwer1911b]. Böylece bir manifoldun boyutu iyi tanımlıdır. Weyl'in Riemann yüzeyleri üzerine 1913 tarihli kitabı, çevreleyen bir uzay olmadan, dairelere bire bir örten biçimde gönderilen komşuluklarla ilk manifold tanımını verdi [@weyl1913]. Whitney'in 1936 tarihli makalesi, her $C^r$ sınıfı ve her boyut için bu bölümün tanımını, $(\gamma)$ ayrılma koşuluyla birlikte verdi. Böyle her manifoldun bir Öklid uzayının altmanifoldu olduğunu ispatladı [@whitney1936] (@exr:smf-whitney). Grassmann manifoldu, onun dipnotlarında bir örnek olarak görünür.

## Buradan nereye

Bölüm 2, manifoldlar arası pürüzsüz dönüşümleri ve bir noktadaki teğet uzayı tanımlar. $t \mapsto t^3$ haritasıyla verilen doğrunun $\mathbb{R}$ ile difeomorf olduğunu gösterir ve ters fonksiyon teoremiyle sınırın değişmezliğini ispatlar. Bölüm 3, manifoldları pürüzsüz dönüşümlerin seviye kümeleri olarak bulur ve bu yolla $S^n$'yi ve ortogonal grup $O(n)$'yi elde eder. Bölüm 4, kompakt manifoldlar için Whitney gömme teoremini ve Sard teoremini ispatlar. Bölüm 9, geçiş dönüşümlerinin Jacobi determinantlarının işaretlerinden, bu bölümdeki manifoldlardan hangilerinin yönlendirilebilir olduğuna karar verir ve sınırı olan manifoldlar üzerinde Stokes teoremini ispatlar. Bölüm 12, $SO(3)$'ü bir Lie grubu yapar. G5, topolojik manifoldlar için boyutun ve sınırın değişmezliğini ispatlar.

## Başka kitaplar

[@lee2013, Bölüm 1] bu bölüme en yakın kaynaktır. Pürüzsüz manifold harita lemmasını, Grassmann manifoldlarını ve sınırı olan manifoldları içerir. [@tu2011, Bölüm 2] daha yavaştır; haritalarda çok sayıda hesap içerir ve gerçek projektif uzayı bir bölüm uzayı olarak ele alır.

Mathlib manifoldları iki katmanda kurar [@mathlib2026]. Bir `ChartedSpace H M`, bir $M$ uzayıdır ve bir $H$ model uzayına giden haritalardan oluşan bir `atlas H M` atlasına sahiptir. `chartAt H p`, $p$ noktasında seçilmiş bir haritadır ve `mem_chart_source` ile `chart_mem_atlas` ona eşlik eder. Bir `ModelWithCorners`, $H$'yi bir vektör uzayına gömer ve `IsManifold I n M`, geçiş dönüşümlerinin `contDiffGroupoid` grupoidi aracılığıyla $C^n$ sınıfından olduğunu söyler. Maksimal atlas `StructureGroupoid.maximalAtlas` ile verilir ve `ChartedSpaceCore.toChartedSpace` harita lemmasının rolünü oynar. Küre, `stereographic'` stereografik haritalarıyla birlikte `EuclideanSpace.instIsManifoldSphere` örneğine sahiptir. Çarpımlar için `prodChartedSpace` ve `IsManifold.prod` vardır. Sınırlar için `EuclideanHalfSpace`, `modelWithCornersEuclideanHalfSpace`, `ModelWithCorners.boundary` ve `ModelWithCorners.IsInteriorPoint` kullanılır. Mathlib baştan köşelere izin verir, bu yüzden @sec:smf-boundary içindeki tuzağın karesi orada köşeli bir manifolddur. Projektif uzaylar `Projectivization`, Grassmann manifoldları ise alt uzayların tipleri olarak `Module.Grassmannian`'dır.
