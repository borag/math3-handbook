---
title: Bire geçmek
source: content/S5-fractions/05-same-denominator/04-past-one.md
source_hash: "d96a30b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan ile Eren bir piknik için aynı büyüklükte iki küçük kek yapıyor. Her kek 8 eşit dilime kesiliyor. Canan 5 dilim, Eren 6 dilim yiyor. İkisi birlikte ne kadar kek yer?

Canan bir kekin $\frac{5}{8}$ kadarını, Eren bir kekin $\frac{6}{8}$ kadarını yer. Daha önce olduğu gibi toplarız:
$$\frac{5}{8} + \frac{6}{8} = \frac{11}{8}.$$
Ama bir kekte yalnızca 8 dilim var. 11 dilim, bir bütün keki ve ikinci kekin 3 dilimini doldurur. @fig:same-past-one içindeki resme bakın.

::: figure fig:same-past-one {fig=s5-same-past-one width=0.95}
Aynı büyüklükte iki kek, şerit olarak, her biri 8 eşit dilimde. 5 dilim boyalı, 6 dilim taralı. Bunlar birinci keki ve ikinci kekin 3 dilimini doldurur.
:::

Demek ki $\frac{11}{8}$, bir bütün ve ek olarak $\frac{3}{8}$'tür. Şöyle yazabiliriz:
$$\frac{11}{8} = \frac{8}{8} + \frac{3}{8} = 1 + \frac{3}{8}.$$
@sec:joining-parts kısmındaki kural, toplam 1'den büyük olduğunda da işler. Pay paydadan büyük olabilir. O zaman kesir 1'den büyüktür. Bölüm 7'de “1 ve $\frac{3}{8}$” ifadesini yazmanın kısa bir yolunu öğreneceksiniz.

## Sayı doğrusunda

@fig:same-past-one-line aynı toplamı, 0'dan 2'ye kadar sekizde birlere bölünmüş bir sayı doğrusunda gösteriyor. İlk sıçrama 0'dan $\frac{5}{8}$'e gider. İkinci sıçrama 6 tane sekizde bir uzunluğundadır ve $\frac{8}{8}$ olan 1'i geçer. $\frac{11}{8}$'de biter, yani 1 ile 2 arasında.

::: figure fig:same-past-one-line {fig=s5-same-past-one-line width=0.95}
0'dan 2'ye kadar sekizde birlere bölünmüş sayı doğrusu. 0'dan $\frac{5}{8}$ uzunluğunda bir sıçrama, sonra 1'i geçip $\frac{11}{8}$'de biten $\frac{6}{8}$ uzunluğunda bir sıçrama.
:::

Doğal sayı kısmını ve artan parçayı bulmak için önce 1'e kadar olan adımları sayın. $\frac{5}{8}$'ten 3 adım $\frac{8}{8} = 1$'e ulaşır. Sıçramada 6 adım var, yani 1'den sonra 3 adım kalır. Sıçrama 1 ve $\frac{3}{8}$ noktasında biter.

::: example ex:same-thirds-past-one (Üçte birler)
$\frac{2}{3} + \frac{2}{3} = \frac{4}{3}$. Üç tane üçte bir bir bütün eder, bu yüzden $\frac{4}{3} = 1 + \frac{1}{3}$.
:::

::: example ex:same-to-two (Tam iki)
$\frac{7}{5} + \frac{3}{5} = \frac{10}{5}$. Beş tane beşte bir 1 eder, bu yüzden on tane beşte bir 2 eder. Toplam 2'dir.
:::

## 1'den çıkarmak

Kim, 8 dilime kesilmiş bütün bir pizza alıyor. Ailesi 3 dilim yiyor. Ne kadar kaldı? Burada bir doğal sayıdan çıkarırız: $1 - \frac{3}{8}$. Püf noktası 1'i bir kesir olarak yazmaktır. Bir bütün pizza 8 dilimdir, bu yüzden $1 = \frac{8}{8}$. @fig:same-one-minus içindeki resme bakın.

::: figure fig:same-one-minus {fig=s5-same-one-minus width=0.95}
Bir bütün olan ve 8 eşit parçaya kesilmiş bir şerit. 3 parça çıkarılıyor (taralı), 5 parça kalıyor (boyalı): $1 = \frac{8}{8}$ ve $\frac{8}{8} - \frac{3}{8} = \frac{5}{8}$.
:::

Şimdi iki kesir de sekizde birlerle yazılmıştır:
$$1 - \frac{3}{8} = \frac{8}{8} - \frac{3}{8} = \frac{5}{8}.$$
Demek ki pizzanın $\frac{5}{8}$ kadarı kaldı. Bu, Bölüm 4'teki eksik parçanın öbür yönden görünüşüdür: bütünden $\frac{3}{8}$ eksikse $\frac{5}{8}$ kalır.

::: proposition prop:same-one-minus (Bir kesri 1'den çıkarmak)
Paydası $n$ olan ve payı $n$'den büyük olmayan bir kesir için, payı $n$'den çıkarın ve paydayı koruyun. Örneğin $1 - \frac{3}{8} = \frac{8 - 3}{8} = \frac{5}{8}$.
:::

::: proof (Neden işe yarar)
$n$ eşit parçaya kesilmiş bir bütün $n$ parçadır, bu yüzden $1 = \frac{n}{n}$. @fig:same-one-minus içinde $n = 8$ ve bütün şerit $\frac{8}{8}$'dir. Şimdi iki sayı da paydaları eşit kesirlerdir ve @sec:taking-away kısmındaki kural $\frac{8}{8} - \frac{3}{8} = \frac{5}{8}$ sonucunu verir.
:::

::: example ex:same-from-two (2'den çıkarmak)
$2 - \frac{1}{4}$: iki bütün 8 tane dörtte birdir, bu yüzden $2 = \frac{8}{4}$. O zaman $\frac{8}{4} - \frac{1}{4} = \frac{7}{4}$ olur, bu da $1 + \frac{3}{4}$'tür.
:::

::: pitfall pit:same-one-is-not-one-part (1 bir parça değildir)
$1 - \frac{3}{8}$, $\frac{1 - 3}{8}$ değildir. 1 sayısı bir bütündür, yani 8 tane sekizde birdir, bir tane sekizde bir değil. Önce 1'i $\frac{8}{8}$ olarak yazın.
:::

::: check chk:same-past-one
1. $\frac{4}{5} + \frac{3}{5}$ toplamını bulun. Toplam 1'den büyük mü? Ne kadar büyük?
2. $1 - \frac{2}{9}$ çıkarmasını yapın.
3. 1'i altıda birlerle bir kesir olarak yazın, 2'yi de altıda birlerle bir kesir olarak yazın.
:::
