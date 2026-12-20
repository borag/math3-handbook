---
title: Alıştırmalar
source: content/N1-calculus/16-elementary-functions/exercises.md
source_hash: "e13b6ca1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:elem-derivatives {level=1}
Türevleri bulun ve her formülün hangi küme üzerinde geçerli olduğunu söyleyin.

1. $e^{\sin x}$.
2. $\ln(\cos x)$.
3. $2^x$ ve $x^{\sqrt 2}$.
4. $\arctan(e^x)$.
5. $x \ln x - x$.
:::

::: exercise exr:elem-series-values {level=1}
1. $\exp(0.1)$ değerini $x^3/3!$ terimine kadar olan terimlerden hesaplayın ve hatayı serinin kuyruğuyla sınırlayın.
2. $\cos(0.5)$ değerini $x^4/4!$ terimine kadar olan terimlerden hesaplayın ve hatayı, @thm:alternating-series-test ile bir sonraki terim yardımıyla sınırlayın.
3. $\sinh(0.2)$ değerini serisinin iki teriminden hesaplayın.
:::

::: exercise exr:elem-log-rules {level=1}
1. $\ln 8 / \ln 2$ ve $e^{3 \ln 2 - \ln 4}$ ifadelerini sadeleştirin.
2. $3^x = 7 \cdot 2^x$ denklemini çözün.
3. $x > 1$ için $\ln x + \ln(x - 1) = \ln 6$ denklemini çözün.
4. $2^{100}$ ile $10^{30}$ sayılarından hangisi daha büyüktür? $\log_{10} 2 = 0.30103$ değerini kullanın.
:::

::: exercise exr:elem-limits {level=1}
Her limiti bulun ve bölümden bir gerekçe gösterin.

1. $x \to 0$ iken $\dfrac{e^x - 1}{x}$.
2. $x \to 0$ iken $\dfrac{\ln(1 + x)}{x}$.
3. $x$ sağdan $0$'a yakınsarken $x \ln x$.
4. $n \to \infty$ iken $n^{1/n}$.
5. $x \to \infty$ iken $\dfrac{x^{100}}{1.01^x}$.
:::

::: exercise exr:elem-special-values {level=1}
Yalnızca @sec:elem-sin-cos ile @sec:elem-irrational arasındaki özdeşlikleri kullanın.

1. $\sin(\pi/6) = 1/2$ değerinden $\sin(\pi/3)$ ve $\cos(\pi/3)$ değerlerini bulun.
2. $\sin(3\pi/4)$, $\cos(-2\pi/3)$ ve $\tan(5\pi/6)$ değerlerini bulun.
3. $\arctan \sqrt 3$ ve $\arctan(-1)$ değerlerini bulun.
:::

::: exercise exr:elem-exp-inequalities {level=2}
1. @prop:elem-exp-positive, $e^x \ge 1 + x$ eşitsizliğini verir. Her $x \ne 0$ için $e^x > 1 + x$ olduğunu ispatlayın: @prop:derivative-sign-monotone sonucunu $[0, \infty)$ ve $(-\infty, 0]$ üzerinde $e^x - 1 - x$ ifadesine uygulayın.
2. Buradan, $x \ne 0$ olan her $x > -1$ için $\ln(1 + x) < x$ ve $\ln(1 + x) > x/(1 + x)$ olduğunu çıkarın.
3. Buradan, $n \ge 1$ için $(1 + 1/n)^n < e < (1 + 1/n)^{n+1}$ olduğunu çıkarın.
:::

::: exercise exr:elem-double-angle {level=2}
1. $\cos 3x = 4 \cos^3 x - 3 \cos x$ ve $\sin^2 x = (1 - \cos 2x)/2$ eşitliklerini ispatlayın.
2. İki tarafın da tanımlı olduğu yerlerde $\tan 2x = 2 \tan x / (1 - \tan^2 x)$ eşitliğini ispatlayın.
3. Madde 1'i kullanarak $\int_0^\pi \sin^2 x \, dx$ değerini bulun.
:::

::: exercise exr:elem-arcsin {level=2}
1. $\sin$ fonksiyonunun $[-\pi/2, \pi/2]$ üzerinde kesin artan olduğunu ve görüntüsünün $[-1, 1]$ olduğunu ispatlayın.
2. $\arcsin : [-1, 1] \to [-\pi/2, \pi/2]$ bu fonksiyonun ters fonksiyonu olsun. $-1 < y < 1$ için $\arcsin' y = 1/\sqrt{1 - y^2}$ olduğunu ispatlayın.
3. Formülün $y = \pm 1$ noktalarında neden geçerli olmadığını açıklayın.
:::

::: exercise exr:elem-exp-unique {level=2}
1. $f$, $\mathbb{R}$ üzerinde türevlenebilir olsun ve $f' = f$, $f(0) = 1$ olsun. $f = \exp$ olduğunu ispatlayın. $f(x) e^{-x}$ ifadesinin türevini alın.
2. Bir $c$ sabiti için $f' = c f$ olsun. $f(x) = f(0) e^{cx}$ olduğunu ispatlayın.
3. $f'' = -f$, $f(0) = 0$ ve $f'(0) = 1$ koşullarını sağlayan fonksiyonun $\sin$ olduğunu aynı yolla ispatlayın. $(f - \sin)^2 + (f' - \cos)^2$ ifadesinin türevini alın.
:::

::: exercise exr:elem-ln2-series {level=2 compute=true}
1. $|t| < 1$ için $L(t) = \ln \dfrac{1 + t}{1 - t}$ olsun. $L'(t) = \dfrac{2}{1 - t^2}$ olduğunu ispatlayın ve @thm:power-series-differentiable ile $L(t) = 2\big(t + t^3/3 + t^5/5 + \cdots\big)$ olduğunu çıkarın.
2. $t = 1/3$ alarak $\ln 2 = 2 \sum_{k \ge 0} \dfrac{1}{(2k + 1)\, 3^{2k+1}}$ olduğunu gösterin. $n$ terimden sonraki kuyruğu bir geometrik seriyle sınırlayın.
3. $n = 1, 2, 3, 5, 10$ için kısmi toplamları bir programla hesaplayın ve $\ln 2 = 0.693147180559945$ ile karşılaştırın. Kaç terim $10^{-15}$'ten küçük bir hata verir?
4. $\ln m$ değerini hangi $t$ verir? @sec:elem-powers içindeki `Log` fonksiyonundaki gibi $m \in [1/\sqrt2, \sqrt2)$ için $|t|$ en çok ne kadar büyük olabilir?
:::

::: exercise exr:elem-hyperbolic {level=2}
1. $\cosh 2x = \cosh^2 x + \sinh^2 x$ ve $\sinh 2x = 2 \sinh x \cosh x$ eşitliklerini ispatlayın.
2. $\tanh x = \sinh x / \cosh x$ olsun. $\tanh$ fonksiyonunun $\mathbb{R}$ kümesinden $(-1, 1)$ aralığına kesin artan bir bire bir örten fonksiyon olduğunu ve ters fonksiyonunun $\operatorname{artanh} y = \tfrac12 \ln \dfrac{1 + y}{1 - y}$ olduğunu ispatlayın.
3. Madde 2'yi, @exr:elem-ln2-series içindeki $L$ fonksiyonuyla karşılaştırın.
:::

::: exercise exr:elem-tan-addition {level=2}
1. Bütün terimlerin tanımlı olduğu yerlerde $\tan(x + y) = \dfrac{\tan x + \tan y}{1 - \tan x \tan y}$ eşitliğini ispatlayın.
2. Buradan $\arctan \tfrac12 + \arctan \tfrac13 = \pi/4$ olduğunu çıkarın. Önce toplamın $(0, \pi/2)$ aralığında olduğunu kontrol edin.
3. Machin formülünü ispatlayın: $4 \arctan \tfrac15 - \arctan \tfrac1{239} = \pi/4$. Önce $\tan(2 \arctan \tfrac15) = \tfrac5{12}$ ve $\tan(4 \arctan \tfrac15) = \tfrac{120}{119}$ değerlerini hesaplayın.
:::

::: exercise exr:elem-addition-series {level=3}
@thm:exp-add teoreminin $\exp$ için yaptığı gibi, $\sin(x + y) = \sin x \cos y + \cos x \sin y$ toplam formülünü doğrudan seriden ispatlayın. Sağ tarafı iki Cauchy çarpımının toplamı olarak yazın, $2n + 1$ dereceli terimleri bir araya getirin ve binom teoremini kullanın.
:::

::: exercise exr:elem-log-integral-route {level=3}
@rem:elem-two-routes içindeki öbür yoldan gidin. $x > 0$ için $L(x) = \int_1^x dt/t$ tanımlayın ve hiç seri kullanmayın.

1. $L(xy) = L(x) + L(y)$ olduğunu ispatlayın. $y$'yi sabitleyin ve $L(xy)$ ifadesinin $x$'e göre türevini alın.
2. $L$ fonksiyonunun kesin artan olduğunu, $L(2^n) = n L(2)$ olduğunu ve $L$ fonksiyonunun görüntüsünün $\mathbb{R}$ olduğunu ispatlayın.
3. $E$, $L$ fonksiyonunun ters fonksiyonu olsun. $E' = E$ ve $E(0) = 1$ olduğunu ispatlayın ve @exr:elem-exp-unique ile $E = \exp$ olduğunu çıkarın.
:::

::: exercise exr:elem-functional-equation {level=3}
$f : \mathbb{R} \to \mathbb{R}$ sürekli olsun, özdeş olarak 0 olmasın ve her $x$ ile $y$ için $f(x + y) = f(x) f(y)$ olsun.

1. Her $x$ için $f(x) > 0$ olduğunu ve $f(0) = 1$ olduğunu ispatlayın.
2. $a = f(1)$ olsun. Her rasyonel sayı $r$ için $f(r) = a^r$ olduğunu ispatlayın.
3. Buradan her gerçek sayı $x$ için $f(x) = a^x$ olduğunu çıkarın.
4. $g(xy) = g(x) + g(y)$ koşulunu sağlayan bütün sürekli $g : (0, \infty) \to \mathbb{R}$ fonksiyonlarını bulun.
:::

::: exercise exr:elem-e-bounds {level=3}
1. @exr:elem-exp-inequalities sonucundan $0 < e - (1 + 1/n)^n < e/n$ olduğunu ispatlayın.
2. Daha keskin olan $n\big(e - (1 + 1/n)^n\big) \to e/2$ önermesini ispatlayın. $|x| \le \tfrac12$ için $|R(x)| \le |x|^3$ olacak biçimde $\ln(1 + x) = x - x^2/2 + R(x)$ yazın.
3. Karşılaştırın: $e$ için $10^{-6}$'dan küçük bir hata elde etmek için $\sum 1/k!$ serisinin kaç terimi ve $(1 + 1/n)^n$ ifadesinde ne kadar büyük bir $n$ gerekir?
:::

::: exercise exr:elem-pi-three {level=3}
$n \ge 3$ için $s_n = n \sin(\pi/n)$ ve $t_n = n \tan(\pi/n)$ olsun.

1. $t_{2n} = \dfrac{2 s_n t_n}{s_n + t_n}$ ve $s_{2n} = \sqrt{s_n t_{2n}}$ eşitliklerini ispatlayın. $\tan(x/2) = \sin x / (1 + \cos x)$ eşitliğini kullanın.
2. $s_6 = 3$ ve $t_6 = 2\sqrt3$ değerlerinden başlayın ve bu iki kuralla $s_{12}, t_{12}, s_{24}, t_{24}$ değerlerini hesaplayın. @sec:elem-irrational içindeki tabloyla karşılaştırın.
3. $t_{2n} - s_{2n} < (t_n - s_n)/2$ olduğunu ispatlayın; böylece yöntemin yakınsadığını görün.
:::

::: exercise exr:elem-float-cos-tan {level=3 compute=true}
1. @sec:elem-pi içindeki `Sin` fonksiyonu biçiminde, aynı indirgeme ve aynı seriyle bir `Cos` fonksiyonu yazın ve $[-10^5, 10^5]$ üzerinde `math.Cos` ile test edin. `switch` ifadesinin hangi durumu değişir?
2. `float64` içinde $\pi/2$'ye en yakın sayı `math.Pi/2` $= 1.5707963267948966$ sayısıdır ve $\pi/2$'den yaklaşık $6.12 \times 10^{-17}$ kadar farklıdır. Bu sayının $\tan$ değerini $\tan(\pi/2 - h) = 1/\tan h \approx 1/h$ ile tahmin edin ve `math.Tan(math.Pi/2)` ile karşılaştırın.
3. `math.Cos(math.Pi/2)` değerinin neden 0 olmadığını açıklayın ve değerini madde 2'den bulun.
:::

::: exercise exr:elem-pi-squared {level=4 source=aigner2018}
$\pi^2$ sayısının irrasyonel olduğunu ispatlayın. $\pi^2 = a/b$ olduğunu varsayın, $f(x) = x^n (1 - x)^n / n!$ alın ve şu ifadeyi inceleyin:
$$ G(x) = b^n \big(\pi^{2n} f(x) - \pi^{2n-2} f''(x) + \pi^{2n-4} f^{(4)}(x) - \cdots + (-1)^n f^{(2n)}(x)\big) . $$
$G(0)$ ve $G(1)$ değerlerinin tam sayı olduğunu, $\big(G'(x) \sin \pi x - \pi G(x) \cos \pi x\big)' = \pi^2 a^n f(x) \sin \pi x$ olduğunu ve büyük $n$ için $\pi a^n \int_0^1 f(x) \sin \pi x \, dx$ değerinin 0'dan büyük ve 1'den küçük bir tam sayı olduğunu gösterin.
:::

## Konuşalım

- Okulda $\sin$ üçgenlerle tanımlanır, bu bölümde ise bir seriyle tanımlanır. Bir arkadaşınızla, her tanımın hangi olguları kolaylaştırdığını ve hangi olgular için çok çalışmak gerektiğini tartışın. Üçgenle tanım, henüz tanımlamadığımız hangi kavramı kullanıyor?
- Buradaki $\pi$ sayısı, bir serinin ilk sıfırının iki katıdır. Bunun neden bir çemberin uzunluğunun çapına oranıyla aynı sayı olduğunu ve bunu ispatlamak için neyin hâlâ eksik olduğunu tartışın.
- @fig:elem-exp-partial-sums yardımıyla, $\exp$ serisinin her $x$ için neden yakınsadığını ve bilgisayarın seriyi toplamadan önce $x$'i neden yine de küçük bir $r$ değerine indirdiğini bir arkadaşınıza açıklayın.
- Küçük proje: $\pi$ sayısını Leibniz serisiyle, @exr:elem-pi-three içindeki gibi Arşimet çokgenleriyle ve Machin formülüyle hesaplayan bir program yazın. Her yöntem için 10, 100 ve 1000 adımdan sonra doğru basamak sayısını yazdırın ve üç eğriyi tek bir grafikte çizin.
