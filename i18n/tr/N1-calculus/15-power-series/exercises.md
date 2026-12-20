---
title: Alıştırmalar
source: content/N1-calculus/15-power-series/exercises.md
source_hash: "320f7e16"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ps-radii {level=1}
Her serinin yakınsaklık yarıçapını bulun.

1. $\sum_{n=1}^\infty \frac{x^n}{n \, 3^n}$.
2. $\sum_{n=1}^\infty \frac{n!}{n^n} x^n$. $(1 + 1/n)^n \to e$ sonucunu kullanın (@def:euler-number).
3. $\sum_{n=0}^\infty \frac{x^{3n}}{8^n}$.
4. $\sum_{n=0}^\infty \frac{(-1)^n x^{2n+1}}{(2n + 1)!}$.
:::

::: exercise exr:ps-interval-ends {level=1}
Her iki uç noktayı da test ederek yakınsaklık aralığını bulun.

1. $\sum_{n=1}^\infty \frac{(x + 1)^n}{\sqrt n}$.
2. $\sum_{n=1}^\infty n x^n$.
3. $\sum_{n=1}^\infty \frac{x^n}{n^2 \, 4^n}$.
:::

::: exercise exr:ps-coefficients {level=1}
Türev hesaplamadan, @eq:ps-coefficient eşitliğini ve bilinen bir seriyi kullanın.

1. $f(x) = \frac{1}{1 + x^2}$ olsun. $f'''(0)$ ve $f^{(10)}(0)$ değerlerini bulun.
2. $g(x) = \frac{x^2}{1 - x}$ olsun. $g^{(5)}(0)$ değerini bulun.
:::

::: exercise exr:ps-differentiate-geometric {level=1}
1. $\sum x^n = \frac{1}{1 - x}$ serisinin türevini alın ve $x$ ile çarparak $|x| < 1$ için $\sum_{n=1}^\infty n x^n = \frac{x}{(1 - x)^2}$ olduğunu gösterin. Buradan $\sum_{n=1}^\infty \frac{n}{2^n} = 2$ sonucunu çıkarın.
2. Adımı yineleyerek $\sum_{n=1}^\infty n^2 x^n = \frac{x(1 + x)}{(1 - x)^3}$ olduğunu gösterin ve $\sum_{n=1}^\infty \frac{n^2}{2^n}$ toplamını bulun.
:::

::: exercise exr:ps-artanh {level=2 compute=true}
1. @eq:ps-log-series eşitliğini $x$ ve $-x$ noktalarında kullanarak $|x| < 1$ için şunu gösterin:
$$ L(x) - L(-x) = 2 \sum_{n=0}^\infty \frac{x^{2n+1}}{2n + 1} . $$
2. Bölüm 16'daki $L(x) = \ln(1 + x)$ ile $x = \frac13$ alarak $\ln 2 = 2 \sum_{n=0}^\infty \frac{1}{(2n + 1) \, 3^{2n+1}}$ eşitliğini elde edin.
3. $n = N$ teriminden başlayan kuyruğun en çok $\frac98 \cdot \frac{2}{(2N + 1) \, 3^{2N+1}}$ olduğunu gösterin. Kaç terim $\ln 2$ değerini $10^{-10}$'dan küçük bir hatayla verir? Toplamı bir programla hesaplayın ve @ex:ps-ln2 içindeki 20 terimle karşılaştırın.
:::

::: exercise exr:ps-ratio-not-enough {level=2}
$c_n = (2 + (-1)^n)^n$ olsun; yani çift $n$ için $c_n = 3^n$, tek $n$ için $c_n = 1$ olur.

1. $c_{n+1}/c_n$ oranının limiti olmadığını gösterin; bu yüzden @prop:ps-ratio-radius uygulanamaz.
2. $\sum c_n x^n$ serisinin yarıçapını @thm:cauchy-hadamard ile bulun.
3. Her iki uç noktada yakınsaklığa karar verin.
:::

::: exercise exr:ps-cube-root {level=2 compute=true}
1. $2 = \bigl(\frac54\bigr)^3 \bigl(1 + \frac{3}{125}\bigr)$ olduğunu kontrol edin; böylece $\sqrt[3]{2} = \frac54 \bigl(1 + \frac{3}{125}\bigr)^{1/3}$ olur.
2. İlk beş $\binom{1/3}{n}$ katsayısını yazın ve $x = \frac{3}{125}$ noktasındaki serinin terimlerinin $n = 1$'den itibaren işaret değiştirdiğini ve mutlak değerce azaldığını gösterin.
3. $\sqrt[3]{2}$ değerini $10^{-11}$'den küçük olduğu ispatlanmış bir hatayla veren en az terim sayısını bulun ve değeri kesin kesirlerle hesaplayın.
:::

::: exercise exr:ps-ode {level=2}
1. $y' = y$ ve $y(0) = 1$ koşullarını sağlayan, $R > 0$ olan bütün $y(x) = \sum c_n x^n$ kuvvet serilerini bulun. @cor:ps-uniqueness sonucunu kullanın.
2. Aynısını $y'' = -y$ denklemi için $y(0) = 0$ ve $y'(0) = 1$ ile, ayrıca $y(0) = 1$ ve $y'(0) = 0$ ile yapın. Bölüm 16 bu üç toplamı $\exp$, $\sin$ ve $\cos$ diye adlandırır; Bölüm 17 bu denklemlerin başka çözümü olmadığını ispatlar.
:::

::: exercise exr:ps-machin {level=2 compute=true}
`examples/N1/machin` içindeki `Pi` programını ya da @alg:machin için kendi programınızı $n = 10$, $100$ ve $1000$ basamak için çalıştırın.

1. $K_5$, $K_{239}$ ve $E$ değerlerini yazın. $K_m \approx (n + g)/(2 \log_{10} m)$ olduğunu gösterin.
2. $g = 10$ değerinin $n = 10^6$ için neden hâlâ yeterli olduğunu açıklayın.
3. Yalnızca $\arctan 1$ serisiyle $n = 1000$ basamak için kaç terim gerekirdi?
:::

::: exercise exr:ps-fibonacci {level=2}
$F_1 = F_2 = 1$ ve $F_{n+2} = F_{n+1} + F_n$ olsun; ayrıca $\varphi = (1 + \sqrt 5)/2$ olsun.

1. $F_{n+1}/F_n \to \varphi$ sonucunu (@exr:seq-golden-ratio) kullanarak $\sum F_{n+1} x^n$ serisinin yarıçapını bulun.
2. $1/\varphi = (\sqrt 5 - 1)/2$ sayısının $1 - x - x^2$ ifadesinin 0'a en yakın kökü olduğunu gösterin ve @ex:ps-fibonacci içindeki serinin bu noktada neden yakınsayamayacağını açıklayın.
:::

::: exercise exr:ps-binomial-end {level=3}
$|x| < 1$ için $B(x) = \sum \binom{1/2}{n} x^n = \sqrt{1 + x}$ olsun.

1. Serinin $x = 1$ noktasında yakınsadığını ve toplamının $\sqrt 2$ olduğunu gösterin.
2. $x = -1$ noktasında ilk terimden sonraki bütün terimlerin negatif olduğunu gösterin. Serinin orada yakınsadığını ve şu eşitliği ispatlayın:
$$ 1 - \frac12 - \frac18 - \frac{1}{16} - \frac{5}{128} - \cdots = 0 . $$
:::

::: exercise exr:ps-log2-direct {level=3}
$1 - \frac12 + \frac13 - \cdots = \ln 2$ eşitliğini @thm:abel kullanmadan, $\ln 2 = \int_0^1 \frac{dt}{1 + t}$ eşitliğinden ispatlayın (Bölüm 11 ve 16). $\frac{1}{1 + t}$ ifadesini sonlu bir geometrik toplam ile bir kalanın toplamı olarak yazın, integral alın ve kalanın integralini $\frac{1}{n + 1}$ ile sınırlayın.
:::

::: exercise exr:ps-recenter {level=3}
$f(x) = \sum c_n x^n$ serisinin yarıçapı $R > 0$ olsun ve $|a| < R$ olsun. $f$ fonksiyonunun $a$ noktasında analitik olduğunu ispatlayın: $|x - a| < R - |a|$ için
$$ f(x) = \sum_{k=0}^\infty b_k (x - a)^k \qquad\text{burada}\qquad b_k = \sum_{n=k}^\infty \binom{n}{k} c_n a^{n-k} . $$
@cor:ps-smooth ile $b_k = f^{(k)}(a)/k!$ olduğu sonucuna varın.
:::

::: exercise exr:ps-harmonic-product {level=3}
$H_n = 1 + \frac12 + \dots + \frac1n$ olsun.

1. $\sum H_n x^n$ serisinin yarıçapının 1 olduğunu gösterin. $1 \le H_n \le n$ eşitsizliğini kullanın.
2. @ex:ps-product-examples ve $\sum_{n \ge 1} x^n/n = -\ln(1 - x)$ eşitliğini (Bölüm 16) kullanarak $\sum_{n=1}^\infty \frac{H_n}{2^n}$ toplamını bulun.
3. $\sum H_n x^n \cdot (1 - x)$ ifadesinin türevini alın ve @cor:ps-uniqueness ile madde 2'nin sonucunu başka bir yoldan kontrol edin.
:::

::: exercise exr:ps-tauber {level=4 source=tauber1897}
$f(x) = \sum c_n x^n$ serisi $|x| < 1$ için yakınsasın, $x \to 1^-$ iken $f(x) \to s$ olsun ve $n c_n \to 0$ olsun. $\sum c_n$ serisinin yakınsadığını ve toplamının $s$ olduğunu ispatlayın. Sonra $f(x) \to s$ olan, $n c_n \not\to 0$ olan ve yine de yakınsayan bir seri bulun; böylece koşulun yeterli olduğunu ama gerekli olmadığını gösterin.
:::

## Konuşalım

- $\sum (-1)^n x^{2n}$ serisi $|x| = 1$ noktasında durur, ama toplamı olan $1/(1 + x^2)$ fonksiyonu $\mathbb{R}$ üzerinde pürüzsüzdür. Bir arkadaşınızla olası nedenleri sıralayın ve bunları serisinin yarıçapı 2 olan $1/(4 + x^2)$ üzerinde deneyin.
- @fig:ps-abel ile, $1 - \frac12 + \frac13 - \cdots = \ln 2$ eşitliğinin neden Abel teoremini gerektirdiğini ve $1/(1 + x)$ toplamları $\frac12$'ye yakınsarken $1 - 1 + 1 - \cdots$ toplamının neden $\frac12$'ye eşit olmadığını bir arkadaşınıza açıklayın.
- Küçük proje: $\pi$ sayısını hem @alg:machin ile hem de $1 - \frac13 + \frac15 - \cdots$ Leibniz serisiyle hesaplayan bir program yazın. İkisi için de doğru basamakları terim sayısına karşı çizin.
