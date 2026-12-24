---
title: Bir sayının üç adı
source: content/S6-decimals-and-percent/09-out-of-a-hundred/02-pcent-three-names.md
source_hash: "a8c6f86e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzde, bir kesir ve bir ondalık gösterim aynı sayıyı adlandırabilir. Bu kısımda her addan diğerlerine geçmeyi öğreneceksiniz.

## Yüzde, kesir ve ondalık gösterim

Yüzde, yüzde birleri sayar. Yani %7, $\frac{7}{100}$ demektir; %64 ise $\frac{64}{100}$ demektir. Bölüm 1'den yüzde birleri ondalık gösterimle nasıl yazacağınızı biliyorsunuz: $\frac{7}{100} = 0.07$ ve $\frac{64}{100} = 0.64$.

::: proposition prop:pcent-three-names (Üç ad)
Bir $p$ doğal sayısı için $\%p$ yüzdesi $\frac{p}{100}$ kesridir:
$$p\,\% = \frac{p}{100}.$$
Buna göre $a$ tane onda bir ve $b$ tane yüzde bir içeren bir ondalık gösterim yüzde $10 \times a + b$ eder. Örneğin $0.64 = \%64$, $0.07 = \%7$ ve $0.4 = \%40$.
:::

::: proof (Neden işe yarar)
% işareti yüzde bir demektir, bu yüzden $\%p$ değeri $p$ tane yüzde birdir, yani $\frac{p}{100}$. @prop:tenth-ten-hundredths gereğince, $a$ tane onda bir ve $b$ tane yüzde bir içeren bir ondalık gösterim $10 \times a + b$ tane yüzde birdir. Bu da yüzde $10 \times a + b$ eder. 0.4 için 4 tane onda bir ve 0 tane yüzde bir vardır, yani $10 \times 4 + 0 = 40$ tane yüzde birdir, bu da %40 eder.
:::

Bir ondalık gösterimi yüzde olarak yazmak için yüzde birlerini sayın. Bir yüzdeyi ondalık gösterim olarak yazmak için yüzde birleri ondalık noktadan sonra yazın. @fig:pcent-three-names üç adı tek bir sayı doğrusu üzerinde gösteriyor.

::: figure fig:pcent-three-names {fig=s6-pcent-three-names width=0.95}
0'dan 1'e bir sayı doğrusu. Doğrunun üstünde 0, $\frac{1}{4}$, $\frac{1}{2}$, $\frac{3}{4}$ ve 1 kesirleri var. Doğrunun altında aynı sayılar ondalık gösterim ve yüzde olarak yazılmış.
:::

::: example ex:pcent-to-decimal (Yüzdeden ondalık gösterime)
%9, %90 ve %99 değerlerini ondalık gösterimle yazın.

*Cevap.* %9, 9 tane yüzde birdir, yani 0.09. %90, 90 tane yüzde birdir, bu da 9 tane onda birdir, yani 0.90 ya da 0.9. %99, 99 tane yüzde birdir, yani 0.99.
:::

::: pitfall pit:pcent-eight (%8 değeri 0.8 değildir)
Canan %8 değerini 0.8 diye yazıyor. Ama 0.8, 8 tane onda birdir; bu da 80 tane yüzde bir, yani %80 eder. %8 sayısı 8 tane yüzde birdir, bu yüzden 8 rakamı yüzde birler basamağına yazılmalıdır: %8 = 0.08. Aynı şekilde 0.4, %40'tır, %4 değil. Emin değilseniz sayıyı yüzlük bir karede boyayın: %8, 8 hücredir; 0.8 ise 8 sütundur.
:::

## Temel yüzdeler

Bazı kesirler o kadar sık kullanılır ki yüzdelerini aklınızda tutmak işe yarar. Bunlar temel yüzdelerdir. Bir kesrin yüzdesini bulmak için paydası 100 olan bir denk kesir bulun (S5, Bölüm 3):
$$\frac{1}{2} = \frac{50}{100} = 50\,\%, \qquad \frac{1}{4} = \frac{25}{100} = 25\,\%, \qquad \frac{3}{4} = \frac{75}{100} = 75\,\%,$$
$$\frac{1}{5} = \frac{20}{100} = 20\,\%, \qquad \frac{1}{10} = \frac{10}{100} = 10\,\%.$$
$\frac{1}{2}$, $\frac{1}{4}$ ve $\frac{3}{4}$ kesirlerini @fig:pcent-three-names içindeki sayı doğrusunda görmüştünüz. Yüzlük bir kare beşte birleri iyi gösterir. @fig:pcent-fifths içindeki resme bakın.

::: figure fig:pcent-fifths {fig=s6-pcent-fifths width=0.8}
Yirmişer hücreden oluşan 5 eşit banda bölünmüş yüzlük bir kare. Üç bant boyalı. Bu, karenin $\frac{3}{5}$'üdür: 60 hücre, yani %60.
:::

Her bant karenin $\frac{1}{5}$'idir ve 20 hücresi vardır, bu yüzden $\frac{1}{5} = \%20$. Üç bant $3 \times 20 = 60$ hücredir, bu yüzden $\frac{3}{5} = \%60$. Aynı şekilde her onda bir %10'dur, bu yüzden $\frac{3}{10} = \%30$ ve $\frac{7}{10} = \%70$.

::: example ex:pcent-from-fraction (Kesirden yüzdeye)
$\frac{2}{5}$, $\frac{9}{20}$ ve $\frac{1}{25}$ kesirlerini yüzde olarak yazın.

*Cevap.* Payı ve paydayı çarparak paydayı 100 yapın:
$$\frac{2}{5} = \frac{2 \times 20}{5 \times 20} = \frac{40}{100} = 40\,\%, \qquad \frac{9}{20} = \frac{9 \times 5}{20 \times 5} = \frac{45}{100} = 45\,\%,$$
$$\frac{1}{25} = \frac{1 \times 4}{25 \times 4} = \frac{4}{100} = 4\,\%.$$
:::

## Yüzdeden kesre

Bir yüzdeyi kesir olarak yazmak için onu yüzde birler olarak yazın, sonra kesri en sade biçime getirin.

::: example ex:pcent-to-fraction (Yüzdeden kesre)
%35 ve %80 değerlerini en sade biçimde kesir olarak yazın.

*Cevap.* $\%35 = \frac{35}{100}$. 35 de 100 de 5'in katıdır, bu yüzden $\frac{35}{100} = \frac{7}{20}$. Sonra $\%80 = \frac{80}{100}$. 80 de 100 de 20'nin katıdır, bu yüzden $\frac{80}{100} = \frac{4}{5}$.
:::

Okul bahçesinde domatesler bahçenin %35'ini kaplıyor, bu da bahçenin $\frac{7}{20}$'sidir. Her 20 parselin 7'sinde domates var.

::: check chk:pcent-three-names
1. %3, %30 ve %33 değerlerini ondalık gösterimle yazın.
2. 0.6, 0.06 ve 0.65 sayılarını yüzde olarak yazın.
3. $\frac{3}{4}$ ve $\frac{4}{5}$ kesirlerini yüzde olarak, %25 ve %70 değerlerini en sade biçimde kesir olarak yazın.
:::
