---
title: Olimpiyat problemlerinde çizgeler
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/index.md
source_hash: "bba40808"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Altı oyuncu bir turnuvada buluşuyor ve herhangi iki oyuncu, berabere bitmeyen bir oyun oynuyor. @fig:ogr-opening her oyunu kazanandan kaybedene giden bir okla çiziyor. Bütün oyuncuları, her oyuncu listedeki bir sonrakini yenmiş olacak biçimde her zaman sıralayabilir miyiz? Resimde 4, 0, 1, 2, 3, 5 listesi işe yarıyor. Rédei 1934'te her turnuva için böyle bir listenin var olduğunu ispatladı. İspat, bir programın çalıştırabileceği kısa bir tümevarımdır.

::: figure fig:ogr-opening {fig=d11-ogr-opening}
Altı oyunculu bir turnuva. Herhangi iki oyuncu arasında kazanandan kaybedene giden tek bir ok vardır. Renkli oklar, altı oyuncunun hepsinden geçen bir yol oluşturur: $4 \to 0 \to 1 \to 2 \to 3 \to 5$. Bu yolda her oyuncu bir sonrakini yenmiştir.
:::

Bu bölümdeki problemlerin çoğu çizgelerden söz etmez. Birbirini tanıyan insanlardan, karşılaşan oyunculardan, konular hakkındaki mektuplardan ve eldeki kartlardan söz eder. İlk adım köşeleri ve ayrıtları seçmektir. Bu adımdan sonra D1'in araçları devreye girer: el sıkışma lemması, Euler teoremi, Hall teoremi ve Ramsey teoremi. İkinci adım, bu araçları olimpiyat problemlerinin gerektirdiği gibi, önceki bölümlerdeki bir sayma fikriyle, bir tümevarımla ya da bir ekstremal seçimle kullanmaktır.

Kısım 1, sözle verilen problemleri çizgelere dönüştürür. Kısım 2 turnuvaları inceler: her turnuvada bütün oyunculardan geçen bir yol vardır ve en çok galibiyeti olan bir oyuncu, diğer her oyuncuya en çok iki adımda ulaşır. Kısım 3, çok sayıda ayrıtın bir üçgeni zorunlu kıldığını gösterir ve zorunlu kıldıkları üçgenleri sayar. Kısım 4 pariteyi kullanır: IMO 1991'deki etiketleme ve Gallai'nin her çizgeyi, içlerindeki dereceler çift olan iki parçaya ayırması. Kısım 5, Hall teoremini bir kart numarasına ve ders programlarına uygular. Kısım 6, IMO 1964'teki mektuplaşan on yedi kişiyi ve IMO 1992'deki dokuz noktayı çözer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- insanlar, oyunlar ya da nesneler hakkındaki bir problemi çizgeye dönüştürmek ve hangi şeylerin köşe, hangilerinin ayrıt olduğunu seçmek;
- bir turnuvanın bütün oyuncularından geçen bir yolu araya ekleme yoluyla bulmak ve en çok galibiyeti olan bir oyuncunun kral olduğunu ispatlamak;
- $n^2/4$'ten çok ayrıtın bir üçgeni zorunlu kıldığını ispatlamak ve üçgen sayısı için bir alt sınır vermek;
- derecelerin paritesini ve kullanılmamış ayrıtlar boyunca yürüyüşleri kullanmak ve herhangi bir çizgenin köşelerini, içlerindeki dereceler çift olan iki parçaya ayırmak;
- Hall teoremini, Fitch Cheney'in kart numarasındaki ve ders programlarındaki gibi derecelerle uygulamak;
- Ramsey türü problemleri bir köşedeki bölme yoluyla ve tek renkli üçgenleri sayarak çözmek.

## Ön koşullar

D1 Bölüm 9-14'teki çizgeleri bilmeniz gerekir: [[vertex-degree|dereceler]] ve el sıkışma lemması (@thm:handshake), [[connected-graph|bağlantılı çizgeler]] ve [[eulerian-circuit|Euler devreleri]], [[matching|eşlemeler]] ve Hall teoremi ve parti probleminin [[ramsey-number|Ramsey sayıları]]. Bu ciltten, Bölüm 1'deki tarzda [[proof-by-induction|tümevarımı]], Bölüm 5'teki [[pigeonhole-principle|güvercin yuvası ilkesini]] ve Bölüm 6'daki sayımları bilmeniz gerekir.
