---
title: Daha büyük mü, daha küçük mü?
source: content/S5-fractions/09-multiplying/05-bigger-or-smaller.md
source_hash: "5e983b20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayılarda, 0 olmayan sayıları çarptığımızda çarpım, çarptığımız sayılardan hiçbirinden küçük olmaz. Örneğin $3 \times 6 = 18$ ve 18, 6'dan büyüktür. Kesirlerde bu her zaman doğru değildir.

## Üç şerit

@fig:mul-scaling içindeki resme bakın. Üstteki şerit 6'dır. İkinci şerit $\frac{1}{2} \times 6 = 3$'tür. 6'dan daha kısadır. Üçüncü şerit $\frac{3}{2} \times 6 = 9$'dur. 6'dan daha uzundur.

::: figure fig:mul-scaling {fig=s5-mul-scaling width=0.85}
Aynı ölçekte üç şerit: $1 \times 6 = 6$, $\frac{1}{2} \times 6 = 3$ ve $\frac{3}{2} \times 6 = 9$. Kesikli çizgi 6 uzunluğunu gösterir.
:::

6'yı bir kesirle çarptığımızda kesir, 6'nın ne kadarını aldığımızı söyler. 6'nın bir bütününden az almak, 6'dan küçük bir sayı verir. 6'nın bir bütününden fazla almak, 6'dan büyük bir sayı verir.

::: proposition prop:mul-scaling (Daha büyük mü, daha küçük mü)
$n$, 0'dan büyük bir sayı olsun ve $f$ bir kesir olsun.

- $f$, 1'den küçükse $f \times n$, $n$'den küçüktür.
- $f$, 1'e eşitse $f \times n$, $n$'ye eşittir.
- $f$, 1'den büyükse $f \times n$, $n$'den büyüktür.
:::

::: proof (Neden işe yarar)
@fig:mul-scaling içindeki şeritlere bakın. $f$, 1'den küçükse $f$, $1$'den bir parça eksiktir. Bu yüzden $f \times n$, $n$'den $n$'nin bir parçası kadar eksiktir. Bu da $n$'den küçüktür. $f$, 1'den büyükse $f$, 1 ile bir parçanın toplamıdır. Bu yüzden $f \times n$, $n$ ile $n$'nin bir parçasının toplamıdır. Bu da $n$'den büyüktür. Örneğin $\frac{3}{2}$, $1 + \frac{1}{2}$'dir. Bu yüzden $\frac{3}{2} \times 6 = 6 + 3 = 9$ olur.
:::

::: example ex:mul-predict (Hesaplamadan önce söyleyin)
$\frac{4}{5} \times \frac{7}{8}$ çarpımı $\frac{7}{8}$'den büyük mü, küçük mü? $\frac{4}{5}$ kesri 1'den küçüktür, bu yüzden çarpım $\frac{7}{8}$'den küçüktür. Kontrol edin: $\frac{4}{5} \times \frac{7}{8} = \frac{28}{40} = \frac{7}{10}$ ve $\frac{7}{10} = \frac{28}{40}$, $\frac{7}{8} = \frac{35}{40}$'ten küçüktür.
:::

Bu, çalışmanızı kontrol etmek için iyi bir yoldur. 1'den küçük bir kesirle çarpıp daha büyük bir sonuç bulursanız bir hata arayın.

::: pitfall pit:mul-always-bigger (Çarpma her zaman büyütmez)
Birçok çocuk ve birçok yetişkin, çarpmanın bir sayıyı her zaman büyüttüğünü sanır. Bu, 1'den büyük doğal sayılar için doğrudur. 1'den küçük kesirler için doğru değildir. 6'nın yarısı 6'dan küçüktür.
:::

::: check chk:mul-bigger-smaller
Hesaplamadan önce “daha büyük”, “daha küçük” ya da “aynı” deyin.

1. $\frac{2}{3} \times 15$ çarpımını 15 ile karşılaştırın.
2. $\frac{5}{4} \times 12$ çarpımını 12 ile karşılaştırın.
3. $\frac{6}{6} \times \frac{2}{9}$ çarpımını $\frac{2}{9}$ ile karşılaştırın.
:::

## Oyun: Daha büyük mü, daha küçük mü

İki oyuncu için bir oyun. 12, 20, 24, 30, 36 ve 40 yazılı sayı kartları ile $\frac{1}{2}$, $\frac{1}{3}$, $\frac{3}{4}$, $\frac{5}{6}$, $\frac{5}{4}$, $\frac{3}{2}$, $\frac{4}{3}$ ve $\frac{6}{6}$ yazılı kesir kartları hazırlayın. @fig:mul-game-cards kartlardan bazılarını gösteriyor.

::: figure fig:mul-game-cards {fig=s5-mul-game-cards width=0.95}
Oyun için bazı kartlar: beyaz sayı kartları ve boyalı kesir kartları.
:::

1. İki desteyi yüzü aşağı koyun.
2. 1\. oyuncu bir sayı kartı çevirir. 2. oyuncu bir kesir kartı çevirir.
3. İki oyuncu aynı anda “daha büyük”, “daha küçük” ya da “aynı” der. Bu, iki kartın çarpımını sayı kartındaki sayıyla karşılaştırır.
4. Çarpımı birlikte hesaplayın. Doğru sözcüğü söyleyen oyuncu 1 puan alır.
5. Çarpımı önce doğru hesaplayan oyuncu 1 puan daha alır.
6. 8 tur oynayın. Daha çok puanı olan oyuncu kazanır.
