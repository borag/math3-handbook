---
title: "Çözümler"
source: content/G8-riemannian-geometry/05-jacobi-fields/solutions.md
source_hash: "0a0dea1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jac-opening
1. En çok $\varepsilon = \frac{\pi}{180} = 0.01745$, $\frac{\pi}{2}$ uzunluğundan sonra.
2. $\sinh r = 100$'dür, dolayısıyla $r = 5.298$'dir.
3. $f(r) = a \sin\frac{r}{a}$.
:::

::: answer chk:jac-equation
1. $J = \cos t \, E(t)$. $\sigma$, $\sigma'(0) = E(0)$ olan büyük çember olsun. $\gamma$ ile $\sigma$'nın bulunduğu büyük $S^2$'de, $\sigma$'ya ortogonal olarak başlayan büyük çemberlerin hepsi, $t = \pm\frac{\pi}{2}$ için, $\sigma$'nın iki kutbunda buluşur.
2. Yalnızca $(t - a)\gamma'(t)$.
3. $J'' - R(J, \gamma')\gamma' = 0$. Çözümler aynı kalır.
:::

::: answer chk:jac-dexp
1. $\frac{\sinh 2}{2} = 1.813$ ile. $v$'ye paralel bir vektör uzunluğunu korur.
2. $J(t) = t\gamma'(t)$; $J(1) = \gamma'(1)$'in uzunluğu $|v|$'dir.
3. $\frac{\pi}{\sqrt{k}}$ ($n \ge 2$ için). Bu uzaklıkta $\mathrm{sn}_k = 0$'dır, dolayısıyla $d\exp_p$ tersinir değildir.
:::

::: answer chk:jac-conjugate
1. $\gamma(\pi), \gamma(2\pi), \dots, \gamma(5\pi)$, her birinin katlılığı $n - 1$.
2. Hayır. $\exp_p$'nin türevi $B_\rho(0)$'ın her noktasında tersinirdir.
3. Tek bir nokta, çünkü @eq:jac-envelope gereğince $c' = 0$'dır.
:::

::: answer chk:jac-growth
1. $0.01 \, (\frac{1}{2} - \frac{4}{6} \cdot \frac{1}{8}) = 0.00417$.
2. $|J|$ dışbükey ve $|J(0)| = 0$ olduğundan $|J(2)| \ge 6$'dır.
3. Küçük $t > 0$ için $(|J|^2)' > 0$ olmasını sağlar. $\mathbb{R}^n$'deki $(1 - t)w$ alanının bir sıfırı vardır, ama $J(0) \ne 0$'dır.
:::

::: answer chk:jac-volume
1. $U$, birim matrisin $\frac{1}{a} \cot\frac{t}{a}$ katıdır ve $\theta = \big( a \sin\frac{t}{a} \big)^{n-1}$'dir.
2. $\varphi = \theta^{1/(n-1)}$ fonksiyonu içbükeydir ve $0$ yakınında $\varphi = t + O(t^2)$'dir. Dolayısıyla $0$'daki $t$ teğetinin altında kalır.
3. Özdeğerler gerçektir, dolayısıyla $\operatorname{tr} U^2$, $\mu_a^2$ karelerinin bir toplamıdır. $90^\circ$'lik bir dönme için $\operatorname{tr} U^2 = -2$'dir.
:::

::: answer chk:jac-cartan
1. @eq:jac-cartan-map içindeki $\varphi$ dönüşümüyle, her $q \in B_\rho(p)$ için $\bar{K}(\varphi(q)) = K(q)$.
2. $\bar{p}$ için $n$, $L$ için $\frac{n(n-1)}{2}$ parametre vardır. Toplam $\frac{n(n+1)}{2}$'dir.
3. $\varphi$ dönüşümü $(\exp_p)^{-1}$'i gerektirir, son adım ise $q$'daki her vektörün bir $J(1)$ olmasını gerektirir.
:::

::: answer chk:jac-killing
1. Birincisi, bir sabit çarpan dışında, $\gamma'$'yü verir. $\gamma(0)$ etrafındaki ikincisi, paralel $E \perp \gamma'$ birim alanıyla, $\sin t \, E(t)$'yi verir.
2. Katlılığı $1$ olan $\gamma(\frac{\pi}{2})$ ve $\gamma(\frac{3\pi}{2})$ ile katlılığı $5$ olan $\gamma(\pi)$ ve $\gamma(2\pi)$.
3. Burada $S_\nu$, $\frac{\cos\beta}{r}$ sayısıdır. $\cos\beta > 0$ ise odak noktası $t = \frac{r}{\cos\beta}$'dadır ve çemberin ekseni üzerindedir. Değilse odak noktası yoktur.
:::

::: answer chk:jac-computing
1. Katlılık $n - 1$ olduğundan çift $n$ sayıları için.
2. Evet. $2n - 1$ katlılığı tek sayıdır.
3. $v = \nu$ ve $T_pS$'nin bir $E_a$ tabanını alın ve $A = 1$ ve $B = -S_\nu$ ile başlayın.
:::

## Alıştırmalar

::: solution exr:jac-euclidean
$R = 0$'dır ve sabit alanlar paraleldir, dolayısıyla $J'' = 0$'dır ve $u, w \in \mathbb{R}^n$ ile $J(t) = u + tw$'dir. $\gamma(t) = p + tv$ için $f(s, t) = p + su + t(v + sw)$ doğrularını alın.
:::

::: solution exr:jac-equator
Ekvator boyunca $K = \frac{1}{4}$'tür, dolayısıyla $f'' + \frac{1}{4} f = 0$ ve $f = 2\sin\frac{t}{2}$'dir. İlk sıfır $2\pi$'dedir; orada ekvator ilk noktasına geri dönmüştür. Genel olarak sıfır $c\pi$'dedir. Bu, ancak ve ancak $c > 1$ ise yarım turdan sonradır.
:::

::: solution exr:jac-tangential
$(f\gamma')'' = f''\gamma'$ ve $R_\gamma(f\gamma') = 0$'dır. Dolayısıyla denklem $f'' = 0$'dır ve $f = \alpha + \beta t$'dir. $f$'nin iki sıfırı varsa $f = 0$'dır.
:::

::: solution exr:jac-product-conjugate
$s$, $\gamma'$'nün $S^2$'ye teğet olan bileşeninin uzunluğu olsun. $s = 0$ için bütün Jacobi alanları doğrusaldır ve eşlenik nokta yoktur. $s > 0$ için @ex:jac-product-density içindeki alanlar $\frac{\sin st}{s} E_1$ ve $tE_2$'dir. Bir birleşim $t > 0$'da yalnızca $E_2$ boyunca bileşen $0$ ve $\sin st = 0$ ise sıfır olur. Demek ki eşlenik noktalar, katlılığı $1$ olarak, $k = 1, 2, \dots$ için $t = \frac{k\pi}{s}$'dedir.
:::

::: solution exr:jac-wronskian
Koneksiyon metriktir, dolayısıyla
$$ \big( \langle J', V \rangle - \langle J, V' \rangle \big)' = \langle J'', V \rangle + \langle J', V' \rangle - \langle J', V' \rangle - \langle J, V'' \rangle = -\langle R_\gamma J, V \rangle + \langle J, R_\gamma V \rangle = 0 $$
olur; bunun nedeni @eq:jac-symmetric eşitliğidir. $J$ ve $V$ bir noktada birlikte sıfır oluyorsa sabit $0$'dır ve $\gamma$'nın tamamı boyunca $\langle J', V \rangle = \langle J, V' \rangle$'dür.
:::

::: solution exr:jac-two-zeros
@eq:jac-tangential gereğince $\langle J, \gamma' \rangle$ doğrusal bir $\alpha + \beta t$ fonksiyonudur. İki sıfırı vardır, dolayısıyla $0$'dır.
:::

::: solution exr:jac-sphere-determinant
$r = |v| > 0$ ve $\gamma(t) = \exp_p(tv/r)$ olsun. Türev $v/r$'yi $\gamma'(r)$'ye götürür. @prop:jac-dexp ve @prop:jac-constant gereğince bir $w \perp v$ birim vektörünü $\frac{\sin r}{r} E(r)$'ye götürür. Ortonormal bir tabanın görüntüleri ortogonaldir, dolayısıyla determinant $\pm\big( \frac{\sin r}{r} \big)^{n-1}$'dir; $\gamma(r)$'deki taban paralel taşımayla seçilirse işaret $+$'dır. $n \ge 2$ için ancak ve ancak $k = 1, 2, \dots$ ile $|v| = k\pi$ ise $0$'dır.
:::

::: solution exr:jac-conjugate-symmetric
$\gamma \colon [0, b] \to M$, $p$'den $q$'ya gitsin ve $\bar{\gamma}(t) = \gamma(b - t)$ olsun. $\gamma$ boyunca bir $J$ alanı için $\bar{J}(t) = J(b - t)$ olsun. O zaman $\bar{J}'' (t) = J''(b - t)$'dir. $R(J, \gamma')\gamma'$ teriminde $\gamma'$ çarpanı iki kez vardır, dolayısıyla işaretinin değişmesinin etkisi yoktur. Demek ki $J \mapsto \bar{J}$, $\gamma$ boyunca iki uçta da sıfır olan Jacobi alanlarından $\bar{\gamma}$ boyunca böyle olanlara bir izomorfizmadır. İki uzayın boyutu aynıdır.
:::

::: solution exr:jac-revolution
1. $e = \frac{1}{f} \partial_\theta$ olsun. O zaman $\gamma' = \cos\psi \, \partial_r + \sin\psi \, e$'dir ve $N = -\sin\psi \, \partial_r + \cos\psi \, e$, $\gamma'$'ye ortogonal, paralel bir birim alandır. Dolayısıyla $\partial_\theta = f \sin\psi \, \gamma' + f \cos\psi \, N$'dir. Birinci katsayı, @eq:jac-tangential eşitliğinin gerektirdiği gibi, @eq:rgeo-clairaut içindeki $c$ sabitidir. İkincisi $f r'$'dür.
2. 1\. madde gereğince $f(r(t)) \, r'(t) \, N$ alanı bir Jacobi alanıdır. $t_1$'de ve $t_2$'de sıfır olur. $f > 0$ olduğundan ve $r$ sabit olmadığından sıfır alanı değildir.
:::

::: solution exr:jac-boundary-values
Jacobi alanlarının uzayından $T_{\gamma(0)}M \times T_{\gamma(b)}M$'ye $J \mapsto (J(0), J(b))$ dönüşümü doğrusaldır ve iki uzayın da boyutu $2n$'dir. Çekirdeğindeki bir alan iki uçta da sıfırdır, dolayısıyla uçlar eşlenik olmadığından $0$'dır. Demek ki dönüşüm birebir örtendir.

$b = \pi$ olan bir büyük çember üzerinde, $J(0) = 0$ olan her Jacobi alanı için $J(\pi) = \beta\pi\gamma'(\pi)$'dir. $w \perp \gamma'(\pi)$, $w \ne 0$ için $u = 0$ olan hiçbir alan yoktur. $w = 0$ için, bütün paralel $E \perp \gamma'$ alanlarıyla $\sin t \, E$ alanları vardır.
:::

::: solution exr:jac-cpn-ball
@ex:rgeo-cpn gereğince $\exp_p$, $\frac{\pi}{2}$ yarıçaplı yuvar üzerinde bir difeomorfizmadır. @eq:jac-cpn içindeki yoğunluk bütün yönler için aynıdır. Dolayısıyla @eq:jac-polar-volume gereğince hacim şudur:
$$ \mathrm{vol}(S^{2n-1}) \int_0^r \sin^{2n-1} t \cos t \, dt = \frac{2\pi^n}{(n-1)!} \cdot \frac{\sin^{2n} r}{2n} = \frac{\pi^n}{n!} \sin^{2n} r . $$
$r = \frac{\pi}{2}$ için bu, $\mathbb{C}P^n$'nin tamamının hacmi olan $\frac{\pi^n}{n!}$'dir. Yuvarın dışında kalan, hacmi $0$ olan bir küme, bir $\mathbb{C}P^{n-1}$'dir.
:::

::: solution exr:jac-linear-growth
$\mathbb{R}^2$ üzerinde $f(x) = 1 + x^4$ ile $dx^2 + f(x)^2 dy^2$'yi alın. O zaman $K = -\frac{f''}{f} = -\frac{12x^2}{1 + x^4} \le 0$'dır ve yalnızca $x = 0$ için $K = 0$'dır. $\gamma(t) = (0, t)$ olsun. $f(0) = 1$ ve $f'(0) = 0$ olduğundan birim hızlı bir jeodeziktir. Onun boyunca $K = 0$'dır, dolayısıyla $J'' = 0$'dır ve paralel bir $E$ alanıyla $J = tE$'dir. Demek ki $|J(t)| = t \, |J'(0)|$'dır. $\gamma$'nın bir noktasının çevresindeki her açık küme $K < 0$ olan noktalar içerir.
:::

::: solution exr:jac-biinvariant
1. Sol değişmez alanlar için $R(X, Y)Z = -\frac{1}{4} [[X, Y], Z]$'dir ($c = \frac{1}{2}$ ile @exr:lcc-lie-group). Dolayısıyla $R_\gamma Y = -\frac{1}{4} [[Y, X], X] = -\frac{1}{4} [X, [X, Y]]$'dir. Sol değişmez bir çatıdaki matris sabittir. Bu çatıda bileşenleri $y(t)$ olan bir alanın türevi $y' + \frac{1}{2} (\operatorname{ad} X) y$'dir. Dolayısıyla paralel alanlar $e^{-\frac{t}{2} \operatorname{ad} X} y_0$'dır. Bu matris $(\operatorname{ad} X)^2$ ile değişmelidir, dolayısıyla $R_\gamma$ paralel bir çatıda da aynı sabit matristir.
2. $\operatorname{ad} X$ dönüşümü çarpık simetriktir. Dolayısıyla özdeğerleri $0$ ve $\lambda_j > 0$ olan $\pm i\lambda_j$ ikilileridir ve her ikili, Lie cebirinde üzerinde $R_\gamma = \frac{1}{4} \lambda_j^2$ olan bir düzlem verir. $J(0) = 0$ olan Jacobi alanları, bu düzlemlerin birindeki paralel $E$'lerle $\sin(\frac{1}{2} \lambda_j t) E$ alanlarının ve çekirdekteki $E$'lerle $tE$ alanlarının toplamlarıdır. Demek ki eşlenik noktalar $k = 1, 2, \dots$ için $t = \frac{2\pi k}{\lambda_j}$'dedir. Katlılık, $\lambda_j t \in 2\pi\mathbb{Z}$ olan $j$'lerin sayısının iki katıdır, dolayısıyla çift sayıdır.
3. $S^3$ birim küresi için, ortonormal $X, Y$ ile, $K = 1 = \frac{1}{4} |[X, Y]|^2$'dir (@prop:rcur-biinvariant). Dolayısıyla $\lambda = 2$'dir ve eşlenik noktalar, katlılığı $2$ olarak, $k\pi$'dedir.
:::

::: solution exr:jac-hypersurface-focal
1. @eq:jac-centres gereğince odak noktaları, pozitif $\kappa_i$'ler için $t = \frac{1}{\kappa_i}$'dedir. Bu sayıların en küçüğü en büyük $\kappa_i$'ye, yani $\kappa$'ya aittir.
2. $x(s)$, $S$'de $x(0) = p$ ve $x'(0) = X$ olan bir eğri olsun ve $h(s) = |x(s) - q|^2$ olsun. O zaman $h'(0) = -2t \langle X, \nu \rangle = 0$'dır ve
$$ h''(0) = 2|X|^2 + 2 \langle x''(0), p - q \rangle = 2|X|^2 - 2t \langle x''(0), \nu \rangle = 2 \big( |X|^2 - t \langle S_\nu X, X \rangle \big) , $$
çünkü $x''(0)$'ın normal bileşeni $\mathrm{II}(X, X)$'tir. Demek ki $p$, $S$ üzerinde $|x - q|^2$'nin, $e_i$ yönündeki ikinci türevi $2(1 - t\kappa_i)$ olan bir kritik noktasıdır. $\kappa > 0$ ve $t < \frac{1}{\kappa}$ için, ayrıca $\kappa \le 0$ ve her $t > 0$ için, bu bütün yönlerde pozitiftir ve $p$ kesin bir yerel minimumdur. $t > \frac{1}{\kappa} > 0$ için $\kappa$'nın özvektörü yönünde negatiftir.
:::

::: solution exr:jac-four-cusps
1. $p$ birinci eksenin ucu olsun ve $\alpha$'yı ikinci eksenden ölçün. Birinci eksenden geçen iki koordinat düzlemine göre yansımalar, $E$'nin $p$'yi sabit bırakan izometrileridir. Jeodezikleri jeodeziklere, eşlenik noktaları eşlenik noktalara götürürler. Dolayısıyla $\rho(-\alpha) = \rho(\alpha)$ ve $\rho(\pi - \alpha) = \rho(\alpha)$'dır. Birinci eşitliğin $0$ ve $\pi$'deki, ikincisinin $\pm\frac{\pi}{2}$'deki türevi orada $\rho' = 0$ verir.

    Bu yönlerin her birinin yakınında $\rho'$ tek fonksiyondur. $\rho$ fonksiyonu analitiktir ve sabit değildir, dolayısıyla $\rho'$ orada işaret değiştirir. Teorem gereğince sivri noktaların hepsi bunlardır.
2. `TestCusps`, $180$ yönle, her durumda dört sivri nokta bulur. $1, 1.2, 1.5$ yarı eksenleri için $\rho$'nun değerleri $(1, 0, 0)$'da $3.12016$'dan $4.56143$'e, $(0, 1.2, 0)$'da $2.88773$'ten $4.75553$'e ve $(0, 0, 1.5)$'te $3.57073$'ten $4.41406$'ya kadar gider. Öbür noktalar, bu elipsoit üzerinde $(0.7821, 0.5127, 0.6804)$, $(-0.1621, 0.4249, 1.3816)$ ve $(0.6442, 0, 1.1473)$ ile $2, 1.5, 1$ ve $1, 1.1, 3$ elipsoitlerinin her biri üzerinde bir noktadır.
3. $\rho$'nun değerlerinin aralığı tek bir noktaya büzülür. Göbek noktası $(0.59330, 0, 1.20748)$'dir. $(0.6442, 0, 1.1473)$'te değerler $3.76254$'ten $4.03088$'e, daha yakın olan $(0.5972, 0.0072, 1.2031)$ noktasında $3.94474$'ten $3.97905$'e kadar gider. Giderek küçülen bir eğri üzerinde hâlâ dört sivri nokta vardır. Göbek noktasında bütün uzunluklar $3.96636$'dır ve eğri karşıt noktadır.
:::

::: solution exr:jac-analytic
1. $c \colon [0, 1] \to M$, $p \in U$'dan çıkan bir eğri olsun. @lem:rgeo-uniformly-normal ve kompaktlık gereğince, öyle bir $\rho > 0$ vardır ki her $s$ için $\exp$, $\rho$ yarıçaplı yuvardan $B_\rho(c(s))$ üzerine bir difeomorfizmadır.

    *Tek bir adım.* $\psi$, $c(s)$'nin bir komşuluğundan $M'$'nün bir açık kümesine bir izometri olsun. $B_\rho(c(s))$ üzerinde $\varphi_s = \exp_{\psi(c(s))} \circ \, d\psi \circ (\exp_{c(s)})^{-1}$ olsun. @eq:rgeo-exp-isometry gereğince $c(s)$ yakınında $\varphi_s = \psi$'dir. $\varphi_s^* g' - g$ formu yuvar üzerinde analitiktir ve merkezinin yakınında sıfırdır. Yuvar bağlantılıdır, dolayısıyla form $0$'dır ve $\varphi_s$, yuvarın tamamı üzerinde bir yerel izometridir.

    *Bir eğri boyunca.* $c([s_i, s_{i+1}]) \subset B_\rho(c(s_i))$ olan $0 = s_0 < \dots < s_k = 1$ seçin. $s_0$'da $\psi = \varphi$ ile başlayın. $s_{i+1}$'deki adımda $\psi$ olarak, $c(s_{i+1})$ yakınında $\varphi_{s_i}$ dönüşümünü alın. Sonuç, her $c(s)$ noktasının yakınında bir yerel izometridir. @thm:rgeo-isometry-rigidity gereğince alt bölüntüye bağlı değildir: iki sonucun $c(s)$ yakınında uyuştuğu $s$'lerin kümesi açık ve kapalıdır.

    *Eğriden bağımsızlık.* Uçları aynı olan bir $\tilde{c}$ eğrisi $c$'ye yakınsa $\tilde{c}([s_i, s_{i+1}]) \subset B_\rho(c(s_i))$ de geçerlidir. $\varphi_{s_i}$ ve $\varphi_{s_{i+1}}$ dönüşümleri, yuvarlarının kesişiminin $c(s_{i+1})$ ile bağlantılı parçası üzerindeki rijitlik gereğince, $\tilde{c}(s_{i+1})$ yakınında uyuşur. Dolayısıyla $\tilde{c}$ uçta aynı sonucu verir. Demek ki uçları sabit bir homotopi sonucu değiştirmez. $M$ basit bağlantılı olduğundan $\Phi(c(1)) = \varphi_{s_k}(c(1))$ yalnızca $c(1)$'e bağlıdır. Bu bir yerel izometridir ve $U$'daki eğriler gereğince $U$ üzerinde $\Phi = \varphi$'dir.
2. $\varphi^{-1}$ için 1\. madde, bir $\Psi \colon M' \to M$ yerel izometrisi verir. $\Psi \circ \Phi$ dönüşümü $U$ üzerinde birim dönüşümdür, dolayısıyla rijitlik gereğince $M$'nin birim dönüşümüdür. Aynı biçimde $\Phi \circ \Psi$ birim dönüşümdür. $M'$ üzerindeki koşul olmadan bu yanlıştır: $M$ düzlemi ve bir $M'$ düz simidi için $\Phi$ dönüşümü, birebir olmayan izdüşümdür.
3. $M = S^2$ olsun ve $M'$, küçük bir diskte $K$ sabit olmayacak biçimde değiştirilmiş bir metrikle $S^2$ olsun. Diskin dışındaki bir açık kümenin birim dönüşümü bir izometridir. Bir $\Phi \colon M \to M'$ yerel izometrisinin görüntüsü açık ve kompakt olurdu. Dolayısıyla $\Phi$ örten olurdu ve $M'$'de her yerde $K = 1$ olurdu. Ambrose bunun yerine, $\varphi$'nin $p$'den çıkan bütün kırık jeodezikler boyunca @eq:jac-cartan gibi bir özelliği olduğunu varsayar: karşılık gelen kırık jeodezikler boyunca paralel taşımalar $R$'yi $R'$'ye götürür.
:::

::: solution exr:jac-hundred
`TestHundred` testi, $i = 1, \dots, 100$ için, $\cos p = 1 - \frac{2i - 1}{100}$ ve $q = 2\pi i\sqrt{2}$ olan `Point(p, q)` noktalarını ve yönün $2\pi i\sqrt{3}$ açısını kullanır. En küçük uzunluk $2.85839$, en büyüğü $4.84296$, ortalama $3.89149$'dur. Adımın yarısı hiçbir uzunluğu $10^{-8}$'den çok değiştirmez.

Bu elipsoit üzerinde $K$, $\frac{a^2}{b^2 c^2} = 0.30864$'ten $\frac{c^2}{a^2 b^2} = 1.56250$'ye kadar gider. $\pi/\sqrt{K}$ sayıları sırasıyla $5.65487$ ve $2.51327$'dir ve bütün uzunluklar bunların arasındadır. Bu her zaman böyledir. Örneğin $K \le k$ olsun, $f$, @eq:jac-surface denkleminin ilk sıfırı $t_0$ olan çözümü olsun ve $g = \mathrm{sn}_k$ olsun. O zaman $f, g \ge 0$ olduğu sürece $(f'g - fg')' = (k - K)fg \ge 0$'dır. $t_0 < \frac{\pi}{\sqrt{k}}$ ise $f'(t_0) g(t_0) \ge 0$'dır. Ama $f'(t_0) < 0$ ve $g(t_0) > 0$'dır. Öbür sınır, $f$ ile $g$'nin rolleri değiştirilerek elde edilir.
:::

::: solution exr:jac-lean
Çarpım kuralı $(-kf)g + f'g' - \big( f'g' + f(-kg) \big)$ verir ve `ring` bunun $0$ olduğunu gösterir.

```lean
example (k f g f' g' : ℝ → ℝ) (hf : ∀ t, HasDerivAt f (f' t) t)
    (hf' : ∀ t, HasDerivAt f' (-k t * f t) t) (hg : ∀ t, HasDerivAt g (g' t) t)
    (hg' : ∀ t, HasDerivAt g' (-k t * g t) t) (t : ℝ) :
    HasDerivAt (fun s => f' s * g s - f s * g' s) 0 t :=
  (((hf' t).mul (hg t)).sub ((hf t).mul (hg' t))).congr_deriv (by ring)
```
:::
