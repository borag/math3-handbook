---
title: "$f(x)$ gösterimi"
source: content/S17-functions-and-graphs/01-function-machine/02-dom-notation.md
source_hash: "7b3f95f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x)$ adı kısadır ve çok bilgi taşır. $f$ fonksiyonunu, $x$ girdisini ve çıktıyı bir arada gösterir. Bu kısımda onu okumayı, içine sayılar ve ifadeler koymayı ve en sık yapılan yanlış okumadan kaçınmayı öğreneceksiniz.

## Değerler

$f$ bir fonksiyon ve $a$ onun tanım kümesinin bir elemanı olsun. $f(a)$ çıktısına $a$'da bu **fonksiyonun değeri** denir; kısaca $f$'nin $a$'daki değeri deriz. $f(a)$ ifadesini “$f$ $a$” ya da “$f$'nin $a$'daki değeri” diye okuruz. Parantez çarpım anlamına gelmez: $f(a)$, $f$ çarpı $a$ değildir.

::: example ex:dom-values
Her gerçek $x$ için $f(x) = x^2 - 2x$ olsun. O zaman
$$ f(3) = 9 - 6 = 3, \qquad f(-1) = 1 + 2 = 3, \qquad f(0) = 0, \qquad f\left(\tfrac12\right) = \tfrac14 - 1 = -\tfrac34. $$
3 ve $-1$ girdileri aynı 3 değerini verir. $f$'nin grafiğinde (@fig:dom-height), $f(a)$ değeri grafiğin $x$ ekseninin $a$ noktası üzerindeki yüksekliğidir. Negatif bir değer, eksenin altındaki bir derinliktir.
:::

::: figure fig:dom-height {fig=s17-dom-height width=0.8}
$f(x) = x^2 - 2x$ fonksiyonunun grafiği. $f(3) = 3$ değeri grafiğin 3 üzerindeki yüksekliğidir, $f(-1) = 3$ ise $-1$ üzerindeki yüksekliktir. $f\left(\frac12\right) = -\frac34$ değeri eksenin altındaki bir derinliktir.
:::

Kuraldaki $x$ harfi yalnızca bir yer tutucudur. $f(x) = x^2 - 2x$, $f(t) = t^2 - 2t$ ve $f(u) = u^2 - 2u$ kuralları tek bir fonksiyonu anlatır. Kuralı boş bir kutuyla da yazabiliriz:
$$ f(\square) = \square^2 - 2\,\square. $$
Bir değer bulmak için her kutuya aynı şeyi koyarız.

## Girdi olarak ifadeler

Kutuya yalnızca bir sayı değil, bir ifade de koyabiliriz. O zaman değer de bir ifade olur.

::: example ex:dom-substitute
Yine $f(x) = x^2 - 2x$ olsun. İfadeyi $x$'in bulunduğu her yere parantezle koyun.

(a) $f(a + 1) = (a + 1)^2 - 2(a + 1) = a^2 + 2a + 1 - 2a - 2 = a^2 - 1$.

(b) $f(2x) = (2x)^2 - 2(2x) = 4x^2 - 4x$.

(c) $f(-x) = (-x)^2 - 2(-x) = x^2 + 2x$.

(d) $f(x + h) = (x + h)^2 - 2(x + h) = x^2 + 2xh + h^2 - 2x - 2h$.
:::

Parantezler önemlidir. Onlar olmazsa $f(-x)$ yanlışlıkla $-x^2 - 2 \cdot -x$ olabilir ve ilk terim yanlış çıkar. $-x$'in karesi $(-x)^2 = x^2$'dir, $-x^2$ değil.

::: pitfall pit:dom-not-linear ($f(a + b)$, $f(a) + f(b)$ değildir)
Çoğu fonksiyon için $f(a + b)$, $f(a) + f(b)$'den farklıdır. $f(x) = x^2$ için $f(1 + 2) = f(3) = 9$ buluruz ama $f(1) + f(2) = 1 + 4 = 5$'tir. Aynı biçimde $f(2x)$ genellikle $2f(x)$ değildir: burada $f(2x) = 4x^2$. Fonksiyonu bir toplamın terimlerine ya da bir çarpımın çarpanlarına dağıtmayın. Bunun yerine girdinin tamamını kurala koyun.
:::

Bazı fonksiyonlar bu özelliğe sahiptir. Sonraki önerme, doğrusal kurallar arasında bu özelliğe sahip olanların hepsini bulur.

::: proposition prop:dom-additive (Toplamı koruyan doğrusal kurallar)
$m$ ve $c$ sayılar olsun ve her gerçek $x$ için $f(x) = mx + c$ olsun. O zaman
$$ f(a + b) = f(a) + f(b) $$
eşitliği, bütün gerçek $a$ ve $b$ sayıları için ancak ve ancak $c = 0$ olduğunda sağlanır. $c = 0$ ise bütün gerçek $k$ ve $a$ için $f(ka) = k f(a)$ de sağlanır.
:::

::: proof
Bütün $a$ ve $b$ için
$$ f(a + b) - f(a) - f(b) = m(a + b) + c - (ma + c) - (mb + c) = -c. $$
$c = 0$ ise fark bütün $a$ ve $b$ için 0'dır, yani denklem sağlanır. $c \ne 0$ ise fark bütün $a$ ve $b$ için $-c \ne 0$'dır, yani denklem sağlanmaz, örneğin $a = b = 0$ için. Son olarak $c = 0$ ise $f(ka) = mka = k(ma) = k f(a)$ olur.
:::

Demek ki $x \mapsto 3x$ fonksiyonu toplamlara saygı gösterir, $x \mapsto 3x + 1$ ise göstermez: $f(0 + 0) = 1$ ama $f(0) + f(0) = 2$.

## Bir fonksiyonun değişimi

$f(x + h) - f(x)$ ifadesi, girdi $x$'ten $x + h$'ye değiştiğinde değerin değişimidir. $h$'ye bölünürse girdinin her birimi başına düşen değişimi verir.

::: example ex:dom-difference
$f(x) = x^2$ ve $h \ne 0$ olsun. O zaman
$$ \frac{f(x + h) - f(x)}{h} = \frac{x^2 + 2xh + h^2 - x^2}{h} = \frac{2xh + h^2}{h} = 2x + h. $$
$x = 1$ ve $h = 2$ için bu $4$'tür. $(1, 1)$ ve $(3, 9)$ noktaları grafik üzerindedir ve bunlardan geçen doğrunun eğimi $\frac{9 - 1}{3 - 1} = 4$'tür (@fig:dom-secant).
:::

::: figure fig:dom-secant {fig=s17-dom-secant width=0.8}
$y = x^2$ grafiği ve onun $(1, 1)$ ile $(3, 9)$ noktalarından geçen doğru. Girdi $h = 2$ birim, değer $8$ birim artar ve doğrunun eğimi $\frac{8}{2} = 4 = 2 \cdot 1 + 2$'dir.
:::

Demek ki bu fark bölümü, grafiğin iki noktasından geçen doğrunun eğimidir. S14, Bölüm 2'de bir doğrunun eğimi her nokta çifti için aynıydı. $y = x^2$ için $2x + h$ eğimi noktalara bağlıdır: grafik bir doğru değildir. N1'in diferansiyel hesabı, $h$ 0'a yaklaşırken bu fark bölümünü inceler.

## $f(x) = c$ denklemini çözmek

Bir değer sorusu girdiden çıktıya gider. Ters soru çıktıdan girdilere gider: hangi $x$ için $f(x) = c$ olur?

::: example ex:dom-solve
$f(x) = x^2 - 2x$ olsun. Hangi girdiler 3 değerini verir? $x^2 - 2x = 3$ denklemini, yani $x^2 - 2x - 3 = 0$ ya da $(x - 3)(x + 1) = 0$ denklemini çözeriz. S15, Bölüm 6'daki sıfır çarpım özelliği $x = 3$ ya da $x = -1$ verir. Bu, @ex:dom-values ile uyuşur. Hangi girdiler $-2$ verir? $x^2 - 2x + 2 = 0$ denkleminin diskriminantı $4 - 8 < 0$'dır, bu yüzden hiçbir girdi $-2$ vermez.
:::

Ters sorunun hiç cevabı olmayabilir, bir cevabı olabilir ya da birçok cevabı olabilir. Bu bir kusur değildir: fonksiyon tanımı her girdi için bir çıktı ister, her çıktı için bir girdi istemez.

## Sözcüklerle fonksiyonlar

Bir fonksiyonun formüle ihtiyacı yoktur. Kuralı bir cümle olabilir, yeter ki cümle her girdi için tek bir çıktı versin.

::: example ex:dom-divisors
Her pozitif tam sayı $n$ için $d(n)$, $n$'nin pozitif bölenlerinin sayısı olsun. 12'nin bölenleri 1, 2, 3, 4, 6 ve 12'dir, yani $d(12) = 6$. Ayrıca $d(1) = 1$, $d(7) = 2$ ve $d(9) = 3$. Tanım kümesi pozitif tam sayılar kümesidir. $d(n) = 2$ değeri, $n$'nin bir asal sayı olduğu anlamına gelir. $d(n)$'yi veren basit bir formül yoktur ama cümle eksiksiz bir kuraldır.
:::

::: example ex:dom-fare
Bir taksi başlangıçta 10 lira ve her kilometre ya da kilometrenin başlanmış kısmı için 2 lira alır. 3 km'lik bir yolculuk $10 + 2 \cdot 3 = 16$ lira tutar. 3.2 km'lik bir yolculuk 4 başlanmış kilometre sayılır ve 18 lira tutar. Ücret, mesafenin bir fonksiyonudur. Kuralı “başlanmış” sözcüğünü içeren bir cümledir. Bölüm 4 bu tür kuralları tavan fonksiyonuyla yazar.
:::

::: check chk:dom-notation
1. $g(x) = 3 - x^2$ olsun. $g(2)$, $g(-2)$, $g(0.5)$ ve $g(a - 1)$ değerlerini bulun.
2. $f(x) = 2x + 5$ için $f(1 + 4)$ ile $f(1) + f(4)$'ü karşılaştırın. Farkı @prop:dom-additive ile açıklayın.
3. $f(x) = 3x^2$ ve $h \ne 0$ için $\frac{f(x + h) - f(x)}{h}$ ifadesini sadeleştirin.
4. $g(x) = 3 - x^2$ için hangi girdiler $-6$ değerini verir? Hangileri 4 değerini verir?
:::
