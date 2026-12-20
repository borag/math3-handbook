---
title: Notlar
source: content/G1-topology/08-filters-nets/notes.md
source_hash: "8c323171"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

E. H. Moore ve H. L. Smith, limitlerin ilk genel teorisini 1922'de verdi [@moore1922]. Onların limitleri, herhangi iki indisin ortak bir ardılı olduğu bir indis kümesi boyunca işler. Örnekleri arasında bir dizinin limiti, bir fonksiyonun bir noktadaki limiti ve Riemann integrali vardır. Bu Moore-Smith dizileri, bu bölümün ağlarıdır. Ağ adı ve kullandığımız alt ağ tanımı daha sonra, 1950'de J. L. Kelley ile geldi [@kelley1950conv]. Kelley evrensel ağları getirdi, her ağın bir evrensel alt ağı olduğunu ispatladı ve böylece ağlara ultrafiltrelerin gücünü verdi.

Henri Cartan, filtreleri ve ultrafiltreleri 1937 tarihli iki kısa notta tanıttı [@cartan1937]. Cartan, Bourbaki grubunun bir üyesiydi. Bourbaki, ilk bölümleri 1940'ta çıkan Genel Topoloji kitabında filtreleri limitlerin dili yaptı. Richard Arens, @exr:fil-arens alıştırmasındaki uzayı 1950'de, dizilerin limitleri üzerine bir notta verdi [@arens1950].

## Buradan nereye

Bölüm 9, Tychonoff teoremini ultrafiltrelerle ispatlar: kompakt uzayların bir çarpımı üzerindeki bir ultrafiltrenin çarpanlar üzerindeki görüntüleri yakınsar (@prop:fil-image-ultrafilter, @exr:fil-product-convergence), dolayısıyla ultrafiltrenin kendisi de yakınsar. Aynı bölüm $\beta \mathbb{N}$ uzayını, $\mathbb{N}$ üzerindeki ultrafiltrelerin uzayı olarak kurar. Bölüm 11, Cauchy filtrelerini ve filtrelerin Cauchy dizilerinin yerini aldığı tam düzgün uzayları tanımlar. F9'da zorlama, bir kısmi sıralama üzerindeki jenerik filtrelerden küme teorisinin yeni modellerini kurar.

## Başka kitaplar

[@engelking1989, Kısım 1.6] ağları ve filtreleri yan yana ele alır ve tarihçesini verir. [@munkres2000, Bölüm 3] ağları bir dizi ek alıştırmada geliştirir. Mathlib'de her limit, filtreler hakkında bir önermedir [@mathlib2026]. Filtrelerin tipi `Filter`'dır; $\emptyset$ içermeyen filtreler için `Filter.NeBot`, ayrıca `Filter.Tendsto`, `nhds`, `Filter.map`, `Filter.atTop` ve `nhdsWithin`, @sec:fil-filters kısmındaki adlardır. Bir filtrenin kümelenme noktası `ClusterPt`'dir; bir fonksiyonun bir filtre boyunca, yani bir ağ olarak, kümelenme noktası ise `MapClusterPt`'dir. Ultrafiltreler `Ultrafilter`'dır; görüntü için `Ultrafilter.map`, bir filtrenin bir ultrafiltreye genişletilmesi için `Ultrafilter.of` vardır. Dizisel uzaylar `SequentialSpace`'tir; dizisel kapalı kümeler için `IsSeqClosed` vardır ve her `FirstCountableTopology` onun bir örneğidir. @thm:fil-compact-ultrafilters teoremi `isCompact_iff_ultrafilter_le_nhds`'dir ve @thm:fil-closure-filters teoreminin diziler için 3. maddesi `tendsto_nhds_unique`'tir.
