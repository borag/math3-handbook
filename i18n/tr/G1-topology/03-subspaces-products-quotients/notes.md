---
title: Notlar
source: content/G1-topology/03-subspaces-products-quotients/notes.md
source_hash: "8139f375"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Möbius şeridi genel topolojiden daha eskidir. Johann Benedict Listing, uzaysal kompleksler sayımı üzerine 1862 tarihli bir makalede tek yüzlü bir şeridi anlattı [@listing1862]. August Ferdinand Möbius, çokyüzlülerin hacmi üzerine 1865 tarihli bir makalede aynı yüzeyi anlattı [@mobius1865]. İkisi de onu bir şeridin uçlarını yarım dönüşle yapıştırarak buldu; bu, @fig:spq-gluing-words içindeki (d) resminin yapıştırmasıdır.

Sonsuz sayıda uzayın çarpımları daha sonra geldi. Andrey Tychonoff 1930'da $[0, 1]$ kapalı aralığının kopyalarından oluşan herhangi bir ailenin çarpımını aldı. Ona, bir temel açık kümenin yalnızca sonlu sayıda koordinatı kısıtladığı topolojiyi verdi ve böyle bir çarpımın kompakt olduğunu ispatladı [@tychonoff1930]. Bu küpleri, her tam regüler uzayın kompakt bir uzaya gömüldüğünü göstermek için kullandı. Bu, @def:spq-product içindeki çarpım topolojisidir ve @exr:spq-tychonoff kutu topolojisinin neden işe yaramayacağını gösterir. Bölüm 9, teoremini kompakt uzayların herhangi bir çarpımı için ispatlar.

## Buradan nereye

Bölüm 4 ve 5, hangi özelliklerin alt uzaylara, çarpımlara ve bölüm uzaylarına geçtiğini sorar. Bağlantılılık çarpımlara ve bölüm uzaylarına, kompaktlık ise kapalı alt uzaylara, çarpımlara ve bölüm uzaylarına geçer. Hausdorff özelliği alt uzaylara ve çarpımlara geçer ama iki orijinli doğrunun gösterdiği gibi bölüm uzaylarına geçmez. Bölüm 6, bu özellikleri iki Sorgenfrey doğrusunun çarpımı olan Sorgenfrey düzlemi için karşılaştırır. Bölüm 7, Tychonoff'un yaptığı gibi uzayları $[0, 1]^S$ küplerine gömer ve Bölüm 9 küplerin kompakt olduğunu ispatlar. Bölüm 10, metrik uzayların hangi çarpımlarının metriklenebilir olduğuna karar verir.

## Başka kitaplar

[@munkres2000, Bölüm 2 ve 3], alt uzay, çarpım, kutu ve bölüm topolojilerini bu bölümün düzeyinde ele alır ve bölüm dönüşümlerinin ve topolojik grupların birçok örneğini verir. Mathlib, bir alt tipe alt uzay topolojisini (`instTopologicalSpaceSubtype`), bir `∀ i, X i` çarpım tipine de çarpım topolojisini verir; çarpımın evrensel özelliği `continuous_pi_iff`, izdüşümlerin açıklığı `isOpenMap_eval` ile verilir. Bir `Quot r` ya da `Quotient s` bölüm uzayı bölüm topolojisine sahiptir ve `continuous_quot_mk` bunun içindir. Bölüm dönüşümleri `Topology.IsQuotientMap` ile gösterilir. Topolojik gruplar `IsTopologicalGroup` ile, bir etkinin yörünge uzayı `MulAction.orbitRel.Quotient` ile gösterilir [@mathlib2026].
