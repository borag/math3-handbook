---
title: Notlar
source: content/F6-category-theory/01-categories/notes.md
source_hash: "34fd3c4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Samuel Eilenberg ve Saunders Mac Lane, 1945'te kategorileri, funktörleri ve doğal dönüşümleri tanımladı [@eilenbergmaclane1945]. Amaçları “doğal” sözcüğüydü: sonlu boyutlu bir uzayın ikinci dualiyle izomorfizmasının neden doğal olduğunu, dualiyle izomorfizmasının ise neden doğal olmadığını söylemek istediler. Bunu ifade etmek için funktörler gerekiyordu, funktörlerin kaynakları ve hedefleri olarak da kategoriler gerekiyordu. Sonradan kategorinin funktörü tanımlamak için, funktörün de doğal dönüşümü tanımlamak için tanımlandığını söylediler. Makaleleri grupların kategorisini, uzayların kategorisini, karşıt kategoriyi, iki kategorinin çarpımını ve okların dualitesini zaten içerir. Ayrıca @sec:cat-size içinde ele alınan büyüklük problemine de değinir.

Mac Lane 1950'de grup teorisinin büyük bölümünün yalnızca oklarla ifade edilebileceğini gördü [@maclane1950]. Grupların direkt çarpımını ve serbest çarpımını dual kavramlar olarak yazdı ve bir grup kategorisinin sağladığı aksiyomları aradı. Eski cebir kitaplarında “monomorfizma” ve “epimorfizma” sözcükleri sırasıyla birebir ve örten bir homomorfizma anlamına geliyordu. @def:cat-mono-epi içindeki sadeleştirmeyle verilen anlamlar kategorilerin incelenmesiyle geldi ve @thm:cat-epi-ring gibi örnekler ortaya çıkınca iki anlam birbirinden ayrıldı.

Grupların her epimorfizmasının örten olup olmadığı sorusu birkaç yıl açık kaldı. Amalgamlı serbest çarpımlarla bir ispat biliniyordu. 1970'te C. E. Linderholm, @thm:cat-epi-grp içinde kullanılan, yan kümelerin permütasyonlarıyla kısa ispatı verdi [@linderholm1970]. Aynı yıl Peter Freyd, noktalı uzayların homotopi kategorisinden kümelere giden sadık bir funktör olmadığını ispatladı [@freyd1970]. Demek ki bir kategori, okları kümelerin dönüşümleri olmadan da büyük ve doğal olabilir. @exr:cat-freyd-outline onun savını ana hatlarıyla inceler.

Grothendieck, 1960'ların başında cebirsel geometrinin demetlerinin büyük kategorileri için evrenleri tanıttı. Evrenler, @sec:cat-size içindeki büyüklük problemine erişilemez kardinaller pahasına bir cevap verir.

## Buradan nereye

Bölüm 2, kategoriler arasındaki oklar olan funktörleri ve funktörler arasındaki oklar olan doğal dönüşümleri tanımlar. $\mathsf{Grp}$ ve $\mathsf{Top}$ kategorilerinden $\mathsf{Set}$ kategorisine giden unutkan funktörler, @sec:cat-opening içindeki serbest grubun iki tür oku olduğu notunu açıklar. Bölüm 3, iki kategorinin ne zaman aynı biçime sahip olduğunu sorar ve $\mathrm{Mat}_K$ ile sonlu boyutlu vektör uzaylarının bu özelliğe sahip olduğunu gösterir. Bölüm 4, Yoneda lemmasını ispatlar ve @fig:cat-opening içindeki dört üçgeni tek bir önermeye, bir funktörün temsiline dönüştürür. Bölüm 5, limitleri @sec:cat-small içindeki küçük kategoriler üzerindeki limitler olarak, Bölüm 6 ise eşleniklikleri tanımlar. Monomorfizmalar ve epimorfizmalar Bölüm 9'da geri gelir; orada bir Abel kategorisi, her monomorfizmanın bir çekirdek, her epimorfizmanın bir koçekirdek olduğu kategoridir.

`fincat` paketi, sonraki bölümlerin programlarında kullanılır. Bu programlar sonlu kategorilerin funktörlerini, doğal dönüşümlerini ve limitlerini ekler. Mathlib'de [@mathlib2026], bir `C` tipi üzerindeki kategori yapısı `CategoryTheory.Category C` ile verilir. Bileşke diyagram sırasıyla `f ≫ g` biçiminde yazılır ve yasalar `Category.assoc` ile `Category.id_comp` adlarını taşır. Bir izomorfizma `CategoryTheory.Iso` yapısıdır, özelliği ise `CategoryTheory.IsIso` ile verilir. Monomorfizmalar ve epimorfizmalar `CategoryTheory.Mono` ve `CategoryTheory.Epi` sınıflarıdır, parçalananlar ise `CategoryTheory.SplitMono` ve `CategoryTheory.SplitEpi` ile verilir. Karşıt kategori `Cᵒᵖ`, çarpım `CategoryTheory.prod`, dilim kategorisi `CategoryTheory.Over X`, grupoit `CategoryTheory.Groupoid`, tam alt kategori ise `CategoryTheory.ObjectProperty.FullSubcategory` ile gösterilir.

## Başka kitaplar

[@maclane1998, Bölüm I] bu bölüm için klasik kaynaktır. Kısadır, grupları, halkaları ve uzayları bilen bir okuyucu varsayar ve birçok örnek içerir. [@riehl2016, Bölüm 1] aynı konuyu topolojiden daha çok örnekle işler ve büyüklüğü ayrıntılı biçimde tartışır. [@leinster2014, Bölüm 1] kategorilerle ilk kez karşılaşan okuyucu için yazılmıştır ve iyi bir alıştırma kümesi içerir. Üçü de bu bölümün alıştırmalarının istediği, halkaların ve grupların epimorfizmalarına dair olguları içerir.
