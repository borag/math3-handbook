---
title: Bir doğal sayı çarpı bir kesir
source: content/S5-fractions/08-fraction-of-number/03-whole-times-fraction.md
source_hash: "f490d572"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren her gün $\frac{2}{5}$ litre süt içiyor. 3 günde ne kadar süt içer? $\frac{2}{5}$ litreyi üç kez içer. Bunu $3 \times \frac{2}{5}$ diye yazarız.

## Sayı doğrusunda sıçramalar

S3'te $3 \times 4$ işleminin sayı doğrusunda 4'lük üç sıçrama olduğunu öğrendiniz. Aynı biçimde $3 \times \frac{2}{5}$, $\frac{2}{5}$'lik üç sıçramadır. @fig:of-hops içindeki resme bakın.

::: figure fig:of-hops {fig=s5-of-hops width=0.95}
0'dan başlayan $\frac{2}{5}$'lik üç sıçrama. $\frac{2}{5}$, $\frac{4}{5}$ ve $\frac{6}{5}$ noktalarına inerler.
:::

Her sıçrama 2 tane beşte birdir. Üç sıçrama $3 \times 2 = 6$ tane beşte bir eder. Yani $3 \times \frac{2}{5} = \frac{6}{5}$. Eren 3 günde $\frac{6}{5}$ litre süt içer. Bu bir litreden fazladır, çünkü $\frac{5}{5}$ bir litredir.

Bir doğal sayıyı bir kesirle çarpmak için payı doğal sayıyla çarpın. Paydayı aynen yazın. Payda parçaların büyüklüğünü söyler ve büyüklük değişmez. Yalnızca parçaların sayısı değişir.

::: example ex:of-4-times-3-8 (Dört çarpı sekizde üç)
$4 \times \frac{3}{8}$ çarpımını bulun. Her biri 3 tane sekizde bir olan dört sıçrama $4 \times 3 = 12$ tane sekizde bir eder. Yani $4 \times \frac{3}{8} = \frac{12}{8}$.
:::

## Bir sayının kesir kadarı ile aynıdır

Şimdi 3'ün $\frac{2}{5}$ kadarını bulalım. @fig:of-three-strips (a) içindeki resme bakın. 3 bütün var. Her bütün 5 eşit parçaya bölünmüş ve her bütünden 2 parça alıyoruz. Bu $3 \times 2 = 6$ tane beşte bir eder. (b) resminde 6 tane beşte birlik parçayı yan yana koyuyoruz. Bunlar $\frac{6}{5}$ eder.

::: figure fig:of-three-strips {fig=s5-of-three-strips width=0.95}
(a) Her birinde $\frac{2}{5}$ boyalı üç bütün. (b) Boyalı 6 tane beşte bir yan yana: $\frac{6}{5}$, bir bütünden biraz fazla.
:::

Demek ki 3'ün $\frac{2}{5}$ kadarı $\frac{6}{5}$'dır ve $3 \times \frac{2}{5}$ de $\frac{6}{5}$'dır. “Üç kere beşte iki” ile “üçün beşte ikisi” aynı sayıyı verir.

::: proposition prop:of-times-whole (Bir doğal sayı çarpı bir kesir)
$n$ bir doğal sayı ve $\frac{a}{b}$ bir kesir olsun. $n \times \frac{a}{b}$ çarpımı $\frac{n \times a}{b}$'dır. Bu, $n$'nin $\frac{a}{b}$ kadarı ile aynı sayıdır.
:::

::: proof (Neden işe yarar)
@fig:of-hops içindeki sayı doğrusunda, büyüklüğü $\frac{1}{b}$ olan $a$ parçadan oluşan $n$ sıçrama, bu büyüklükte $n \times a$ parça eder. Bu da $\frac{n \times a}{b}$'dır. @fig:of-three-strips içinde, $n$ bütünün $\frac{a}{b}$ kadarını almak, $n$ bütünün her birinden büyüklüğü $\frac{1}{b}$ olan $a$ parça almaktır. Bu da büyüklüğü $\frac{1}{b}$ olan $n \times a$ parçadır. İki sayım aynıdır.
:::

Bu yüzden “kadarı” ya da “çarpı” diyebiliriz. Bölüm 9'da, “kadarı” sözünün herhangi iki kesir için “çarpı” demek olduğunu göreceksiniz.

::: example ex:of-6-times-2-3 (Altı çarpı üçte iki)
$6 \times \frac{2}{3}$ çarpımını bulun. Bu $\frac{6 \times 2}{3} = \frac{12}{3}$'dir. 12 tane üçte bir 4 bütün eder, çünkü 3 tane üçte bir 1 bütün eder ve $12 \div 3 = 4$. 6'nın $\frac{2}{3}$ kadarını da bulabiliriz: 6'nın üçte biri 2'dir, öyleyse üçte ikisi 4'tür. İki yol da 4 verir.
:::

::: pitfall pit:of-times-both (Paydayı da çarpmayın)
Bazı okurlar $3 \times \frac{2}{5} = \frac{6}{15}$ yazar. Ama $\frac{6}{15}$, $\frac{2}{5}$'den küçüktür ve bir sayının üç katı o sayıdan küçük olamaz. Yalnızca payı çarpın. Parçalar beşte bir olarak kalır.
:::

::: check chk:of-whole-times
1. $5 \times \frac{1}{4}$ çarpımını bulun.
2. $2 \times \frac{3}{7}$ çarpımını bulun.
3. Kim 6 gün boyunca her gün bir pizzanın $\frac{1}{3}$ kadarını yiyor. Kaç bütün pizza yer?
:::
