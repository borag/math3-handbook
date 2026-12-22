---
title: Çözümler
source: content/N1-calculus/16-elementary-functions/solutions.md
source_hash: "83f29308"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:elem-exp
1. $P_4(1) = 1 + 1 + \tfrac12 + \tfrac16 + \tfrac1{24} = 2.70833$, bu da $e$'nin $0.00995$ altındadır. $P_4(-1) = 1 - 1 + \tfrac12 - \tfrac16 + \tfrac1{24} = 0.375$, bu da $1/e$'nin $0.0071$ üstündedir.
2. @thm:exp-add ile $\exp(x - y) \exp y = \exp x$ olur ve $\exp y \ne 0$ olduğundan $\exp(x - y) = \exp x / \exp y$ bulunur.
3. $6x \exp(3x^2)$, zincir kuralı ve @thm:exp-derivative ile.
:::

::: answer chk:elem-log
1. $\ln(e^3 \sqrt e) = \ln e^{7/2} = 3.5$ ve $\exp(2 \ln 3) = (\exp \ln 3)^2 = 9$.
2. Zincir kuralıyla $(\ln \ln x)' = \dfrac{1}{\ln x} \cdot \dfrac1x = \dfrac{1}{x \ln x}$.
3. $u = e^x$ alınca $u^2 - 3u + 2 = (u - 1)(u - 2) = 0$ olur, yani $u = 1$ ya da $u = 2$; buradan $x = 0$ ya da $x = \ln 2$ bulunur.
:::

::: answer chk:elem-powers
1. $\log_2 1024 = 10$, $\log_{10} 0.001 = -3$ ve $\log_3 2 = \ln 2 / \ln 3 = 0.6309$.
2. $(x^x)' = \exp(x \ln x) (\ln x + 1) = x^x (\ln x + 1)$.
3. $5/\ln 2 = 7.2135$ olduğundan $k = 7$ ve $r = 5 - 7 \ln 2 = 0.147970$.
:::

::: answer chk:elem-growth
1. $x = 2t$ ile @prop:exp-dominates-polynomials gereğince $x^3 e^{-x/2} = 8 t^3 e^{-t} \to 0$ olur.
2. $x = e^t$ ile $(\ln x)^2/\sqrt x = t^2 / e^{t/2}$ olur ve bu, madde 1'deki gibi 0'a yakınsar.
3. $(1 + 2/n)^{3n} = \big((1 + 2/n)^n\big)^3 \to (e^2)^3 = e^6 = 403.43$ olur; bunu @prop:elem-exp-limit ve $y \mapsto y^3$ fonksiyonunun sürekliliği verir.
:::

::: answer chk:elem-sin-cos
1. $(\sin^2 x)' = 2 \sin x \cos x$ ve $(\cos x^2)' = -2x \sin x^2$.
2. $\tfrac12 - \tfrac1{48} = 0.4791667 \le \sin \tfrac12 \le \tfrac12$. Gerçek değer $0.4794255$'tir.
3. @eq:elem-addition içinde $y = x$ alınca $\cos 2x = \cos^2 x - \sin^2 x$ olur ve $\sin^2 x = 1 - \cos^2 x$ yazılırsa $2 \cos^2 x - 1$ bulunur.
:::

::: answer chk:elem-pi
1. $\sin(5\pi/2) = \sin(\pi/2 + 2\pi) = \sin(\pi/2) = \cos 0 = 1$. $\cos(7\pi/2) = \cos(3\pi/2) = -\sin \pi = 0$.
2. @eq:elem-sin-cos-bounds ile $0 < x \le 2$ için $\sin x \ge x - x^3/6 = x(1 - x^2/6) \ge x/3 > 0$.
3. $10/(\pi/2) = 6.366$ olduğundan $k = 6$ ve $r = 10 - 3\pi = 0.575222$. O zaman $\sin 10 = \sin(r + 3\pi) = \sin(r + \pi) = -\sin r = -0.5440211$.
:::

::: answer chk:elem-tan
1. $\big(\arctan(1/x)\big)' = \dfrac{1}{1 + 1/x^2} \cdot \Bigl(-\dfrac1{x^2}\Bigr) = -\dfrac{1}{1 + x^2}$. Bu, $\pi/2 - \arctan x$ fonksiyonunun türevidir. İki fonksiyon $(0, \infty)$ üzerinde bir sabit kadar farklıdır ve $x = 1$ için ikisi de $\pi/4$ olduğundan $\arctan(1/x) = \pi/2 - \arctan x$.
2. $1/(2n + 1) < 10^{-4}$ olmalı, yani $n \ge 5000$.
3. $\tfrac12 - \tfrac1{24} + \tfrac1{160} = 0.4645833$. Seri alterne ve terimleri azalan olduğundan hata, bir sonraki terim olan $(1/2)^7/7 = 0.0011161$'den küçüktür. Gerçek değer $0.4636476$'dır, hata $0.00094$'tür.
:::

::: answer chk:elem-hyperbolic
1. $\tanh' = (\cosh^2 - \sinh^2)/\cosh^2 = 1/\cosh^2 = 1 - \tanh^2$. $\tanh x = (1 - e^{-2x})/(1 + e^{-2x})$ olduğundan $x \to \infty$ iken 1'e yakınsar; tek fonksiyon olduğundan $x \to -\infty$ iken $-1$'e yakınsar.
2. $\cosh(\ln 2) = (2 + \tfrac12)/2 = \tfrac54$ ve $\sinh(\ln 2) = (2 - \tfrac12)/2 = \tfrac34$.
3. $\dfrac{d}{dy} \ln\big(y + \sqrt{y^2 + 1}\big) = \dfrac{1 + y/\sqrt{y^2 + 1}}{y + \sqrt{y^2 + 1}} = \dfrac{1}{\sqrt{y^2 + 1}}$. @thm:inverse-derivative ile bu, $1/\cosh(\operatorname{arsinh} y) = 1/\sqrt{1 + y^2}$ değerine eşittir, çünkü $\cosh = \sqrt{1 + \sinh^2}$.
:::

::: answer chk:elem-irrational
1. $1/(n!\,n) < 10^{-10}$ olmalı. $n = 12$ için sınır $1.7 \times 10^{-10}$, $n = 13$ için $1.2 \times 10^{-11}$'dir. Yani $n = 13$: $k = 0, \dots, 13$ için $1/k!$ biçimindeki 14 terim.
2. $\cos(\pi/12) = \sqrt{(1 + \sqrt3/2)/2} = 0.9659258$ ve $\sin(\pi/12) = (1/2)/(2 \cdot 0.9659258) = 0.2588190$. O zaman $12 \sin(\pi/12) = 3.1058285$.
3. $f(x) = x(\pi - x)$, $f'' = -2$ ve $F(x) = x(\pi - x) + 2$. Yani $F(0) + F(\pi) = 4$. İki kez kısmi integrasyon da $\int_0^\pi x(\pi - x) \sin x \, dx = 4$ verir.
:::

## Alıştırmalar

::: solution exr:elem-derivatives
1. $\cos x \, e^{\sin x}$, her $x$ için.
2. $-\sin x / \cos x = -\tan x$, $\cos x > 0$ olan yerlerde, yani $(-\pi/2 + 2k\pi, \pi/2 + 2k\pi)$ aralıklarında.
3. Her $x$ için $(2^x)' = 2^x \ln 2$ ve $x > 0$ için $(x^{\sqrt2})' = \sqrt2\, x^{\sqrt2 - 1}$.
4. $e^x / (1 + e^{2x})$, her $x$ için.
5. $\ln x + 1 - 1 = \ln x$, $x > 0$ için.
:::

::: solution exr:elem-series-values
1. $1 + 0.1 + 0.005 + 0.0001667 = 1.1051667$. Kuyruk en çok $\frac{0.1^4}{4!}(1 + 0.1 + 0.1^2 + \cdots) = 4.63 \times 10^{-6}$ kadardır. Gerçek değer $1.1051709$'dur, hata $4.25 \times 10^{-6}$'dır.
2. $1 - 0.125 + 0.0026042 = 0.8776042$. Bir sonraki terim $0.5^6/6! = 2.17 \times 10^{-5}$ olduğundan hata bundan küçüktür. Gerçek değer $0.8775826$'dır.
3. $0.2 + 0.008/6 = 0.2013333$. Gerçek değer $0.2013360$'tır; hata yaklaşık olarak bir sonraki terim $0.2^5/120 = 2.7 \times 10^{-6}$ kadardır.
:::

::: solution exr:elem-log-rules
1. $\ln 8 / \ln 2 = 3 \ln 2 / \ln 2 = 3$ ve $e^{3 \ln 2 - \ln 4} = 8/4 = 2$.
2. $(3/2)^x = 7$ olduğundan $x = \ln 7 / \ln 1.5 = 4.7992$.
3. $\ln\big(x(x - 1)\big) = \ln 6$ ve $\ln$ birebir olduğundan $x^2 - x - 6 = (x - 3)(x + 2) = 0$. Yalnızca $x = 3$, $x > 1$ koşulunu sağlar.
4. $\log_{10} 2^{100} = 30.103 > 30$ olduğundan $2^{100}$ daha büyüktür.
:::

::: solution exr:elem-limits
1. 1. Bu, $\exp$ fonksiyonunun 0'daki türevidir; @eq:elem-exp-near-zero bunu doğrudan verir.
2. 1. Bu, $\ln(1 + x)$ fonksiyonunun 0'daki türevidir.
3. 0. $x = e^{-t}$ ile $x \ln x = -t e^{-t} \to 0$ ($t \to \infty$ iken); bunu @prop:exp-dominates-polynomials verir.
4. 1. $n^{1/n} = \exp(\ln n / n)$ ve @prop:elem-log-slow ile $\ln n/n \to 0$; $\exp$ fonksiyonu 0'da süreklidir.
5. 0. $t = x \ln 1.01$ ile oran $(t/\ln 1.01)^{100} e^{-t}$ olur, bu da bir sabit çarpı $t^{100} e^{-t}$ demektir.
:::

::: solution exr:elem-special-values
1. $\cos(\pi/6) = \sqrt{1 - 1/4} = \sqrt3/2$, çünkü pozitiftir. O zaman $\sin(\pi/3) = 2 \sin(\pi/6) \cos(\pi/6) = \sqrt3/2$ ve $\cos(\pi/3) = 1 - 2 \sin^2(\pi/6) = 1/2$.
2. @eq:elem-quarter-turn ile $\sin(3\pi/4) = \cos(\pi/4) = 1/\sqrt2$. $\cos(-2\pi/3) = \cos(\pi/6 + \pi/2) = -\sin(\pi/6) = -1/2$. $\tan(5\pi/6) = \tan(-\pi/6) = -1/\sqrt3$, periyot $\pi$ olduğundan.
3. $\tan(\pi/3) = \sqrt3$ ve $\pi/3 \in (-\pi/2, \pi/2)$ olduğundan $\arctan \sqrt3 = \pi/3$. Aynı biçimde $\arctan(-1) = -\pi/4$.
:::

::: solution exr:elem-exp-inequalities
1. $g(x) = e^x - 1 - x$ olsun. O zaman $g(0) = 0$ ve $g'(x) = e^x - 1$, $x > 0$ için pozitif, $x < 0$ için negatiftir. Yani $g$, $[0, \infty)$ üzerinde kesin artan, $(-\infty, 0]$ üzerinde kesin azalandır ve $x \ne 0$ için $g(x) > g(0) = 0$.
2. $y = \ln(1 + x)$ olsun, yani $y \ne 0$. Madde 1, $1 + x = e^y > 1 + y$ verir, dolayısıyla $\ln(1 + x) < x$. Madde 1'i $-y$ ile uygularsak $1/(1 + x) = e^{-y} > 1 - y$ olur, yani $y > 1 - 1/(1 + x) = x/(1 + x)$.
3. Madde 2'de $x = 1/n$ alın. O zaman $n \ln(1 + 1/n) < 1$ ve $(n + 1) \ln(1 + 1/n) > (n + 1) \cdot \frac{1}{n + 1} = 1$. Artan $\exp$ fonksiyonunu uygulayın.
:::

::: solution exr:elem-double-angle
1. $\cos 3x = \cos 2x \cos x - \sin 2x \sin x = (2\cos^2 x - 1)\cos x - 2(1 - \cos^2 x)\cos x = 4\cos^3 x - 3\cos x$. $\cos 2x = 1 - 2\sin^2 x$ eşitliğinden $\sin^2 x = (1 - \cos 2x)/2$ bulunur.
2. $\tan 2x = \dfrac{2 \sin x \cos x}{\cos^2 x - \sin^2 x}$; pay ve paydayı $\cos^2 x$ ile bölün.
3. $\int_0^\pi \frac{1 - \cos 2x}{2}\,dx = \Big[\frac x2 - \frac{\sin 2x}{4}\Big]_0^\pi = \frac\pi2$.
:::

::: solution exr:elem-arcsin
1. @prop:elem-periodic ile $(-\pi/2, \pi/2)$ üzerinde $\sin' = \cos > 0$ olduğundan, @prop:derivative-sign-monotone ile sinüs $[-\pi/2, \pi/2]$ üzerinde kesin artandır. Uçlardaki değerleri $-1$ ve $1$'dir ve @thm:intermediate-value görüntü olarak $[-1, 1]$ verir.
2. @thm:inverse-derivative ile $\arcsin' y = 1/\cos(\arcsin y)$. Burada $\arcsin y \in (-\pi/2, \pi/2)$ olduğundan $\cos(\arcsin y) > 0$ ve $\cos^2 = 1 - \sin^2$ eşitliği $\cos(\arcsin y) = \sqrt{1 - y^2}$ verir.
3. $y = \pm 1$ için $\cos(\arcsin y) = \cos(\pm \pi/2) = 0$. $\sin$ fonksiyonunun grafiğinin orada yatay bir teğeti vardır, dolayısıyla $\arcsin$ fonksiyonunun grafiğinin dikey bir teğeti vardır ve $\arcsin$ fonksiyonunun fark bölümleri sonsuza ıraksar.
:::

::: solution exr:elem-exp-unique
1. $g(x) = f(x) e^{-x}$ olsun. O zaman $g' = f' e^{-x} - f e^{-x} = 0$, dolayısıyla @prop:zero-derivative-constant ile $g$ sabittir ve $g = g(0) = 1$. Yani $f(x) = e^x$.
2. $g(x) = f(x) e^{-cx}$ olsun. O zaman $g' = (f' - cf) e^{-cx} = 0$, dolayısıyla $g = g(0) = f(0)$.
3. $u = f - \sin$ olsun. O zaman $u'' = -u$ ve $u(0) = u'(0) = 0$. $E = u^2 + u'^2$ için $E' = 2uu' + 2u'u'' = 0$, dolayısıyla $E = E(0) = 0$ ve $u = 0$.
:::

::: solution exr:elem-ln2-series
1. $L(t) = \ln(1 + t) - \ln(1 - t)$ olduğundan $L'(t) = \frac{1}{1 + t} + \frac{1}{1 - t} = \frac{2}{1 - t^2}$. $M(t) = 2\sum t^{2k+1}/(2k + 1)$ serisinin yarıçapı 1'dir ve @thm:power-series-differentiable ile $M'(t) = 2 \sum t^{2k} = 2/(1 - t^2)$. Yani $(-1, 1)$ üzerinde $(L - M)' = 0$ ve $L(0) = M(0) = 0$ olduğundan @prop:zero-derivative-constant ile $L = M$.
2. $(1 + \tfrac13)/(1 - \tfrac13) = 2$. $k \ge n$ olan terimlerde $2k + 1 \ge 2n + 1$ olduğundan kuyruk en çok $\frac{2 (1/3)^{2n+1}}{2n + 1} \sum_{j \ge 0} 9^{-j} = \frac{9}{8} \cdot \frac{2 (1/3)^{2n+1}}{2n + 1}$ kadardır.
3. $n = 1, 2, 3$ için kısmi toplamlar 0.6666667, 0.6913580, 0.6930041'dir; sonra $n = 5$ için 0.6931460474 (hata $1.1 \times 10^{-6}$) ve $n = 10$ için 0.693147180550 (hata $1.0 \times 10^{-11}$). Madde 2'deki sınır $n = 14$ için $1.13 \times 10^{-15}$, $n = 15$ için $1.18 \times 10^{-16}$'dır; yani 15 terim $10^{-15}$'ten küçük bir hata verir. `float64` ile toplam, $\ln 2$ ile son basamağa kadar uyuşur.
4. $t = (m - 1)/(m + 1)$. $m \in [1/\sqrt2, \sqrt2)$ için $|t| \le (\sqrt2 - 1)/(\sqrt2 + 1) = 3 - 2\sqrt2 = 0.172$, dolayısıyla her yeni terim bir öncekinin $t^2 < 0.03$ katından da küçüktür.
:::

::: solution exr:elem-hyperbolic
1. @prop:elem-hyperbolic içindeki madde 3'te $y = x$ koyun.
2. @chk:elem-hyperbolic içindeki gibi $\tanh' = 1/\cosh^2 > 0$, dolayısıyla $\tanh$ kesin artandır. $|\sinh x| < \cosh x$ olduğundan $|\tanh x| < 1$ ve $x \to \pm\infty$ iken $\tanh x \to \pm 1$; @thm:intermediate-value görüntü olarak $(-1, 1)$ verir. $\tanh x = y$ denklemini çözmek için $u = e^{2x}$ koyun: o zaman $y = (u - 1)/(u + 1)$, dolayısıyla $u = (1 + y)/(1 - y)$ ve $x = \tfrac12 \ln \frac{1 + y}{1 - y}$.
3. $|y| < 1$ için $\operatorname{artanh} y = L(y)/2 = y + y^3/3 + y^5/5 + \cdots$.
:::

::: solution exr:elem-tan-addition
1. @eq:elem-addition içindeki iki formülü bölün: $\tan(x + y) = \dfrac{\sin x \cos y + \cos x \sin y}{\cos x \cos y - \sin x \sin y}$ ve pay ile paydayı $\cos x \cos y$ ile bölün.
2. $a = \arctan \tfrac12$ ve $b = \arctan \tfrac13$ olsun. $\arctan$ artan ve $\arctan 1 = \pi/4$ olduğundan ikisi de $(0, \pi/4)$ içindedir, dolayısıyla $a + b \in (0, \pi/2)$. O zaman $\tan(a + b) = \frac{1/2 + 1/3}{1 - 1/6} = 1$ ve $\tan$ fonksiyonu $(-\pi/2, \pi/2)$ üzerinde birebir olduğundan $a + b = \pi/4$.
3. $a = \arctan \tfrac15$ ve $b = \arctan \tfrac1{239}$ olsun. O zaman $\tan 2a = \frac{2/5}{1 - 1/25} = \frac5{12}$ ve $\tan 4a = \frac{10/12}{1 - 25/144} = \frac{120}{119}$. $\tan 2a < 1$ olduğundan $2a < \pi/4$, yani $4a \in (0, \pi/2)$ ve $4a - b \in (-\pi/2, \pi/2)$. Son olarak $\tan(4a - b) = \frac{120/119 - 1/239}{1 + 120/(119 \cdot 239)} = \frac{120 \cdot 239 - 119}{119 \cdot 239 + 120} = \frac{28561}{28561} = 1$.
:::

::: hint exr:elem-addition-series
İki seri de mutlak yakınsaktır, dolayısıyla @thm:cauchy-product uygulanır. $\sin x \cos y$ içindeki $2n + 1$ dereceli terimler tek $m$ için $(-1)^n x^{m} y^{2n+1-m}/(m!\,(2n + 1 - m)!)$'dir; $\cos x \sin y$ içindekiler çift $m$ için aynıdır. Birlikte $\frac{(-1)^n}{(2n + 1)!} \sum_{m=0}^{2n+1} \binom{2n+1}{m} x^m y^{2n+1-m} = \frac{(-1)^n (x + y)^{2n+1}}{(2n + 1)!}$ eder.
:::

::: hint exr:elem-log-integral-route
1. @thm:ftc-first ve zincir kuralıyla $x \mapsto L(xy)$ fonksiyonunun türevi $y/(xy) = 1/x = L'(x)$'tir, dolayısıyla $L(xy) - L(x)$ sabittir; $x = 1$ koyun. 2. $L' = 1/x > 0$; $L(2) > 0$ ve $L(1/x) = -L(x)$ olduğundan $L$ her iki yönde de her sınırın ötesinde değerler alır ve gerisini @thm:intermediate-value yapar. 3. @thm:inverse-derivative, $E' = 1/L'(E) = E$ verir.
:::

::: hint exr:elem-functional-equation
1. $f(x) = f(x/2)^2 \ge 0$ ve $f(x_0) = 0$ ise her $x$ için $f(x) = f(x_0) f(x - x_0) = 0$. O zaman $f(0) = f(0)^2$ eşitliği $f(0) = 1$ verir. 2. Tümevarımla $f(n) = a^n$ ve $f(p/q)^q = f(p)$. 3. Rasyonel sayılarda uyuşan iki sürekli fonksiyon her yerde uyuşur, çünkü her gerçek sayı rasyonellerin limitidir. 4. $h(t) = g(e^t)$ için $h(s + t) = h(s) + h(t)$ sağlanır; madde 3'ü $\exp \circ h$ fonksiyonuna uygulayın. Cevap, bir $c$ sabiti için $g = c \ln$'dir.
:::

::: hint exr:elem-e-bounds
1. $e - (1 + 1/n)^n < (1 + 1/n)^{n+1} - (1 + 1/n)^n = (1 + 1/n)^n / n < e/n$. 2. $|\varepsilon_n| \le 1/n^2$ olmak üzere $n \ln(1 + 1/n) = 1 - \frac{1}{2n} + \varepsilon_n$, dolayısıyla $(1 + 1/n)^n = e \cdot e^{-h_n}$ ve $n h_n \to \tfrac12$; $(1 - e^{-h})/h \to 1$ limitini kullanın. 3. $k \le 9$ için on tane $1/k!$ terimi, yaklaşık $1.4 \times 10^6$ olan $n$'ye karşı.
:::

::: hint exr:elem-pi-three
1. $x = \pi/n$ ile: $\frac{2 s_n t_n}{s_n + t_n} = \frac{2n \sin x \tan x}{\sin x + \tan x} = 2n \frac{\sin x}{1 + \cos x} = t_{2n}$ ve $s_n t_{2n} = 2n^2 \sin x \tan(x/2) = 4 n^2 \sin^2(x/2) = s_{2n}^2$. 2. $s_{12} = 3.1058285$, $t_{12} = 3.2153903$, $s_{24} = 3.1326286$, $t_{24} = 3.1596599$. 3. $s_{2n} > s_n$ ve $t_{2n} - s_n = s_n (t_n - s_n)/(s_n + t_n) < (t_n - s_n)/2$.
:::

::: hint exr:elem-float-cos-tan
1. $\cos(r + k\pi/2)$ ifadesini kullanın: dört durum sırasıyla $\cos r$, $-\sin r$, $-\cos r$, $\sin r$ verir. 2. $1/(6.123 \times 10^{-17}) = 1.633 \times 10^{16}$; Go `1.6331239353195392e+16` yazdırır. 3. $\cos(\pi/2 - h) = \sin h \approx h$; Go `6.123233995736757e-17` yazdırır.
:::
