---
title: Alıştırmalar
source: content/N3-real-analysis/12-bounded-variation/exercises.md
source_hash: "01ae463d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bv-variations {level=1}
Her fonksiyonun toplam değişimini bulun.

1. $[0, 2\pi]$ üzerinde $f(x) = \sin x + \cos x$.
2. $[0, 3]$ üzerinde $f(x) = x - \lfloor x \rfloor$ ile verilen kesirli kısım.
3. $[-1, 1]$ üzerinde, $0$'da $0$ değerini alan işaret fonksiyonu.
4. $[0, 1]$ üzerinde rasyonel sayıların gösterge fonksiyonu.
5. $[0, 1]$ üzerinde $n = 1, 2, 3, \dots$ için $f(1/n) = 1/n^2$ olan ve diğer bütün noktalarda $f(x) = 0$ olan fonksiyon.
:::

::: exercise exr:bv-rs-examples {level=1}
Her integrali @prop:bv-step-integrator, @prop:bv-smooth-integrator ve integratörde doğrusallık ile hesaplayın.

1. $\int_0^2 x^2 \, d(x^3)$.
2. $\int_0^3 x \, d(\lfloor x \rfloor + x)$.
3. $\int_{-1}^{1} e^x \, d|x|$.
4. $\int_0^2 x^2 \, d(x - \lfloor x \rfloor)$.
:::

::: exercise exr:bv-jumps-example {level=1}
1. $[0, 1)$ üzerinde $f(x) = x$, $f(1) = 2$ ve $(1, 2]$ üzerinde $f(x) = x + 2$ olsun. $f$'nin sıçramalarını, sıçrama fonksiyonu $J$'yi ve sürekli kısmı $f - J$'yi bulun.
2. $r_1, r_2, r_3, \dots$, $(0, 1]$ içindeki rasyonel sayıların bir listesi olsun ve $[0, 1]$ üzerinde $f(x) = \sum_{k \colon r_k \le x} 2^{-k}$ olsun. $f$'nin artan olduğunu, $f$'nin $r_k$ noktasında $2^{-k}$ kadar sıçradığını ve $f$'nin her irrasyonel noktada sürekli olduğunu gösterin. $f - J$'yi bulun.
:::

::: exercise exr:bv-algebra {level=1}
$f, g \in BV[a, b]$ olsun.

1. $V_a^b(f g) \le \lVert f \rVert_\infty V_a^b(g) + \lVert g \rVert_\infty V_a^b(f)$ olduğunu gösterin. Buradan $f g \in BV[a, b]$ çıkar.
2. Her $x$ için $|g(x)| \ge m > 0$ olsun. $V_a^b(1/g) \le V_a^b(g)/m^2$ olduğunu gösterin.
3. $\max(f, g) \in BV[a, b]$ olduğunu gösterin. İpucu: $\max(f, g) = \frac12 (f + g + |f - g|)$.
4. @ex:bv-xsin içindeki $x \sin(1/x)$ fonksiyonunun $BV[0, 1]$ içindeki fonksiyonların düzgün limiti olduğunu gösterin. Demek ki $BV[0, 1]$, $C[0, 1]$ içinde kapalı değildir.
:::

::: exercise exr:bv-lipschitz-composition {level=2}
1. $f \in BV[a, b]$ olsun ve $\varphi$, $f$'nin değerlerini içeren bir aralıkta $L$ sabitiyle Lipschitz olsun. $V_a^b(\varphi \circ f) \le L \, V_a^b(f)$ olduğunu gösterin. Buradan $|f|$ ve $f^2$ fonksiyonlarının sınırlı değişimli olduğunu çıkarın.
2. $x \ne 0$ için $f(x) = x^2 \sin(1/x^2)$ ve $f(0) = 0$ olsun. $f$'nin $[0, 1]$'in her noktasında türevlenebilir olduğunu ama $f \notin BV[0, 1]$ olduğunu gösterin.
3. $x \ne 0$ için $g(x) = x^2 \sin^2(1/x)$ ve $g(0) = 0$ olsun, $h(y) = \sqrt{y}$ olsun. $g$ ve $h$ fonksiyonlarının $[0, 1]$ üzerinde sınırlı değişimli olduğunu ama $h \circ g$ fonksiyonunun öyle olmadığını gösterin.
:::

::: exercise exr:bv-jordan-examples {level=2}
Her fonksiyon için değişim fonksiyonu $v$'yi ve @eq:bv-jordan içindeki $p$ ve $n$ fonksiyonlarını bulun.

1. $[-1, 1]$ üzerinde $f(x) = |x|$.
2. $[-2, 2]$ üzerinde $f(x) = x^3 - 3x$.
3. $[-1, 1]$ üzerinde $f(0) = 1$ ve $x \ne 0$ için $f(x) = 0$ olan fonksiyon. $p$ ve $n$ sürekli midir?
:::

::: exercise exr:bv-power-sine {level=2}
$a > 0$ olsun ve $0 < x \le 1$ için $f_a(x) = x^a \sin(1/x)$, $f_a(0) = 0$ olsun.

1. $a \le 1$ için $f_a \notin BV[0, 1]$ olduğunu gösterin.
2. $a > 1$ için $V_0^1(f_a) \le 2 + 1/(a - 1)$ olduğunu gösterin. İpucu: $\int_\varepsilon^1 |f_a'| \, dx$ ifadesini sınırlayın.
3. $1 < a < 2$ için $f_a$'nın $[0, 1]$ üzerinde Lipschitz olmadığını gösterin. Demek ki $(0, 1]$ üzerinde türevlenebilir fonksiyonlar arasında bile $BV$ sınıfı, Lipschitz fonksiyonlar sınıfından daha geniştir.
:::

::: exercise exr:bv-floor-integral {level=2}
$n \ge 1$ bir tam sayı olsun.

1. $\int_0^n x \, d\lfloor x \rfloor = n (n + 1)/2$ olduğunu gösterin.
2. @eq:bv-parts ile $\int_0^n \lfloor x \rfloor \, dx = n (n - 1)/2$ sonucunu çıkarın ve bunu doğrudan kontrol edin.
3. $\int_0^n x^2 \, d\lfloor x \rfloor$ integralini iki yolla hesaplayın: bir kez @prop:bv-step-integrator ile, bir kez @eq:bv-parts ile. Buradan $\sum_{k = 1}^{n} k^2 = n (n + 1)(2n + 1)/6$ sonucunu çıkarın.
:::

::: exercise exr:bv-cantor-integrals {level=2}
$c$ Cantor fonksiyonu olsun ve $m_k = \int_0^1 x^k \, dc$ olsun.

1. @eq:bv-parts ve @chk:bv-jumps içindeki $c(1 - x) = 1 - c(x)$ simetrisi ile $m_1 = \frac12$ olduğunu gösterin.
2. $x \in [0, 1]$ için $c(x/3) = c(x)/2$ ve $c(\frac23 + \frac{x}{3}) = \frac12 + \frac12 c(x)$ olduğunu gösterin.
3. $[0, 1]$ aralığını üçte birlere bölün ve @prop:bv-change-variables ile $m_2 = \frac{1}{18} m_2 + \frac{1}{18} (4 + 4 m_1 + m_2)$ olduğunu gösterin. Buradan $m_2 = \frac38$ sonucunu çıkarın.
:::

::: exercise exr:bv-compute {level=2 compute=true}
@alg:bv-rs-sum içindeki `stieltjes` programını kullanın ya da kendi programınızı yazın.

1. @ex:bv-mixed-distribution içindeki $F$ dağılım fonksiyonu için $[-1, 2]$ üzerinde, $n = 300, 3000, 30000$ eşit parça ve $\theta = 0, \frac12, 1$ için $t_i = x_{i-1} + \theta (x_i - x_{i-1})$ etiketleriyle $\int x \, dF$ toplamlarını hesaplayın. Hatanın $h = 3/n$ olmak üzere $(\theta - \frac34) h$ olduğunu gösterin.
2. Cantor fonksiyonunu basamaklarından hesaplayın (@prop:bv-cantor-function içindeki 3. madde) ve @exr:bv-cantor-integrals içindeki $m_1$ ve $m_2$ için $n = 3^4, 3^6, 3^8$ eşit parça ile toplamları hesaplayın. Hangi etiketler $m_1$'i tam olarak verir?
3. $N = 10, 100, 1000$ için $\gamma = 0.5772156649$ alarak $H_N - \ln N - \gamma$ değerini hesaplayın ve @ex:bv-harmonic içindeki $1/N$ sınırıyla karşılaştırın.
:::

::: exercise exr:bv-lean {level=2 lean=true}
Mathlib'de `f` fonksiyonunun bir `s` kümesi üzerindeki değişimi, $[0, \infty]$ değerli `eVariationOn f s` ile gösterilir ve `BoundedVariationOn f s`, `eVariationOn f s ≠ ∞` demektir. Lean'de şunları ifade edin ve ispatlayın:

1. $[a, b]$ üzerinde monoton olan bir fonksiyon, $[a, b]$ üzerinde sınırlı değişimlidir;
2. bu fonksiyonun değişimi `ENNReal.ofReal (f b - f a)` değerine eşittir;
3. $[a, b]$ üzerinde Lipschitz olan bir fonksiyon, $[a, b]$ üzerinde sınırlı değişimlidir.

`MonotoneOn.locallyBoundedVariationOn`, `MonotoneOn.eVariationOn_eq` ve `LipschitzOnWith.locallyBoundedVariationOn` ile `LocallyBoundedVariationOn` tanımını kullanın.
:::

::: lean exr:bv-lean
:::

::: exercise exr:bv-jordan-minimal {level=3}
$f \in BV[a, b]$ olsun ve $p$ ile $n$, @thm:bv-jordan içindeki fonksiyonlar olsun. $g$ ve $h$ artan olmak üzere $f = g - h$ olsun.

1. $g - p$ ve $h - n$ fonksiyonlarının artan olduğunu gösterin. İpucu: $x < y$ için $V_x^y(f)$ ile $(g(y) - g(x)) + (h(y) - h(x))$ değerlerini karşılaştırın.
2. Buradan $V_a^b(f)$ değerinin, bütün bu tür çiftler üzerinde $\big( g(b) - g(a) \big) + \big( h(b) - h(a) \big)$ ifadesinin en küçük değeri olduğunu çıkarın.
:::

::: exercise exr:bv-common-discontinuity {level=3}
$[0, 2]$ üzerinde $f$, $[0, 1]$ üzerinde $0$ ve $(1, 2]$ üzerinde $1$ olsun. $\alpha$ da $[0, 1)$ üzerinde $0$ ve $[1, 2]$ üzerinde $1$ olsun.

1. $\int_0^2 f \, d\alpha$ integralinin @def:bv-rs-integral anlamında var olmadığını gösterin.
2. $1$ noktasını içeren her bölüntü ve her etiket seçimi için $S(f, \alpha, P, t) = 0$ olduğunu gösterin. Demek ki bölüntüler inceltmeyle inceldiğinde integral vardır ve $0$'dır.
3. İntegral @def:bv-rs-integral anlamında varsa, inceltme anlamında da aynı değerle var olduğunu gösterin.
:::

::: exercise exr:bv-cantor-holder {level=3}
$c$ Cantor fonksiyonu olsun ve $s = \ln 2 / \ln 3$ olsun.

1. $c$'nin $C_n$ kümesinin $2^n$ aralığının her birinde $2^{-n}$ kadar arttığını ve uzunluğu $3^{-n}$ olan her aralıkta en çok $2 \cdot 2^{-n}$ kadar değiştiğini gösterin.
2. Her $x, y \in [0, 1]$ için $|c(x) - c(y)| \le 4 |x - y|^s$ olduğunu çıkarın.
3. $r > s$ olmak üzere her $x, y$ için geçerli olan bir $|c(x) - c(y)| \le K |x - y|^r$ sınırının bulunmadığını gösterin. İpucu: $c(3^{-n})$.
:::

::: exercise exr:bv-helly-convergence {level=3}
$\alpha_n, \alpha \colon [a, b] \to \mathbb{R}$ olsun ve her $n$ için $V_a^b(\alpha_n) \le M$ olsun. Her $x$ için $\alpha_n(x) \to \alpha(x)$ olsun.

1. $V_a^b(\alpha) \le M$ olduğunu gösterin.
2. $f$ sürekli olsun ve $P$, inceliği $\delta$ olan, $t$ etiketli bir bölüntü olsun. Her $\beta \in BV[a, b]$ için $\big| \int_a^b f \, d\beta - S(f, \beta, P, t) \big| \le \omega(\delta) V_a^b(\beta)$ olduğunu gösterin. Burada $\omega$, $f$'nin süreklilik modülüdür.
3. Her $f \in C[a, b]$ için $\int_a^b f \, d\alpha_n \to \int_a^b f \, d\alpha$ olduğunu çıkarın.
4. Değişimler üzerindeki sınırın gerekli olduğunu gösterin: $[0, 1]$ üzerinde noktasal olarak $0$'a yakınsayan bir $\alpha_n$ dizisi ve her $n$ için $\int_0^1 f \, d\alpha_n = 1$ olan sürekli bir $f$ bulun.
:::

::: exercise exr:bv-helly {level=3}
Helly seçim teoremini ispatlayın: her $n$ için $|f_n(a)| \le M$ ve $V_a^b(f_n) \le M$ ise $(f_n)$ dizisinin bir alt dizisi, $[a, b]$'nin her noktasında $V_a^b(f) \le M$ olan bir $f$ fonksiyonuna yakınsar.

1. $g_n$ artan ve $0 \le g_n \le M$ olsun. @prop:asc-diagonal kullanarak, $D = (\mathbb{Q} \cap [a, b]) \cup \{a, b\}$ kümesinin her noktasında, $D$ üzerinde artan bir $\varphi$ fonksiyonuna yakınsayan bir alt dizi bulun.
2. $G(x) = \sup \{ \varphi(d) : d \in D, d \le x \}$ olsun. Alt dizinin, $G$'nin sürekli olduğu her $x$ noktasında $G(x)$'e yakınsadığını gösterin.
3. @prop:monotone-discontinuities-countable ve köşegen yöntemini yeniden kullanarak her noktada yakınsaklık elde edin.
4. Teoremi @thm:bv-jordan ile ispatlayın.
:::

::: exercise exr:bv-riesz {level=4 source=riesz1909}
Bu alıştırma, @thm:bv-riesz içindeki integratörü tek yapar. $\alpha \in BV[a, b]$ için $\alpha(a) = 0$ ise ve $\alpha$, $(a, b)$'nin her noktasında sağdan sürekli ise $\alpha$'ya normalleştirilmiş diyelim.

1. $\int_a^b f \, d\gamma = 0$ eşitliğini her $f \in C[a, b]$ için sağlayan bir $\gamma \in BV[a, b]$ alın. $\gamma(b) = \gamma(a)$ olduğunu ve her $t \in [a, b)$ için $\gamma(t^+) = \gamma(a)$ olduğunu gösterin. İpucu: @eq:bv-parts eşitliğini @eq:bv-riesz-ramp içindeki $h_{t, n}$ fonksiyonlarına uygulayın ve $\int_a^b \gamma \, dh_{t, n} = -n \int_t^{t + 1/n} \gamma \, dx$ olduğunu gösterin.
2. Aynı fonksiyoneli veren iki normalleştirilmiş integratörün eşit olduğunu çıkarın.
3. @prop:bv-riesz-positive içindeki $\alpha$ fonksiyonunun normalleştirilmiş olduğunu gösterin.
4. $C[a, b]$ üzerindeki her sınırlı doğrusal fonksiyonel $\Lambda$ için tek bir normalleştirilmiş $\alpha$ integratörü bulunduğunu ve $V_a^b(\alpha) = \lVert \Lambda \rVert$ olduğunu çıkarın.
:::

::: exercise exr:bv-young {level=4 source=young1936}
L. C. Young integrali, sınırlı değişimli olmayan bazı integratörlere genişletti. $f, g \colon [0, 1] \to \mathbb{R}$ fonksiyonları, $\beta + \eta > 1$ olmak üzere $|f(x) - f(y)| \le K |x - y|^\beta$ ve $|g(x) - g(y)| \le K |x - y|^\eta$ koşullarını sağlasın. $x_i = i 2^{-n}$ olsun ve $S_n = \sum_{i = 1}^{2^n} f(x_{i-1}) \big( g(x_i) - g(x_{i-1}) \big)$ olsun.

1. $u_i$, $[x_{i-1}, x_i]$ aralığının orta noktası olmak üzere $S_{n+1} - S_n = \sum_{i} \big( f(u_i) - f(x_{i-1}) \big) \big( g(x_i) - g(u_i) \big)$ olduğunu gösterin.
2. $|S_{n+1} - S_n| \le K^2 2^{-n(\beta + \eta - 1)}$ olduğunu ve $S_n$'nin yakınsadığını çıkarın.
3. $f = g$ ve $\beta > \frac12$ olsun. $S_n \to \frac12 \big( f(1)^2 - f(0)^2 \big)$ olduğunu gösterin.
4. $T$, Takagi fonksiyonu olsun (@def:fs-takagi). @exr:fs-takagi-modulus kullanarak $f = g = T$ için $S_n$ toplamlarının $0$'a yakınsadığını gösterin.
:::
