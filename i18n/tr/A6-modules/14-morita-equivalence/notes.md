---
title: Notlar
source: content/A6-modules/14-morita-equivalence/notes.md
source_hash: "4711cf77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Morita, @thm:mrt-morita teoremini, bu teoremin karşıtını ve @thm:mrt-center teoremini 1958'de modül kategorilerinin dualiteleri üzerine yazdığı bir makalede ispatladı [@morita1958]. @thm:mrt-matrix ile verilen geçiş daha eskidir. Bass, proüreteçlerle verilen biçimi 1962 tarihli ders notlarında [@bass1962], @exr:mrt-bass1968 ile verilen çift modül ikilisini ise cebirsel K-teorisi üzerine yazdığı kitapta verdi [@bass1968, Bölüm II]. Gabriel [@gabriel1962] ve Mitchell [@mitchell1964], modül kategorilerine denk olan Abel kategorilerini tanımladı.

## Buradan nereye

A8, grup cebirleri ve diğer sonlu boyutlu cebirler üzerindeki modülleri inceler. Orada her cebir, temel halkasıyla değiştirilebilir. Gabriel sadakları cebir teorisine getirdi [@gabriel1972]. Gabriel'in bir teoremine göre cebirsel kapalı bir cisim üzerindeki her temel cebir, bir $kQ$ yol cebirinin bir bölüm cebiridir. A10, denklikleri homolojik cebirde kullanır: bir denklik projektif ve injektif modülleri ile tam dizileri korur, bu yüzden Morita denk halkaların global boyutu aynıdır.

Mathlib'de [@mathlib2026] `MoritaEquivalence R A B`, bir `R`-doğrusal `ModuleCat A ≌ ModuleCat B` denkliğidir ve `ModuleCat.matrixEquivalence`, @thm:mrt-matrix ile verilen denkliktir. Proüreteçler, tam idempotentler ve @prop:mrt-brauer orada hâlâ yapılacaklar listesindedir ve temel halkalar hakkında bir teorem yoktur.

## Başka kitaplar

[@andersonfuller1992], Morita teorisini Bölüm 6'da proüreteçler, Morita teoremleri ve temel halkalarla birlikte ele alır. [@lam1999], onu Bölüm 7'de, Morita değişmez özelliklerinin birçok örneğiyle birlikte ele alır.
