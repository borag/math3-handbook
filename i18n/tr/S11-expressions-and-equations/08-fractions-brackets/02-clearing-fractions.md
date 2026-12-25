---
title: Paydalardan kurtulma
source: content/S11-expressions-and-equations/08-fractions-brackets/02-clearing-fractions.md
source_hash: "940306fa"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir sayının üçte biri ile dörtte biri 7 eder. Sayı kaçtır? Denklem $\frac{x}{3} + \frac{x}{4} = 7$ olur. @fig:fra-bar-thirds bunu bir [[bar-model|şerit modeli]] olarak gösteriyor. $x$ şeridini 12 eşit parçaya bölün, çünkü 12, 3'ün ve 4'ün bir katıdır. Şeridin üçte biri 4 parça, dörtte biri 3 parçadır. Birlikte 7 parça ederler ve bunlar 7'ye eşit olduğundan her parça 1'dir. Sayı 12'dir.

::: figure fig:fra-bar-thirds {fig=s11-fra-bar-thirds width=0.8}
12 eşit parçaya bölünmüş $x$ şeridi. Kalın çizgiler onu üç eşit parçaya böler. Üçte bir 4 parça, dörtte bir 3 parçadır; bu yüzden $\frac{x}{3} + \frac{x}{4}$, 7 parçadır. Bu 7 parça 7'ye eşittir, yani bir parça 1'dir ve $x = 12$ olur.
:::

Şeridin parçalarının büyüklüğü $\frac{x}{12}$'dir. On ikide birlik parçalarla saymak, 12 ile çarpmakla aynı şeydir. Bunu denklemle yapın: her iki tarafı 12 ile çarpın. Her kesir, @fig:fra-times12 içinde gösterildiği gibi, $x$'in doğal sayı katına dönüşür.

::: figure fig:fra-times12 {fig=s11-fra-times12 width=0.6}
$\frac{x}{3} + \frac{x}{4} = 7$ denkleminin her terimini 12 ile çarpın. O zaman $12 \cdot \frac{x}{3} = 4x$, $12 \cdot \frac{x}{4} = 3x$ ve $12 \cdot 7 = 84$ olur. Yeni denklemde kesir yoktur.
:::

Yeni denklem $4x + 3x = 84$ olur, buradan $7x = 84$ ve $x = 12$ bulunur. Her iki tarafı 0'dan farklı bir sayıyla çarpmak denk bir denklem verir, bu yüzden çözümler değişmez.

::: definition def:fra-clear (Paydalardan kurtulma) {lean="none: a name for a step; the fact behind it is that multiplying both sides by a nonzero number gives an equivalent equation"}
Bir denklemde **paydalardan kurtulmak**, her iki tarafı bütün paydaların ortak bir katıyla çarpmak demektir. Her iki taraftaki her terimi çarparsınız. Yeni denklemde kesir yoktur ve çözümler aynıdır.
:::

Her ortak kat işe yarar ama en küçük ortak kat sayıları küçük tutar. $\frac{x}{3} + \frac{x}{4} = 7$ denkleminde 24 ile de çarpabilirsiniz. O zaman $8x + 6x = 168$ elde edersiniz ve yine $x = 12$ olur.

::: example ex:fra-clear (Paydalardan kurtulun, açın, çözün)
$\frac{x + 1}{2} - \frac{x}{5} = 2$ denklemini çözün.

Paydalar 2 ve 5'tir. En küçük ortak katları 10'dur.

$$
\begin{aligned} \frac{x + 1}{2} - \frac{x}{5} &= 2 && \text{denklem} \\ 5(x + 1) - 2x &= 20 && \text{her terimi } 10 \text{ ile çarpın} \\ 5x + 5 - 2x &= 20 && \text{parantezi açın} \\ 3x + 5 &= 20 && \text{benzer terimleri toplayın} \\ 3x &= 15 && \text{iki taraftan da } 5 \text{ çıkarın} \\ x &= 5 && \text{iki tarafı da } 3\text{'e bölün} \end{aligned}
$$

Kontrol: $\frac{5 + 1}{2} - \frac{5}{5} = 3 - 1 = 2$.
:::

## Her terim, tam sayılar da dahil

Paydalardan kurtulmak için her bir tarafı çarparsınız ve her taraf terimlerin toplamıdır. Bu yüzden kesir içermeyen terim de dahil her terim çarpılır. @fig:fra-every-term, $\frac{x}{2} + 3 = 5$ denklemiyle bunun nedenini gösteriyor. Sol tarafın iki kopyası $x + 6$, sağ tarafın iki kopyası 10 olur.

::: figure fig:fra-every-term {fig=s11-fra-every-term width=0.85}
(a) $\frac{x}{2} + 3 = 5$ denkleminin iki tarafı şeritlerle. (b) Her tarafın iki kopyası. Sol taraf iki katına çıkınca $x + 6$ olur, $x + 3$ değil. Sağ taraf iki katına çıkınca $10$ olur.
:::

::: pitfall pit:fra-every-term (Her terimi çarpın)
$\frac{x}{2} + 3 = 5$ denklemini çözerken bazı öğrenciler kesri 2 ile çarpar ve 3'ü unutur. $x + 3 = 10$ yazar ve $x = 7$ bulurlar. Kontrol: $\frac{7}{2} + 3 = 6.5$, 5 değil. Doğru denklem $x + 6 = 10$ olur, bu yüzden $x = 4$ bulunur. Kontrol: $2 + 3 = 5$.
:::

## Kesir çizgisi parantezdir

$\frac{x + 1}{2}$ kesri, $x + 1$ toplamının tamamının yarısıdır. Kesir çizgisi, payın çevresinde parantez görevi görür: $\frac{x + 1}{2} = \frac{1}{2}(x + 1)$. Bu, $\frac{x}{2} + 1$ değildir. @fig:fra-numerator iki ifadeyi $x = 6$ için karşılaştırıyor.

::: figure fig:fra-numerator {fig=s11-fra-numerator width=0.7}
$x = 6$ için $x + 1$ şeridinin yarısı $\frac{7}{2}$ olur. $\frac{x}{2} + 1$ şeridi $3 + 1 = 4$ olur. İki ifadenin değerleri farklıdır.
:::

Paydalardan kurtulurken parantezi koruyun. $\frac{x - 3}{3}$ ifadesini 6 ile çarpınca $2(x - 3)$ elde edersiniz, bu da $2x - 6$ olur.

::: pitfall pit:fra-numerator (Payın çevresindeki parantezi koruyun)
$\frac{x}{2} - \frac{x - 3}{3} = 1$ denkleminde iki tarafı 6 ile çarpın. İkinci terim $-2(x - 3) = -2x + 6$ olur. Parantezi kaldırıp $-2x - 3$ ya da $-2x - 6$ yazarsanız cevap yanlış olur. Önce parantezi yazın, sonra onu açın. Doğru denklem $3x - 2x + 6 = 6$ olur, bu yüzden $x = 0$ bulunur. Kontrol: $0 - \frac{-3}{3} = 1$.
:::

## Denklemler, ifadeler değil

Bir denklemin her iki tarafını çarpabilirsiniz, çünkü iki taraf da aynı şekilde değişir. Bir ifadeyi çarpıp değerini koruyamazsınız.

::: example ex:fra-not-expression (Bir ifade için değil)
$\frac{x}{3} + 2$ ifadesinin $x = 3$ için değeri 3'tür. “Kesirden kurtulup” $x + 6$ yazarsanız, $x = 3$ için değer 9 olur. $\frac{x}{3} + 2$ ve $x + 6$ ifadeleri denk değildir. Kesir içeren bir ifadeyi sadeleştirmek için onu tek payda altında yazın: $\frac{x}{3} + 2 = \frac{x + 6}{3}$.
:::

::: check chk:fra-clear
1. $\frac{x}{2} + \frac{x}{5} = 14$ denklemini çözün.
2. $\frac{x}{3} - 1 = \frac{x}{4}$ denklemini çözün.
3. $\frac{x - 4}{3} = 2$ denklemini çözün. Payın çevresindeki paranteze ne olur?
:::
