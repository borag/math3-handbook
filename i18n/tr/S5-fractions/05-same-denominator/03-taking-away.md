---
title: Çıkarmak
source: content/S5-fractions/05-same-denominator/03-taking-away.md
source_hash: "88bc8c68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in 8 eşit parçalı bir çikolatası var. Bir parça zaten yenmiş, bu yüzden çikolatanın $\frac{7}{8}$'si kalmış. Kim 3 parça daha yiyor. Şimdi çikolatanın ne kadarı kaldı? @fig:same-take-away içindeki resme bakın.

::: figure fig:same-take-away {fig=s5-same-take-away width=0.95}
8 eşit parçalı bir çikolata. Kalan 7 parçadan Kim 3'ünü yiyor (taralı), 4 parça kalıyor (boyalı). Beyaz parça daha önce yenmişti.
:::

Kim'in 7 tane sekizde biri vardı ve 3 tane sekizde bir yiyor. 7 tane sekizde birden 3 tane sekizde bir çıkarınca 4 tane sekizde bir kalır. Şöyle yazarız:
$$\frac{7}{8} - \frac{3}{8} = \frac{4}{8}.$$
Kalan parçaların büyüklüğü değişmez. Her biri çikolatanın sekizde biridir. Bu yüzden toplarken olduğu gibi payda 8 olarak kalır.

::: proposition prop:same-subtract (Paydaları eşit kesirleri çıkarmak)
Paydaları eşit olan bir kesirden daha küçük bir kesri çıkarmak için payları çıkarın ve paydayı aynen yazın. Örneğin $\frac{7}{8} - \frac{3}{8} = \frac{7 - 3}{8} = \frac{4}{8}$.
:::

::: proof (Neden işe yarar)
@fig:same-take-away içindeki resme bakın. Her parça çikolatanın $\frac{1}{8}$'idir. $\frac{7}{8}$, bu parçalardan 7 tanesidir. Bunların 3 tanesini çıkarırız, böylece $7 - 3 = 4$ parça kalır. Parçaları çıkarmak, kalan parçaların büyüklüğünü değiştirmez. Yani sekizde bir büyüklüğünde 4 parça kalır ve bu $\frac{4}{8}$'tür.
:::

## Sayı doğrusunda geriye sıçramalar

Sayı doğrusunda çıkarmak için sola doğru sıçrarız. $\frac{7}{8}$'den başlayın ve @fig:same-hop-back içindeki gibi sola doğru $\frac{1}{8}$'lik 3 sıçrama yapın. Sıçramalar $\frac{4}{8}$'te biter.

::: figure fig:same-hop-back {fig=s5-same-hop-back width=0.95}
0'dan 1'e kadar sekizde birlere bölünmüş sayı doğrusu. $\frac{7}{8}$ noktasından sola doğru $\frac{1}{8}$'lik üç sıçrama $\frac{4}{8}$'te biter.
:::

Sözle de geriye doğru sayabiliriz: “sekizde yedi, sonra sekizde altı, sekizde beş, sekizde dört”.

## Aralarında ne kadar fark var?

Bir çıkarma, iki kesrin birbirinden ne kadar uzak olduğunu da söyler. Sekizde birlere bölünmüş sayı doğrusunda $\frac{3}{8}$ ile $\frac{7}{8}$ arasında 4 adım vardır. Yani $\frac{7}{8}$, $\frac{3}{8}$'ten $\frac{4}{8}$ fazladır ve $\frac{7}{8} - \frac{3}{8} = \frac{4}{8}$.

::: example ex:same-ribbon (Bir parça kurdele)
Canan'ın $\frac{9}{10}$ m kurdelesi var. Bir hediye için $\frac{6}{10}$ m kullanıyor. Ne kadar kurdele kaldı? İki uzunluk da metrenin onda birleriyle verilmiştir, bu yüzden payları çıkarırız: $9 - 6 = 3$. Geriye $\frac{3}{10}$ m kurdele kalır.
:::

::: example ex:same-check-by-adding (Toplayarak kontrol edin)
$\frac{11}{12} - \frac{4}{12} = \frac{7}{12}$ doğru mu? Geri toplayın: $\frac{7}{12} + \frac{4}{12} = \frac{11}{12}$. Evet. Doğal sayılarda olduğu gibi, çıkarma işlemini toplama yaparak kontrol edebilirsiniz.
:::

::: example ex:same-nothing-left (Hiçbir şey kalmadı)
$\frac{5}{6} - \frac{5}{6} = \frac{0}{6}$. Sıfır parça kalır ve $\frac{0}{6}$, sıfır sayısıdır.
:::

::: pitfall pit:same-subtract-denominators (Paydaları çıkarmayın)
$\frac{7}{8} - \frac{3}{8}$ ifadesi $\frac{4}{0}$ değildir. Paydadan hiçbir zaman parça çıkarmayız. Payda yalnızca parçaların büyüklüğünü adlandırır. Payları çıkarın ve paydayı aynen yazın.
:::

::: check chk:same-taking-away
1. $\frac{8}{9} - \frac{5}{9}$ işlemini yapın.
2. Altıda birlere bölünmüş bir sayı doğrusunda $\frac{5}{6}$'ten başlayın ve sola doğru 4 tane altıda bir sıçrayın. Nerede bitirirsiniz?
3. $\frac{9}{11}$, $\frac{2}{11}$'den ne kadar fazladır?
:::
