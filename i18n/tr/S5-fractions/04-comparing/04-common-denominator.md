---
title: Parçaları yeniden kesin
source: content/S5-fractions/04-comparing/04-common-denominator.md
source_hash: "7597c95a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hızlı yollar her ikili için işe yaramaz. $\frac{3}{4}$ ile $\frac{5}{7}$ kesirlerine yeniden bakın. Payları farklı, paydaları da farklı. İkisi de yarıdan fazla. İkisi de 1'den az. Eksik parçalar olan $\frac{1}{4}$ ve $\frac{2}{7}$ ise ikisi birden tek parça değil. Her ikili için işe yarayan bir yola ihtiyacımız var.

## Aynı miktar, daha küçük parçalarla

Fikir şudur: parçaları yeniden kesip daha küçük eşit parçalar elde ederiz. @fig:cmp-cut-strip içindeki resme bakın. Üstteki şerit $\frac{2}{3}$ kesrini gösteriyor. Alttaki şeritte her üçte birlik parçayı 2 eşit parçaya kestik. Şimdi şeritte 6 eşit parça var ve bunların 4'ü boyalı.

::: figure fig:cmp-cut-strip {fig=s5-cmp-cut-strip width=0.95}
Üstteki şerit $\frac{2}{3}$ kesrini gösterir. Alttaki şeritte her üçte bir 2 eşit parçaya kesilmiştir, bu yüzden şerit $\frac{4}{6}$ kesrini gösterir. Boyalı kısmın uzunluğu aynıdır.
:::

Şeritten hiçbir şey eklemedik ya da çıkarmadık. Boyalı kısmın uzunluğu aynı. Yalnızca parçaların adları değişti. Demek ki $\frac{2}{3}$ ile $\frac{4}{6}$ aynı miktardır: $\frac{2}{3} = \frac{4}{6}$. Her parçayı 2'ye kestiğimizde bütün parçaların sayısı iki katına çıkar, boyalı parçaların sayısı da iki katına çıkar. Bölüm 3'te aynı miktarı gösteren kesirler hakkında daha fazlasını öğreneceksiniz.

## Üçte iki ile dörtte üçü karşılaştırın

Şimdi $\frac{2}{3}$ ile $\frac{3}{4}$ kesirlerini karşılaştıralım. İki kesrin de parçalarının aynı büyüklükte olmasını istiyoruz.

- Her üçte biri 4 eşit parçaya kesin. O zaman bütünde $3 \times 4 = 12$ parça olur ve 2 tane üçte bir, $2 \times 4 = 8$ parça olur. Yani $\frac{2}{3} = \frac{8}{12}$.
- Her dörtte biri 3 eşit parçaya kesin. O zaman bütünde $4 \times 3 = 12$ parça olur ve 3 tane dörtte bir, $3 \times 3 = 9$ parça olur. Yani $\frac{3}{4} = \frac{9}{12}$.

Şimdi iki kesir de on ikide birlerle yazılmıştır ve payları karşılaştırırız: $\frac{8}{12} < \frac{9}{12}$. Yani $\frac{2}{3} < \frac{3}{4}$.

İki kesrin de sahip olabileceği bir paydaya **ortak payda** denir. Burada 12, $\frac{2}{3}$ ile $\frac{3}{4}$ kesirlerinin ortak paydasıdır. “Ortak” sözcüğü “paylaşılan” demektir. Bir ortak payda, iki paydanın bir ortak katıdır: 12, hem 3'ün hem 4'ün katıdır.

## İki sürahi

Şimdi sürahilerle ilgili soruyu cevaplayabiliriz. $\frac{3}{4}$ ile $\frac{5}{7}$ kesirlerini karşılaştırın. 4 ile 7'nin bir ortak katı $4 \times 7 = 28$'dir. @fig:cmp-cut-again içindeki resme bakın. Her kare 4 sütuna ve 7 satıra, yani 28 eşit küçük dikdörtgene kesilmiştir.

::: figure fig:cmp-cut-again {fig=s5-cmp-cut-again width=0.9}
Aynı büyüklükte iki kare. Her biri 28 eşit küçük dikdörtgene kesilmiştir. (a) 4 sütunun 3'ü boyalıdır: 21 küçük dikdörtgen. (b) 7 satırın 5'i boyalıdır: 20 küçük dikdörtgen.
:::

- \(a) şeklinde 4 sütunun 3'ü boyalıdır. Bu $\frac{3}{4}$ kesridir. Her sütunda 7 küçük dikdörtgen vardır, bu yüzden boyalı kısım $3 \times 7 = 21$ küçük dikdörtgendir: $\frac{3}{4} = \frac{21}{28}$.
- \(b) şeklinde 7 satırın 5'i boyalıdır. Bu $\frac{5}{7}$ kesridir. Her satırda 4 küçük dikdörtgen vardır, bu yüzden boyalı kısım $5 \times 4 = 20$ küçük dikdörtgendir: $\frac{5}{7} = \frac{20}{28}$.

21, 20'den büyüktür. Yani $\frac{3}{4} > \frac{5}{7}$. A sürahisinde daha çok meyve suyu var. Fark bir küçük dikdörtgendir, yani bir sürahinin $\frac{1}{28}$ kadarıdır. Göz bunu bu yüzden göremedi. Kim'in “büyük sayılar, büyük kesir” fikri yanlış cevap verdi.

::: proposition prop:cmp-common-denominator (Her ikili karşılaştırılabilir)
İki kesri karşılaştırmak için paydalarını eşitleyin. İki paydanın çarpımı her zaman bir ortak paydadır. O zaman payı daha büyük olan kesir daha büyük kesirdir.
:::

::: proof (Neden işe yarar)
@fig:cmp-cut-again içindeki kareyi alın. Birinci payda için sütunlara, ikinci payda için satırlara kesin. Bütün küçük dikdörtgenler aynı büyüklüktedir ve sayıları paydaların çarpımıdır. Her kesir artık küçük dikdörtgenlerin bir kısmını, yarım dikdörtgen kalmadan kaplar. Böylece iki kesir de aynı küçük parçanın sayılarıdır ve @sec:same-size-parts kısmında yaptığımız gibi sayıları karşılaştırırız.
:::

## Daha küçük bir ortak payda

Paydaların çarpımı her zaman işe yarar ama bazen daha küçük bir sayı da işe yarar. $\frac{5}{6}$ ile $\frac{3}{4}$ kesirlerini karşılaştırmak için çarpım 24'tür. Ama 12 de hem 6'nın hem 4'ün katıdır ve daha küçüktür.

::: example ex:cmp-twelfths (Altıda beş ile dörtte üç)
$\frac{5}{6}$ ile $\frac{3}{4}$ kesirlerini karşılaştırın. 6'nın katları 6, 12, 18, 24'tür. 4'ün katları 4, 8, 12, 16'dır. İlk ortak kat 12'dir. Her altıda biri 2 parçaya kesin: $\frac{5}{6} = \frac{10}{12}$. Her dörtte biri 3 parçaya kesin: $\frac{3}{4} = \frac{9}{12}$. Yani $\frac{5}{6} > \frac{3}{4}$ ve fark $\frac{1}{12}$'dir.
:::

::: example ex:cmp-one-is-multiple (Bir payda ötekinin katıdır)
$\frac{3}{5}$ ile $\frac{7}{10}$ kesirlerini karşılaştırın. 10, 5'in katıdır, bu yüzden 10 bir ortak paydadır. Yalnızca birinci kesri değiştirin: her beşte biri 2 parçaya kesin, $\frac{3}{5} = \frac{6}{10}$. O zaman $\frac{6}{10} < \frac{7}{10}$ olur, yani $\frac{3}{5} < \frac{7}{10}$.
:::

::: pitfall pit:cmp-change-both (Payı da değiştirin)
Paydayı değiştirdiğinizde payı da aynı biçimde değiştirin. Her parça 3'e kesilirse bütün parçaların sayısı da, aldığınız parçaların sayısı da 3 katına çıkar. $\frac{3}{4}$ kesri $\frac{3}{12}$ değildir. $\frac{9}{12}$ kesridir.
:::

::: check chk:cmp-common-denominator
1. $\frac{1}{3}$ ile $\frac{2}{5}$ kesirlerini paydaları 15 olacak biçimde genişletin. Hangi kesir daha büyüktür?
2. $\frac{3}{8}$ ile $\frac{5}{12}$ kesirlerinin en küçük ortak paydasını bulun.
3. $\frac{4}{9}$ ile $\frac{1}{3}$ kesirlerinden hangisi daha büyüktür?
:::
