---
title: İki parçalı Turán problemleri
source: content/D7-extremal-combinatorics/03-bipartite-turan/index.md
source_hash: "632cb4f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

7 satırı ve 7 sütunu olan bir kare tabloya sıfırlar ve birler yazın. Dört tane bir, iki satırda ve iki sütunda duruyorsa bir dikdörtgen oluşturur. Dikdörtgen yoksa tabloda en fazla kaç tane bir olabilir? @fig:zara-opening 21 tane bir içeren bir tabloyu ve yanında bu tablonun geldiği çizimi gösteriyor.

::: figure fig:zara-opening {fig=d7-zara-opening width=1}
(a) 7 satırı ve 7 sütunu olan bir tablo. Dolu 21 kare birlerdir ve hiç dikdörtgen yoktur. (b) Yedi nokta ve yedi doğru; doğrulardan biri çember olarak çizilmiştir. Tablonun $i$ satırı $i$ noktasına aittir ve bu satırdaki birler bu noktadan geçen doğruları gösterir. Tablonun $j$ sütununun doğrusu, 123, 145, 167, 246, 257, 347, 356 kümelerinin $j$'inci olanıdır.
:::

İki nokta bir ortak doğru üzerindedir, bu yüzden iki satır birlerin bulunduğu bir sütunu paylaşır, iki sütunu değil. Tabloda 22 tane bir olamaz ve ikililerin sayılması bunu üç satırlık bir hesapla gösterir. Böylece tablolar hakkındaki bir sorunun cevabı geometriden gelir.

Tablo aynı zamanda bir çizgedir. Satırlar ve sütunlar köşelerdir ve tablodaki her “bir”, kendi satırı ile kendi sütunu arasında bir ayrıttır. O zaman bir dikdörtgen, uzunluğu 4 olan bir döngüdür. Demek ki soru, her sınıfında 7 köşe olan ve $C_4$ içermeyen iki parçalı bir çizgenin en büyük ayrıt sayısını sorar. Bu bölümün konusu böyle sorulardır. $H$ iki parçalı bir çizge ise $H$'nin Turán yoğunluğu 0'dır ve Erdős ile Stone'un teoremi yalnızca $\operatorname{ex}(n, H) = o(n^2)$ verir. $\operatorname{ex}(n, H)$ sayısının gerçek büyüklük mertebesi $n^2$'nin çok altındadır ve az sayıda çizge için bilinir. Her ispatta üst sınır saymadan, alt sınır ise cebirden ya da geometriden gelir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Zarankiewicz fonksiyonu $z(m, n; s, t)$'yi tanımlamak ve küçük değerleri elle ve bir aramayla hesaplamak;
- Kővári, Sós ve Turán'ın sınırını matrisler için ispatlamak ve çizgeler için olan sınırı bundan çıkarmak;
- Reiman'ın $z(n, n; 2, 2)$ için sınırını ispatlamak ve eşitliğin bir projektif düzlem anlamına geldiğini göstermek;
- $p^2$ elemanlı bir cisim üzerinde norm çizgesini kurmak ve bu çizgenin üç köşesinin en çok iki ortak komşusu olduğunu ispatlamak;
- $n$ köşeli ve $C_{2k}$ içermeyen bir çizgenin $8k \, n^{1 + 1/k}$ sayısından az ayrıtı olduğunu ispatlamak;
- $k = 2, 3, 5$ için bu mertebenin doğru olduğunu gösteren, $C_4$, $C_6$ ya da $C_{10}$ içermeyen çizgeler kurmak;
- iki parçalı çizgelerin üsleri ve düzlemdeki birim uzaklıkların sayısı hakkında neyin bilindiğini söylemek.

## Ön koşullar

D3 Bölüm 8'den [[extremal-number|ekstremal sayı]] $\operatorname{ex}(n, H)$ (@def:tur-extremal-number), $\operatorname{ex}(n, K_{s,t})$ için sınır (@thm:tur-kst) ve [[polarity-graph|kutupluluk çizgesi]] (@thm:tur-polarity) gerekir. D1'den [[bipartite-graph|iki parçalı çizgeler]], bir çizgedeki [[graph-distance|uzaklıklar]] ve [[breadth-first-search|genişlik öncelikli arama]] gerekir. D3 Bölüm 11'den bir asal modülüne göre kareler (@prop:srg-squares-mod-p) gerekir ve bir alıştırma dostluk teoremini (@thm:srg-friendship) kullanır. D4 Bölüm 2'den [[deletion-method|silme yöntemi]] ve bir alıştırma için kesişme lemması (@thm:altr-crossing-lemma) gerekir. D4 Bölüm 6'dan iki parçalı çizgeler için bir sınır kullanırız (@thm:drch-turan-bipartite). Bu ciltteki Bölüm 2, iki parçalı çizgelerin neden kendilerine ait bir teoriye ihtiyaç duyduğunu açıklar (@thm:esst-erdos-stone). Sonlu cisimler hakkında bilgi gerekmez: kullandığımız tek cisim elle kurulur.
