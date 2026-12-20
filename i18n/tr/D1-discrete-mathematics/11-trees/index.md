---
title: Ağaçlar
source: content/D1-discrete-mathematics/11-trees/index.md
source_hash: "24211877"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir şirket, her kasabadan her başka kasabaya bir sinyal gidebilsin diye on kasabayı kablolarla birleştirmek istiyor. Her kablonun bir fiyatı var. Bir halkayı kapatan kablo hiçbir zaman gerekmez: sinyal halkanın öbür yönünden gidebilir. Bu yüzden en ucuz ağda döngü yoktur ve ağ bağlantılıdır. Böyle bir çizge bir ağaçtır. Ağaçlar, en az ayrıta sahip bağlantılı çizgelerdir. Soy ağaçlarında, bilgisayardaki klasörlerde, Bölüm 10'daki arama ağaçlarında ve bir programda veri saklayan yapılarda karşımıza çıkarlar.

Bu bölüm, ağacın birkaç tanımının birbiriyle uyuştuğunu ispatlar ve yaprakları araç olarak kullanarak ağaçlar üzerinde tümevarımla nasıl düşünüleceğini gösterir. Her bağlantılı çizgenin içinde bütün köşelere ulaşan bir ağaç vardır. Ayrıtların fiyatı olduğunda, iki açgözlü algoritma bu türden en ucuz ağacı bulur: birleştir-bul yapısıyla Kruskal algoritması ve Prim algoritması. Sonra bölüm ağaçları sayar. Kökü olan bir ağaç, ikili ağaçları ve Catalan sayılarını verir. Prüfer kodu ise Cayley formülünü ispatlar: etiketli $n$ köşe üzerinde $n^{n-2}$ ağaç vardır. @fig:trees-six içindeki resim, altı köşeli ağaçları izomorfizma farkıyla gösterir.

::: figure fig:trees-six {fig=d1-trees-six width=0.85}
Altı köşeli altı ağaç, izomorfizma farkıyla, her birinin yaprak sayısıyla birlikte. İlki $P_6$ yol çizgesi, sonuncusu $K_{1,5}$ yıldızıdır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ağacın olağan tanımlarının birbiriyle uyuştuğunu ispatlamak ve probleme uyan tanımı kullanmak;
- bir yaprağı adım olarak alıp ağaçlarla ilgili önermeleri tümevarımla ispatlamak;
- bağlantılı bir çizgenin kapsayan ağacını, ağırlıklı bir çizgenin en küçük kapsayan ağacını Kruskal ve Prim algoritmalarıyla bulmak;
- kesim özelliğini ve Kruskal algoritmasının doğruluğunu ispatlamak;
- birleştir-bul yapısını büyüklüğe göre birleştirme ve yol sıkıştırmayla açıklamak;
- ikili ağaçları saymak, etiketli bir ağacın Prüfer kodunu ve bir kodun ağacını hesaplamak;
- Cayley formülünü ispatlamak.

## Ön koşullar

Bölüm 10'u bilmeniz gerekir: yürüyüşler, yollar, döngüler, bileşenler, köprüler (@prop:conn-bridge-cycle) ve genişlik öncelikli aramanın arama ağaçları. Bölüm 3'ten @cor:bin-paths-below sonucundaki kafes yollarını, Bölüm 7'den Catalan sayılarını (@def:catalan-number) bilmeniz gerekir. F1'den [[strong-induction|güçlü tümevarım]] ve [[bijective|birebir örten fonksiyonlar]] gerekir. Son kısım A1'deki determinantları ve Laplace matrisini kullanır; bölümdeki başka hiçbir şey ona bağlı değildir.
