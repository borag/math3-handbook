---
title: Notlar
source: content/G1-topology/02-maps-and-homeomorphisms/notes.md
source_hash: "be618660"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Sözcük, kavramdan önce geldi. Henri Poincaré “homéomorphisme” sözcüğünü 1895 tarihli Analysis situs makalesinde ortaya attı [@poincare1895], ama onun dönüşümlerinin sürekli türevlere sahip olması gerekiyordu. Bu yüzden onlar, bugün difeomorfizma dediğimiz şeylere daha yakındı [@moore2007]. Maurice Fréchet, 1906 tarihli tezinde [@frechet1906] soyut uzayları üzerinde sürekliliği dizilerle tanımladı: bir dönüşüm limitleri koruduğunda süreklidir; bu, @prop:tmap-sequential içindeki koşuldur. 1910'da iki kümeye, her iki yönde sürekli olan bir bire bir örten dönüşüm onları birleştirdiğinde homeomorf dedi [@frechet1910]. Bu, modern kavramın Öklid uzayının ötesindeki ilk kullanımıdır.

Felix Hausdorff, topolojik uzaylar arasındaki sürekliliği 1914 tarihli kitabında tanımladı [@hausdorff1914]. Onun uzayları komşuluklarla veriliyordu. Bu yüzden onun tanımı, @def:tmap-continuous-at biçimindeki bir noktadaki süreklilikti. Sonra bir dönüşümün, ancak ve ancak her açık kümenin ters görüntüsü açık ise her noktada sürekli olduğunu, bunun da ancak ve ancak her kapalı kümenin ters görüntüsü kapalı ise sağlandığını ispatladı (@thm:tmap-equivalent-forms). Bu kitapta homeomorfizma sözcüğünü kullanmadı. Sözcük, Fréchet'nin “bicontinuous” sözcüğüyle birlikte 1927 tarihli ikinci baskısına girdi [@moore2007]. @ex:tmap-cocountable, dizilerle verilen biçimin neden açık kümelerle verilen biçime yerini bırakması gerektiğini gösterir.

## Buradan nereye

Bölüm 3, alt uzayları, çarpımları ve bölüm uzaylarını başlangıç ve varış topolojileri olarak kurar ve bir çarpıma giden sürekli bir dönüşümün, çarpanlara giden sürekli dönüşümlerden oluşan bir aile olduğunu ispatlar. Bölüm 4 ve 5, sürekli dönüşümlerin bağlantılılığı ve kompaktlığı koruduğunu ve kompakt bir uzaydan bir Hausdorff uzayına giden sürekli bire bir örten dönüşümün bir homeomorfizma olduğunu ispatlar. Bölüm 6, dizilerin sürekliliği belirlediği uzayları bulur. Bölüm 8 ise dizilerin yerine, sürekliliği her uzayda belirleyen ağları ve filtreleri koyar. Bölüm 12, iki uzay arasındaki sürekli dönüşümlerin kümesine bir topoloji koyar.

## Başka kitaplar

[@munkres2000, Bölüm 2], sürekli dönüşümleri, homeomorfizmaları ve yapıştırma lemmasını bu bölümün düzeyinde ele alır. Mathlib sürekliliği `Continuous` ile ifade eder. Açık kümelerle verilen biçim için `continuous_def`, kapalı kümeler için `continuous_iff_isClosed`, her noktadaki süreklilik için `continuous_iff_continuousAt` kullanılır. Homeomorfizmalar `Homeomorph`, gömmeler `Topology.IsEmbedding`, açık ve kapalı dönüşümler `IsOpenMap` ve `IsClosedMap` ile gösterilir. Tek bir dönüşümün başlangıç ve varış topolojileri `TopologicalSpace.induced` ve `TopologicalSpace.coinduced` ile verilir. Bir aile ise bu topolojilerin dönüşümler üzerinden infimumu ya da supremumu alınarak ele alınır [@mathlib2026].
