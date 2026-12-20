---
title: Başa dönüş
source: content/S9-ratio-and-rate/07-percent-change/04-back-to-the-start.md
source_hash: "0ebd13e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

%20 zamdan sonra bir bilet 90 tutuyor. Zamdan önce kaç tutuyordu? Burada yeni değeri ve yüzdeyi biliyorsunuz, eski değeri arıyorsunuz. Eski değer bütündür ve bilinmeyendir.

## Değişim çarpanına bölün

@fig:pch-back içindeki resimde eski fiyatın yüzdeleri fiyatların üstündedir. %100, bilmediğiniz eski fiyatın üstündedir. %120 ise 90'ın üstündedir.

::: figure fig:pch-back {fig=s9-pch-back width=1}
Yeni bir fiyattan geriye atılan adım. Yeni fiyat olan 90, eski fiyatın %120'sidir. Bu yüzden %20, $90 \div 6 = 15$'in üstündedir ve %100, $5 \times 15 = 75$'in üstündedir.
:::

%120, %20'lik 6 adımdır. Bu yüzden %20'lik bir adım $90 \div 6 = 15$'in üstündedir ve %100 de 5 adımdır: $5 \times 15 = 75$. Eski fiyat 75'ti. Kontrol edin: 75'in %20'si 15'tir ve $75 + 15 = 90$.

::: proposition prop:pch-back (Değişimden önceki değer)
Bir nicelik $m$ değişim çarpanıyla değişiyor ve $m$ sıfır değil. Yeni değeri $y$ ise eski değeri $y \div m$'dir.
:::

::: proof
Eski değere $x$ deyin. O zaman $y = m \times x$ olur. Her iki tarafı $m$'ye bölün: $x = y \div m$.
:::

Bu, yine @prop:pct-whole önermesidir: yeni değer eski değerin $\%(100 \times m)$'üdür ve eski değer bütündür. Bilet için $m = 1.2$ ve $90 \div 1.2 = 75$.

::: example ex:pch-back-sale (İndirimden önceki fiyat)
%25 indirimde bir lambanın fiyatı 45. İndirimden önceki fiyat neydi?

Değişim çarpanı $1 - 0.25 = 0.75$'tir. Eski fiyat $45 \div 0.75 = 60$'tır. Kontrol edin: 60'ın %25'i 15'tir ve $60 - 15 = 45$.
:::

::: example ex:pch-back-tax (Vergili bir fiyat)
Bir dükkân her fiyata %10 vergi ekliyor. Vergiyle birlikte bir sandalyenin fiyatı 132. Vergisiz fiyat kaçtır?

Değişim çarpanı 1.1'dir. Vergisiz fiyat $132 \div 1.1 = 120$'dir. Vergi $132 - 120 = 12$'dir ve bu 120'nin %10'udur.
:::

::: pitfall pit:pch-back-wrong (Yüzdeyi yeni değerden almayın)
Bilet %20 zamdan sonra 90 tutuyor. Leo 90'dan %20 düşüyor: $90 - 18 = 72$. Ama 72 yanlıştır. Zam, 90'ın değil, eski fiyatın %20'siydi. 90'dan 72'ye geri adım 90'ı bütün alır, yani daha büyük bir bütünün %20'si kadar bir azalıştır. Kontrol edin: 72'nin %20'si 15'ten azdır, bu yüzden %20 artan 72, $72 + 15 = 87$'den azdır, 90 değildir. Geri dönmek için değişim çarpanına bölün.
:::

Geriye atılan adım değişimi geri alır. $m$ çarpanı eski değeri yeni değere götürür, $m$'ye bölme de yeni değeri eski değere geri götürür. Bu yüzden bir değişimden geri dönmek, aynı yüzdeyle ters yönde bir değişim değildir. %20'lik bir artışı geri almak için 1.2'ye bölersiniz. Bu, $\tfrac{1}{1.2} = \tfrac{5}{6}$ ile çarpmaktır ve $\tfrac{1}{6}$ kadar, yani yaklaşık %16.7 azalıştır.

::: check chk:pch-back
1. %25 arttıktan sonra bir paket unun kütlesi 1.5 kg oluyor. Önceki kütlesi neydi?
2. %40 indirimden sonra bir ceketin fiyatı 72. İndirimden önceki fiyat neydi?
3. Bir kasaba %8 büyüyerek 5400 kişi oldu. Önceden kaç kişi vardı?
:::
