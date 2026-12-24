---
title: Satırlar ve sütunlar
source: content/S3-multiplying-and-dividing/02-arrays/01-rows-and-columns.md
source_hash: "c4f5396b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:arr-rows (a) içindeki pullara bakın. Pullar yatay sıralar hâlinde duruyor: bunlar satırlardır. Aynı pullar aşağı doğru inen sıralar hâlinde de duruyor: bunlar sütunlardır. Her satırda aynı sayıda pul var. Satırlar ve sütunlar hâlinde duran bu tür nesneler bir **dizilim** oluşturur.

::: figure fig:arr-rows {fig=s3-arr-rows width=1}
(a) Pullardan bir dizilim: 3 satır var ve her satırda 4 pul var. (b) Uzunlukları aynı olmayan satırlar hâlinde duran düğmeler: bu bir dizilim değildir.
:::

Pullar dörderli 3 satır oluşturur. Her satır 4'lük bir gruptur, bu yüzden dizilim 4'lük 3 gruptur: $3 \times 4$. Her satır için bir adım atarak dörder dörder sayın: 4, 8, 12. 12 pul var.

::: proposition prop:arr-rows (Dizilim eşit gruplardır)
3 satırı olan ve her satırında 4 nesne bulunan bir dizilimde $3 \times 4$ nesne vardır. Her satır bir gruptur. Satır sayısı grup sayısıdır, bir satırdaki nesne sayısı da her grubun büyüklüğüdür.
:::

::: proof (Neden işe yarar)
Bir dizilimde her satırda aynı sayıda nesne vardır. Bu yüzden satırlar eşit gruplardır. Her satır için bir grup vardır. 4'lük 3 grubun $3 \times 4$ olduğunu @sec:times-sign kısmında öğrendiniz.
:::

@fig:arr-rows (b) içindeki düğmeler satırlar hâlinde duruyor ama satırların uzunluğu aynı değil. Bunlar bir dizilim değildir. Düğmeleri saymak için satırları toplayın: $4 + 2 + 3 = 9$.

::: example ex:arr-window (Bir pencere)
Bir pencerede küçük cam bölmeler 2 satır hâlinde duruyor ve her satırda 3 bölme var. Bu, üçerli 2 satırdan oluşan bir dizilimdir. Yani $2 \times 3 = 6$ bölme vardır. Üçer üçer sayın: 3, 6.
:::

::: pitfall pit:arr-rows-not-things (Satırlar nesne değildir)
Eren, dörderli 3 satır pul görüyor. Şöyle diyor: “3 ile 4, demek ki 7 pul var.” Ama 3 satır sayısıdır, 4 de her satırdaki sayıdır. İkisi de pul sayısı değildir. Pulları dörder dörder sayın: 4, 8, 12.
:::

::: check chk:arr-rows
1. Bir dizilimin 2 satırı var ve her satırda 5 nokta var. Bir çarpma işlemi yazın. Kaç nokta var?
2. 3, 3 ve 2 sayma pulu olan satırlar: bu bir dizilim midir?
3. İkişer noktalı 4 satırdan oluşan bir dizilim çizin. Kaç nokta var?
:::
