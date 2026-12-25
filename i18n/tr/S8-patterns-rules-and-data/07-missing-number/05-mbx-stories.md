---
title: Bir hikâyeden denkleme
source: content/S8-patterns-rules-and-data/07-missing-number/05-mbx-stories.md
source_hash: "46b1596b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren, hepsi aynı fiyatta 3 kalem ve fiyatı 2 lira olan bir defter alıyor. Toplam 11 lira ödüyor. Bir kalemin fiyatı kaç liradır? Eren beş adımı izler.

1. Bilinmeyeni seçin. Bir kalemin fiyatı $\square$ olsun.
2. @fig:mbx-story içindeki gibi hikâyenin şeridini çizin.
3. Denklemi yazın: $3 \times \square + 2 = 11$.
4. Çözün. “$+ 2$” adımını geri alın: $11 - 2 = 9$. “$\times 3$” adımını geri alın: $9 \div 3 = 3$.
5. Hikâyede kontrol edin ve cevabı sözle yazın. Tanesi 3 liradan üç kalem ve defter $9 + 2 = 11$ lira tutar. Bir kalemin fiyatı 3 liradır.

::: figure fig:mbx-story {fig=s8-mbx-story width=1}
Eren'in hikâyesinin şeridi: kalemler için üç eşit parça ve defter için 2'lik bir parça birlikte 11 eder.
:::

::: example ex:mbx-cinema (Sinema biletleri)
Dört arkadaş sinema için 4 bilet ve fiyatı 6 lira olan bir kova patlamış mısır alıyor. Toplam 38 lira ödüyorlar. Bir biletin fiyatına $b$ deyin. O zaman $4b + 6 = 38$ olur. “$+ 6$” adımını geri alın: 32. “$\times 4$” adımını geri alın: 8. Bir biletin fiyatı 8 liradır. Kontrol edin: $4 \times 8 + 6 = 38$. Burada $b$ bir fiyattır, bir bilet değildir (@sec:ltr-number).
:::

::: example ex:mbx-ages (İki yaş)
Kim'in teyzesi Kim'in 3 katı yaşında ve Kim'den 20 yaş büyük. Kim için 1 kutuluk, teyze için 3 kutuluk bir şerit çizin. Teyzenin şeridi 2 kutu daha uzundur ve bu 20 yıldır. O hâlde $2 \times \square = 20$ ve $\square = 10$ olur. Kim 10 yaşında. Kontrol edin: teyzesi $3 \times 10 = 30$ yaşında ve $30 - 10 = 20$.
:::

::: pitfall pit:mbx-question (Sorulan soruyu cevaplayın)
İki yaş hikâyesinde sorunun “Teyze kaç yaşında?” olduğunu varsayın. Kutu 10'dur ama 10, Kim'in yaşıdır. Cevap $3 \times 10 = 30$ yaştır. Cevaplamadan önce soruyu yeniden okuyun.
:::

## Oyun: Sayı tutma

2 oyuncu için, kâğıt ve kalemle.

1. A oyuncusu 1'den 20'ye kadar bir doğal sayı tutar ve onu gizli tutar.
2. A, sayıyla iki işlemi sesli yapar: “İki katını alıyorum. 5 ekliyorum.” gibi. Sonra sonucu söyler.
3. B oyuncusu $2 \times \square + 5 = 31$ gibi denklemi yazar ve @fig:mbx-game içindeki gibi çözer.
4. A gizli sayıyı gösterir. B doğru bulduysa bir puan alır. Sonra rolleri değiştirin.

::: figure fig:mbx-game {fig=s8-mbx-game width=1}
“Sayı tutma” oyununun bir turu. Kim'in gizli sayısı “$\times 2$” ve “$+ 5$” adımlarından geçer ve 31 verir. Eren adımları sağdan sola geri alır: $31 - 5 = 26$ ve $26 \div 2 = 13$.
:::

Oyunu zorlaştırmak için üç adım kullanın ya da “Kendisiyle çarpıyorum.” gibi bir adım ekleyin. O zaman B'nin tahmin etmesi, kontrol etmesi ve düzeltmesi gerekebilir.

::: check chk:mbx-stories
1. Kim, hepsi aynı fiyatta 5 çıkartma alıyor. 20 liralık bir kâğıt parayla ödüyor ve 5 lira para üstü alıyor. Bir denklem yazın ve bir çıkartmanın fiyatını bulun.
2. “Sayı tutma” oyununda Eren şöyle diyor: “4 ile çarpıyorum. 3 çıkarıyorum. 29 buluyorum.” Sayısı neydi?
3. Eren'in babası 41 yaşında. Babasının yaşı, Eren'in yaşının 4 katından 5 fazladır. Eren kaç yaşında?
:::
