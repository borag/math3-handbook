---
title: “A değil” olayı ve iki zarın toplamları
source: content/S13-data-and-chance/07-how-likely/04-prb-not.md
source_hash: "fbb6375c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo'nun bir oyunu kazanması için 5 ya da 6 atması gerekir. Kazanma olasılığı $\tfrac{2}{6} = \tfrac{1}{3}$'dir. Peki kazanmama olasılığı nedir? Leo 1, 2, 3 ya da 4 atarsa kazanmaz, bu yüzden olasılık $\tfrac{4}{6} = \tfrac{2}{3}$'dir. İki olasılığın toplamı 1 eder. Bu kısımda bunun her zaman olduğunu ispatlayacağız.

## “A değil” olayı

::: definition def:prb-complement (Tümleyen olay) {lean="none: the school name for the complement of an event in the finite set of outcomes"}
Bir deneyin bir A olayını alın. “A değil” olayı, A içinde olmayan çıktıları içerir. Bu olaya A'nın **tümleyen olay**ı denir.
:::

Her çıktı ya A içindedir ya da “A değil” içindedir, ikisinde birden asla değildir. @fig:prb-not bunu Leo'nun oyunu için gösteriyor.

::: figure fig:prb-not {fig=s13-prb-not width=0.9}
Bir zarın altı yüzü. 5 ya da 6 gelmesi olan A olayı, boyalı iki yüzü içerir. Tümleyen olay, yani “A değil” olayı, öbür dört yüzü içerir. İkisi birlikte altı yüzün hepsini içerir ve ortak yüzleri yoktur.
:::

::: theorem thm:prb-not (“A değil” olayının olasılığı)
Eş olasılıklı çıktıları olan bir deneyin her A olayı için
$$P(A \text{ değil}) = 1 - P(A).$$
:::

::: proof
Bütün çıktıların sayısı $n$ olsun ve A içindeki çıktıların sayısı $a$ olsun. Geriye kalan $n - a$ çıktı “A değil” içindedir. Buna göre
$$P(A \text{ değil}) = \frac{n - a}{n} = \frac{n}{n} - \frac{a}{n} = 1 - P(A).$$
:::

Teorem, “A değil” olayını saymak A'yı saymaktan kolay olduğunda işe yarar. Ayrıca bir kontrol de sağlar: $P(A) + P(A \text{ değil})$ toplamı 1 olmalıdır.

::: example ex:prb-not-six (Altı gelmemesi)
Bir zarın bir atışında $P(\text{6 gelmesi}) = \tfrac{1}{6}$'dir. Buna göre $P(\text{6 gelmemesi}) = 1 - \tfrac{1}{6} = \tfrac{5}{6}$ olur. Sayarak kontrol edebiliriz: 1, 2, 3, 4 ve 5 çıktıları 6 değildir ve bunlardan 5 tane vardır.
:::

## Ortak çıktısı olmayan olaylar

Aynı sayma, olasılıkları toplamayı da sağlar. Bir zar, “1 gelmesi” olayı ve “5 ya da 6 gelmesi” olayı alın. Bu olayların ortak çıktısı yoktur. Böyle olaylara ayrık olaylar denir. “1, 5 ya da 6 gelmesi” olayı $1 + 2 = 3$ çıktı içerir, bu yüzden olasılığı $\tfrac{1}{6} + \tfrac{2}{6} = \tfrac{3}{6}$'tür.

::: proposition prop:prb-or (Olasılıkları toplamak)
A ve B, eş olasılıklı çıktıları olan bir deneyin olayları olsun ve hiçbir çıktı hem A içinde hem B içinde olmasın. O zaman
$$P(A \text{ veya } B) = P(A) + P(B).$$
:::

::: proof
Bütün çıktıların sayısı $n$ olsun; A içindeki ve B içindeki çıktıların sayıları $a$ ve $b$ olsun. “A veya B” olayı, A'nın çıktılarını ve B'nin çıktılarını içerir. Hiçbir çıktı ikisinde birden olmadığı için hiçbiri iki kez sayılmaz. Böylece “A veya B” olayı $a + b$ çıktı içerir ve $P(A \text{ veya } B) = \dfrac{a + b}{n} = \dfrac{a}{n} + \dfrac{b}{n} = P(A) + P(B)$ olur.
:::

::: example ex:prb-overlap (Örnek olmayan bir durum: çift veya 3'ten büyük)
Bir zar için $P(\text{çift}) = \tfrac{3}{6}$ ve $P(\text{3'ten büyük}) = \tfrac{3}{6}$'tür. Mai bunları toplar ve $P(\text{çift veya 3'ten büyük}) = 1$ bulur. Ama 1 ne çifttir ne de 3'ten büyüktür, bu yüzden olay kesin değildir. İki olayın 4 ve 6 çıktıları ortaktır ve Mai bunları iki kez sayar. Olay 2, 4, 5 ve 6'yı içerir, bu yüzden olasılığı $\tfrac{4}{6} = \tfrac{2}{3}$'dir. @prop:prb-or için ortak çıktısı olmayan olaylar gerekir.
:::

## İki zarın toplamları

İki zar attığınızda toplam, 2 ile 12 arasındaki herhangi bir doğal sayı olabilir. Bu on bir toplam eş olasılıklı değildir. Olasılıklarını bulmak için eş olasılıklı çıktıları kullanırız: S8'deki 36 ikili. Bir kırmızı zar ve bir mavi zar düşünün. (2, 5) ikilisi, kırmızı zarda 2 ve mavi zarda 5 demektir ve (5, 2)'den farklı bir çıktıdır. @fig:prb-two-dice 36 ikiliyi toplamlarıyla gösteriyor.

::: figure fig:prb-two-dice {fig=s13-prb-two-dice width=1}
(a) İki zarın eş olasılıklı 36 ikilisi; birinci zar solda aşağı doğru, ikinci zar üstte yan yana yazılmıştır. Her hücre toplamı içerir. Toplamı 7 olan altı hücre boyalıdır. (b) Her toplam için ikili sayısı: 2 toplamı için 1 ikiliden 7 toplamı için 6 ikiliye çıkar, sonra 12 toplamı için yine 1 ikiliye iner.
:::

7 toplamı 6 ikilide olur, bu yüzden $P(\text{toplam } 7) = \tfrac{6}{36} = \tfrac{1}{6}$'dir. 2 toplamı yalnızca (1, 1) için olur, bu yüzden $P(\text{toplam } 2) = \tfrac{1}{36}$'dir. 7 toplamının olasılığı, 2 toplamınınkinin altı katıdır.

::: example ex:prb-at-least-4 (En az 4 olan toplam)
İki zar atılıyor. $P(\text{toplam en az } 4)$ olasılığını bulun.

Adım 1. Olay 4, 5, ..., 12 toplamlarını içerir. Bu, sayılacak çok hücre demektir. Tümleyen olay, yani 2 ya da 3 toplamı, daha küçüktür.

Adım 2. Tümleyen olayı sayın: 2 toplamının 1 ikilisi var, (1, 1). 3 toplamının 2 ikilisi var, (1, 2) ve (2, 1). @prop:prb-or ile $P(\text{toplam 2 veya 3}) = \tfrac{1}{36} + \tfrac{2}{36} = \tfrac{3}{36}$ olur.

Adım 3. @thm:prb-not kullanın: $P(\text{toplam en az } 4) = 1 - \tfrac{3}{36} = \tfrac{33}{36} = \tfrac{11}{12}$.
:::

::: pitfall pit:prb-eleven-sums (On bir toplam var, o hâlde her birinin olasılığı 11'de 1)
Leo şöyle diyor: “İki zar on bir toplam verir, 2'den 12'ye kadar. O hâlde $P(\text{toplam } 7) = \tfrac{1}{11}$.” Ama on bir toplam eş olasılıklı değildir: 7 toplamı 6 ikiliden, 12 toplamı ise yalnızca bir ikiliden gelir. Leo'nun kuralı $P(\text{toplam } 2) = \tfrac{1}{11}$ sonucunu da verirdi ve bu çok büyüktür. Eş olasılıklı olan 36 ikiliyi kullanın.
:::

::: check chk:prb-not
1. Bir torbada 7 pul var ve bunlardan 2'si siyah. $P(\text{siyah değil})$ olasılığını bulun.
2. İki zar atılıyor. $P(\text{toplam } 8)$ ve $P(\text{toplam 8 değil})$ olasılıklarını bulun.
3. Bir zar için $P(\text{1 veya 2}) = P(\text{1}) + P(\text{2})$ midir? $P(\text{tek veya 3'ten küçük}) = P(\text{tek}) + P(\text{3'ten küçük})$ midir?
4. İki zar atılıyor. İki zarın aynı sayıyı gösterme olasılığını bulun.
:::
