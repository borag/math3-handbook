---
title: Alıştırmalar
source: content/N1-calculus/14-function-series/exercises.md
source_hash: "741eea9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fs-decide {level=1}
Verilen kümede noktasal limiti bulun ve yakınsaklığın düzgün olup olmadığına karar verin.

1. $[0, 2]$ üzerinde $f_n(x) = x^2/n$.
2. $[0, 1]$ üzerinde ve $[1, 2]$ üzerinde $f_n(x) = \dfrac{1}{1 + nx}$.
3. $[0, 1]$ üzerinde $f_n(x) = x^n - x^{n+1}$.
4. $\mathbb{R}$ üzerinde $f_n(x) = x/n$.
:::

::: exercise exr:fs-norms {level=1}
Düzgün normu hesaplayın.

1. $\lVert x - x^3 \rVert_{[0, 1]}$.
2. $\lVert 1/(1 + x^2) \rVert_{\mathbb{R}}$.
3. $\lVert x^2 - x \rVert_{[-1, 1]}$.
:::

::: exercise exr:fs-two-limits {level=1}
1. $a_{m,n} = \dfrac{m}{m + n}$ olsun. $\lim_{m \to \infty} \lim_{n \to \infty} a_{m,n}$ ve $\lim_{n \to \infty} \lim_{m \to \infty} a_{m,n}$ değerlerini hesaplayın.
2. $(0, \infty)$ üzerinde $f_n(x) = \dfrac{nx}{1 + nx}$ olsun. $\lim_{n \to \infty} \lim_{x \to 0^+} f_n(x)$ ve $\lim_{x \to 0^+} \lim_{n \to \infty} f_n(x)$ değerlerini hesaplayın. Bu cevap, $(0, 1]$ üzerindeki düzgün yakınsaklık hakkında ne söylüyor?
:::

::: exercise exr:fs-tent-heights {level=1}
$c_n > 0$ için $G_n$, $[0, 1/n]$ üzerinde $1/(2n)$ noktasında $c_n$ tepe değerini alan çadır fonksiyonu olsun ve $[1/n, 1]$ üzerinde $G_n = 0$ olsun.

1. $(c_n)$ nasıl seçilirse seçilsin $[0, 1]$ üzerinde noktasal olarak $G_n \to 0$ olduğunu gösterin ve $\int_0^1 G_n$ ile $\lVert G_n \rVert_{[0, 1]}$ değerlerini hesaplayın.
2. Hangi $c_n$ için $\int_0^1 G_n \to 0$ olur? Hangi $c_n$ için yakınsaklık düzgündür? İntegrallerin düzgün yakınsaklık olmadan da 0'a yakınsayabileceğini göstermek için $c_n = \sqrt n$ alın.
:::

::: exercise exr:fs-m-test-apply {level=1}
Verilen kümede düzgün yakınsaklığı ispatlamak için M-testini kullanın ve $s_n$ kısmi toplamının hatası için bir sınır verin.

1. $[-1, 1]$ üzerinde $\sum_{k \ge 1} x^k/k^3$. $k \ge 2$ için $\dfrac{1}{k^3} < \dfrac12\left( \dfrac{1}{(k-1)k} - \dfrac{1}{k(k+1)} \right)$ olduğunu gösterin ve $1/(2n^2)$ sınırını çıkarın.
2. $[-1, 1]$ üzerinde $\sum_{k \ge 1} (x/2)^k$.
3. $[-2, 2]$ üzerinde $\sum_{k \ge 1} \dfrac{x^k}{k\,3^k}$.
:::

::: exercise exr:fs-sum-product {level=2}
$D$ üzerinde $f_n \to f$ ve $g_n \to g$ yakınsaklıkları düzgün olsun.

1. $D$ üzerinde $f_n + g_n \to f + g$ yakınsaklığının düzgün olduğunu ispatlayın.
2. $\mathbb{R}$ üzerinde $f_n(x) = g_n(x) = x + 1/n$ olsun. $f_n g_n$ dizisinin $x^2$'ye düzgün yakınsamadığını gösterin.
3. $f$ ve $g$, $D$ üzerinde sınırlı ise $f_n g_n \to fg$ yakınsaklığının düzgün olduğunu ispatlayın.
:::

::: exercise exr:fs-dini-apply {level=2}
$f_n(x) = \dfrac{nx}{1 + nx}$ olsun.

1. $x \ge 0$ için $f_n(x) \le f_{n+1}(x)$ olduğunu gösterin ve @prop:fs-dini kullanarak $[1, 2]$ üzerinde $f_n \to 1$ yakınsaklığının düzgün olduğunu ispatlayın.
2. $\lVert f_n - 1 \rVert_{[1, 2]}$ değerini doğrudan hesaplayın.
3. $[0, 1]$ üzerinde dizi hâlâ artandır. @prop:fs-dini önermesinin hangi varsayımı orada sağlanmaz?
:::

::: exercise exr:fs-sqrt-bound {level=2}
$p_n$, @eq:fs-sqrt-iteration ile verilen polinomlar olsun.

1. $p_3$'ü hesaplayın ve $p_3(1) = \tfrac{127}{128}$ olduğunu kontrol edin.
2. $x \in [0, 1]$ için $0 \le \sqrt x - p_n(x) \le \sqrt x \left(1 - \tfrac{\sqrt x}{2}\right)^n$ olduğunu ispatlayın.
3. $y \in [0, 1]$ için $y(1 - y/2)^n \le 2/(n + 1)$ olduğunu ispatlayın ve $\lVert \sqrt x - p_n \rVert_{[0, 1]} \le 2/(n + 1)$ sonucunu çıkarın. Bu, düzgün yakınsaklığı Dini teoremi olmadan ispatlar.
4. $\lVert |t| - p_n(t^2) \rVert_{[-1, 1]} \le 2/(n + 1)$ sonucunu çıkarın.
:::

::: exercise exr:fs-integral-limit {level=2}
$[0, 1]$ üzerinde $f_n(x) = nx(1 - x^2)^n$ olsun.

1. $[0, 1]$ üzerinde noktasal olarak $f_n \to 0$ olduğunu gösterin.
2. $\int_0^1 f_n$ integralini $-\dfrac{n(1 - x^2)^{n+1}}{2(n+1)}$ ters türeviyle ve @thm:ftc-second ile hesaplayın ve limitini bulun.
3. Bunun @thm:uniform-limit-integral ile neden çelişmediğini açıklayın. Bernoulli eşitsizliğini kullanarak $f_n(1/n) \ge 1 - 1/n$ olduğunu gösterin ve böylece bunu doğrulayın.
:::

::: exercise exr:fs-termwise {level=2}
@ex:fs-m-test içindeki, $|x| < 1$ için $\sum_{k \ge 1} k x^{k-1} = 1/(1 - x)^2$ eşitliğinden başlayın.

1. $[-r, r]$ üzerinde @cor:fs-termwise kullanarak $|x| < 1$ için $\sum_{k \ge 1} k^2 x^{k-1} = \dfrac{1 + x}{(1 - x)^3}$ olduğunu ispatlayın.
2. $\sum_{k \ge 1} k/2^k = 2$ ve $\sum_{k \ge 1} k^2/2^k = 6$ sonuçlarını çıkarın.
:::

::: exercise exr:fs-takagi-values {level=2}
$T$, @def:fs-takagi içindeki Takagi fonksiyonu olsun.

1. Her $x$ için $T(1 - x) = T(x)$ olduğunu ispatlayın.
2. $x \in [0, 1]$ için $T(x/2) = x/2 + T(x)/2$ olduğunu ispatlayın.
3. $T(\tfrac16)$, $T(\tfrac38)$ ve $T(\tfrac23)$ değerlerini hesaplayın.
:::

::: exercise exr:fs-one-sided-chords {level=2}
$x \ne 0$ için $f(x) = x^2 \sin(1/x)$ ve $f(0) = 0$ olsun; $\sin$, Bölüm 16'dan alınmıştır. $u_n = 1/(2\pi n + \pi/2)$ ve $v_n = 1/(2\pi n - \pi/2)$ olsun.

1. $f'(0) = 0$ olduğunu ispatlayın.
2. $f(u_n) = u_n^2$ ve $f(v_n) = -v_n^2$ olduğunu gösterin.
3. $\dfrac{f(v_n) - f(u_n)}{v_n - u_n} \to -\dfrac{2}{\pi}$ olduğunu ispatlayın. Bu neden @lem:fs-straddle ile çelişmez?
:::

::: exercise exr:fs-bernstein-errors {level=2 compute=true}
`examples/N1/bernstein` paketini ya da @alg:bernstein için yazdığınız kendi programınızı kullanın.

1. $f(x) = |x - \tfrac12|$ için $\lVert f - B_n f \rVert_{[0, 1]}$ değerini bir ızgara üzerinde $n = 10, 40, 160, 640$ için hesaplayın. $1/\sqrt{2\pi n}$ ile karşılaştırın ve derecenin dört katına çıkmasının hatayı yarıya indirdiğini kontrol edin.
2. $f(x) = x^2$ için hesaplanan hatayı @ex:fs-bernstein-small içindeki $1/(4n)$ ile karşılaştırın.
3. $f(x) = |x - \tfrac12|$ için $\lVert f - B_n f \rVert < 0.01$ elde etmek üzere @eq:fs-bernstein-bound sınırı hangi $n$ değerini ister? $M = \tfrac12$, $\varepsilon = 0.01$ ve $\delta = 0.005$ alın. Bunu, hesaplamanın yeterli olduğunu gösterdiği $n$ ile karşılaştırın.
:::

::: exercise exr:fs-integrable-limit {level=3}
$f_n$, $[a, b]$ üzerinde Riemann integrallenebilir olsun (@def:riemann-integral) ve $[a, b]$ üzerinde $f_n \to f$ yakınsaklığı düzgün olsun. $f$ fonksiyonunun Riemann integrallenebilir olduğunu ve $\int_a^b f_n \to \int_a^b f$ olduğunu ispatlayın. Alt ve üst toplamlarla @thm:riemann-criterion ölçütünü kullanın.
:::

::: exercise exr:fs-derivative-mvt {level=3}
@thm:uniform-limit-derivative teoremini $f_n'$ türevlerinin sürekliliği olmadan ispatlayın: her $f_n$, $[a, b]$ üzerinde türevlenebilir olsun, $f_n' \to g$ yakınsaklığı düzgün olsun ve bir $c \in [a, b]$ için $(f_n(c))$ yakınsasın.

1. @thm:mean-value teoremini $f_n - f_m$ fonksiyonuna uygulayarak $(f_n)$ dizisinin bir $f$ fonksiyonuna düzgün yakınsadığını ispatlayın.
2. $x$'i sabitleyin ve $\dfrac{f_n(y) - f_n(x)}{y - x}$ fark bölümlerinin $n \to \infty$ iken $y \ne x$ değişkenine göre düzgün yakınsadığını gösterin. $f'(x) = g(x)$ sonucunu çıkarın.
:::

::: exercise exr:fs-takagi-modulus {level=3}
$T$ Takagi fonksiyonu olsun ve $m \ge 1$ için $|x - y| \le 2^{-m}$ olsun. Şunu ispatlayın:
$$ |T(x) - T(y)| \le m|x - y| + 2^{-m} \le (m + 1)\,2^{-m} . $$
@def:uniformly-continuous içindeki her $\varepsilon$ için bir $\delta$ çıkarın. Hiçbir $K$ için $|T(x) - T(y)| \le K|x - y|$ sınırının bütün $x, y$ için birden geçerli olmadığını gösterin.
:::

::: exercise exr:fs-bernstein-lipschitz {level=3}
$x, y \in [0, 1]$ için $|f(x) - f(y)| \le K|x - y|$ olsun. $\lVert f - B_n f \rVert_{[0, 1]} \le \dfrac{K}{2\sqrt n}$ olduğunu ispatlayın. Bunu @sec:fs-approximation içindeki $|x - \tfrac12|$ hatalarıyla karşılaştırın.
:::

::: exercise exr:fs-polynomials-on-r {level=3}
$p_n$, $\mathbb{R}$ üzerinde bir $f$ fonksiyonuna düzgün yakınsayan polinomlar olsun. $f$ fonksiyonunun bir polinom olduğunu ispatlayın. Weierstrass yaklaşım teoreminin $f(x) = |x|$ için $\mathbb{R}$ üzerinde geçerli olmadığı sonucunu çıkarın.
:::

::: exercise exr:fs-weierstrass-nowhere {level=4 source=duboisreymond1875}
$0 < a < 1$ olsun, $b$ tek tam sayı olsun ve $ab > 1 + \tfrac{3\pi}{2}$ olsun. $W(x) = \sum_{k \ge 0} a^k \cos(b^k \pi x)$ fonksiyonunun $\mathbb{R}$ üzerinde sürekli olduğunu ve hiçbir noktada türevinin bulunmadığını ispatlayın. Bu, Weierstrass'ın 1872 tarihli özgün örneğidir. Hardy aynı sonucu $ab \ge 1$ için ispatlamıştır [@hardy1916].
:::

## Konuşalım

- Noktasal ve düzgün yakınsaklığın tanımları aynı sözcükleri başka bir sırayla kullanır. İkisini de niceleyicilerle yazın ve hangi seçimin hangi değişkene bağlı olduğunu bir arkadaşınızla tartışın. Bölüm 6'daki süreklilik ve düzgün süreklilikle karşılaştırın.
- Cauchy 1821'de sürekli fonksiyonların yakınsak bir serisinin toplamının sürekli olduğuna inanıyordu. Onun akıl yürütmesinin düzgün yakınsaklık gerektiren adımını bulun ve 1821'de dikkatli bir okurun bu boşluğu nasıl fark edebileceğini tartışın.
- @fig:fs-uniform-band ile, limitinin etrafındaki her şeridin içinde kalan sürekli fonksiyonlar dizisinin neden sıçraması olan bir fonksiyona yakınsayamayacağını bir arkadaşınıza açıklayın.
- Küçük bir proje: Takagi fonksiyonunun kısmi toplamlarını çizen ve seçeceğiniz bir $x$ noktasında @thm:fs-takagi-nowhere içindeki $D_n$ eğimlerini hesaplayan bir program yazın. $x = \tfrac13$, $x = \tfrac15$ ve rastgele bir $x$ deneyin, $D_1, \dots, D_{20}$ değerlerini yazdırın ve gördüklerinizi anlatın.
