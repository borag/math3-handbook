---
title: Adım adım sayın
source: content/S3-multiplying-and-dividing/01-equal-groups/03-count-the-groups.md
source_hash: "9befacfd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Altı çocuk birer elini kaldırıyor. Her elde 5 parmak var. Kaç parmak havada? Bu, $6 \times 5$ işlemidir. $5 + 5 + 5 + 5 + 5 + 5$ işlemini adım adım toplamanız gerekmez. Beşer beşer sayın, her grup için bir adım atın: 5, 10, 15, 20, 25, 30. @fig:eqg-skip içindeki şekil grupları ve adımları bir sayı doğrusu üzerinde gösteriyor.

::: figure fig:eqg-skip {fig=s3-eqg-skip width=1}
(a) 5'erli 6 grup. (b) Aynı sayma, sayı doğrusu üzerinde 5'er birimlik 6 sıçrama olarak: 5, 10, 15, 20, 25, 30.
:::

Demek ki $6 \times 5 = 30$. Bir çarpmanın sonucuna **çarpım** denir. 6 ile 5'in çarpımı 30'dur.

::: proposition prop:eqg-step-count (Adım adım sayma)
$6 \times 5$ işlemini bulmak için beşer beşer sayın ve 6 adım atın. Durduğunuz sayı çarpımdır. Aynı şekilde $4 \times 2$ için ikişer ikişer sayın ve 4 adım atın: 2, 4, 6, 8.
:::

::: proof (Neden işe yarar)
Her adım, sayıma bir grup ekler. İlk adımdan sonra 1 grubu, ikinci adımdan sonra 2 grubu saymış olursunuz ve böyle devam eder. 5'er birimlik 6 adımdan sonra 5'erli 6 grubun hepsini saymış olursunuz. Sayı doğrusunda her grup, aynı uzunlukta bir sıçramadır.
:::

::: example ex:eqg-tens (Onluk torbalar)
Kim'in 7 torba bilyesi var ve her torbada 10 bilye var. Onar onar sayın, 7 adım atın: 10, 20, 30, 40, 50, 60, 70. Demek ki $7 \times 10 = 70$. Çarpım 70'tir.
:::

::: pitfall pit:eqg-lose-count (Adımları takip edin)
Canan, $6 \times 5$ işlemini beşer beşer sayıyor: 5, 10, 15, 20, 25, 30, 35. 35 diyor. Ama bu 6 adım değil, 7 adımdır. Adım adım sayarken her adım için bir parmak kaldırın. Parmaklarınız grup sayısını gösterince durun.
:::

::: check chk:eqg-count
1. $5 \times 2$ işlemini bulmak için ikişer ikişer sayın.
2. $4 \times 5$ işlemini bulmak için beşer beşer sayın.
3. 3 ile 10'un çarpımı kaçtır?
:::
