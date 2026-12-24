---
title: Para üstü
source: content/S2-adding-and-subtracting/10-coins-and-notes/04-change.md
source_hash: "6cb2a4f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan fiyatı 36 lira olan bir kitap alıyor. Elinde madenî para yok, yalnızca 50'lik bir kâğıt para var. Kâğıt parayı satıcıya veriyor. Kâğıt para kitaptan daha değerli, bu yüzden satıcı biraz para geri veriyor. Geri aldığınız paraya **para üstü** denir.

Canan ne kadar para üstü alır? Satıcı, @fig:money-change içinde olduğu gibi, fiyattan başlayıp Canan'ın ödediği paraya kadar ileriye doğru sayıyor. 36'dan bir sonraki onluğa, yani 40'a kadar 4 lira var. 40'tan 50'ye kadar 10 lira var. Demek ki para üstü $4 + 10 = 14$ lira olur. Satıcı Canan'a 10'luk bir madenî para ve iki tane 2'lik madenî para veriyor.

::: figure fig:money-change {fig=s2-money-change width=0.8}
36 liralık fiyattan ödenen 50 liraya doğru sayın: 40'a kadar 4, sonra 50'ye kadar 10. Para üstü 14 liradır.
:::

::: proposition prop:money-change (Para üstü bir çıkarmadır)
Bir fiyat için bir miktar para öderseniz ve bu miktar fiyattan büyükse para üstü, ödediğiniz miktardan fiyatın çıkarılmasıyla bulunur. Fiyat ile para üstü birlikte ödediğiniz miktarı verir.
:::

::: proof (Neden işe yarar)
Ödediğiniz para bütündür. Bütünün bir parçası eşya için dükkâna gider ve bu parça fiyattır. Öbür parça size geri döner ve bu para üstüdür. Şerit modelinde (@prop:bar-part) olduğu gibi eksik parça, bütünden bilinen parçanın çıkarılmasıyla bulunur. Bu yüzden para üstü, miktardan fiyatın çıkarılmasıyla bulunur ve fiyat ile para üstünün toplamı miktarı verir.
:::

Para üstünü iki yolla bulabilirsiniz: satıcının yaptığı gibi fiyattan ileriye doğru sayarak ya da alt alta çıkararak. İkisi de aynı cevabı verir.

::: example ex:money-change-100 (100'lük kâğıt parayla ödeme)
Eren fiyatı 63 lira olan bir top alıyor ve 100'lük kâğıt parayla ödüyor. İleriye doğru sayın: 63'ten 70'e 7, 70'ten 100'e 30 var. Para üstü $7 + 30 = 37$ lira olur. Kontrol edin: $63 + 37 = 100$.
:::

::: pitfall pit:money-change-check (Para üstünüzü kontrol edin)
Kim fiyatı 18 lira olan bir kalem alıyor. 20 lira ödüyor ve satıcı ona 12 lira veriyor. Kim kontrol ediyor: $18 + 12 = 30$, 20 değil. Para üstü yanlış. Doğrusu $20 - 18 = 2$ lira olmalı. Fiyat ile para üstünün ödediğiniz parayı verdiğini her zaman kontrol edin.
:::

::: check chk:money-change
1. Bir meyve suyu 27 lira. 30 lira ödüyorsunuz. Para üstünüz kaç liradır?
2. Bir şapka 45 lira. 50'lik kâğıt parayla ödüyorsunuz. Para üstünüz kaç liradır? Satıcı size hangi madenî parayı verebilir?
3. Bir oyun 74 lira. 100'lük kâğıt parayla ödüyorsunuz. Para üstünü bulmak için ileriye doğru sayın.
:::
