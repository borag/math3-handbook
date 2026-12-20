---
title: "Oyun: Asal avı"
source: content/S4-big-numbers/09-prime-numbers/05-prime-game.md
source_hash: "30f01a08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Asal sayıları bir sayı listesinde fark etmek zordur. Bu oyun gözlerinizi eğitir. İki zar, @fig:prime-game içindeki resimdeki gibi bir tahta ve iki renk pul gerekir.

::: figure fig:prime-game {fig=s4-prime-game width=0.8}
“Asal avı” tahtası: iki zarla yapılabilen 11 ile 66 arasındaki sayılar. Zarlar 3 ve 1 gösteriyor, bu yüzden oyuncu 13 ya da 31 yapabilir.
:::

## Nasıl oynanır

Oyuncu sayısı: 2. Her oyuncunun pulları tek renktir.

1. Sıra size gelince iki zarı atın. Zarlarla iki basamaklı bir sayı yapın: bir zar onlar basamağını, öbür zar birler basamağını verir. 3 ve 1 ile 13 ya da 31 yapabilirsiniz.
2. Henüz kapatılmamış bir asal sayı yapabiliyorsanız neden asal olduğunu söyleyin. Sonra üzerine bir pul koyun.
3. İki sayı da asal değilse ya da iki asal sayı da kapalıysa pas geçersiniz.
4. Öbür oyuncu gerekçenizi kontrol eder. Yanlış asal sayıdaki pul geri alınır.
5. Tahtadaki bütün asal sayılar kapanınca en çok pulu olan oyuncu kazanır.

## Oyun üzerine konuşalım

@fig:prime-game içindeki resimde zarlar 3 ve 1 gösteriyor. 13 de 31 de asaldır, bu yüzden oyuncu seçebilir. Ne atarsanız atın tahtadaki hangi sayılar asal olamaz? Birler basamağı 2, 4 ve 6 olan sütunlara bakın: bu sayılar çifttir. Birler basamağı 5 olan sütundaki sayılar 5'in katlarıdır. Bu yüzden asal sayılar yalnızca 1 ve 3 sütunlarında olabilir. Tahtada sekiz asal sayı var: 11, 13, 23, 31, 41, 43, 53 ve 61.

::: example ex:prime-game-roll (2 ve 5 atışı)
Bir oyuncu 2 ve 5 atıyor. Tahtaya pul koyabilir mi?

*Cevap.* 25 ya da 52 yapabilir. 25 sayısı 5 ile biter ve $25 = 5 \times 5$. 52 çifttir, yani $52 = 2 \times 26$. İkisi de asal değildir, bu yüzden pas geçer.
:::

::: pitfall pit:prime-game-33 (İki eşit rakam)
Kim 3 ve 3 atıyor ve 33'ün üzerine pul koyuyor. Ama $33 = 3 \times 11$. 22, 33 ya da 55 gibi iki rakamı eşit olan bir sayı 11'in katıdır, bu yüzden bu tahtada asal olamaz. Yalnızca 11 asaldır.
:::

::: check chk:prime-game
1. Bir oyuncu 1 ve 4 atıyor. Hangi sayıları yapabilir? Bunlardan hangisi asaldır?
2. Hangi atışlar hiç asal sayı vermez? İki örnek verin.
:::
