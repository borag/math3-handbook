---
title: Her ikinci dereceden denklemi çözmek
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/04-cs-solving.md
source_hash: "68ea475a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, [[quadratic-equation|ikinci dereceden denklemleri]] çarpanlarına ayırarak çözdü. Bu yöntem bir çarpanlara ayırma ister ve birçok polinomun tam sayılarla böyle bir ayrılışı yoktur, örneğin $x^2 + 6x + 4$. Tam kareye tamamlama çarpanlara ayırma istemez. Her ikinci dereceden denklemi çözer.

## Yöntem

$a \ne 0$ olmak üzere $ax^2 + bx + c = 0$ denklemini çözmek için:

1. $a \ne 1$ ise iki tarafı $a$'ya bölün.
2. Sabit terimi sağ tarafa taşıyın.
3. $x$'in katsayısının yarısının karesini iki tarafa ekleyin.
4. Sol tarafı bir parantezin karesi olarak yazın ve sağ tarafı sadeleştirin.
5. $(x + h)^2 = k$ denklemini @prop:cs-shifted-square ile çözün.
6. Çözümleri ilk denklemde kontrol edin.

1\. adımdan 4. adıma kadar olan adımlar denklemi değiştirir ama çözümlerini değiştirmez. Bunu aşağıda ispatlıyoruz. Önce yöntemi kullanalım.

::: example ex:cs-solve-whole
$x^2 - 4x - 12 = 0$ denklemini çözün.

2\. adım: $x^2 - 4x = 12$. 3. adım: $-4$'ün yarısı $-2$'dir ve $(-2)^2 = 4$. Böylece $x^2 - 4x + 4 = 16$. 4. adım: $(x - 2)^2 = 16$. 5. adım: $x - 2 = \pm 4$, yani $x = 6$ ya da $x = -2$.

6\. adım: $36 - 24 - 12 = 0$ ve $4 + 8 - 12 = 0$. $(x - 6)(x + 2)$ çarpanlarına ayırması aynı kökleri verir.
:::

::: example ex:cs-solve-surd
$x^2 + 6x + 4 = 0$ denklemini çözün.

$x^2 + 6x = -4$, yani $x^2 + 6x + 9 = 5$ ve $(x + 3)^2 = 5$. Böylece $x + 3 = \pm\sqrt{5}$ ve $x = -3 \pm \sqrt{5}$.

Ondalık gösterimle $x \approx -0.76$ ya da $x \approx -5.24$. $x = -3 + \sqrt{5}$ için kontrol: $x^2 = 9 - 6\sqrt{5} + 5 = 14 - 6\sqrt{5}$ ve $6x = -18 + 6\sqrt{5}$. Böylece $x^2 + 6x + 4 = 14 - 18 + 4 = 0$.
:::

::: example ex:cs-solve-fraction
$2x^2 - 3x - 1 = 0$ denklemini çözün.

1\. adım: $x^2 - \frac{3}{2}x - \frac{1}{2} = 0$. 2. adım: $x^2 - \frac{3}{2}x = \frac{1}{2}$. 3. adım: $-\frac{3}{2}$'nin yarısı $-\frac{3}{4}$'tür ve karesi $\frac{9}{16}$'dır. 4. adım: $\left(x - \frac{3}{4}\right)^2 = \frac{1}{2} + \frac{9}{16} = \frac{17}{16}$. 5. adım:
$$ x - \frac{3}{4} = \pm\frac{\sqrt{17}}{4}, \quad\text{yani}\quad x = \frac{3 \pm \sqrt{17}}{4}. $$
Ondalık gösterimle $x \approx 1.78$ ya da $x \approx -0.28$.
:::

::: example ex:cs-solve-none
$x^2 - 2x + 5 = 0$ denklemini çözün.

$x^2 - 2x = -5$, yani $x^2 - 2x + 1 = -4$ ve $(x - 1)^2 = -4$. Bir karenin değeri hiçbir zaman negatif olmaz, bu yüzden denklemin çözümü yoktur.
:::

::: example ex:cs-solve-double
$4x^2 - 12x + 9 = 0$ denklemini çözün.

1\. adım: $x^2 - 3x + \frac{9}{4} = 0$. Burada sol taraf zaten bir karedir: $\left(x - \frac{3}{2}\right)^2 = 0$. Böylece tek bir çözüm vardır: $x = \frac{3}{2}$. Ayrıca $4x^2 - 12x + 9 = (2x - 3)^2$ olduğunu da görebilirdik. Bu, Bölüm 5'teki bir [[perfect-square-trinomial|tam kare üç terimlidir]].
:::

Bu beş örnek bütün olası sonuçları gösterir. Tam sayı olan iki kök, kareköklü iki kök, tek kök ya da hiç kök olabilir. 1. adımdaki kesirler bir sorun değildir, yalnızca daha çok işlem demektir.

## Adımlar çözümleri neden korur

İki denklemin çözümleri aynıysa bu denklemlere *denk* denir. Yöntemin her adımı, iki nedenden biriyle denk bir denklem verir. İki tarafa aynı sayıyı ekleriz ya da iki tarafı 0 olmayan aynı sayıyla çarparız. İki işlemin de tersi yapılabilir: sayıyı yeniden çıkarırız ya da yeniden ona böleriz. Bu yüzden yeni denklemin her çözümü eski denklemin de çözümüdür, tersi de doğrudur. 4. adım yalnızca sol tarafı, @thm:cs-complete ile başka bir biçimde yazar.

Sonucu genel denklem için toplayalım.

::: proposition prop:cs-equivalent (Bir denklemin tam kareye tamamlanmış hâli)
$a \ne 0$ olsun. $ax^2 + bx + c = 0$ denkleminin çözümleri, aşağıdaki denklemin çözümleriyle aynıdır:
$$ \left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}. $$ {#eq:cs-equivalent}
:::

::: proof
| Adım | Gerekçe |
|---|---|
| $ax^2 + bx + c = 0$ | verilen denklem |
| $x^2 + \frac{b}{a}x + \frac{c}{a} = 0$ | iki tarafı $a \ne 0$'a bölün |
| $x^2 + \frac{b}{a}x = -\frac{c}{a}$ | iki taraftan $\frac{c}{a}$ çıkarın |
| $x^2 + \frac{b}{a}x + \frac{b^2}{4a^2} = \frac{b^2}{4a^2} - \frac{c}{a}$ | iki tarafa $\left(\frac{b}{2a}\right)^2$ ekleyin |
| $\left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}$ | solda @thm:cs-complete; sağda $\frac{c}{a} = \frac{4ac}{4a^2}$ |
:::

$a \ne 0$ olduğundan $4a^2$ paydası pozitiftir. Bu yüzden sağ tarafın işareti $b^2 - 4ac$'nin işaretidir. @prop:cs-shifted-square ile birlikte bu sayı, denklemin iki kökünün, tek kökünün ya da hiç kökünün olduğunu belirler. Bölüm 8 bu sonucu tam olarak çıkarır ve @eq:cs-equivalent denklemini köklerin formülüne dönüştürür.

::: pitfall pit:cs-skip-check
Yöntemin birçok adımı vardır ve birindeki bir hata cevabı değiştirir. Sonda yapılan bir kontrol hataların çoğunu bulur. Kareköklü kökler için kontrol zaman alır ama ondalık gösterimle kontrol hızlıdır: @ex:cs-solve-fraction için $2 \cdot 1.78^2 - 3 \cdot 1.78 - 1 \approx 0.0$.
:::

## Bir dikdörtgen ve bir çerçeve

Bölüm 6'daki birçok problem çarpanlarına ayrılmayan denklemlere götürür. Tam kareye tamamlama bunları çözer.

::: example ex:cs-rectangle
Dikdörtgen biçimindeki bir tarlanın uzun kenarı kısa kenarından 4 m uzundur ve alanı $60\ \text{m}^2$'dir. Kenarlarını bulun.

Genişliğe $x$ m deyin. O zaman $x(x + 4) = 60$, yani $x^2 + 4x = 60$. 4 ekleyin: $(x + 2)^2 = 64$. Böylece $x + 2 = 8$ ya da $x + 2 = -8$ ve $x = 6$ ya da $x = -10$. Genişlik pozitiftir, bu yüzden tarla 6 m genişliğinde ve 10 m uzunluğundadır. Kontrol: $6 \cdot 10 = 60$.
:::

::: example ex:cs-garden
Kenarı 10 m olan kare bir bahçenin iki kenarı boyunca, L harfi gibi, genişliği her yerde $x$ m olan bir yol yapılıyor. Yolla birlikte bahçe, alanı $150\ \text{m}^2$ olan bir karedir. Yol ne kadar geniştir?

Yeni karenin kenarı $10 + x$'tir, yani $(10 + x)^2 = 150$. Böylece $10 + x = \pm\sqrt{150} = \pm 5\sqrt{6}$. Yalnızca pozitif kök pozitif bir genişlik verir: $x = 5\sqrt{6} - 10 \approx 2.25$. Yolun genişliği yaklaşık 2.25 m'dir.
:::

Bu bahçenin denklemi zaten bir kareydi. Bir sonraki problem için yöntemin tamamı gerekir.

## Altın dikdörtgen

Kenarları $x$ ve 1 olan bir dikdörtgen alın, $x > 1$ olsun. Kenarı 1 olan bir kareyi kesip çıkarın (@fig:cs-golden). Geriye kalan parça, kenarları 1 ve $x - 1$ olan bir dikdörtgendir. Küçük dikdörtgen hangi $x$ için büyüğüyle aynı şekle sahiptir? Aynı şekil, uzun kenarın kısa kenara oranının aynı olması demektir.

::: figure fig:cs-golden {fig=s15-cs-golden width=0.65}
$x \times 1$ boyutlarında bir dikdörtgen. Solda kenarı 1 olan bir kare kesilir ve kenarları $x - 1$ ve 1 olan bir dikdörtgen kalır. İki dikdörtgen, $\frac{x}{1} = \frac{1}{x - 1}$ olduğunda aynı şekle sahiptir, yani $x^2 - x - 1 = 0$ ve $x = \frac{1 + \sqrt{5}}{2} \approx 1.618$.
:::

Büyük dikdörtgende oran $\frac{x}{1} = x$'tir. Küçük dikdörtgende oran $\frac{1}{x - 1}$'dir, çünkü aradığımız $x$ için $x - 1 < 1$'dir. Bu yüzden
$$ x = \frac{1}{x - 1}. $$
İki tarafı 0 olmayan $x - 1$ ile çarpın: $x^2 - x = 1$. Tam kareye tamamlayın: $-1$'in yarısı $-\frac{1}{2}$'dir, yani
$$ \left(x - \frac{1}{2}\right)^2 = 1 + \frac{1}{4} = \frac{5}{4}, \quad\text{ve}\quad x = \frac{1}{2} \pm \frac{\sqrt{5}}{2}. $$
Negatif kök $\frac{1 - \sqrt{5}}{2} \approx -0.618$ bir uzunluk değildir. Pozitif kök
$$ x = \frac{1 + \sqrt{5}}{2} \approx 1.618. $$
Bu sayı *altın oran*dır. Kenarları bu oranda olan dikdörtgene altın dikdörtgen denir. Ondan bir kare kesersek geriye yine bir altın dikdörtgen kalır. Ondan da bir kare kesebiliriz ve bu sonsuza dek sürer. @exr:cs-continued aynı sayıyı başka bir yolla bulur.

Kontrol: $x - 1 = \frac{\sqrt{5} - 1}{2}$ ve $x(x - 1) = \frac{(\sqrt{5} + 1)(\sqrt{5} - 1)}{4} = \frac{5 - 1}{4} = 1$. Böylece $x = \frac{1}{x - 1}$ olur, istediğimiz de budur.

::: check chk:cs-solving
1. Tam kareye tamamlayarak çözün: (a) $x^2 + 2x - 8 = 0$ (b) $x^2 - 8x + 13 = 0$ (c) $3x^2 + 6x - 1 = 0$.
2. $x^2 + 4x + 9 = 0$ denkleminin çözümü olmadığını gösterin.
3. Ardışık iki tek sayının çarpımı 143'tür. Sayıları bulun.
4. Yöntemin hangi adımları yanlış bir çözüm ekleyebilir? Hiçbirinin neden eklemediğini açıklayın.
:::
