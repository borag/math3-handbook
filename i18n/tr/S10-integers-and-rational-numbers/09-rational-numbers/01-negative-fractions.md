---
title: Negatif kesirler
source: content/S10-integers-and-rational-numbers/09-rational-numbers/01-negative-fractions.md
source_hash: "dd779f21"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Pazartesi günü gölün seviyesi $-\tfrac{3}{4}$ metredir. Bu sayı sayı doğrusunda nerededir? $\tfrac{3}{4}$ ile başlayın. Bu sayı 0 ile 1 arasında, 0'ın dörtte üç birim sağındadır. Onun [[opposite-number|ters işaretli sayısı]] olan $-\tfrac{3}{4}$, 0'a göre simetriğidir. Böylece, @fig:rq-opening içinde gösterildiği gibi, $-1$ ile 0 arasında, 0'ın dörtte üç birim solundadır. Aynı düşünce her negatif kesrin yerini belirler.

::: definition def:rq-negative-fraction (Negatif kesir) {lean="none: school language for the opposite of a positive fraction; in Mathlib it is the negation of a positive element of Rat"}
Negatif kesir, pozitif bir kesrin ters işaretli sayısıdır. $a$ ve $b$ 0'dan büyük doğal sayılar olmak üzere, $-\tfrac{a}{b}$ sayısı 0'ın solunda ve 0'dan $\tfrac{a}{b}$ uzaklıktaki noktadır.
:::

Dolayısıyla, her sayı ve onun ters işaretli sayısı için olduğu gibi, $\lvert -\tfrac{a}{b} \rvert = \tfrac{a}{b}$ ve $-\tfrac{a}{b} + \tfrac{a}{b} = 0$ olur.

::: example ex:rq-negative-fractions (Sayı doğrusunda negatif kesirler)
1. $-\tfrac{1}{2}$, $-1$ ile 0'ın tam ortasındadır.
2. $-\tfrac{5}{2} = -2\tfrac{1}{2}$, $-3$ ile $-2$'nin tam ortasındadır. Ondalık gösterimi $-2.5$'tir.
3. $-\tfrac{6}{8} = -\tfrac{3}{4}$, çünkü $\tfrac{6}{8} = \tfrac{3}{4}$ ve eşit sayıların ters işaretli sayıları da eşittir.
4. $-\tfrac{8}{4} = -2$. Bazı negatif kesirler bir tam sayıya eşittir.
:::

::: example ex:rq-negative-fractions-non (Örnek olmayan bir durum)
Leo, 3 ve 4 rakamlarını gördüğü için $-\tfrac{3}{4}$ sayısını $-3$ ile $-4$ arasına yerleştiriyor. Ama $\tfrac{3}{4}$, 1'den küçüktür. Bu yüzden 0'a göre simetriği olan $-\tfrac{3}{4}$'ün 0'a uzaklığı 1 birimden azdır. Bu sayı $-1$ ile 0 arasındadır, $-4$ ile $-3$ arasında değil.
:::

## Negatif kesri yazmanın üç yolu

Kesir çizgisi bölmeyi gösterir. Bölüm 6'da $\tfrac{-12}{3} = (-12) \div 3 = -4$ ve $\tfrac{12}{-3} = 12 \div (-3) = -4$ olduğunu gördük. Aynı durum her kesir için geçerlidir. @fig:rq-share, $-\tfrac{3}{4}$ sayısını iki yolla gösteriyor. Üstteki doğruda bu sayıya $-\tfrac{1}{4}$'lik üç adımla ulaşılır. Alttaki doğruda ise bu sayı $-3$'ün 4 eşit parçasından biridir, yani $(-3) \div 4$ olarak yazılır.

::: figure fig:rq-share {fig=s10-rq-share width=0.9}
Üstte: $-\tfrac{1}{4}$'lik üç adım $-\tfrac{3}{4}$'te biter. Altta: $-\tfrac{3}{4}$'lük 4 eşit adım $-3$'te biter, dolayısıyla $(-3) \div 4 = -\tfrac{3}{4}$.
:::

::: proposition prop:rq-three-ways (Negatif kesri yazmanın üç yolu)
$a$ ve $b$ doğal sayılar ve $b$ 0'dan farklı olmak üzere,
$$-\frac{a}{b} = \frac{-a}{b} = \frac{a}{-b}, \qquad \frac{-a}{-b} = \frac{a}{b}.$$
:::

::: proof
$\tfrac{-a}{b}$ kesri $(-a) \div b$ anlamına gelir. Bölüm 6'ya göre $(-a) \div b$ bölümü, $c \times b = -a$ koşulunu sağlayan tek $c$ sayısıdır. $c = -\tfrac{a}{b}$ değerini deneyin. Negatif bir sayıyla pozitif bir sayının çarpımı negatiftir, bu yüzden $(-\tfrac{a}{b}) \times b = -(\tfrac{a}{b} \times b) = -a$ olur. Böylece $c = -\tfrac{a}{b}$ koşulu sağlar ve böyle yalnızca bir bölüm vardır. Dolayısıyla $\tfrac{-a}{b} = -\tfrac{a}{b}$. Benzer şekilde, iki negatif çarpan pozitif bir çarpım verdiği için $(-\tfrac{a}{b}) \times (-b) = \tfrac{a}{b} \times b = a$ olur. Dolayısıyla $\tfrac{a}{-b} = -\tfrac{a}{b}$. Son olarak, $\tfrac{a}{b} \times (-b) = -a$ olduğundan $\tfrac{-a}{-b} = \tfrac{a}{b}$ elde edilir.
:::

Böylece eksi işareti kesrin önünden payına ya da paydasına taşınabilir. Bir kesirdeki iki eksi işareti birbirini götürür. Bu kitapta eksi işaretini kesrin önüne ya da payına yazarız ve paydayı pozitif tutarız.

::: example ex:rq-three-ways (Eksi işaretini taşımak)
1. $\tfrac{-5}{8} = \tfrac{5}{-8} = -\tfrac{5}{8}$.
2. $\tfrac{-6}{-10} = \tfrac{6}{10} = \tfrac{3}{5}$.
3. $\tfrac{7}{-21} = -\tfrac{7}{21} = -\tfrac{1}{3}$. Sadeleştirmek için, Bölüm 8'deki gibi $\operatorname{EBOB}(7, 21) = 7$'ye bölün.
4. $-\tfrac{-2}{3} = \tfrac{2}{3}$, çünkü $-\tfrac{2}{3}$ sayısının ters işaretli sayısı $\tfrac{2}{3}$'dir.
:::

## Negatif kesri yerleştirmenin bir yöntemi

::: example ex:rq-method-place (Negatif bir kesri yerleştirmek)
$-\tfrac{7}{3}$ sayısını sayı doğrusuna yerleştirin.

Adım 1. İşareti bir an için unutun ve $\tfrac{7}{3}$ kesrini tam sayılı kesir olarak yazın: $7 = 2 \times 3 + 1$, dolayısıyla $\tfrac{7}{3} = 2\tfrac{1}{3}$.

Adım 2. $\tfrac{7}{3}$ sayısını yerleştirin: 2 ile 3 arasında, 2'den 3'e olan uzaklığın üçte biri kadar ileridedir.

Adım 3. 0'a göre simetriğini alın. Böylece $-\tfrac{7}{3}$, $-3$ ile $-2$ arasında, $-2$'den $-3$'e olan uzaklığın üçte biri kadar ileridedir.

Adım 4. Kontrol edin: $-\tfrac{7}{3} = -2\tfrac{1}{3}$ ve $-3 < -2\tfrac{1}{3} < -2$.
:::

::: pitfall pit:rq-mixed (Negatif bir tam sayılı kesir)
$-2\tfrac{1}{3}$ tam sayılı kesri, $2\tfrac{1}{3}$'in ters işaretli sayısıdır. Bu yüzden $-2\tfrac{1}{3} = -(2 + \tfrac{1}{3}) = -2 - \tfrac{1}{3}$. Bu, $-1\tfrac{2}{3}$'ye eşit olan $-2 + \tfrac{1}{3}$ değildir. Eksi işareti tam sayılı kesrin tamamına, yani hem tam kısmına hem kesir kısmına aittir.
:::

::: check chk:rq-negative-fractions
1. $-\tfrac{11}{4}$ hangi iki tam sayı arasındadır? Tam sayılı kesir olarak yazın.
2. $\tfrac{9}{-12}$ kesrini en sade hâliyle, eksi işareti önde olacak şekilde yazın.
3. $\tfrac{-4}{-5}$ pozitif mi negatif mi?
4. $-1\tfrac{1}{2}$ hangi sayıdır: $-\tfrac{1}{2}$ mi, $-\tfrac{3}{2}$ mi?
:::
