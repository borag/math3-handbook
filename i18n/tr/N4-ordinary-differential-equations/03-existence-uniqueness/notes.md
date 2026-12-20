---
title: Notlar
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/notes.md
source_hash: "91b68edf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Ernst Hairer, Syvert Nørsett ve Gerhard Wanner, varlık teoremlerinin ilk tarihini anlatır [@hairer1993, Bölüm I]. Augustin-Louis Cauchy derslerinde Euler çokgenlerinin bir çözüme yakınsadığını ispatladı. Varlığın sonraki ispatları onunkinden çıktı.

Émile Picard, ardışık yaklaşımlar yöntemini 1890'da kısmi diferansiyel denklemler üzerine yazdığı uzun bir makalede ortaya koydu [@picard1890]. Her yaklaşım, @thm:exu-picard-lindelof içindeki gibi, sağ tarafın bir önceki yaklaşım boyunca integralidir. Picard yakınsaklığı, uzunluğu Lipschitz sabitinin tersiyle de sınırlanan bir aralıkta ispatladı. Ernst Lindelöf 1894'te yazdığı kısa bir notta bu sınırın gerekli olmadığını gösterdi. Notun bir dipnotu, Ivar Bendixson'un aynı sonucu 1893'te bulduğunu söyler [@lindelof1894]. @exr:exu-lindelof-paper onun akıl yürütmesini izler.

Giuseppe Peano 1890'da, sağ tarafı sürekli olan bir sistemin Lipschitz koşulu olmadan bir çözümü olduğunu ispatladı ve çözümün tek olmak zorunda olmadığını gösterdi [@peano1890]. William Osgood 1898'de sağ tarafı sürekli olan tek bir denklem için varlığı başka bir yöntemle ispatladı. Aynı makalede, @thm:exu-osgood ile verilen, teklik için daha zayıf koşulu da verdi [@osgood1898].

## Buradan nereye

Bölüm 4, @def:exu-flow içindeki akışın sürekli olduğunu, alan $C^1$ sınıfındaysa akışın da $C^1$ sınıfında olduğunu Grönwall eşitsizliğiyle ispatlar. Ayrıca @fig:exu-flow-map içindeki alanlar için Liouville formülünü ispatlar. Bunun yanında, @pit:exu-numerics-nonunique içinde çıktısına karşı uyarılan sayısal yöntemlerin hatasını sınırlar. Bölüm 5, değişken katsayılı doğrusal sistemlerin çözümlerinin katsayıların tanımlı olduğu aralığın tamamında var olduğunu göstermek için @prop:exu-linear-growth sonucunu kullanır. Bölüm 9 bir sistemi bir denge noktasında doğrusallaştırır. Bölüm 10, @exr:exu-sublevel üzerine kurulur: çözümler boyunca azalan bir fonksiyon kararlılığı ispatlar. Bölüm 11 düzlemdeki yörüngeleri, sarkaç ve avcı ile av modeli için ilk integrallerle inceler. Bölüm 12 ise yörüngelerin limit kümelerini inceler. N10 akışları dinamik sistemler olarak inceler.

## Başka kitaplar

[@teschl2012, Bölüm 2], Picard ve Lindelöf teoremini, maksimal çözümlere genişletmeyi ve Peano teoremini ispatlar. [@teschl2012, Bölüm 6] akışı, yörüngeleri ve değişmez kümeleri tanımlar. [@hirsch2013, Bölüm 7] doğrusal olmayan sistemler için varlığı, tekliği ve akışı verir. [@hirsch2013, Bölüm 17] ise ispatları verir. [@hairer1993, Bölüm I] klasik varlık teorisini tarihiyle birlikte kapsar. Mathlib'de yerel teoremin varsayımlarını sağlayan bir alan `IsPicardLindelof` ile gösterilir ve `IsPicardLindelof.exists_eq_forall_mem_Icc_hasDerivWithinAt` aralık üzerindeki çözümü verir. Teklik `ODE_solution_unique` ile ifade edilir ve `ODE_solution_unique_of_mem_Icc` ile `ODE_solution_unique_univ` bunun çeşitleridir. Bir küme üzerinde yerel Lipschitz olan bir dönüşüm `LipschitzOnWith` ile ifade edilir. Akış `Flow` yapısıdır ve grup yasası `Flow.map_add` ile verilir. `Flow.orbit` ve `IsInvariant` ise yörünge ve değişmez kümedir. Mathlib'de maksimal çözüm, kompakt kümelerden çıkmaya dair teorem ve Osgood koşulu yoktur [@mathlib2026].
