---
title: Gözü yanıltan grafikler
source: content/S8-patterns-rules-and-data/09-which-graph/04-wgr-tricks.md
source_hash: "a25ffcdc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grafik sayılarıyla doğruyu söyleyebilir ve yine de gözü aldatabilir. Kim, Eren ve Mai okul temsilcisi olmak istiyor. Kim 48 oy, Eren 50 oy, Mai 52 oy alıyor. Mai, @fig:wgr-cut içindeki iki sütun grafiğini çiziyor.

::: figure fig:wgr-cut {fig=s8-wgr-cut width=1}
Aynı oylar, 48, 50 ve 52, iki sütun grafiğinde. (a) Ölçek 0'dan başlıyor. (b) Ölçek 46'dan başlıyor, bu yüzden Mai'nin sütunu Kim'inkinin 3 katı yüksek görünüyor.
:::

\(b) grafiğinde Kim'in sütunu 2 adım, Mai'nin sütunu 6 adım yüksekliğindedir. Mai'nin sütunu Kim'inkinin 3 katı yüksek görünür, sanki Mai açık farkla kazanmış gibi. Oysa 52 oy, 48 oydan yalnızca 4 fazladır. (a) grafiği gerçek hikâyeyi anlatır: üç sonuç birbirine yakındır.

::: proposition prop:wgr-zero (Sütunlar sıfırdan karşılaştırılır)
Ölçeği 0'dan başlayan ve aralıkları eşit olan bir sütun grafiğinde, uzunluğu iki katı olan bir sütun, iki katı kadar miktarı gösterir.
:::

::: proof (Neden işe yarar)
Adımlar 0'dan başlayarak eşitse, miktarın her birimi sütuna aynı uzunluğu ekler. Bu yüzden bir sütunun uzunluğu, miktar ile bir birimin uzunluğunun çarpımıdır. Miktar iki katına çıkınca uzunluk da iki katına çıkar. Ölçek 46'dan başlayınca her sütundan ilk 46 birim kesilir ve uzunluklar artık miktarları izlemez.
:::

Çizgi grafiği farklıdır. Çizgi grafiğini inişleri ve çıkışları için okursunuz, bu yüzden ölçeği ölçümlere yakın bir yerden başlayabilir. Bunu @sec:lgraph-scale kısmında gördünüz. Ölçeğin altındaki zikzak, okuyucuya bir parçanın kesildiğini söyler. Sütun grafiğinde okuyucu uzunlukları karşılaştırır, bu yüzden ölçeği 0'dan başlatın.

İkinci hile resimleri kullanır. Eren'in sınıfı 10 kg, Mai'nin sınıfı 20 kg kâğıt topluyor. @fig:wgr-picture içindeki (a) grafiğinde Mai'nin kutusunun hem yüksekliği hem genişliği Eren'in kutusununkinin iki katıdır.

::: figure fig:wgr-picture {fig=s8-wgr-picture width=1}
Eren'in sınıfı 10 kg, Mai'nin sınıfı 20 kg kâğıt topluyor. (a) Mai'nin kutusunun yüksekliği de genişliği de iki katı, bu yüzden kutu 4 katı büyüklükte görünüyor. (b) Yanıltmayan bir şekil grafiği: her 10 kg için bir kutu.
:::

Bir dikdörtgenin alanı uzunluğu ile genişliğinin çarpımıdır (@sec:arect-length-times-width). Yükseklik iki katına, genişlik de iki katına çıkınca alan $2 \times 2 = 4$ katına çıkar. Böylece göz, 2 katı değil 4 katı kadar kâğıt görür. (b) grafiği yanıltmaz: her kutu 10 kg'dır ve Mai'nin 2 kutusu var.

::: pitfall pit:wgr-steps (Adımları eşit olmayan bir ölçek)
Sütunlara bakmadan önce ölçekteki sayılara bakın. Bazı grafiklerde sayılar 0, 5, 10, 50, 100 diye, aralarındaki boşluk aynı olacak biçimde gider. O zaman sütunlar miktarları izlemez. Bu hileyle @sec:wgr-story kısmındaki oyunda karşılaşırsınız.
:::

::: check chk:wgr-tricks
1. İki dükkânın satışlarını gösteren bir sütun grafiğinin ölçeği 90'dan başlıyor. A dükkânı 95 oyuncak, B dükkânı 100 oyuncak sattı. B'nin sütunu A'nınkinin kaç katı yükseklikte görünür? B kaç oyuncak fazla sattı?
2. Bir afiş, 1 çocuk için bir madenî para, 3 çocuk için ise genişliği de yüksekliği de 3 katı olan bir madenî para gösteriyor. Büyük madenî para küçüğün kaç katı büyüklükte görünür?
3. Sıcaklıkların çizgi grafiğinin ölçeği neden 30'dan başlayabilir?
:::
