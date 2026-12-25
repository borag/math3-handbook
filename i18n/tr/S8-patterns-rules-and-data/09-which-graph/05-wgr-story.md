---
title: Verilerle bir hikâye anlatın
source: content/S8-patterns-rules-and-data/09-which-graph/05-wgr-story.md
source_hash: "8928fddb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan, arkadaşlarının ne kadar okuduğunu öğrenmek istiyor. Beş adım izliyor.

1. Bir soru sorar: “Bu ay her birimiz kaç kitap okuduk?”
2. Veriyi toplar. Canan 5 arkadaşına sorar ve bir çetele tutar. Kim 4 kitap, Eren 7, Mai 2, Sam 5 ve Tom 7 kitap okumuş.
3. Grafiği seçer. Her arkadaşın miktarını karşılaştırdığı için bir sütun grafiği seçer.
4. Grafiği çizer: bir başlık, her sütunun altında bir ad ve 0'dan başlayan, aralıkları eşit bir ölçek koyar.
5. Grafiğin neyi gösterdiğini cümlelerle söyler.

5\. adım için Canan, Bölüm 8'deki aritmetik ortalamayı bulur: $4 + 7 + 2 + 5 + 7 = 25$ ve $25 \div 5 = 5$. Sütun grafiğinin üzerine 5 hizasından kesikli bir çizgi çizer. Sonra şöyle yazar: “Beş arkadaşım ortalama 5 kitap okudu. Eren ve Tom ortalamadan fazla, Kim ve Mai ortalamadan az okudu. Sam tam ortalama kadar, yani 5 kitap okudu.”

::: example ex:wgr-sentences (Bir grafik hakkında iyi cümleler)
Bir grafik hakkında iyi bir cümle bir sayı ve bir karşılaştırma verir. Örneğin, “Sınıfın yarısı yürüyerek geliyor: 24 çocuğun 12'si.” Zayıf bir cümle yalnızca bir sütunu okur, örneğin “12 çocuk yürüyor”. Okuyucunun neyi görmesi gerektiğini söyleyin.
:::

::: pitfall pit:wgr-no-title (Adı olmayan bir grafik)
Eren, üç sütunlu ama başlığı, adları ve ölçeği olmayan bir sütun grafiği gösteriyor. Kimse onu okuyamaz. Bir grafiğin bir başlığı, her sütun ya da dilim için bir adı ve ölçeğin sayıları olmalıdır. Sayıların yanında “cm” ya da “çocuk” gibi birim de yazılmalıdır.
:::

::: check chk:wgr-story
1. Sam şunu soruyor: “Gölgemin uzunluğu saat 9'dan 15'e kadar nasıl değişiyor?” Hangi grafiği çizmelidir?
2. 4 bitkinin boyları 12, 15, 9 ve 16 cm. Aritmetik ortalamalarını bulun. Ortalama çizgisi bir sütun grafiğinde nereye gelir?
3. @fig:wgr-day içindeki, Kim'in gününü gösteren daire grafiği hakkında iyi bir cümle yazın.
:::

## Oyun: Hile avı

2 oyuncu ya da 2 takım için; kâğıt, cetvel ve açıölçer gerekir.

1. Her oyuncu küçük bir veri listesi alır, örneğin 3 çocuğun oyları ya da 20 çocuğun evcil hayvanları.
2. Her oyuncu veriyi gizlice bir grafikle gösterir. Bir hile koyabilir: 0'dan başlamayan bir ölçek, eşit olmayan adımlar, iki yönde büyüyen bir resim ya da yanlış açılı dilimler. Hilesiz, dürüst bir grafik de çizebilir.
3. Grafikleri değiştirin. Hileyi bulmak ve gerçek hikâyeyi söylemek ya da “hile yok” demek için bir dakikanız var.
4. Haklıysanız bir puan alırsınız. Yanıldıysanız grafiği çizen oyuncu bir puan alır.

@fig:wgr-game hileli bir grafik gösteriyor. Resmin açıklamasını okumadan önce hileyi bulabilir misiniz?

::: figure fig:wgr-game {fig=s8-wgr-game width=0.5}
Okulun önünden geçen arabalar, renklerine göre. Ölçeğin 0, 5, 10, 50 ve 100 sayıları eşit aralıklarla duruyor. Bu yüzden mavi sütun kırmızı sütunun iki katından kısa görünür ama 50 araba, 10 arabanın 5 katıdır.
:::
