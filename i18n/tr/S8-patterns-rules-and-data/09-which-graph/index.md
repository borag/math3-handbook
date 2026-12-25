---
title: "Hangi grafik hikâyeyi anlatıyor?"
source: content/S8-patterns-rules-and-data/09-which-graph/index.md
source_hash: "40e01226"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, sınıfındaki 24 çocuğa okula nasıl geldiklerini soruyor. 12 çocuk yürüyerek, 6 çocuk otobüsle, 4 çocuk arabayla ve 2 çocuk bisikletle geliyor. Aynı veriler için @fig:wgr-opening içindeki gibi iki grafik çiziyor.

::: figure fig:wgr-opening {fig=s8-wgr-opening width=1}
24 çocuğun okula gelişi: 12 çocuk yürüyerek, 6 çocuk otobüsle, 4 çocuk arabayla ve 2 çocuk bisikletle geliyor. (a) Bir sütun grafiği. (b) Bir daire grafiği.
:::

Sütun grafiği, yürümenin en yaygın yol olduğunu ve otobüsle gelen çocukların sayısının bisikletle gelenlerin üç katı olduğunu hemen gösterir. Daire grafiği başka bir şey gösterir: sınıfın yarısı yürüyerek geliyor. Her grafik hikâyenin bir parçasını anlatır. Bu bölümde daire grafiğini okumayı ve çizmeyi, bir hikâye için grafik seçmeyi ve bir grafiğin gözü ne zaman aldattığını görmeyi öğreneceksiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir daire grafiğini bir bütünün parçaları olarak okumak;
- açıölçerle bir daire grafiği çizmek;
- bir hikâye için sütun grafiği, çizgi grafiği, daire grafiği ya da bir ızgara üzerindeki noktalar arasından seçim yapmak;
- gözü aldatan bir grafiğin hilelerini bulmak;
- sorudan grafiğe kadar veriyle bir hikâye anlatmak.

## Başlamadan önce

Çetele ile veri toplayabilir (@sec:collect-data) ve bir sütun grafiğini okuyabilirsiniz (@sec:read-and-compare). Bir çizgi grafiğini okuyabilirsiniz (@sec:lgraph-read). Bir sayının bir parçasını bulabilirsiniz (@sec:one-part-of-a-number). Bir açıyı derece cinsinden ölçebilir ve çizebilirsiniz (@sec:prot-drawing).

::: note {for=parents}
Bu bölüm, grafik seçmek ve onu dikkatle okumak hakkındadır. Çocuğun tanıdığı şekil grafiklerine, sütun grafiklerine ve çizgi grafiklerine, bir bütünün parçalarını gösteren daire grafiğini ekler. Ayrıca iki hileyi de gösterir: ölçeği sıfırdan başlamayan bir sütun grafiği ve iki yönde büyüyen bir resim. Sık yapılan hatalar, toplamları farklı iki daire grafiğini karşılaştırmak ve tek bir bütünün parçaları olmayan veriler için daire grafiği çizmektir. Nasıl yardım edebilirsiniz: bir gazetedeki ya da bir yiyecek paketindeki grafiklere birlikte bakın ve “Bu grafik sana ne düşündürmek istiyor? Yanıltıyor mu?” diye sorun.
:::
