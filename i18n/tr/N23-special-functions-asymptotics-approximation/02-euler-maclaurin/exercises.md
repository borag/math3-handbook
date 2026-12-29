---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/exercises.md
source_hash: "c4c088cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:eums-b4 {level=1}
1. $B_4(x) = x^4 - 2x^3 + x^2 - \frac{1}{30}$ ve $B_4 - B_4(x) = -x^2 (1 - x)^2$ olduğunu gösterin.
2. Her $N \ge 1$ tam sayısı için $\sum_{k=0}^{N-1} k^3 = \Big( \frac{N(N - 1)}{2} \Big)^2$ olduğunu çıkarın.
:::

::: exercise exr:eums-harmonic-block {level=1}
$\sum_{k=101}^{200} \frac1k$ toplamını $\ln 2$'den, $\frac{f(b) - f(a)}{2}$ ve $T_1$ düzeltmeleriyle hesaplayın. @thm:eums-sign-of-error gereğince toplam hangi sayılar arasındadır?
:::

::: exercise exr:eums-factorial {level=1}
$\ln 100!$'i @thm:eums-stirling ile altı ondalık basamağa kadar hesaplayın ve altı basamağın hepsinin doğru olduğunu ispatlayın.
:::

::: exercise exr:eums-polynomial {level=1}
$f$, $d$. dereceden bir polinom olsun.

1. $m \ge d$ ve $m \ge 1$ ise bütün $a < b$ tam sayıları için @eq:eums-euler-maclaurin içindeki integralin 0 olduğunu gösterin. $d \ge 3$ tek sayıysa aynısını $m = d - 1$ için gösterin.
2. $\sum_{k=1}^{n} k^5$ toplamını $n$'nin bir polinomu olarak bulun.
:::

::: exercise exr:eums-half {level=2}
1. Her $n \ge 0$ için $B_n(\frac12) = -(1 - 2^{1-n}) B_n$ olduğunu gösterin.
2. $f$'nin $[a, b]$ üzerinde dört sürekli türevi, $h = \frac{b - a}{n}$ ve $M_n = h \sum_{k=1}^{n} f \big( a + (k - \frac12) h \big)$ orta nokta toplamı olsun. $n \to \infty$ iken $M_n = \int_a^b f \, dx - \frac{h^2}{24} (f'(b) - f'(a)) + O(h^4)$ olduğunu gösterin.
:::

::: exercise exr:eums-multiplication {level=2}
1. Bütün $m \ge 1$ ve $n \ge 0$ tam sayıları ve bütün $x \in \mathbb{C}$ için $B_n(mx) = m^{n-1} \sum_{k=0}^{m-1} B_n \big( x + \frac km \big)$ olduğunu gösterin.
2. Çift $n$ için $B_n(\frac13)$'ü $B_n$'nin bir katı olarak bulun.
3. $n \ge 2$ olsun. $m$ aralıklı yamuk kuralı, $[0, 1]$ üzerinde $\tilde B_n$ fonksiyonu için ne verir?
:::

::: exercise exr:eums-simpson {level=2}
$f$'nin $[a, b]$ üzerinde altı sürekli türevi olsun ve $h = \frac{b - a}{n}$ olsun. Simpson kuralı $S_n = \frac{4 Q_{2n}(f) - Q_n(f)}{3}$'tür.

1. $n \to \infty$ iken $S_n = \int_a^b f \, dx + \frac{h^4}{2880} (f'''(b) - f'''(a)) + O(h^6)$ olduğunu gösterin.
2. $[1, 2]$ üzerinde $f(x) = \frac1x$ ve $n = 4$ için kural $S_4 = 0.6931545307$ verir. $S_4 - \ln 2$'nin ana parçasını çıkarın. Önce ve sonra $\ln 2$'nin kaç ondalık basamağını elde edersiniz?
:::

::: exercise exr:eums-sqrt {level=2}
1. $n \to \infty$ iken $\sum_{k=1}^{n} \sqrt k - \frac23 n^{3/2} - \frac12 n^{1/2}$'nin $\zeta(-\frac12)$'ye yakınsadığını gösterin.
2. Bu sayıyı $\sqrt1, \sqrt2, \sqrt3, \sqrt4$ terimlerinden ve bir düzeltmeden hesaplayın. Hatanın en çok $1.7 \cdot 10^{-5}$ olduğunu ispatlayın.
3. Sayıyı $\zeta(\frac32)$'nin bir katı olarak yazmak için fonksiyonel denklemi kullanın.
:::

::: exercise exr:eums-glaisher {level=2}
1. Şunu sağlayan bir $A > 0$ sayısının bulunduğunu gösterin:
$$ 1^1 \cdot 2^2 \cdot 3^3 \cdots n^n = A \; n^{n^2/2 + n/2 + 1/12} \; e^{-n^2/4} \, \Big( 1 + O \Big( \frac{1}{n^2} \Big) \Big) , \qquad n \to \infty . $$
2. $n = 10$ için çarpımın logaritması $102.0828305519$'dur. $A$'yı altı ondalık basamağa kadar hesaplayın.
:::

::: exercise exr:eums-odd {level=2}
$n \to \infty$ iken $\sum_{k=1}^{n} \frac{1}{2k - 1} = \frac12 \ln n + \ln 2 + \frac\gamma2 + \frac{1}{48 n^2} + O \big( \frac{1}{n^4} \big)$ olduğunu gösterin ve formülü $n = 10$ ile test edin.
:::

::: exercise exr:eums-central-binomial {level=2}
Şunu gösterin:
$$ \binom{2n}{n} = \frac{4^n}{\sqrt{\pi n}} \Big( 1 - \frac{1}{8n} + \frac{1}{128 n^2} + O \Big( \frac{1}{n^3} \Big) \Big) , \qquad n \to \infty . $$
$n = 10$ için hata ne kadar büyüktür?
:::

::: exercise exr:eums-half-ratio {level=2}
$x > 0$ için $q(x) = \Gamma(x + \frac12) / \Gamma(x)$ olsun.

1. $x \to \infty$ iken $\ln q(x) = \frac12 \ln x + \frac{d_1}{x} + \frac{d_2}{x^2} + \frac{d_3}{x^3} + O(x^{-4})$ olan $d_1, d_2, d_3$ sayılarının bulunduğunu @thm:eums-stirling ile gösterin.
2. $q(x) \, q(x + \frac12) = x$ olduğunu gösterin ve bu eşitlikten $d_1, d_2, d_3$'ü bulun.
3. $q(x) = \sqrt x \, \big( 1 - \frac{1}{8x} + \frac{1}{128 x^2} + \frac{5}{1024 x^3} + O(x^{-4}) \big)$ olduğunu çıkarın.
:::

::: exercise exr:eums-alternating {level=2}
1. $E_n(x)$ polinomlarını $|t| < \pi$ için $\frac{2 e^{xt}}{e^t + 1} = \sum_{n \ge 0} \frac{E_n(x)}{n!} t^n$ ile tanımlayın. $n \ge 0$ için $E_n(0) = -\frac{2 (2^{n+1} - 1) B_{n+1}}{n + 1}$ olduğunu gösterin.
2. $f \colon [0, \infty) \to \mathbb{C}$'nin $\int_0^\infty |f^{(4)}(x)| \, dx < \infty$ olmak üzere dört sürekli türevi olsun. $f$, $f'$ ve $f'''$ sonsuzda 0'a yakınsasın. @eq:eums-even-form eşitliğini $2 f(2x)$'e ve $f(x)$'e uygulayın ve şunu gösterin:
$$ \sum_{k=0}^{\infty} (-1)^k f(k) = \frac{f(0)}{2} - \frac{f'(0)}{4} + \frac{f'''(0)}{48} + R , \qquad |R| \le \frac{17}{720} \int_0^\infty |f^{(4)}(x)| \, dx . $$
3. Katsayıları $\frac{E_n(0)}{2 \, n!}$ ile karşılaştırın ve $\pi = 4 \big( 1 - \frac13 + \frac15 - \cdots \big)$'yi on terimden ve üç düzeltmeden hesaplayın.
:::

::: exercise exr:eums-binet-second {level=3}
Binet'nin ikinci formülünü ispatlayın: $\operatorname{Re} z > 0$ için
$$ \mu(z) = 2 \int_0^\infty \frac{\arctan(t/z)}{e^{2\pi t} - 1} \, dt , \qquad \text{burada } \arctan \frac tz = \frac{1}{2i} \big( \operatorname{Log}(z + it) - \operatorname{Log}(z - it) \big) . $$
:::

::: exercise exr:eums-smooth-periodic {level=3}
$f$'nin periyodu 1 olsun ve $\mathbb{R}$ üzerinde $k \ge 2$ sürekli türevi olsun. $D_n$, $n$ aralıklı yamuk kuralı ile $f$'nin $[0, 1]$ üzerindeki integralinin farkı olsun.

1. $|D_n| \le \frac{2 \zeta(k)}{(2\pi n)^k} \int_0^1 |f^{(k)}(x)| \, dx$ olduğunu gösterin.
2. $k$ çift olsun. $p > k + 2$ olan hiçbir $|D_n| \le C_f \, n^{-p}$ sınırının bütün bu $f$'ler için geçerli olmadığını gösterin. $\tilde B_{k+2}$ fonksiyonuna bakın.
3. $f(x) = \sum_{j \ge 1} e^{-\sqrt j} \cos 2\pi j x$ olsun. $f$'nin her mertebeden türevi olduğunu, her $p$ için $n^p D_n \to 0$ olduğunu ve $D_n = O(q^n)$ olan hiçbir $q < 1$ bulunmadığını gösterin.
:::

::: exercise exr:eums-abel-plana-sharp {level=3}
$f(z) = \frac{\sin 2\pi z}{1 + z}$ olsun.

1. $f$'nin @eq:eums-abel-plana-growth sınırını $\delta = 0$ ile sağladığını, hiçbir $\delta > 0$ ile sağlamadığını gösterin.
2. Sol taraf $[0, X]$ üzerindeki integrallerin limiti olmak üzere, $\int_0^\infty f(x) \, dx = \int_0^\infty \frac{e^{-2\pi y}}{1 + y^2} \, dy$ olduğunu gösterin.
3. @eq:eums-abel-plana eşitliğinin sol tarafının 0, sağ tarafının $-\frac\pi2$ olduğunu gösterin.
4. @thm:eums-abel-plana ispatının hangi adımı geçersiz kalır?
:::

::: exercise exr:eums-exponential-sum {level=4 source=berndt1989}
Şunu gösterin:
$$ \sum_{n=1}^{\infty} \frac{n}{e^{2\pi n} - 1} = \frac{1}{24} - \frac{1}{8\pi} . $$
@eq:eums-tail eşitliğini $n = 0$'da kullanır ve kalanını atarsanız her $m \ge 1$ için bu toplam yerine $\frac1{12} - \frac{1}{4\pi}$ bulursunuz. Bu, gerçek değerin iki katıdır. Demek ki kalan, toplamın kendisi kadar büyüktür.
:::

::: exercise exr:eums-zeta-zero {level=2 compute=true}
1. $Z_m(s)$ için ve @prop:eums-zeta-error önermesindeki sınır için bir program yazın. $N = 10$ ile $|Z_5(\frac12 + it)|$'yi ve sınırı $t = 14.1$, $t = 14.134725$ ve $t = 14.17$ için hesaplayın.
2. Üç sayı $|\zeta(\frac12 + it)|$ hakkında neyi ispatlar? $\zeta$'nın $\frac12 + 14.134725 \, i$ yakınında bir sıfırı olduğunu ispatlar mı?
3. $m = 10$ alırsanız $t = 14.134725$'teki değer ve sınır nasıl değişir?
:::

::: exercise exr:eums-lean {level=2 lean=true}
$[0, 1]$ üzerinde Euler-Maclaurin formülünün ilk adımını ispatlayın. Sürekli bir $f'$ türevi olan $f \colon \mathbb{R} \to \mathbb{R}$ için
$$ \int_0^1 \Big( x - \frac12 \Big) f'(x) \, dx = \frac{f(0) + f(1)}{2} - \int_0^1 f(x) \, dx . $$
Mathlib'in `intervalIntegral.integral_mul_deriv_eq_deriv_mul` teoremini kullanın.
:::

## Konuşalım

- Stirling serisi her $z$ için ıraksar, yine de $\Gamma$'yı hesaplamanın olağan yoludur. Iraksak bir serinin nasıl 28 doğru ondalık basamak verebildiğini ve aynı noktada neden 100 basamak veremediğini bir arkadaşınıza açıklayın.
- Yamuk kuralı, integral üzerine her derste ilk kuraldır ve çoğu zaman ona kötü bir kural denir. Hangi integraller için bildiğiniz en iyi kuraldır?
- Euler, $\zeta(2)$'nin $\pi^2/6$ olduğunu bilmeden önce onu bu formülle birçok ondalık basamağa kadar hesapladı. Sayı ona, bir yakınsaklık ispatının söylemediği neyi söyledi?
