---
title: Bir parçanın bir parçası
source: content/S5-fractions/09-multiplying/01-part-of-a-part.md
source_hash: "e171d7f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın bir çikolatanın yarısı var. Parçasının yarısını Eren'e veriyor. Eren, bütün çikolatanın ne kadarını alır?

## Yarının yarısı

@fig:mul-half-of-half içindeki resme bakın. (a)'da çikolata 2 eşit parçaya bölünmüş ve Canan'ın bunlardan biri var. (b)'de Canan kendi yarısını 2 eşit parçaya bölüyor. Şimdi çikolata 4 eşit parçadan oluşuyor ve Eren'in parçası bunlardan biri.

::: figure fig:mul-half-of-half {fig=s5-mul-half-of-half width=0.95}
(a) İkiye bölünmüş bir çikolata. Bir yarısı boyalı. (b) Boyalı yarı 2 eşit parçaya bölünmüş. Bunlardan biri taralı. Bu, çikolatanın $\frac{1}{4}$'idir.
:::

Demek ki $\frac{1}{2}$'in $\frac{1}{2}$'i $\frac{1}{4}$'dir. Eren çikolatanın dörtte birini alır.

## Üçte birin yarısı

Şimdi $\frac{1}{3}$'in $\frac{1}{2}$'ini bulalım. @fig:mul-half-of-third içindeki resme bakın. (a)'da bir kare 3 eşit sütuna bölünmüş ve bir sütun boyalı. Bu, $\frac{1}{3}$'dir. (b)'de bütün kareyi ortadan yatay olarak kesiyoruz. Böylece boyalı sütun 2 eşit parçaya bölünür. Bunlardan biri taralıdır.

::: figure fig:mul-half-of-third {fig=s5-mul-half-of-third width=0.85}
(a) Bir karenin üçte biri boyalı. (b) Kare ayrıca yatay olarak ikiye bölünmüş. Taralı hücre, $\frac{1}{3}$'in $\frac{1}{2}$'idir.
:::

Taralı hücre ne kadar büyük? Karede şimdi 3 sütun ve 2 satır var. Bu, $3 \times 2 = 6$ eşit hücre eder. Taralı hücre bunlardan biridir. Demek ki $\frac{1}{3}$'in $\frac{1}{2}$'i $\frac{1}{6}$'dir.

Yalnızca sütunu değil, bütün kareyi yatay olarak kestik. Böylece bütün hücreler aynı büyüklükte olur ve taralı hücreyi bütün karenin bir kesriyle adlandırabiliriz.

## “Kadarı” çarpmadır

Bölüm 8'de 3'ün $\frac{2}{5}$ kadarının $3 \times \frac{2}{5}$ ile aynı olduğunu gördünüz. Aynı sözcüğü kesirler için de kullanırız: $\frac{1}{3}$'in $\frac{1}{2}$ kadarı $\frac{1}{2} \times \frac{1}{3}$'dir. Yani

$$\frac{1}{2} \times \frac{1}{3} = \frac{1}{6}.$$

::: proposition prop:mul-unit-fractions (Bir birim kesrin birim kesir kadarı)
Sıfırdan farklı $a$ ve $b$ doğal sayıları için $\frac{1}{a} \times \frac{1}{b} = \frac{1}{a \times b}$.
:::

::: proof (Neden işe yarar)
@fig:mul-unit-grid içindeki resme bakın. Bir kareyi $b$ eşit sütuna bölün. Bir sütun $\frac{1}{b}$'dir. Şimdi bütün kareyi yatay olarak $a$ eşit satıra bölün. Karede $a \times b$ eşit hücre olur. Sütun $a$ eşit hücreye bölünmüştür, bu yüzden sütunun $\frac{1}{a}$ kadarı bir hücredir. Bir hücre, karenin $\frac{1}{a \times b}$'idir. Resimde $a = 3$ ve $b = 4$'tür ve taralı hücre $\frac{1}{12}$'dir.
:::

::: figure fig:mul-unit-grid {fig=s5-mul-unit-grid width=0.5}
3 satır ve 4 sütundan oluşan bir kare. Boyalı sütun $\frac{1}{4}$'dir. Sütunun taralı üst hücresi $\frac{1}{4}$'in $\frac{1}{3}$ kadarıdır, yani $\frac{1}{12}$'dir.
:::

::: example ex:mul-third-of-fifth (Beşte birin üçte biri)
$\frac{1}{3} \times \frac{1}{5}$ çarpımını bulun. Bir kareyi 5 sütuna ve 3 satıra bölün. $3 \times 5 = 15$ eşit hücre vardır. Bir sütunun üçte biri bir hücredir. Demek ki $\frac{1}{3} \times \frac{1}{5} = \frac{1}{15}$.
:::

::: pitfall pit:mul-smaller-denominator (Bir parçanın parçası daha küçüktür)
Bazı okurlar $2 + 3 = 5$ olduğu için $\frac{1}{2} \times \frac{1}{3}$ işleminin $\frac{1}{5}$ olduğunu söyler. Resme yeniden bakın. Üçte birin yarısı üçte birden küçüktür, bu yüzden payda 3'ten büyük olmalıdır. Paydaları çarparız. Toplamayız.
:::

::: check chk:mul-part-of-part
1. $\frac{1}{4}$'in $\frac{1}{2}$ kadarını bulun. Bir şerit çizin.
2. $\frac{1}{3} \times \frac{1}{3}$ çarpımını bulun.
3. $\frac{1}{4} \times \frac{1}{5}$ ile $\frac{1}{4}$'den hangisi daha küçüktür? Neden?
:::
