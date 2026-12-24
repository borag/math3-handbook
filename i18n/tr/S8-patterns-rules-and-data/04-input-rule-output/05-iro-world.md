---
title: Dünyadaki kurallar
source: content/S8-patterns-rules-and-data/04-input-rule-output/05-iro-world.md
source_hash: "ce443437"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok fiyat iki adımlı bir kurala uyar. Canan'ın kasabasında taksiye binmek 3 tutuyor ve her kilometre için 2 ekleniyor. @fig:iro-taxi ücretleri gösteriyor.

::: figure fig:iro-taxi {fig=s8-iro-taxi width=1}
Taksinin ücretleri: binişte 3, her kilometre için 2. Girdi kilometre sayısıdır, çıktı ise ücrettir.
:::

Kural “$\times 2$, sonra $+ 3$” biçimindedir. Kilometre sayısına $k$ dersek kural $2k + 3$ olur. 4 km'lik bir yolculuk $2 \times 4 + 3 = 11$ tutar. 10 km'lik bir yolculuk 23 tutar.

::: example ex:iro-taxi-back (Ne kadar yol gitti?)
Kim bir taksi yolculuğu için 19 ödedi. Kuralı tersten çalıştırın: $19 - 3 = 16$ ve $16 \div 2 = 8$. Kim 8 km yol gitti.
:::

::: example ex:iro-cook (Pişirme süresi)
Bir tarif “Tavuğu her kilogram için 40 dakika, sonra 20 dakika daha pişirin” diyor. Kural “$\times 40$, sonra $+ 20$” biçimindedir. 2 kg'lık bir tavuk $80 + 20 = 100$ dakikada pişer.
:::

::: pitfall pit:iro-start (Biniş ücretini unutmak)
Eren “1 km 2 tutuyor, o hâlde 5 km 10 tutar” diyor. Binişteki 3'ü unuttu. 5 km'lik bir yolculuk $10 + 3 = 13$ tutar.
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
2. Bir spor salonuna üye olmak 10 tutuyor, her gidiş de 5 tutuyor. Kuralı yazın ve 6 gidişin ne tuttuğunu bulun.
3. Canan'ın taksisinde bir yolculuk 27 tuttu. Yolculuk kaç kilometreydi?
:::
