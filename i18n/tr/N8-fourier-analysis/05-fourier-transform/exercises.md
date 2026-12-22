---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/05-fourier-transform/exercises.md
source_hash: "e968cf06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ftr-exp-scaled {level=1}
$a > 0$ olsun. $\mathbb{R}$ üzerinde $e^{-a|x|}$'in dönüşümünü önce doğrudan, sonra @ex:ftr-four örneğinin 2. maddesinden ve @prop:ftr-rules önermesinin 3. maddesinden hesaplayın. $\xi = 0$'daki değerinin $\int e^{-a|x|} \, dx$ olduğunu kontrol edin.
:::

::: exercise exr:ftr-gaussian-scaled {level=1}
$a > 0$ olsun. @thm:ftr-gaussian teoremini kullanarak $\mathbb{R}$ üzerinde $e^{-\pi a x^2}$'nin ve $e^{-x^2/2}$'nin dönüşümlerini bulun. Hangi $a$ için $e^{-\pi a x^2}$ kendi dönüşümüdür?
:::

::: exercise exr:ftr-interval {level=1}
$a < b$ olsun. $\mathbf{1}_{[a, b]}$'nin dönüşümünü doğrudan hesaplayın. Sonra onu, @prop:ftr-rules önermesinin 1 ve 3. maddeleriyle, $\chi$ kutusundan elde edin. @thm:ftr-riemann-lebesgue teoreminin söylediği gibi, $b - a$ ile sınırlı olduğunu ve $0$'a yakınsadığını kontrol edin.
:::

::: exercise exr:ftr-modulated {level=1}
$a > 0$ olsun. $e^{-\pi x^2} \cos 2\pi a x$'in dönüşümünü @prop:ftr-rules önermesinin 2. maddesiyle bulun. Onu $a = 2$ için kabaca çizin ve kütlesinin nerede olduğunu söyleyin.
:::

::: exercise exr:ftr-triangle {level=2}
1. $\Lambda(x) = \max(1 - |x|, 0)$ için $\hat \Lambda$'yı doğrudan integral alarak hesaplayın ve Kısım 5.7 ile karşılaştırın.
2. $\Lambda * \Lambda$'nın dönüşümünün $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^4$ olduğunu gösterin ve buradan $\int_{-\infty}^{\infty} \big( \frac{\sin \pi \xi}{\pi \xi} \big)^4 d\xi = \int \Lambda^2 = \frac23$ olduğunu çıkarın.
:::

::: exercise exr:ftr-derivative-gaussian {level=2}
$g(x) = e^{-\pi x^2}$ olsun.

1. @prop:ftr-derivative önermesinin 2. maddesiyle $x g$'nin dönüşümünün $-i \xi \, e^{-\pi \xi^2}$ olduğunu gösterin.
2. $x^2 g$'nin dönüşümünün $\big( \frac{1}{2\pi} - \xi^2 \big) e^{-\pi \xi^2}$ olduğunu gösterin.
3. Buradan, $h(x) = \big( x^2 - \frac{1}{4\pi} \big) g(x)$ fonksiyonunun $\hat h = -h$ eşitliğini, $x g$'nin de fonksiyon olarak $\widehat{xg} = -i \, x g$ eşitliğini sağladığını çıkarın.
:::

::: exercise exr:ftr-slow-decay {level=2}
$0 < a \le 1$ olsun; $x > 0$ için $f_a(x) = x^{a-1} e^{-x}$, $x \le 0$ için $f_a(x) = 0$ olsun.

1. $f_a \in L^1(\mathbb{R})$ ve, esas kuvvetle, $\hat f_a(\xi) = \Gamma(a) (1 + 2\pi i \xi)^{-a}$ olduğunu gösterin. $\int_0^\infty x^{a-1} e^{-sx} \, dx = \Gamma(a) s^{-a}$ özdeşliğini önce gerçek $s > 0$ değişkeni için ispatlayın ve özdeşlik teoremiyle $\operatorname{Re} s > 0$'a genişletin.
2. Buradan $|\hat f_a(\xi)|$'nin $|\xi|^{-a}$ mertebesinde, dolayısıyla $\hat f_a \notin L^1$ olduğunu çıkarın. Verilen bir $p > 0$ için, dönüşümü $O(|\xi|^{-p})$ olmayan integrallenebilir bir $f$ bulun.
:::

::: exercise exr:ftr-radial-plane {level=2}
$f(x) = g(|x|)$, $\mathbb{R}^2$ üzerinde radyal ve integrallenebilir olsun ve $J_0(z) = \frac{1}{2\pi} \int_0^{2\pi} e^{-iz\cos\theta} \, d\theta$ olsun.

1. Kutupsal koordinatlarla $\hat f(\xi) = 2\pi \int_0^\infty g(r) J_0(2\pi |\xi| r) \, r \, dr$ olduğunu gösterin.
2. 1\. maddeyi $e^{-\pi |x|^2}$'ye ve $e^{-|x|}$'e uygulayın ve @thm:ftr-gaussian ile @eq:ftr-exp-rn sonuçlarının değerini verdiği iki $J_0$ integralini yazın.
:::

::: exercise exr:ftr-multiplication-check {level=2}
@thm:ftr-multiplication teoremini $f(x) = e^{-|x|}$ fonksiyonuna ve $g = \chi$ kutusuna uygulayarak şunu gösterin:
$$ \int_{-\infty}^{\infty} e^{-|x|} \, \frac{\sin \pi x}{\pi x} \, dx = \frac{2}{\pi} \arctan \pi . $$
:::

::: exercise exr:ftr-heat {level=2}
$f \in \mathcal{S}(\mathbb{R})$ olsun. $u(t, x)$'in $t > 0$ için $\partial_t u = \partial_x^2 u$ denklemini çözdüğünü, $u(t, \cdot) \in \mathcal{S}(\mathbb{R})$ olduğunu, integral altında türev almaya izin verildiğini ve $t \to 0$ iken $L^1$'de $u(t, \cdot) \to f$ olduğunu varsayın.

1. $\hat u(t, \xi) = e^{-4\pi^2 t \xi^2} \hat f(\xi)$ olduğunu gösterin.
2. Buradan, $K_t(x) = \frac{1}{\sqrt{4\pi t}} e^{-x^2/(4t)}$ olmak üzere $u(t, \cdot) = K_t * f$ olduğunu çıkarın ve $K_t$ ile @eq:ftr-gauss-kernel içindeki $G_\delta$ çekirdeği arasındaki bağı bulun.
:::

::: exercise exr:ftr-lean {level=2 lean=true}
Mathlib'de `𝓕 f`, `f : ℝ → ℂ` fonksiyonunun, $e^{-2\pi i x\xi}$ olan `𝐞 (-⟪x, ξ⟫)` çekirdeğiyle alınan dönüşümüdür, `Real.zero_at_infty_fourier` ise Riemann-Lebesgue lemmasıdır. Lean'de `𝓕 f`'nin `cocompact ℝ` boyunca `0`'a yakınsadığını ifade edin, bunu lemmayı uygulayarak ispatlayın ve lemmanın neden `f`'nin integrallenebilir olduğu varsayımını gerektirmediğini açıklayın.
:::

::: exercise exr:ftr-trapezoid {level=2 compute=true}
`examples/N8/ftrans` içindeki `Transform` fonksiyonunu $A = 40$ ve $M = 8000$, yani $h = 0.01$ ile $e^{-|x|}$ için $\xi = 0, 0.25, \dots, 2.25$ noktalarında çalıştırın. Hatanın her noktada $\frac{h^2}{6} = 1.6667 \cdot 10^{-5}$'e yakın olduğunu kontrol edin. Sonra $h\mathbb{Z}$'nin tamamı üzerindeki yamuk toplamının, $q = e^{-h}$ ile $\frac{h(1 - q^2)}{1 - 2q\cos 2\pi h \xi + q^2}$'ye eşit olduğunu, iki geometrik serinin toplamını bularak ispatlayın. $\xi = 0$'daki $h \coth \frac{h}{2}$ değerini bulun ve $\frac{h^2}{6}$ hatasını açıklamak için $h$'ye göre açın.
:::

::: exercise exr:ftr-rl-translation {level=3}
@thm:ftr-riemann-lebesgue teoremindeki limitin ikinci bir ispatını verin. $\xi \ne 0$ için $h = \frac{\xi}{2|\xi|^2}$ olsun.

1. $e^{-2\pi i h \cdot \xi} = -1$ olduğunu gösterin ve buradan $\hat f(\xi) = -\int f(x - h) e^{-2\pi i x \cdot \xi} \, dx$ olduğunu çıkarın.
2. Buradan $|\hat f(\xi)| \le \frac12 \lVert f - f(\cdot - h) \rVert_1$ olduğunu çıkarın ve @prop:lsp-translation ile sonuca ulaşın.
:::

::: exercise exr:ftr-schwartz-bounds {level=3}
$n = 1$ ve $f \in \mathcal{S}(\mathbb{R})$ olsun.

1. $\lVert f \rVert_1 \le \pi \big( \lVert f \rVert_{0,0} + \lVert f \rVert_{2,0} \big)$ olduğunu gösterin.
2. @eq:ftr-schwartz-rule eşitliğini kullanarak $\lVert \hat f \rVert_{1,1} \le \pi \big( \lVert f \rVert_{0,0} + \lVert f \rVert_{1,1} + \lVert f \rVert_{2,0} + \lVert f \rVert_{3,1} \big)$ olduğunu ispatlayın.
3. $f(x) = e^{-\pi x^2}$ için iki tarafı da hesaplayın.
:::

::: exercise exr:ftr-abel-inversion {level=3}
$n = 1$ için @thm:ftr-inversion teoreminin 2. maddesini, Gauss çarpanı yerine $e^{-2\pi t |\xi|}$ ile ispatlayın. $t > 0$ için $P_t(x) = \frac{t}{\pi(t^2 + x^2)}$ olsun.

1. $\hat P_t(\xi) = e^{-2\pi t |\xi|}$ olduğunu ve $P_t$'lerin $t \to 0$ iken iyi çekirdekler olduğunu gösterin.
2. $\int \hat f(\xi) e^{-2\pi t|\xi|} e^{2\pi i x \xi} \, d\xi = (P_t * f)(x)$ olduğunu gösterin ve @thm:ftr-inversion teoreminin ispatındaki gibi bitirin.
:::

::: exercise exr:ftr-gaussian-ode {level=3}
@thm:ftr-gaussian teoreminin 1. maddesini kontur kullanmadan ispatlayın. $g(x) = e^{-\pi x^2}$ olsun.

1. $g' = -2\pi x g$ olduğunu gösterin ve @prop:ftr-derivative önermesinin iki maddesini de kullanarak $\hat g\,' = -2\pi \xi \, \hat g$ eşitliğini elde edin.
2. Buradan $\hat g(\xi) = \hat g(0) e^{-\pi \xi^2}$ olduğunu çıkarın ve $\hat g(0)$'ı @thm:gaussian-integral teoreminden bulun.
3. @thm:ftr-gaussian teoreminin 2. maddesini @thm:fub-fubini ve @prop:ftr-rules önermesinin 3. maddesiyle çıkarın.
:::

::: exercise exr:ftr-fourier-integral {level=4 source=fourier1822}
Fourier, Théorie analytique'in IX. bölümünde, doğru üzerindeki bir $F$ çift fonksiyonunu şöyle yazdı:
$$ \frac{\pi}{2} F(x) = \int_0^\infty \cos qx \Big( \int_0^\infty F(\alpha) \cos q\alpha \, d\alpha \Big) dq . $$
346\. maddede bunu, büyük ölçüde @eq:ftr-riemann-sum eşitliğindeki gibi, dış integralin yerine $q$'ya göre küçük adımlı bir toplam koyarak buldu.

1. $F, \hat F \in L^1$ olan bir $F$ çift fonksiyonu için formülün @thm:ftr-inversion teoreminin 2. maddesi olduğunu gösterin.
2. Ne çift ne de tek fonksiyon olan bir $F$ için genel biçimi, Fourier'nin yaptığı gibi $F$'yi çift ve tek kısımlarına ayırarak yazın.
3. Fourier'nin toplam ile integral arasındaki geçişini okuyun ve hangi limitlerin yerini ispatsız değiştirdiğini söyleyin. Formülün, @prop:ftr-dirichlet-integral önermesindeki has olmayan integral anlamında, $\chi$ kutusu için her noktada geçerli olduğunu gösterin.
:::

::: exercise exr:ftr-schwartz-book {level=4 source=schwartz1950}
Schwartz, Théorie des distributions'un ikinci cildinin VII. bölümünde $\mathcal{S}$'yi, bütün $\alpha$ ve $\beta$'lar için $|x| \to \infty$ iken $x^\alpha \partial^\beta f(x) \to 0$ olmasını isteyerek tanımlar.

1. Bunun @def:ftr-schwartz ile aynı uzayı ve dizilerin aynı yakınsaklığını verdiğini gösterin.
2. $\mathcal{S}(\mathbb{R}^n)$'de $f_k \to f$ ise $1 \le p \le \infty$ için $L^p(\mathbb{R}^n)$'de $f_k \to f$ olduğunu gösterin. @prop:ftr-schwartz-dense ile birlikte $\mathcal{S}(\mathbb{R}^n)$, $p < \infty$ için $L^p$'nin, daha ince bir yakınsaklığı olan yoğun bir alt uzayıdır.
3. Schwartz, distribüsyonların dönüşümünü almadan önce, dönüşümün $\mathcal{S}$'yi kendi üzerine götürdüğünü ispatlar. Bir ılımlı distribüsyonun $\hat T(\varphi) = T(\hat\varphi)$ dönüşümünün neden hem @thm:ftr-schwartz-invariant hem @thm:ftr-multiplication teoremini gerektirdiğini açıklayın.
:::

## Konuşalım

- Doğru üzerindeki bir fonksiyonun dönüşümüne burada, gittikçe uzayan periyotlar için Fourier katsayılarının limiti olarak ulaşıldı. Bir arkadaşınıza $n$ üzerinden toplamın neden $\xi$ üzerinden bir integrale dönüştüğünü ve $\frac{1}{L}$'nin rolünü neyin oynadığını açıklayın.
- Dar bir fonksiyonun dönüşümü geniştir ve pürüzsüz bir fonksiyonun dönüşümü hızla azalır. İki takası da, @fig:ftr-dilation ve @fig:ftr-smoothness içindeki resimlerle, formül kullanmadan sözle açıklayın.
- Evrişim teoremi zor bir işlemi bir çarpıma dönüştürür. Kendi dönüşümü olan Gauss fonksiyonunun, ters çevirmenin ispatında yumuşatma çekirdeği olarak neden doğal seçim olduğunu tartışın.
- Kutunun dönüşümü integrallenebilir değildir, ama kutu her noktada geri elde edilir. “Geri elde edilir” sözünün @thm:ftr-inversion teoreminde ve @prop:ftr-dirichlet-integral önermesinde ne anlama geldiğini tartışın.
- Proje: örnekleriyle verilen bir fonksiyonun dönüşümünü @alg:ftr-quadrature ile hesaplayan ve onu @alg:ftr-inverse ile ters çeviren bir program yazın. Kutuyu, üçgeni ve $e^{-|x|}$'i deneyin ve gidiş dönüş hatasının $h$, $A$ ve $R$'ye nasıl bağlı olduğunu sunun.
