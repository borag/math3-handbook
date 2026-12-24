---
title: Yeni onlukları elde edin
source: content/S3-multiplying-and-dividing/08-big-times-small/04-carry-new-tens.md
source_hash: "fb0fe3c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Adımları alt alta da yazabilirsiniz. $4 \times 26$ işlemini bulmak için 26'yı yazın ve 4'ü birler basamağının altına yazın, @fig:bts-carry içindeki gibi. Birliklerle başlayın: $4 \times 6 = 24$, bu da 2 onluk ve 4 birliktir. 4'ü birler sütununa yazın ve 2 onluğu elde olarak onlar sütununun üstüne yazın. Sonra onluklara geçin: $4 \times 2$ onluk 8 onluktur ve eldeki 2 onluk ile birlikte 10 onluk eder. 10 yazın. Çarpım 104'tür.

::: figure fig:bts-carry {fig=s3-bts-carry width=0.45}
$4 \times 26$ işlemi alt alta, 2 onluk eldeyle: çarpım 104'tür.
:::

::: proposition prop:bts-carry (Önce birlikler, sonra onluklar)
Alt alta çarpmak için önce birlikleri çarpın. Bu çarpımın birler basamağındaki rakamı yazın ve onluklarını elde olarak taşıyın. Sonra onlukları çarpın ve eldeki onlukları ekleyin.
:::

::: proof (Neden işe yarar)
Alt alta çarpmanın adımları ızgaradaki adımlarla aynıdır. $4 \times 6 = 24$ dar parçadır, $4 \times 20 = 80$ ise geniş parçadır. Eldeki 2, 24'ün 2 onluğudur, bu yüzden 80'in 8 onluğuna eklenir: $80 + 24 = 104$.
:::

::: example ex:bts-three-times-45 (45'erli üç torba)
$3 \times 45$ işlemini bulun. Birlikler: $3 \times 5 = 15$. 5'i yazın, 1'i elde olarak taşıyın. Onluklar: $3 \times 4 = 12$ ve $12 + 1 = 13$. 13 yazın. Çarpım 135'tir.
:::

::: pitfall pit:bts-carry-last (Eldeyi çarptıktan sonra ekleyin)
Canan eldeki 2'yi önce onlar basamağına ekler: $2 + 2 = 4$, sonra $4 \times 4 = 16$. 164 bulur. Ama elde, zaten çarpılmış onluklardır. Önce çarpın, $4 \times 2 = 8$, sonra eldeyi ekleyin: $8 + 2 = 10$.
:::

## Oyun: 100'e en yakın

1'den 9'a kadar rakam kartlarıyla oynanan, iki ya da daha fazla oyunculu bir oyun. Her oyuncu 3 kart alır. İki karttan onluk ve birlik basamaklı bir sayı yapın ve onu üçüncü kartla çarpın. Çarpımı 100'e en yakın olan oyuncu turu kazanır. @fig:bts-game, 2, 3 ve 6 kartlarıyla iki denemeyi gösteriyor.

::: figure fig:bts-game {fig=s3-bts-game width=0.8}
2, 3 ve 6 kartlarıyla 100'e en yakın: (a) $3 \times 26 = 78$, 22 uzaktadır; (b) $2 \times 63 = 126$, 26 uzaktadır.
:::

::: check chk:bts-carry
1. $2 \times 37$ işlemini alt alta bulun.
2. $5 \times 24$ ve $6 \times 18$ işlemlerini alt alta bulun.
3. Oyunda Eren'in kartları 1, 4 ve 7. Çarpımlarını bulun: $7 \times 14$ ve $4 \times 17$. Hangisi 100'e daha yakın?
:::
