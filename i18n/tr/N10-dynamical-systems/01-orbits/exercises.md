---
title: Alıştırmalar
source: content/N10-dynamical-systems/01-orbits/exercises.md
source_hash: "5c819bd7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:orb-squaring-orbits {level=1}
$\mathbb{R}$ üzerinde $f(x) = x^2$ olsun. Her $x \in \mathbb{R}$ için $x$'in ileri yörüngesini betimleyin, $x$'in sabit, periyodik ya da sonunda periyodik olup olmadığını söyleyin ve $\omega(x)$'i bulun. Hangi noktaların ters görüntüsü yoktur, hangilerinin iki ters görüntüsü vardır?
:::

::: exercise exr:orb-quadratic-minus-one {level=1}
$f(x) = x^2 - 1$ olsun.

1. $f$'nin sabit noktalarını bulun ve çeken mi iten mi olduklarına karar verin.
2. $\{ 0, -1 \}$ kümesinin bir $2$-çevrim olduğunu gösterin ve çarpanını hesaplayın.
3. $f^2(x) = x$ denklemini çözün ve $f$'nin başka $2$-çevrimi olmadığını gösterin.
:::

::: exercise exr:orb-classify {level=1}
Her dönüşümün sabit noktalarını bulun ve çeken, iten ya da nötr olarak sınıflandırın. Her biri için bir başlangıç noktasından bir örümcek ağı çizin.

1. $\mathbb{R}$ üzerinde $x \mapsto \cos x$.
2. $\mathbb{R}$ üzerinde $x \mapsto x^3$.
3. $(0, \infty)$ üzerinde $x \mapsto \frac12 x + \frac1x$.
:::

::: exercise exr:orb-doubling-prime {level=2}
$P_n$, ikiye katlama dönüşümünün asal periyodu $n$ olan noktalarının sayısı olsun.

1. @eq:orb-divisor-sum yardımıyla $n \le 8$ için $P_n$'i hesaplayın.
2. $p$ bir asal sayı olsun. $P_p = 2^p - 2$ olduğunu ve $P_p / p$ sayısının asal periyodu $p$ olan çevrimlerin sayısı olduğunu gösterin.
3. $p$'nin $2^p - 2$'yi böldüğünü çıkarın. Bu, Fermat'nın küçük teoreminin bir durumudur.
:::

::: exercise exr:orb-floyd {level=2}
1. @alg:orb-orbit algoritmasını ikiye katlama dönüşümü ve $x_0 = \frac{1}{10}$ için elle çalıştırın. $k$, $\mu$ ve $\lambda$ değerlerini kaydedin.
2. $x = p/q$ en sade biçimde olsun ve $q = 2^e q'$, $q'$ tek sayı olsun. $D^e(x)$'in paydasının tek sayı olduğunu, $j < e$ için $D^j(x)$'in paydasının tek sayı olmadığını gösterin. $x$'in ön periyodunun $e$ olduğu sonucuna varın.
3. $x$'in periyodunun, $2^\lambda \equiv 1 \pmod{q'}$ koşulunu sağlayan en küçük $\lambda \ge 1$ olduğunu gösterin.
:::

::: exercise exr:orb-power-conjugacy {level=2}
$[0, \infty)$ üzerinde $f(x) = 2x$ ve $g(x) = 3x$ olsun.

1. $h(x) = x^\gamma$ fonksiyonunu $f$'den $g$'ye bir eşleniklik yapan bir $\gamma > 0$ bulun.
2. $h$'nin $(0, \infty)$ kümesinin bir difeomorfizması olduğunu, ama $h^{-1}$'in $0$'da türevlenebilir olmadığını gösterin.
3. $[0, \infty)$ üzerinde $f$'den $g$'ye hiçbir eşlenikliğin difeomorfizma olmadığını gösterin. (İpucu: $h \circ f = g \circ h$ eşitliğinin $0$'daki türevini alın.)
:::

::: exercise exr:orb-two-cycle-born {level=2}
$\mu > 3$ için lojistik dönüşümde $q_1 < q_2$, @ex:orb-logistic-two-cycle örneğindeki $2$-çevrim olsun.

1. $\mu \to 3$ iken $q_1$ ve $q_2$'nin $p_3 = \frac23$ sabit noktasına yakınsadığını gösterin.
2. Çevrimin $\mu > 1 + \sqrt6$ için iten olduğunu ve $\mu = 1 + \sqrt6$ için çarpanının $-1$ olduğunu gösterin.
3. $\mu = 4$ için $2$-çevrimi ve çarpanını bulun. Sonucu, çadır dönüşümünün $2$-çevrimi $\{ \frac25, \frac45 \}$'in $h$ altındaki görüntüsüyle karşılaştırın.
:::

::: exercise exr:orb-degree-power {level=2}
$\mathbb{R}/\mathbb{Z}$ çemberini, $x \mapsto e^{2\pi i x}$ ile $\mathbb{C}$'nin birim çemberiyle özdeşleştirin.

1. Bir $d$ tam sayısı için $z \mapsto z^d$ dönüşümünün $x \mapsto dx$ çember dönüşümü olduğunu gösterin ve derecesini bulun.
2. $z \mapsto \bar z$ ve $z \mapsto z^2 \bar z^5$ dönüşümlerinin derecesini bulun.
3. Örten olmayan bir çember dönüşümünün derecesinin $0$ olduğunu gösterin.
:::

::: exercise exr:orb-degree-minus-one {level=2}
1. Derecesi $-1$ olan sürekli bir çember dönüşümünün en az iki sabit noktası olduğunu gösterin. $x \mapsto -x$ yansıması için bunları bulun.
2. Derecesi $1$ olan bir homeomorfizmanın hiç sabit noktası olmayabileceğini, sonsuz çok sabit noktası da olabileceğini gösterin.
3. $f$, derecesi $-1$ olan bir homeomorfizma olsun. $f^2$'nin derecesinin $1$ olduğunu ve en az iki sabit noktası olduğunu gösterin.
:::

::: exercise exr:orb-suspension {level=2}
1. $\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerindeki $x' = 1$, $y' = \alpha$ doğrusal akışının, $x = 0$ çemberi üzerinde dönüş zamanı $1$ olan $R_\alpha$ Poincaré dönüşümüne sahip olduğunu gösterin.
2. Bu akışın $R_\alpha$'nın süspansiyonu olduğunu gösterin.
3. @thm:orb-irrational-rotation teoremini kullanarak, irrasyonel $\alpha$ için akışın her yörüngesinin simitte yoğun olduğunu gösterin.
:::

::: exercise exr:orb-count-periodic {level=2 compute=true}
$n = 1, \ldots, 14$ için çadır dönüşümünün ve $L(x) = 4x(1 - x)$ lojistik dönüşümünün $n$ periyotlu noktalarını sayın.

1. Çadır dönüşümü için `iterate` paketiyle ya da kendi programınızla @alg:orb-periodic-count algoritmasını kullanın ve $2^n$ sayısını kontrol edin.
2. $L$ için, $[0, 1]$ aralığının eşit aralıklı $N + 1$ noktalık bir ızgarasında $L^n(x) - x$ ifadesinin işaret değişimlerini $N = 10^5$ ve $N = 10^6$ için sayın ve $2^n$ ile karşılaştırın.
3. Farkı açıklayın. $[0, 1]$ içinde $L^n$'nin monoton parçaları nerede en dardır ve ne kadar dardır?
:::

::: exercise exr:orb-lean {level=2 lean=true}
$\mathbb{R}$ üzerinde $f(x) = x^2 - 1$ için $0$'ın periyodu $2$ olan periyodik bir nokta olduğunu, Mathlib'in `Function.IsPeriodicPt f 2 0` biçiminde, `norm_num` ile Lean'de ispatlayın. Sonra $0$'ın sabit olmadığını ve en küçük periyodu olan `Function.minimalPeriod f 0` değerinin $2$ olduğunu ispatlayın.
:::

::: exercise exr:orb-neutral-cases {level=3}
1. $0$'ın $x \mapsto x - x^3$ için çeken, $x \mapsto x + x^3$ için iten bir sabit nokta olduğunu gösterin ve birinci dönüşümün yörüngelerinin $0$'a yaklaşma hızını bulun.
2. İkinci yinelemeleri inceleyerek $0$'ın $x \mapsto -x + x^3$ için çeken, $x \mapsto -x - x^3$ için iten olduğunu gösterin.
3. $p$, bir aralığın $C^1$ dönüşümünün sabit noktası olsun. $p$ çekense $|f'(p)| \le 1$, itense $|f'(p)| \ge 1$ olduğunu gösterin.
:::

::: exercise exr:orb-conjugacy-keeps {level=3}
$h$, $f \colon X \to X$'ten $g \colon Y \to Y$'ye bir eşleniklik olsun.

1. @thm:orb-conjugacy-keeps teoreminin madde 3'ünü ispatlayın: $h(\omega(x)) = \omega(h(x))$.
2. Madde 4'ü ispatlayın: ancak ve ancak $h(p)$, $g$ için çekense $p$, $f$ için çekendir; iten için de aynısı geçerlidir.
3. $h$ yalnızca bir yarı eşleniklik olsun. $h(\omega(x)) \subseteq \omega(h(x))$ olduğunu gösterin ve $X$ kompaktsa eşitliğin geçerli olduğunu gösterin.
:::

::: exercise exr:orb-subgroup-rotation {level=3}
Bu alıştırma, @thm:orb-irrational-rotation teoremindeki yoğunluğun ikinci bir ispatını verir.

1. $G$, $(\mathbb{R}, +)$'nın $\{ 0 \}$'dan farklı bir alt grubu ve $a = \inf \{ g \in G : g > 0 \}$ olsun. $a > 0$ ise $G = a\mathbb{Z}$ olduğunu, $a = 0$ ise $G$'nin $\mathbb{R}$'de yoğun olduğunu gösterin.
2. $\alpha$ irrasyonel olsun. $\mathbb{Z} + \alpha \mathbb{Z}$ kümesinin $a\mathbb{Z}$ biçiminde olmadığını, dolayısıyla yoğun olduğunu gösterin.
3. $0$'ın $R_\alpha$ altındaki ileri yörüngesinin yoğun olduğunu, sonra her ileri yörüngenin yoğun olduğunu çıkarın.
:::

::: exercise exr:orb-chebyshev {level=3}
$[-1, 1]$ üzerinde $C(x) = 2x^2 - 1$ olsun.

1. $C(\cos \theta) = \cos 2\theta$ olduğunu ve $k(x) = \cos \pi x$ fonksiyonunun çadır dönüşümünden $C$'ye bir eşleniklik olduğunu gösterin.
2. $C$'yi $L(x) = 4x(1 - x)$ lojistik dönüşümüne eşleyen $a(x) = sx + t$ biçiminde bir afin dönüşüm bulun ve bileşke alarak @prop:orb-tent-logistic önermesinin ikinci bir ispatını elde edin.
3. $C$'nin periyodu $3$ olan bütün noktalarını kapalı biçimde bulun ve çevrimlere ayırın.
:::

::: exercise exr:orb-newton-doubling {level=4 source=devaney2003}
$g(x) = x^2 + 1$ için Newton yöntemi, $\mathbb{R} \setminus \{ 0 \}$ üzerinde $N(x) = \frac12 (x - 1/x)$ olur. Devaney'nin ders kitabı bunu bir dinamik sistem olarak ele alır [@devaney2003].

1. $h(\theta) = \cot(\pi \theta)$ fonksiyonunun $(0, 1)$ aralığından $\mathbb{R}$ üzerine bir homeomorfizma olduğunu ve $2\theta \not\equiv 0$ olduğunda $N(h(\theta)) = h(2\theta \bmod 1)$ olduğunu gösterin.
2. $N$'yi $N(0) = N(\infty) = \infty$ ile $\mathbb{R} \cup \{ \infty \}$ kümesine genişletin ve çemberin ikiye katlama dönüşümüne eşlenik olduğunu gösterin.
3. $N$'nin periyodik noktalarının $\mathbb{R}$'de yoğun olduğunu ve $N$'nin yoğun bir yörüngesi olduğunu çıkarın. $N$'nin bir $2$-çevrimini kapalı biçimde bulun.
4. Devaney'nin Newton yöntemini ele alışını okuyun ve onun argümanını kendi argümanınızla karşılaştırın.
:::

::: exercise exr:orb-poincare-torus {level=4 source=poincare1885}
Poincaré, diferansiyel denklemlerle tanımlanan eğriler üzerine yazdığı makalenin üçüncü kısmında, bir simit üzerindeki integral eğrilerini inceler [@poincare1885].

1. Simitle ilgili bölümü okuyun. Simidi hangi kesit boyunca keser ve kesitin bir noktasının dönüş dönüşümü altındaki görüntüsüne ne ad verir?
2. Dönüş dönüşümünün kesit üzerindeki noktaların dairesel sırasını koruduğunu gösterir. İki çözümün kesişemeyeceği gerçeğini kullanarak bunun neden doğru olduğunu açıklayın.
3. Dönüş dönüşümünün ortalama dönmesini ölçen bir sayı tanımlar. Bu sayıyı @exr:orb-suspension alıştırmasındaki $R_\alpha$ dönüş dönüşümü için hesaplayın ve rasyonel ile irrasyonel değerler için vardığı sonuçları @thm:orb-irrational-rotation ile karşılaştırın.
:::
