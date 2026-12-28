---
title: Bir noktadaki türev
source: content/N1-calculus/07-derivative/01-der-definition.md
source_hash: "9ee93c1a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$, $a$ noktasını içeren bir açık aralıkta tanımlı olsun. $a + h$ aralıkta kalacak biçimde bir $h \ne 0$ adımı için, grafiğin $(a, f(a))$ ve $(a + h, f(a + h))$ noktalarından geçen doğrunun eğimi şudur:
$$ \frac{f(a + h) - f(a)}{h} . $$
Bu, $f$ fonksiyonunun $a$ noktasında $h$ adımıyla **fark bölümü**dür (difference quotient): grafiğin düşey değişiminin yatay değişime bölümüdür, @fig:der-difference-quotient içindeki gibi. $f$ fonksiyonunun $a$ ile $a + h$ arasındaki ortalama değişim oranıdır. Fark bölümü, 0'a yakın her $h \ne 0$ için tanımlıdır; $h = 0$ için tanımlı değildir, orada $0/0$ olur. Bu yüzden değeri $h = 0$ “noktasında” ancak bir limit olabilir, @def:function-limit anlamında.

::: figure fig:der-difference-quotient {fig=n1-difference-quotient width=0.8}
Fark bölümü, $(a, f(a))$ ve $(a + h, f(a + h))$ noktalarından geçen kesen doğrunun eğimidir: $f(a + h) - f(a)$ düşey değişiminin $h$ yatay değişimine bölümü. $h < 0$ için ikinci nokta $a$'nın solunda yer alır ve fark bölümü yine iki noktadan geçen doğrunun eğimidir.
:::

::: definition def:derivative (Türev)
$f$, $a$ noktasını içeren bir açık aralıkta tanımlı olsun. $f$ fonksiyonunun $a$ noktasındaki **türev**i (derivative) şu limittir:
$$ f'(a) = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h} , $$ {#eq:der-derivative}
bu limit varsa.
:::

::: lean def:derivative
:::

::: definition def:differentiable-at (Bir noktada türevlenebilir)
@eq:der-derivative içindeki limit varsa, yani $f$ fonksiyonunun $a$ noktasında türevi varsa, $f$ fonksiyonu $a$ noktasında **türevlenebilir**dir (differentiable).
:::

::: lean def:differentiable-at
:::

$x = a + h$ alınırsa aynı limit şudur:
$$ f'(a) = \lim_{x \to a} \frac{f(x) - f(a)}{x - a} , $$
ve iki biçimi yan yana kullanırız. Türev bir sayıdır. Grafiğin $(a, f(a))$ noktasındaki eğimidir ve $f$ fonksiyonunun $a$ noktasındaki değişim hızıdır. $f(t)$ bir cismin $t$ anındaki konumuysa, $f'(t)$ türevi onun hızıdır.

::: example ex:der-from-definition (Tanımdan türevler)
1. $f(x) = c$ sabit fonksiyonunun fark bölümü her $h \ne 0$ için $(c - c)/h = 0$'dır, yani $f'(a) = 0$.
2. $f(x) = mx + c$ doğrusal fonksiyonunun fark bölümü $mh/h = m$'dir, yani her $a$ için $f'(a) = m$.
3. $f(x) = x^2$ için fark bölümü, $h \ne 0$ olmak üzere $\big((a + h)^2 - a^2\big)/h = (2ah + h^2)/h = 2a + h$'dır ve $2a$'ya yakınsar. Yani $f'(a) = 2a$.
4. $f(x) = x^3$ için fark bölümü $3a^2 + 3ah + h^2$'dir ve $3a^2$'ye yakınsar.
5. $f(x) = 1/x$ ve $a \ne 0$ için $|h| < |a|$ alın; böylece $a + h \ne 0$ olur. O zaman
$$ \frac{1}{h} \Big( \frac{1}{a + h} - \frac{1}{a} \Big) = \frac{a - (a + h)}{h \, a (a + h)} = \frac{-1}{a(a + h)} , $$
ve bu, @prop:cont-limit-algebra ile $-1/a^2$'ye yakınsar. Yani $f'(a) = -1/a^2$.
6. $f(x) = \sqrt x$ ve $a > 0$ için $|h| < a$ alın. Payı ve paydayı $\sqrt{a + h} + \sqrt a$ ile çarparız:
$$ \frac{\sqrt{a + h} - \sqrt a}{h} = \frac{(a + h) - a}{h \big(\sqrt{a + h} + \sqrt a\big)} = \frac{1}{\sqrt{a + h} + \sqrt a} . $$
Karekök $a$ noktasında süreklidir (@ex:cont-sqrt), bu yüzden fark bölümü $1/(2\sqrt a)$'ya yakınsar.
:::

Dördüncü durumda, $a = 1$ için fark bölümü $3 + 3h + h^2$'dir. Tablo, 0'ın iki yanındaki bazı adımlar için değerlerini veriyor.

| $h$ | $0.1$ | $0.01$ | $0.001$ | $-0.001$ | $-0.01$ | $-0.1$ |
| --- | --- | --- | --- | --- | --- | --- |
| fark bölümü | $3.31$ | $3.0301$ | $3.003001$ | $2.997001$ | $2.9701$ | $2.71$ |

Değerler $h > 0$ için 3'e yukarıdan, $h < 0$ için aşağıdan yaklaşır. Bu türden bir tablo limiti düşündürür, örneğin cebiri ise onu ispatlar. Bir program ile verilen bir fonksiyon için yalnızca tablo vardır; @exr:der-quotient-compute, bu durumda yuvarlama hatalarının adımın ne kadar küçük olabileceğini sınırladığını gösterir.

Girişteki düşen taş için $s(t) = 5t^2$, üçüncü duruma göre $s'(t) = 10t$ verir. Böylece 1 anındaki hız, ortalamaların düşündürdüğü gibi saniyede 10 metredir.

::: definition def:tangent-line (Teğet doğru)
$f$, $a$ noktasında türevlenebilir olsun. $f$ fonksiyonunun grafiğine $(a, f(a))$ noktasındaki **teğet doğru** (tangent line), bu noktadan geçen ve eğimi $f'(a)$ olan doğrudur:
$$ y = f(a) + f'(a)(x - a) . $$
:::

::: lean def:tangent-line
:::

$f(x) = x^3$ için $a = 1$ noktasında teğet doğru $y = 1 + 3(x - 1) = 3x - 2$'dir. Doğru, grafiği bir kez daha keser: $x^3 - 3x + 2 = (x - 1)^2 (x + 2)$, yani doğru ve grafik $x = 1$ ve $x = -2$ noktalarında kesişir. $(x - 1)^2$ çift çarpanı bir teğetin cebirsel işaretidir; Bölüm 9 bunu bir temas mertebesi olarak kesinleştirir.

::: pitfall pit:der-tangent-touch
Okulda bir çembere teğet, çemberle tek noktada buluşan ve çemberin bir yanında kalan bir doğrudur. Grafikler için bu iki özellik de bozulabilir. $x^3$ grafiğinin 1 noktasındaki teğeti, grafiği $-2$ noktasında bir kez daha keser. $x^3$ grafiğinin 0 noktasındaki teğeti $y = 0$ doğrusudur ve grafik onu keser: $x < 0$ için doğrunun altında, $x > 0$ için üstündedir. Teğet doğrunun tanımı $f'(a)$ eğimidir, başka hiçbir şey değil.
:::

Bir fonksiyonun bir aralığın her noktasında türevi olabilir. O zaman türevin kendisi bir fonksiyondur.

::: definition def:differentiable-on (Bir aralıkta türevlenebilir)
$f$, bir açık $I$ aralığında tanımlı olsun. $f$ fonksiyonu $I$ aralığının her noktasında türevlenebilirse $I$ aralığında **türevlenebilir**dir. O zaman $x$ noktasında $f'(x)$ değerini alan $f' : I \to \mathbb{R}$ fonksiyonu, $f$ fonksiyonunun $I$ üzerindeki türevidir. Kapalı bir $[a, b]$ aralığında $f$ fonksiyonu, $(a, b)$ üzerinde türevlenebilirse ve
$$ f'_+(a) = \lim_{h \to 0^+} \frac{f(a + h) - f(a)}{h} , \qquad f'_-(b) = \lim_{h \to 0^-} \frac{f(b + h) - f(b)}{h} $$
tek yönlü limitleri varsa türevlenebilirdir. Bunlar $a$ noktasındaki sağ türev ve $b$ noktasındaki sol türevdir.
:::

::: lean def:differentiable-on
:::

Yani $\mathbb{R}$ üzerinde $(x^2)' = 2x$ ve $(-\infty, 0)$ ile $(0, \infty)$ aralıklarının her birinde $(1/x)' = -1/x^2$ olur. Leibniz, $f$ fonksiyonunun türevini $\frac{df}{dx}$ ve $y = f(x)$ için $\frac{dy}{dx}$ olarak da yazdı. Bu gösterim fark bölümünü, yani $f$ fonksiyonunun küçük bir değişiminin $x$ değişkeninin küçük bir değişimine bölümünü anımsatır, ama tek bir semboldür ve bir kesir değildir. Bu gösterimde $\frac{d}{dx} x^3 = 3x^2$ ve $x > 0$ için $\frac{d}{dx}\sqrt x = \frac{1}{2\sqrt x}$ olur.

@fig:der-derivative-graph, bir fonksiyonu türevinin üstünde çiziyor. $f'$ grafiği, $f$ grafiğinin her noktadaki eğimini kaydeder. Grafik yükseldiği yerde pozitif, alçaldığı yerde negatif, teğetin yatay olduğu üç noktada 0'dır. Bölüm 8, $f'$ işareti ile $f$ fonksiyonunun yükselip alçalması arasındaki bağı ispatlar.

::: figure fig:der-derivative-graph {fig=n1-derivative-graph width=0.8}
Üstte $f(x) = x^4 - 2x^2$ fonksiyonunun grafiği. Altta, aynı $x$ ekseninde, @prop:power-rule ile bulunan türevi $f'(x) = 4x^3 - 4x$. Noktalar, $f$ fonksiyonunun teğetinin yatay ve $f'$ fonksiyonunun 0 olduğu $x = -1, 0, 1$ noktalarını gösteriyor. Bu noktaların arasında $f'$ tek bir işaret taşır ve $f$ yükselir ya da alçalır.
:::

::: check chk:der-definition
1. $f(x) = x^2 - 3x$ için $f'(2)$ değerini tanımdan hesaplayın.
2. $1/x$ grafiğine $(2, \tfrac12)$ noktasındaki teğet doğruyu bulun.
3. $f(x) = |x - 1| + x$ için 1 noktasındaki sağ ve sol türevi hesaplayın.
:::
