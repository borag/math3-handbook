---
title: "Çok olası mı, az olası mı?"
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/index.md
source_hash: "2e0e9c13"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim ile Eren zarla bir oyun oynuyor. Kim şöyle diyor: “Zar 6 gelirse kazanırım. Zar 1, 2, 3, 4 ya da 5 gelirse sen kazanırsın.” @fig:chc-opening içindeki resme bakın. Bu oyun adil mi?

::: figure fig:chc-opening {fig=s8-chc-opening width=0.9}
Bir zarın altı yüzü. Eren, 1, 2, 3, 4 ya da 5 gelince kazanır. Kim, 6 gelince kazanır.
:::

Bir sonraki atışı hangi çocuğun kazanacağını kimse söyleyemez. Ama Eren 5 yüzde kazanıyor, Kim ise yalnızca 1 yüzde kazanıyor. Bu yüzden Eren'in kazanma olasılığı çok daha yüksek. Bu bölümde bir olayın ne kadar olası olduğunu önce sözcüklerle, sonra sayılarla söylemeyi öğreneceksiniz. Sayıları gerçek zarlarla da kontrol edeceksiniz. Ayrıca bazı atların ötekilerden daha hızlı olduğu bir yarış oynayacaksınız.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir olasılığı imkânsız, az olası, yarı yarıya, çok olası ve kesin sözcükleriyle anlatmak;
- “6'da 1” gibi bir olasılığı bulmak için olası durumları saymak;
- bir oyunun adil olup olmadığını söylemek;
- iki torba pul gibi iki olasılığı karşılaştırmak;
- gerçek sonuçların olasılığa yaklaştığını ama her seferinde onunla aynı olmadığını görmek;
- iki zarın toplamlarının olasılıklarını bulmak.

## Başlamadan önce

Denk kesirleri bulabilir (@sec:multiply-top-and-bottom) ve kesirleri karşılaştırabilirsiniz (@sec:common-denominator). Çetele ile veri toplayabilir (@sec:collect-data) ve sütun grafiği çizebilirsiniz (@sec:draw-a-bar-graph). Bir tabloyu okuyabilirsiniz (@sec:iro-tables).

::: note {for=parents}
Bu bölüm olasılığın ilk fikirlerini verir. Sözcüklerle başlar, olayları imkânsızdan kesine uzanan bir çizgi üzerine yerleştirir, sonra “6'da 1” gibi bir olasılığı bulmak için eş olasılıklı durumları sayar. Temel bilgiler şunlardır: bir olasılık karşılaştırılabilir ve hesaplanabilir, gerçek sonuçlar ona yaklaşır ama her seferinde onunla aynı olmaz. Sık yapılan hatalar iki tanedir: art arda gelen başka sonuçlardan sonra bir sonucun “sırasının geldiğini” düşünmek ve iki zarın 11 toplamı gibi eş olasılıklı olmayan durumları saymak. Nasıl yardım edebilirsiniz: “Toplamların yarışı” oyununu oynayın ve her oyundan önce çocuğunuza hangi atın kazanmasını beklediğini sorun.
:::
