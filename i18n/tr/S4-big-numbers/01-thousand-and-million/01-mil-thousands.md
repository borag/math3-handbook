---
title: Binlikler
source: content/S4-big-numbers/01-thousand-and-million/01-mil-thousands.md
source_hash: "d7f547e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S2'de yüzlüklerden bir bin oluşturdunuz. Bu kısımda biner biner sayacaksınız. Binlikler, yüzlükler, onluklar ve birliklerle sayılar da oluşturacaksınız.

## On yüzlük bir binlik eder

@fig:mil-thousand içindeki resme bakın. Solda 10 plaka var. Her plaka 100 küçük küptür, yani 10 plaka 10 yüzlüktür. Plakaları arka arkaya koyun. Bir büyük küp oluştururlar.

::: figure fig:mil-thousand {fig=s4-mil-thousand width=0.95}
(a) 100'er küçük küpten oluşan on plaka, yan yana: 10 yüzlük. (b) Aynı 10 plaka arka arkaya konunca bir büyük küp olur: 1000 küçük küp.
:::

Büyük küpün ön yüzünde 10 küçük küpten oluşan 10 sıra var. Önden arkaya da bunun gibi 10 katman var. Yani büyük küpte 10 yüzlük, yani 1000 küçük küp vardır. Buna “bin” deriz. Büyük küpün her kenarı 10 küçük küp uzunluğundadır. Küçük küpün her kenarı 1 cm olduğu için büyük küpün her kenarı 10 cm'dir. Eren'in elindeki küp budur.

Şimdi büyük küpleri sayın. Bir büyük küp 1000'dir. İki büyük küp 2000'dir ve “iki bin” deriz. İleriye doğru sayın: 3000, 4000, 5000, 6000, 7000, 8000, 9000. Her adım bir büyük küp ekler, yani her adım 1000 ekler.

::: example ex:mil-count-thousands (Büyük küpleri sayma)
(a) 6 büyük küpte kaç küçük küp vardır? (b) 4000 küçük küpten kaç büyük küp yapabilirsiniz?

*Cevap.* (a) Her büyük küp 1000 küçük küptür, bu yüzden 6 büyük küp 6000 küçük küptür. (b) Her büyük küp için 1000 küçük küp gerekir. 4000, 4 binliktir, bu yüzden 4 büyük küp yapabilirsiniz.
:::

## Dört basamaklı sayılar

Şimdi blokları karıştırın. @fig:mil-four-digit içindeki (a) resminde 2 büyük küp, 3 plaka, 5 çubuk ve 4 küçük küp var. Bu, 2 binlik, 3 yüzlük, 5 onluk ve 4 birliktir. Sayıyı 2354 diye yazar ve “iki bin üç yüz elli dört” diye okuruz.

::: figure fig:mil-four-digit {fig=s4-mil-four-digit width=0.95}
(a) 2 büyük küp, 3 plaka, 5 çubuk ve 4 küçük küp: 2354 sayısı. (b) 3 büyük küp, hiç plaka yok, 4 çubuk ve 6 küçük küp: 3046 sayısı.
:::

**Dört basamaklı sayı**, dört rakamlı bir doğal sayıdır, 1000'den 9999'a kadar. İlk rakam binlikleri gösterir, sonra yüzlükler, onluklar ve birlikler gelir. 2354'te 2 rakamı 2 binliği, yani 2000'i gösterir:
$$2354 = 2000 + 300 + 50 + 4.$$
S2'de 358'i $300 + 50 + 8$ diye yazdınız. Bu, bir basamak daha eklenmiş aynı fikirdir.

@fig:mil-four-digit içindeki (b) resminde 3 büyük küp, 4 çubuk ve 6 küçük küp var, hiç plaka yok. Sayı 3046'dır. 0, hiç yüzlük olmadığını söyler. “Üç bin kırk altı” deriz.

::: example ex:mil-build (Bloklardan rakamlara)
Her blok grubunun gösterdiği sayıyı yazın. (a) 5 büyük küp, 1 plaka, 7 çubuk ve 2 küçük küp. (b) 4 büyük küp, 6 plaka ve 9 küçük küp. (c) 8 büyük küp ve 3 çubuk.

*Cevap.* (a) 5172. (b) Hiç çubuk yok, bu yüzden onlar basamağındaki rakam 0'dır: 4609. (c) Hiç plaka ve hiç küçük küp yok: 8030.
:::

::: pitfall pit:mil-zero-place (Sıfır basamağın yerini tutar)
Eren “dört bin yedi” sözünü duyuyor ve 47 yazıyor. Canan 40007 yazıyor. İkisi de yanlış. 4 binlik, hiç yüzlük, hiç onluk ve 7 birlik var. Dört basamaklı bir sayının her basamağında bir rakam olmalıdır. Bu yüzden yüzlükler için bir 0, onluklar için bir 0 yazarız: 4007. Kontrol etmek için rakamlardan sayıyı geri okuyun: 4 binlik ve 7 birlik.
:::

::: check chk:mil-thousands
1. 9 büyük küpte kaç küçük küp vardır?
2. Sayıyı yazın: 7 binlik, 2 yüzlük, 0 onluk ve 5 birlik.
3. 6080'i binlikler, yüzlükler, onluklar ve birlikler olarak yazın ve sözcüklerle söyleyin.
:::
