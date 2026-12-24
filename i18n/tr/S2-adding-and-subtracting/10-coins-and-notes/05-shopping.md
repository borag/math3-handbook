---
title: Alışverişe çıkın
source: content/S2-adding-and-subtracting/10-coins-and-notes/05-shopping.md
source_hash: "bac273d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:money-shop içindeki oyuncak dükkânında her şeyin bir fiyat etiketi var.

::: figure fig:money-shop {fig=s2-money-shop width=1}
Bir oyuncak dükkânı: top 46, kitap 38, uçurtma 75 ve şapka 29.
:::

Kim topu ve kitabı almak istiyor. Kim ikisi için ne kadar öder? @fig:money-bar içindeki gibi bir şerit çizin. İki fiyat parçalardır ve bütün eksiktir. Demek ki Kim $46 + 38 = 84$ öder.

::: figure fig:money-bar {fig=s2-money-bar width=0.8}
Top ve kitap: parçalar 46 ve 38, bütün ise üstteki ?.
:::

Kim'in 90'ı var. Bu yeter mi? 90, 84'ten büyük, yani yeter. Kim'in para üstü $90 - 84 = 6$ olur.

::: proposition prop:money-enough (Yeterli para)
Birkaç şey için ödeme yapmak istiyorsanız fiyatlarını toplayın. Paranız toplama eşitse ya da toplamdan fazlaysa yeterli paranız vardır. Geriye kalan, paranızdan toplamı çıkarınca bulunur.
:::

::: proof (Neden işe yarar)
Her şey kendi fiyatı kadar tutar, bu yüzden hepsi birlikte fiyatların toplamı kadar tutar: yani toplam kadar. Paranız en az toplam kadarsa dükkâna toplamı verebilirsiniz. Elinizde kalan, paranızın geri kalanıdır. Bu, bütünden verdiğiniz parçanın çıkarılmasıyla, yani paranızdan toplamın çıkarılmasıyla bulunur.
:::

::: example ex:money-estimate (Önce tahmin edin)
Eren'in 100'ü var. Uçurtmayı ve şapkayı alabilir mi? Önce tahmin edin: 75, 80'e yakın, 29 da 30'a yakın, yani toplam 110'a yakın. Bu, 100'den fazla. Sonra tam olarak toplayın: $75 + 29 = 104$. Bu, 100'den fazla, yani Eren ikisini birden alamaz. Eren'e $104 - 100 = 4$ daha gerekiyor.
:::

::: pitfall pit:money-enough-each (Her fiyat daha az ama toplam daha fazla)
Canan'ın 70'i var. Şöyle diyor: “Top 46, şapka 29. Her biri 70'ten az, o hâlde ikisini de alabilirim.” Canan yanılıyor: $46 + 29 = 75$ ve bu, 70'ten fazla. Önce fiyatları toplayın, sonra paranızla karşılaştırın.
:::

## Oyun: Dükkân

Bu oyun iki ya da daha fazla oyuncu içindir. Gerçek ya da kâğıttan madenî paralara ve kâğıt paralara, fiyat etiketleri için kâğıda ve birkaç oyuncağa ihtiyacınız var. Oyunculardan biri satıcı olur. Satıcı her oyuncağın üzerine 1 ile 50 arasında bir fiyat yazar. Öbür oyuncu bir oyuncak alır ve 50'lik bir kâğıt parayla öder. Satıcı fiyattan ileriye doğru sayar ve para üstünü verir. Alıcı, fiyatla para üstünün 50 ettiğini kontrol eder. @fig:money-game içinde oyuncak 23 tutuyor ve satıcı para üstü olarak 20, 5 ve 2 veriyor, bunlar 27 eder. Sonra rolleri değiştirin.

::: figure fig:money-game {fig=s2-money-game width=1}
Dükkân oyunu. Fiyat 23. Alıcı 50 öder. Para üstü 20, 5 ve 2'dir, bunlar 27 eder.
:::

::: check chk:money-shop
1. @fig:money-shop içindeki fiyatları kullanın. Kitap ve şapka birlikte ne kadar tutar?
2. Eren'in 80'i var. Topu ve şapkayı alabilir mi? Geriye ne kadar kalır ya da daha ne kadar paraya ihtiyacı var?
3. Canan uçurtmayı 100'lük bir kâğıt parayla alıyor. Para üstü ne kadardır?
:::
