---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/07-poisson-summation/exercises.md
source_hash: "966cfee9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:psum-exp {level=1}
$f(x) = e^{-|x|}$ olsun. İki geometrik serinin toplamını bularak $0 \le x \le 1$ için $f_{\mathrm{per}}(x) = \frac{\cosh(x - 1/2)}{\sinh(1/2)}$ olduğunu gösterin. $c_k(f_{\mathrm{per}})$'i bu formülden hesaplayın ve @prop:psum-periodization-coefficients ile karşılaştırın.
:::

::: exercise exr:psum-dual-lattice {level=1}
$L$, $\mathbb{R}^2$'de $(1, 0)$ ve $(\frac12, 1)$'in gerdiği kafes olsun.

1. $\operatorname{vol}(L)$'yi ve $L^*$'ın bir tabanını bulun. Taban vektörlerinin dört iç çarpımını kontrol edin.
2. $L^*$'ın, $L$'nin $90^\circ$ döndürülmüşü olduğunu gösterin. @thm:psum-lattice, $f(x) = e^{-\pi t|x|^2}$ için ne söyler?
:::

::: exercise exr:psum-nyquist {level=1}
$t$ saniye cinsinden olmak üzere $\cos(200\pi t) + \sin(300\pi t)$'nin Nyquist hızını bulun. Sinyal saniyede $250$ kez örnekleniyor. Frekanslarının modülü en çok $125$ olan ve örnekleri aynı olan bir dalgalar toplamı bulun.
:::

::: exercise exr:psum-coth-a {level=2}
$a > 0$ olsun.

1. $\sum_{n \in \mathbb{Z}} \frac{1}{a^2 + n^2} = \frac{\pi}{a} \coth \pi a$ olduğunu ispatlayın.
2. $n = 0$ terimini çıkarın, $a \to 0$ alın ve buradan $\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$ olduğunu çıkarın.
:::

::: exercise exr:psum-zeta-four {level=2}
$\Lambda$ üçgeniyle $g = \Lambda * \Lambda$ olsun, dolayısıyla $\hat g(\xi) = \operatorname{sinc}(\xi)^4$'tür. Poisson toplama formülünü $f(x) = 2g(2x)$'e uygulayın, $g(0) = \frac23$ değerini kullanın ve $\sum_{k \ge 1} \frac{1}{k^4}$'ü bulun.
:::

::: exercise exr:psum-fejer {level=2}
$N \ge 1$ bir tam sayı ve $f(x) = N \operatorname{sinc}(Nx)^2$ olsun. $f_{\mathrm{per}}(x)$'in $\sum_{|k| < N} \big( 1 - \frac{|k|}{N} \big) e^{2\pi i k x}$ Fejér çekirdeği olduğunu gösterin. $N = 1$ durumundan, $x \notin \mathbb{Z}$ için $\sum_{n \in \mathbb{Z}} \frac{1}{(x + n)^2} = \frac{\pi^2}{\sin^2 \pi x}$ olduğunu çıkarın ve $\sum_{n \in \mathbb{Z}} \frac{1}{(2n + 1)^2}$'yi bulun.
:::

::: exercise exr:psum-heat-small {level=2}
1. $H_t(\pi) = 2\sqrt{\pi/t} \, \sum_{k \ge 0} e^{-(2k+1)^2 \pi^2/(4t)}$ olduğunu gösterin ve $H_{0.1}(\pi)$'yi üç basamağa kadar hesaplayın.
2. $|\theta| \le \pi$ için $0 < H_t(\theta) - \sqrt{\pi/t} \; e^{-\theta^2/(4t)} \le H_t(\pi)$ olduğunu ispatlayın.
3. On altı basamakla hesap yapan bir bilgisayar $H_{0.1}(\pi)$'nin Fourier serisini topluyor. Kaç doğru basamağa ulaşabilir?
:::

::: exercise exr:psum-gauss-small {level=2}
$G(3)$'ü elle hesaplayın. $p = 7$ için, $\zeta = e^{2\pi i/7}$ olmak üzere $\eta = \zeta + \zeta^2 + \zeta^4$ olsun. $\eta + \overline\eta$ ve $\eta\overline\eta$'yı bulun, $\operatorname{Im} \eta$'nın işaretine karar verin ve $G(7)$'yi bulun. İkisini de @prop:psum-gauss-sum ile karşılaştırın.
:::

::: exercise exr:psum-sine-own {level=2}
$\nu > 0$ olmak üzere $f(x) = A \sin(2\pi\nu x + \varphi)$, $\frac nW$ noktalarında örneklensin.

1. $W = \nu$, yani dalganın kendi frekansı için örnekleri bulun. Ne gösterirler?
2. $W = 2\nu$ için örnekleri bulun ve frekansı $\nu$ olan, örnekleri aynı iki farklı dalga verin.
3. $W > 2\nu$ olsun. $f(0)$ ve $f(\frac1W)$'nin $A \sin\varphi$ ve $A \cos\varphi$'yi, dolayısıyla dalgayı belirlediğini gösterin.
:::

::: exercise exr:psum-poisson-variation {level=3}
$f$, $\mathbb{R}$ üzerinde sürekli türevlenebilir ve $f, f' \in L^1(\mathbb{R})$ olsun. $\hat f$ üzerine hiçbir varsayım yoktur.

1. $n \le x \le n + 1$ için $|f(x)| \le \int_n^{n+1} (|f| + |f'|)$ olduğunu gösterin. Buradan $\sum_n f(x + n)$'nin $[0, 1]$ üzerinde mutlak ve düzgün yakınsadığını çıkarın.
2. $|f_{\mathrm{per}}(b) - f_{\mathrm{per}}(a)| \le \int_a^b \sum_n |f'(x + n)| \, dx$ olduğunu, dolayısıyla $f_{\mathrm{per}}$'in $[0, 1]$ üzerinde sınırlı değişimli olduğunu gösterin.
3. $\sum_n f(n) = \lim_{K \to \infty} \sum_{|k| \le K} \hat f(k)$ sonucuna ulaşın.
:::

::: exercise exr:psum-theta-hermite {level=3}
1. $f \in \mathcal{S}(\mathbb{R})$, $\hat f = \lambda f$ ve $\lambda \ne 1$ olsun. $\sum_n f(n) = 0$ olduğunu gösterin.
2. @exr:ftr-derivative-gaussian gereğince $h(x) = (x^2 - \frac{1}{4\pi}) e^{-\pi x^2}$ için $\hat h = -h$'dir. Buradan $\vartheta'(1) = -\frac14 \vartheta(1)$ olduğunu çıkarın.
3. $\varphi(u) = e^{u/2} \vartheta(e^{2u})$'nun $u \in \mathbb{R}$'nin çift fonksiyonu olduğunu gösterin ve 2. maddeyi $\varphi'(0) = 0$'dan yeniden ispatlayın.
:::

::: exercise exr:psum-lattice-theta {level=3}
$\mathbb{R}^n$'de bir $L$ kafesi ve $\operatorname{Re} z > 0$ için $\vartheta_L(z) = \sum_{v \in L} e^{-\pi z|v|^2}$ olsun.

1. $t > 0$ için $\vartheta_{L^*}(\frac1t) = \operatorname{vol}(L) \, t^{n/2} \, \vartheta_L(t)$ olduğunu gösterin. Buradan $t \to 0$ iken $t^{n/2} \vartheta_L(t) \to \frac{1}{\operatorname{vol}(L)}$ olduğunu çıkarın.
2. $L^* = L$ olsun ve her $v \in L$ için $|v|^2$ bir çift tam sayı olsun. $\vartheta_L(\frac{1}{z + i}) = (\sqrt{z + i})^n \, \vartheta_L(z)$ olduğunu gösterin.
3. $z \mapsto \frac{1}{z + i}$ dönüşümü üç kez uygulanınca birim dönüşümü verir ve $e^{-\pi i/6}$'yı sabit bırakır. 2\. maddeden $n$'nin $8$'in bir katı olduğunu çıkarın.
:::

::: exercise exr:psum-oversampling {level=3}
$f$ sürekli ve $[-\frac12, \frac12]$'ye bant sınırlı, $W > 1$ olsun. $\hat\kappa$, $[-\frac12, \frac12]$ üzerinde $1$, $|\xi| \ge W - \frac12$ için $0$ ve arada doğrusal olsun.

1. $\hat\kappa$'yı iki kutunun evrişimi olarak yazarak $\kappa(x) = W \operatorname{sinc}(Wx) \operatorname{sinc}((W - 1)x)$ olduğunu gösterin.
2. Mutlak yakınsaklıkla $f(x) = \frac1W \sum_n f(\frac nW) \, \kappa(x - \frac nW)$ olduğunu gösterin.
3. Sabit bir $x$ için $|n| \le N$ üzerinden toplamın hatasını @eq:psum-sampling serisininkiyle karşılaştırın. Hatanın $O(N^{-3/2})$ olduğunu, @eq:psum-sampling için kullanılan akıl yürütmenin ise $O(N^{-1/2})$ verdiğini gösterin.
:::

::: exercise exr:psum-zeta-general {level=3}
$f \in \mathcal{S}(\mathbb{R})$ çift fonksiyon olsun ve $\operatorname{Re} s > 0$ için $M_f(s) = \int_0^\infty f(t) t^{s-1} \, dt$ olsun.

1. $\operatorname{Re} s > 1$ için $\zeta(s) M_f(s) = \int_0^\infty \sum_{n \ge 1} f(nt) \, t^{s-1} \, dt$ olduğunu gösterin.
2. $(0, 1)$ üzerinde $\sum_n f(nt) = \frac1t \sum_k \hat f(\frac kt)$ eşitliğini kullanarak şunu gösterin:
$$ \zeta(s) M_f(s) = \int_1^\infty \sum_{n \ge 1} \big( f(nt) t^{s-1} + \hat f(nt) t^{-s} \big) \, dt + \frac{\hat f(0)}{2(s - 1)} - \frac{f(0)}{2s} . $$
3. Buradan $0 < \operatorname{Re} s < 1$ için $\zeta(s) M_f(s) = \zeta(1 - s) M_{\hat f}(1 - s)$ olduğunu çıkarın. $f(x) = e^{-\pi x^2}$ ne verir?
:::

::: exercise exr:psum-shannon {level=4 source=shannon1949b}
Shannon'ın 1. Teoremi, saniyede $F$ çevrimin üstünde frekansı olmayan bir zaman fonksiyonunun, $\frac{1}{2F}$ saniye aralıklı noktalardaki ordinatlarıyla belirlendiğini söyler.

1. Bunu @thm:psum-sampling teoreminden çıkarın. Shannon'ın akıl yürütmesinin hangi fonksiyonları kapsadığını ve $\hat f$'nin bandın dışında sıfır olmasını nerede kullandığını belirtin.
2. $2FT$ bir tam sayı olmak üzere, yalnızca $1 \le n \le 2FT$ olan $\frac{n}{2F}$ noktalarındaki örnekler $0$'dan farklı olabilsin. Bu fonksiyonların $2FT$ boyutlu bir uzay oluşturduğunu ve $\int |f|^2$'nin, örnekler vektörünün $0$'a uzaklığının karesinin $\frac{1}{2F}$ katı olduğunu gösterin.
3. Shannon, $f$ ve $f'$'nün, örnek noktalarının birer atlanarak alınanlarındaki değerlerinin yeterli olduğunu ispatsız ekler. Bunu ispatlayın.
:::

::: exercise exr:psum-jacobi {level=4 source=jacobi1829}
Jacobi'nin teorisi üç teta serisi kullanır. $t > 0$ için $\vartheta_3 = \vartheta$, $\vartheta_2(t) = \sum_n e^{-\pi (n + 1/2)^2 t}$ ve $\vartheta_4(t) = \sum_n (-1)^n e^{-\pi n^2 t}$ olsun.

1. $\vartheta_4(\frac1t) = \sqrt t \, \vartheta_2(t)$ olduğunu gösterin.
2. $\vartheta_3(t)^2$ ve $\vartheta_4(t)^2$'deki $(m, n)$ çiftlerini $m + n$'nin paritesine göre ayırın. $\vartheta_3(t)^2 + \vartheta_4(t)^2 = 2\vartheta_3(2t)^2$ ve $\vartheta_3(t)^2 - \vartheta_4(t)^2 = 2\vartheta_2(2t)^2$ olduğunu gösterin. Aynı yolla $\vartheta_2(t)^2 = 2\vartheta_2(2t) \vartheta_3(2t)$ olduğunu gösterin.
3. Buradan Jacobi'nin $\vartheta_3^4 = \vartheta_2^4 + \vartheta_4^4$ özdeşliğini çıkarın.
:::

::: exercise exr:psum-theta-compute {level=2 compute=true}
$\vartheta(t)$'yi, serisinin $|n| \le N$ olan terimlerinden, ayrıca $|n| \le N'$ olan terimlerden $t^{-1/2} \vartheta(\frac1t)$ olarak hesaplayan bir program yazın. $t = 0.01$, $0.1$ ve $1$ için hatanın $5 \cdot 10^{-10}$'dan küçük olduğu en küçük $N$ ve $N'$ sayılarını bulun. $t = 0.01$'de $\vartheta(t)$ ve $\sqrt t \, \vartheta(t)$'yi iki toplamdan da yazdırın.
:::

::: exercise exr:psum-lean {level=2 lean=true}
Mathlib'de teta fonksiyonunun yasası `Real.tsum_exp_neg_mul_int_sq` olarak bulunur: `0 < a` için `Real.exp (-π * a * n ^ 2)`'nin tam sayılar üzerinden toplamını, `1 / a ^ (1 / 2 : ℝ)` ile `Real.exp (-π / a * n ^ 2)`'nin toplamının çarpımı olarak yazar. Lean'de $\sqrt a \, \sum_n e^{-\pi a n^2} = \sum_n e^{-\pi n^2/a}$ biçimini `√a` ile ifade edin ve ispatlayın.
:::

## Konuşalım

- $\mathbb{Z}$'nin noktaları, $k$ frekanslı bir dalgayı bir sabitten ayırt edemez. Bir arkadaşınıza bu tek gözlemin Poisson toplama formülünün, yamuk kuralının ve frekansların katlanmasının ardında nasıl yattığını açıklayın.
- Bir filmde bir arabanın tekerlekleri geriye dönüyor gibi görünebilir. Bunu @cor:psum-aliasing ile açıklayın.
- Proje: en yüksek frekansı bilinen bir sinyal kaydedin ya da hesaplayın. Onu Nyquist hızının üstünde ve altında örnekleyin, @alg:psum-sampling ile yeniden kurun ve sonuçları sunun.
