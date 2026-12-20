---
title: Alıştırmalar
source: content/N1-calculus/08-mean-value/exercises.md
source_hash: "fa44e07d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mvt-extrema-practice {level=1}
Her fonksiyonun verilen aralıktaki en büyük ve en küçük değerini ve bu değerleri aldığı noktaları bulun.

1. $[0, 4]$ üzerinde $x^3 - 6x^2 + 9x$.
2. $[1, 4]$ üzerinde $x + 4/x$.
3. $[-1, 1]$ üzerinde $x\sqrt{1 - x^2}$.
:::

::: exercise exr:mvt-rolle-practice {level=1}
Her fonksiyon için ortalama değer teoreminin varsayımlarını aralık üzerinde kontrol edin ve teoremin verdiği bütün $c$ noktalarını bulun.

1. $[1, 3]$ üzerinde $x^2 - 4x + 3$.
2. $[0, 2]$ üzerinde $x^3 - x$.
3. $[1, 3]$ üzerinde $1/x$.
4. $[-1, 2]$ üzerinde $|x|$.
:::

::: exercise exr:mvt-bounds {level=1}
1. Bütün $x, y \ge 1$ için $|\sqrt x - \sqrt y| \le \tfrac12 |x - y|$ olduğunu ispatlayın.
2. $3 + \tfrac1{48} < \sqrt[3]{28} < 3 + \tfrac1{27}$ olduğunu ispatlayın.
3. Bölüm 16'daki $\sin' = \cos$ ve $|\cos t| \le 1$ bilgisiyle, bütün gerçek $x$ ve $y$ için $|\sin x - \sin y| \le |x - y|$ olduğunu ispatlayın.
:::

::: exercise exr:mvt-monotone-practice {level=1}
Her fonksiyonun arttığı aralıkları, azaldığı aralıkları ve yerel ekstremumlarını bulun.

1. $x^3 - 3x^2 - 9x + 1$.
2. $x^4 - 8x^2$.
3. $x/(x^2 + 4)$.
4. $x^5 + x^3 + x$ fonksiyonunun $\mathbb{R}$ üzerinde kesin artan olduğunu ispatlayın.
:::

::: exercise exr:mvt-lhopital-practice {level=1}
Limitleri hesaplayın.

1. $\displaystyle\lim_{x \to 1} \frac{x^3 - 3x + 2}{x^2 - 2x + 1}$.
2. $\displaystyle\lim_{x \to 0} \frac{\sqrt{1 + x} - \sqrt{1 - x}}{x}$.
3. $\displaystyle\lim_{x \to 8} \frac{\sqrt[3]{x} - 2}{x - 8}$.
4. $\displaystyle\lim_{x \to 0} \frac{\sin 3x}{\sin 5x}$, Bölüm 16'daki türevlerle.
:::

::: exercise exr:mvt-poly-roots {level=2}
1. $n \ge 0$ dereceli ve sıfır polinomu olmayan bir polinomun en fazla $n$ gerçek kökü olduğunu $n$ üzerinde tümevarımla ispatlayın. Polinom bölmesini değil, Rolle teoremini kullanın.
2. Her gerçek $c$ için $x^4 + 4x + c = 0$ denkleminin en fazla iki gerçek kökü olduğunu ispatlayın.
:::

::: exercise exr:mvt-exp-unique {level=2}
$f$, $\mathbb{R}$ üzerinde türevlenebilir olsun ve $f' = f$ ile $f(0) = 0$ koşullarını sağlasın.

1. $M$, $|f|$ fonksiyonunun $[0, \tfrac12]$ üzerindeki en büyük değeri olsun. Ortalama değer teoremini kullanarak $x \in [0, \tfrac12]$ için $|f(x)| \le M/2$ olduğunu ispatlayın ve $[0, \tfrac12]$ üzerinde $f = 0$ olduğu sonucunu çıkarın.
2. $\mathbb{R}$ üzerinde $f = 0$ olduğunu ispatlayın.
3. $\mathbb{R}$ üzerinde $f' = f$ olan ve 0'da aynı değeri alan iki fonksiyonun eşit olduğunu çıkarın. Bölüm 16 bunu üstel fonksiyon için kullanır.
:::

::: exercise exr:mvt-inequalities {level=2}
1. Bütün $x \ge 0$ için $1 + \tfrac x2 - \tfrac{x^2}8 \le \sqrt{1 + x} \le 1 + \tfrac x2$ olduğunu ispatlayın.
2. $0 < a < b$ için $\dfrac{b - a}{2\sqrt b} < \sqrt b - \sqrt a < \dfrac{b - a}{2\sqrt a}$ olduğunu ispatlayın.
3. $x > -1$ ve her rasyonel $r \ge 1$ için $(1 + x)^r \ge 1 + rx$ olduğunu ispatlayın.
:::

::: exercise exr:mvt-cauchy-practice {level=2}
$[1, 2]$ üzerinde $f(x) = x^3$ ve $g(x) = x^2$ olsun.

1. Cauchy ortalama değer teoreminin verdiği $c$ noktasını bulun.
2. Ortalama değer teoreminin $f$ ve $g$ için ayrı ayrı verdiği $c_1$ ve $c_2$ noktalarını bulun. İki denklemi birbirine bölmenin $c_1 \ne c_2$ olmak üzere $\big(f(2) - f(1)\big)/\big(g(2) - g(1)\big) = f'(c_1)/g'(c_2)$ verdiğini gösterin. Bu, Cauchy teoreminden daha zayıftır.
:::

::: exercise exr:mvt-convex-practice {level=2}
1. $x^4 - 6x^2$ fonksiyonunun dışbükey olduğu aralıkları, içbükey olduğu aralıkları ve büküm noktalarını bulun. Aynısını $1/(1 + x^2)$ için yapın.
2. $f$ ve $g$, $I$ üzerinde dışbükey olsun. $f + g$ ve $\max(f, g)$ fonksiyonlarının $I$ üzerinde dışbükey olduğunu ispatlayın.
3. $f$, $I$ üzerinde dışbükey olsun ve $c$ noktasında yerel minimuma sahip olsun. $f$ fonksiyonunun $I$ üzerindeki minimumunu $c$ noktasında aldığını ispatlayın.
:::

::: exercise exr:mvt-cancellation {level=2 compute=true}
@ex:mvt-lhopital gereğince $q(x) = \big(\sqrt{1 + x} - 1 - x/2\big)/x^2$ ifadesi $x \to 0$ iken $-\tfrac18$ değerine yakınsar.

1. Python ya da Go'daki gibi çift duyarlıklı kayan noktalı sayılarla $k = 1, \dots, 10$ için $q(10^{-k})$ değerini hesaplayın. Hangi $k$ değerinden sonra sonuç $-0.125$'e yaklaşmayı bırakıyor?
2. Hatayı açıklayın. Hesaplanan $\sqrt{1 + x}$ değerinin bağıl hatası yaklaşık $10^{-16}$'dır.
3. $x > -1$, $x \ne 0$ için $q(x) = -1/\big(2(1 + \sqrt{1 + x})^2\big)$ olduğunu ispatlayın ve $q(10^{-k})$ değerlerini bu formülle hesaplayın.
:::

::: exercise exr:mvt-positive-at-point {level=3}
$x \ne 0$ için $f(x) = x + 2x^2 \sin(1/x)$ ve $f(0) = 0$ olsun. Bölüm 16'daki $\sin$ ve $\cos$ türevlerini kullanın.

1. $f'(0) = 1$ olduğunu ispatlayın.
2. Her $(-\delta, \delta)$ aralığının $f' < 0$ olan noktalar içerdiğini ispatlayın ve $f$ fonksiyonunun 0'ı içeren hiçbir aralıkta artan olmadığını çıkarın.
:::

::: exercise exr:mvt-darboux-monotone {level=3}
1. $f$, bir $I$ aralığında türevlenebilir olsun ve her $x \in I$ için $f'(x) \ne 0$ olsun. $f$ fonksiyonunun $I$ üzerinde kesin monoton olduğunu ispatlayın.
2. $f$, bir $I$ aralığında türevlenebilir olsun ve $f'$ yalnızca 0 ve 1 değerlerini alsın. Bir $c$ sabiti için $I$ üzerinde $f(x) = c$ ya da $f(x) = x + c$ olduğunu ispatlayın.
:::

::: exercise exr:mvt-jensen-amgm {level=3}
Bölüm 16'daki $\ln$ fonksiyonunu kullanın: $\ln(xy) = \ln x + \ln y$, $\ln'' (x) = -1/x^2$ ve $\ln$, $(0, \infty)$ üzerinde kesin artandır.

1. $\ln$ fonksiyonunun içbükey olduğunu ispatlayın ve @prop:jensen-finite önermesinden, pozitif $x_1, \dots, x_n$ için $\sqrt[n]{x_1 x_2 \cdots x_n} \le (x_1 + x_2 + \dots + x_n)/n$ olduğunu çıkarın.
2. Eşitliğin yalnızca bütün $x_i$ eşit olduğunda geçerli olduğunu ispatlayın. $\ln$ fonksiyonunun kesin içbükey olduğunu kullanın.
:::

::: exercise exr:mvt-lhopital-infinity {level=3}
$f$ ve $g$, $(a, b)$ üzerinde türevlenebilir olsun ve her $x \in (a, b)$ için $g'(x) \ne 0$ olsun. $x \to a^+$ iken $|g(x)| \to \infty$ olsun ve $f'(x)/g'(x) \to L$ olsun; burada $L$ bir gerçek sayıdır.

1. $x \to a^+$ iken $f(x)/g(x) \to L$ olduğunu ispatlayın.
2. Bölüm 16'daki $\ln' (x) = 1/x$ ile, her rasyonel $r > 0$ için $x \to 0^+$ iken $x^r \ln x \to 0$ olduğunu ispatlayın.
:::

::: exercise exr:mvt-contraction {level=3}
$f$, $\mathbb{R}$ üzerinde türevlenebilir olsun ve $q < 1$ olan bir sayı için her $x$'te $|f'(x)| \le q$ olsun.

1. $f$ fonksiyonunun en fazla bir sabit noktası olduğunu ispatlayın.
2. $x_0 \in \mathbb{R}$ ve $x_{n+1} = f(x_n)$ olsun. $|x_{n+1} - x_n| \le q^n |x_1 - x_0|$ olduğunu, $(x_n)$ dizisinin bir Cauchy dizisi olduğunu ve limitinin $f$ fonksiyonunun bir sabit noktası olduğunu ispatlayın.
3. Bunu $x_0 = 0$ ile $f(x) = 1/(2 + x^2)$ fonksiyonuna uygulayın ve $x_1, \dots, x_4$ değerlerini hesaplayın.
:::

::: exercise exr:mvt-convex-continuous {level=3}
$f$, açık bir $I$ aralığında dışbükey olsun ve $c \in I$ olsun.

1. $x$, $c$'ye azalarak yakınsarken $s(c, x)$ eğiminin azaldığını ve alttan sınırlı olduğunu ispatlayın. Sağ türev $f'_+(c)$ değerinin var olduğunu çıkarın. Aynısını $f'_-(c)$ için yapın ve $f'_-(c) \le f'_+(c)$ olduğunu ispatlayın.
2. $f$ fonksiyonunun $I$ üzerinde sürekli olduğunu çıkarın.
3. $[0, 1]$ üzerinde 1'de sürekli olmayan dışbükey bir fonksiyon verin.
:::

::: exercise exr:mvt-landau {level=4 source=landau1913}
1. $f$, $\mathbb{R}$ üzerinde iki kez türevlenebilir olsun, $f'' \ge 0$ olsun ve $f$ sınırlı olsun. $f$ fonksiyonunun sabit olduğunu ispatlayın.
2. $f$, $(0, \infty)$ üzerinde iki kez türevlenebilir olsun ve her $x > 0$ için $|f(x)| \le M_0$ ve $|f''(x)| \le M_2$ olsun. $x > 0$ ve $h > 0$ alın. Cauchy ortalama değer teoremini $[0, 2h]$ üzerinde $\varphi(t) = f(x + t) - f(x) - t f'(x)$ ve $\psi(t) = t^2$ fonksiyonlarına uygulayarak, bir $\xi \in (x, x + 2h)$ için $f(x + 2h) = f(x) + 2h f'(x) + 2h^2 f''(\xi)$ olduğunu ispatlayın.
3. Her $h > 0$ için $|f'(x)| \le M_0/h + h M_2$ olduğunu ve $|f'(x)|^2 \le 4 M_0 M_2$ olduğunu çıkarın. Bu, Landau'nun 1913 tarihli eşitsizliğidir.
:::
