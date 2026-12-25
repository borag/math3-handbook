---
title: Başa dönüş
source: content/S9-ratio-and-rate/07-percent-change/04-back-to-the-start.md
source_hash: "0ebd13e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

%20 zamdan sonra bir bilet 90 lira tutuyor. Zamdan önce kaç lira tutuyordu? Burada yeni değeri ve yüzdeyi biliyorsunuz, eski değeri arıyorsunuz. Eski değer bütündür ve bilinmeyendir.

## Değişim çarpanına bölün

@fig:pch-back içindeki resimde eski fiyatın yüzdeleri fiyatların üstündedir. %100, bilmediğiniz eski fiyatın üstündedir. %120 ise 90 liranın üstündedir.

::: figure fig:pch-back {fig=s9-pch-back width=1}
Yeni bir fiyattan geriye atılan adım. Yeni fiyat olan 90 lira, eski fiyatın %120'sidir. Bu yüzden %20, $90 \div 6 = 15$ liranın üstündedir ve %100, $5 \times 15 = 75$ liranın üstündedir.
:::

%120, %20'lik 6 adımdır. Bu yüzden %20'lik bir adım $90 \div 6 = 15$ liranın üstündedir ve %100 de 5 adımdır: $5 \times 15 = 75$ lira. Eski fiyat 75 liraydı. Kontrol edin: 75 liranın %20'si 15 liradır ve $75 + 15 = 90$ lira.

::: proposition prop:pch-back (Değişimden önceki değer)
Bir nicelik $m$ değişim çarpanıyla değişiyor ve $m$ sıfır değil. Yeni değeri $y$ ise eski değeri $y \div m$'dir.
:::

::: proof
Eski değere $x$ deyin. O zaman $y = m \times x$ olur. Her iki tarafı $m$'ye bölün: $x = y \div m$.
:::

Burada yine @prop:pct-whole kullanılır: yeni değer eski değerin $\%(100 \times m)$'sidir ve eski değer bütündür. Bilet için $m = 1.2$ ve $90 \div 1.2 = 75$ lira.

::: example ex:pch-back-sale (İndirimden önceki fiyat)
%25 indirimde bir lambanın fiyatı 45 lira. İndirimden önceki fiyat neydi?

Değişim çarpanı $1 - 0.25 = 0.75$'tir. Eski fiyat $45 \div 0.75 = 60$ liradır. Kontrol edin: 60 liranın %25'i 15 liradır ve $60 - 15 = 45$ lira.
:::

::: example ex:pch-back-tax (Vergili bir fiyat)
Bir dükkân her fiyata %10 vergi ekliyor. Vergiyle birlikte bir sandalyenin fiyatı 132 lira. Vergisiz fiyat kaç liradır?

Değişim çarpanı 1.1'dir. Vergisiz fiyat $132 \div 1.1 = 120$ liradır. Vergi $132 - 120 = 12$ liradır ve bu 120 liranın %10'udur.
:::

::: pitfall pit:pch-back-wrong (Yüzdeyi yeni değerden almayın)
Bilet %20 zamdan sonra 90 lira tutuyor. Leo 90 liradan %20 düşüyor: $90 - 18 = 72$ lira. Ama 72 lira yanlıştır. Zam, 90 liranın değil, eski fiyatın %20'siydi. 90 liradan 72 liraya geri adım 90 lirayı bütün alır, yani daha büyük bir bütünün %20'si kadar bir azalıştır. Kontrol edin: 72 liranın %20'si 15 liradan azdır, bu yüzden %20 artan 72 lira, $72 + 15 = 87$ liradan azdır, 90 lira değildir. Geri dönmek için değişim çarpanına bölün.
:::

Geriye atılan adım, değişimin ters işlemidir. $m$ çarpanı eski değeri yeni değere götürür, $m$'ye bölme de yeni değeri eski değere geri götürür. Bu yüzden bir değişimden geri dönmek, aynı yüzdeyle ters yönde bir değişim değildir. %20'lik bir artışın ters işlemini yapmak için 1.2'ye bölersiniz. Bu, $\tfrac{1}{1.2} = \tfrac{5}{6}$ ile çarpmaktır ve $\tfrac{1}{6}$ kadar, yani yaklaşık %16.7 azalıştır.

::: check chk:pch-back
1. %25 arttıktan sonra bir paket unun kütlesi 1.5 kg oluyor. Önceki kütlesi neydi?
2. %40 indirimden sonra bir ceketin fiyatı 72 lira. İndirimden önceki fiyat neydi?
3. Bir kasaba %8 büyüyerek 5400 kişi oldu. Önceden kaç kişi vardı?
:::
