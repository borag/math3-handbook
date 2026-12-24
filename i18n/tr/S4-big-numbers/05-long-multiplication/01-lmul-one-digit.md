---
title: Çok basamaklı bir sayıyı tek basamaklı bir sayıyla çarpmak
source: content/S4-big-numbers/05-long-multiplication/01-lmul-one-digit.md
source_hash: "dd4f5ebd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S3'te $4 \times 23$'ü bir ızgarayla buldunuz. 23'ü 20 ve 3 diye ayırdınız, her parçayı 4 ile çarptınız ve parçaları topladınız: $80 + 12 = 92$. Aynı fikir üç ve dört basamaklı sayılarda da işe yarar. Parça sayısı artar ama her parça kolaydır.

## Sayıyı basamaklarına ayırma

Bir dükkân bir kutuya 246 kurşun kalem koyuyor. 3 kutuda kaç kurşun kalem vardır? $3 \times 246$'yı bulmamız gerekir.

246, 2 yüzlük, 4 onluk ve 6 birliktir, yani $246 = 200 + 40 + 6$. @fig:s4-lmul-grid-three içindeki (a) resminde olduğu gibi her basamak için bir parçası olan bir ızgara çizin. Sonra her parçayı 3 ile çarpın.

- 3 çarpı 2 yüzlük 6 yüzlüktür: $3 \times 200 = 600$.
- 3 çarpı 4 onluk 12 onluktur: $3 \times 40 = 120$.
- 3 çarpı 6 birlik 18 birliktir: $3 \times 6 = 18$.

Parçaları toplayın: $600 + 120 + 18 = 738$. Yani 3 kutuda 738 kurşun kalem vardır.

::: figure fig:s4-lmul-grid-three {fig=s4-lmul-grid-three width=1}
İki yolla $3 \times 246$. (a) Izgarada 246'nın her basamağı için bir parça var. Parçalarda 600, 120 ve 18 var. (b) Aynı çarpım alt alta. Küçük rakamlar, elde olarak aktardığımız onluklar ve yüzlüklerdir.
:::

## Aynı adımlar alt alta

Alt alta çarparken aynı adımları kısa bir biçimde yaparız ve birlerden başlarız. @fig:s4-lmul-grid-three içindeki (b) resmine bakın.

1. *Birler.* $3 \times 6 = 18$. Bu, 1 onluk ve 8 birliktir. Birler sütununa 8 yazın, 1 onluk elde var: onlar sütununun üstüne küçük bir 1 yazın.
2. *Onlar.* $3 \times 4 = 12$ onluk. Eldeki 1 onlukla 13 onluk olur. Bu, 1 yüzlük ve 3 onluktur. Onlar sütununa 3 yazın, 1 yüzlük elde var.
3. *Yüzler.* $3 \times 2 = 6$ yüzlük. Eldeki 1 yüzlükle 7 yüzlük olur. 7 yazın.

Cevap 738'dir, ızgarayla bulduğumuzun aynısı. Eldeler ızgaradaki sayıları taşır: ızgaradaki 18, 8 birlik ve 1 onluk verir. 120 de 2 onluk ve 1 yüzlük verir.

::: proposition prop:lmul-one-digit (Her basamağı çarpma)
Bir sayıyı bir basamaklı bir sayıyla çarpmak için sayının her basamağını çarpın ve parçaları toplayın. Alt alta çarparken birlerden başlayın. Her sütunda önce çarpın, sonra eldeyi ekleyin. Sonucun birler basamağındaki rakamı sütuna yazın, gerisini soldaki sonraki sütuna elde olarak aktarın.
:::

::: proof (Neden işe yarar)
Bir sayı, basamaklarının toplamıdır: $246 = 200 + 40 + 6$. @fig:s4-lmul-grid-three içindeki ızgarada 246'nın 3 satırı, 200'ün 3 satırı, 40'ın 3 satırı ve 6'nın 3 satırıdır. Bu yüzden çarpım, üç parçanın toplamıdır. Alt alta çarparken, kendi basamağında 10 ya da daha büyük olan bir parça tek bir rakama sığmaz. Bir basamaktan on tane, sonraki basamaktan 1 tane eder, bu yüzden onları sola aktarırız. Hiçbir parça kaybolmaz, hiçbir parça iki kez sayılmaz.
:::

## Dört basamak

Sayının dört basamağı olunca da adımlar değişmez. Bir basamak daha vardır: binler.

::: example ex:lmul-1475 (Üç basamakta elde)
$6 \times 1475$'i bulun. @fig:s4-lmul-col-four içindeki (a) resmine bakın.

- Birler: $6 \times 5 = 30$. 0 yazın, 3 onluk elde var.
- Onlar: $6 \times 7 = 42$ ve $42 + 3 = 45$. 5 yazın, 4 yüzlük elde var.
- Yüzler: $6 \times 4 = 24$ ve $24 + 4 = 28$. 8 yazın, 2 binlik elde var.
- Binler: $6 \times 1 = 6$ ve $6 + 2 = 8$. 8 yazın.

Yani $6 \times 1475 = 8850$.
:::

::: figure fig:s4-lmul-col-four {fig=s4-lmul-col-four width=0.85}
Alt alta iki çarpım. (a) $6 \times 1475 = 8850$, üç basamakta elde var. (b) $4 \times 307 = 1228$. 307'nin 0 onluğu 0 onluk verir ve elde aktardığımız 2 onluk, onlukların hepsidir.
:::

::: example ex:lmul-307 (Üstteki sayıda bir 0)
$4 \times 307$'yi bulun. @fig:s4-lmul-col-four içindeki (b) resmine bakın.

- Birler: $4 \times 7 = 28$. 8 yazın, 2 onluk elde var.
- Onlar: $4 \times 0 = 0$ ve $0 + 2 = 2$. 2 yazın. Elde yok.
- Yüzler: $4 \times 3 = 12$. 12 yazın.

Yani $4 \times 307 = 1228$. Basamaklarla kontrol edin: $4 \times 300 = 1200$ ve $4 \times 7 = 28$, $1200 + 28 = 1228$.
:::

::: pitfall pit:lmul-lost-carry (Bir 0 eldeyi yok etmez)
Eren $4 \times 307 = 1208$ buluyor. Onlar basamağında “4 çarpı 0, 0 eder” diyor ve 0 yazıyor. Ama $4 \times 7 = 28$'den elde kalan 2 onluğu unuttu. Önce çarpın, sonra eldeyi her zaman ekleyin: $0 + 2 = 2$. Başka bir hata, eldeyi önce eklemektir: $0 + 2 = 2$, sonra $4 \times 2 = 8$. Elde zaten bir çarpımdan gelir, bu yüzden onu çarptıktan sonra ekleyin.
:::

::: check chk:lmul-one-digit
1. $5 \times 342$'yi bir ızgarayla ve alt alta bulun.
2. $7 \times 1268$'i alt alta bulun. Eldeleri yazın.
3. Eren $4 \times 509 = 2006$ buluyor. Hatasını ve doğru cevabı bulun.
:::
