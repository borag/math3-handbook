---
title: Notlar
source: content/G1-topology/06-countability-separation/notes.md
source_hash: "e5986b53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Ernst Lindelöf 1903'te, Öklid uzayının açık kümelerinden oluşan her ailenin, aynı birleşime sahip sayılabilir bir alt ailesi olduğunu ispatladı [@lindelof1903]. Bu, $\mathbb{R}^n$'nin Lindelöf özelliğidir ve @thm:sax-second-countable bunu sayılabilir bir tabandan ispatlar. Felix Hausdorff 1914 tarihli kitabına birinci ve ikinci sayılabilirlik aksiyomlarını koydu [@hausdorff1914]. Bir uzay için koyduğu aksiyomlar iki noktanın ayrılmasını da içeriyordu, bu yüzden onun uzayları, @def:tcpt-hausdorff tanımındaki Hausdorff uzaylarıydı. Daha zayıf ve daha güçlü ayırma aksiyomları, topologların metriği olmayan uzayları incelemeye başladığı sonraki on yılda geldi.

F. Burton Jones, lemmasını 1937'de ispatladı [@jones1937]. $2^{\aleph_1} > 2^{\aleph_0}$ varsayımı altında ayrılabilir normal bir Moore uzayının metriklenebilir olduğunu gösterdi ve böylece her normal Moore uzayının metriklenebilir olup olmadığı sorusunun uzun bir incelemesini başlattı. Bu sorunun, küme teorisinin olağan aksiyomlarının ötesinde olduğu ortaya çıktı. Robert Sorgenfrey 1947 tarihli bir notta kendi doğrusunu ve onun karesini verdi [@sorgenfrey1947]. Jean Dieudonné, iki parakompakt uzayın çarpımının parakompakt olup olmadığını sormuştu. Parakompaktlık, kompaktlıkla normallik arasında yer alan bir özelliktir. Sorgenfrey düzlemi, bu soruya hayır cevabını verdi.

## Buradan nereye

Bölüm 7 normalliği sürekli fonksiyonlara çevirir: Urysohn lemması iki ayrık kapalı kümeyi ayıran bir sürekli fonksiyon verir, Tietze teoremi ise sürekli fonksiyonları kapalı kümelerden genişletir. Bölüm 8 dizilerin yerine ağları koyar, böylece kapanışı ve sürekliliği test etmek için birinci sayılabilirlik aksiyomuna artık gerek kalmaz. Bölüm 10, regüler ikinci sayılabilir bir uzayın metriklenebilir olduğunu, yani Urysohn metriklenebilirlik teoremini ispatlar ve böylece @thm:sax-second-countable teoremindeki ikinci sayılabilirliğin rolünü açıklar.

## Başka kitaplar

[@munkres2000, Bölüm 4] sayılabilirlik ve ayırma aksiyomlarını, normal uzayları ve Sorgenfrey düzlemini ele alır. [@engelking1989, Bölüm 1] ayırma aksiyomlarını çok sayıda örnekle ele alır, Bölüm 3 ise Lindelöf uzaylarını ele alır. [@steen1978], bu bölümdeki birçok örneğin kaynağıdır ve 143 uzay için bir özellik tablosu içerir. Mathlib'de sayılabilirlik aksiyomları `FirstCountableTopology`, `SecondCountableTopology`, `SeparableSpace` ve `LindelofSpace` adlarını taşır ve `SecondCountableTopology.to_separableSpace`, @thm:sax-second-countable teoreminin bir parçasıdır. Ayırma aksiyomları `T0Space`, `T1Space`, `T2Space`, `RegularSpace` ve `NormalSpace` adlarını taşır. @sec:sax-t-axioms kısmında söylendiği gibi `RegularSpace` ve `NormalSpace` $T_1$'i içermez; bizim regüler ve normal uzaylarımız `T3Space` ve `T4Space`'tir. Bir $T_1$ uzayında noktalar `isClosed_singleton` ile kapalıdır, diziler kapanışı `mem_closure_iff_seq_limit` ile test eder ve @thm:sax-compact-normal ile @thm:sax-lindelof-normal sırasıyla `NormalSpace.of_compactSpace_r1Space` ve `NormalSpace.of_regularSpace_lindelofSpace` olarak yer alır [@mathlib2026].
