---
title: Akışlar ve kesimler
source: content/C7-combinatorial-optimization/04-flows-cuts/index.md
source_hash: "9d75b278"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sekiz kasabanın haritasında her yolun yanındaki sayı artık bir kapasitedir ve dakikadaki kamyon sayısıyla ölçülür. Dakikada kaç kamyon A'dan çıkıp F'ye varabilir? A'daki yollara dokuz kamyon, F'deki yollara beş kamyon sığar. Ama yalnızca üçü varır. @fig:fcut-opening nedenini gösterir: A'dan F'ye giden her rota CD, CF ve DE yollarından birini kullanır ve bunların her biri bir kamyon taşır.

::: figure fig:fcut-opening {fig=c7-fcut-opening width=0.8}
Kapasiteleriyle harita. Bir yolun üzerindeki sayı, yolun her yönde dakikada taşıdığı kamyon sayısıdır. Kesikli eğri D, F ve G kasabalarının çevresinden geçer. Yalnızca kalın çizilen üç yolu, CD, CF ve DE'yi keser ve bunlar birlikte 3 kamyon taşır. Demek ki bu üç kasabaya dakikada 3'ten fazla kamyon giremez.
:::

Bir akış ve bir kesim, aynı doğrusal programın iki yüzüdür. D12 bunların nasıl bulunacağını gösterdi. Bu bölüm daha fazlasını ister: daha hızlı algoritmalar, maliyeti en küçük olan akışlar ve bütün kasaba çiftleri arasındaki en küçük kesimlerin hepsi birden. Neredeyse her cevap, ayrı bir programın kontrol edebileceği bir sertifikayla birlikte gelir.

Kısım 4.2 ve 4.3 en büyük akışı, Kısım 4.4-4.6 maliyetli akışları, Kısım 4.7 ve 4.8 bütün bir ağın en küçük kesimlerini ele alır. Kısım 4.9 programların adımlarını sayar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- akış problemini ve dualini yazmak ve kesirli bir kesimi ondan daha pahalı olmayan bir kesime dönüştürmek;
- bir akışı en çok $m$ yola ve döngüye ayırmak;
- itme-yeniden etiketleme algoritmasını elle çalıştırmak ve $O(n^2 m)$ sınırını ispatlamak;
- bir akışın maliyetinin en küçük olduğunu fiyatlarla ispatlamak ya da akışı bir negatif döngü boyunca iyileştirmek;
- ardışık en kısa yollarla ve en küçük ortalamalı döngülerle en ucuz akışları bulmak ve her biri için hangi sınırın geçerli olduğunu söylemek;
- $n - 1$ akış hesabıyla, herhangi iki köşe arasında bir en küçük kesimi gösteren bir ağaç kurmak;
- bir çizgenin en küçük kesimini akış kullanmadan bulmak ve en küçük kesimlerin sayısını sınırlamak.

## Ön koşullar

D12'den [[flow-network|akış ağları]], [[residual-network|artık ağ]] (@def:flw-residual), en büyük akış ve en küçük kesim teoremi (@thm:flw-max-flow-min-cut) ve tam değerli akışlar (@thm:flw-integrality) gerekir. Bölüm 2'den bütün biçimler için dualite (@prop:pldy-duality) gerekir. Bölüm 3'ten olurlu potansiyeller ve indirgenmiş maliyetler (@def:spst-potential) ile bir döngünün en küçük ortalaması (@def:spst-mean-cycle) gerekir. D1'den Dijkstra algoritması (@alg:dijkstra) gerekir.
