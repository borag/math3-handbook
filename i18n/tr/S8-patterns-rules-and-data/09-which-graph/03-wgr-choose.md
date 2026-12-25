---
title: Hangi hikâye için hangi grafik?
source: content/S8-patterns-rules-and-data/09-which-graph/03-wgr-choose.md
source_hash: "eef7ee05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her grafik türü kendi sorusuna cevap verir. @fig:wgr-four bildiğiniz dört grafik türünü ve her birinin en iyi cevapladığı soruyu gösteriyor.

::: figure fig:wgr-four {fig=s8-wgr-four width=1}
Dört grafik türü. (a) Sevilen meyvelerin sütun grafiği. (b) Saat 8 ile 16 arasındaki sıcaklığın çizgi grafiği. (c) 24 çocuğun okula nasıl geldiğini gösteren daire grafiği. (d) $2n + 1$ kuralı için bir ızgara üzerindeki noktalar.
:::

| Hikâye | Grafik |
| --- | --- |
| En çok hangisi? Kaç tane fazla? | sütun grafiği ya da şekil grafiği |
| Zamanla nasıl değişiyor? | çizgi grafiği |
| Bütünün ne kadarı? | daire grafiği |
| Bir sayıdan öbürü nasıl çıkıyor? | ızgara üzerindeki noktalar |

Sütun grafiği, meyveler ya da okula gidiş yolları gibi farklı türdeki şeylerin miktarlarını karşılaştırır. Çizgi grafiği, tek bir şeyin farklı zamanlardaki ölçümlerini birleştirir, böylece onun yükselip alçaldığını görürsünüz (@sec:lgraph-change). Daire grafiği her parçayı bütünle karşılaştırır. Izgara üzerindeki noktalar, @sec:drw-table-to-points kısmındaki gibi bir kuralı gösterir.

::: example ex:wgr-choose (Bir grafik seçin)
Sam, bir fasulye bitkisinin boyunu 6 hafta boyunca her hafta ölçüyor. Hikâye bitkinin zamanla nasıl büyüdüğüdür, bu yüzden bir çizgi grafiği çiziyor. Canan, otoparktaki arabaları renklerine göre sayıyor. Hangi rengin en yaygın olduğunu öğrenmek istiyor, bu yüzden bir sütun grafiği çiziyor. Kim, parasının ne kadarını kitaplara harcadığını göstermek istiyor, bu yüzden bir daire grafiği çiziyor.
:::

Bazen iki grafik de uygun olur. Mai'nin sınıfının verileri, @fig:wgr-opening içinde gördüğünüz gibi hem sütun grafiğine hem daire grafiğine uyar. O zaman cevaplamak istediğiniz soruya göre grafiği seçin.

::: pitfall pit:wgr-no-whole (Bütünü olmayan bir daire grafiği)
Eren, saat 8, 10, 12, 14 ve 16 için sıcaklıkların daire grafiğini çiziyor. Ama sıcaklıklar bir bütünün parçaları değildir: onları toplayınca işe yarar bir sonuç elde edemezsiniz. Her çocuk iki meyve seçebildiğinde de aynısı geçerlidir, çünkü parçaların toplamı bütün sınıftan fazla eder. Daire grafiği, bir bütün oluşturan parçalara ihtiyaç duyar.
:::

::: check chk:wgr-choose
Her hikâyeye en uygun grafik hangisidir?

1. 5 futbol takımının bu sezonki gol sayıları.
2. Kim'in saç uzunluğu, bir yıl boyunca her ay.
3. Bir okulun parasını kitaplara, yemeğe, ısınmaya ve başka şeylere nasıl harcadığı.
4. Tanesi 3 lira olan otobüs biletlerinden 1, 2, 3, ..., 10 tane alınca ödenen para.
:::
