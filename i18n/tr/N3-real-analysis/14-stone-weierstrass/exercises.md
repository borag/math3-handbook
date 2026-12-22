---
title: Alıştırmalar
source: content/N3-real-analysis/14-stone-weierstrass/exercises.md
source_hash: "739a84db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sw-separate {level=1}
Her kümenin bir fonksiyon cebiri olup olmadığına, noktaları ayırıp ayırmadığına ve hiçbir noktada sıfır olmama koşulunu sağlayıp sağlamadığına karar verin.

1. $[-1, 2]$ üzerinde $x^2$ cinsinden polinomlar.
2. $[0, \pi]$ üzerinde ve $[-\frac\pi2, \frac\pi2]$ üzerinde, sabit terimli, $\sin x$ cinsinden polinomlar.
3. $f(\frac12) = 0$ olan $f \in C[0, 1]$ fonksiyonları.
4. $g \in C[0, 1]$ için $[0, 1]^2$ karesi üzerinde $f(x, y) = g(x)$ fonksiyonları.
:::

::: exercise exr:sw-chebyshev-small {level=1}
1. @eq:sw-chebyshev-recurrence bağıntısıyla $T_4$ ve $T_5$'i hesaplayın ve $T_4$'ün sıfırlarını ve ekstremum noktalarını yazın.
2. $x \in [-1, 1]$ için $T_m(T_n(x)) = T_{mn}(x)$ olduğunu gösterin.
3. $T_n(1) = 1$ ve $T_n(-x) = (-1)^n T_n(x)$ olduğunu gösterin.
:::

::: exercise exr:sw-square-root-line {level=1}
1. $[0, 1]$ üzerinde $\sqrt x$'e $0$. dereceden en iyi yaklaşımı bulun.
2. $[0, 1]$ üzerinde $\sqrt x$'e $1$. dereceden en iyi yaklaşımın $x + \frac18$ olduğunu ve hatasının $\frac18$ olduğunu gösterin. Eş salınımın üç noktasını söyleyin.
:::

::: exercise exr:sw-even {level=2}
1. Çift polinomların $C[0, 1]$ içinde yoğun olduğunu ama $C[-1, 1]$ içinde yoğun olmadığını gösterin.
2. Bunların $C[-1, 1]$ içindeki kapanışının, $C[-1, 1]$ içindeki çift fonksiyonların kümesi olduğunu gösterin.
3. $x^3$ ile üretilen cebir $[-1, 1]$ üzerinde hangi fonksiyonlara yaklaşır? $x^3$ ve $1$ ile üretilen cebir hangi fonksiyonlara yaklaşır?
:::

::: exercise exr:sw-landau-constants {level=2}
$I_n = \int_{-1}^{1} (1 - t^2)^n \, dt$ olsun; böylece @eq:sw-landau içinde $c_n = 1/I_n$ olur.

1. Kısmi integrasyonla $I_n = \frac{2n}{2n + 1} I_{n-1}$ olduğunu gösterin ve $I_n = \dfrac{2 \cdot 4^n (n!)^2}{(2n + 1)!}$ sonucunu çıkarın.
2. $c_1$, $c_2$ ve $c_3$'ü hesaplayın ve $c_n < \sqrt n$ olduğunu kontrol edin.
3. $f(x) = \sin \pi x$ için @thm:sw-weierstrass içindeki Landau polinomu $P_1$'i hesaplayın.
:::

::: exercise exr:sw-exponentials {level=2}
@sec:sw-applications içindeki $C[0, \infty]$ uzayını ve $t = e^{-x}$ değişken değiştirmesini kullanın.

1. $\sum_{k=1}^{n} c_k e^{-kx}$ toplamlarının, $f(\infty) = 0$ olan $f \in C[0, \infty]$ fonksiyonlarının alt uzayında yoğun olduğunu gösterin.
2. $f \in C[0, \infty]$ olsun ve her $k \ge 1$ için $\int_0^\infty f(x) e^{-kx} \, dx = 0$ olsun. $f = 0$ olduğunu gösterin.
3. $\sin x$, $[0, \infty)$ üzerinde $\sum_{k=0}^{n} c_k e^{-kx}$ toplamlarının düzgün limiti midir?
:::

::: exercise exr:sw-vanishing-point {level=2}
$A$, $C(K)$'nin noktaları ayıran bir alt cebiri olsun. $A$'nın bütün fonksiyonlarının bir $x_0$ noktasında sıfır olduğunu ve her $x \ne x_0$ için bir $f \in A$ fonksiyonunun $f(x) \ne 0$ sağladığını varsayın.

1. $A + \mathbb{R} = \{ f + c : f \in A, \ c \in \mathbb{R} \}$ kümesinin, @thm:sw-stone-weierstrass içindeki koşulları sağlayan bir cebir olduğunu gösterin.
2. $A$'nın kapanışının $\{ f \in C(K) : f(x_0) = 0 \}$ olduğunu çıkarın.
3. Bunu $[0, 1]$ üzerinde sabit terimi olmayan polinomlara uygulayın.
:::

::: exercise exr:sw-cosines {level=2}
1. $\cos k\theta = T_k(\cos\theta)$ olduğunu gösterin.
2. Her $f \in C[0, \pi]$ fonksiyonunun $\sum_{k=0}^{n} a_k \cos k\theta$ toplamlarının düzgün limiti olduğunu iki yolla ispatlayın: bir kez @thm:sw-stone-weierstrass ile, bir kez de 1. madde ve $[-1, 1]$ üzerindeki Weierstrass teoremi ile.
3. $\sum_{k=1}^{n} b_k \sin k\theta$ toplamları $C[0, \pi]$ içinde yoğun mudur?
:::

::: exercise exr:sw-abs-best {level=2}
1. $x^2 + \frac18$ ifadesinin, $[-1, 1]$ üzerinde $|x|$'e $2$. dereceden en iyi yaklaşım olduğunu gösterin. Eş salınım noktalarını söyleyin.
2. Aynı ifadenin $3$. dereceden en iyi yaklaşım da olduğunu gösterin.
3. $[-1, 1]$ üzerindeki çift bir $f$ fonksiyonu için $n$. dereceden en iyi yaklaşımın çift olduğunu gösterin. @exr:sw-unique alıştırmasını kullanın.
:::

::: exercise exr:sw-abs-weierstrass {level=2}
@prop:sw-square-root önermesinin ikinci bir ispatını Weierstrass teoreminden verin. $\lVert |t| - q_n \rVert_{[-1, 1]} \to 0$ olacak şekilde $q_n$ polinomlarını seçin, $q_n$ yerine $q_n - q_n(0)$ alın ve $M = \lVert f \rVert_\infty$ için $q_n(f/M)$ ifadesini kullanın. $q_n - q_n(0)$ adımı neden gereklidir?
:::

::: exercise exr:sw-injective {level=3}
$K$ kompakt bir metrik uzay olsun ve $g \colon K \to \mathbb{R}^n$ sürekli ve birebir olsun; bileşenleri $g_1, \dots, g_n$ olsun.

1. $g_1, \dots, g_n$ cinsinden polinomların $C(K)$ içinde yoğun olduğunu gösterin.
2. $g(K)$ kümesinin kompakt olduğunu ve her $f \in C(K)$ fonksiyonunun $F \in C(g(K))$ için $F \circ g$ biçiminde olduğunu gösterin. 1. maddeyi @cor:sw-several-variables sonucundan çıkarın.
3. $g_1$ birebir ise her $f \in C(K)$ fonksiyonunun yalnızca $g_1$ fonksiyonu cinsinden yazılan polinomların düzgün limiti olduğunu gösterin. Birim çember üzerinde böyle bir fonksiyon bulun ya da böylesinin olmadığını gösterin.
:::

::: exercise exr:sw-products {level=3}
$K$ ve $L$ kompakt metrik uzaylar olsun.

1. $f_j \in C(K)$ ve $g_j \in C(L)$ için $\sum_{j=1}^{m} f_j(x) g_j(y)$ toplamlarının $C(K \times L)$ içinde yoğun olduğunu, @sec:sw-applications içindeki ayrıntıları doldurarak gösterin.
2. $F$, $[a, b] \times [c, d]$ üzerinde sürekli olsun. Şunu ispatlayın:
$$ \int_a^b \Big( \int_c^d F(x, y) \, dy \Big) dx = \int_c^d \Big( \int_a^b F(x, y) \, dx \Big) dy . $$
Önce $F(x, y) = f(x) g(y)$ için kontrol edin, sonra limite geçin. Bu arada iki iç integralin de sürekli fonksiyon olduğunu gösterin.
:::

::: exercise exr:sw-unique {level=3}
$f \in C[a, b]$ ve $n \ge 0$ olsun.

1. $f$'ye $n$. dereceden en iyi yaklaşımların dışbükey bir küme oluşturduğunu gösterin.
2. $p$ ve $q$ en iyi yaklaşımlar olsun ve $r = \frac12 (p + q)$ olsun. @thm:sw-equioscillation teoremini $r$'ye uygulayın ve $p$ ile $q$'nun $n + 2$ noktada aynı değeri aldığını gösterin. En iyi yaklaşımın tek olduğunu çıkarın.
3. $f$'den en iyi yaklaşımına giden $f \mapsto p^*$ dönüşümünün doğrusal olmadığını gösterin. $n = 0$ ile $[-1, 1]$ üzerinde $f = |x|$ ve $f = x$ fonksiyonlarını kullanın.
:::

::: exercise exr:sw-muntz {level=4 source=muntz1914}
$0 < \lambda_1 < \lambda_2 < \dots$ ve $\lambda_k \to \infty$ olsun. Müntz teoremi, $1, x^{\lambda_1}, x^{\lambda_2}, \dots$ fonksiyonlarının gerdiği alt uzayın ancak ve ancak $\sum_k 1/\lambda_k = \infty$ ise $C[0, 1]$ içinde yoğun olduğunu söyler. Bu alıştırma koşulun yeterli olduğunu ispatlar. Gram determinantları teorisinden şu formülü kabul edin. Hiçbir $\lambda_k$'ya eşit olmayan $m \ge 0$ için $x^m$'nin, $x^{\lambda_1}, \dots, x^{\lambda_n}$ fonksiyonlarının gerdiği alt uzaya $\big( \int_0^1 h^2 \big)^{1/2}$ normundaki uzaklığı $D_n$ şöyledir:
$$ D_n = \frac{1}{\sqrt{2m + 1}} \prod_{k=1}^{n} \frac{|\lambda_k - m|}{\lambda_k + m + 1} . $$

1. $\sum_k 1/\lambda_k = \infty$ olduğunda $D_n \to 0$ olduğunu gösterin. $\ln(1 - u) \le -u$ eşitsizliğini kullanın.
2. Her $k$ için $\lambda_k > 1$ olsun ve $m \ge 1$ için $h(x) = x^m - \sum_k a_k x^{\lambda_k}$ olsun. $h(x) = \int_0^x h'(t) \, dt$ yazın ve $\big( \int_0^1 |u| \big)^2 \le \int_0^1 u^2$ eşitsizliğini kullanarak $\lVert h \rVert_\infty \le \big( \int_0^1 h'^2 \big)^{1/2}$ olduğunu gösterin.
3. Birinci maddeyi $\lambda_k - 1$ ve $m - 1$ üslerine uygulayın ve 2. madde yardımıyla her $x^m$ fonksiyonunun $\sum_k a_k x^{\lambda_k}$ toplamlarının düzgün limiti olduğunu çıkarın. Weierstrass teoremiyle bitirin.
:::

::: exercise exr:sw-c0 {level=4}
$C_0(\mathbb{R})$, $x \to \pm\infty$ iken $f(x) \to 0$ olan sürekli $f$ fonksiyonlarının, $\sup |f|$ normuyla donatılmış uzayı olsun. $A$, $p_k$ polinomları için $\sum_{k=1}^{n} p_k(x) e^{-k x^2}$ toplamlarının kümesi olsun.

1. $A$'nın $C_0(\mathbb{R})$ içinde bir cebir olduğunu gösterin.
2. $\phi(x) = \big( \frac{1 - x^2}{1 + x^2}, \frac{2x}{1 + x^2} \big)$ dönüşümü $\mathbb{R}$'yi, $s_0 = (-1, 0)$ noktası çıkarılmış birim çember $S$ üzerine gönderir. Her $f \in C_0(\mathbb{R})$ fonksiyonunun, $S$ üzerinde $F \circ \phi = f$ ve $F(s_0) = 0$ olan sürekli bir $F$ fonksiyonu tanımladığını gösterin.
3. @exr:sw-vanishing-point alıştırmasını kullanarak $A$'nın $C_0(\mathbb{R})$ içinde yoğun olduğunu gösterin.
:::

::: exercise exr:sw-heat {level=4 source=weierstrass1885}
Bu, Weierstrass'ın kendi ispatıdır. $f$, $\mathbb{R}$ üzerinde sürekli ve $[0, 1]$ dışında $0$ olsun ve $s > 0$ için şunu tanımlayalım:
$$ W_s f(x) = \frac{1}{\sqrt{\pi s}} \int_{-\infty}^{\infty} f(t) \, e^{-(x - t)^2 / s} \, dt . $$
$\int_{-\infty}^{\infty} e^{-u^2} \, du = \sqrt\pi$ olduğunu kabul edin.

1. $s \to 0$ iken $W_s f$'nin $\mathbb{R}$ üzerinde $f$'ye düzgün yakınsadığını gösterin. @thm:sw-weierstrass ispatını izleyin.
2. $s$'yi sabitleyin. $e^{-u}$ kuvvet serisi $0 \le u \le 1/s$ için düzgün yakınsar. $e^{-(x - t)^2 / s}$ yerine bir kısmi toplam koyun ve $W_s f$ fonksiyonunun $[0, 1]$ üzerinde polinomların düzgün limiti olduğunu gösterin.
3. Weierstrass teoremini çıkarın.
:::

::: exercise exr:sw-remez-compute {level=2 compute=true}
@alg:sw-remez programını kullanın.

1. @sec:sw-chebyshev içindeki tabloyu yeniden üretin. $E_n(e^x)$ değerini, $e^x$ serisinin $x^{n+1}/(n + 1)!$ teriminin, en iyi yaklaşımı çıkarıldıktan sonraki normu olan $1/\big(2^n (n + 1)!\big)$ ile karşılaştırın.
2. Programı $|x|$ için $n = 2$ ve $n = 3$ ile çalıştırın ve @exr:sw-abs-best ile karşılaştırın.
3. Programı $|x|$ için $n = 4$ ile çalıştırın. 3. adımdaki dengeli denklemlerin başlangıç referansı için neden $E = 0$ verdiğini ve programın neden durduğunu açıklayın. Bunun yerine $n = 5$ ile çalıştırın.
:::

::: exercise exr:sw-lean {level=2 lean=true}
Mathlib'de `polynomialFunctions s`, bir `s` kümesi üzerindeki sürekli fonksiyonların, polinomlarla verilen alt cebiridir. Lean'de şunları ifade edin ve ispatlayın:

1. bir $p$ polinomu, bütün $x \in [-1, 1]$ için $|p(x) - |x|| < \frac1{100}$ sağlar;
2. `polynomialFunctions (Set.Icc (0 : ℝ) 1)` kümesinin kapanışı bütün uzaydır.

Birinci madde için `exists_polynomial_near_of_continuousOn` kullanın. 2. madde için, @thm:sw-stone-weierstrass içindeki gibi, `ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints` ve `polynomialFunctions_separatesPoints` kullanın.
:::

::: lean exr:sw-lean
:::
