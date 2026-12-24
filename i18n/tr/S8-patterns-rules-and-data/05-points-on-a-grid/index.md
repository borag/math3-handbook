---
title: Izgara üzerindeki noktalar
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/index.md
source_hash: "83e6468f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, okul bahçesinde küçük bir hazine kutusu saklıyor. Kareli kâğıda bir harita çiziyor ve haritayı şu notla birlikte Eren'e veriyor: “Kapıdan başla. Çit boyunca 4 kare yürü. Sonra haritada dümdüz yukarı doğru 3 kare yürü.” @fig:pog-opening haritayı gösteriyor. Eren notu izliyor ve kutuyu elma ağacının altında buluyor.

::: figure fig:pog-opening {fig=s8-pog-opening width=1}
Kim'in kareli kâğıda çizdiği okul bahçesi haritası. Kapıdan başlayan yol, çit boyunca 4 kare, sonra 3 kare yukarı giderek elma ağacının altındaki hazineye ulaşır.
:::

Kutuyu bulmak için iki sayı yetti: 4 ve 3. Bu bölümde bir ızgaranın herhangi bir noktasını iki sayıyla adlandırmayı öğreneceksiniz. İki sayının sırasının neden önemli olduğunu göreceksiniz. Şekilleri köşelerinden çizeceksiniz, noktaları ızgara üzerinde öteleyecek ve çizgilerin arasındaki noktaları bulacaksınız.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir ızgaranın bir noktasını iki sayıyla adlandırmak: önce sağa, sonra yukarı;
- bir noktayı iki sayısından yararlanarak işaretlemek;
- $(1, 4)$ ile $(4, 1)$ noktalarının neden farklı olduğunu görmek;
- bir şekli köşelerindeki noktalardan çizmek ve kenarlarının uzunluklarını bulmak;
- bir noktayı ya da bir şekli ızgara üzerinde ötelemek;
- ızgaranın çizgileri arasındaki noktaları bulmak.

## Başlamadan önce

Bir ekseni sağa, bir ekseni yukarı giden bir çizgi grafiğini okuyabiliyorsunuz (@sec:lgraph-read). Noktaları ve doğruları (@sec:pla-points-and-lines), dikdörtgen ve kareyi (@sec:shp-quadrilaterals) biliyorsunuz. 2.5 gibi ondalık gösterimleri sayı doğrusu üzerine yerleştirebiliyorsunuz (@sec:decimals-on-the-line).

::: note {for=parents}
Bu bölüm bir ızgaranın her noktasına bir ad verir: iki sayı, birincisi sağa, ikincisi yukarı. Bölüm 6'daki grafiklerin ve S10'daki koordinat düzleminin temelidir. Sık yapılan hata, iki sayının yerini değiştirmek ya da önce yukarı çıkmaktır. İkinci bir hata, çizgileri köşedeki 0'dan değil 1'den saymaktır. Nasıl yardım edebilirsiniz: kareli kâğıtta “Gizli gemiler” oyununu oynayın ve her noktayı yerleştirirken “koridor boyunca, sonra merdivenden yukarı” deyin.
:::
