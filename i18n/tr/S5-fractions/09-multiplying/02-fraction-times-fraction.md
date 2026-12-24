---
title: Bir kesir çarpı bir kesir
source: content/S5-fractions/09-multiplying/02-fraction-times-fraction.md
source_hash: "c974ff71"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi birim kesir olmayan kesirleri çarpıyoruz. $\frac{4}{5}$'ün $\frac{2}{3}$ kadarını bulun.

## Üç adımda alan modeli

@fig:mul-area-steps içindeki resme bakın. Bir bütün için bir kare kullanıyoruz.

1. (a)'da kareyi 5 eşit sütuna ayırın. Bunlardan 4'ünü boyayın. Bu $\frac{4}{5}$'tür.
2. (b)'de bütün kareyi yatay olarak 3 eşit satıra ayırın. Boyalı sütunların üstteki 2 satırını tarayın. Bu, boyalı kısmın $\frac{2}{3}$ kadarıdır.
3. (c)'de sayın. Karede $3 \times 5 = 15$ eşit hücre vardır. Hem boyalı hem taralı hücreler $2 \times 4 = 8$ hücredir.

::: figure fig:mul-area-steps {fig=s5-mul-area-steps width=0.95}
$\frac{4}{5}$'ün $\frac{2}{3}$ kadarı. (a) $\frac{4}{5}$'ü boyayın. (b) 3 satıra ayırın ve boyalı kısmın 2 satırını tarayın. (c) 15 hücreden 8'i her ikisinde de var.
:::

Demek ki $\frac{2}{3} \times \frac{4}{5} = \frac{8}{15}$. Pay olan 8, $2 \times 4$'tür. Payda olan 15, $3 \times 5$'tir.

Bu resim alan modelidir. Karenin kenarı 1 olduğu için alanı 1'dir. Cevap, eni $\frac{4}{5}$ ve boyu $\frac{2}{3}$ olan bir dikdörtgenin alanıdır.

::: proposition prop:mul-fractions (İki kesri çarpmak)
$\frac{a}{b}$ ve $\frac{c}{d}$ kesirleri için
$$\frac{a}{b} \times \frac{c}{d} = \frac{a \times c}{b \times d}.$$
Payları çarpın ve paydaları çarpın.
:::

::: proof (Neden işe yarar)
@fig:mul-area-steps içindeki alan modelini kullanın. Bir kareyi $d$ eşit sütuna ayırın ve bunlardan $c$ tanesini boyayın. Bu $\frac{c}{d}$'dir. Bütün kareyi yatay olarak $b$ eşit satıra ayırın. Karede artık $b \times d$ eşit hücre vardır, bu yüzden her hücre $\frac{1}{b \times d}$'dir. Boyalı sütunlarda $b$ satırdan $a$ tanesini alın. Bu hücreler, her biri $c$ hücre olan $a$ satır oluşturur, yani $a \times c$ hücre eder. Demek ki $\frac{c}{d}$'nin $\frac{a}{b}$ kadarı $\frac{a \times c}{b \times d}$'dir.
:::

Kural bir doğal sayı için de işler. $n$ doğal sayısı $\frac{n}{1}$'dir, bu yüzden $3 \times \frac{2}{5} = \frac{3}{1} \times \frac{2}{5} = \frac{6}{5}$. Bu, Bölüm 8'in cevabıdır.

::: example ex:mul-three-quarters-five-sixths (Altıda beşin dörtte üçü)
$\frac{3}{4} \times \frac{5}{6}$ çarpımını bulun. Payları çarpın: $3 \times 5 = 15$. Paydaları çarpın: $4 \times 6 = 24$. Çarpım $\frac{15}{24}$ olur. 15 de 24 de 3'e bölünür, bu yüzden en sade biçimi $\frac{15}{24} = \frac{5}{8}$'tir.
:::

## Sıra önemli değildir

$\frac{4}{5}$'ün $\frac{2}{3}$ kadarı, $\frac{2}{3}$'nin $\frac{4}{5}$ kadarıyla aynı mıdır? @fig:mul-two-orders içindeki resme bakın. (a)'daki kare, @fig:mul-area-steps içindeki gibi $\frac{4}{5}$'ün $\frac{2}{3}$ kadarını gösterir. (b)'de sırayı değiştiriyoruz: karenin $\frac{2}{3}$'sini sütunlarla boyayın ve onun $\frac{4}{5}$'ünü satırlarla tarayın. İki karede de 15 eşit hücre vardır ve ikisinde de hem boyalı hem taralı 8 hücre vardır.

::: figure fig:mul-two-orders {fig=s5-mul-two-orders width=0.85}
(a) $\frac{4}{5}$'ün $\frac{2}{3}$ kadarı. (b) $\frac{2}{3}$'nin $\frac{4}{5}$ kadarı. Her karede 15 hücreden 8'i her ikisinde de var.
:::

Kural da aynı şeyi söyler: $2 \times 4 = 4 \times 2$ ve $3 \times 5 = 5 \times 3$. Demek ki $\frac{2}{3} \times \frac{4}{5} = \frac{4}{5} \times \frac{2}{3}$. Doğal sayılarda olduğu gibi kesirleri de istediğiniz sırayla çarpabilirsiniz. Sizin için daha kolay olan sırayı seçin. Örneğin $\frac{1}{2}$'in $\frac{3}{4}$ kadarı, $\frac{3}{4}$'ün $\frac{1}{2}$ kadarıyla aynıdır ve dörtte üçün yarısını görmek kolaydır: sekizde üçtür.

## Bir kurdele parçası

Canan'ın $\frac{3}{4}$ m kurdelesi var. Bunun $\frac{2}{3}$ kadarını bir hediye için kullanıyor. Bu kaç metre eder? @fig:mul-ribbon içindeki resme bakın. Metre 4 tane dörtte bire ayrılmıştır ve Canan'ın bunlardan 3'ü var. 3 tane dörtte birin üçte ikisi 2 tane dörtte birdir.

::: figure fig:mul-ribbon {fig=s5-mul-ribbon width=0.95}
Dörtte birlere ayrılmış bir metre. Canan'ın kurdelesi boyalı 3 parçadır. Bunun üçte ikisi, yani taralı 2 parça, $\frac{1}{2}$ m'dir.
:::

Demek ki $\frac{2}{4} = \frac{1}{2}$ m kullanır. Kuralla: $\frac{2}{3} \times \frac{3}{4} = \frac{6}{12} = \frac{1}{2}$. Resim de kural da aynı cevabı verir.

::: example ex:mul-garden (Bir bahçe tarhı)
Bir bahçe 1 m'ye 1 m'lik bir karedir. Eren, uzunluğu $\frac{3}{5}$ m ve genişliği $\frac{1}{2}$ m olan bir bölüme fasulye ekiyor. Fasulye bölümünün alanı nedir? Alan, $\frac{3}{5} \times \frac{1}{2} = \frac{3}{10}$ metrekaredir.
:::

::: pitfall pit:mul-common-denominator (Ortak payda gerekmez)
$\frac{2}{3} + \frac{4}{5}$ toplamını bulmak için ortak payda gerekir (Bölüm 6). Çarpmak için gerekmez. Bazı okurlar $\frac{2}{3} \times \frac{4}{5}$ çarpımını $\frac{10}{15} \times \frac{12}{15}$ biçimine getirir ve sonra $\frac{120}{15}$ yazar. Bu yanlıştır. Kesirlerin paylarını ve paydalarını olduğu gibi çarpın.
:::

::: check chk:mul-fraction-times
1. $\frac{2}{3} \times \frac{2}{5}$ çarpımını bulun. Alan modelini çizin.
2. $\frac{3}{4}$'ün $\frac{3}{4}$ kadarını bulun.
3. Bir dikdörtgenin uzunluğu $\frac{5}{6}$ m, genişliği $\frac{1}{3}$ m'dir. Alanı nedir?
:::
