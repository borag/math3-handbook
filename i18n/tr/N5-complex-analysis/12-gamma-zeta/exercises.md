---
title: Alıştırmalar
source: content/N5-complex-analysis/12-gamma-zeta/exercises.md
source_hash: "f2b1a90f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gz-series-continuation {level=1}
1. $f(z) = \sum_{n \ge 0} z^n$ serisini $b = -\frac12$ noktası çevresinde açın ve yeni serinin yarıçapını bulun. Yeni diskin hangi kısmı $D(0, 1)$ dışında kalır?
2. $D(0, 1)$ üzerinde $g(z) = \sum_{n \ge 0} (-1)^n z^{2n}$ olsun. $g$'nin $b = 1$ noktasındaki serisinin yarıçapını ve $g$'nin birim çember üzerindeki tekil noktalarını bulun.
3. $h(z) = \sum_{n \ge 1} \frac{z^n}{n}$ fonksiyonunun $D(0, 1)$ üzerinde $-\operatorname{Log}(1 - z)$ ile aynı olduğunu gösterin ve $(h, D(0, 1))$ için $-2$'yi içeren bir diske doğrudan bir devam bulun.
:::

::: exercise exr:gz-half-integers {level=1}
1. Her $n \ge 0$ tam sayısı için $\Gamma(n + \frac12) = \frac{(2n)!}{4^n \, n!} \sqrt\pi$ olduğunu gösterin.
2. $\Gamma(\frac52)$ ve $\Gamma(-\frac52)$ değerlerini hesaplayın.
3. Madde 1'i bir kez daha kontrol etmek için @thm:gz-duplication ikileme formülünü $z = n + \frac12$ noktasında kullanın.
:::

::: exercise exr:gz-residues {level=1}
1. $\Gamma(2z)$ fonksiyonunun kutuplarını ve rezidülerini bulun.
2. @eq:gz-weierstrass denkleminin logaritmik türevini alın ve $\Gamma'(1) = -\gamma$ olduğunu gösterin.
3. $\Gamma(z)^2$ fonksiyonunun $0$ noktasındaki rezidüsünü bulun.
:::

::: exercise exr:gz-zeta-four {level=1}
1. @thm:res-series-sum teoremini $f(z) = \frac{1}{z^4}$ ile ve @eq:laur-cot denklemini kullanarak $\zeta(4) = \frac{\pi^4}{90}$ olduğunu gösterin.
2. Aynısını $f(z) = \frac{1}{z^6}$ ile yapın ve sonucu $k = 3$ için @eq:gz-zeta-even ile karşılaştırın.
:::

::: exercise exr:gz-zeta-values {level=1}
$B_6 = \frac{1}{42}$ ve $B_8 = -\frac{1}{30}$ değerlerini kullanın.

1. $\zeta(6)$, $\zeta(-5)$ ve $\zeta(-6)$ değerlerini hesaplayın.
2. $\zeta(-1) = -\frac{1}{12}$ olduğunu @eq:gz-asymmetric denkleminde $s = 2$ alarak kontrol edin.
3. $\zeta(-2k - 1)$ pozitif mi, negatif mi? İşareti $(-1)^{k + 1} B_{2k} > 0$ eşitsizliğinden bulun.
:::

::: exercise exr:gz-log-paths {level=2}
$\log 1 = 0$ elemanıyla başlayın ve $\log z$ fonksiyonunu her yol boyunca devam ettirin. Yolun sonundaki değeri verin.

1. Birim çemberin üst yarısı boyunca $1$'den $-1$'e.
2. $1$'den $i$, $-1$, $-i$, $1$ noktalarına giden kapalı çokgen boyunca, ardından $i$'ye kadar.
3. $0$ etrafında saat yönünde iki kez dönen ve $e$'de biten bir yol boyunca.
4. $\sqrt{z} = \exp(\frac12 \log z)$ fonksiyonunu $\sqrt 1 = 1$ değerinden başlayarak madde 2 ve 3'teki yollar boyunca devam ettirin.
:::

::: exercise exr:gz-beta {level=2}
1. @prop:gz-beta-gamma önermesini gerçek $a, b > 0$ için ispatlayın. Değişken değişikliğini ve Fubini teoreminin kullanımını gerekçelendirin.
2. Özdeşliği özdeşlik teoremi gereğince $\operatorname{Re} a > 0$, $\operatorname{Re} b > 0$ durumuna genişletin.
3. $\int_0^{\pi/2} \sin^{2a - 1} \theta \cos^{2b - 1} \theta \, d\theta = \frac12 B(a, b)$ olduğunu gösterin ve $\int_0^{\pi/2} \sin^4 \theta \, d\theta$ integralini hesaplayın.
:::

::: exercise exr:gz-gamma-critical {level=2}
1. Gerçek $t$ için $|\Gamma(\frac12 + it)|^2 = \frac{\pi}{\cosh \pi t}$ olduğunu gösterin.
2. Gerçek $t \ne 0$ için $|\Gamma(it)|^2 = \frac{\pi}{t \sinh \pi t}$ olduğunu gösterin.
3. $|t| \to \infty$ iken $|\Gamma(\frac12 + it)| \sim \sqrt{2\pi} \, e^{-\pi |t|/2}$ olduğunu çıkarın.
:::

::: exercise exr:gz-eta {level=2}
1. $(2m - 1)^{-s} - (2m)^{-s} = s \int_{2m - 1}^{2m} x^{-s - 1} \, dx$ olduğunu gösterin ve terimler ikişerli alındığında @eq:gz-eta serisinin $\operatorname{Re} s > 0$ üzerinde yerel düzgün yakınsadığını çıkarın.
2. Serinin orada ikişerli almadan da yakınsadığını ve toplamının holomorf olduğunu gösterin.
3. $1 - 2^{1 - s}$ çarpanı $s_k = 1 + \frac{2\pi i k}{\ln 2}$ noktasında sıfır olur. Her $k \ne 0$ tam sayısı için alterne toplamın $s_k$ noktasında sıfır olduğunu gösterin.
:::

::: exercise exr:gz-prime-sums {level=2}
1. $\prod_{p \le N} (1 - \frac1p)^{-1} \ge \sum_{n \le N} \frac1n > \ln N$ olduğunu gösterin.
2. $N \ge 2$ için $\sum_{p \le N} \frac1p \ge \ln \ln N - 1$ olduğunu çıkarın. $0 \le x \le \frac12$ için $-\ln(1 - x) \le x + x^2$ eşitsizliğini ve $\sum_p \frac{1}{p^2} < 1$ eşitsizliğini kullanın.
3. $\sigma \to 1^+$ iken $\sum_p p^{-\sigma} = \ln \frac{1}{\sigma - 1} + O(1)$ olduğunu gösterin.
:::

::: exercise exr:gz-hardy-zeros {level=2 compute=true}
@alg:gz-zeta için yazılmış programı kullanın.

1. @eq:gz-hardy-z ile verilen Hardy fonksiyonu $Z$'nin $[40, 50]$ üzerindeki işaret değişimlerini bulun ve bunları ikiye bölme yöntemiyle daha kesin olarak bulun.
2. $|\zeta(\frac12 + 14.134725i)|$ değerini $n = 10$, $20$ ve $30$ ile hesaplayın. Hata ne kadar hızlı azalıyor?
3. $\zeta(\frac12 + 40i)$ değerini $n = 30$ ve $n = 80$ için karşılaştırın. Aynı $n$ neden $t = 40$ noktasında $t = 14$ noktasından daha az doğruluk veriyor?
:::

::: exercise exr:gz-lean {level=2 lean=true}
Mathlib yansıma formülünü `Complex.Gamma_mul_Gamma_one_sub` ile ifade eder: her karmaşık `s` için `Gamma s * Gamma (1 - s) = π / sin (π * s)`.

1. $\Gamma(\frac12)^2 = \pi$ eşitliğini bu lemmadan Lean'de ispatlayın.
2. Gerçek gama fonksiyonu için $\Gamma(\frac14) \Gamma(\frac34) = \pi \sqrt 2$ eşitliğini `Real.Gamma_mul_Gamma_one_sub` ile ispatlayın.
3. Lemmada $s \notin \mathbb{Z}$ varsayımı yoktur. Mathlib'de $\Gamma(-n) = 0$ ve $\frac{\pi}{0} = 0$'dır. Lemmanın orada neden yine de doğru olduğunu açıklayın.
:::

::: lean exr:gz-lean
:::

::: exercise exr:gz-monodromy-proof {level=3}
@thm:gz-monodromy içindeki madde 1'in ispatını tamamlayın.

1. İspattaki gibi bir $\varepsilon > 0$ sayısının var olduğunu gösterin. Her $\gamma_t([s_j, s_{j+1}])$ parçasının kompaktlığını kullanın.
2. $\gamma_t$ yolundan uzaklığı $\varepsilon$'dan küçük olan bir yolun aynı disk zincirine sahip olduğunu ve onun boyunca devamın aynı elemanla bittiğini gösterin.
3. $b$ yakınında $g_t = g_0$ olan $t$ kümesinin $[0, 1]$ içinde hem açık hem kapalı olduğunu gösterin.
4. $\mathbb{C} \setminus \{0\}$ üzerinde, $U$ kümesinin basit bağlantılı olduğu varsayımı olmadan madde 2'nin geçersiz olduğunu gösteren bir örnek verin.
:::

::: exercise exr:gz-factorial-series {level=3}
$f(z) = \sum_{n \ge 1} z^{n!}$ olsun.

1. $f$ fonksiyonunun yarıçapının $1$ olduğunu gösterin.
2. $w = e^{2\pi i p/q}$ olsun, burada $p$ ve $q \ge 1$ tam sayılardır. $r \to 1^-$ iken $|f(rw)| \to \infty$ olduğunu gösterin.
3. Birim çemberin $f$'nin doğal sınırı olduğunu çıkarın. @thm:gz-gap teoremi de bunu verir mi?
:::

::: exercise exr:gz-reflection-product {level=3}
@thm:gz-reflection teoremini ikinci bir yolla ispatlayın. @eq:gz-weierstrass denklemini ve tam fonksiyonlar bölümünün ispatladığı Euler çarpımını kullanın: $\sin \pi z = \pi z \prod_{k \ge 1} (1 - \frac{z^2}{k^2})$.

1. $\frac{1}{\Gamma(z) \Gamma(-z)} = -z^2 \prod_{k \ge 1} (1 - \frac{z^2}{k^2})$ olduğunu gösterin.
2. $\Gamma(1 - z) = -z \Gamma(-z)$ eşitliğiyle yansıma formülünü çıkarın.
3. $\frac{\pi}{2}$ için Wallis çarpımını bulmak üzere madde 1'i $z = \frac12$ noktasında kullanın.
:::

::: exercise exr:gz-no-zeros {level=3}
@thm:gz-no-zeros-line teoreminin ispatını tamamlayın.

1. @eq:gz-log-zeta çift toplamının üstelinin $\operatorname{Re} s > 1$ için $\zeta(s)$ olduğunu gösterin.
2. $3 + 4 \cos \phi + \cos 2\phi = 2(1 + \cos \phi)^2$ özdeşliğini ispatlayın.
3. $1 + \cos \phi \ge 0$ eşitsizliği aynı yöntemle $|\zeta(\sigma) \zeta(\sigma + it)| \ge 1$ verir. Bu neden teoremi ispatlamaz?
:::

::: exercise exr:gz-bohr-mollerup {level=4 source=artin1931}
$f \colon (0, \infty) \to (0, \infty)$ fonksiyonu $f(1) = 1$ ve $f(x + 1) = x f(x)$ koşullarını sağlasın ve $\ln f$ bir [[convex-function]] olsun.

1. $\ln \Gamma$ fonksiyonunun $(0, \infty)$ üzerinde dışbükey olduğunu gösterin. Euler integraline Hölder eşitsizliğini uygulayın.
2. $0 < x \le 1$ ve $n \ge 2$ için, $\ln f$ fonksiyonunun $n - 1$, $n$, $n + x$ ve $n + 1$ noktalarındaki dışbükeyliğini kullanarak şunu gösterin:
$$ \frac{(n - 1)^x \, (n - 1)!}{x (x + 1) \cdots (x + n - 1)} \le f(x) \le \frac{n^x \, (n - 1)!}{x (x + 1) \cdots (x + n - 1)} . $$
3. @eq:gz-gauss denkleminden $(0, \infty)$ üzerinde $f = \Gamma$ olduğunu çıkarın.
:::

::: exercise exr:gz-theta-proof {level=4 source=edwards1974}
Bu alıştırma @prop:gz-theta önermesini ispatlar. $t > 0$ olsun.

1. Gerçek $a$ için $e^{-\pi t z^2}$ fonksiyonunun köşeleri $\pm R$ ve $\pm R + \frac{ia}{t}$ olan dikdörtgen boyunca integralini alın. @thm:gaussian-integral teoremini kullanarak $\int_{-\infty}^{\infty} e^{-\pi t x^2} e^{-2\pi i a x} \, dx = t^{-1/2} e^{-\pi a^2/t}$ olduğunu gösterin.
2. $g(x) = \sum_{n \in \mathbb{Z}} e^{-\pi t (x + n)^2}$ olsun. $g$ fonksiyonunun periyodunun $1$ olduğunu ve Fourier katsayılarının $\int_0^1 g(x) e^{-2\pi i m x} \, dx = t^{-1/2} e^{-\pi m^2/t}$ olduğunu gösterin.
3. Türevi sürekli olan periyodik bir fonksiyonun Fourier serisi fonksiyona yakınsar. Bu olguyu $x = 0$ noktasında kullanarak @eq:gz-theta-transform denklemini ispatlayın.
:::
