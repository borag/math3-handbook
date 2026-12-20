---
title: Çözümler
source: content/N1-calculus/12-techniques/solutions.md
source_hash: "db26970a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tech-table
1. $\int_0^1 \frac{dx}{2x + 1} = \big[ \tfrac12 \ln(2x + 1) \big]_0^1 = \tfrac12 \ln 3 \approx 0.5493$ ve $\int_0^{\pi/2} \cos 2x \, dx = \big[ \tfrac12 \sin 2x \big]_0^{\pi/2} = 0$.
2. $\ln(1 + e^x)$, $g'/g$ kuralı ve $g = 1 + e^x > 0$ ile.
3. $1/x$ fonksiyonu 0'da tanımlı değildir ve $\ln \lvert x \rvert$ de 0'da tanımlı değildir. Temel teoremin ikinci biçimi, bütün kapalı aralıkta bir ters türev ister. $1/x$ fonksiyonu 0 yakınında sınırsız olduğu için $\int_{-1}^1 dx/x$ bir Riemann integrali olarak yoktur.
:::

::: answer chk:tech-partial-fractions
1. $\frac{1}{x^2 - 4} = \frac{1/4}{x - 2} - \frac{1/4}{x + 2}$. Kapatma kuralı $x = 2$ için $\frac{1}{2 + 2}$, $x = -2$ için $\frac{1}{-2 - 2}$ verir.
2. $\tfrac14 \big[ \ln(x - 2) - \ln(x + 2) \big]_3^5 = \tfrac14 (\ln 3 - \ln 7 + \ln 5) = \tfrac14 \ln \tfrac{15}{7} \approx 0.1905$.
3. Bu zaten $B = 1$ ve $C = 0$ olan $\frac{Bx + C}{(x^2 + 1)^2}$ biçiminde basit bir parçadır. $g = x^2 + 1$ ve $r = -2$ ile $g^r g'$ kuralı, $-\frac{1}{2 (x^2 + 1)}$ ters türevini verir.
:::

::: answer chk:tech-trigonometric
1. $\cos^2 x = \tfrac12 (1 + \cos 2x)$ eşitliği $\frac\pi4$ verir. $\sin x \cos x = \tfrac12 \sin 2x$ ile ikinci integral $\big[ -\tfrac14 \cos 2x \big]_0^{\pi/2} = \tfrac12$ olur.
2. $\sin 2x \sin 3x = \tfrac12 (\cos x - \cos 5x)$ ve iki kosinüsün de $[0, \pi]$ üzerindeki integrali 0'dır. Yani integral, @eq:tech-orthogonality eşitliğinin söylediği gibi 0'dır.
3. $\theta \in [0, \pi/6]$ için $x = \sin \theta$ alınırsa $dx = \cos \theta \, d\theta$ olur ve orada $\cos \theta > 0$ olduğundan $\sqrt{1 - \sin^2 \theta} = \cos \theta$ olur. İntegral $\int_0^{\pi/6} d\theta = \frac\pi6$ olur. Tablo da $\arcsin \tfrac12 - \arcsin 0 = \frac\pi6$ verir.
:::

::: answer chk:tech-improper
1. $\int_0^b x e^{-x^2} \, dx = \tfrac12 (1 - e^{-b^2}) \to \tfrac12$. $c < 1$ için $\int_0^c \frac{dx}{\sqrt{1 - x}} = 2 - 2 \sqrt{1 - c} \to 2$.
2. $\infty$'da evet: $0 < \frac{1}{x^3 + x} \le \frac{1}{x^3}$ ve @prop:improper-comparison uygulanır. 0'da hayır: $(0, 1]$ üzerinde $\frac{1}{x^3 + x} = \frac{1}{x (1 + x^2)} \ge \frac{1}{2x}$ ve $\int_0^1 \frac{dx}{x}$ ıraksar.
3. Hayır. @exr:tech-tail-not-zero alıştırmasının 1. maddesi, integrali yakınsak olan ve her $n \ge 2$ için $f(n) = 1$ olan sürekli bir $f \ge 0$ verir. $f$ azalansa ya da $f(x)$'in bir limiti varsa limit 0'dır (madde 2 ve 3).
:::

::: answer chk:tech-integral-test
1. $f(x) = \frac{x}{x^2 + 1}$ olsun. O zaman $x \ge 1$ için $f'(x) = \frac{1 - x^2}{(x^2 + 1)^2} \le 0$ olur, yani $f$, $[1, \infty)$ üzerinde azalır. $\int_1^b f = \tfrac12 \ln \frac{b^2 + 1}{2} \to \infty$ olduğundan seri ıraksar.
2. Kısmi toplam $1 + \tfrac18 + \tfrac{1}{27} + \tfrac{1}{64} + \tfrac{1}{125} \approx 1.18566$'dır. Kuyruk, $\int_6^\infty x^{-3} \, dx = \tfrac{1}{72}$ ile $\int_5^\infty x^{-3} \, dx = \tfrac{1}{50}$ arasındadır. Yani $1.19955 < \sum 1/k^3 < 1.20567$. Toplam yaklaşık $1.20206$'dır.
3. $H_{1000} \approx \ln 1000 + \gamma + \frac{1}{2000} \approx 6.9078 + 0.5772 + 0.0005 = 7.4855$.
:::

::: answer chk:tech-gaussian
1. $[-b, b]$ üzerinde $u = 2x$ değişken değiştirmesini yapın (@cor:ftc-linear-substitution). İntegral $\tfrac12 \int_{-\infty}^\infty e^{-u^2} \, du = \frac{\sqrt \pi}{2}$ olur.
2. $-\tfrac12 e^{-x^2}$ bir ters türevdir, dolayısıyla integral $\tfrac12$'dir. $x$ çarpanı, $-2$ sabiti farkıyla, iç fonksiyon $-x^2$'nin türevidir, bu yüzden $e^{g} g'$ kuralı uygulanır. $x$ çarpanı olmadan kapalı formda bir ters türev yoktur.
3. Lemma, 0'ı içeren açık aralık $J = (-T, T)$ üzerinde uygulanır ve @prop:zero-derivative-constant, $\mathbb{R}$ üzerinde uygulanır. İkisi de $t$'nin 0'ın iki yanında olmasını ister. İspat negatif $t$'den kaçınabilir: $[0, T]$ üzerinde $G$ ve $H$ fonksiyonları süreklidir ve $(0, T)$ üzerindeki türevlerinin toplamı 0'dır, bu yüzden ortalama değer teoremi $t \in [0, T]$ için $G(t) + H(t) = G(0) + H(0)$ verir.
:::

::: answer chk:tech-gamma-stirling
1. $\Gamma(4) = 3! = 6$. $u = 2t$ değişken değiştirmesi $\int_0^\infty t^3 e^{-2t} \, dt = \frac{1}{16} \int_0^\infty u^3 e^{-u} \, du = \frac{6}{16} = \frac38$ verir.
2. $W_4 = \frac\pi2 \cdot \frac{1 \cdot 3}{2 \cdot 4} = \frac{3\pi}{16}$ ve $W_5 = \frac{2 \cdot 4}{3 \cdot 5} = \frac{8}{15}$.
3. $\sqrt{40\pi} \, (20/e)^{20} \approx 2.4228 \times 10^{18}$. $20!$ ile oranı yaklaşık $1.0042$'dir, yani hata yaklaşık $\%0.4$'tür ve $\frac{1}{12 \cdot 20} \approx 0.0042$'ye yakındır.
:::

## Alıştırmalar

::: solution exr:tech-table-practice
1. $\big[ e^x + x^2 \big]_0^1 = e + 1 - 1 = e$.
2. $\big[ \tfrac12 \sin 2x \big]_0^{\pi/4} = \tfrac12$.
3. $\big[ \tfrac12 (\ln x)^2 \big]_1^e = \tfrac12$, $g = \ln$ ile $g^r g'$ kuralından.
4. $\big[ e^{x^2} \big]_0^1 = e - 1$.
5. $\big[ 2 \sqrt{1 + x} \big]_0^3 = 4 - 2 = 2$.
:::

::: solution exr:tech-parts-practice
1. $\int_0^1 x e^x \, dx = \big[ x e^x \big]_0^1 - \int_0^1 e^x \, dx = e - (e - 1) = 1$.
2. $f = \ln x$ ve $g = x^2/2$ ile: $\big[ \tfrac12 x^2 \ln x \big]_1^e - \int_1^e \tfrac12 x \, dx = \tfrac{e^2}{2} - \tfrac{e^2 - 1}{4} = \tfrac{e^2 + 1}{4} \approx 2.0973$.
3. İki adım, $-x^2 \cos x + 2x \sin x + 2 \cos x$ ters türevini verir. Değerleri $\pi$'de $\pi^2 - 2$, 0'da $2$'dir, yani integral $\pi^2 - 4 \approx 5.8696$'dır.
4. @ex:tech-exp-sine içindeki gibi, iki adım $\tfrac12 e^x (\sin x + \cos x)$ ters türevini verir. İntegral $\tfrac12 e^{\pi/2} - \tfrac12 = \frac{e^{\pi/2} - 1}{2} \approx 1.9052$'dir.
:::

::: solution exr:tech-pf-practice
1. $\frac{1}{x^2 - 1} = \frac12 \big( \frac{1}{x - 1} - \frac{1}{x + 1} \big)$, yani integral $\tfrac12 \big[ \ln \frac{x - 1}{x + 1} \big]_2^3 = \tfrac12 \big( \ln \tfrac12 - \ln \tfrac13 \big) = \tfrac12 \ln \tfrac32 \approx 0.2027$'dir.
2. Önce bölün: $\frac{x^2}{x + 1} = x - 1 + \frac{1}{x + 1}$. İntegral $\tfrac12 - 1 + \ln 2 = \ln 2 - \tfrac12 \approx 0.1931$'dir.
3. $\frac{1}{x^2 (x + 1)} = \frac{1}{x^2} - \frac1x + \frac{1}{x + 1}$. İntegral $\tfrac12 - \ln 2 + (\ln 3 - \ln 2) = \tfrac12 + \ln \tfrac34 \approx 0.2123$'tür.
4. $x^2 + x + 1 = (x + \tfrac12)^2 + \tfrac34$, yani bir ters türev $\frac{2}{\sqrt 3} \arctan \frac{2x + 1}{\sqrt 3}$'tür. İntegral $\frac{2}{\sqrt 3} \big( \frac\pi3 - \frac\pi6 \big) = \frac{\pi}{3 \sqrt 3} \approx 0.6046$'dır.
:::

::: solution exr:tech-improper-practice
1. $\int_1^b x^{-3} \, dx = \tfrac12 (1 - b^{-2}) \to \tfrac12$. Yakınsar.
2. $\int_c^1 \ln x \, dx = \big[ x \ln x - x \big]_c^1 = -1 - c \ln c + c \to -1$, çünkü @prop:elem-log-slow ile $c \ln c \to 0$. $-1$'e yakınsar.
3. Kısmi integrasyonla $\int_0^b x e^{-x} \, dx = 1 - (b + 1) e^{-b} \to 1$. $1 = \Gamma(2)$'ye yakınsar.
4. $\int_2^b \frac{dx}{x \ln x} = \ln \ln b - \ln \ln 2 \to \infty$. Iraksar.
5. $c \to 0^+$ iken $\int_c^1 x^{-2} \, dx = \frac1c - 1 \to \infty$. $[0, 1]$ üzerindeki kısım ıraksar, dolayısıyla bütün integral ıraksar. İntegrand pozitif olduğundan $\big[ -\frac1x \big]_{-1}^{1} = -2$ formülü yanlıştır.
:::

::: solution exr:tech-trig-powers
1. $\sin^4 x = \tfrac14 (1 - \cos 2x)^2 = \tfrac14 \big( 1 - 2 \cos 2x + \tfrac12 + \tfrac12 \cos 4x \big)$. $[0, \pi/2]$ üzerinde kosinüslerin integrali 0'dır, yani integral $\tfrac14 \cdot \tfrac32 \cdot \tfrac\pi2 = \tfrac{3\pi}{16}$'dır.
2. $s = \sin x$ ile $g^r g'$ kuralı $\big[ s - \tfrac23 s^3 + \tfrac15 s^5 \big]_0^1 = 1 - \tfrac23 + \tfrac15 = \tfrac{8}{15}$ verir.
3. $\sin^2 x \cos^2 x = \tfrac14 \sin^2 2x = \tfrac18 (1 - \cos 4x)$. $[0, \pi]$ üzerindeki integral $\tfrac\pi8$'dir.
:::

::: solution exr:tech-weierstrass
1. $\theta = \arctan t$ olsun, yani $\tan \theta = t$ ve $\cos \theta > 0$. $\cos^2 \theta + \sin^2 \theta = 1$ eşitliğinden $\cos^2 \theta = \frac{1}{1 + t^2}$ bulunur. Toplam formülleri $\cos 2\theta = \cos^2 \theta - \sin^2 \theta = \cos^2 \theta \, (1 - t^2) = \frac{1 - t^2}{1 + t^2}$ ve $\sin 2\theta = 2 \sin \theta \cos \theta = 2t \cos^2 \theta = \frac{2t}{1 + t^2}$ verir.
2. $g(0) = 0$, $g(1) = \frac\pi2$ ve $g'(t) = \frac{2}{1 + t^2}$. $2 + \cos g(t) = \frac{3 + t^2}{1 + t^2}$ olduğundan @thm:substitution, $\int_0^1 \frac{2 \, dt}{3 + t^2} = \frac{2}{\sqrt 3} \big[ \arctan \frac{t}{\sqrt 3} \big]_0^1 = \frac{2}{\sqrt 3} \cdot \frac\pi6 = \frac{\pi}{3 \sqrt 3} \approx 0.6046$ verir.
3. $\cos g$, $\sin g$ ve $g'$ fonksiyonları $t$'nin rasyonel fonksiyonlarıdır ve rasyonel fonksiyonların toplamı, çarpımı ve oranı rasyoneldir. Yani yeni integrand rasyoneldir ve @cor:tech-rational-antiderivative uygulanır.
:::

::: solution exr:tech-quadratic-recursion
1. $f = (1 + x^2)^{-k}$ ve $g = x$ ile: $J_k = \big[ x (1 + x^2)^{-k} \big]_0^1 + 2k \int_0^1 \frac{x^2}{(1 + x^2)^{k+1}} \, dx$. $x^2 = (1 + x^2) - 1$ yazın. O zaman $J_k = 2^{-k} + 2k (J_k - J_{k+1})$ olur, bu da formüldür.
2. $J_1 = \arctan 1 = \frac\pi4$. Sonra $J_2 = \frac{1/2 + \pi/4}{2} = \frac14 + \frac\pi8 \approx 0.6427$, @ex:tech-tan-substitution içindeki gibi, ve $J_3 = \frac{1/4 + 3 J_2}{4} = \frac14 + \frac{3\pi}{32} \approx 0.5445$.
3. Çarpım kuralı $\big( x (1 + x^2)^{-k} \big)' = (1 + x^2)^{-k} - 2k x^2 (1 + x^2)^{-k-1} = (1 - 2k)(1 + x^2)^{-k} + 2k (1 + x^2)^{-k-1}$ verir. $(1 + x^2)^{-k-1}$ için çözün.
:::

::: solution exr:tech-sin-over-x
1. $\int_1^b \frac{\sin x}{x} \, dx = \big[ -\frac{\cos x}{x} \big]_1^b - \int_1^b \frac{\cos x}{x^2} \, dx$. $\lvert \cos b / b \rvert \le 1/b$ olduğundan sınır terimi $\cos 1$'e yakınsar. Son integral mutlak yakınsaktır, çünkü $\lvert \cos x \rvert / x^2 \le 1/x^2$ (@prop:tech-absolute-convergence). Yani integral yakınsar.
2. $\lvert \sin x \rvert \le 1$ eşitsizliği $\lvert \sin x \rvert \ge \sin^2 x$ verir. Sonra $\int_1^b \frac{\lvert \sin x \rvert}{x} \, dx \ge \frac12 \int_1^b \frac{dx}{x} - \frac12 \int_1^b \frac{\cos 2x}{x} \, dx$. Son integralin, madde 1'in yöntemiyle, $b \to \infty$ iken bir limiti vardır ve $\frac12 \ln b \to \infty$. Yani integral ıraksar.
3. $f(0) = 1$ ve $x > 0$ için $f(x) = \frac{\sin x}{x}$ olsun. O zaman $f$, $[0, 1]$ üzerinde süreklidir, dolayısıyla $\int_0^1 f$ sıradan bir integraldir ve $(0, 1]$ üzerindeki has olmayan integral, integral fonksiyonunun sürekliliği nedeniyle aynı değere sahiptir. $[1, \infty)$ üzerinde integral madde 1'den dolayı yakınsar. $\lvert f \rvert$ integrali madde 2'den dolayı ıraksar. Değer $\frac\pi2$'dir ve bunu sonraki bir cilt ispatlar.
:::

::: solution exr:tech-gamma-recursion
1. $[c, b]$ üzerinde $\int_c^b t^x e^{-t} \, dt = \big[ -t^x e^{-t} \big]_c^b + x \int_c^b t^{x-1} e^{-t} \, dt$. $c \to 0^+$ iken $x > 0$ olduğundan $c^x e^{-c} \to 0$. $b \to \infty$ iken, $n \ge x$ bir tam sayı ve $b \ge 1$ olmak üzere $b^x e^{-b} \le b^n e^{-b} \to 0$. Yani $\Gamma(x + 1) = x \Gamma(x)$.
2. $\Gamma(\tfrac52) = \tfrac32 \cdot \tfrac12 \sqrt \pi = \tfrac34 \sqrt \pi \approx 1.3293$ ve $\Gamma(\tfrac72) = \tfrac52 \Gamma(\tfrac52) = \tfrac{15}{8} \sqrt \pi \approx 3.3234$.
3. Tümevarımla $\Gamma(n + \tfrac12) = (n - \tfrac12)(n - \tfrac32) \cdots \tfrac12 \sqrt \pi = \frac{1 \cdot 3 \cdots (2n - 1)}{2^n} \sqrt \pi$. Pay ve paydayı $2 \cdot 4 \cdots (2n) = 2^n n!$ ile çarpın.
:::

::: solution exr:tech-which-converge
1. Yakınsar, çünkü integrand en fazla $x^{-3/2}$'dir. $u = \sqrt{1 + x}$ ile integral $\int_{\sqrt 2}^\infty \frac{2 \, du}{u^2 - 1} = \ln \frac{\sqrt 2 + 1}{\sqrt 2 - 1} = 2 \ln(1 + \sqrt 2) \approx 1.7627$ olur.
2. Iraksar, çünkü integrand $(0, 1]$ üzerinde en az $\frac{1}{2x}$'tir.
3. $x = u^2$ ile integral $\int_0^\infty \frac{2 \, du}{1 + u^2} = \pi$ olur. Yakınsar.
4. Bir ters türev $2 \sqrt x \ln x - 4 \sqrt x$'tir ve @prop:elem-log-slow ile $x \to 0^+$ iken $\sqrt x \ln x \to 0$. İntegral $-4$'e yakınsar.
5. Bir ters türev $-\frac{\ln x + 1}{x}$'tir ve $\infty$'da 0'a yakınsar. İntegral 1'e yakınsar.
6. $(0, \pi/2]$ üzerinde $0 < \sin x \le x$, yani $\frac{1}{\sin x} \ge \frac1x$ ve integral 0'da ıraksar.
:::

::: solution exr:tech-tail-not-zero
1. $n \ge 2$ için $f$, $[n - n^{-2}, n + n^{-2}]$ üzerinde yüksekliği 1 olan çadır olsun ve başka yerde $f = 0$ olsun. $n^{-2} \le \frac14$ olduğundan çadırlar çakışmaz. $n$'deki çadırın alanı $n^{-2}$'dir. Yani her $b$ için $\int_1^b f \le \sum_{n \ge 2} n^{-2} < 1$. İntegral fonksiyonu artandır ve sınırlıdır, dolayısıyla bir limiti vardır.
2. $F(x) = \int_a^x f$ olsun ve limiti $I$ olsun. $x > a$ için $m = \frac{a + x}{2}$ alın. $f$ azalan olduğundan $[m, x]$ üzerinde $f \ge f(x)$, yani $0 \le f(x) \cdot \frac{x - a}{2} \le F(x) - F(m)$. $x \to \infty$ iken $F(x) - F(m) \to I - I = 0$ ve dolayısıyla $f(x) \le \frac{2}{x - a} (F(x) - F(m)) \to 0$.
3. $L > 0$ olsun. O zaman bir $[x_0, \infty)$ üzerinde $f \ge \frac L2$ olur, yani $\int_{x_0}^b f \ge \frac L2 (b - x_0) \to \infty$, bu bir çelişkidir. $L < 0$ durumu $-f$ ile aynıdır.
:::

::: solution exr:tech-zeta-tails
1. $n$ terimden sonraki kuyruk $\frac{1}{n + 1}$ ile $\frac1n$ arasındadır. Yani yaklaşık bir milyon terim gerekir: $n = 10^6$ için kuyruk $10^{-6}$'nın biraz altındadır ve $n < 10^6 - 1$ için kuyruk $10^{-6}$'nın üstündedir.
2. Kısmi toplamı kuyruk sınırlarına ekleyin. $n = 1000$ için genişlik $\frac1n - \frac{1}{n + 1} = \frac{1}{n (n + 1)} \approx 10^{-6}$'dır. $\sum_{k=1}^{1000} 1/k^2 \approx 1.6439346$ ile bu, $1.6449336 \le \sum 1/k^2 \le 1.6449346$ verir.
3. $n$ terimden sonraki kuyruk $\frac{1}{3 (n + 1)^3}$ ile $\frac{1}{3n^3}$ arasındadır. $n = 70$ için üst sınır yaklaşık $9.7 \times 10^{-7}$'dir ve $n = 68$ için alt sınır yaklaşık $1.01 \times 10^{-6}$'dır. Yani 70 terim yeter, 68 terim yetmez.
:::

::: solution exr:tech-harmonic-compute
1. @sec:tech-integral-test içindeki tablo, $n = 10^5$ için $\varepsilon_n \approx 5.0 \times 10^{-6}$ ve $n = 10^6$ için $\varepsilon_n \approx 5.0 \times 10^{-7}$ ile devam eder. Her satırda $n \varepsilon_n$, $\frac12$'ye yakındır.
2. En küçük $n$ değeri 12 367'dir. $e^{10 - \gamma} \approx 12\,366.97$ olduğundan $H_n \approx \ln n + \gamma$ tahmini bunu öngörür ve $\frac{1}{2n}$ terimi onu değiştiremeyecek kadar küçüktür.
3. 32 bitlik kayan noktalı sayılarla, $k = 1$'den yukarı doğru toplam $2\,097\,151$ terimden sonra $15.403683$'te durur. Bundan sonra $1/k$, 15.4 yakınındaki komşu kayan noktalı sayılar arasındaki aralığın yarısından küçüktür, bu yüzden her toplama aynı sayıya geri yuvarlanır. $k = 10^7$'den aşağı doğru toplam yaklaşık $16.68603$ verir; bu, gerçek değer olan $H_{10^7} \approx 16.69531$'e yakındır. Küçük terimleri önce toplarsanız, kayan noktalı sayının tutabileceği bir değere ulaşırlar.
:::

::: solution exr:tech-gaussian-moments
1. $[0, b]$ üzerinde, $f = x$ ve $g = -\frac12 e^{-x^2}$ ile: $\int_0^b x^2 e^{-x^2} \, dx = -\tfrac12 b e^{-b^2} + \tfrac12 \int_0^b e^{-x^2} \, dx \to \frac{\sqrt \pi}{4}$. Simetriden bütün integral $\frac{\sqrt \pi}{2}$'dir.
2. $[c, b]$ üzerinde, $g(x) = x^2$ ile @thm:substitution, $\int_c^b x^{2n} e^{-x^2} \, dx = \frac12 \int_c^b (x^2)^{n - 1/2} e^{-x^2} \, 2x \, dx = \frac12 \int_{c^2}^{b^2} t^{n - 1/2} e^{-t} \, dt$ verir. $c \to 0^+$ ve $b \to \infty$ alın.
3. $x = \sqrt 2 \, u$ değişken değiştirmesini yapın. İntegral $\frac{1}{\sqrt{2\pi}} \int 2u^2 e^{-u^2} \sqrt 2 \, du = \frac{2 \sqrt 2}{\sqrt{2\pi}} \cdot \frac{\sqrt \pi}{2} = 1$ olur.
:::

::: solution exr:tech-limit-comparison
1. $x \ge x_0$ için $\lvert f/g - L \rvert < \frac L2$ olacak şekilde $x_0$ alın. O zaman $[x_0, \infty)$ üzerinde $\frac L2 g \le f \le \frac{3L}{2} g \le 2L g$ olur ve @prop:improper-comparison iki yönü de verir. $[a, x_0]$ üzerinde iki integral de sıradandır.
2. $\frac{1}{\sqrt{x^3 + 1}} \big/ x^{-3/2} \to 1$, yani birinci integral yakınsar. $\frac{x + 1}{x^2 + 5} \big/ \frac1x \to 1$, yani ikincisi ıraksar.
3. $\sqrt{x + 1} - \sqrt x = \frac{1}{\sqrt{x + 1} + \sqrt x}$, yani integrandın $\frac12 x^{-3/2}$'ye bölümü 1'e yakınsar. İntegral yakınsar.
:::

::: solution exr:tech-euler-constant
1. $d_k - d_{k+1} = \ln(k + 1) - \ln k - \frac{1}{k + 1} = \int_k^{k+1} \frac{dx}{x} - \frac{1}{k + 1}$. $t_k$ tanımını yerine koyun. $d_k \to \gamma$ olduğundan $\varepsilon_n = d_n - \gamma = \sum_{k \ge n} (d_k - d_{k+1})$ olur ve ilk kısımlar teleskopik olarak $\frac{1}{2n}$'ye sadeleşir.
2. $1/x$ fonksiyonu $(0, \infty)$ üzerinde dışbükeydir, çünkü ikinci türevi $2/x^3$ pozitiftir. Bu yüzden grafiği $[k, k + 1]$ üzerindeki kirişin altında kalır, bu da $t_k \ge 0$ verir, ve $m = k + \frac12$ noktasındaki teğetin üstünde kalır, bu da $\int_k^{k+1} \frac{dx}{x} \ge \frac1m$ verir, çünkü teğetin doğrusal kısmının integrali 0'dır. Sonra $t_k \le \frac{2k + 1}{2k (k + 1)} - \frac{2}{2k + 1} = \frac{1}{2k (k + 1)(2k + 1)}$.
3. Sağ taraf $\frac{2k + 1}{8 k^2 (k + 1)^2}$'dir. Eşitsizlik doğru olan $4k (k + 1) \le (2k + 1)^2$'ye iner. $k \ge n$ üzerinden toplayın: sağ taraf teleskopik olarak $\frac{1}{8n^2}$'ye sadeleşir.
4. $\varepsilon_{10}$, $0.05 - 0.00125$ ile $0.05$ arasındadır, yani $\gamma = d_{10} - \varepsilon_{10}$, $0.57638$ ile $0.57763$ arasındadır.
:::

::: solution exr:tech-central-binomial
1. $n W_n = (n - 1) W_{n-2}$ eşitliğinden $n W_n W_{n-1} = (n - 1) W_{n-1} W_{n-2}$ elde ederiz. Yani $n W_n W_{n-1}$ sabittir ve $1 \cdot W_1 W_0 = \frac\pi2$'ye eşittir.
2. $1 \cdot 3 \cdots (2n - 1) = \frac{(2n)!}{2^n n!}$ ve $2 \cdot 4 \cdots (2n) = 2^n n!$. Yani $W_{2n} = \frac\pi2 \cdot \frac{(2n)!}{4^n (n!)^2}$.
3. $b = \binom{2n}{n} 4^{-n}$ olsun. O zaman $W_{2n}^2 \ge W_{2n} W_{2n+1} = \frac{\pi}{2 (2n + 1)}$ ve $W_{2n}^2 \le W_{2n} W_{2n-1} = \frac{\pi}{4n}$. $W_{2n} = \frac\pi2 b$ ile bunlar $\frac{1}{\pi (n + 1/2)} \le b^2 \le \frac{1}{\pi n}$ verir.
4. $182\,570 \le 184\,756 \le 187\,079$.
:::

::: solution exr:tech-dirichlet-test
1. $F(a) = 0$ olduğundan $\int_a^b f g = F(b) g(b) - \int_a^b F g'$. $\lvert F(b) \rvert \le M$ ve $g(b) \to 0$ olduğundan ilk terim 0'a yakınsar. $g' \le 0$ olduğundan $\lvert F g' \rvert \le -M g'$ ve $\int_a^b (-M g') = M (g(a) - g(b)) \le M g(a)$. Yani $\int_a^\infty F g'$ mutlak yakınsaktır ve $\int_a^\infty f g$ yakınsar.
2. $\lvert F(x) \rvert = \lvert \cos 1 - \cos x \rvert \le 2$ olan $f = \sin$ ve $g(x) = x^{-p}$ alın.
3. $p > 1$ için $\lvert \sin x \rvert x^{-p} \le x^{-p}$, yani mutlak yakınsaktır. $0 < p \le 1$ için $[1, \infty)$ üzerinde $\lvert \sin x \rvert x^{-p} \ge \lvert \sin x \rvert / x$, yani @exr:tech-sin-over-x gereğince mutlak yakınsak değildir.
:::

::: hint exr:tech-stirling-bounds
1. $r_n = s_n / \sqrt{2\pi}$ ve $\ln s_n = 1 - \sum_{k < n} a_k$, oysa $\ln \sqrt{2\pi} = 1 - \sum_{k \ge 1} a_k$.
2. $u = \frac{1}{2k + 1}$ olsun. O zaman $1 + \frac1k = \frac{1 + u}{1 - u}$ ve $k + \frac12 = \frac{1}{2u}$. $[0, 1)$ üzerinde $\varphi(u) = \ln \frac{1 + u}{1 - u} - 2u - \frac23 \cdot \frac{u^3}{1 - u^2}$ olsun. $\varphi(0) = 0$ ve $\varphi'(u) = -\frac43 \cdot \frac{u^4}{(1 - u^2)^2} \le 0$ olduğunu gösterin. Buradan $a_k \le \frac{u^2}{3 (1 - u^2)} = \frac{1}{12 k (k + 1)}$ sonucunu çıkarın.
3. $\sum_{k \ge n} \frac{1}{k (k + 1)} = \frac1n$ toplamını teleskopik olarak hesaplayın.
4. İki değer yaklaşık $3.0363 \times 10^{64}$ ve $3.0414 \times 10^{64}$'tür.
:::
