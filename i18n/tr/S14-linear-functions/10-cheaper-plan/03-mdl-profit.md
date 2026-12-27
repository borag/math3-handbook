---
title: Maliyet, gelir ve başa baş noktası
source: content/S14-linear-functions/10-cheaper-plan/03-mdl-profit.md
source_hash: "8b64c079"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hoa, okul şenliğinde satmak için bileklikler yapıyor. Başlangıç için gereken aletler ve boncuklar 120 lira tutuyor. Her bileklik için gereken ip ve boncuklar 3 lira daha tutuyor. Hoa her bilekliği 8 liraya satıyor. Hoa para kazanmaya başlamadan önce kaç bileklik satmalı?

## Maliyet ve gelir

$n$ bileklik için maliyeti $C = 3n + 120$, geliri $R = 8n$'dir. İkisi de doğrusal modeldir. Maliyetin sabit kısmı 120 lira, değişim oranı bileklik başına 3 liradır. Gelirin başlangıç değeri 0 lira, değişim oranı bileklik başına 8 liradır. Maliyet gelirden büyük olduğu sürece Hoa zarar eder, gelir daha büyük olunca kazanır.

::: definition def:mdl-break-even (Başa baş noktası) {lean="none: the school name for the common point of the graph of a cost model and the graph of an income model"}
Bir maliyet modeli ile bir gelir modelinin **başa baş noktası**, doğrularının kesiştiği noktadır. Birinci koordinatı, gelirin maliyete eşit olduğu ürün sayısıdır. İkinci koordinatı ise o tutardır.
:::

Demek ki başa baş noktası, Bölüm 6'daki gibi $y = 3n + 120$, $y = 8n$ denklem sisteminin çözümüdür. Bölüm 7'deki gibi yerine koyma yöntemi $8n = 3n + 120$ verir, buradan $5n = 120$ ve $n = 24$ bulunur. Başa baş noktası $(24, 192)$'dir. @fig:mdl-profit iki doğruyu gösteriyor.

::: figure fig:mdl-profit {fig=s14-mdl-profit width=0.65}
$n$ bileklik için $C = 3n + 120$ maliyeti ve $R = 8n$ geliri. Bunlar $(24, 192)$ başa baş noktasında kesişir. Solda maliyet doğrusu daha yüksektir ve doğrular arasındaki boşluk bir zarardır. Sağda gelir doğrusu daha yüksektir ve boşluk bir kârdır.
:::

## Kâr modeli

Kâr, gelirden maliyetin çıkarılmasıyla bulunur. Hoa için kâr $P = 8n - (3n + 120) = 5n - 120$'dir. Her bileklik maliyetinden $8 - 3 = 5$ lira fazla getirir ve önce 120 liralık sabit maliyet çıkarılmalıdır.

::: proposition prop:mdl-profit (Başa baş sayısı)
Bir satıcının sabit maliyeti $F$, her ürün için maliyeti $c$ ve her ürün için fiyatı $p$ olsun, $p > c$ olsun. O zaman $n$ ürün için kâr şudur:
$$P = (p - c)n - F.$$
Kâr, $n = \frac{F}{p - c}$ için 0'dır, daha az ürün için negatiftir, daha çok ürün için pozitiftir.
:::

::: proof
Gelir $pn$, maliyet $cn + F$'dir. @prop:mdl-sum gereğince kâr $pn - (cn + F) = (p - c)n - F$ olur. $p - c \neq 0$ olduğundan kâr, $(p - c)n = F$ iken, yani $n = \frac{F}{p - c}$ iken 0'dır. Gelir, değişim oranı büyük olan ($p$) modeldir. Bu yüzden @thm:mdl-cheaper gereğince gelir, daha az üründe maliyetten küçük, daha çok üründe maliyetten büyüktür.
:::

$p - c$ sayısı, her ürünün kâra kattığı tutardır. Demek ki başa baş sayısı, sabit maliyetin bu tutara bölümüdür.

::: example ex:mdl-bracelets (Hoa'nın bileklikleri)
Burada $F = 120$, $c = 3$ ve $p = 8$'dir. Başa baş sayısı $\frac{120}{8 - 3} = 24$'tür. Hoa 30 bileklik satarsa kârı $5 \times 30 - 120 = 30$ lira olur. 20 bileklik satarsa kârı $5 \times 20 - 120 = -20$ olur, yani Hoa 20 lira zarar eder.
:::

::: example ex:mdl-no-profit (Örnek olmayan bir durum: çok düşük bir fiyat)
Bao, Hoa ile aynı maliyetlerle bileklik yapıyor ama her birini 3 liraya satıyor. Her bileklik tam olarak maliyetini getirir, yani $p - c = 0$ olur ve önerme uygulanamaz. Kârı her $n$ için $3n - (3n + 120) = -120$ liradır. $y = 3n$ gelir doğrusu maliyet doğrusuna paraleldir ve doğrular hiç kesişmez. Fiyat 3 liranın altındaysa zarar her bileklikle daha da büyür. Başa baş noktası yoktur.
:::

## Ürün sayısı bir doğal sayıdır

Başa baş sayısı çoğu zaman bir doğal sayı olmaz. Bir satıcı bir ürünün bir parçasını satamaz, bu yüzden cevap ondan sonraki ilk doğal sayıdır.

::: example ex:mdl-juice (Şenlikte meyve suyu)
Bir sınıf bardak bardak meyve suyu satıyor. Masa ve sürahiler 100 lira, her bardak için meyve suyu 2 lira tutuyor ve bir bardak 5 liraya satılıyor. Sınıf kâr etmek için kaç bardak satmalı?

Adım 1. $n$ bardak için kâr $P = (5 - 2)n - 100 = 3n - 100$'dür.

Adım 2. Kâr, $n = \frac{100}{3} = 33\tfrac{1}{3}$ için 0'dır.

Adım 3. Bardak sayısı bir doğal sayıdır. $n = 33$ için kâr $99 - 100 = -1$ liradır, yani zarardır. $n = 34$ için kâr $102 - 100 = 2$ liradır.

Demek ki sınıf en az 34 bardak satmalıdır.
:::

::: pitfall pit:mdl-round (Aşağı yuvarlamak)
Minh başa baş sayısını $33\tfrac{1}{3}$ bulur ve cevap olarak 33 bardak der. Oysa 33 bardakla sınıf yine 1 lira zarar eder. Başa baş sayısı bir doğal sayı değilse yukarı yuvarlayın: kâr ancak başa baş sayısından sonra pozitiftir. Cevabı ve ondan önceki doğal sayıyı kontrol edin.
:::

::: check chk:mdl-profit
1. Bir dükkânın sabit maliyeti 200 lira. Her ürün dükkâna 6 lira tutuyor ve dükkân her ürünü 10 liraya satıyor. Başa baş noktasını bulun.
2. Soru 1'deki dükkânın kâr modelini yazın ve 80 ürün için kârı bulun.
3. Bir satıcının sabit maliyeti 50 lira, her ürün için maliyeti 4 lira ve fiyatı 7 lira. Satıcı kâr etmek için kaç ürün satmalı?
4. Bir konser salonunun kirası 3000 lira. Her bilet 15 liraya satılıyor ve başka maliyet yok. Salonda 150 koltuk var. Konser başa baş noktasına ulaşabilir mi? Açıklayın.
:::
