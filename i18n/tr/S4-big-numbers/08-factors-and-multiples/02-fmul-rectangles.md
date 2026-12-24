---
title: Çarpanlar ve dikdörtgenler
source: content/S4-big-numbers/08-factors-and-multiples/02-fmul-rectangles.md
source_hash: "0cfc894a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S3, Bölüm 4'te bir sayının [[factor]]larıyla tanışmıştınız: $3 \times 4 = 12$ işleminde 3 ve 4 sayıları 12'nin çarpanlarıdır. Şimdi bir sayının bütün çarpanlarını dikdörtgenlerle bulacaksınız.

## 24'ün dikdörtgenleri

Kim'in 24 sandalyesi birden fazla biçimde eşit sıralara dizilebilir. Her sandalyeyi bir kare karo gibi düşünün. O zaman sandalyeleri eşit sıralara dizmenin her yolu, 24 karodan oluşan bir dikdörtgendir. Hepsi @fig:s4-fmul-rectangles içindeki resimde.

::: figure fig:s4-fmul-rectangles {fig=s4-fmul-rectangles width=0.95}
24 karodan oluşan bütün dikdörtgenler: 24'lük 1 satır, on ikişerlik 2 satır, sekizerlik 3 satır ve altışarlık 4 satır.
:::

Her dikdörtgen bir çarpma işlemi verir: $1 \times 24$, $2 \times 12$, $3 \times 8$ ve $4 \times 6$. Satır sayıları ve bir satırdaki karo sayıları 24'ün çarpanlarıdır. Demek ki 24'ün çarpanları 1, 2, 3, 4, 6, 8, 12 ve 24'tür.

24'ün bir çarpanı, 24'ü kalansız böler. Çarpanın bir başka adı bölendir. Eren'in 5 sırası olmamıştı, çünkü $24 \div 5 = 4$ kalan 4. Yani 5, 24'ün çarpanı değildir.

## Çarpan çiftleri

Çarpımı 24 olan iki sayı, 24'ün bir **çarpan çifti**dir. 24'ün çarpan çiftleri 1 ile 24, 2 ile 12, 3 ile 8 ve 4 ile 6'dır. Her çarpan çifti bir dikdörtgendir. Altışarlık 4 satırdan oluşan dikdörtgeni çevirirseniz dörderlik 6 satır elde edersiniz. Bu aynı dikdörtgendir, bu yüzden 6 ile 4, 4 ile 6'yla aynı çarpan çiftidir.

## Bir bilgi, iki sözcük

$4 \times 6 = 24$ bilgisi iki şey söyler:

- 4 ve 6, 24'ün çarpanlarıdır;
- 24, 4'ün de katıdır, 6'nın da.

Yani 6, 24'ün çarpanıysa 24, 6'nın katıdır. Çarpan küçük olan sayıdır, kat ise büyük olan sayı ya da aynı sayı.

::: example ex:fmul-twenty (20'nin dikdörtgenleri)
20 karodan oluşan bütün dikdörtgenleri ve 20'nin bütün çarpanlarını bulun.

*Cevap.* 1 satır, 2 satır, 3 satır diye deneyin. 20'lik 1 satır olur. Onarlık 2 satır olur. 3 satır olmaz, çünkü $20 \div 3 = 6$ kalan 2. Beşerlik 4 satır olur. Sonraki sayı olan 5, 4 ile 5 çiftinde zaten var. Demek ki dikdörtgenler $1 \times 20$, $2 \times 10$ ve $4 \times 5$'tir. 20'nin çarpanları 1, 2, 4, 5, 10 ve 20'dir.
:::

::: pitfall pit:fmul-long-row (Uzun satırı unutmayın)
Canan, 24'ün çarpanlarını 2, 3, 4, 6, 8 ve 12 diye yazıyor. Uzun satırı, yani $1 \times 24$'ü unuttu. 1 ve 24 sayıları her zaman 24'ün çarpanlarıdır. 1'den büyük her doğal sayının en az iki çarpanı vardır: 1 ve sayının kendisi.
:::

::: check chk:fmul-rectangles
1. 15'in bütün çarpan çiftlerini yazın.
2. 7, 24'ün çarpanı mıdır? Nedenini söyleyin.
3. 30 karodan oluşan bir dikdörtgenin 5 satırı var. Her satırda kaç karo vardır? 30'un bir çarpan çiftini yazın.
:::
