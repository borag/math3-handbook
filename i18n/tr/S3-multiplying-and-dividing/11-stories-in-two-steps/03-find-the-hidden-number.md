---
title: Önce gizli sayıyı bulun
source: content/S3-multiplying-and-dividing/11-stories-in-two-steps/03-find-the-hidden-number.md
source_hash: "ed6dc188"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın annesi 3 kutu yumurta alıyor ve her kutuda 6 yumurta var. Bir kek için 7 yumurta kullanıyor. Kaç yumurta kalır? Soru, annesinin aldığı yumurta sayısını gerektiriyor ama hikâye bu sayıyı vermiyor. Bu sayı hikâyenin içinde gizlidir. Önce onu bulun, sonra soruyu cevaplayın. @fig:tws-steps iki adımı gösteriyor.

::: figure fig:tws-steps {fig=s3-tws-steps width=1}
Canan'ın annesinin yumurtaları. 1. adım: aldığı yumurtalar için altışarlı 3 eşit parçadan oluşan bir şerit. 2. adım: aynı şerit, kullandığı 7 yumurtaya ve kalan yumurtalara bölünmüş.
:::

- 1\. adım. 6 yumurtalık 3 kutu alıyor, yani $3 \times 6 = 18$ yumurta.
- 2\. adım. 18 yumurtanın 7'sini kullanıyor, yani $18 - 7 = 11$ yumurta kalır.

::: proposition prop:tws-hidden (Önce gizli sayıyı bulun)
İki adımlı bir hikâyede birinci adım, hikâyenin vermediği bir sayıyı bulur. İkinci adım, soruyu cevaplamak için bu sayıyı kullanır.
:::

::: proof (Neden işe yarar)
Her adım bildiğiniz iki sayıyı kullanır ve yeni bir sayı bulur. Soru, hikâyenin vermediği bir sayıyı gerektirir. Bu yüzden birinci adım, o sayıyı hikâyedeki iki sayıdan bulur. Bundan sonra soru için gereken bütün sayılar elinizdedir ve ikinci adım soruyu cevaplar.
:::

::: example ex:tws-share-after (Önce birleştirin, sonra paylaştırın)
Eren'in 14 kartı, Kim'in 10 kartı var. Kartlarını birleştirip 4 arkadaş arasında eşit olarak paylaştırıyorlar. Her arkadaşa kaç kart düşer? Gizli sayı, ikisinin birlikte kaç kartı olduğudur. 1. adım: $14 + 10 = 24$ kart. 2. adım: her arkadaşa $24 \div 4 = 6$ kart.
:::

::: pitfall pit:tws-extra (Gerek duymadığınız bir sayı)
Bir otobüste 10 koltuklu 4 sıra var. Otobüs denize kadar 50 km gidiyor. 8 koltuk boş. Otobüste kaç çocuk oturuyor? Kim 50 km'yi de ekliyor. Ama yol uzunluğu koltuk sayısını değiştirmez. 1. adım: $4 \times 10 = 40$ koltuk. 2. adım: $40 - 8 = 32$ çocuk. Başlamadan önce, sorunun hangi sayılara ihtiyacı olduğunu sorun.
:::

::: check chk:tws-hidden
1. Bir dükkânda 5 raf var ve her rafta 9 oyuncak duruyor. Dükkân 12 oyuncak satıyor. Kaç oyuncak kalır?
2. Kim 4 gün boyunca her gün 8 sayfa okuyor. Sonra 5 sayfa daha okuyor. Toplam kaç sayfa okur?
3. 3 çocuğun her birinin 7 şekeri var. Şekerleri birleştirip 7 arkadaş arasında eşit olarak paylaştırıyorlar. Her arkadaşa kaç şeker düşer?
:::
