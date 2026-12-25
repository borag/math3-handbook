---
title: Biri artınca öbürü azalır
source: content/S9-ratio-and-rate/11-inverse-proportion/01-more-means-less.md
source_hash: "75af57d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai 12 kurabiye pişiriyor ve onları arkadaşlarıyla eşit olarak paylaşıyor. 2 arkadaşı gelirse her biri 6 kurabiye alır. 3 arkadaşı gelirse her biri 4 kurabiye alır. 6 arkadaşı gelirse her biri yalnızca 2 kurabiye alır. @fig:ivp-cookies, 12 kurabiyeyi paylaşmanın dört yolunu gösteriyor. Her dizilimde bir satır, bir arkadaşın payıdır.

::: figure fig:ivp-cookies {fig=s9-ivp-cookies width=1}
Eşit olarak paylaşılan on iki kurabiye. (a) 2 arkadaşın her biri 6 alır. (b) 3 arkadaşın her biri 4 alır. (c) 4 arkadaşın her biri 3 alır. (d) 6 arkadaşın her biri 2 alır. Satır sayısı ile bir satırdaki sayının çarpımı her zaman 12'dir.
:::

Arkadaş sayısı arttıkça her pay küçülür. Ama paylar gelişigüzel küçülmez. Kurabiye sayısı değişmez, bu yüzden arkadaş sayısı ile bir payın büyüklüğünün çarpımı her zaman 12'dir. Bölümün tamamının fikri budur.

## İki tür değişim

Bölüm 9'da [[proportional-relationship|doğru orantı]] ile tanıştınız. Orada bir nicelik 2 ile çarpılınca diğeri de 2 ile çarpılıyordu. Kurabiyelerde ise tersi olur. 2 arkadaştan 4 arkadaşa geçin: arkadaş sayısı 2 ile çarpılır, pay 6'dan 3'e iner, yani 2'ye bölünür. 2 arkadaştan 6 arkadaşa geçin: arkadaş sayısı 3 ile çarpılır, pay 6'dan 2'ye iner, yani 3'e bölünür.

::: example ex:ivp-cookie-table (Kurabiye tablosu)
| Arkadaş | 1 | 2 | 3 | 4 | 6 | 12 |
| --- | --- | --- | --- | --- | --- | --- |
| Her birine kurabiye | 12 | 6 | 4 | 3 | 2 | 1 |
| Arkadaş çarpı kurabiye | 12 | 12 | 12 | 12 | 12 | 12 |

Tabloyu soldan sağa okuyun. Üst satır artar, ortadaki satır azalır. Alt satır aynı kalır: Mai'nin pişirdiği kurabiye sayısıdır.
:::

::: proposition prop:ivp-fair-share (Eşit pay)
Bir $T$ miktarı $n$ kişi arasında eşit olarak paylaşılıyor. O zaman her kişi $T \div n$ alır ve kişi sayısı ile bir payın büyüklüğünün çarpımı, her kişi sayısı için $T$'dir.
:::

::: proof
Eşit paylaşmak, miktarı her kişiye bir tane olmak üzere $n$ eşit paya bölmek demektir. Bu yüzden her pay $T \div n$'dir. $n$ payı yeniden bir araya getirin: $T \div n$ büyüklüğünde $n$ eşit pay yine bütün miktarı verir, yani $n \times (T \div n) = T$. Bu, $n$'nin değerini kullanmaz, bu yüzden her kişi sayısı için geçerlidir.
:::

## Biri artınca öteki azalır, ama her zaman böyle değil

Birçok hikâye “biri artınca öteki azalır” biçimindedir. Ama bunların bazıları kurabiyelere benzemez. İşte aynı görünen ama farklı olan bir hikâye.

::: example ex:ivp-tank (Ters orantılı olmayan bir durum: su deposu)
Bir depoda 60 litre su var. Alttaki bir musluk her dakika 10 litre su akıtıyor. 1 dakika sonra 50 litre, 2 dakika sonra 40 litre kalır ve 6 dakika sonra depo boşalır. @fig:ivp-tank kalan suyu gösteriyor.

Süre arttıkça kalan su azalır. Ama iki niceliği çarpın: 1 dakika sonra $1 \times 50 = 50$, 2 dakika sonra $2 \times 40 = 80$, 3 dakika sonra $3 \times 30 = 90$. Çarpım değişiyor. Su dakikalar arasında paylaşılmıyor. Her dakika aynı miktarı, yani 10 litreyi götürür. Bu yüzden kalan su bölmeyle değil, çıkarmayla azalır.
:::

::: figure fig:ivp-tank {fig=s9-ivp-tank width=0.85}
Her dakika 10 L kaybeden 60 L'lik bir depoda kalan su. Noktalar aşağı inen ve iki ekseni de kesen bir doğru üzerindedir. Süre çarpı kalan su, bütün noktalar için aynı değildir.
:::

Demek ki “biri artınca öteki azalır” sözü yetmez. Neyin aynı kaldığına bakmalısınız. Kurabiyelerde çarpım aynı kalır. Depoda ise kalan su ile akan suyun toplamı aynı kalır: her zaman 60 litredir.

::: example ex:ivp-more-or-less (Daha fazla mı, daha az mı?)
Her hikâye için, birinci nicelik arttıkça ikincinin arttığını mı, azaldığını mı söyleyin.

1. Okul gezisi için otobüs sayısı ve her otobüsteki öğrenci sayısı. Otobüs sayısı arttıkça her otobüsteki öğrenci sayısı azalır.
2. Bir arabanın hızı ve 100 km'lik bir yolculuğun süresi. Hız arttıkça süre azalır.
3. Bir kitapta okuduğunuz sayfa sayısı ve kalan sayfa sayısı. Okunan sayfa arttıkça kalan sayfa azalır.
4. Aldığınız bilet sayısı ve tutar. Bilet sayısı arttıkça tutar artar.

1\. ve 2. hikâyelerde bir bütün paylaşılır. 3. hikâyede iki parça toplanıp bir bütün oluşturur. 4. hikâyede nicelikler birlikte büyür. @sec:direct-or-inverse kısmındaki testler bu hikâyeleri birbirinden ayırır.
:::

::: pitfall pit:ivp-not-every-less (Süre iki katına çıkınca su yarıya mı iner?)
Leo @fig:ivp-tank içindeki depoya bakıyor. Şöyle diyor: “3 dakika sonra depoda 30 L var. Süre iki katına çıkınca su yarıya iner, yani 6 dakika sonra 15 L olur.” Ama 6 dakika sonra depo boştur. “Biri iki katına çıkınca öteki yarıya iner” kuralı yalnızca çarpım sabitken geçerlidir. Yarıya bölmeden önce neyin aynı kaldığını bulun.
:::

::: check chk:ivp-more-less
1. Yirmi dört çıkartma eşit olarak paylaşılıyor. 3 kişi varsa her kişi kaç çıkartma alır? 4 kişi varsa? 8 kişi varsa?
2. Bir mum 20 cm uzunluğunda ve her saat 2 cm yanıyor. 0, 1, 2 ve 3 saat sonra kalan uzunluk için bir tablo yapın. Uzunluk çarpı süre her seferinde aynı mı?
3. 30 öğrencilik bir sınıf aynı büyüklükte gruplarla çalışıyor. 2, 3, 5, 6 ve 10 kişilik gruplar için grup sayısı ve bir grubun büyüklüğünü gösteren bir tablo yapın. Ne aynı kalıyor?
:::
