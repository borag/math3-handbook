---
title: Parabol çizimi
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/04-par-sketching.md
source_hash: "daae1cfd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kabaca çizim, özenli bir çizim değildir. Biçimi ve önemli noktaları gösterir: yön, tepe noktası ve eksenleri kestiği noktalar. @thm:par-vertex ile bu noktaları bir değer tablosu olmadan bulabiliriz.

## Bir yöntem

::: example ex:par-sketch
$y = x^2 - 2x - 3$ parabolünü kabaca çizin (@fig:par-sketch).

1. Yön: $a = 1 > 0$, bu yüzden parabol yukarı doğru açılır.
2. Tepe noktası: $x = -\frac{-2}{2} = 1$ ve $y = 1 - 2 - 3 = -4$. Tepe noktası $(1, -4)$'tür ve eksen $x = 1$'dir.
3. $y$ eksenini kestiği nokta: $(0, -3)$.
4. $x$-kesenleri: $x^2 - 2x - 3 = (x - 3)(x + 1)$, bu yüzden kökler $-1$ ve $3$'tür. Noktalar $(-1, 0)$ ve $(3, 0)$'dır.
5. Simetrik nokta: $(0, -3)$ noktası simetri ekseninin 1 birim solundadır. Bu noktanın eksene göre simetriği olan $(2, -3)$ noktası eksenin 1 birim sağındadır ve o da grafiğin üzerindedir.
6. Bu beş noktadan geçen, $x = 1$ doğrusuna göre simetrik, düzgün ve U biçiminde bir eğri çizin.
:::

::: figure fig:par-sketch {fig=s15-par-sketch width=0.7}
$y = x^2 - 2x - 3$ parabolünün kabaca çizimi: tepe noktası $(1, -4)$, eksen $x = 1$, eksenleri kestiği noktalar $(-1, 0)$, $(3, 0)$ ve $(0, -3)$, simetrik nokta $(2, -3)$.
:::

Genel yöntemin adımları aynıdır.

1. Yönü $a$'nın işaretinden bulun.
2. Tepe noktasını bulun: $h = -\frac{b}{2a}$ ve yüksekliği, $h$ noktasındaki değerdir. $x = h$ eksenini kesikli çizgiyle çizin.
3. $y$ eksenini kestiği $(0, c)$ noktasını ve bu noktanın eksene göre simetriği olan $(2h, c)$ noktasını işaretleyin.
4. $D$'yi hesaplayın. $D \ge 0$ ise denklemi çözün ve $x$-kesenlerini işaretleyin.
5. Beşten az noktanız varsa bir değer tablosundan bir nokta ve onun simetriğini ekleyin.
6. Düzgün bir eğri çizin. Tepe noktasının yakınında eğri yataya yakındır; tepe noktasından uzakta diktir.

$(0, c)$ noktasının simetriği $(2h, c)$'dir, çünkü eksen $x = 0$ ile $x = 2h$ arasının tam ortasındadır.

::: example ex:par-sketch-surd
$y = -\frac12 x^2 + 2x + 1$ parabolünü kabaca çizin.

Parabol aşağı doğru açılır. Tepe noktasında $x = -\frac{2}{2 \cdot (-1/2)} = 2$ ve $y = -2 + 4 + 1 = 3$'tür. Yani tepe noktası $(2, 3)$'tür. Parabol, $y$ eksenini $(0, 1)$ noktasında keser. Bu noktanın eksene göre simetriği $(4, 1)$'dir. $x$-kesenleri için $-\frac12 x^2 + 2x + 1 = 0$ denklemini $-2$ ile çarpın: $x^2 - 4x - 2 = 0$. İndirgenmiş formül $x = 2 \pm \sqrt{6}$ verir, yani yaklaşık $-0.45$ ve $4.45$. Bu beş noktayı işaretleyin ve kemeri çizin.
:::

Kabaca bir çizim için $-0.45$ ve $4.45$ ondalık değerleri yeterlidir. Eksenleri kestiği noktalar sorulursa tam değerleri, yani $2 \pm \sqrt6$ değerlerini verin.

::: pitfall pit:par-pointed
Bir parabolün tepe noktasında köşe yoktur. Tepe noktasının yakınında eğri neredeyse yataydır. Tepe noktasında keskin bir V olan kabaca bir çizim, başka bir fonksiyonun grafiğidir.
:::

## Köklerden eksen

Polinom çarpanlarına ayrılmış biçimdeyse eksen daha kolay bulunur.

::: proposition prop:par-factored-axis (Köklerden eksen)
$a \ne 0$ olsun. $y = a(x - r)(x - s)$ parabolünün simetri ekseni, köklerin tam ortasındaki $x = \frac{r + s}{2}$ doğrusudur.
:::

::: proof
Açın: $a(x - r)(x - s) = ax^2 - a(r + s)x + ars$. Böylece $b = -a(r + s)$ olur ve @thm:par-vertex gereği eksen
$$ x = -\frac{b}{2a} = \frac{a(r + s)}{2a} = \frac{r + s}{2}. $$
:::

::: example ex:par-factored
$y = 2(x + 1)(x - 3)$ parabolünü kabaca çizin (@fig:par-factored).

Kökler $-1$ ve $3$'tür, bu yüzden eksen $x = \frac{-1 + 3}{2} = 1$'dir. Tepe noktasının yüksekliği $2(1 + 1)(1 - 3) = -8$'dir. $y$-keseni $2 \cdot 1 \cdot (-3) = -6$'dır ve $(0, -6)$ noktasının eksene göre simetriği $(2, -6)$'dır. $a = 2 > 0$ olduğu için parabol yukarı doğru açılır.
:::

::: figure fig:par-factored {fig=s15-par-factored width=0.7}
$y = 2(x + 1)(x - 3)$ parabolü. $x = 1$ ekseni, $-1$ ve $3$ köklerinin tam ortasındadır.
:::

@prop:par-factored-axis önermesinin daha genel bir biçimi vardır. Bir parabolün aynı yükseklikteki iki noktası simetri eksenine göre birbirinin simetriğidir. Bu yüzden eksen onların tam ortasındadır.

::: proposition prop:par-equal-values (Eşit değerler)
$a \ne 0$ olmak üzere $f(x) = ax^2 + bx + c$ olsun ve $p \ne q$ olsun. $f(p) = f(q)$ ise grafiğin simetri ekseni $x = \frac{p + q}{2}$'dir.
:::

::: proof
Çıkarın: $f(p) - f(q) = a(p^2 - q^2) + b(p - q) = (p - q)\bigl(a(p + q) + b\bigr)$. Bu 0'dır ve $p - q \ne 0$ olduğu için @thm:zp-zero-product gereği $a(p + q) + b = 0$ olur. Böylece $p + q = -\frac{b}{a}$ ve $\frac{p + q}{2} = -\frac{b}{2a}$ bulunur. @thm:par-vertex gereği bu, eksendir.
:::

::: example ex:par-equal-values
$y = ax^2 + bx + c$ parabolü $(-2, 5)$ ve $(6, 5)$ noktalarından geçiyor. O hâlde ekseni $x = \frac{-2 + 6}{2} = 2$'dir. $a$, $b$ ve $c$'yi bilmiyoruz ama ekseni biliyoruz.
:::

::: pitfall pit:par-mid-not-vertex
Köklerin orta noktası, tepe noktasının $x$-koordinatını verir. Yüksekliğini vermez. Yüksekliği bulmak için bu $x$ değerini polinomda yerine koyun.
:::

::: check chk:par-sketching
1. $y = x^2 + 4x$ ve $y = -x^2 + 4$ parabollerini kabaca çizin. Tepe noktasını ve eksenleri kestiği bütün noktaları işaretleyin.
2. $y = x^2 - 6x + 2$ parabolünün $y$ eksenini kestiği noktanın simetri eksenine göre simetriğini bulun.
3. $y = -3(x - 2)(x - 6)$ için ekseni ve tepe noktasını bulun.
4. Bir parabol $(1, 7)$ ve $(9, 7)$ noktalarından geçiyor. Ekseni bulun.
:::
