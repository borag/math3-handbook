---
title: Bine kadar sayı doğrusu
source: content/S2-adding-and-subtracting/02-count-to-1000/04-line-to-a-thousand.md
source_hash: "62d78f2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İlk kitabın sayı doğrusu 100'e kadar gidiyordu. Şimdi onu on kat uzun yapıyoruz. @fig:count-line-1000 içindeki üst doğruya bakın. Doğru 0'dan başlar ve 1000'de biter. Her yüzlük uzun bir çizgiyle gösterilir.

::: figure fig:count-line-1000 {fig=s2-count-line-1000 width=1}
Üstte: 0'dan 1000'e kadar giden, her yüzlükte bir çizgi olan bir sayı doğrusu. Altta: 400 ile 500 arasındaki bölüm, her onlukta bir çizgiyle. 430 sayısı 400 ile 500 arasındadır.
:::

430 nerede? Onun 4 yüzlüğü var, yani 400'ü geçmiştir. 500'den küçüktür. Demek ki 430, 400 ile 500 çizgilerinin arasındadır. Yerini daha iyi bulmak için @fig:count-line-1000 içindeki alt doğruya bakın. Alt doğru yalnızca 400 ile 500 arasındaki bölümü, her onlukta bir çizgiyle gösterir. 430, 400'ün üç çizgi ilerisindedir.

::: example ex:thou-between (İki yüzlük arasında)
735 hangi yüzlüklerin arasındadır? Onun 7 yüzlüğü var, yani 700'ü geçmiştir. 800'den küçüktür. Demek ki 735, 700 ile 800 arasındadır. 700'e biraz daha yakındır, çünkü 735, 700'ün 35 ilerisinde ve 800'ün 65 gerisindedir.
:::

700 ile 800 arasındaki orta nokta 750'dir. 400 ile 500 arasında orta nokta 450'dir. Orta noktadan küçük bir sayı, alttaki yüzlüğe daha yakındır.

::: pitfall pit:thou-equal-steps
Bir sayı doğrusunda adımlar eşit olmalıdır. 0 ile 100 arasındaki uzaklık, 900 ile 1000 arasındaki uzaklık kadar uzundur. Çizgileri bir uçta birbirine daha yakın çizerseniz doğru gerçeği göstermez.
:::

## Oyun: Tuttuğum sayıyı bulun

Bu oyun iki kişiyle oynanır. Kâğıt ve kalem gerekir.

1. Kim, 0 ile 1000 arasında bir sayı tutar. Sayıyı yazar ve saklar.
2. Eren bir sayı tahmin eder. Kim'in sayısı bu tahminden büyükse Kim “daha büyük”, küçükse “daha küçük” der.
3. Eren her tahmini 0'dan 1000'e kadar giden bir sayı doğrusunda işaretler. İşaretler ona sayının hâlâ nerede olabileceğini gösterir.
4. Eren, sayıyı bulana kadar yeniden tahmin eder. Sonra oyuncular rol değiştirir.

Sayıyı daha az tahminle bulan oyuncu kazanır. @fig:count-guess-game bir oyunu gösteriyor. Eren, orta nokta olan 500 ile başlar. Her cevaptan sonra, geriye kalan bölümün ortasına yakın bir sayı tahmin eder.

::: figure fig:count-guess-game {fig=s2-count-guess-game width=1}
Eren'in tahminleri: 500 (daha küçük), 250 (daha büyük), 380 (daha küçük), 320 (daha büyük), 350 (daha küçük), 335 (daha büyük), 340. Kim'in sayısı 340'tır. Her cevap, doğrunun geriye kalan bölümünü küçültür.
:::

::: check chk:thou-line
1. 285 hangi iki yüzlüğün arasındadır? Alttakine mi, üsttekine mi daha yakındır?
2. 600 ile 700 arasındaki orta nokta hangi sayıdır?
3. 0 ile 1000 arasındaki orta nokta hangi sayıdır?
:::
