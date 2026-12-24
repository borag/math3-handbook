---
title: Cevabı kontrol edin ve oynayın
source: content/S4-big-numbers/05-long-multiplication/05-lmul-check.md
source_hash: "cc883cf9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alt alta çarpmanın birçok adımı vardır ve tek bir yanlış adım yanlış bir cevap verir. Bu yüzden her çarpımı kontrol edin. İşte iki hızlı kontrol. Bölüm 11 ilki hakkında daha fazlasını anlatır.

## Cevap yaklaşık olarak doğru mu?

Canan, Eren'in bulduğu 322'nin çok küçük olduğunu hemen gördü. $46 \times 25$'i hesaplamadı. Her sayının altındaki ve üstündeki onluklara baktı. 46, 40 ile 50 arasındadır. 25 de 20 ile 30 arasındadır. Bu yüzden zemin, 40'a 20 karoluk bir zeminden büyük, 50'ye 30 karoluk bir zeminden küçüktür. @fig:s4-lmul-estimate bu iki çarpımı bir sayı doğrusu üzerinde gösteriyor.

::: figure fig:s4-lmul-estimate {fig=s4-lmul-estimate width=1}
$46 \times 25 = 1150$ çarpımı, $40 \times 20 = 800$ ile $50 \times 30 = 1500$ arasındadır. Eren'in cevabı, 322, bu aralığın çok dışındadır.
:::

::: example ex:lmul-band (Aralığı bulun)
Eren $38 \times 52 = 1976$ buluyor. Bu yaklaşık olarak doğru mu? 38, 30 ile 40 arasındadır. 52 de 50 ile 60 arasındadır. Bu yüzden çarpım $30 \times 50 = 1500$ ile $40 \times 60 = 2400$ arasındadır. 1976 cevabı aralığın içindedir, bu yüzden doğru olabilir. Kim bunu alt alta kontrol eder: $38 \times 2 = 76$, $38 \times 50 = 1900$ ve $76 + 1900 = 1976$.
:::

## Çarpanların yerini değiştirin

Bir çarpımın iki çarpanının yerini değiştirebilirsiniz (S3, Bölüm 4). Yani $25 \times 46$, $46 \times 25$ ile aynıdır. Ama $25 \times 46$'nın alt alta çarpmasında başka satırlar vardır: $25 \times 6 = 150$ ve $25 \times 40 = 1000$. @fig:s4-lmul-turn içindeki resme bakın. İki yol da aynı cevabı veriyorsa cevap büyük olasılıkla doğrudur.

::: figure fig:s4-lmul-turn {fig=s4-lmul-turn width=0.85}
Aynı çarpım iki yolla. (a) $46 \times 25$'in satırları 230 ve 920'dir. (b) $25 \times 46$'nın satırları 150 ve 1000'dir. İkisi de 1150 verir.
:::

::: pitfall pit:lmul-band-not-enough (Bir aralık her hatayı bulmaz)
Kim bir keresinde $46 \times 25 = 1140$ buldu. Bu cevap 800'den 1500'e kadar olan aralığın içindedir, ama yanlıştır. Aralık, eksik bir 0 gibi büyük hataları bulur. Tek bir rakamdaki küçük bir hatayı bulmaz. Küçük bir hata için çarpımı çarpanların yerini değiştirerek yeniden yapın.
:::

## Oyun: En büyük çarpım

İki oyuncu için bir oyun. Üzerinde 1'den 9'a kadar rakamlar yazılı kartlar gerekir.

1. Desteden 4 kart çekin. İki oyuncu da aynı 4 kartı kullanır.
2. Her oyuncu 4 kartla iki basamaklı iki sayı yapar ve bu sayıları alt alta çarpmayla çarpar.
3. Çarpımı daha büyük olan oyuncu 1 puan alır. Her oyuncu diğerinin işlemini kontrol eder.
4. Kartları geri koyun, karıştırın ve yeniden oynayın. 5 puana ilk ulaşan oyuncu kazanır.

@fig:s4-lmul-game, 7, 3, 5 ve 2 kartlarıyla iki denemeyi gösteriyor.

::: figure fig:s4-lmul-game {fig=s4-lmul-game width=1}
7, 3, 5 ve 2 kartlarıyla iki deneme. (a) $73 \times 52 = 3796$. (b) $72 \times 53 = 3816$. Bu, dört kartın yapabileceği en büyük çarpımdır.
:::

En büyük iki rakamı onlar basamaklarına koyun, çünkü onlukların değeri en büyüktür. Ama iki küçük rakamdan hangisi hangi büyük rakamla birlikte gider? İkisini de deneyin. Sonra yeniden oynayın ve bu kez en küçük çarpımı yapın.

::: check chk:lmul-check
1. $67 \times 34$, onlukların hangi iki çarpımı arasındadır? Eren $67 \times 34 = 469$ buluyor. Bu yaklaşık olarak doğru mu?
2. $27 \times 34$'ü bulun. Sonra $34 \times 27$ ile kontrol edin.
3. Oyunda kartlar 1, 4, 6 ve 8. En büyük çarpımı bulun.
:::
