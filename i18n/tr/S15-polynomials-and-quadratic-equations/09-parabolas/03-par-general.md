---
title: Genel parabol
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/03-par-general.md
source_hash: "1c6c871c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^2 - 4x + 3$ denkleminin grafiği bir paraboldür, ama tepe noktası nerede? Denklem tepe noktası biçiminde değil. Bölüm 7, denklemi bu biçime getirmenin yolunu söyler: tam kareye tamamlama. Gerisini Kısım 2 yapar.

## $y = ax^2 + bx + c$ parabolünün tepe noktası

Tam kareye tamamlayın: $x^2 - 4x + 3 = (x - 2)^2 - 4 + 3 = (x - 2)^2 - 1$. Demek ki $y = x^2 - 4x + 3$ grafiği, $y = x^2$ grafiğinin 2 birim sağa ve 1 birim aşağı ötelenmiş hâlidir. Tepe noktası $(2, -1)$, ekseni $x = 2$ doğrusudur. Aynı adımlar her ikinci dereceden fonksiyon için işe yarar.

::: theorem thm:par-vertex (Genel parabol)
$a \ne 0$ olsun ve $D = b^2 - 4ac$ olsun. $y = ax^2 + bx + c$ grafiği, $y = ax^2$ grafiğinin ötelenmiş hâlidir. Bu grafik, şu özelliklere sahip bir paraboldür:

1. tepe noktası $\left(-\frac{b}{2a}, -\frac{D}{4a}\right)$, simetri ekseni $x = -\frac{b}{2a}$;
2. $a > 0$ ise yukarı, $a < 0$ ise aşağı açılır;
3. $y$-keseni $c$, yani $y$ eksenini kestiği nokta $(0, c)$;
4. $D > 0$ ise iki $x$-keseni, $D = 0$ ise bir $x$-keseni vardır, $D < 0$ ise hiç $x$-keseni yoktur. $x$-kesenleri, $ax^2 + bx + c = 0$ denkleminin kökleridir. Her $r$ kökü için grafik $x$ ekseniyle $(r, 0)$ noktasında kesişir.
:::

::: proof
@prop:cs-general-form gereği
$$ ax^2 + bx + c = a(x - h)^2 + k \quad\text{burada}\quad h = -\frac{b}{2a}, \quad k = c - \frac{b^2}{4a} = \frac{4ac - b^2}{4a} = -\frac{D}{4a}. $$
Böylece 1. ve 2. maddeler @prop:par-vertex-form önermesinden çıkar.

3. $x = 0$ için değer $a \cdot 0 + b \cdot 0 + c = c$'dir.

4. $(r, 0)$ noktası, ancak ve ancak $ar^2 + br + c = 0$ olduğunda, yani $r$ bir kök olduğunda grafiğin üzerindedir. @thm:qf-discriminant gereği denklemin $D > 0$ ise iki kökü, $D = 0$ ise bir kökü vardır, $D < 0$ ise hiç kökü yoktur.
:::

Demek ki her ikinci dereceden fonksiyonun grafiği bir paraboldür ve bu parabollerin hepsi $y = ax^2$ grafiklerinin kopyalarıdır. Aynı $a$ değerine sahip iki parabol eştir: biri, ötekinin ötelenmiş hâlidir.

::: example ex:par-vertex
$y = -2x^2 + 4x + 6$ parabolünün tepe noktasını, simetri eksenini ve eksenleri kestiği noktaları bulun.

Burada $a = -2$, $b = 4$, $c = 6$. Tepe noktasının $x$ değeri $-\frac{4}{2 \cdot (-2)} = 1$'dir. Yüksekliği, $x = 1$ için değerdir: $-2 + 4 + 6 = 8$. Yani tepe noktası $(1, 8)$, simetri ekseni $x = 1$'dir ve parabol aşağı açılır. $y$-keseni $6$'dır. $-2x^2 + 4x + 6 = 0$ denklemi $x^2 - 2x - 3 = 0$ denklemine, yani $(x - 3)(x + 1) = 0$ denklemine denktir. Demek ki $x$-kesenleri $-1$ ve $3$'tür.
:::

Örnekte tepe noktasının yüksekliğini $-\frac{D}{4a}$ ile değil, $f(1)$ değeri olarak bulduk. İkisi de aynı sayıyı verir: $D = 16 + 48 = 64$ ve $-\frac{64}{-8} = 8$. $x = -\frac{b}{2a}$ için değeri hesaplamak çoğu zaman daha kolaydır.

::: pitfall pit:par-vertex-sign
Tepe noktasının $x$ değeri eksi işaretli $-\frac{b}{2a}$'dır. $y = x^2 + 6x + 5$ için tepe noktası $x = -3$'tedir, $x = 3$'te değil. Tam kareye tamamlanmış hâlle kontrol edin: $(x + 3)^2 - 4$.
:::

## Altı resim

$a$'nın işareti yönü, $D$'nin işareti $x$-kesenlerinin sayısını verir. İkisi birlikte altı resim oluşturur (@fig:par-cases-up ve @fig:par-cases-down).

::: figure fig:par-cases-up {fig=s15-par-cases-up width=1}
$a > 0$ için üç durum: (a) $D > 0$, iki $x$-keseni; (b) $D = 0$, tepe noktası $x$ ekseni üzerinde; (c) $D < 0$, parabolün tamamı $x$ ekseninin yukarısında.
:::

::: figure fig:par-cases-down {fig=s15-par-cases-down width=1}
$a < 0$ için üç durum: (a) $D > 0$, iki $x$-keseni; (b) $D = 0$, tepe noktası $x$ ekseni üzerinde; (c) $D < 0$, parabolün tamamı $x$ ekseninin altında.
:::

\(c) resimleri, polinomun değerleri hakkında bir şey söyler. $a > 0$ ve $D < 0$ ise grafik $x$ ekseninin yukarısındadır, yani değerlerin hepsi pozitiftir. Bunu ispatlayalım.

::: proposition prop:par-sign (Kökü olmayan polinom)
$a \ne 0$ ve $D = b^2 - 4ac < 0$ olsun. O zaman her $x$ için $ax^2 + bx + c$ sayısı $a$ ile aynı işaretlidir.
:::

::: proof
@thm:par-vertex ispatındaki gibi $ax^2 + bx + c = a(x - h)^2 + k$ yazın; burada $k = -\frac{D}{4a}$'dır. O zaman
$$ \frac{ax^2 + bx + c}{a} = (x - h)^2 + \frac{k}{a} = (x - h)^2 - \frac{D}{4a^2}. $$
Burada $(x - h)^2 \ge 0$ ve $-\frac{D}{4a^2} > 0$ olur, çünkü $D < 0$ ve $4a^2 > 0$. Böylece bölüm pozitiftir ve $ax^2 + bx + c$ sayısı $a$ ile aynı işaretlidir.
:::

Örneğin her $x$ için $x^2 - x + 1 > 0$ olur, çünkü $a = 1 > 0$ ve $D = 1 - 4 = -3 < 0$. Her $x$ için $-2x^2 + 3x - 5 < 0$ da olur, çünkü $a < 0$ ve $D = 9 - 40 < 0$.

::: example ex:par-which-picture
Her grafik hangi resme uyar? Çizmeyin.

(a) $y = 3x^2 - x - 2$: $a > 0$, $D = 1 + 24 = 25 > 0$. Yukarı açılır, iki $x$-keseni vardır.

(b) $y = -x^2 + 6x - 9$: $a < 0$, $D = 36 - 36 = 0$. Aşağı açılır, tepe noktası $x$ ekseni üzerinde, $(3, 0)$'dadır.

(c) $y = -x^2 + 2x - 5$: $a < 0$, $D = 4 - 20 < 0$. Aşağı açılır, $x$ ekseninin altındadır.
:::

::: pitfall pit:par-c-not-vertex
$c$ sayısı, parabolün $y$ ekseniyle kesiştiği yüksekliktir, tepe noktasının yüksekliği değil. İkisi yalnızca $b = 0$ olduğunda eşittir. $y = x^2 - 4x + 3$ için $y$-keseni 3'tür, ama tepe noktasının yüksekliği $-1$'dir.
:::

::: check chk:par-general
1. Tepe noktasını ve simetri eksenini bulun: (a) $y = x^2 + 8x + 10$ (b) $y = -x^2 + 2x + 3$ (c) $y = 2x^2 - 6x$.
2. $y = x^2 - 2x - 8$ parabolünün eksenleri kestiği bütün noktaları bulun.
3. $y = 2x^2 + 4x + 5$ grafiği altı resimden hangisine uyar? Değerleri hakkında ne söyleyebilirsiniz?
4. $y = x^2 + bx + 7$ parabolünün tepe noktası $x = 3$'tedir. $b$'yi ve tepe noktasının yüksekliğini bulun.
:::
