---
title: Kalanla ne yapmalı
source: content/S3-multiplying-and-dividing/07-remainders/05-what-to-do-with-the-rest.md
source_hash: "2f0f44f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

14 çocuk hayvanat bahçesine gidiyor ve her araba 4 çocuk alıyor. $14 \div 4 = 3 \text{ kalan } 2$. Üç araba doludur ama 2 çocuk hâlâ bekliyor. Onların da bir arabaya ihtiyacı var. Yani sınıfın 4 arabaya ihtiyacı var, @fig:rem-cars ile gösterildiği gibi.

::: figure fig:rem-cars {fig=s3-rem-cars width=0.9}
4 kişilik arabalarda 14 çocuk: 3 dolu araba ve son 2 çocuk için bir araba daha.
:::

Şimdi 14 kek 4'lü kutulara konuyor ve dükkân yalnızca dolu kutu satıyor. Yine $14 \div 4 = 3 \text{ kalan } 2$. Bu kez cevap 3 kutudur ve 2 kek rafta kalır.

::: proposition prop:rem-story (Hikâye karar verir)
Kalanlı bir bölmeden sonra soruyu yeniden okuyun. Bazen cevap dolu grupların sayısıdır. Bazen kalan için bir grup daha gerekir. Bazen cevap kalanın kendisidir.
:::

::: proof (Neden işe yarar)
Bölme yalnızca kaç dolu grup olduğunu ve kaç tanenin arttığını söyler. Grupların ne için olduğunu hikâye söyler. Her çocuğun bir koltuğa ihtiyacı vardır, bu yüzden son çocuklar için de bir araba gerekir. Dolu kutu satan bir dükkân, artan kekleri satamaz.
:::

::: example ex:rem-pages (Kalan cevaptır)
Canan'ın 17 fotoğrafı var ve albümün her sayfasına 5 tane koyuyor. Dolu olmayan son sayfada kaç fotoğraf var? $17 \div 5 = 3 \text{ kalan } 2$, yani son sayfada 2 fotoğraf vardır.
:::

::: pitfall pit:rem-half-a-car (Yarım araba olmaz)
Eren şöyle diyor: “3 kalan 2 araba gerekiyor.” Ama bir araba “3 kalan 2” olamaz. Soru, araba sayısını soruyor ve artan 2 çocuğun bütün bir arabaya ihtiyacı var. Cevap 4 arabadır.
:::

::: check chk:rem-story
1. 22 çocuk beşer kişilik masalara oturuyor. Kaç masaya ihtiyaçları var?
2. Bir fırıncının 22 çöreği var ve her torbaya 5 tane koyuyor. Kaç dolu torba satabilir?
3. 22 kart 5 oyuncuya birer birer dağıtılıyor. Destede kaç kart kalır?
:::
