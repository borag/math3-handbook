---
title: "Projektif ve injektif çözülümler"
source: content/A10-homological-algebra/03-resolutions/index.md
source_hash: "295575a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}/2$ grubunu serbest modüllerle betimleyin: üreteçler seçin, sonra aralarındaki bağıntıların üreteçlerini, sonra bağıntılar arasındaki bağıntıların üreteçlerini seçin ve böyle sürdürün. $\mathbb{Z}$ halkası üzerinde bu bir adımdan sonra biter. $\mathbb{Z}/4$ halkası üzerinde hiç bitmez ve iki elemanlı bir grubun grup halkası üzerinde de hiç bitmez. @fig:resl-three-rings üç betimlemeyi gösterir. Her adımda seçimler yapılır. Sonucun hangi parçası seçimlere bağlı değildir?

::: figure fig:resl-three-rings {fig=a10-resl-three-rings width=0.95}
Üç halka üzerinde $\mathbb{Z}/2$ modülü. Her satır tamdır ve $\mathbb{Z}/2$'den önceki bütün terimler serbesttir. Sayılar ranklardır. $R = \mathbb{Z}[C_2]$ olmak üzere, son iki satır solda hiç bitmez.
:::

Bu bölüm bir Abel kategorisinin bir nesnesinin yerine, solda projektif nesnelerin ya da sağda injektif nesnelerin bir kompleksini koyar. Ana teorem, kompleksin homotopi farkıyla biricik olduğunu söyler. Demek ki her toplamsal funktör, seçimlere değil nesneye bağlı olan bir cevap verir ve Bölüm 4 türetilmiş funktörleri bu olgunun üzerine kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülün ve bir demetin çözülümlerini yazmak;
- bir morfizmayı çözülümlere kaldırmak ve iki kaldırma arasında bir homotopi bulmak;
- bir kısa tam dizinin ortadaki teriminin çözülümünü, uçların çözülümlerinden kurmak;
- bir kategoride yeterince injektif nesne olduğunu bir eşleniklikten ispatlamak;
- alttan sınırlı bir kompleksin yerine injektif nesnelerin bir kompleksini koymak;
- bir modülün projektif boyutunu tek bir çözülümden hesaplamak;
- bir modülün injektif zarfını ve minimal injektif çözülümünü bulmak.

## Ön koşullar

Bölüm 1'den [[homotopy-of-complexes|homotopilere]] (@def:chcx-homotopy), [[quasi-isomorphism|kuazi izomorfizmalara]] ve örtülerle takibe (@prop:chcx-covers), Bölüm 2'den uzun tam diziye ve koniye ihtiyacınız vardır. A6'da [[projective-module|projektif]] ve [[injective-module|injektif modüller]] (@def:proj-projective, @def:injf-injective), ilk [[projective-resolution|çözülümler]] (@def:proj-resolution) ve Baer ölçütü (@thm:injf-baer) vardır. F6'da [[abelian-category|Abel kategorileri]], eşlenik funktörler ve [[stalk|saplarıyla]] birlikte [[sheaf|demetler]] (@def:shv-sheaf, @def:shv-stalk) vardır.
