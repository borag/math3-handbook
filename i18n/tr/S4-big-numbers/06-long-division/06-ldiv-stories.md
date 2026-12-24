---
title: Hikâyelerde kalan
source: content/S4-big-numbers/06-long-division/06-ldiv-stories.md
source_hash: "3d88c180"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S3, Bölüm 7'de kalanla ne yapılacağına hikâyenin karar verdiğini öğrendiniz. Büyük sayılarda da durum aynıdır. Bir yazılı bölme bölümü ve kalanı verir. Sonra soruyu yeniden okuyun.

## Bir grup daha ya da yalnızca dolu gruplar

150 çocuk geziye gidiyor ve her otobüste 32 koltuk var. Kaç otobüs gerekir? $150 \div 32 = 4 \text{ kalan } 22$. @fig:s4-ldiv-buses içindeki gibi dört otobüs dolar ve 22 çocuk hâlâ bekler. Onlara da bir otobüs gerekir, bu yüzden okula 5 otobüs gerekir.

::: figure fig:s4-ldiv-buses {fig=s4-ldiv-buses width=1}
32 koltuklu otobüslerde 150 çocuk. Dört otobüs doludur. Beşinci otobüs son 22 çocuğu alır ve 10 koltuğu boş kalır.
:::

::: example ex:ldiv-pencils (Yalnızca dolu paketler)
Bir dükkânda 500 kurşun kalem var. Dükkân her pakete 12 kalem koyuyor. Kaç dolu paket satabilir? $500 \div 12$: 5 yüzlük 12 için az olduğundan 50 onlukla başlayın. $4 \times 12 = 48$, bu yüzden 4 yazın ve 2 onluk artar. 0'ı indirin: 20 birlik. $1 \times 12 = 12$, bu yüzden 1 yazın ve 8 artar. Demek ki $500 \div 12 = 41 \text{ kalan } 8$. Dükkân 41 dolu paket satar ve 8 kalem artar.
:::

::: example ex:ldiv-coins (Kalan cevaptır)
Kim'in 100 tane 1'lik madenî parası var. Bunları 8 arkadaşına, her birine aynı sayıda olacak şekilde paylaştırıyor. Kendisine kaç madenî para kalır? $100 \div 8 = 12 \text{ kalan } 4$. Her arkadaş 12 madenî para alır ve Kim artan 4 madenî parayı kendisi tutar.
:::

::: pitfall pit:ldiv-half-bus (Otobüsün bir parçası olmaz)
Eren şöyle yazıyor: “Bize 4 kalan 22 otobüs gerekir.” Ama kimse “4 kalan 22” otobüs kiralayamaz. Soru otobüs sayısını soruyor ve artan 22 çocuğa koca bir otobüs gerekir. Cevabı hikâyenin sözcükleriyle yazın: 5 otobüs.
:::

## Oyun: Büyük kalan

1'den 9'a kadar rakam kartlarıyla iki kişilik bir oyun.

1. Her oyuncu 4 kart alır. Bir kart bölen olur, öbür üç kart bölüneni oluşturur.
2. Her oyuncu yazılı bölmeyi yapar ve kalan kadar puan alır.
3. Öbür oyuncu bölmeyi çarparak kontrol eder. Yanlış bir bölme 0 puan getirir.
4. 20 puana ilk ulaşan oyuncu kazanır.

@fig:s4-ldiv-game içinde 3, 5, 9 ve 8 kartlarıyla, bölen 8 iken iki deneme var.

::: figure fig:s4-ldiv-game {fig=s4-ldiv-game width=1}
3, 5, 9 ve 8 kartları, bölen 8. $593 \div 8 = 74 \text{ kalan } 1$ işlemi 1 puan getirir. $935 \div 8 = 116 \text{ kalan } 7$ işlemi 7 puan getirir.
:::

Kalan her zaman bölenden küçüktür. Bu yüzden bölen 8 iken en iyi puan 7'dir. Hangi kart iyi bir bölen olur? Küçük bir bölen hiç büyük bir puan getirebilir mi?

::: check chk:ldiv-stories
1. Bir çiftlik 200 yumurtayı 12'lik kutulara koyuyor. Kaç kutuyu tam doldurur?
2. Bir yılda 365 gün var. Bir yılda kaç tam hafta vardır ve kaç gün artar?
3. 130 çocuk 15 sandalyelik sıralara oturuyor. Kaç sıra gerekir?
:::
