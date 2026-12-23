---
title: "İki tür para"
source: content/N16-ergodic-theory/08-entropy/01-kse-opening.md
source_hash: "47a7201f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sigma$, iki yönlü diziler üzerindeki kaydırma olsun. $(\frac12, \frac12)$ için [[bernoulli-shift|Bernoulli kaydırmasını]] ve $(\frac13, \frac13, \frac13)$ için olanı alın. Bunlar @eq:kpm-isomorphic anlamında sıfır ölçülü kümeler farkıyla izomorf mudur?

Önceki bölümlerin araçları bu soruyu sonuca bağlamaz. İki sistem de ergodiktir ve karıştırıcıdır (@thm:wmx-mixing-examples). İkisinin de sayılabilir Lebesgue spektrumu vardır, dolayısıyla spektral olarak izomorfturlar (@thm:kpm-lebesgue).

Bunun yerine kelimeleri sayın. Birinci sistem $n$ adımda, hepsinin olasılığı aynı olan $2^n$ kelimeden birini verir. İkincisi $3^n = 2^{1.585 n}$ kelimeden birini verir. Birinci sistemin $n$ adımını yazmak için $n$ bit gerekir. İkincisi için yaklaşık $1.585 \, n$ bit gerekir. Ama bir izomorfizma bir sembolü, çok sayıda, hatta sonsuz sayıda sembol kullanan bir desene gönderebilir. Bu yüzden, hiçbir akıllıca kodlamanın bit tasarrufu yapmadığını göstermeliyiz.

İkinci bir soru daha var. Kelimelerin olasılıkları aynı değilse kelimelerin sayısının yerini ne alır? $0.1$ olasılıkla $1$ gösteren bir para alın. $n$ uzunluğundaki tipik bir kelimede yaklaşık $\frac{n}{10}$ tane 1 vardır ve $2^n$ kelimenin çoğu bundan uzaktır. Kelimeleri azalan olasılık sırasına koyun ve toplam $0.99$ olasılık için bunlardan kaç tanesinin gerektiğini sayın. @fig:kse-opening içindeki resim bu sayıyı gösteriyor.

::: example ex:kse-count (Bin atış)
$n = 1000$ için $2^{1000}$, yani yaklaşık $1.07 \cdot 10^{301}$ kelime vardır. $(\frac12, \frac12)$ parası için bunların yüzde $99$'u gerekir. $(0.9, 0.1)$ parası için yalnızca yaklaşık $1.02 \cdot 10^{160} = 2^{531.5}$ kelime gerekir. Bu, sembol başına $0.532$ bittir. $n = 100$ için sayı, sembol başına $0.629$ bittir.
:::

Sembol başına düşen sayılar bir limite iner. Bu limiti şöyle tahmin ederiz. $n$ uzunluğundaki tipik bir kelimede yaklaşık $0.1 \, n$ tane 1 vardır, dolayısıyla olasılığı yaklaşık şudur:
$$ 0.1^{0.1 n} \cdot 0.9^{0.9 n} = e^{-hn} , \qquad h = -0.1 \log 0.1 - 0.9 \log 0.9 = 0.3251 . $$ {#eq:kse-guess}
Demek ki böyle yaklaşık $e^{hn}$ kelime, $1$'e yakın bir kütle taşır. Bit cinsinden $h$, $0.4690$'dır.

@thm:kse-smb bunu, bir paranın yerine her ergodik sistem için ispatlar. Bundan önce, sembolleri olmayan bir sistem için $h$ sayısına ihtiyacımız var. Bu sayı, adım başına bilginin bütün bölüntüler üzerinden supremumu olacaktır. Bu, adlara bağlı değildir, dolayısıyla izomorf sistemlerin entropisi aynıdır. Kolmogorov ve Sinai teoremi gereğince supremum için tek bir iyi bölüntü yeter.

::: check chk:kse-opening
1. Altı yüzlü hilesiz bir zar için sembol başına kaç bit gerekir?
2. Bir para $0.1$ olasılıkla $1$ gösterir. $n$ uzunluğundaki hangi kelimenin olasılığı en büyüktür? Bu kelime tipik midir?
:::
