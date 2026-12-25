---
title: Yüzde azalış
source: content/S9-ratio-and-rate/07-percent-change/02-percent-decrease.md
source_hash: "26119364"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir montun fiyatı 80 lira. İndirim döneminde dükkân fiyattan %20 düşüyor. Mont indirimde kaça satılır? Burada eski fiyat yine bütündür ve onun bir parçası çıkarılır. @fig:pch-decrease içindeki resim değişimi gösteriyor.

::: figure fig:pch-decrease {fig=s9-pch-decrease width=1}
80 lira, %20 azalıyor. Kesikli çizgili parça 80 liranın %20'si, yani 16 liradır ve kesilip atılır. Geriye kalan, şeridin %80'idir: $80 - 16 = 64$ lira.
:::

## Azalışın değişim çarpanı

::: definition def:pch-decrease (Yüzde azalış) {lean="none: the name of a change; the proposition of this section states the fact about the numbers"}
Bir niceliğin kaybettiği miktar eski değerinin $\%p$'si ise niceliğin **yüzde azalış**ı $\%p$'dir ya da nicelik $\%p$ azalır. Burada $p$ en fazla 100'dür.
:::

::: proposition prop:pch-decrease (Azalışın değişim çarpanı)
Bir $x$ niceliği $\%p$ azalıyor. O zaman yeni değeri $\left(1 - \tfrac{p}{100}\right) \times x$ olur. Yani $\%p$ azalışın değişim çarpanı $1 - \tfrac{p}{100}$'dür.
:::

::: proof
Kaybedilen miktar, @prop:pct-of gereğince $\tfrac{p}{100} \times x$'tir. Yeni değer, eski değerden kaybedilen miktar çıkarılarak bulunur: $x - \tfrac{p}{100} \times x = \left(1 - \tfrac{p}{100}\right) \times x$. Bu, dağılma özelliğinden gelir.
:::

Demek ki montun indirimli fiyatı $0.8 \times 80 = 64$ liradır. Azalışın değişim çarpanı 1'den küçüktür, artışın değişim çarpanı ise 1'den büyüktür. @fig:pch-multipliers içindeki resim iki tür değişimi tek bir yüzde doğrusunda gösteriyor.

::: figure fig:pch-multipliers {fig=s9-pch-multipliers width=1}
Eski değerin yüzdelerini gösteren bir doğruda değişimler. %20 azalış, %100'den %80'e geri gider: değişim çarpanı 0.8'dir. %35 artış, %100'den %135'e ilerler: değişim çarpanı 1.35'tir.
:::

%100 azalış geriye hiçbir şey bırakmaz, çünkü değişim çarpanı $1 - 1 = 0$'dır. Bir azalış %100'den fazla olamaz, çünkü bir niceliğin tamamından fazlasını çıkaramazsınız.

## İndirimler

İndirim, bir fiyatın azalmasıdır. 50 liralık bir fiyatta %30 indirim yapan bir dükkân, 50 liranın %30'unu çıkarır. @fig:pch-discount içindeki resim müşterinin ne ödediğini ve ne kadar tasarruf ettiğini gösteriyor.

::: figure fig:pch-discount {fig=s9-pch-discount width=1}
50 liralık bir fiyatta %30 indirim. Müşteri fiyatın %70'ini, yani 35 lirayı öder. %70 ile %100 arasındaki parça müşterinin tasarrufudur: 15 lira.
:::

Değişim çarpanıyla: müşteri $0.7 \times 50 = 35$ lira öder. İki adımla: 50 liranın %30'u 15 liradır ve $50 - 15 = 35$ lira eder. Değişim çarpanı ödenecek fiyatı hemen verir. İki adım ise tasarrufu da verir.

::: example ex:pch-sale (Bir dükkânda indirim)
Bir dükkân her fiyattan %15 düşüyor. Bir çift ayakkabının fiyatı 60 lira, bir çantanın fiyatı 40 lira. Mai indirimde ikisi için ne kadar öder?

Değişim çarpanı $1 - 0.15 = 0.85$'tir. Ayakkabı $0.85 \times 60 = 51$ lira, çanta $0.85 \times 40 = 34$ lira eder. Mai $51 + 34 = 85$ lira öder. Daha hızlı bir yol, toplamdan %15 düşmektir: $0.85 \times 100 = 85$ lira. Bu işe yarar, çünkü $0.85 \times 60 + 0.85 \times 40 = 0.85 \times (60 + 40)$.
:::

::: example ex:pch-water (Yazın bir gölet)
Bir gölette $12\,000$ L su var. Sıcak bir haftada gölet suyunun %8'ini kaybediyor. Geriye ne kadar su kalır?

Değişim çarpanı $1 - 0.08 = 0.92$'dir. Kalan su $0.92 \times 12\,000 = 11\,040$ L'dir.
:::

::: pitfall pit:pch-subtract-percent (Yüzdeyi fiyattan çıkarmayın)
Bir gömleğin fiyatı 40 lira ve indirim %25. Leo $40 - 25 = 15$ yazıyor. Bu yanlıştır, çünkü %25 indirim, fiyattan 25 lira düşmek demek değildir. %25, fiyatın dörtte biridir, yani 10 liradır. İndirimli fiyat $40 - 10 = 30$ liradır ya da $0.75 \times 40 = 30$ liradır.
:::

::: check chk:pch-decrease
1. 360'ı %25 azaltın: iki adımda ve tek adımda.
2. %5, %40 ve %62 azalışın değişim çarpanlarını yazın.
3. Bir bisikletin fiyatı 300 lira ve dükkân %12 indirim yapıyor. İndirimli fiyat kaçtır, tasarruf ne kadardır?
:::
