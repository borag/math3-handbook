---
title: Alıştırmalar
source: content/N1-calculus/13-numerical/exercises.md
source_hash: "b9b2164b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:num-float-facts {level=1}
1. $[1024, 2048)$ aralığında komşu kayan noktalı sayılar arasındaki uzaklık nedir?
2. $0.375$, $0.2$, $10^{20}$ ve $2^{-1050}$ sayılarından hangileri @def:num-float anlamında kayan noktalı sayıdır?
:::

::: exercise exr:num-contraction-check {level=1}
$g$ fonksiyonunun $I$ üzerinde bir büzülme dönüşümü olup olmadığına karar verin. Büzülme dönüşümü ise bir $L$ sabiti ve sabit noktayı verin.

1. $I = [1, 2]$ üzerinde $g(x) = x/2 + 1/x$.
2. $I = [0, \tfrac13]$ üzerinde $g(x) = x^2$.
3. $I = [\tfrac32, 2]$ üzerinde $g(x) = 1 + 1/x$.
4. $I = [-\tfrac12, \tfrac12]$ üzerinde $g(x) = x - x^3$.
:::

::: exercise exr:num-trapezoid-hand {level=1}
$\int_0^1 dx/(1 + x^2)$ integrali $\pi/4 = 0.785398\ldots$ değerine eşittir. Bunu Bölüm 16 ispatlar.

1. $T_2$, $T_4$ ve $S_4$ değerlerini kesir olarak ve ondalık olarak hesaplayın.
2. Hataları @thm:trapezoidal-error ve @thm:simpson-error ile verilen sınırlarla karşılaştırın. $[0, 1]$ üzerinde $\lvert f'' \rvert \le 2$ ve $\lvert f^{(4)} \rvert \le 24$ olduğunu kullanın.
:::

::: exercise exr:num-panels {level=1}
$\ln 3 = \int_1^3 dx/x$ değerini $10^{-8}$ doğrulukla hesaplamak için @thm:trapezoidal-error kaç dilim ister? @thm:simpson-error kaç dilim ister?
:::

::: exercise exr:num-heron-newton {level=2}
İlk bilgisayarlarda bölme işlemi yoktu. Bu alıştırma, $a > 0$ için $1/a$ değerini yalnızca toplama ve çarpmayla hesaplar.

1. $f(x) = 1/x - a$ için Newton yönteminin $x_{n+1} = x_n (2 - a x_n)$ olduğunu gösterin.
2. $1 - a x_{n+1} = (1 - a x_n)^2$ olduğunu gösterin. Buradan yinelemenin ancak ve ancak $0 < x_0 < 2/a$ ise $1/a$ değerine yakınsadığını ve yakınsamanın karesel olduğunu çıkarın.
:::

::: exercise exr:num-exactness {level=2}
1. @eq:num-simpson-panel eşitliğini ispatlayın: $q$ en çok ikinci dereceden bir polinomsa $\int_{c-h}^{c+h} q = \tfrac{h}{3} (q(c - h) + 4 q(c) + q(c + h))$ olur. $c = 0$ durumuna indirgeyin ve formülü $1$, $t$ ve $t^2$ için kontrol edin.
2. Formülün $t^3$ için geçerli olduğunu ama $t^4$ için geçerli olmadığını gösterin.
:::

::: exercise exr:num-cube-root {level=2}
1. $x^3 - 2$ için Newton yönteminin $x_{n+1} = \tfrac13 (2 x_n + 2/x_n^2)$ olduğunu gösterin.
2. $x_0 = 1$ değerinden başlayarak $x_1$, $x_2$, $x_3$ değerlerini kesir olarak ve hatalarını hesaplayın.
3. Yinelemenin her $x_0 > 0$ için $\sqrt[3]{2}$ değerine yakınsadığını göstermek için @prop:num-newton-convex sonucunu kullanın.
:::

::: exercise exr:num-richardson-difference {level=2}
Merkezî fark $D(h) = (f(x + h) - f(x - h))/(2h)$, $f'(x)$ için bir yaklaşık değerdir.

1. Beş sınırlı türevi olan bir fonksiyon için $c = f'''(x)/6$ olmak üzere $D(h) = f'(x) + c h^2 + O(h^4)$ olduğunu @thm:taylor-lagrange ile gösterin.
2. $x = 1$ noktasında $f(x) = 1/x$ için $D(0.1)$, $D(0.05)$ değerlerini ve $p = 2$ ile @eq:num-richardson formülünün verdiği Richardson değerini hesaplayın. $f'(1) = -1$ ile karşılaştırın.
:::

::: exercise exr:num-compute {level=2 compute=true}
Bu bölümün programlarını ya da kendi programlarınızı kullanın.

1. Newton'ın kendi örneği: $x^3 - 2x - 5 = 0$ denklemini $x_0 = 2$ değerinden başlayarak Newton yöntemiyle çözün. 16 basamağın hepsi için kaç adım gerekir? $[2, 3]$ üzerinde ikiye bölme yöntemi kaç adım ister?
2. $\int_0^1 4/(1 + x^2)\,dx = \pi$ integralini $T_n$, $S_n$ ve Romberg yöntemiyle hesaplayın. Her biri için 10 doğru basamak veren en küçük $n$ değerini ya da en küçük satır sayısını bulun.
:::

::: exercise exr:num-simpson-sharp {level=2}
$[-1, 1]$ üzerinde $f(x) = x^4$ ve $n = 2$ alın. $S_2(f)$ değerini ve hatasını hesaplayın, hatanın @thm:simpson-error sınırına eşit olduğunu gösterin. Demek ki $\tfrac1{180}$ sabiti daha küçük yapılamaz.
:::

::: exercise exr:num-double-root {level=3}
$f(x) = (x - p)^2 q(x)$ olsun. Burada $q$ iki kez türevlenebilir ve $q(p) \ne 0$ olsun.

1. Newton yönteminin $p$ yakınında yalnızca doğrusal yakınsadığını ve $e_{n+1}/e_n \to \tfrac12$ olduğunu gösterin.
2. $x_{n+1} = x_n - 2 f(x_n)/f'(x_n)$ ile verilen değiştirilmiş yinelemenin $p$ yakınında karesel yakınsadığını gösterin.
3. İkiye bölme yöntemi $p$ değerini neden bulamaz? $f$ değerlerinde $\eta$ yuvarlama hataları varsa, herhangi bir yöntem $p$ değerine ne kadar yaklaşabilir? @prop:num-bisection-rounding içindeki $\eta/\mu$ ile karşılaştırın.
:::

::: exercise exr:num-midpoint {level=3}
Orta nokta kuralı $M_n(f) = h \sum_{k=1}^n f(a + (k - \tfrac12) h)$ ile verilir.

1. $\lvert M_n(f) - \int_a^b f \rvert \le (b - a) h^2 M_2/24$ olduğunu ispatlayın.
2. $f'' \ge 0$ iken $M_n(f) \le \int_a^b f$ olduğunu gösterin. Böylece orta nokta kuralı ve yamuk kuralı, dışbükey bir fonksiyonun integralini arasına alır.
3. $(T_n + 2 M_n)/3 = S_{2n}$ olduğunu gösterin.
:::

::: exercise exr:num-secant {level=3}
Kiriş yöntemi, teğeti son iki noktadan geçen doğruyla değiştirir:
$$ x_{n+1} = x_n - f(x_n) \frac{x_n - x_{n-1}}{f(x_n) - f(x_{n-1})} . $$

1. $x^3 - x - 1$ için $x_0 = 1$ ve $x_1 = 2$ değerlerinden başlayarak dört adım uygulayın.
2. Basit bir kök yakınında $C = f''(p)/(2 f'(p))$ olmak üzere $e_{n+1} \approx C e_n e_{n-1}$ olduğunu gösterin.
3. $d_n = -\log_{10} \lvert e_n \rvert$ alarak $d_{n+1} \approx d_n + d_{n-1}$ olduğunu sonuç olarak çıkarın ve mertebenin altın oran $(1 + \sqrt 5)/2 \approx 1.618$ olduğunu gösterin.
:::

::: exercise exr:num-kantorovich {level=4 source=ortega2000}
Kantorovich teoremi yalnızca başlangıçtaki bilgiyi ister. $f$, bir $J$ aralığında türevlenebilir olsun ve $x, y \in J$ için $\lvert f'(x) - f'(y) \rvert \le \gamma \lvert x - y \rvert$ olsun. $f'(x_0) \ne 0$ olacak biçimde $x_0 \in J$ alın ve $\beta = 1/\lvert f'(x_0) \rvert$, $\eta = \lvert f(x_0)/f'(x_0) \rvert$, $\kappa = \beta \gamma \eta$ yazın. $\kappa \le \tfrac12$ olsun ve $J$ aralığı, $t^* = (1 - \sqrt{1 - 2\kappa})/(\beta \gamma)$ olmak üzere $[x_0 - t^*, x_0 + t^*]$ aralığını içersin.

1. $t_0 = 0$ olsun ve $t_n$, $\phi(t) = \tfrac12 \beta\gamma t^2 - t + \eta$ ikinci dereceden polinomu için $t_0$ değerinden başlayan Newton yinelemeleri olsun. $t_n$ dizisinin, $\phi$ polinomunun küçük kökü $t^*$ değerine artarak yakınsadığını gösterin.
2. $\lvert x_{n+1} - x_n \rvert \le t_{n+1} - t_n$ olduğunu tümevarımla ispatlayın. $\lvert f(x_{n+1}) \rvert \le \tfrac{\gamma}{2} \lvert x_{n+1} - x_n \rvert^2$ sınırını ve $\lvert f'(x_{n+1}) \rvert$ için bir alt sınırı kullanın.
3. $x_n$ dizisinin, $\lvert p - x_0 \rvert \le t^*$ olan bir $p$ köküne yakınsadığını sonuç olarak çıkarın.
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Newton yöntemi her adımda basamak sayısını iki katına çıkarır, bu yüzden ikiye bölme yönteminden her zaman daha iyidir.” Bunun ne zaman doğru olduğunu tartışın. İkiye bölme yönteminin daha iyi bir seçim olduğu üç denklem bulun.
- @thm:contraction-fixed-point içindeki sonsal sınır ile @prop:num-newton-stop içindeki durdurma kuralı, ikisi de son adımı kullanır. Genel bir dizi için küçük bir adımın neden küçük bir hatayı ispatlamadığını ve her iki durumda da hangi ek olgunun işi çözdüğünü tartışın.
- Küçük bir proje: iki komşu köşegen değeri birbirine eşit olduğunda duran bir Romberg programı yazın. Programı $x^4$, $\sqrt x$ ve $\lvert x - \tfrac13 \rvert$ üzerinde test edin ve durdurma kuralının nerede yanlış olduğunu açıklayın.
