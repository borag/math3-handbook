---
title: Binde birler
source: content/S6-decimals-and-percent/02-decimal-places/01-thousandths.md
source_hash: "5a453008"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de bir bütünü 10 eşit parçaya böldünüz: onda birler. Sonra her onda biri 10 eşit parçaya böldünüz: yüzde birler. Böyle devam edebiliriz: her yüzde biri 10 eşit parçaya bölün.

## Sayı doğrusuna daha yakından bakış

@fig:dpl-zoom içindeki resme bakın. Üstteki doğru 0'dan 1'e onda birlerle ilerler. 0.3 ile 0.4 arasındaki parça boyalıdır. Ortadaki doğru bu parçayı büyütür, böylece daha fazlasını görebiliriz. Bu parça 10 tane yüzde bire bölünmüştür: 0.31, 0.32 diye 0.39'a kadar gider. Sonra 0.34 ile 0.35 arasındaki parça alttaki doğruda yeniden büyütülür. O da 10 eşit parçaya bölünmüştür.

::: figure fig:dpl-zoom {fig=s6-dpl-zoom width=1}
Üç sayı doğrusu. Üstteki doğru 0'dan 1'e onda birlerle ilerler. Ortadaki doğru 0.3 ile 0.4 arasındaki parçayı büyütür ve yüzde birlere böler. Alttaki doğru 0.34 ile 0.35 arasındaki parçayı büyütür ve binde birlere böler. Nokta 0.347 üzerindedir.
:::

Bir yüzde biri 10 eşit parçaya böldüğümüzde her parça bir **binde bir**dir. Binde bir, bir bütünün $\frac{1}{1000}$'idir, çünkü 100 tane yüzde bir, bir bütün eder ve her birinde 10 tane binde bir vardır: $100 \times 10 = 1000$. Binde biri 0.001 diye yazarız. 1, noktadan sonraki üçüncü basamaktadır.

Alttaki doğrudaki nokta 0.34'ten sonra 7 adım ileridedir. Her adım bir binde birdir, bu yüzden nokta 0.347 üzerindedir. Bunu “sıfır tam binde üç yüz kırk yedi” ya da “sıfır nokta üç dört yedi” diye okuruz. İlk okunuş, sayının ne olduğunu söyler: 347 tane binde bir ya da $\frac{347}{1000}$.

## Bloklarla binde birler

Onluk taban bloklarını S2'den biliyorsunuz: küçük küp 1, çubuk 10, plaka 100 ve büyük küp 1000'dir. Şimdi büyük küp bir bütün olsun. @fig:dpl-blocks içindeki resme bakın.

::: figure fig:dpl-blocks {fig=s6-dpl-blocks width=0.95}
Büyük küpün bir bütün olduğu onluk taban blokları. Plaka onda bir, çubuk yüzde bir ve küçük küp binde birdir.
:::

- Büyük küp 10 plakaya bölünür, bu yüzden bir plaka 0.1'dir.
- Bir plaka 10 çubuğa bölünür, bu yüzden bir çubuk 0.01'dir.
- Bir çubuk 10 küçük küpe bölünür, bu yüzden bir küçük küp 0.001'dir.

Büyük küpte 1000 küçük küp vardır, bu yüzden bir küçük küp büyük küpün binde biridir.

::: proposition prop:dpl-ten-of-each (Bir basamağın on tanesi sonraki basamağın bir tanesini oluşturur)
10 tane binde bir, 1 tane yüzde bir eder. 10 tane yüzde bir, 1 tane onda bir eder. 10 tane onda bir, 1 bütün eder.
$$10 \times 0.001 = 0.01, \qquad 10 \times 0.01 = 0.1, \qquad 10 \times 0.1 = 1.$$
:::

::: proof (Neden işe yarar)
Bir sonraki daha küçük parçayı elde etmek için her parça 10 eşit parçaya bölünür. @fig:dpl-blocks içinde 10 küçük küp bir çubuğu, 10 çubuk bir plakayı ve 10 plaka büyük küpü doldurur. Kesirlerle: $10 \times \frac{1}{1000} = \frac{10}{1000} = \frac{1}{100}$, çünkü payı ve paydayı 10'a bölebiliriz (S5, Bölüm 3). Öbür iki eşitlik de aynı biçimde gösterilir.
:::

Demek ki 1 bütün, 10 tane onda bir ya da 100 tane yüzde bir ya da 1000 tane binde birdir. Bir yüzde bir, 10 tane binde birdir. Bir onda bir, 100 tane binde birdir.

::: example ex:dpl-read-thousandths (Bir ondalık gösterimi binde birlerle okuyun)
0.064'ü kesir olarak yazın ve okunuşunu yazın. 6, yüzde birler basamağında, 4 ise binde birler basamağındadır. 6 tane yüzde bir, 60 tane binde bir eder, bu yüzden 0.064, 64 tane binde bir ya da $\frac{64}{1000}$'tür. Okunuşu: “sıfır tam binde altmış dört” ya da “sıfır nokta sıfır altı dört”.
:::

::: example ex:dpl-measure-mm (Bir metrenin binde biri)
Bir metrede 1000 milimetre vardır, bu yüzden 1 mm bir metrenin binde biridir. Bir böceğin uzunluğu 23 mm. Metre cinsinden böcek $\frac{23}{1000}$ m, yani 0.023 m uzunluğundadır. Bölüm 8 metre ve milimetre hakkında size daha fazlasını anlatır.
:::

::: pitfall pit:dpl-thousandth-bigger (Binde bir, yüzde birden fazla değildir)
“Binde bir” sözcüğünde büyük bir sayı vardır. Ama binde bir küçük bir parçadır: 10'a bölünmüş bir yüzde bir. Sayı doğrusunda 0.001, 0'a 0.01'den çok daha yakındır. S5, Bölüm 4'teki gibi, bir bütünü ne kadar çok parçaya bölersek her parça o kadar küçük olur.
:::

::: check chk:dpl-thousandths
1. Bir onda birde kaç binde bir vardır? Bir bütünde kaç tane vardır?
2. 0.209'u kesir olarak yazın ve okuyun.
3. Eren, “binde bir” sözcüğü “yüzde bir” sözcüğünden daha büyük olduğu için 0.005'in 0.05'ten fazla olduğunu söylüyor. Haklı mı? Nedenini söyleyin.
:::
