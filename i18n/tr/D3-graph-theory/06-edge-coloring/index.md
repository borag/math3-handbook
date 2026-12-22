---
title: "Ayrıt boyama ve Vizing teoremi"
source: content/D3-graph-theory/06-edge-coloring/index.md
source_hash: "07793480"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Petersen çizgesinin her köşesinde üç ayrıt vardır, bu yüzden bir ayrıt boyama için en az üç renk gerekir. Üç renk yetmez. @fig:ecol-opening dört renkli bir boyamayı gösteriyor ve dördüncü renk yalnızca iki ayrıtta var. Bir arama, dört renkle bundan daha iyisinin yapılamadığını gösterir.

::: figure fig:ecol-opening {fig=d3-ecol-opening width=0.42}
Petersen çizgesi ve dört renkle bir ayrıt boyama. Bir köşedeki hiçbir iki ayrıt aynı renkte değildir. Dördüncü renk iki ayrıttadır ve bir arama, tek bir ayrıtın yetmediğini gösterir.
:::

D1, [[chromatic-index|kromatik indeks]] $\chi'(G)$ kavramını tanımladı ve Vizing teoremini verdi: her çizge için $\Delta(G) \le \chi'(G) \le \Delta(G) + 1$ olur. Böylece her çizge iki sınıftan birindedir ve zor olan ikinci sınıftır. Bu bölüm Vizing teoremini bir algoritmayla ispatlar, iki parçalı çizgelerin birinci sınıfta olduğunu söyleyen Kőnig teoremini ispatlar ve ikinci sınıfta olan çizgeler bulur. Çoklu çizgeler daha çok renk ister ve Shannon sınırı kaç renk gerektiğini söyler. Bölüm, üç renkli ayrıt boyamalarla dört renk teoremi arasındaki Tait bağlantısıyla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $G$'nin ayrıt boyamaları ile ayrıt çizgesinin köşe boyamaları arasında geçiş yapmak ve köşeler için olan biçimden ayrıtlar için Menger teoremini çıkarmak;
- iki parçalı bir çizgenin ayrıtlarını alterne yollarla $\Delta$ renkle boyamak;
- Vizing teoremini yelpazeler ve alterne yollarla ispatlamak ve Misra-Gries algoritmasını çalıştırmak;
- bir çizgenin ikinci sınıfta olduğunu ayrıtları sayarak ya da parite ile göstermek ve Petersen çizgesinin ikinci sınıfta olduğunu ispatlamak;
- çoklu çizgeler için Shannon sınırını ispatlamak;
- dört renk teoremini kübik çizgelerin ayrıt boyamaları hakkında bir önermeye dönüştüren Tait teoremini ispatlamak.

## Ön koşullar

D1'den [[edge-coloring|ayrıt boyama]] ve kromatik indeks kavramlarını (@def:edge-coloring), @eq:col-index-lower alt sınırını, tam çizgelerin boyamalarını (@prop:col-round-robin), [[greedy-coloring|açgözlü boyamayı]] (@thm:greedy-bound), [[kempe-chain|Kempe zincirlerini]] (@def:col-kempe-chain), yüzleriyle birlikte [[plane-graph|düzlem çizgelerini]] ve dört renk teoremini (@thm:four-color) bilmeniz gerekir. Bölüm 1'den Menger teoremini (@thm:kcon-menger) bilmeniz gerekir. Bölüm 3'ten [[one-factorization|1-faktörizasyonları]] ve düzenli iki parçalı çizgeler için Kőnig teoremini (@thm:fctr-regular-bipartite) bilmeniz gerekir. Bölüm 4'ten Petersen çizgesinin Hamilton çizgesi olmadığını (@thm:ham-petersen) bilmeniz gerekir.
