---
title: Doğal sayıları kesir olarak yazma
source: content/S5-fractions/02-number-line/03-wholes-as-fractions.md
source_hash: "f4027f96"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:line-thirds-to-three içindeki resme bakın. Doğru 0'dan 3'e gider ve her adım $\frac{1}{3}$'dir. Doğrunun üstünde doğal sayılar, altında kesirler var. Bazı noktaların iki adı var.

::: figure fig:line-thirds-to-three {fig=s5-line-thirds-to-three width=0.95}
0'dan 3'e kadar üçte birlerle bölünmüş sayı doğrusu. Doğal sayılar doğrunun üstünde, kesirler altındadır. Kutular, $\frac{3}{3}$'ün 1'de, $\frac{6}{3}$'nın 2'de ve $\frac{9}{3}$'un 3'te olduğunu gösterir.
:::

1 noktası aynı zamanda $\frac{3}{3}$'tür, çünkü 0'dan 1'e gitmek için üçte bir uzunluğunda 3 adım gerekir. 2 noktası aynı zamanda $\frac{6}{3}$, 3 noktası da $\frac{9}{3}$'dur. Bir noktanın iki adı olabilir: bir doğal sayı adı ve bir kesir adı. İki ad da aynı sayıya aittir.

::: proposition prop:line-whole-numbers (Doğal sayılar birer kesirdir)
Her doğal sayı bir kesirdir. $\frac{1}{n}$ uzunluğundaki adımlarla 1 sayısı $\frac{n}{n}$, 2 sayısı $\frac{2 \times n}{n}$, 3 sayısı $\frac{3 \times n}{n}$ olur. Örneğin $1 = \frac{4}{4}$, $2 = \frac{8}{4}$ ve $3 = \frac{12}{4}$.
:::

::: proof (Neden işe yarar)
@fig:line-thirds-to-three içindeki resme bakın. 0'dan 1'e gitmek için üçte bir uzunluğunda 3 adım gerekir. 1'den 2'ye gitmek için 3 adım daha gerekir, çünkü her birimin uzunluğu aynıdır. Yani 2, 0'dan $3 + 3 = 6$ adım uzaktadır ve 3, 0'dan $3 + 3 + 3 = 9$ adım uzaktadır. $\frac{1}{n}$ uzunluğundaki adımlarla her birim için aynı biçimde $n$ adım gerekir. Böylece 2 doğal sayısı 0'dan $2 \times n$ adım uzaktadır ve kesri $\frac{2 \times n}{n}$'dir.
:::

::: example ex:line-how-many-halves (Kaç yarım?)
4'te kaç tane yarım vardır? Doğrunun her birimi, yarım uzunluğunda 2 adımdır. 0'dan 4'e gitmek için 4 birimi geçeriz. Bu $4 \times 2 = 8$ adım eder. Yani 4 sayısı $\frac{8}{2}$'dir. Elmalarla kontrol edin: yarıya bölünmüş 4 elma 8 yarım verir.
:::

::: example ex:line-what-number (Hangi doğal sayı?)
$\frac{15}{5}$ hangi doğal sayıdır? Her birim, beşte bir uzunluğunda 5 adımdır. Kaç birimde 15 adım vardır? 3 birimde, çünkü $3 \times 5 = 15$. Yani $\frac{15}{5} = 3$.
:::

## 1 paydası

Payda 1 olursa ne olur? O zaman her birimi 1 parçaya böleriz. Yani hiç bölmeyiz. Her adım bir bütün birimdir. @fig:line-over-one içindeki resme bakın.

::: figure fig:line-over-one {fig=s5-line-over-one width=0.95}
0'dan 4'e kadar sayı doğrusu. Her adım bir bütündür. Her $k$ doğal sayısının altında $\frac{k}{1}$ kesri vardır.
:::

Böylece $\frac{1}{1} = 1$, $\frac{2}{1} = 2$ ve $\frac{3}{1} = 3$ olur. Her doğal sayı, paydası 1 olan bir kesirdir. Bir doğal sayıyı kesir olarak yazmanın en kolay yolu budur.

::: pitfall pit:line-whole-not-fraction (Doğal sayı da bir kesirdir)
Bazı okurlar kesirlerle doğal sayıların iki ayrı türde sayı olduğunu düşünür. Öyle değildir. Doğal sayılar, kesirlerin bir kısmıdır. Kesrin adımlarının tam birimlere ulaştığı noktalardır.
:::

::: check chk:line-wholes
1. 1'i paydası 6 olan bir kesir olarak yazın.
2. 2'yi paydası 5 olan bir kesir olarak yazın.
3. $\frac{12}{3}$ hangi doğal sayıdır?
:::
