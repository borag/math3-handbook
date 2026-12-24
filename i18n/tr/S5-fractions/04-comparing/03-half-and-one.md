---
title: Yarıya yakın, bire yakın
source: content/S5-fractions/04-comparing/03-half-and-one.md
source_hash: "521a0de0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazen iki kesri tam hesap yapmadan karşılaştırabiliriz. Her kesri iyi bildiğimiz bir sayıyla karşılaştırırız: $\frac{1}{2}$ ya da 1. Böyle bir sayı bir dayanak noktasıdır: sayı doğrusu üzerinde yerimizi bulmamıza yardım eder.

## Yarıdan fazla ya da az

Bir kesir ne zaman $\frac{1}{2}$'den küçüktür? $\frac{3}{8}$'ü düşünün. 8 tane sekizde birin yarısı 4 tane sekizde birdir, yani $\frac{1}{2} = \frac{4}{8}$. O hâlde $\frac{3}{8}$ yarıdan küçüktür, çünkü 3, 4'ten küçüktür.

Bunun için hızlı bir test var. Payı iki katına çıkarın. Sonucu paydayla karşılaştırın.

- Payın iki katı paydadan küçükse kesir $\frac{1}{2}$'den küçüktür.
- Payın iki katı paydaya eşitse kesir $\frac{1}{2}$'dir.
- Payın iki katı paydadan büyükse kesir $\frac{1}{2}$'den büyüktür.

$\frac{3}{8}$ için: $2 \times 3 = 6$ ve 6, 8'den küçüktür. Yani $\frac{3}{8} < \frac{1}{2}$. $\frac{4}{7}$ için: $2 \times 4 = 8$ ve 8, 7'den büyüktür. Yani $\frac{4}{7} > \frac{1}{2}$. @fig:cmp-half-line içindeki resme bakın. 0 ile 1 arasındaki doğru üzerinde dört kesri gösteriyor, yarının her iki yanında ikişer tane.

::: figure fig:cmp-half-line {fig=s5-cmp-half-line width=0.95}
0 ile 1 arasındaki sayı doğrusu ve $\frac{1}{2}$ noktasında uzun bir çizgi. $\frac{3}{8}$ ve $\frac{2}{5}$ kesirleri yarının solundadır. $\frac{5}{9}$ ve $\frac{4}{7}$ kesirleri yarının sağındadır.
:::

::: example ex:cmp-half-between (Aralarında bir yarım)
$\frac{3}{7}$ ile $\frac{5}{8}$ kesirlerinden hangisi daha büyüktür? Yarıyı kullanın. $\frac{3}{7}$ için: $2 \times 3 = 6$, 7'den küçüktür. Yani $\frac{3}{7}$ yarıdan küçüktür. $\frac{5}{8}$ için: $2 \times 5 = 10$, 8'den büyüktür. Yani $\frac{5}{8}$ yarıdan büyüktür. Bir kesir yarının altında, öbürü üstündedir. Yani $\frac{3}{7} < \frac{1}{2} < \frac{5}{8}$ ve büyük olan $\frac{5}{8}$'tir.
:::

Yarı testi, iki kesir yarının farklı yanlarında olduğunda işe yarar. @fig:cmp-half-line içinde $\frac{3}{8}$ ve $\frac{2}{5}$ ikisi de yarıdan küçüktür. Yarı testi bu ikisinden hangisinin büyük olduğunu söyleyemez. O zaman başka bir yol kullanın.

## 1'den ne kadar uzak

Şimdi $\frac{5}{6}$ ve $\frac{7}{8}$ kesirlerini düşünün. İkisi de yarıdan büyüktür ve ikisi de 1'e yakındır. Hangisi daha büyüktür?

Bir bütün olması için eksik olan parçaya bakın. $\frac{5}{6}$'i 1 yapmak için bir tane daha altıda bir gerekir. $\frac{7}{8}$'yi 1 yapmak için bir tane daha sekizde bir gerekir. @fig:cmp-missing-piece içindeki resme bakın. Eksik parçalar taralıdır.

::: figure fig:cmp-missing-piece {fig=s5-cmp-missing-piece width=0.95}
$\frac{5}{6}$ ve $\frac{7}{8}$ kesirlerini gösteren, aynı uzunlukta iki şerit. Bir bütün olması için eksik olan parça taralıdır.
:::

::: proposition prop:cmp-missing-piece (Eksik parçası küçük olan kesir daha büyüktür)
İki kesrin her biri bir bütünden bir parça eksikse, eksik parçası daha küçük olan kesir daha büyüktür. Örneğin $\frac{7}{8} > \frac{5}{6}$, çünkü eksik olan $\frac{1}{8}$, eksik olan $\frac{1}{6}$'den küçüktür.
:::

::: proof (Neden işe yarar)
@fig:cmp-missing-piece içindeki iki şeridin uzunluğu aynıdır: bir bütün. Her şerit, boyalı kısmı ile taralı parçasının birleşimidir. Sekizde bir, altıda birden küçüktür; bu yüzden alttaki şeridin taralı parçası daha kısadır. Aynı bütünden daha az eksikse geriye daha çok kalır. Yani alttaki şeridin boyalı kısmı daha uzundur: $\frac{7}{8} > \frac{5}{6}$.
:::

::: example ex:cmp-nine-tenths (Onda dokuz ve on ikide on bir)
$\frac{9}{10}$ ile $\frac{11}{12}$ kesirlerinden hangisi daha büyüktür? Birincinin bir bütünden eksiği $\frac{1}{10}$'dir. İkincinin eksiği $\frac{1}{12}$'dir. On ikide bir, onda birden küçüktür. Yani $\frac{11}{12}$'in eksiği daha azdır ve $\frac{11}{12} > \frac{9}{10}$.
:::

## 1'den büyük

Bazı kesirler bir bütünden büyüktür. $\frac{5}{4}$ kesrinde 5 tane dörtte bir alırız ama 4 tane dörtte bir zaten bir bütün eder. Yani $\frac{5}{4}$, 1'den büyüktür. Payı paydasından büyük olan kesir 1'den büyüktür. Payı paydasından küçük olan kesir 1'den küçüktür.

::: example ex:cmp-one-between (Aralarında bir)
$\frac{7}{8}$ ile $\frac{4}{3}$ kesirlerinden hangisi daha büyüktür? $\frac{7}{8}$, 1'den küçüktür, çünkü 7, 8'den küçüktür. $\frac{4}{3}$, 1'den büyüktür, çünkü 4, 3'ten büyüktür. Yani $\frac{7}{8} < 1 < \frac{4}{3}$.
:::

::: check chk:cmp-half-and-one
1. $\frac{5}{12}$ kesri $\frac{1}{2}$'den büyük mü, küçük mü?
2. $\frac{2}{5}$ ile $\frac{6}{10}$ kesirlerinden hangisi daha büyüktür? Yarıyı kullanın.
3. $\frac{3}{4}$ ile $\frac{4}{5}$ kesirlerinden hangisi daha büyüktür? Eksik parçayı kullanın.
:::
