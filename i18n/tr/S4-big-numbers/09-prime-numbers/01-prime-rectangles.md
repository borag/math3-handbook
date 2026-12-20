---
title: Tek dikdörtgenli sayılar
source: content/S4-big-numbers/09-prime-numbers/01-prime-rectangles.md
source_hash: "aaa51f03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

12 karo alın ve bir dikdörtgen yapın. 12 karoluk 1 satır, 6 karoluk 2 satır ya da 4 karoluk 3 satır yapabilirsiniz. 3 karoluk 4 satır da yapabilirsiniz ama bu, 4 karoluk 3 satırlı dikdörtgenin çeyrek tur çevrilmiş hâlidir, bu yüzden onu bir kez sayarız. Üç dikdörtgen @fig:prime-rect-12 içindeki resimde.

::: figure fig:prime-rect-12 {fig=s4-prime-rect-12 width=1}
12 karonun üç dikdörtgeni: 12 karoluk 1 satır, 6 karoluk 2 satır ve 4 karoluk 3 satır.
:::

## Dikdörtgenler ve çarpanlar

Her dikdörtgen bir çarpma verir: $1 \times 12 = 12$, $2 \times 6 = 12$ ve $3 \times 4 = 12$. Sıra sayısı ve bir satırdaki karo sayısı 12'nin çarpanlarıdır. S3'ten ve Bölüm 8'den hatırlayın: 12'nin bir çarpanı, 12'yi kalansız bölen bir doğal sayıdır. Çarpımı 12 olan iki çarpan bir çarpan çifti oluşturur ve her çarpan çifti bir dikdörtgendir.

Böylece dikdörtgenler 12'nin bütün çarpanlarını gösterir: 1, 2, 3, 4, 6 ve 12. Her dikdörtgen iki çarpan verir: satır sayısı ve bir satırın uzunluğu. Karolar bunu hiç bölme yapmadan gösterir.

::: example ex:prime-factors-18 (18'in dikdörtgenleri)
18 karonun bütün dikdörtgenlerini ve 18'in bütün çarpanlarını bulun.

*Cevap.* 1 satır, 2 satır, 3 satır diye devam ederek deneyin. 18 karoluk 1 satır olur. 9 karoluk 2 satır olur, çünkü $2 \times 9 = 18$. 6 karoluk 3 satır olur. 4 satır olmaz, çünkü $4 \times 4 = 16$ ve $4 \times 5 = 20$. 5 satır da olmaz. 3 karoluk 6 satır, 6 karoluk 3 satırın çevrilmiş hâlidir, bu yüzden durabiliriz. Dikdörtgenler $1 \times 18$, $2 \times 9$ ve $3 \times 6$'dır, çarpanlar da 1, 2, 3, 6, 9 ve 18'dir.
:::

## Yalnızca bir dikdörtgen

Şimdi aynısını 1'den 12'ye kadar her sayı için yapın. Bütün dikdörtgenler @fig:prime-table içindeki resimde.

::: figure fig:prime-table {fig=s4-prime-table width=1}
1'den 12'ye kadar karoların dikdörtgenleri. Renkli 2, 3, 5, 7 ve 11 sayıları yalnızca tek bir dikdörtgen, yani tek bir satır oluşturur. 1 sayısı tek bir karodur.
:::

Bazı sayılar iki ya da üç dikdörtgen oluşturur. Ama 2, 3, 5, 7 ve 11 yalnızca bir tane oluşturur: tek bir satır. Bu sayıların yalnızca iki çarpanı vardır: 1 ve sayının kendisi. Yedi karo ancak 7 karoluk 1 satır olabilir, bu yüzden 7'nin çarpanları 1 ve 7'dir.

Tam olarak iki çarpanı, yani yalnızca 1 ve kendisi olan doğal sayıya **asal sayı** denir. Karoları yalnızca bir dikdörtgen, yani tek bir satır oluşturur. Bu yüzden 2, 3, 5, 7 ve 11 asal sayılardır. Kısaca çoğu zaman “asal” deriz.

1'den büyük olup ikiden fazla çarpanı olan doğal sayıya **bileşik sayı** denir. Karoları 2 ya da daha çok satırlı bir dikdörtgen oluşturur. Bu yüzden 4, 6, 8, 9, 10 ve 12 bileşik sayılardır. Bileşik bir sayı, $9 = 3 \times 3$ gibi, daha küçük iki sayının çarpımına ayrılır. Asal bir sayı bu biçimde ayrılmaz.

::: example ex:prime-sort (Asal mı, bileşik mi?)
13 asal mı, bileşik mi? Peki 15?

*Cevap.* 13 için 2 satır, 3 satır, 4 satır, 5 satır ve 6 satır deneyin. Her seferinde karolar artar: $13 = 2 \times 6 + 1$, $13 = 3 \times 4 + 1$ ve böyle devam eder. 2 karoluk 7 satır için 14 karo gerekir, bu fazladır. Yani 7 ya da daha fazla satırda her satırda 1 karo olur ve bu, uzun satırın çevrilmiş hâlidir. Böylece 13, yalnızca 13 karoluk 1 satır oluşturur ve çarpanları 1 ile 13'tür. Asaldır. 15 için 5 karoluk 3 satır olur, çünkü $3 \times 5 = 15$. Yani 15'in çarpanları 1, 3, 5 ve 15'tir. Bileşiktir.
:::

## Peki ya 1?

Bir karo da bir dikdörtgen oluşturur: tek bir kare. Peki 1 asal mı? Hayır. 1 sayısının yalnızca bir çarpanı vardır: 1 sayısının kendisi. Asal bir sayının tam olarak iki çarpanı olmalıdır, yani iki farklı sayı. 1'in iki çarpanı yoktur. Bu yüzden 1 asal değildir, bileşik de değildir. Kendi başına ayrı bir sınıftadır.

::: pitfall pit:prime-one (1 asal sayı değildir)
Kim, 1'in 1 ve kendisi dışında çarpanı olmadığı için asal olduğunu söylüyor. Ama 1 için “1 ve kendisi” aynı sayıdır, bu yüzden 1'in yalnızca bir çarpanı vardır. Bir asalın tam olarak iki farklı çarpanı vardır. En küçük asal 2'dir.
:::

Böylece 1'den büyük her doğal sayı ya asaldır ya da bileşiktir. Ya tek bir dikdörtgen oluşturur ya da daha fazlasını.

::: check chk:prime-rectangles
1. 10 karonun bütün dikdörtgenlerini çizin. 10'un çarpanlarını yazın.
2. Bu sayılardan hangileri asaldır: 4, 5, 9, 11?
3. 1 neden asal sayı değildir?
:::
