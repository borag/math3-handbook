---
title: En kısa yollar ve kapsayan ağaçlar
source: content/C7-combinatorial-optimization/03-paths-trees/index.md
source_hash: "79d9912a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sekiz kasabanın haritasını iplerle kurun. Her kasaba bir düğümdür ve her yol, uzunluğu santimetre olarak o yolun uzunluğu kadar olan bir ip parçasıdır. A düğümünü bir elinizle, G düğümünü öbür elinizle tutun ve ağ artık açılmayana kadar çekin. Elleriniz birbirinden ne kadar uzakta? @fig:spst-opening cevabı gösterir: 15 santimetre, yani A'dan G'ye giden bir en kısa rotanın uzunluğu. Gergin olan ipler rotanın kendisini gösterir.

::: figure fig:spst-opening {fig=c7-spst-opening width=0.95}
Bir ip ağı olarak harita. Bir düğümün düşey konumu, santimetre olarak derinliğidir; yatay konumun bir anlamı yoktur. Kalın düz çizgiyle çizilen ipler gergin, ince kesikli çizgiyle çizilenler gevşektir. Solda: A düğümü sabittir ve öbür bütün düğümler ondan aşağı sarkar. Sağda: A ile G, aralarındaki fark 15 olana kadar çekilmiştir ve öbür her düğüm, iplerinin izin verdiği kadar yukarıdadır. AC, CD ve DG ipleri iki resimde de gergindir.
:::

Ağ aynı anda iki problemi çözer. Gergin ipler bir en kısa rotadır. Düğümlerin derinlikleri hiçbir rotanın daha kısa olmadığını ispatlar, çünkü her ip ancak kendi uzunluğu kadar bir farkı kapatabilir. Bu, elinizde tuttuğunuz doğrusal programlama dualitesidir. Bu bölüm yollar, döngüler, ağaçlar ve yönlü ağaçlar için böyle bir ikinci problem bulur. Her seferinde bir algoritma, çözümü ve ispatı birlikte verir.

Kısım 3.1, iplerle yapılan akıl yürütmeyi kesinleştirir. Kısım 3.2, derinlikleri potansiyellere dönüştürür. Potansiyeller bir yolun en kısa olduğunu ispatlar ve bir aramaya yol gösterir. Kısım 3.3, aynı sayıyı kesimlerin bir paketlemesi olarak okur. Kısım 3.4, ortalama maliyeti en küçük olan bir döngü bulur. Kısım 3.5, kapsayan ağaç politopunun eşitsizliklerini bulur; dual çözüm Kruskal algoritmasının çalışmasından gelir. Kısım 3.6, daha zayıf bir gevşetmeyi inceler ve ne kadar kaybettirdiğini ölçer. Kısım 3.7 ve 3.8 ayrıtlara yön verir: bir en ucuz köklü yönlü ağaç ve ortak yayı olmayan birkaç köklü yönlü ağaç. Kısım 3.9, bütün sertifikaları ayrı programlarla kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yolun en kısa olduğunu bir olurlu potansiyelle ya da kesimlerin bir paketlemesiyle ispatlamak;
- Dijkstra aramasını, kalan uzaklığın bir tahminiyle yönlendirmek ve bunun hangi köşeleri aramadan kurtardığını söylemek;
- Karp formülüyle ortalama maliyeti en küçük olan bir döngü bulmak;
- kapsayan ağaç politopunu yazmak ve Kruskal algoritmasından bir dual çözüm okumak;
- kesimli gevşetme ile bölüntülü gevşetmeyi karşılaştırmak ve $2(1 - 1/n)$ çarpanını kullanmak;
- daraltma ile bir en ucuz köklü yönlü ağaç bulmak ve bunu kesimlerin bir paketlemesiyle ispatlamak; bir yönlü çizgede ortak yayı olmayan $k$ köklü yönlü ağaç bulunup bulunmadığına yayları sayarak karar vermek.

## Ön koşullar

D1'den Dijkstra (@alg:dijkstra) ve Kruskal (@alg:kruskal) algoritmaları ile [[spanning-tree|kapsayan ağaçlar]] hakkındaki olgular gerekir. D12'den ağırlıklı [[directed-graph|yönlü çizgeler]], Bellman ve Ford'un algoritması (@thm:gra-bellman-ford) ve Johnson'ın ağırlık değişikliği (@prop:gra-johnson) gerekir. Bölüm 2'den geliş vektörleri (@def:pldy-incidence-vector), bütün biçimler için dualite (@prop:pldy-duality) ve tamamlayıcı gevşeklik (@prop:pldy-slackness) gerekir.
