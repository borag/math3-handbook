---
title: Orantılar
source: content/S11-expressions-and-equations/08-fractions-brackets/04-proportions.md
source_hash: "1104c11a"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir fotoğraf 3 cm genişliğinde ve 2 cm yüksekliğindedir. Onu aynı şekli koruyarak büyütüyorsunuz ve yeni fotoğraf 9 cm genişliğinde oluyor. Yüksekliği nedir? @fig:fra-ratios aynı şekle sahip dikdörtgenleri gösteriyor. Her birinde yüksekliğin genişliğe bölümü aynı sayıdır: $\frac{2}{3}$. Köşeleri, orijindeki köşeden geçen tek bir doğru üzerinde bulunur.

::: figure fig:fra-ratios {fig=s11-fra-ratios width=0.55}
Kenarları $3$ ve $2$, $6$ ve $4$, $9$ ve $6$ olan dikdörtgenlerin şekli aynıdır. Her biri için yüksekliğin genişliğe bölümü $\frac{2}{3} = \frac{4}{6} = \frac{6}{9}$ olur ve uzak köşe kesikli doğru üzerinde bulunur.
:::

Yeni yüksekliği $x$ ile gösterirsek, aynı şekil $\frac{x}{9} = \frac{2}{3}$ denklemini verir. İki kesrin eşit olduğunu söyleyen bir denkleme [orantı]{.idx} denir. Her iki tarafı 9 ile çarpın: $x = \frac{18}{3} = 6$. Yeni fotoğrafın yüksekliği 6 cm'dir.

## İçler dışlar çarpımı

$\frac{4}{6} = \frac{10}{15}$ orantısında her payı karşı taraftaki paydayla çarpın: $4 \cdot 15 = 60$ ve $6 \cdot 10 = 60$. İki çarpım eşittir. @fig:fra-cross bu iki çarpımı kesişen iki okla gösterir.

::: figure fig:fra-cross {fig=s11-fra-cross width=0.8}
(a) $\frac{4}{6} = \frac{10}{15}$ orantısında her ok yönünde çarpma yapın: $4 \cdot 15 = 60$ ve $6 \cdot 10 = 60$. (b) Aynı kural harflerle: $\frac{a}{b} = \frac{c}{d}$ orantısı $ad = bc$ verir.
:::

::: definition def:fra-cross (İçler dışlar çarpımı) {lean="none: a name for a step; the fact behind it is the proposition below"}
Bir $\frac{a}{b} = \frac{c}{d}$ orantısında **içler dışlar çarpımı yapmak**, orantının yerine $ad = bc$ denklemini yazmaktır. Bu adıma **içler dışlar çarpımı** denir.
:::

Bu adımın yapılabilmesinin nedeni aşağıdaki önermedir.

::: proposition prop:fra-cross (İçler dışlar çarpımı)
$b \ne 0$ ve $d \ne 0$ olmak üzere $a$, $b$, $c$ ve $d$ sayılar olsun. O zaman $\frac{a}{b} = \frac{c}{d}$ ancak ve ancak $ad = bc$ doğru olduğunda doğrudur.
:::

::: proof
$\frac{a}{b} = \frac{c}{d}$ olduğunu varsayın. Her iki tarafı $bd$ ile çarpın. Solda, $b$ sadeleştiği için $\frac{a}{b} \cdot bd = ad$ olur. Sağda, $d$ sadeleştiği için $\frac{c}{d} \cdot bd = bc$ olur. Böylece $ad = bc$ elde edilir. Şimdi $ad = bc$ olduğunu varsayın. $b \ne 0$ ve $d \ne 0$ olduğundan $bd$ sayısı 0 değildir. Her iki tarafı $bd$'ye bölün. Solda $\frac{ad}{bd} = \frac{a}{b}$, sağda da $\frac{bc}{bd} = \frac{c}{d}$ elde edersiniz. Böylece $\frac{a}{b} = \frac{c}{d}$ olur.
:::

::: lean prop:fra-cross
:::

Böylece içler dışlar çarpımı yapmak bir [[equivalent-equations|denk denklem]] verir. Bu işlem, $bd$ ortak katını kullanarak paydalardan kurtulmakla aynıdır.

::: example ex:fra-syrup (Bir tarif)
Bir içecekte 5 su bardağı su için 2 su bardağı şurup kullanılır. 20 su bardağı suya ne kadar şurup gerekir? Şurubun suya oranı aynı kalır, bu yüzden $\frac{x}{20} = \frac{2}{5}$ olur.

$$
\begin{aligned} \frac{x}{20} &= \frac{2}{5} && \text{orantı} \\ 5x &= 40 && \text{içler dışlar çarpımı: } x \cdot 5 = 20 \cdot 2 \\ x &= 8 && \text{iki tarafı da } 5 \text{'e bölün} \end{aligned}
$$

Kontrol: $\frac{8}{20} = \frac{2}{5}$, çünkü ikisi de $0.4$'tür. Yani 8 su bardağı şurup gerekir.
:::

Harf paydada da bulunabilir. O zaman bazı sayılara izin verilmez, çünkü payda 0 olamaz.

::: example ex:fra-letter-below (Harf paydada)
$\frac{3}{x + 1} = \frac{2}{x}$ denklemini çözün. $x + 1$ ve $x$ paydaları 0 olamaz, bu yüzden $x \ne -1$ ve $x \ne 0$ olmalıdır.

$$
\begin{aligned} \frac{3}{x + 1} &= \frac{2}{x} && \text{orantı} \\ 3x &= 2(x + 1) && \text{içler dışlar çarpımı} \\ 3x &= 2x + 2 && \text{açın} \\ x &= 2 && \text{iki taraftan da } 2x \text{ çıkarın} \end{aligned}
$$

2 sayısı uygundur. Kontrol: $\frac{3}{2 + 1} = 1$ ve $\frac{2}{2} = 1$.
:::

::: pitfall pit:fra-not-proportion (İçler dışlar çarpımı yalnızca bir kesrin bir kesre eşitliğinde yapılır)
$\frac{x}{2} + 1 = \frac{x}{3}$ denklemi bir orantı değildir: sol taraf bir toplamdır. Gördüğünüz parçalar arasında içler dışlar çarpımı yaparsanız $3(x + 1) = 2x$, buradan da $x = -3$ elde edersiniz. Kontrol: $\frac{-3}{2} + 1 = -\frac{1}{2}$, ama $\frac{-3}{3} = -1$. Cevap yanlıştır. 6'yı kullanarak paydalardan kurtulun: $3x + 6 = 2x$, böylece $x = -6$. Kontrol: $-3 + 1 = -2$ ve $\frac{-6}{3} = -2$.
:::

İçler dışlar çarpımı yapmadan önce her iki tarafa bakın. Her taraf tek bir kesir olmalıdır. Bir taraf toplam ise önce onu tek bir kesir olarak yazın ya da denklemin tamamında paydalardan kurtulun.

::: check chk:fra-prop
1. $\frac{x}{15} = \frac{4}{6}$ denklemini çözün.
2. $\frac{4}{x - 2} = \frac{6}{x}$ denklemini çözün. $x$ hangi sayılar olamaz?
3. $\frac{x}{4} = \frac{3}{2} + 1$ denkleminde içler dışlar çarpımı yapabilir misiniz? Denklemi çözün.
:::
