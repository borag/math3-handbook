---
title: Üçün içinde kaç yarım var?
source: content/S5-fractions/10-dividing/01-how-many-halves.md
source_hash: "b43c9597"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayılarda $12 \div 3$, “12'nin içinde kaç tane 3 var?” demek olabilir. 12'nin içindeki 3'lük grupları sayarsınız ve 4 grup bulursunuz. Bir kesre bölmek için bu anlamı kullanırız.

## Sıçramaları sayın

3'ün içinde kaç yarım var? @fig:fdiv-halves-line içindeki resme bakın. 0'dan başlarız ve her seferinde $\frac{1}{2}$ sıçrarız. 3'e ulaşana kadar sıçramaları sayarız.

::: figure fig:fdiv-halves-line {fig=s5-div-halves-line width=0.95}
0'dan 3'e kadar $\frac{1}{2}$'lik sıçramalar. 6 sıçrama var.
:::

6 sıçrama var. Yani $3 \div \frac{1}{2} = 6$. Her bütünde 2 yarım vardır ve 3 bütün var, bu yüzden $3 \times 2 = 6$ yarım vardır.

## Parçaları sayın

2'nin içinde kaç üçte bir var? @fig:fdiv-thirds-strips içindeki resme bakın. Her biri üçte birlere bölünmüş iki bütünde 6 parça vardır. Yani $2 \div \frac{1}{3} = 6$.

::: figure fig:fdiv-thirds-strips {fig=s5-div-thirds-strips width=0.85}
Üçte birlere bölünmüş iki bütün. 2'nin içinde 6 tane üçte bir var.
:::

Her bütünde 3 tane üçte bir vardır. İki bütünde $2 \times 3 = 6$ tane üçte bir vardır.

::: proposition prop:fdiv-whole-by-unit (Bir birim kesre bölünen doğal sayı)
$b$ sıfırdan farklı olmak üzere, $n$ ve $b$ doğal sayıları için $n \div \frac{1}{b} = n \times b$ olur.
:::

::: proof (Neden işe yarar)
$n \div \frac{1}{b}$ işlemi, $n$'nin içinde büyüklüğü $\frac{1}{b}$ olan kaç parça bulunduğunu sorar. Bir bütün, @fig:fdiv-thirds-strips içinde olduğu gibi, büyüklüğü $\frac{1}{b}$ olan $b$ parçadır. Bu yüzden $n$ bütün, bu parçalardan $n \times b$ tanedir.
:::

::: example ex:fdiv-four-by-fifth (Meyve suyu bardakları)
Bir şişede 4 litre meyve suyu var. Bir bardak $\frac{1}{5}$ litre alıyor. Kim kaç bardak doldurabilir? Her litre 5 bardak doldurur. Yani 4 litre $4 \div \frac{1}{5} = 4 \times 5 = 20$ bardak doldurur.
:::

::: example ex:fdiv-ribbon-quarters (Kurdele parçaları)
Eren'in 6 m kurdelesi var. Kurdeleyi $\frac{1}{4}$ m'lik parçalara kesiyor. Kaç parça elde eder? 1 metrede 4 tane dörtte bir metre vardır, bu yüzden $6 \div \frac{1}{4} = 6 \times 4 = 24$ parça elde eder.
:::

## Bir bölme daha büyük bir sayı verebilir

Doğal sayılarda $12 \div 3$, 12'den küçüktür. Ama $3 \div \frac{1}{2}$, 3'ten büyüktür. Neden? 1'den küçük bir sayıya böldüğümüzde küçük parçaları sayarız ve bir bütünün içine çok sayıda küçük parça sığar. Parçalar ne kadar küçükse, onlardan o kadar çok olur.

::: pitfall pit:fdiv-half-not-two (Yarıma bölmek 2'ye bölmek değildir)
Bazı okurlar $3 \div \frac{1}{2} = 1\frac{1}{2}$ yazar. Bu, $3 \div 2$ işlemidir, yani 3'ün yarısıdır. “$\frac{1}{2}$'e bölün” ifadesi, 3'ün içinde kaç yarım olduğunu sorar. “2'ye bölün” ifadesi ise 2 eşit paydan her birinin ne kadar olduğunu sorar. Bunlar farklı sorulardır.
:::

::: check chk:fdiv-how-many
1. 2'nin içinde kaç tane dörtte bir var? Bir sayı doğrusu çizin.
2. $5 \div \frac{1}{3}$ bölümünü bulun.
3. $6 \div \frac{1}{2}$ ile $6 \div 2$ işlemlerinden hangisi daha büyüktür? Neden?
:::
