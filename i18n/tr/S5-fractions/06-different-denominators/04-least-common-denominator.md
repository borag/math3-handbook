---
title: En küçük ortak payda
source: content/S5-fractions/06-different-denominators/04-least-common-denominator.md
source_hash: "cf6da54d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Paydaların çarpımı her zaman işe yarar. Ama küçük parçalar verebilir. $\frac{1}{4} + \frac{1}{6}$ toplamını ele alalım. Çarpım $4 \times 6 = 24$ olduğu için 24'te birlerle sayabiliriz: $\frac{6}{24} + \frac{4}{24} = \frac{10}{24}$. Bu doğrudur, ama 24'te birler küçüktür ve sayılar büyüktür. Hem dörtte birlere hem altıda birlere sığan daha büyük bir parça var mı? Bölüm 4'te böyle daha küçük bir ortak paydayla karşılaşmıştınız. Şimdi ona bir ad veriyoruz.

## Paydaların katları

Bir parça, paydası 4'ün katı olduğunda dörtte birlere sığar. Paydası 6'nın katı olduğunda altıda birlere sığar. Bu yüzden hem 4'ün hem 6'nın katı olan sayıları ararız. S4, Bölüm 8'de sayı doğrusu üzerinde sıçramalarla katları sıralamıştınız. @fig:common-multiples 4'lük ve 6'lık sıçramaları gösteriyor.

::: figure fig:common-multiples {fig=s5-common-multiples width=0.95}
0'dan 24'e bir sayı doğrusu. Doğrunun üstündeki 4'lük sıçramalar 4, 8, 12, 16, 20, 24'e iner. Doğrunun altındaki 6'lık sıçramalar 6, 12, 18, 24'e iner. İkisi de 12'ye ve 24'e iner.
:::

- 4'ün katları: 4, 8, **12**, 16, 20, **24**, ...
- 6'nın katları: 6, **12**, 18, **24**, ...

İki tür sıçrama da 12'ye ve 24'e iner. Buluştukları ilk yer 12'dir. Demek ki on ikide birler hem dörtte birlere hem altıda birlere sığar ve 12 bunu yapan en küçük sayıdır. 12'ye $\frac{1}{4}$ ile $\frac{1}{6}$'in **en küçük ortak payda**sı deriz. Bu, iki paydanın en küçük ortak katıdır.

::: definition def:common-least (En küçük ortak payda)
İki kesrin en küçük ortak paydası, her iki paydanın da katı olan en küçük sayıdır.
:::

Şimdi on ikide birlerle toplayalım. Dört tane dörtte bir 12 tane on ikide bir eder, yani her dörtte bir 3 tane on ikide birdir. Her altıda bir, 2 tane on ikide birdir. @fig:common-quarters-sixths bunu şeritlerle gösteriyor.

$$\frac{1}{4} + \frac{1}{6} = \frac{3}{12} + \frac{2}{12} = \frac{5}{12}$$

::: figure fig:common-quarters-sixths {fig=s5-common-quarters-sixths width=0.95}
Aynı uzunlukta üç şerit. Üstte: dörtte bir, yani 3 tane on ikide bir. Ortada: altıda bir, yani 2 tane on ikide bir. Altta: on ikide birlere bölünmüş bir şerit, 3'ü boyalı ve 2'si taralı, beş tane on ikide bir.
:::

Çarpımdan bulunan $\frac{10}{24}$ toplamı $\frac{5}{12}$ ile aynı miktardır: her on ikide biri 2 eşit parçaya bölerseniz 5 tane on ikide bir, 10 tane 24'te bir olur. İki cevap da doğrudur. En küçük ortak paydayla sayılar daha küçük olur ve sonda çoğu zaman sadeleştirmemiz gerekmez.

## Nasıl bulunur

1. Büyük paydayı alın.
2. Küçük paydanın katı mı? Evetse en küçük ortak payda odur.
3. Değilse büyük paydanın bir sonraki katını alın ve yeniden sorun.

Bu, iki listeyi yapmanın kısa yoludur. Yalnızca büyük sayının katlarını sıralar ve her birini denersiniz.

::: example ex:common-sixths-eighths (Altıda birler ve sekizde birler)
$\frac{5}{6} + \frac{3}{8}$ toplamını bulun. Büyük payda 8'dir. 8, 6'nın katı mı? Hayır. 16 mı? Hayır. 24 mü? Evet, $6 \times 4 = 24$. Demek ki en küçük ortak payda 24'tür. O hâlde $\frac{5}{6} = \frac{5 \times 4}{6 \times 4} = \frac{20}{24}$ ve $\frac{3}{8} = \frac{3 \times 3}{8 \times 3} = \frac{9}{24}$. Toplam $\frac{29}{24}$'dur ve 1'den büyüktür. Paydaların çarpımı 48'dir, yani 48'de birlerle sayılar iki kat büyük olurdu.
:::

::: example ex:common-three-nine (Biri diğerinin katı olduğunda)
$\frac{2}{3} + \frac{2}{9}$ toplamını bulun. Büyük payda 9, 3'ün katıdır. Bu yüzden @sec:rename-one kısmındaki gibi en küçük ortak payda 9'dur. $\frac{2}{3} = \frac{6}{9}$ ve toplam $\frac{8}{9}$'dir.
:::

::: example ex:common-no-shared (Çarpım en küçük olduğunda)
$\frac{1}{3} + \frac{1}{4}$ toplamını bulun. 4'ün katları: 4, 8, 12. 3'ün de katı olan ilk sayı 12'dir ve bu $3 \times 4$'tür. Yani burada en küçük ortak payda çarpımdır. $\frac{1}{3} + \frac{1}{4} = \frac{4}{12} + \frac{3}{12} = \frac{7}{12}$.
:::

::: pitfall pit:common-any-common (Her ortak payda doğru sonuç verir)
Bazı okurlar paydaların çarpımının yanlış cevap verdiğini sanır. Vermez. Her ortak payda doğru miktarı verir. En küçük olanı sayıları küçük tutar. Daha büyük bir payda kullanırsanız cevabı Bölüm 3'teki gibi sonda sadeleştirebilirsiniz.
:::

::: check chk:least-common-denominator
1. 6'nın ve 9'un ilk beş katını sıralayın. $\frac{1}{6}$ ile $\frac{1}{9}$'in en küçük ortak paydası kaçtır?
2. $\frac{1}{6} + \frac{2}{9}$ toplamını bulun.
3. $\frac{3}{10} + \frac{1}{4}$ toplamını en küçük ortak paydayla bulun.
:::
