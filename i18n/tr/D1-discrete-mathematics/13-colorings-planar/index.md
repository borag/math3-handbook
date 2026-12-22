---
title: Boyamalar ve düzlemsel çizgeler
source: content/D1-discrete-mathematics/13-colorings-planar/index.md
source_hash: "e7734489"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ülkelerin bir haritasını alın ve ortak sınırı olan iki ülke farklı renklerde olacak biçimde boyayın. Kaç renge ihtiyacınız var? 1852'de F. Guthrie dört rengin her harita için yetip yetmediğini sordu. Bu sorunun cevaplanması 124 yıl sürdü ve cevap için bir bilgisayar gerekti. Bu bölüm beş rengin yettiğini ispatlar.

::: figure fig:map-coloring {fig=d1-map-coloring width=0.95}
On bir ülkeli bir harita ve çizgesi. (a) Dört renkle boyanmış harita; ortak sınırı olan iki ülke farklı renktedir. (b) Her ülke için bir köşe ve her ortak sınır için bir ayrıt. 4 numaralı renkteki ülke beş ülkeyle komşudur ve bu beş ülke onun çevresinde uzunluğu tek sayı olan bir döngü oluşturur, bu yüzden üç renk yetmez.
:::

@fig:map-coloring ilk adımı gösteriyor: harita bir çizgeye dönüşür. Her ülke bir köşedir ve ortak sınırı olan iki ülkeyi bir ayrıt birleştirir. Bu durumda haritanın bir boyaması, çizgenin köşelerinin, her ayrıtın iki ucu farklı renkte olacak biçimde boyanmasıdır. Boyamalar her çizge için anlamlıdır ve planlamayla ilgili birçok işi anlatır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük çizgelerin kromatik sayısını bulmak; üst sınır için bir boyama, alt sınır için bir klik ya da uzunluğu tek sayı olan bir döngü kullanmak;
- açgözlü boyama algoritmasını çalıştırmak, $\chi(G) \le \Delta(G) + 1$ sınırını ispatlamak ve köşelerin sırasının neden önemli olduğunu açıklamak;
- bir çizgenin ancak ve ancak uzunluğu tek sayı olan döngüsü yoksa 2-boyanabilir olduğunu ispatlamak ve Brooks teoremini ifade etmek;
- Euler formülü $v - e + f = 2$'yi bağlantılı düzlem çizgeleri için ayrıt sayısı üzerinden tümevarımla ispatlamak;
- $K_5$ ve $K_{3,3}$ çizgelerinin düzlemsel olmadığını ispatlamak için $e \le 3v - 6$ sınırını kullanmak;
- beş renk teoremini Kempe zincirleriyle ispatlamak ve dört renk teoreminin tarihini anlatmak;
- köşe sayısı çift olan bir tam çizgenin ayrıtlarını herkesin herkesle oynadığı bir turnuvanın fikstürüyle boyamak.

## Ön koşullar

Bölüm 9'u bilmeniz gerekir: [[simple-graph|basit çizgeler]] (@def:simple-graph), [[vertex-degree|dereceler]] (@def:degree), [[subgraph|alt çizgeler]] (@def:subgraph), [[bipartite-graph|iki parçalı çizgeler]] (@def:bipartite-graph) ve el sıkışma sayımı @thm:handshake. Bölüm 10'u da bilmeniz gerekir: yollar, döngüler ve bağlantılı çizgeler (@def:path, @def:cycle, @def:connected) ve iki parçalı çizgeler için uzunluğu tek sayı olan döngü testi (@thm:bipartite-odd-cycle). Kısım 5, Bölüm 11'deki ağaçları ve yapraklarını kullanır (@def:tree, @prop:tree-two-leaves). Kısım 8, Bölüm 12'deki eşlemeleri kullanır (@def:matching). F1'den [[function|fonksiyonları]] ve [[proof-by-induction|tümevarımla ispatları]] bilmeniz gerekir. Kısım 5, Jordan eğri teoremini ispatsız ifade eder.
