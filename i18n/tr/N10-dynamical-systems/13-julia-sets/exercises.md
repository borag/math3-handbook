---
title: Alıştırmalar
source: content/N10-dynamical-systems/13-julia-sets/exercises.md
source_hash: "4cc8b921"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:jul-escape-3i {level=1}
$c = 3i$ olsun. Kaçış yarıçapı $R$'yi, $|f^n(0)| > R$ olan ilk $n$'yi bulun ve $3i \in M$ olup olmadığına karar verin. @thm:jul-dichotomy, $K_{3i}$ için ne söyler? Aynısını $c = -2.1$ için yineleyin.
:::

::: exercise exr:jul-orbit-i {level=1}
$z \mapsto z^2 + i$ dönüşümü altında $0$'ın yörüngesini hesaplayın ve $0 \in K_i$ olup olmadığına, $i \in M$ olup olmadığına karar verin. Sonra $z \mapsto z^2 + i$ dönüşümünün sabit noktalarını $z = \frac12 \pm \sqrt{\frac14 - i}$ ifadesinden bulun ve bunların çeken mi iten mi olduğuna karar verin.
:::

::: exercise exr:jul-fixed-chebyshev {level=1}
$z \mapsto z^2 - 2$ dönüşümünün sabit noktalarını ve çarpanlarını bulun. @prop:jul-repelling gereğince ikisinin de $J_{-2}$ içinde olduğunu gösterin ve $2\cos t$ değeri bunların her birine eşit olan $t \in [0, \pi]$ sayısını bulun.
:::

::: exercise exr:jul-conjugacy {level=2}
1. $z \mapsto z^2 + az + b$ dönüşümünün $c = b + a/2 - a^2/4$ olmak üzere $z \mapsto z^2 + c$ dönüşümüne eşlenik olduğunu gösterin.
2. @prop:jul-normal-form kullanarak $x \mapsto \mu x(1 - x)$ lojistik dönüşümünün, @eq:jul-logistic-parameter ile verildiği gibi, $c = \mu/2 - \mu^2/4$ olmak üzere $f_c$ dönüşümüne eşlenik olduğunu gösterin.
3. Hangi $\mu$ değerleri için iki lojistik dönüşüm aynı $c$ değerini verir? Cevabı bir eşlenikliği kullanarak açıklayın.
4. $\mu = 3.2$ için $c$ değerini bulun ve @sec:jul-mandelbrot kısmındaki $|c + 1| < 1/4$ diskinin içinde olduğunu kontrol edin. Bu, $\mu = 3.2$ olan lojistik dönüşüm hakkında ne söyler?
:::

::: exercise exr:jul-period-two {level=2}
1. $f^2(z) - z = (z^2 - z + c)(z^2 + z + c + 1)$ eşitliğini doğrulayın.
2. $c = -1$ ve $c = 0$ için periyodu $2$ olan çevrimi bulun.
3. Hangi $c$ değerleri için ikinci çarpanın noktaları sabit noktalarla çakışır? Orada sabit noktanın çarpanını bulun.
4. $c = -2$ için periyodu $2$ olan noktaları bulun ve bunların $[-2, 2]$ içinde olduğunu gösterin.
:::

::: exercise exr:jul-disc-boundary {level=2}
$|c + 1| = 1/4$ çemberi üzerinde, $c = -1 + e^{i\theta}/4$ olduğunda periyodu $2$ olan çevrimin çarpanının $e^{i\theta}$ olduğunu gösterin. Çemberin hangi noktaları gerçek sayı doğrusu üzerindedir ve orada çevrime ne olur?
:::

::: exercise exr:jul-real-steps {level=2}
$c > 1/4$ gerçek olsun. $0$'ın yörüngesinin en çok $2/(c - \frac14) + 1$ adım sonra $[-2, 2]$ aralığından çıktığını gösterin. Bu sınırı, $c = 0.26$ için @pit:jul-slow içindeki $30$ adımla ve $c = \frac14 + 10^{-4}$ için $312$ adımla karşılaştırın.
:::

::: exercise exr:jul-cardioid-third {level=2}
Ana kardioidin sınırı üzerinde, çeken sabit noktanın çarpanının $e^{2\pi i/3}$ olduğu $c$ noktasını bulun. Bunu tavşan $c = -0.1226 + 0.7449i$ ile ve @sec:jul-basins kısmında $\alpha$ noktasının çarpanının $0.333176$ tur olan argümanıyla karşılaştırın.
:::

::: exercise exr:jul-misiurewicz {level=2}
$c = i$ olsun. $0$'ın yörüngesinin periyodu $2$ olan bir çevrime düştüğünü gösterin, bu çevrimin çarpanını bulun ve @rem:jul-one-cycle açıklamasından $f_i$ dönüşümünün çeken çevrimi olmadığını çıkarın.
:::

::: exercise exr:jul-escape-sharp {level=3}
$r_0 = \frac12 + \sqrt{\frac14 + |c|}$ olsun.

1. $|z| > r_0$ ise $f^n(z) \to \infty$ olduğunu, dolayısıyla $K_c \subseteq D_{r_0}$ olduğunu gösterin.
2. $r_0 \le \max(2, |c|)$ olduğunu ve eşitliğin yalnızca $|c| = 2$ için sağlandığını gösterin.
3. $c = -|c|$ durumunu kullanarak, $r_0$'ın modülü verilen her $c$ için işe yarayan en küçük yarıçap olduğunu gösterin.
4. $c = i$ için $r_0$'ı $R = 2$ ile karşılaştırın.
:::

::: exercise exr:jul-chebyshev-cycles {level=3}
$f(z) = z^2 - 2$ olsun. @thm:jul-chebyshev kullanarak $f^n(z) = z$ denkleminin $2^n$ çözümünün $2\cos(2\pi k/(2^n - 1))$ ve $2\cos(2\pi k/(2^n + 1))$ sayıları olduğunu ve $z = 2$ dışında bunların her birinde $|(f^n)'(z)| = 2^n$ olduğunu gösterin. Böylece $f$ dönüşümünün bütün çevrimleri iter ve bunlar $J_{-2}$ içinde yoğundur.
:::

::: exercise exr:jul-circle-two {level=3}
$M$ kümesinin $|c| = 2$ çemberiyle yalnızca $c = -2$ noktasında kesiştiğini gösterin. İpucu: $|c| = 2$ için $|c^2 + c| = 2|c + 1|$ değerini $2$ ile karşılaştırın.
:::

::: exercise exr:jul-cantor-extend {level=3}
$|c| > (5 + 2\sqrt5)/4 = 2.368034$ olsun. $r^2 - r \ge |c|$ ve $|c| - r > \frac14$ koşullarını sağlayan bir $r$ olduğunu ve @thm:jul-cantor ispatının bu durumda $\kappa = 1/(2\sqrt{|c| - r}) < 1$ ile işlediğini gösterin. @fig:jul-cantor içindeki $r = 2.2$ ve $\kappa = 0.9129$ sayılarını kontrol edin.
:::

::: exercise exr:jul-area-compute {level=2 compute=true}
`julia` Go paketinin `Area` fonksiyonunu $h = 0.01, 0.005, 0.0025$ ve $n_{\max} = 100, 10^3, 10^4$ için çalıştırın. $n_{\max}$ büyüdükçe tahminler neden düşer ve sınır terimi neden $n_{\max}$ ile küçülmez? Sınır terimi $h$ ile orantılıysa, $0.01$'in altına inmesi için $h$ ne kadar küçük olmalıdır?
:::

::: exercise exr:jul-two-methods-compute {level=3 compute=true}
$J_{-1}$ kümesini ve tavşanın Julia kümesini iki yolla çizin: kaçış zamanı ızgarasının sınır hücreleri olarak (@alg:jul-escape) ve $10^5$ nokta ile ters yinelemeyle (@alg:jul-inverse). Her yöntem için, ızgaranın sınır hücrelerinden ulaştığı hücrelerin payını sayın. Ters yineleme $J_c$ kümesinin hangi kısımlarına en son ulaşır?
:::

::: exercise exr:jul-lean {level=2 lean=true}
Mathlib ile Lean'de $\mathbb{C}$ üzerinde $g(z) = z^2 - 2$ fonksiyonunu tanımlayın. $2$'nin $g$ fonksiyonunun bir sabit noktası olduğunu (`Function.IsFixedPt`) ve her $n$ için $\lVert g^{[n]}(0) \rVert \le 2$ olduğunu ispatlayın.
:::

::: exercise exr:jul-dense-cycles {level=4 source=julia1918}
Julia, $J_c$ kümesinin periyodik noktalarının kapanışı olduğunu ispatladı. Bunu üç adımda ispatlayın. $U$, $J_c$ ile kesişen, $c$ noktasını içermeyen ve $f^{-1}$'in $U$ üzerinde $g_1 \ne g_2$ olan iki sürekli dalının bulunacağı kadar küçük bir açık disk olsun.

1. Her $z \in U$ ve her $n \ge 1$ için $f^n(z) \ne g_1(z)$ ve $f^n(z) \ne g_2(z)$ olduğunu varsayın. $h_n = (f^n - g_1)/(g_2 - g_1)$ fonksiyonunun $U$ üzerinde $0$ ve $1$ değerlerini almadığını gösterin.
2. Montel'in alınmayan değerler üzerine teoreminden (bölümün son kısmına bakın) $f^n$ ailesinin $U$ üzerinde normal olduğunu çıkarın. Bu yanlıştır.
3. $U$ kümesinin bir periyodik nokta içerdiği sonucuna varın.
:::

::: exercise exr:jul-full {level=4 source=douady1982}
Douady ve Hubbard, $M$ kümesinin bağlantılı olduğunu ispatladı. İlk adım, $M$ kümesinin boşluğu olmadığıdır: $\mathbb{C} \setminus M$ bağlantılıdır. Bunu ispatlayın.

1. Bir $P$ polinomunun $P(c_0) = \frac{1}{2\pi}\int_0^{2\pi} P(c_0 + re^{it})\,dt$ eşitliğini sağladığını gösterin ve sınırlı bir $W$ açık kümesinin kapanışında $|P|$ fonksiyonunun en büyük değerini $\partial W$ üzerinde aldığını çıkarın.
2. $W$, $\mathbb{C} \setminus M$ kümesinin sınırlı bir bileşeni olsun. Adım 1'i $W$ üzerinde $P_n(c) = f_c^n(0)$ için uygulayın ve @thm:jul-mandelbrot-disc ile bir çelişki elde edin.
:::
