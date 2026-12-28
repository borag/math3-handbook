---
title: Yarı tanımlı programlama ve Goemans-Williamson algoritması
source: content/C7-combinatorial-optimization/11-semidefinite/index.md
source_hash: "999c2648"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Beş kişi bir masanın çevresinde oturuyor ve her biri iki komşusundan da hoşlanmıyor. Ev sahibi onları iki odaya yerleştiriyor ve beş kötü çiftin olabildiğince çoğunu ayırmak istiyor. Dört çift mümkündür: masanın çevresinde dolaşın ve kişileri A, B, A, B, A odalarına gönderin. Yalnızca son kişi ile ilk kişi birlikte kalır. Beş çift mümkün değildir, çünkü bir çember üzerindeki beş yer dönüşümlü olamaz.

Büyük bir çizge için en büyük kesimi bulan hızlı bir yöntemi kimse bilmiyor. @fig:sdpr-opening bu bölümün fikrini gösterir. Her kişiye bir oda yerine bir ok verin ve birbirinden hoşlanmayanların okları olabildiğince farklı yönleri göstersin.

::: figure fig:sdpr-opening {fig=c7-sdpr-opening width=0.98}
(a) Bir çember üzerinde beş kişi ve onların iki odaya (daireler ve kareler) en iyi bir bölünüşü. Dört düz çizgi ayrılmış çiftlerdir, kesikli çizgi ise birlikte kalan çifttir. (b) Aynı kişiler, düzlemde birim vektörler olarak. Komşular arasındaki açı 144 derecedir. Merkezden geçen ince doğru kişileri iki gruba böler ve beş çiftin dördünü ayırır.
:::

Oklar odalardan kolaydır. En iyi yerleşim, bir yarı tanımlı programın çözümüdür ve böyle programlar hızlı çözülür. Programın değeri her bölme için bir üst sınırdır. Sonra oklardan odalara geri dönmemiz gerekir. Bunun için merkezden rastgele bir doğru geçiririz. Daha çok boyutta bu doğru bir düzlemdir.

Goemans ve Williamson 1994'te bunun ne kadar az şeye mal olduğunu buldu. Rastgele düzlem, her çizge ve negatif olmayan bütün ağırlıklar için, ortalama olarak üst sınırın en az 0.878 katını verir. Onlardan önce, sabiti $\frac12$'den daha iyi olan hiçbir yöntem bilinmiyordu ve bu sabite para atmak da ulaşır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çizgenin en büyük kesimini vektörler üzerinde bir program olarak yazmak ve dualini okumak;
- rastgele bir düzlemin iki vektörü ayırma olasılığını hesaplamak;
- Goemans ve Williamson'ın oranını ispatlamak ve sabitini hesaplamak;
- bir çözücünün kesin olmayan cevabını onarmak ve az boyutlu çözümler bulmak;
- yuvarlamayı kuadratik formlar, tümceler ve boyamalar için kullanmak;
- sınırını kesin kesirlerle kontrol edebileceğiniz küçük bir çözücü çalıştırmak.

## Ön koşullar

Bölüm 1'den bir algoritmanın oranı (@def:gopt-ratio) ve gevşetmeler (@def:gopt-relaxation), Bölüm 10'dan da sağlanan tümceler problemi (@def:lpro-max-sat) gerekir. C4'ten [[semidefinite-program|yarı tanımlı programlar]] ve bunların dualitesi (@def:ipm-sdp, @thm:ipm-sdp-duality) gerekir. A1'den [[positive-semidefinite|pozitif yarı tanımlı]] matrisler (@def:positive-semidefinite), spektral teorem (@thm:spectral-real) ve bir çizgenin [[graph-laplacian|Laplace matrisi]] (@def:graph-laplacian) gerekir. D1'den [[coloring|boyamalar]] (@def:coloring) gerekir. P1'den [[expected-value|beklenen değer]] (@thm:linearity-expectation) ve [[standard-normal-distribution|standart normal dağılım]] (@def:normal-law) gerekir.
