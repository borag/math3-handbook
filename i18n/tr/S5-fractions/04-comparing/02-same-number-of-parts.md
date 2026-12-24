---
title: Aynı sayıda parça
source: content/S5-fractions/04-comparing/02-same-number-of-parts.md
source_hash: "93a88ee5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi paylar aynı. Kim'in bir şeridin $\frac{3}{4}$'ü var. Eren'in de aynı uzunlukta bir şeridin $\frac{3}{8}$'ü var. İkisinin de 3 parçası var. Hangisinde daha çok var?

Bu kez parçalar aynı büyüklükte değil. Kim'in şeridi 4 eşit parçaya bölünmüş. Eren'in şeridi 8 eşit parçaya bölünmüş. Bölüm 1'de daha çok eşit parçanın daha küçük parçalar verdiğini gördünüz. Bu yüzden dörtte bir, sekizde birden büyüktür. @fig:cmp-same-numerator içindeki resme bakın.

::: figure fig:cmp-same-numerator {fig=s5-cmp-same-numerator width=0.95}
Aynı uzunlukta iki şerit, her birinde 3 parça boyalı. Üstteki şerit dörtte birlere, alttaki şerit sekizde birlere bölünmüş.
:::

Kim'in 3 büyük parçası var. Eren'in 3 küçük parçası var. Demek ki Kim'in daha çok: $\frac{3}{4} > \frac{3}{8}$. Hatta Kim'in iki katı kadar var, çünkü dörtte bir, iki tane sekizde birdir.

::: proposition prop:cmp-same-numerator (Payları aynı olan kesirlerden paydası küçük olan daha büyüktür)
İki kesrin payları aynıysa, paydası küçük olan kesir daha büyüktür. Örneğin 4, 8'den küçük olduğu için $\frac{3}{4} > \frac{3}{8}$.
:::

::: proof (Neden işe yarar)
Payların aynı olması, parça sayısının aynı olması demektir. Payda her parçanın büyüklüğünü verir. 4 eşit parçaya bölünmüş bir bütünün parçaları, 8 eşit parçaya bölünmüş bir bütünün parçalarından büyüktür. @fig:cmp-same-numerator içindeki her boyalı dörtte bir, her boyalı sekizde birden uzundur. Üç büyük parça, üç küçük parçadan fazladır.
:::

Bu kural ilk bakışta tuhaf görünür. Doğal sayılarda 8, 4'ten büyüktür. Payları aynı olan kesirlerde ise sekizde birler dörtte birlerden küçüktür. Bir kesrin iki sayısının görevleri farklıdır, bu yüzden paydası büyük olan kesir büyük olmaz.

::: pitfall pit:cmp-bigger-numbers (Büyük sayılar büyük kesir yapmaz)
Eren, “5, 3'ten büyük olduğu için $\frac{2}{5}$, $\frac{2}{3}$'den büyüktür” diyor. Bu doğru değil. Beşte birler üçte birlerden küçüktür, bu yüzden 2 tane beşte bir, 2 tane üçte birden azdır: $\frac{2}{5} < \frac{2}{3}$. Pek çok yetişkin de aynı hatayı yapar. Emin olmadığınızda aynı uzunlukta iki şerit çizin.
:::

::: example ex:cmp-share-cake (Daha çok arkadaşla paylaşın)
Bir kek 6 çocuk arasında eşit olarak paylaşılıyor. Aynı büyüklükte başka bir kek 10 çocuk arasında eşit olarak paylaşılıyor. Hangi grupta her çocuk daha çok kek alır? İlk gruptaki her çocuk kekin $\frac{1}{6}$'ini alır. İkinci gruptaki her çocuk kekin $\frac{1}{10}$'ini alır. İkinci keki daha çok çocuk paylaşır, bu yüzden her dilim daha küçüktür: $\frac{1}{10} < \frac{1}{6}$. İlk gruptaki her çocuk daha çok alır.
:::

::: example ex:cmp-five-ninths (Dokuzda beş ve altıda beş)
$\frac{5}{9}$ ile $\frac{5}{6}$ kesirlerinden hangisi daha büyüktür? İkisinde de 5 parça var. Altıda birler dokuzda birlerden büyüktür. Demek ki $\frac{5}{6} > \frac{5}{9}$.
:::

## İki hızlı kural

Artık elinizde iki hızlı kural var.

- Paydalar aynıysa: payı büyük olan kesir daha büyüktür.
- Paylar aynıysa: paydası küçük olan kesir daha büyüktür.

Bir kuralı kullanmadan önce iki kesre bakın. Hangi sayı aynı? Öbür sayı için olan kural size cevabı söyler. $\frac{3}{4}$ ile $\frac{5}{7}$ örneğindeki gibi iki sayı da aynı değilse bu kurallar işe yaramaz. Sonraki kısımlar başka yollar veriyor.

::: check chk:cmp-same-number-of-parts
1. $\frac{1}{5}$ ile $\frac{1}{9}$ kesirlerinden hangisi daha büyüktür?
2. $\frac{4}{7}$ ile $\frac{4}{5}$ arasına $<$ ya da $>$ yazın.
3. Kim, “10, 4'ten büyük olduğu için $\frac{3}{10}$, $\frac{3}{4}$'ten büyüktür” diyor. Haklı mı?
:::
