---
title: Saati yazın
source: content/S2-adding-and-subtracting/11-what-time/03-digital-time.md
source_hash: "2af3bdd9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı saatlerin akrebi ve yelkovanı yoktur. Dijital saat, zamanı 8:20 gibi rakamlarla gösterir. Telefonlar, fırınlar ve otobüs tarifeleri zamanı bu biçimde yazar, @fig:time-opening içindeki gibi. @fig:time-digital üç zamanı iki tür saatte de gösteriyor.

::: figure fig:time-digital {fig=s2-time-digital width=1}
Üç zaman, akrepli yelkovanlı bir saatte ve dijital bir saatte: (a) 9:05, (b) 4:40, (c) 11:55.
:::

İki noktadan önceki sayı saattir. İki noktadan sonraki sayı, o saatten sonra geçen dakikadır. Yani 8:20, 8'i 20 dakika geçiyor demektir. “Sekiz yirmi” deriz.

::: proposition prop:time-digital (Önce saat, sonra dakika)
4:40 gibi yazılan bir zamanda önce saat, sonra saatten sonra geçen dakika gelir. Dakika 00 ile 59 arasında değişir ve her zaman iki rakamla yazılır. 59 dakikadan sonra, 00 dakikayla bir sonraki saat gelir.
:::

::: proof (Neden işe yarar)
Bir saat 60 dakikadır ve tam saatten sonra dakikalar 0'dan 59'a kadar numaralanır. 60. dakikada yelkovan yine 12'dedir ve yeni bir saat başlar: 4:59'dan sonra 4:60 değil, 5:00 gelir. 0 ile 59 arasındaki bir sayı en çok iki rakam ister, bu yüzden dakika için iki basamak yeter. Küçük bir sayının önüne 9:05'teki gibi 0 konur, böylece dakika her zaman iki basamağı doldurur.
:::

::: example ex:time-two-ways (İki biçimde söyleyin)
4:40, “dört kırk”tır. Aynı zamanda 5'e 20 dakika var demektir, çünkü $40 + 20 = 60$. 3:15, “üç on beş”tir ya da 3'ü çeyrek geçiyor. 6:45, “altı kırk beş”tir ya da 7'ye çeyrek var.
:::

::: pitfall pit:time-zero-place (9:5 değil, 9:05 yazın)
Kim, “9'u beş geçiyor” saatini 9:5 diye yazıyor. Dijital saat 9:05 yazar. 0, dakikanın onlar basamağını korur, tıpkı 405 sayısındaki 0'ın onlar basamağını koruması gibi (@sec:zero-keeps-a-place). 9:50 yazarsanız bu başka bir zamandır: 9'u 50 dakika geçiyor.
:::

::: check chk:time-digital
1. Dijital saatteki gibi yazın: 11'i çeyrek geçiyor; 2 buçuk; 7'yi on geçiyor.
2. 6:45 ne demektir? İki biçimde söyleyin.
3. 3:59'dan bir dakika sonra saat kaç olur?
:::
