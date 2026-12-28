---
title: Gezgin satıcı problemi
source: content/C7-combinatorial-optimization/12-travelling-salesman/index.md
source_hash: "0fd2b5e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sürücü sekiz kasabaya posta götürüyor ve akşam yemeğinde evde olmak istiyor. A'dan başlıyor ve her zaman görmediği en yakın kasabaya gidiyor. Bu, 42 km'lik bir tur verir. İş arkadaşı akşam haritayla oynuyor ve 38 km'lik bir tur buluyor. İkisi de @fig:trsp-opening içindedir. 37 km'lik bir tur var mıdır? Sürücü 2520 turun hepsini deneyebilir. Seksen kasaba için bunu kimse yapamaz.

::: figure fig:trsp-opening {fig=c7-trsp-opening width=0.98}
A'dan H'ye sekiz kasabanın ve yolların kilometre olarak uzunluklarının bulunduğu yol haritası. (a) Kalın çizgi, 42 km'lik A, B, E, D, G, F, C, H, A turudur. C'den H'ye gidiş CB ve BH yollarını kullanır, dolayısıyla B'den ikinci kez geçer. (b) 38 km'lik A, B, C, F, G, D, E, H, A turu.
:::

Bu, gezgin satıcı problemidir, bu cildin en ünlü problemi. NP-zordur, dolayısıyla en kısa turu her zaman bulan hızlı bir algoritma beklemiyoruz. İki şey mümkündür ve bu bölüm ikisini de yapar.

Birincisi bir vaattir. 1976'dan bir algoritma, hiçbir zaman en kısa turun bir buçuk katından uzun olmayan bir tur bulur. Elinizde olan üç aracı kullanır: bir en ucuz kapsayan ağaç, bir en ucuz mükemmel eşleme ve bir Euler devresi. Kırk yıldan uzun bir süre boyunca kimse bütün uzaklıklar için daha iyi bir sayı ispatlayamadı.

İkincisi, belirli bir harita için bir ispattır. Bir sayı, yani bir alt sınır, ve uzunluğu bu sayı olan bir tur ararız. O zaman bu tur en iyisidir ve bunu herkes kontrol edebilir. Böyle sınırlar, her kasaba kümesi için bir eşitsizliği olan bir doğrusal programdan ya da kasabalara fiyat konmuş kapsayan ağaçlardan gelir. İki yol da aynı sınıra götürür.

İki şey bu cildin dönüm noktasında buluşur. 1976 algoritmasının turu en çok, doğrusal programın değerinin $\frac32 - \frac1n$ katına mal olur. İspat, bir noktayı iki çokyüzlüye koyar: Bölüm 3'ün kapsayan ağaçlarının politopuna ve Bölüm 6'nın $T$-birleşimlerinin çokyüzlüsüne.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dolambaçlı bir yol doğrudan gidişten ucuz olabildiğinde neden hiçbir iyi vaadin mümkün olmadığını açıklamak;
- bir kapsayan ağaçtan bir tur bulmak ve onu, derecesi tek sayı olan köşeler üzerinde bir eşlemeyle iyileştirmek;
- kesim eşitsizlikleriyle doğrusal programı yazmak ve sağlanmayan bir eşitsizliği bir en küçük kesimle bulmak;
- turun en çok bu programın değerinin $\frac32 - \frac1n$ katına mal olduğunu ispatlamak;
- Held ve Karp'ın sınırını kapsayan ağaçlar ve fiyatlarla hesaplamak ve neden aynı sayı olduğunu göstermek;
- programın ya da algoritmanın bildiğimiz kadarıyla en kötü olduğu örnekleri çizmek;
- verilen iki kasaba arasında bir yol ve maliyetler yöne bağlı olduğunda bir tur bulmak;
- $\frac32$'nin altında ne bilindiğini söylemek ve 40 kasabalık bir turun en iyisi olduğunu bir bilgisayarla ispatlamak.

## Ön koşullar

Bu ciltten oranlar ve gevşetmeler (@def:gopt-ratio, @def:gopt-relaxation), kapalı yürüyüşler ve turlar (@prop:gopt-metric-closure), eşitsizliklerin ayrılması (@def:pldy-separation-problem) ve bir çizgenin en küçük kesimi (@thm:fcut-stoer-wagner) gerekir. Dönüm noktası, kapsayan ağaç politopunu (@thm:spst-tree-polytope), en ucuz mükemmel eşlemeleri ve $T$-birleşimlerini (@thm:wmat-edmonds-weighted, @thm:wmat-t-join) ve $T$-birleşimi çokyüzlüsünü (@thm:mpol-t-join) kullanır. Kısım 12.6 denklemler için fiyatları kullanır (@thm:tuni-geoffrion). D1'den Euler teoremi (@thm:euler-trail), D12'den [[np-hard|NP-zor]] problemler (@thm:ckl-hamiltonian) gerekir.
