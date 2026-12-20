---
title: Bir addan diğerine
source: content/S5-fractions/07-mixed-numbers/02-improper-to-mixed.md
source_hash: "1265c28e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac{11}{3}$ kesrini tam sayılı kesir olarak nasıl yazarız? 11 tane üçte bir çizip sayabiliriz. Ama bölmeyle daha hızlı bir yol var.

## Bileşik kesirden tam sayılı kesre

Üç tane üçte bir bir bütün eder. O hâlde 11 tane üçte biri 3'erli gruplara ayırırız. Her grup bir bütündür. @fig:mixed-division içindeki resme bakın.

::: figure fig:mixed-division {fig=s5-mixed-division width=0.95}
3'er üçte birlik şeritlere ayrılmış on bir tane üçte bir. Üç şerit dolu: 3 bütün. Son şeritte 2 tane üçte bir var. Yani $\frac{11}{3} = 3\frac{2}{3}$.
:::

11'in içinde kaç tane 3'lük grup var? Bu, $11 \div 3$ bölmesidir. S3, Bölüm 7'de kalanlı bölmeyi öğrendiniz: $11 \div 3 = 3$ kalan 2, çünkü $3 \times 3 + 2 = 11$. Demek ki 3 dolu grup, yani 3 bütün var ve geriye 2 tane üçte bir kalıyor:

$$\frac{11}{3} = 3\frac{2}{3}$$

Bölüm bütünleri verir. Kalan, artan parçaları verir. Payda aynı kalır.

::: proposition prop:mixed-division (Tam sayılı kesri bulmak için bölün)
$\frac{a}{b}$ bir kesir olsun. $a$ sayısını $b$ sayısına kalanlı bölün: $a = q \times b + r$, burada kalan $r$, $b$'den küçüktür. O zaman
$$\frac{a}{b} = q + \frac{r}{b}$$
$r$ sıfır değilse bu, $q\frac{r}{b}$ tam sayılı kesridir. $r$ sıfırsa kesir, $q$ doğal sayısıdır.
:::

::: proof (Neden işe yarar)
$\frac{a}{b}$ kesri $a$ parçadır ve her parça bir bütünün $\frac{1}{b}$ kadarıdır. @fig:mixed-division içindeki gibi parçaları $b$'şerli gruplara ayırın. $b$ parçalık bir grup $\frac{b}{b}$, yani bir bütündür. $a = q \times b + r$ olduğundan $a$ parça, $q$ dolu grup ve $r$ parça daha oluşturur. $q$ grup, $q$ bütündür ve $r$ parça $\frac{r}{b}$ eder. Böylece $\frac{a}{b} = q + \frac{r}{b}$ olur.
:::

::: example ex:mixed-seventeen-fifths (Beşte on yedi)
$\frac{17}{5}$ kesrini tam sayılı kesir olarak yazın. Bölün: $17 \div 5 = 3$ kalan 2, çünkü $3 \times 5 + 2 = 17$. Yani $\frac{17}{5} = 3\frac{2}{5}$.
:::

::: example ex:mixed-no-remainder (Kalan yok)
$\frac{12}{4}$ kesrini başka bir biçimde yazın. Bölün: $12 \div 4 = 3$ kalan 0. Artan parça yok, bu yüzden $\frac{12}{4} = 3$ olur, yani bir doğal sayıdır. On iki tane dörtte bir, 3 bütün eder.
:::

## Tam sayılı kesirden bileşik kesre

Şimdi geri dönelim. $2\frac{3}{5}$ içinde kaç tane beşte bir var? @fig:mixed-to-improper içindeki resme bakın. Her bütün 5 tane beşte birdir, bu yüzden 2 bütün $2 \times 5 = 10$ tane beşte bir eder. 3 tane beşte bir daha ekleyince $10 + 3 = 13$ tane beşte bir olur:

$$2\frac{3}{5} = \frac{2 \times 5 + 3}{5} = \frac{13}{5}$$

::: figure fig:mixed-to-improper {fig=s5-mixed-to-improper width=0.95}
Beşte birlere ayrılmış iki dolu şerit ve üçüncü şeridin 3 tane beşte biri. Boyalı beşte birler 1'den 13'e kadar sayılmıştır.
:::

Bir tam sayılı kesri bileşik kesir olarak yazmak için doğal sayıyı paydayla çarpın ve payı ekleyin. Payda aynı kalır. Bu, önermenin tersten okunuşudur: $q\frac{r}{b} = \frac{q \times b + r}{b}$.

::: example ex:mixed-four-and-a-sixth (Dört tam altıda bir)
$4\frac{1}{6}$ kesrini bileşik kesir olarak yazın. Dört bütün $4 \times 6 = 24$ tane altıda bir eder. 1 tane altıda bir daha eklenince 25 tane altıda bir olur: $4\frac{1}{6} = \frac{25}{6}$. Bölmeyle kontrol edin: $25 \div 6 = 4$ kalan 1.
:::

::: pitfall pit:mixed-multiply-right (Paydayla çarpın)
$2\frac{3}{5}$ kesrini bileşik kesir olarak yazmak için 2 doğal sayısını 3 payıyla değil, 5 paydasıyla çarpın. Her bütün 5 tane beşte birdir. $\frac{2 \times 3 + 5}{5} = \frac{11}{5}$ cevabı yanlıştır: $\frac{11}{5}$, $2\frac{3}{5}$ değil, $2\frac{1}{5}$ eder.
:::

::: check chk:improper-to-mixed
1. $\frac{9}{4}$ ve $\frac{23}{5}$ kesirlerini tam sayılı kesir olarak yazın.
2. $3\frac{1}{2}$ ve $1\frac{5}{8}$ kesirlerini bileşik kesir olarak yazın.
3. $\frac{20}{5}$ bir tam sayılı kesir midir, yoksa bir doğal sayı mıdır?
:::
