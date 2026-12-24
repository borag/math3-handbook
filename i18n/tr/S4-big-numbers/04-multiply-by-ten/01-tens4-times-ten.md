---
title: 10 ile çarpma
source: content/S4-big-numbers/04-multiply-by-ten/01-tens4-times-ten.md
source_hash: "b9852d76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S3'te 10'un çarpım tablosunu öğrendiniz: bir sayıyı 10 ile çarpmak için sayının sonuna bir 0 yazın. Bu kısımda bunun neden işe yaradığını, her büyüklükteki sayı için öğreneceksiniz.

## Her bloktan on tane

@fig:tens4-blocks içindeki (a) resmine bakın. Resim 36'yı bloklarla gösteriyor: 3 çubuk ve 6 küçük küp. On katını yapmak için her bloktan 10 tane alın.

::: figure fig:tens4-blocks {fig=s4-tens4-blocks width=0.95}
(a) 36: 3 çubuk ve 6 küçük küp. (b) On katı: 10 küçük küp bir çubuk eder, bu yüzden 6 küçük küp 6 çubuğa dönüşür. 10 çubuk bir plaka eder, bu yüzden 3 çubuk 3 plakaya dönüşür. Bu, 360'tır.
:::

On küçük küp bir çubuk eder. Bu yüzden 6 küçük küpün 10 katı 6 çubuktur. On çubuk bir plaka eder. Bu yüzden 3 çubuğun 10 katı 3 plakadır. @fig:tens4-blocks içindeki (b) resminde 3 plaka ve 6 çubuk görürsünüz, hiç küçük küp yoktur. Bu, 360'tır. Yani $36 \times 10 = 360$.

Her blok bir büyük bloğa dönüştü. 3, 3 onluktu, şimdi 3 yüzlük. 6, 6 birlikti, şimdi 6 onluk.

## Basamak tablosunda oklar

Basamak tablosu aynı şeyi bloksuz gösterir. @fig:tens4-chart-ten içindeki resme bakın. Her rakam bir basamak sola kayar. Birler basamağı artık boştur, bu yüzden oraya bir 0 gelir.

::: figure fig:tens4-chart-ten {fig=s4-tens4-chart-ten width=0.95}
Basamak tabloları. (a) 36'nın rakamları bir basamak sola kayar: 360. (b) 245'in rakamları bir basamak sola kayar: 2450. Birler basamağını dolduran 0 renklidir.
:::

::: proposition prop:tens4-times-ten (10 ile çarpmak her rakamı bir basamak kaydırır)
Bir doğal sayıyı 10 ile çarptığınızda her rakam bir basamak sola kayar. Birler basamağı boş kalır, bu yüzden oraya bir 0 yazılır. Örneğin $245 \times 10 = 2450$.
:::

::: proof (Neden işe yarar)
Her basamak, sağındaki basamağın 10 katı değerindedir. Bu yüzden bir basamaktaki bir rakamın 10 katı, aynı rakamın soldaki sonraki basamakta durmasıdır. 245'te 5 birliğin 10 katı 5 onluktur, 4 onluğun 10 katı 4 yüzlüktür, 2 yüzlüğün 10 katı 2 binliktir. Birler basamağında bir şey kalmaz, bu yüzden orada 0 vardır: $2450$.
:::

“Sayının sonuna bir 0 yazın” kuralı bu yüzden doğru cevabı verir. 0 kendi başına sayıyı büyütmez. Sayı, her rakam daha büyük bir basamağa kaydığı için büyür.

::: example ex:tens4-ten-times (10 ile çarpma)
\(a) $72 \times 10$'u, (b) $407 \times 10$'u ve (c) $1250 \times 10$'u bulun.

*Cevap.* (a) 7 onluk 7 yüzlüğe, 2 birlik 2 onluğa dönüşür: 720. (b) Her rakam bir basamak sola kayar, 0 da: 4 binlik, 0 yüzlük, 7 onluk ve 0 birlik, yani 4070. (c) 1, 2, 5 ve 0 rakamları bir basamak sola kayar ve birler basamağını yeni bir 0 doldurur: $12\,500$.
:::

::: pitfall pit:tens4-zero-inside (Yeni 0 sona yazılır)
Eren $407 \times 10 = 4700$ yazıyor. Yeni 0'ı yanlış yere koydu ve 407'nin 0'ının yeri değişti. Her rakam bir basamak kayar, bu yüzden rakamların sırası aynı kalır: 4, 0, 7. Yeni 0 birler basamağına yazılır: 4070.
:::

Baştaki soru artık kolay. 10'ar kalemlik 36 kutuda $36 \times 10 = 360$ kalem vardır.

::: check chk:tens4-times-ten
1. $58 \times 10$'u ve $10 \times 703$'ü bulun.
2. $64 \times 10$'da 6'nın değeri ne olur?
3. Bir torbada 10 bilye var. 125 torbada kaç bilye vardır?
:::
