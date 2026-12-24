---
title: Alışverişe çıkın
source: content/S2-adding-and-subtracting/10-coins-and-notes/05-shopping.md
source_hash: "bac273d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:money-shop içindeki oyuncak dükkânında her şeyin bir fiyat etiketi var.

::: figure fig:money-shop {fig=s2-money-shop width=1}
Bir oyuncak dükkânı: top 46 lira, kitap 38 lira, uçurtma 75 lira ve şapka 29 lira.
:::

Kim topu ve kitabı almak istiyor. Kim ikisi için ne kadar öder? @fig:money-bar içindeki gibi bir şerit çizin. İki fiyat parçalardır ve bütün eksiktir. Demek ki Kim $46 + 38 = 84$ lira öder.

::: figure fig:money-bar {fig=s2-money-bar width=0.8}
Top ve kitap: parçalar 46 ve 38, bütün ise üstteki ?.
:::

Kim'in 90 lirası var. Bu yeter mi? 90, 84'ten büyük, yani yeter. Kim'in para üstü $90 - 84 = 6$ lira olur.

::: proposition prop:money-enough (Yeterli para)
Birkaç şey için ödeme yapmak istiyorsanız fiyatlarını toplayın. Paranız toplama eşitse ya da toplamdan fazlaysa yeterli paranız vardır. Geriye kalan, paranızdan toplamı çıkarınca bulunur.
:::

::: proof (Neden işe yarar)
Her şey kendi fiyatı kadar tutar, bu yüzden hepsi birlikte fiyatların toplamı kadar tutar: yani toplam kadar. Paranız en az toplam kadarsa dükkâna toplamı verebilirsiniz. Elinizde kalan, paranızın geri kalanıdır. Bu, bütünden verdiğiniz parçanın çıkarılmasıyla, yani paranızdan toplamın çıkarılmasıyla bulunur.
:::

::: example ex:money-estimate (Önce tahmin edin)
Eren'in 100 lirası var. Uçurtmayı ve şapkayı alabilir mi? Önce tahmin edin: 75, 80'e yakın, 29 da 30'a yakın, yani toplam 110'a yakın. Bu, 100'den fazla. Sonra tam olarak toplayın: $75 + 29 = 104$. Bu, 100'den fazla, yani Eren ikisini birden alamaz. Eren'e $104 - 100 = 4$ lira daha gerekiyor.
:::

::: pitfall pit:money-enough-each (Her fiyat daha az ama toplam daha fazla)
Canan'ın 70 lirası var. Şöyle diyor: “Top 46 lira, şapka 29 lira. Her biri 70 liradan az, o hâlde ikisini de alabilirim.” Canan yanılıyor: $46 + 29 = 75$ lira eder ve bu, 70 liradan fazla. Önce fiyatları toplayın, sonra paranızla karşılaştırın.
:::

## Oyun: Dükkân

Bu oyun iki ya da daha fazla oyuncu içindir. Gerçek ya da kâğıttan madenî paralara ve kâğıt paralara, fiyat etiketleri için kâğıda ve birkaç oyuncağa ihtiyacınız var. Oyunculardan biri satıcı olur. Satıcı her oyuncağın üzerine 1 lira ile 50 lira arasında bir fiyat yazar. Öbür oyuncu bir oyuncak alır ve 50'lik bir kâğıt parayla öder. Satıcı fiyattan ileriye doğru sayar ve para üstünü verir. Alıcı, fiyatla para üstünün 50 lira ettiğini kontrol eder. @fig:money-game içinde oyuncak 23 lira ve satıcı para üstü olarak 20, 5 ve 2 lira veriyor, bunlar 27 lira eder. Sonra rolleri değiştirin.

::: figure fig:money-game {fig=s2-money-game width=1}
Dükkân oyunu. Fiyat 23 lira. Alıcı 50 lira öder. Para üstü 20, 5 ve 2 liradır, bunlar 27 lira eder.
:::

::: check chk:money-shop
1. @fig:money-shop içindeki fiyatları kullanın. Kitap ve şapka birlikte ne kadar tutar?
2. Eren'in 80 lirası var. Topu ve şapkayı alabilir mi? Geriye ne kadar kalır ya da daha ne kadar paraya ihtiyacı var?
3. Canan uçurtmayı 100'lük bir kâğıt parayla alıyor. Para üstü ne kadardır?
:::
