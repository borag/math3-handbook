---
title: Notlar
source: content/N10-dynamical-systems/11-ergodic-basics/notes.md
source_hash: "992dc6bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré'nin üç cisim problemi üzerine yazdığı makale [@poincare1890], hacmi koruyan bir sistemin hemen her durumunun kendi yakınına döndüğünü ispatladı. Bu, ilk tekrarlama teoremidir. Bohl [@bohl1909], Sierpiński [@sierpinski1910] ve Weyl, 1910 dolaylarında birbirinden bağımsız olarak $n\alpha$ dizisinin $1$ modülünde eşit dağıldığını ispatladı. Weyl'in makalesi [@weyl1916] eşit dağılımı tanımladı, üstel toplamlarla ölçütü ispatladı ve polinomları ele aldı. Birkhoff'un kitabı [@birkhoff1927], 1912'de ortaya koyduğu minimal kümeleri ve tekrarlayan hareketleri, ayrıca @sec:erg-recurrence kısmındaki tekrarlama teoremini işler.

Von Neumann, ortalama ergodik teoremi [@vonneumann1932a] üniter operatörlerin spektral teorisiyle ispatladı. Birkhoff, noktasal teoremi [@birkhoff1931] birkaç hafta sonra ispatladı ve makalesi önce yayımlandı. Krylov ve Bogolyubov [@krylov1937], sürekli bir dönüşümün değişmez ölçülerini zaman ortalamalarının limitlerinden kurdu. Oxtoby'nin derlemesi [@oxtoby1952], tek türlü ergodik dönüşümleri inceledi ve @thm:erg-unique-uniform içindeki düzgün yakınsaklıkla denkliği ispatladı. Benford [@benford1938], nehir alanlarından sokak numaralarına kadar yirmi tabloda ilk basamakları saydı. Kac [@kac1947], ortalama dönüş zamanları üzerine olan lemmasını ispatladı.

## Buradan nereye

Bölüm 12, alanı koruyan dönüşümleri inceler. Bu dönüşümlerde alan integrali değişmezdir ve Poincaré'nin tekrarlaması geçerlidir. Ergodik teoremler ve ispatları, karıştırıcılık ve ölçülerin entropisi N16'nın konusudur. Gauss dönüşümü, N16'nın Bölüm 6'sında sürekli kesirlerin metrik teorisine götürür.

## Başka kitaplar

[@walters1982] standart ilk kitaptır. Bölüm 6, sürekli dönüşümlerin değişmez ölçülerini, tek türlü ergodikliği ve minimalliği işler. [@einsiedler2011] ergodik teoremleri ispatlar, Gauss dönüşümünü ve eşit dağılımı sayı teorisi gözetilerek inceler. [@kuipers1974] eşit dağılım ve sapma konusunda başvuru kaynağıdır. [@katok1995, Bölüm 4 ve 11] tekrarlamayı, eşit dağılımı ve çember homeomorfizmalarını işler.

Mathlib'de [@mathlib2026] `birkhoffSum` ve `birkhoffAverage`, @def:erg-birkhoff-average tanımıdır. `tendsto_birkhoffAverage_apply_sub_birkhoffAverage` ise @thm:erg-unique-uniform ispatının dayandığı @eq:erg-shift kestirimidir. `AddAction.IsMinimal`, $\mathbb{Z}$ etkisi için @def:erg-minimal-set tanımıdır. Bağlantı kısmında `MeasureTheory.MeasurePreserving`, `Ergodic`, dönmeler için `AddCircle.ergodic_add_left` ve Poincaré tekrarlaması olarak `MeasureTheory.MeasurePreserving.exists_mem_iterate_mem` ile `MeasureTheory.Conservative.ae_mem_imp_frequently_image_mem` vardır. @thm:erg-weyl ve @thm:erg-krylov-bogolyubov henüz Mathlib'de yoktur.
