---
title: Bütün çarpanlar, çiftler hâlinde
source: content/S4-big-numbers/08-factors-and-multiples/03-fmul-pairs.md
source_hash: "9472b80a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayının bütün çarpanlarını bulduğunuzdan nasıl emin olursunuz? Onları çiftler hâlinde arayın ve doğru yerde durun.

## 18'in çarpanlarını bulun

1, 2, 3 ve devamındaki sayıları deneyin. Bir sayı 18'i bölüyorsa onu eşiyle birlikte yazın.

- $1 \times 18 = 18$, bu yüzden 1 ve 18 birer çarpandır.
- $2 \times 9 = 18$, bu yüzden 2 ve 9 birer çarpandır.
- $3 \times 6 = 18$, bu yüzden 3 ve 6 birer çarpandır.
- 4 ve 5, 18'i bölmez: $18 \div 4 = 4$ kalan 2 ve $18 \div 5 = 3$ kalan 3.
- Sıradaki sayı olan 6 zaten bir çiftin içinde. Durun.

18'in çarpanları 1, 2, 3, 6, 9 ve 18'dir. Onları en küçükten en büyüğe yazın. O zaman birinci ile sonuncu bir çift, ikinci ile sondan ikinci bir çift oluşturur ve böyle devam eder.

## 36'nın gökkuşağı

36'nın çarpan çiftleri $1 \times 36$, $2 \times 18$, $3 \times 12$, $4 \times 9$ ve $6 \times 6$'dır. 5, 36'yı bölmez. @fig:s4-fmul-rainbow içindeki resimde her çiftin iki çarpanını bir yay birleştirir. Yaylar bir gökkuşağına benzer.

::: figure fig:s4-fmul-rainbow {fig=s4-fmul-rainbow width=0.8}
36'nın çarpanları ve her çarpan çiftinin üzerinde bir yay. Ortadaki 6 kendisiyle çift olur, çünkü $6 \times 6 = 36$.
:::

36'nın çarpanları 1, 2, 3, 4, 6, 9, 12, 18 ve 36'dır. Ortadaki çarpan olan 6'nın yayı yoktur, çünkü eşi 6'nın kendisidir. Altışarlık 6 satırdan oluşan dikdörtgen bir karedir. Yani 36'nın 9 çarpanı vardır, çarpan sayısı tek sayıdır. Bir doğal sayının kendisiyle çarpımı olan bir sayının, örneğin $4 = 2 \times 2$, $9 = 3 \times 3$ ya da $36 = 6 \times 6$ sayısının, çarpan sayısı tek sayıdır.

::: proposition prop:fmul-pairs (Çarpanlar çiftler hâlinde gelir)
Bir sayı 36'yı kalansız bölüyorsa, bölmenin sonucu da 36'nın bir çarpanıdır. İki çarpan bir çarpan çifti oluşturur. Bu, her doğal sayı için de böyledir.
:::

::: proof (Neden işe yarar)
24 karolu @fig:s4-fmul-rectangles içindeki resme yeniden bakın. 3, 24'ün bir çarpanıysa karolar 3 eşit satır oluşturur ve her satırda $24 \div 3 = 8$ karo vardır. Dikdörtgeni çevirin. Şimdi üçerlik 8 satır vardır. Yani 8 de 24'ün bir çarpanıdır ve $3 \times 8 = 24$. Her dikdörtgenin iki kenarı vardır ve her kenar bir çarpan verir.
:::

Bu yüzden yalnızca küçük çarpanları denemeniz yeter. Denediğiniz sayı eşinden büyük olduğunda bütün çiftleri bulmuşsunuz demektir.

::: example ex:fmul-forty (40'ın çarpanları)
40'ın bütün çarpanlarını bulun.

*Cevap.* $1 \times 40$, $2 \times 20$, $4 \times 10$ ve $5 \times 8$. 3, 6 ve 7, 40'ı bölmez. Sıradaki sayı olan 8 zaten bir çiftin içinde, bu yüzden durun. 40'ın çarpanları 1, 2, 4, 5, 8, 10, 20 ve 40'tır.
:::

::: pitfall pit:fmul-stop-early (Çok erken durmayın)
Eren, 36'nın çarpanlarını buluyor: 1 ve 36, 2 ve 18, 3 ve 12, 4 ve 9. Sonra 5'i deniyor. 5, 36'yı bölmediği için duruyor. 6 ile 6 çiftini kaçırdı. Bir sayının bölmemesi durmak için bir neden değildir. Yalnızca sıradaki sayı zaten bir çiftin içindeyse durun.
:::

::: check chk:fmul-pairs
1. 16'nın bütün çarpanlarını bulun. Hangi çarpanın eşi yok?
2. 30'un bütün çarpanlarını bulun.
3. 20'den küçük hangi sayının en çok çarpanı var?
:::
