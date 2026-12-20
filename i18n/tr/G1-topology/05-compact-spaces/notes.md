---
title: Notlar
source: content/G1-topology/05-compact-spaces/notes.md
source_hash: "a1413c06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

N3, kapalı ve sınırlı aralıkların örtü özelliğinin Heine ve Borel'in çalışmalarından nasıl doğduğunu anlatır. Maurice Fréchet, 1906 tarihli tezinde “kompakt” sözcüğünü, her sonsuz alt kümenin bir yığılma noktasının olması özelliği için türetti [@frechet1906]. Bu özellik, @sec:tcpt-variants kısmındaki dille yığılma noktası kompaktlıktır. Metrik uzaylarda bu özellik örtü biçimiyle denktir, bu yüzden iki anlam birkaç yıl yan yana yaşadı.

Paul Alexandroff ve Paul Urysohn 1924'te topolojik uzaylar teorisi üzerine bir makale yazdı [@alexandroffurysohn1924]. Bu makalede, her açık örtüsünün sonlu bir alt örtüsü olan bir uzaya “bikompakt” dediler. Bu, bizim kompaktlığımızdır ve @exr:tcpt-bicompact alıştırması onu Fréchet'nin biçimiyle karşılaştırır. Bikompakt sözcüğü, özellikle Rusça metinlerde onlarca yıl yaşadı ve yalın “kompakt” sözcüğü anlamını sonradan devraldı. Mathematische Annalen'in aynı cildinde Alexandroff, yerel kompakt uzayların metriklenebilirliğini inceledi [@alexandroff1924]. Tek nokta kompaktlaştırması bu makaleden sonra onun adını taşır ve sık sık Alexandroff kompaktlaştırması diye anılır.

Felix Hausdorff, 1914'te @def:tcpt-hausdorff tanımındaki ayırma özelliğini bir uzay için koyduğu aksiyomların arasına aldı [@hausdorff1914]. Yani onun adını taşıyan uzaylar, onun için bütün uzaylardı.

## Buradan nereye

Bölüm 6, her kompakt Hausdorff uzayının normal olduğunu gösterir. Bölüm 7, Urysohn lemmasıyla bu uzay üzerinde sürekli fonksiyonlar kurar. Bölüm 8 kompaktlığı ağlarla ve ultrafiltrelerle test eder, Bölüm 9 ise kompakt uzayların her çarpımının kompakt olduğunu ispatlar. Has dönüşümler G4'te yeniden karşımıza çıkar. Orada manifoldlar arasında sonsuzda iyi davranan dönüşümlerdir. Düzlemin tek nokta kompaktlaştırması ise N5'teki Riemann küresidir.

## Başka kitaplar

[@munkres2000, Bölüm 3], kompakt uzayları, yığılma noktası kompaktlığı ve yerel kompaktlığı tek nokta kompaktlaştırmasıyla birlikte ele alır. [@engelking1989, Bölüm 3], kompakt uzayları derinlemesine ele alır. Has dönüşümleri “perfect maps” adıyla, sayılabilir kompaktlığı da işler. Mathlib'de kompakt bir uzay `CompactSpace`, kompakt bir küme `IsCompact` ile gösterilir. Örtü biçimi `isCompact_iff_finite_subcover`, kapalı küme biçimi `isCompact_iff_finite_subfamily_closed` ile verilir. Hausdorff uzayları `T2Space` ile gösterilir. @sec:tcpt-hausdorff kısmındaki olgular `IsClosed.isCompact`, `IsCompact.isClosed`, `IsCompact.image` ve `Continuous.homeoOfEquivCompactToT2` ile ifade edilir. Sonlu çarpımlar için `IsCompact.prod` kullanılır. Mathlib'de `SeqCompactSpace` ve `LocallyCompactSpace` vardır, tek nokta kompaktlaştırması ise `OnePoint` ile gösterilir. Has dönüşümler `IsProperMap` ile gösterilir. Mathlib onları, her uzayla çarpımdan sonra da kapalı kalan sürekli dönüşümler olarak tanımlar. `isProperMap_iff_isClosedMap_and_compact_fibers` ve `isProperMap_iff_isCompact_preimage` bunu bizim tanımımızla bağlar [@mathlib2026].
