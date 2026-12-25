---
title: Günlük hayattaki kurallar
source: content/S8-patterns-rules-and-data/04-input-rule-output/05-iro-world.md
source_hash: "ce443437"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok fiyat iki adımlı bir kurala uyar. Canan'ın kasabasında taksinin açılış ücreti 3 lira, kilometre ücreti 2 lira. @fig:iro-taxi ücretleri gösteriyor.

::: figure fig:iro-taxi {fig=s8-iro-taxi width=1}
Taksinin ücretleri: açılışta 3 lira, her kilometre için 2 lira. Girdi kilometre sayısıdır, çıktı ise ücrettir.
:::

Kural “$\times 2$, sonra $+ 3$” biçimindedir. Kilometre sayısına $k$ dersek kural $2k + 3$ olur. 4 km'lik bir yolculuk $2 \times 4 + 3 = 11$ lira tutar. 10 km'lik bir yolculuk 23 lira tutar.

::: example ex:iro-taxi-back (Ne kadar yol gitti?)
Kim bir taksi yolculuğu için 19 ödedi. Kuralı tersten çalıştırın: $19 - 3 = 16$ ve $16 \div 2 = 8$. Kim 8 km yol gitti.
:::

::: example ex:iro-cook (Pişirme süresi)
Bir tarif “Tavuğu her kilogram için 40 dakika, sonra 20 dakika daha pişirin” diyor. Kural “$\times 40$, sonra $+ 20$” biçimindedir. 2 kg'lık bir tavuk $80 + 20 = 100$ dakikada pişer.
:::

::: pitfall pit:iro-start (Açılış ücretini unutmak)
Eren “1 km 2 lira, o hâlde 5 km 10 lira tutar” diyor. Açılıştaki 3 lirayı unuttu. 5 km'lik bir yolculuk $10 + 3 = 13$ lira tutar.
:::

## Oyun: Kuralı tahmin etme

Kâğıt, kalem ve iki oyuncu ya da iki takım gerekir.

1. Kuralı koyan oyuncu “$\times 3$, sonra $- 1$” gibi bir ya da iki adımlı gizli bir kural yazar ve onu saklar.
2. Tahminci bir girdi söyler. Kuralı koyan oyuncu girdiyi ve çıktısını @fig:iro-game içindeki gibi bir tabloya yazar.
3. Tahminci daha fazla girdi isteyebilir. Hazır olunca bir kural söyler.
4. Kuralı denemek için kuralı koyan oyuncu yeni bir girdi verir ve tahminci onun çıktısını söylemelidir. Doğru bilirse turu kazanır. Ne kadar az girdi istediyse o kadar iyidir.
5. Yer değiştirin ve yeniden oynayın.

::: figure fig:iro-game {fig=s8-iro-game width=1}
“Kuralı tahmin etme” oyununun bir turu. Kim 1, 2 ve 5 girdilerini istedi. Kural nedir? 10 için çıktı nedir?
:::

::: check chk:iro-world
1. @fig:iro-game içindeki oyunda kural nedir? 10 için çıktı nedir?
2. Bir spor salonunun üyelik ücreti 10 lira, her gidiş de 5 lira. Kuralı yazın ve 6 gidişin kaç lira tuttuğunu bulun.
3. Canan'ın taksisinde bir yolculuk 27 tuttu. Yolculuk kaç kilometreydi?
:::
