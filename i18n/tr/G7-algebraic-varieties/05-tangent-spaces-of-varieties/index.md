---
title: "Teğet uzaylar ve pürüzsüzlük"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/index.md
source_hash: "1956511a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzaydaki pürüzsüz bir yüzeyin her noktada bir teğet düzlemi vardır. $xz = y^2$ konisinin tepe noktası dışındaki her noktada bir teğet düzlemi vardır. Tepe noktasında koninin sonsuz sayıda doğrusu kesişir ve bunların yönleri uzayın tamamını gerer (@fig:tspc-opening). Analizde bunu türevlerle ve limitlerle açıklardık. Ama $k$ cismimiz $\mathbb{F}_2$'nin cebirsel kapanışı olabilir ve orada hiçbir şeyin limiti yoktur. O zaman teğet düzlem nedir ve teğet düzlemi olmayan noktaları nasıl buluruz?

::: figure fig:tspc-opening {fig=g7-tspc-opening width=0.62}
Bir $p$ noktasındaki teğet düzlemiyle birlikte $xz = y^2$ konisi. Düzlem, koninin $p$'den geçen doğrusunun tamamını içerir. $o$ tepe noktasında hiçbir düzlem uymaz.
:::

Yanıt doğrusal cebirdir. Her polinomun her noktada bir doğrusal kısmı vardır ve onu bulmak için limit gerekmez. Bir $X$ varyetesinin denklemlerinin $p$'deki doğrusal kısımları bir $T_pX$ vektör uzayını belirler. Bunun boyutu hiçbir zaman $X$'in $p$'deki boyutundan küçük değildir. İki sayının eşit olduğu noktalar pürüzsüz noktalardır. A7 bu karşılaştırmanın cebirini noktanın yerel halkasında yaptı. Burada bu, geometri olur.

Sayma, bölümün ana sonucunu, Bertini teoremini verir: genel bir hiperdüzlem pürüzsüz bir projektif varyeteyi pürüzsüz bir varyetede keser. İspat her karakteristikte işler. Bu türden ikinci bir teorem, bir dönüşümün genel lifleri hakkındaki teorem, yalnızca karakteristik $0$'da geçerlidir. Nerede bozulduğunu göreceğiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir varyetenin bir noktadaki teğet uzayını denklemlerinden bulmak ve neden koordinatlara bağlı olmadığını açıklamak;
- bir morfizmanın diferansiyelini hesaplamak;
- bir varyetenin tekil noktalarını her karakteristikte bulmak;
- pürüzsüz bir noktada yerel parametreleri, kuvvet serilerini ve transversal kesişimleri kullanmak;
- genel bir hiperdüzlem kesitinin ve genel bir hiperyüzeyin pürüzsüz olduğunu ispatlamak;
- bir koniğin dualini bulmak ve bir dönüşümün genel liflerinin ne zaman pürüzsüz olduğunu söylemek.

## Ön koşullar

Bu kitaptan ilk dört bölüm gerekir.

- Bölüm 1: koordinat halkaları, geri çekmeler, çarpımlar.
- Bölüm 2: projektif uzay, homojen idealler, projektif kapanışlar, kuadrikler.
- Bölüm 3: kuazi projektif varyeteler, morfizmalar, bir projektif varyetenin kapalı görüntüsü, bir noktanın yerel halkası.
- Bölüm 4: boyut, kesişimler, liflerin boyutu, bir varyetenin hiperyüzey modeli.

A7'den, $\mathfrak{m}/\mathfrak{m}^2$ [[zariski-cotangent-space|kotanjant uzayı]], [[regular-local-ring|düzenli yerel halkalar]] ve [[jacobian-criterion|Jacobi ölçütü]] ile birlikte Bölüm 11 gerekir. A2'den [[dual-space|dual uzay]] gerekir. İspatlar ayrıca aşkınlık tabanlarını (A5), Nakayama lemmasını (A6) ve A7'den yerelleştirmeyi, tam genişlemeleri ve Krull kesişim teoremini kullanır.
