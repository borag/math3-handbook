---
title: Eğilim doğrusuyla tahminler
source: content/S14-linear-functions/09-trend-lines/04-trd-predict.md
source_hash: "a179209a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai fasulye bitkisinin boyunu iki günde bir ölçüyor. Tablo bitkinin boyunu santimetre cinsinden veriyor.

| gün | 2 | 4 | 6 | 8 | 10 | 12 |
|---|---|---|---|---|---|---|
| boy (cm) | 5 | 6 | 10 | 14 | 15 | 19 |

Mai 7. günde ölçüm yapmadı. Bitkinin boyu o gün yaklaşık kaç santimetreydi? 14. günde ne kadar uzun olacak? Bir eğilim doğrusu her iki soru için de tahmin verir. Bu kısımda eğilim doğrusunu kullanacak ve hangi tahminlere güvenebileceğimizi göreceğiz.

## Bitkinin eğilim doğrusu

Sol grup olan 2, 4 ve 6. günlerin ortalama noktası $(4, 7)$'dir, çünkü $5 + 6 + 10 = 21$. Sağ grup olan 8, 10 ve 12. günlerin ortalama noktası $(10, 16)$'dır, çünkü $14 + 15 + 19 = 48$. Eğim $\frac{16 - 7}{10 - 4} = \frac{9}{6} = \frac{3}{2}$ olur ve eğilim doğrusu $y = 7 + \frac{3}{2}(x - 4)$, yani $y = \frac{3}{2}x + 1$ olur. @fig:trd-plant verileri ve doğruyu gösteriyor.

::: figure fig:trd-plant {fig=s14-trd-plant width=0.65}
Fasulye bitkisinin boyları ve $y = \frac{3}{2}x + 1$ eğilim doğrusu. 7. gün için tahmin verilerin arasında, 14. gün için tahmin verilerin sağında yer alır.
:::

Bir eğilim doğrusunun eğimi, Bölüm 2'deki gibi bir [[rate|değişim oranıdır]]. Burada eğim, bitkinin günde yaklaşık $\frac{3}{2}$ cm uzadığını söyler.

::: proposition prop:trd-rate (Değişim oranı olarak eğim)
$y = mx + b$ doğrusunda $x$ değeri $h$ kadar artarsa $y$ değeri $mh$ kadar artar.
:::

::: proof
$x$ noktasında doğru $mx + b$ değerini, $x + h$ noktasında $m(x + h) + b = mx + b + mh$ değerini verir. Fark $mh$'dir.
:::

Demek ki eğilim doğrusuna göre bitki 4 günde yaklaşık $\frac{3}{2} \times 4 = 6$ cm uzar. Önerme doğru için geçerlidir, veriler için değil: 4. günden 8. güne bitki 8 cm uzadı.

## Verilerin içinde ve dışında

::: example ex:trd-day7 (Verilerin içinde bir tahmin)
Bitkinin 7. gündeki boyunu tahmin edin.

Adım 1. Eğilim doğrusu $y = \frac{3}{2}x + 1$'dir.

Adım 2. $x = 7$ için doğru $\frac{3}{2} \times 7 + 1 = \frac{21}{2} + 1 = 11.5$ verir.

Demek ki bitki 7. günde yaklaşık 11.5 cm boyundaydı. 7. gün, bitkinin 10 cm ve 14 cm boyunda olduğu, ölçülmüş 6. ve 8. günlerin arasındadır. Tahmin bu boyların arasında kalıyor, bu yüzden inandırıcıdır. Bu, eğilim doğrusu boyunca yapılan bir [[linear-interpolation]] işlemidir.
:::

::: example ex:trd-day14 (Verilerin biraz dışında bir tahmin)
$x = 14$ için eğilim doğrusu $\frac{3}{2} \times 14 + 1 = 22$ verir. Demek ki bitki 14. günde yaklaşık 22 cm boyunda olabilir. 14. gün ölçülen günlerin dışındadır, bu yüzden bu tahmin bir varsayıma dayanır: bitkinin iki gün daha aynı hızla büyüyeceğini varsayar. Verilerden kısa bir süre sonrası için bu varsayım çoğu zaman makuldür.
:::

::: example ex:trd-day365 (Örnek olmayan bir durum: verilerin çok dışı)
$x = 365$ için eğilim doğrusu $\frac{3}{2} \times 365 + 1 = 548.5$ verir. Bir yıl sonra 5 m'den uzun bir fasulye bitkisi inandırıcı değildir. Bitki büyümeyi bırakır ve doğru bunu bilmez. Bir eğilim doğrusu verileri anlatır ve verilerin çok dışında yanıltabilir.
:::

::: pitfall pit:trd-cause (Eğilim bir neden değildir)
Yazın bir kasabada daha çok dondurma satılır ve daha çok kişi yüzer. Günlük satılan dondurma ile yüzücü sayısının saçılım grafiği yükselir. Canan dondurmanın insanları yüzdürdüğünü söylüyor. Ama her iki nicelik de günün sıcaklığıyla birlikte artar. İki nicelik arasındaki bir eğilim, onların birlikte değiştiğini gösterir, birinin diğerine neden olduğunu göstermez.
:::

::: check chk:trd-predict
1. Bitkinin 9. gündeki boyunu tahmin etmek için $y = \frac{3}{2}x + 1$ eğilim doğrusunu kullanın.
2. Eğilim doğrusuna göre bitki 10 günde ne kadar uzar?
3. Bir yavru köpeğin kütlesi için eğilim doğrusu $w = 2t + 3$'tür. Burada $w$ kilogram, $t$ ay cinsindendir ve doğru 2. ile 8. aylar arasındaki verilerden elde edilmiştir. 5. aydaki kütleyi tahmin edin. 120. ay için yapılan tahmine güvenmeli misiniz? Açıklayın.
4. Daha çok dükkânı olan kasabalarda daha çok okul da var. Dükkânlar okulların nedeni midir? Açıklayın.
:::
