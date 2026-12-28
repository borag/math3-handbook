---
title: Diskriminant
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/02-qf-discriminant.md
source_hash: "33d5f6f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$b^2 - 4ac$ sayısı, formülde karekökün altında durur. Bu sayı negatifse kök yoktur ve formül hiçbir şey vermez. Sayı 0 ise $\pm$ işareti 0 ekler ve 0 çıkarır. Yani kaç kök olduğuna bu tek sayı karar verir.

::: definition def:qf-discriminant (Diskriminant)
$ax^2 + bx + c$ ikinci dereceden polinomunun ve $ax^2 + bx + c = 0$ denkleminin **diskriminant**ı şu sayıdır:
$$ D = b^2 - 4ac. $$
:::

Sözcük, Latince “ayırt etmek” anlamındaki sözcükten gelir: diskriminant üç durumu birbirinden ayırır. Türkiye'deki okul kitaplarında diskriminant $\Delta$ (delta) ile gösterilir: $\Delta = b^2 - 4ac$. Bu kitapta $D$ yazıyoruz.

## İki kök, bir kök ya da hiç kök yok

::: theorem thm:qf-discriminant (Kök sayısı)
$a \ne 0$ olsun ve $D = b^2 - 4ac$, $ax^2 + bx + c = 0$ denkleminin diskriminantı olsun.

1. $D > 0$ ise denklemin tam olarak iki farklı kökü vardır: $\frac{-b + \sqrt{D}}{2a}$ ve $\frac{-b - \sqrt{D}}{2a}$.
2. $D = 0$ ise denklemin tek bir kökü vardır: $-\frac{b}{2a}$.
3. $D < 0$ ise denklemin kökü yoktur.
:::

::: proof
@prop:cs-equivalent ile denklem, $\left(x + \frac{b}{2a}\right)^2 = \frac{D}{4a^2}$ denklemiyle aynı çözümlere sahiptir. $a \ne 0$ olduğu için $4a^2$ paydası pozitiftir. Bu yüzden $\frac{D}{4a^2}$ ile $D$ aynı işaretlidir. Şimdi $h = \frac{b}{2a}$ ve $k = \frac{D}{4a^2}$ ile @prop:cs-shifted-square üç durum verir.

$D > 0$ ise $k > 0$ olur ve tam olarak iki çözüm vardır. Bunları @thm:qf-formula verir. Bu çözümler farklıdır, çünkü aralarındaki fark $\frac{2\sqrt{D}}{2a} = \frac{\sqrt{D}}{a} \ne 0$'dır.

$D = 0$ ise $k = 0$ olur ve tek çözüm $x = -h = -\frac{b}{2a}$'dır.

$D < 0$ ise $k < 0$ olur ve çözüm yoktur.
:::

::: example ex:qf-count
Her denklemin kaç kökü var? Çözmeyin.

(a) $2x^2 - 7x + 3 = 0$: $D = 49 - 24 = 25 > 0$. İki kök.

(b) $x^2 - 6x + 9 = 0$: $D = 36 - 36 = 0$. Bir kök, $x = 3$.

(c) $x^2 + x + 1 = 0$: $D = 1 - 4 = -3 < 0$. Kök yok.

(d) $3x^2 + 5x - 7 = 0$: $D = 25 + 84 = 109 > 0$. İki kök.
:::

\(d) şıkkında $\sqrt{109}$'u hesaplamadık. İşaretlere bir bakış yeter: $a$ ile $c$ ters işaretliyse $-4ac$ pozitiftir, dolayısıyla $D = b^2 - 4ac > 0$ olur. $a$ ile $c$'nin ters işaretli olduğu her denklemin iki kökü vardır. @fig:qf-three-cases üç durumu grafiklerle gösteriyor.

::: figure fig:qf-three-cases {fig=s15-qf-three-cases width=1}
$a = 1$ ve $b = -4$ olan üç grafik. (a) $D = 4 > 0$ olan $y = x^2 - 4x + 3$, $x$ eksenini 1 ve 3'te iki kez keser. (b) $D = 0$ olan $y = x^2 - 4x + 4$, eksene 2'de bir kez değer. (c) $D = -4 < 0$ olan $y = x^2 - 4x + 5$, eksenin yukarısında kalır.
:::

$ax^2 + bx + c = 0$ denkleminin kökleri, $y = ax^2 + bx + c$ grafiğinin $x$ ekseniyle kesiştiği sayılardır. Grafiğin neden bu biçimde olduğunu Bölüm 9 açıklar. Burada, bir kâsenin bir doğruyu iki kez kesebileceğini, bir kez değebileceğini ya da onunla hiç kesişmeyebileceğini bilmek yeter.

::: pitfall pit:qf-minus-square
Diskriminantta $b^2$ vardır ve $b^2$ hiçbir zaman negatif olmaz. $b = -4$ için $b^2 = (-4)^2 = 16$'dır, $-16$ değil. Hesap makinesinde $-4^2$ çoğu zaman $-(4^2) = -16$ anlamına gelir, bu yüzden $(-4)^2$'yi parantezle yazın.
:::

::: pitfall pit:qf-negative-c
$c$ negatifse $-4ac$ işaret değiştirir. $x^2 + 2x - 3 = 0$ için: $D = 4 - 4 \cdot 1 \cdot (-3) = 4 + 12 = 16$. Yanlış hesapla $4 - 12 = -8$ bulsaydık kök olmadığını sanırdık. Oysa $x = 1$ bir köktür.
:::

## Çift katlı kök

$D = 0$ olduğunda, Bölüm 7'deki tam kareye tamamlanmış biçimde $k = -\frac{D}{4a} = 0$ olur. Böylece
$$ ax^2 + bx + c = a\left(x + \frac{b}{2a}\right)^2 = a(x - r)^2, \quad\text{ve}\quad r = -\frac{b}{2a}. $$
Polinom, $a$ çarpı bir karedir. $x - r$ çarpanı iki kez görünür.

::: definition def:qf-double-root (Çift katlı kök)
$a \ne 0$ olmak üzere $ax^2 + bx + c = a(x - r)^2$ ise $r$, polinomun ve $ax^2 + bx + c = 0$ denkleminin **çift katlı kök**üdür. Buna çakışık kök de denir.
:::

Yani ikinci dereceden bir denklemin ancak ve ancak diskriminantı 0 ise çift katlı kökü vardır. Örneğin $4x^2 - 12x + 9 = (2x - 3)^2 = 4\left(x - \frac{3}{2}\right)^2$ denkleminin çift katlı kökü $\frac{3}{2}$'dir ve $D = 144 - 144 = 0$'dır.

Neden “çift”? Sabit terimi biraz değiştirin. $x^2 - 6x + 9 = 0$ denkleminin çift katlı kökü 3'tür. $x^2 - 6x + 8.99 = 0$ denkleminin iki kökü $3 \pm 0.1$'dir, yani 2.9 ve 3.1. Sabit terim büyüyüp 9'a yaklaşırken iki kök birbirine yaklaşır ve 3'te birleşir. Bir bakıma çift katlı kök, aynı yerdeki iki köktür. Bölüm 11 çift katlı kökü iki kez sayar, Bölüm 12 ise teğet doğruları bulmak için çift katlı kökleri kullanır (@def:sys-tangent).

## İki kökün simetrisi

Formül iki kökü şöyle yazar:
$$ x = -\frac{b}{2a} \pm \frac{\sqrt{D}}{2a}. $$
Yani kökler, $-\frac{b}{2a}$ sayısının iki yanında ve ondan aynı uzaklıkta, $\frac{\sqrt{D}}{2|a|}$ uzaklığında bulunur (@fig:qf-symmetric). $-\frac{b}{2a}$ sayısı iki kökün aritmetik ortalamasıdır. $D$ küçülüp 0 olduğunda uzaklık da 0 olur ve iki kök çift katlı kökte birleşir.

::: figure fig:qf-symmetric {fig=s15-qf-symmetric width=0.85}
Sayı doğrusu üzerinde iki kök. İkisi de $-\frac{b}{2a}$ merkezinden $\frac{\sqrt{D}}{2|a|}$ uzaklıktadır, biri bir yanda, biri öbür yanda. Aritmetik ortalamaları $-\frac{b}{2a}$'dır.
:::

$2x^2 + 3x - 1 = 0$ için merkez $-\frac{3}{4}$, uzaklık $\frac{\sqrt{17}}{4} \approx 1.03$'tür. Kökler $-0.75 + 1.03 = 0.28$ ve $-0.75 - 1.03 = -1.78$'dir.

## Parametreli denklemler

Çoğu zaman bir katsayı bir harftir, yani bir *parametre*dir ve denklemin hangi değerler için belirli sayıda kökü olduğunu sorarız. Diskriminant, çözmeden cevap verir.

::: example ex:qf-parameter
$x^2 + kx + 9 = 0$ denkleminin çift katlı kökü olması için $k$ hangi sayılar olmalıdır?

$D = k^2 - 36$. Çift katlı kök için $D = 0$ gerekir, yani $k^2 = 36$ ve $k = 6$ ya da $k = -6$. $k = 6$ için denklem $(x + 3)^2 = 0$ olur ve çift katlı kökü $-3$'tür. $k = -6$ için denklem $(x - 3)^2 = 0$ olur ve çift katlı kökü 3'tür.

Denklemin iki kökü, $k^2 > 36$ iken, yani $k > 6$ ya da $k < -6$ iken vardır. $-6 < k < 6$ iken kökü yoktur. @fig:qf-family bu ailenin üç üyesini gösteriyor.
:::

::: figure fig:qf-family {fig=s15-qf-family width=0.8}
$k = -8$, $k = -6$ ve $k = -4$ için $y = x^2 + kx + 9$ grafikleri. $k = -8$ ($D = 28$) için grafik $x$ eksenini iki kez keser. $k = -6$ ($D = 0$) için eksene 3'te değer. $k = -4$ ($D = -20$) için eksene hiç değmez.
:::

::: example ex:qf-parameter-a
$mx^2 - 4x + 1 = 0$ denkleminin iki kökü olması için $m$ hangi sayılar olmalıdır?

$m = 0$ ise denklem $-4x + 1 = 0$ olur. Bu denklem birinci derecedendir ve tek kökü $\frac{1}{4}$'tür. $m \ne 0$ ise denklem ikinci derecedendir ve $D = 16 - 4m$'dir. İki kök için $D > 0$ gerekir, yani $m < 4$. Cevap: $m < 4$ ve $m \ne 0$.
:::

$m = 0$ durumu ayrı bir satır ister, çünkü teorem yalnızca $a \ne 0$ için geçerlidir.

## $(b, c)$ düzleminde gerçek kökler

$a = 1$ olan $x^2 + bx + c = 0$ denklemlerini alın. Her $(b, c)$ ikilisi düzlemde bir noktadır. $b^2 - 4c$ diskriminantı, ancak ve ancak $c \le \frac{b^2}{4}$ olduğunda en az 0'dır. Yani kökü olan denklemler, $c = \frac{b^2}{4}$ eğrisinin üzerindeki ve altındaki noktalardır (@fig:qf-bc-plane). Eğrinin üzerindeki noktalarda kök çift katlıdır. Eğrinin yukarısında kök yoktur.

::: figure fig:qf-bc-plane {fig=s15-qf-bc-plane width=0.75}
Her $x^2 + bx + c = 0$ denklemi bir $(b, c)$ noktasıdır. $c = \frac{b^2}{4}$ eğrisinin üzerindeki ve altındaki noktalarda denklemin kökleri vardır, eğrinin üzerindeki noktalarda kök çift katlıdır. Eğrinin yukarısında kök yoktur. $(-4, 3)$ noktası eğrinin altındadır ve $x^2 - 4x + 3 = 0$ denkleminin kökleri 1 ve 3'tür.
:::

::: check chk:qf-discriminant
1. Diskriminantı hesaplayın ve kök sayısını söyleyin: (a) $x^2 - 3x - 10 = 0$ (b) $4x^2 + 4x + 1 = 0$ (c) $2x^2 - x + 3 = 0$.
2. $x^2 - 8x + c = 0$ denkleminin çift katlı kökü olması için $c$ kaç olmalıdır? Kök kaçtır?
3. $5x^2 + 17x - 2 = 0$ denkleminin neden iki kökü olduğunu hesaplamadan açıklayın.
4. $kx^2 + 2x + 1 = 0$ denkleminin tek bir kökü olması için $k$ kaç olmalıdır? ($k = 0$'ı unutmayın.)
:::
