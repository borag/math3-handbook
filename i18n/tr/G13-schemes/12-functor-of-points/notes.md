---
title: "Notlar"
source: content/G13-schemes/12-functor-of-points/notes.md
source_hash: "24d33251"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Yoneda'nın 1954 tarihli makalesi modüllerin Ext grupları üzerinedir [@yoneda1954]. Lemmaya onun adını Mac Lane verdi. Éléments'ın birinci parçası, bir şemanın başka bir şemada değer alan noktalarını tanımlar [@grothendieck1960, Kısım 3.4] ve üçüncü parçada temsil edilebilir funktörler üzerine bir kısım vardır [@grothendieck1961, Bölüm 0, Kısım 8]. Mayıs 1961'de Grothendieck, Séminaire Bourbaki'de Hilbert şemaları üzerine bir konuşma yaptı [@grothendieck1961b]. Bu konuşma şemaları funktörlerinden kurar: bir koherent demetin bölüm demetlerinin şemasını ve özel bir durum olarak Hilbert şemasını. Konuşmanın Sonuç 5.3'ü bunların teğet uzaylarını bulur.

1962'deki bir konuşmada Cartier bir cebirsel grubu, değişmeli cebirlerden gruplara giden temsil edilebilir bir funktör olarak tanımladı [@cartier1962]. @sec:fop-groups kısmının bakış açısı budur.

## Buradan nereye

Yoneda lemması ve evrensel elemanlar F6'nın Bölüm 4'ündedir. G7'nin Bölüm 10'u, bir cisim üzerindeki Grassmann varyetesini denklemleriyle ele alır. Bu ciltte çember bir çözümler kümesi olarak başladı. Bu bölüm, Bölüm 3'ün noktalarını, Bölüm 4'ün lif çarpımlarını, Bölüm 6'nın değerleme ölçütünü ve Bölüm 10'un kaldırma özelliğini kullandı. O özellik funktörler üzerine bir ifadedir: pürüzsüz bir şema için noktalar, nilpotent kalınlaştırmalar boyunca yerel olarak kaldırılır (@thm:smo-lifting).

A10'da demetlerin kohomolojisi vardır ve G14 onu şemalara uygular. Onunla Picard şemasının teğet uzayı hesaplanabilir. A11 afin grup şemalarını inceler, G19 örtü olarak étale dönüşümleri alır, G23 yığınları, X6 ise yoğunlaşmış kümeleri ele alır.

Mathlib'de [@mathlib2026] @thm:fop-grassmannian, @prop:fop-tangent-grassmannian ya da @prop:fop-points-on-line ifadelerine karşılık gelen bir teorem bulamadık. `Mathlib/AlgebraicGeometry/Sites/Representability.lean` dosyasında temsil edilebilir funktörler üzerine genel teorem vardır ve `AlgebraicGeometry/Group/Affine.lean` afin grup şemalarını Hopf cebirleriyle karşılaştırır.

## Başka kitaplar

Eisenbud ve Harris'in Bölüm VI'sı, teğet uzaylar ve Hilbert şemalarıyla, noktalar funktörlerine sıcak bir giriştir [@eisenbudharris2000]. Görtz ve Wedhorn funktörleri baştan beri kullanır ve onların Bölüm 8'i temsil edilebilir funktörler üzerine teoremi ispatlar ve Grassmann şemasını kurar [@gortzwedhorn2010]. Mumford, bir şemada değer alan noktaları Red Book adlı kitabın Bölüm II'sinde tanıtır [@mumford1999]. Vakil'de evrensel özellikler ve Grassmann şemaları üzerine birçok alıştırma vardır [@vakil2025].
