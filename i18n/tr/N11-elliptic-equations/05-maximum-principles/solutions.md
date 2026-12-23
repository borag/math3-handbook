---
title: "Çözümler"
source: content/N11-elliptic-equations/05-maximum-principles/solutions.md
source_hash: "4cbab7f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:emx-opening
1. $m = u(x_0)$ ile $-\Delta u(x_0) \le 0$'dır, dolayısıyla @eq:emx-at-maximum eşitsizliğinin sol tarafı en çok $cm$'dir.
2. Hayır. Bir iç maksimumda $u' = 0$ ve $u'' \le 0$'dır, dolayısıyla $-u'' + 5u' \ge 0$'dır. Ama sağ taraf $-1$'dir.
3. $u = \sin x \sin y$: her ikinci türev $-1$ çarpanını verir, dolayısıyla $-\Delta u = 2u$'dur.
:::

::: answer chk:emx-weak
1. Sürekli $w$ fonksiyonunun $\bar U$ üzerinde bir maksimumu vardır, çünkü $\bar U$ kompakttır. Ayrıca $\max_{\bar U} e^{k x_1}$ sonlu olmalıdır.
2. $c \ge 0$ için: $u \le \max u_+ = 2$ ve $u \ge -\max u_- = -3$. Demek ki bu sayılar için $-3 \le u \le 2$'dir ve $c = 0$ daha iyi bir şey vermez. $1$ ile $2$ arasındaki sınır değerleri için $c \ge 0$ durumu yalnızca $0 \le u \le 2$'yi, $c = 0$ ise $1 \le u \le 2$'yi verir.
3. $u' = -4x^3$ ve $u'' = -12 x^2$'dir. Demek ki $x \ne 0$ için $-a u'' = 4 |x|^3$ ve $b u' = -4 |x|^3$'tür. $0$'da iki terim de $0$'dır. Operatör düzgün eliptik değildir: $x \to 0$ için $a(x) \to 0$ olur, dolayısıyla hiçbir $a_0 > 0$ yoktur.
4. $c = u^2 \ge 0$ ile $-\Delta u + cu = 0$. Demek ki $\max_{\bar U} |u| = \max_{\partial U} |u|$'dur.
:::

::: answer chk:emx-strong
1. $L_+ h < 0$ eşitsizliği $|x|$ için bir alt sınır gerektirir, çünkü iyi terim $-4k^2 a_0 |x|^2$'dir. Merkezde $h$'nin bir maksimumu vardır ve orada $L_+ h \ge 0$'dır.
2. Burada $-\Delta u = -2 < 0$'dır, dolayısıyla $u$, $c = 0$ için bir üst çözüm değildir. $-\Delta u + cu \ge 0$ için $c \ge 2 / x_1^2$ gerekir ve bu, doğrunun yakınında sınırlı değildir.
3. Bir yuvarda $u = 1$ ve ötekinde $u = 0$.
4. $w = 1 - u \ge 0$, $-\Delta w = -u (1 - u)(1 + u)$'yu sağlar, dolayısıyla sınırlı bir katsayıyla $-\Delta w + u(1 + u) w = 0$'dır. @cor:emx-positive gereğince $U$'da $w > 0$ ya da $w = 0$'dır. Aynı akıl yürütme $1 + u$ için de geçerlidir, çünkü $-u$ da bir çözümdür.
:::

::: answer chk:emx-negative
1. $\mu = \pi^2$ için $w = \sin \pi x$ fonksiyonu $U$'da pozitiftir ve $Lw = 0$'dır. Ama $u = \sin \pi x$, $Lu \le 0$'ı ve uçlarda $u \le 0$'ı sağlar ve içeride $u > 0$'dır.
2. $n = 2$ için $C_2^2 = \frac18$ ve $\gamma = 1$'dir. Demek ki $|U| < 8$, yani $r < \sqrt{8 / \pi} = 1.596$ gerekir. Gerçek sınır $r = \sqrt{5.783} = 2.405$'tir.
3. Burada $k = 1$'dir ve $100 ( e^d - 1 ) < 1$, $d < \ln 1.01 = 0.00995$ verir. Kosinüs $d < \frac{\pi}{10} = 0.314$'e izin verir.
:::

::: answer chk:emx-weak-solutions
1. Evet. $u_+$ fonksiyonu $H^1(U)$'dadır, $\bar U$ üzerinde süreklidir ve $\partial U$ üzerinde $0$'dır. Demek ki @prop:esb-zero-boundary gereğince $H_0^1(U)$'dadır.
2. $c u v_k \ge 0$'da: $v_k > 0$ olan yerde $u > k \ge 0$'dır.
3. Evet. @cor:emx-solvability gereğince $L$, $H_0^1(U)$'yu $H^{-1}(U)$'nun üzerine bire bir ve tersi sınırlı olarak götürür. Bu dönüşümün devriği $L^*$'dir, çünkü formu $a^*(v, u) = a(u, v)$'dir. Demek ki $L^*$'nin de aynı özelliği vardır.
4. $\beta = -B$ ile formül $u(0) = \frac{e^{-B} - 1 + B}{B^2} \approx \frac1B$ verir. Merkeze doğru sürüklenme sınırın soğuğunu içeri getirir.
:::

::: answer chk:emx-bernstein
1. $F = G = 0$ ile sağ taraf $\frac{2n + 16}{R^2} M^2 \to 0$'dır. Demek ki $\nabla u = 0$'dır ve $u$ sabittir. Bu, Liouville teoremidir.
2. @eq:emx-bochner gereğince $\Delta |\nabla u|^2 \ge -2 f'(u) |\nabla u|^2 \ge 0$'dır. $U$'da $L = -\Delta$ ile @thm:emx-weak teoremini kullanın.
3. $\nabla u$ için denklem, $u$ için denklemin türevini almaktan gelir ve $A$'nın türevleri işe karışır.
:::

::: answer chk:emx-moving-planes
1. $0.4 \le x_1 \le 1$ için. $x_1 = 1$'de değer $4 \cdot 0.4 \cdot 0.6 = 0.96$'dır.
2. $\partial \Sigma_\lambda$'nın eğri parçası üzerinde. Orada $u(x) = 0$ ve $u(x^\lambda) > 0$'dır, dolayısıyla $w_\lambda$ negatif değildir ve özdeş olarak sıfır da değildir.
3. $m$, $u$'nun en büyük olduğu bir nokta olsun. $u(2m - x)$ fonksiyonu, $m$'de aynı değer ve aynı $0$ türeviyle, aynı denklemi sağlar. Başlangıç değer problemi için teklik gereğince $u(x) = u(2m - x)$'tir. $m > 0$ ise bir iç noktada $u(2m - 1) = u(1) = 0$'dır ve bu, $u > 0$ ile çelişir. Aynı biçimde $m < 0$ da olanaksızdır, dolayısıyla $m = 0$'dır. Akıl yürütme yalnızca $u'(m) = 0$'ı kullandı. Demek ki $0$, $(-1, 1)$'de $u' = 0$ olan tek noktadır ve $x > 0$ için $u' < 0$'dır.
4. $f(0) < 0$ ise evet. $(-\pi, \pi)$ üzerinde $u = 1 + \cos x$ fonksiyonu $f(s) = s - 1$ için bir çözümdür ve $u'(\pi) = 0$'dır. $f(0) \ge 0$ ise sınırlı $c = -\frac{f(u) - f(0)}{u}$ fonksiyonuyla $-\Delta u + cu = f(0) \ge 0$'dır ve @cor:emx-positive $\varphi'(R) < 0$ verir.
:::

::: answer chk:emx-iteration
1. $f$, $[\frac12, 1]$ üzerinde azalır. Demek ki $u_{k-1} \le u_k$'den $f(u_{k-1}) \le f(u_k)$ sonucunu çıkaramayız.
2. $\underline u = 0$ ve $\bar u = 1$, çünkü $f(0) = 1 \ge 0$, $f(1) = 0$ ve $\partial U$ üzerinde $0 \le 1$'dir. Demek ki $0 \le u \le 1$ olan bir çözüm vardır. $0$ değildir, çünkü $f(0) \ne 0$'dır.
3. Özdeşlik $(\lambda_1 - \mu) \int u \varphi_1 \, dx = |\mu| \int u^2 \varphi_1 \, dx$'e dönüşür. İki taraf da pozitiftir ve bu bir çelişki değildir. $\mu < 0$ iken $u > 1$ için $f(u) = |\mu| u (u - 1) > 0$'dır ve büyük değerler alan çözümler var olabilir.
4. $\mu' > \mu$ için $-u'' = \mu u (1 - u) \le \mu' u (1 - u)$'dur. $1$ üst çözümüyle, $\mu'$ için en az $u$ olan bir çözüm vardır. Demek ki, pozitif çözümün biricik olduğunu bir kez bildiğimizde, daha iyi bir gölde yoğunluk her yerde en az o kadar büyüktür.
:::

::: answer chk:emx-computing
1. Satırlar $16 \cdot (-1, 2, -1, 0, 0)$, $16 \cdot (0, -1, 2, -1, 0)$ ve $16 \cdot (0, 0, -1, 2, -1)$'dir. Köşegenin yanında işaretler doğrudur, toplamlar $0$'dır ve her satırdan, $x = 0$ noktasına ulaşana dek sol komşuya gidilebilir.
2. $h \le \frac{1}{50}$, dolayısıyla en az $50$ aralık. Katmanın genişliği $\frac{1}{100}$'dür ve bu, $h$'den küçüktür. Demek ki ızgaranın onun içinde hiçbir noktası yoktur. $h = \frac1{50}$ için şema son iç noktada $0$ verir ve çözüm orada yaklaşık $e^{-2} = 0.135$'tir. Doğru işaretler doğruluk vermez.
3. Dört köşe. Hiçbir iç noktanın komşusu bir köşe değildir.
:::

## Alıştırmaların çözümleri

::: solution exr:emx-ellipse
$u = s \big( 1 - \frac{x^2}{a^2} - \frac{y^2}{b^2} \big)$ olsun. O zaman $-\Delta u = 2s \big( \frac{1}{a^2} + \frac1{b^2} \big)$'dir, dolayısıyla $s = \frac{a^2 b^2}{2 (a^2 + b^2)}$'dir. @cor:emx-comparison gereğince bu, biricik çözümdür. En büyük değeri merkezdeki $s$'dir. $a \to \infty$ için $\frac{b^2}2$'ye, yani $|y| < b$ şeridi için en büyük değere yakınsar.
:::

::: solution exr:emx-signs
$c$ katsayıları $3$, $-1$, $x_1$, $|x|^2$ ve $u^2$'dir. 1, 4 ve 5'te $c \ge 0$'dır ve $u$ ve $-u$ için @thm:emx-weak $u = 0$ verir. 2 ve 3'te yalnızca $c \ge -1$'dir. Yuvar, aralarındaki uzaklık $2$ olan iki düzlem arasında kalır ve $2 < \pi$'dir. $\gamma = 1$ ve $a_0 = 1$ ile @exr:emx-narrow gereğince yine $u = 0$'dır.
:::

::: solution exr:emx-not-unique
$(0, \pi \sqrt2)^2$ karesinde $\sin \frac{x}{\sqrt2} \, \sin \frac{y}{\sqrt2}$ fonksiyonu sınırda $0$'dır ve $-\Delta u = (\frac12 + \frac12) u$'dur. $\mathbb{R}^3$'te $r = |x|$ ile $u = \frac{\sin r}{r}$ olsun. Radyal bir fonksiyon için $\Delta u = \frac1r (ru)''$'dür, dolayısıyla $-\Delta u = \frac{\sin r}{r} = u$'dur. Fonksiyon $0$'da pürüzsüzdür, çünkü kuvvet serisinde $r$'nin yalnızca çift kuvvetleri vardır. $r = \pi$ için $0$'dır. Demek ki $B_\pi$ yuvarında $u$ ve $0$ fonksiyonları iki çözümdür.
:::

::: solution exr:emx-two-domains
@cor:emx-comparison gereğince $U$'da $u \ge 0$'dır. Demek ki $\partial V$ üzerinde $v = 0 \le u$'dur ve $V$'de iki sağ taraf eşittir. Buradan $V$'de $v \le u$'dur. $r$ yarıçaplı bir diskte çözüm $\frac14 (r^2 - |x|^2)$'dir. $1$ yarıçaplı disk karenin içindedir ve $\sqrt2$ yarıçaplı disk kareyi içerir. Demek ki $\frac14 \le u(0) \le \frac12$'dir. Gerçek değer yaklaşık $0.295$'tir.
:::

::: solution exr:emx-narrow
*Madde 1.* $\kappa = \sqrt{\gamma / a_0}$ ve $w = \cos \big( \kappa (x_1 - \frac d2) \big)$ olsun. Kapalı şeritte $\kappa |x_1 - \frac d2| \le \frac{\kappa d}2 < \frac\pi2$'dir, dolayısıyla $\bar U$ üzerinde $w > 0$'dır. $Lw = (a_{11} \kappa^2 + c) w \ge (a_0 \kappa^2 - \gamma) w = 0$'dır. @prop:emx-supersolution önermesini kullanın.

*Madde 2.* $n = 1$ için $U = (0, \pi / \sqrt\gamma)$ ve $u = \sin \sqrt\gamma x$ olsun. $n \ge 2$ için $\pi / \sqrt\gamma < d' < d$ ile $U = (0, d') \times (0, \ell)^{n-1}$ ve $u = \sin \frac{\pi x_1}{d'} \prod_{j \ge 2} \sin \frac{\pi x_j}{\ell}$ olsun. O zaman $U$'da $u > 0$, $\partial U$ üzerinde $u = 0$ ve $Lu = \big( \frac{\pi^2}{d'^2} + \frac{(n-1) \pi^2}{\ell^2} - \gamma \big) u$'dur. $\frac{\pi^2}{d'^2} < \gamma$ olduğundan bu, büyük $\ell$ için en çok $0$'dır.
:::

::: solution exr:emx-strip
$0 < \kappa < \frac\pi d$, $m = \kappa / \sqrt{n - 1}$ olsun ve şunu alın:
$$ w(x) = \cos \big( \kappa (x_1 - \tfrac d2) \big) \prod_{j = 2}^n \cosh (m x_j) . $$
O zaman $\Delta w = ( -\kappa^2 + (n - 1) m^2 ) w = 0$'dır. Kosinüs $\bar S$'de en az $\delta = \cos \frac{\kappa d}2 > 0$'dır, dolayısıyla $w \ge \delta \cosh (m \max_{j \ge 2} |x_j|)$'dir. $u \le M$ ve $\varepsilon > 0$ olsun. $\varepsilon \delta \cosh (m \rho) \ge M$ olan bir $\rho$ seçin. $S \cap \{ |x_j| < \rho, \ j \ge 2 \}$ kutusunda $u - \varepsilon w$ fonksiyonu $-\Delta (u - \varepsilon w) \le 0$'ı sağlar ve sınırda en çok $0$'dır. Demek ki kutuda $u \le \varepsilon w$'dir. Bu, bütün büyük $\rho$ için geçerlidir, dolayısıyla $S$'de $u \le \varepsilon w$'dir. Her noktada $\varepsilon \to 0$ alın.

$\sin \frac{\pi x_1}d \, \cosh \frac{\pi x_2}d$ fonksiyonu harmoniktir, $S$'de pozitiftir ve $\partial S$ üzerinde $0$'dır. Sınırlı değildir.
:::

::: solution exr:emx-corner
*Madde 1.* $0 < \theta < \frac\pi2$ olmak üzere $\nu = -(\cos \theta, \sin \theta)$ için oran $\frac{0 - u(-t\nu)}{t} = t \cos \theta \sin \theta \to 0$'dır.

*Madde 2.* $\alpha = \frac\pi\omega$ olsun. $u = -r^\alpha \sin \alpha \theta$ fonksiyonu dilimde harmonik ve negatiftir, kenarları üzerinde $0$'dır. Oran $t^{\alpha - 1} \sin \alpha \theta$'dır. $\alpha > 1$ için $0$'a, $\alpha = 1$ için $\sin \theta > 0$'a yakınsar, $\alpha < 1$ için $\infty$'a ıraksar. Demek ki limit ancak ve ancak $\omega \ge \pi$ ise pozitiftir. Bunlar $0$'da bir iç yuvarı olan dilimlerdir.
:::

::: solution exr:emx-cubic
İki $u, v$ çözümü için $w = u - v$ farkı
$$ -\Delta w + (u^2 + uv + v^2) w = 0 , \qquad u^2 + uv + v^2 \ge 0 , $$
denklemini sağlar ve $\partial U$ üzerinde $w = 0$'dır. @thm:emx-weak gereğince $w = 0$'dır. Teorem $c$'nin sınırlı olmasını istemez.

$C$, sınırın sağ tarafındaki sabit olsun. O zaman $-\Delta C + C^3 = C^3 \ge f$ ve $C \ge g$'dir. $w = u - C$ için $-\Delta w + (u^2 + uC + C^2) w = f - C^3 \le 0$ ve $\partial U$ üzerinde $w \le 0$ elde ederiz. Demek ki $u \le C$'dir. $-u$ için aynı akıl yürütme $u \ge -C$ verir.

$u^3$ terimi her noktada ısıyı uzaklaştırır ve $u = f^{1/3}$ olduğunda $f$ ile aynı büyüklüktedir. Demek ki dengenin duvarlara ihtiyacı yoktur.
:::

::: solution exr:emx-large-drift
*Madde 1.* $a_0 = 1$ ve $k = 2\beta$ ile @eq:emx-exponential gereğince $L e^{k x_1} \le -k (k - \beta) e^{k x_1} = -2 \beta^2 e^{2 \beta x_1} \le -2 \beta^2 e^{-2 \beta R}$'dir. Demek ki $z = \frac{e^{2 \beta R}}{2 \beta^2} ( e^{2 \beta R} - e^{2 \beta x_1} )$, $Lz \ge 1$'i sağlar ve $\bar U$ üzerinde $z \ge 0$'dır. Karşılaştırma $|u| \le z \le \frac{e^{2\beta R}}{2 \beta^2} ( e^{2 \beta R} - e^{-2 \beta R} )$ verir ve bu, istenen sınırdır.

*Madde 2.* $z = \frac{x_1 + R}{\beta_1}$ olsun. O zaman $Lz = \frac{b_1}{\beta_1} \ge 1$ ve $z \ge 0$'dır, dolayısıyla $|u| \le z \le \frac{2R}{\beta_1}$'dir. Tek bir yönde esen bir rüzgâr ısıyı dışarı taşır ve daha güçlü bir rüzgâr $u$'yu küçültür. @ex:emx-outward örneğinde sürüklenme iki yanda da merkezden uzağa yönelir. Orada yalnızca duvarların soğuğunu uzak tutar.
:::

::: solution exr:emx-touching
*Madde 1.* $L_+ = L + c_-$ olsun. Son katsayısı $c + c_- = c_+ \ge 0$'dır ve $L_+ u = Lu + c_- u \ge 0$'dır. Demek ki $L_+ (-u) \le 0$'dır ve $-u$'nun $x_1$'de $M = 0$ maksimumu vardır. $c \ge 0$ ve $M \ge 0$ için teorem $u = 0$ verir.

*Madde 2.* $w = v - u \ge 0$ olsun. $(u, \nabla u)$'dan $(v, \nabla v)$'ye giden doğru parçası boyunca kalkülüsün temel teoremi şunu verir:
$$ f(x, v, \nabla v) - f(x, u, \nabla u) = -c \, w - b \cdot \nabla w , $$
burada $c$ ve $b$, $-\partial_s f$ ve $-\nabla_p f$'nin doğru parçası üzerindeki integralleridir. $U$'da süreklidirler. Demek ki $-\Delta w + b \cdot \nabla w + cw = 0$'dır. $w(x_1) = 0$ olduğunu varsayın ve $x_2 \in U$ olsun. $x_1$ ve $x_2$'yi $U$'da bir eğriyle birleştirin. Eğrinin küçük bir $V \Subset U$ komşuluğu açık ve bağlantılıdır ve $b$ ve $c$, $V$'de sınırlıdır. 1. madde gereğince $V$'de $w = 0$'dır, dolayısıyla $w(x_2) = 0$'dır.

*Madde 3.* $u = v$ ve $u \le v$ olan bir noktada $u' = v'$ de olur. Demek ki $u$ ve $v$ aynı başlangıç değer problemini çözer ve Picard ve Lindelöf teoremi $u = v$ verir. Yalnızca bir noktada $u = v$ ve $u' = v'$ olmasını gerektirir, $u \le v$ sırasını gerektirmez. $n \ge 2$ için bu yanlıştır: $x_1 x_2$ ve $0$ harmonik fonksiyonlarının $0$'daki değerleri ve gradyanları aynıdır.
:::

::: solution exr:emx-convex-direction
$\bar \lambda = \sup_U x_1$ ve $0 < \lambda < \bar \lambda$ için $\Sigma_\lambda = U \cap \{ x_1 > \lambda \}$ olsun. $e_1$ yönündeki, $U$ ile kesişen bir doğru, dışbükeylik ve simetri gereğince, $U$'yu bir $(-\ell, \ell)$ aralığında keser. $\lambda < x_1 < \ell$ ise $-\ell < 2\lambda - x_1 < \ell$'dir. Demek ki $x \in \Sigma_\lambda$ için $x^\lambda \in U$'dur ve $x \in \bar \Sigma_\lambda$ için $x^\lambda \in \bar U$'dur. $w_\lambda$ için denklem öncekiyle aynıdır.

*Sınır değerleri.* Düzlem üzerinde $w_\lambda = 0$'dır. $x_1 > \lambda$ olan bir $x \in \partial \Sigma_\lambda$ noktası $\partial U$'dadır, dolayısıyla $u(x) = 0$ ve $w_\lambda(x) = u(x^\lambda) \ge 0$'dır. Bu, 2. adım için yeterlidir.

*Her bileşen.* $V$, $\Sigma_\lambda$'nın bir bileşeni olsun ve $w_\lambda \ge 0$ olduğunu varsayın. $x \in V$ alın ve onu $e_1$ yönünde, aralığının $y_1 = \ell$ olan $y$ ucuna götürün. Yol $y$'ye kadar $V$'de kalır. $-\ell < 2\lambda - \ell < \ell$ olduğundan $y^\lambda$ görüntüsü $U$'dadır ve $w_\lambda(y) = u(y^\lambda) > 0$'dır. Demek ki $w_\lambda$, $V$'de $0$ değildir ve @cor:emx-positive $V$'de $w_\lambda > 0$ verir. Düzlemin bir $x_0 \in U$ noktası, tek bir bileşende kalan küçük bir yarım yuvarın sınır noktasıdır. Bu yarım yuvar $x_0$'da bir iç yuvar içerir ve önceki gibi $\partial_1 u(x_0) < 0$'dır.

*Hareketli düzlem.* 2 ve 3 numaralı adımlar yalnızca $\Sigma_\lambda$'nın hacmini, bir kompakt $K$ kümesini ve $u$'nun $\bar U$ üzerindeki düzgün sürekliliğini kullanır. Değişmezler. Sonunda her $\lambda \in (0, \bar \lambda)$ için $w_\lambda \ge 0$'dır. Demek ki $x_1 > 0$ için $\partial_1 u < 0$'dır ve $\lambda \to 0$, $x_1 > 0$ için $u(-x_1, x') \ge u(x)$ verir. $u(-x_1, x')$ fonksiyonu aynı varsayımları sağlar ve dolayısıyla eşitlik geçerlidir. Bütün yönlerle yapılan 4. adım burada olanaklı değildir.
:::

::: solution exr:emx-serrin
$\lambda = \lambda^*$, $\Sigma = \Sigma_\lambda$ ve $T = \{ x_1 = \lambda \}$ yazın.

*Madde 1.* Süreklilik gereğince $\bar \Sigma' \subset \bar U$'dur, dolayısıyla $w$, $\bar \Sigma$ üzerinde tanımlıdır. Harmoniktir, çünkü $x$'te ve $x^\lambda$'da $\Delta u = -1$'dir. @cor:emx-comparison gereğince $u \ge 0$'dır ve @cor:emx-positive gereğince $U$'da $u > 0$'dır. $T$ üzerinde $w = 0$'dır ve $\partial \Sigma$'nın geri kalanında $w = u(x^\lambda) \ge 0$'dır. Demek ki $w \ge 0$'dır ve @cor:emx-positive her bileşende iki seçeneği verir.

*Madde 2.* $p \in \partial \Sigma \cap \partial U$, $p_1 > \lambda$ ve $p^\lambda \in \partial U$ ile verilsin. $p$'nin yakınında kapak, $C^2$ sınıfından bir yüzeyin bir yanındadır, dolayısıyla $p$ tek bir $V$ bileşeninin sınır noktasıdır ve $V$'de bir iç yuvarı vardır. $w(p) = 0$'dır. $p^\lambda$'nın yakınında $\Sigma'$ kümesi $U$'dadır ve $\partial U$'ya değer, dolayısıyla iki sınırın oradaki normali aynıdır. Buradan $u(x^\lambda)$'nın $p$'deki dışa doğru normal türevi $\partial_\nu u (p^\lambda) = -\kappa$'dır, $u$'nun $p$'deki dışa doğru normal türevi de $-\kappa$'dır. Demek ki $\partial_\nu w(p) = 0$'dır. $V$'de $w > 0$ ise bu, @cor:emx-positive ile çelişir. Demek ki $V$'de $w = 0$'dır.

*Madde 3, türevler.* $0$'ın yakınında $\partial U$ üzerinde $u$'nun gradyanı $\kappa$ çarpı içe doğru normaldir, dolayısıyla
$$ \partial_n u = \frac{\kappa}{\sqrt{1 + |\nabla \psi|^2}} , \qquad \partial_i u = -\frac{\kappa \, \partial_i \psi}{\sqrt{1 + |\nabla \psi|^2}} \quad (i < n) \qquad \text{şu noktada: } (x', \psi(x')) . $$
$\nabla \psi = 0$ olan $x' = 0$'da, $j < n$ için $x_j$ boyunca türev alırız. Bu, $\partial_{nj} u(0) = 0$ ve $\partial_{ij} u(0) = -\kappa \, \partial_{ij} \psi(0)$ verir. $w(x) = u(-x_1, x_2, \dots) - u(x)$ fonksiyonu $x_1$'e göre tek fonksiyondur. Demek ki $0$'da yalnızca $\partial_1 w = -2 \partial_1 u = 0$ türevi ve $j \ge 2$ olan $\partial_{1j} w = -2 \partial_{1j} u$ türevleri $0$'dan farklı olabilir. $j = n$ için sonuncusu $0$'dır. $2 \le j < n$ için $2 \kappa \, \partial_{1j} \psi(0)$'dır. Kapağın görüntüsü $U$'dadır, dolayısıyla küçük $x_1 > 0$ için $\psi(x_1, x_2, \dots) - \psi(-x_1, x_2, \dots) \ge 0$'dır. Taylor formülü gereğince sol taraf $2 x_1 \sum_{j = 2}^{n - 1} \partial_{1j} \psi(0) \, x_j + o(|x'|^2)$'dir. $x_j$'lerin iki işareti de olabilir, dolayısıyla $\partial_{1j} \psi(0) = 0$'dır. Buradan $w(x) = o(|x|^2)$'dir.

*Madde 3, karşılaştırma.* $0$'daki $V$ bileşeninde $w > 0$ olsun. Küçük $r$ için $y = r e_n$ ile $B_r(y)$ yuvarı $U$'dadır ve $\partial U$'ya yalnızca $0$'da değer ve $x_1 > 0$ olan yarısı $V$'dedir. $D$, $x_1 > 0$, $\frac r2 < |x - y| < r$ yarım halkası ve $h = x_1 \big( e^{-k|x-y|^2} - e^{-kr^2} \big)$ olsun. $y_1 = 0$ olduğundan büyük $k$ için
$$ \Delta h = x_1 e^{-k|x - y|^2} \big( 4k^2 |x - y|^2 - 2kn - 4k \big) > 0 \quad \text{şurada: } D $$
elde ederiz. $|x - y| = \frac r2$, $x_1 \ge 0$ yarım küresi üzerinde bir $\delta > 0$ için $w \ge \delta x_1$'dir: $x_1 = 0$ olan, $U$'daki noktalarda $\partial_1 w$ türevi @cor:emx-positive gereğince pozitiftir ve başka yerlerde $w > 0$'dır. Demek ki küçük $\varepsilon > 0$ için orada $w \ge \varepsilon h$'dir. $\partial D$'nin geri kalanında $h = 0 \le w$'dir. Karşılaştırma gereğince $D$'de $w \ge \varepsilon h$'dir. $x = (t, 0, \dots, 0, t)$'de $|x - y|^2 = r^2 - 2rt + 2t^2$'dir, dolayısıyla küçük $t > 0$ için $h(x) = t e^{-kr^2} ( e^{2krt - 2kt^2} - 1 ) \ge k r e^{-kr^2} t^2$'dir. Bu, $w = o(|x|^2)$ ile çelişir. Demek ki $V$'de $w = 0$'dır.

*Madde 4.* Şimdi kapağın bir $V$ bileşeninde $w = 0$'dır. $\partial V$'nin $T$ dışındaki parçası üzerinde $u(x^\lambda) = u(x) = 0$'dır, dolayısıyla $x^\lambda \in \partial U$'dur. $V'$, $V$'nin görüntüsü ve $W = V \cup V' \cup (U \cap T \cap \partial V)$ olsun. Bu küme açıktır: $U \cap T \cap \partial V$'nin bir noktasının çevresindeki küçük bir yuvarın bir yarısı $V$'de, öteki yarısı $V'$'dedir. $W$'nin sınır noktaları $\partial U$'dadır, dolayısıyla $W$, $U$'da kapalıdır da. $U$ bağlantılı olduğundan $W = U$'dur ve $U$, $T$'ye göre simetriktir.

$e_1$ yönü keyfîydi. Demek ki her $e$ yönü için $U$ kümesi $e$'ye ortogonal bir düzleme göre simetriktir. Bu düzlem, $U$'nun $0$ dediğimiz kütle merkezini içerir. Demek ki $U$, $0$'dan geçen düzlemlerdeki bütün yansımalar altında değişmez ve bunlar, $0$ çevresindeki bir kürenin her noktasını öteki her noktaya götürür. $U$ açık ve bağlantılı olduğundan bir $B_R$ yuvarı ya da bir $\{ \rho < |x| < R \}$ halkasıdır. Bir halkada kapağın görüntüsü, düzlem $0$'a gelmeden önce, yani $2\lambda - R < \rho$ için, $U$'dan çıkardı. O zaman $\lambda^* > 0$ olurdu ve simetri düzlemi $0$'ı içermezdi. Demek ki $U$ bir yuvardır.
:::

::: solution exr:emx-logistic-unique
*Madde 1.* @prop:emx-logistic gereğince böyle her çözüm $0 < u < 1$'i sağlar. Demek ki $0$ alt çözümü ile $1$ üst çözümü arasındadır ve $v = u_{\max}$ için $u \le v$'dir. $u$'nun denklemini $v$ ile, $v$'nin denklemini $u$ ile test ederiz. Sol taraflar eşittir, dolayısıyla
$$ 0 = \mu \int_U \big( u (1 - u) v - v (1 - v) u \big) \, dx = \mu \int_U u v (v - u) \, dx . $$
İntegrant negatif değildir ve $uv > 0$'dır. Demek ki $u = v$'dir.

*Madde 2.* @eq:emx-logistic-test eşitliğinden $\int u^2 \varphi_1 = \big( 1 - \frac{\lambda_1}\mu \big) \int u \varphi_1$'dir. Cauchy-Schwarz eşitsizliği gereğince $\big( \int u \varphi_1 \big)^2 \le \int u^2 \varphi_1 \int \varphi_1$'dir. $\int u \varphi_1 > 0$ ile böleriz. $\mu \to \lambda_1$ için $u_\mu$'nün ağırlıklı ortalaması $0$'a yakınsar: popülasyon bir sıçramayla değil, sürekli olarak yok olur.
:::

::: solution exr:emx-cube
$Q' = Q \cap \{ x_n > 0 \}$ olsun ve $z$ karşılaştırma fonksiyonu olsun. $|\varphi| \le M$, $|\Delta \varphi| \le F$ ve $x_n = 0$ için $\varphi = 0$'dır. Ayrıca
$$ -\Delta z = -\frac{M}{d^2} \big( 2 (n - 1) - 2 (n - 1) \big) + F = F . $$
$Q'$'nün sınırında: $0 \le x_n \le d$ için $x_n ( nd - (n - 1) x_n ) \ge 0$ ve $x_n (d - x_n) \ge 0$'dır, dolayısıyla $z \ge 0$'dır. $i < n$ ile $|x_i| = d$ için $z \ge M$'dir. $x_n = d$ için parantez en az $d^2$'dir, dolayısıyla $z \ge M$'dir. Buradan $\partial Q'$ üzerinde ve @cor:emx-comparison gereğince $Q'$'de $|\varphi| \le z$'dir. ($u$, $\bar Q$ üzerinde sürekli değilse daha küçük bir küp kullanın ve onu büyütün.) $x' = 0$ ve $x_n \to 0$ için
$$ |\partial_n u(0)| = \lim \frac{|\varphi(0, x_n)|}{x_n} \le \lim \Big( \frac{M}{d^2} \big( nd - (n - 1) x_n \big) + \frac F2 (d - x_n) \Big) = \frac nd M + \frac d2 F . $$
:::

::: solution exr:emx-gidas
*Madde 1.* $\lambda_0 = \frac{\rho + R}2$ ve $\lambda_0 \le \lambda < R$ olsun. $\Sigma_\lambda = \{ |x| < R, x_1 > \lambda \}$ kapağının bir $x$ noktası için $x^\lambda_1 = 2\lambda - x_1 > 2 \lambda_0 - R = \rho$'dur, dolayısıyla $|x^\lambda| > \rho$'dur. Bir yuvardaki gibi $|x^\lambda| < |x| < R$'dir. Demek ki kapak ve görüntüsü $A$'dadır. Eğri parça üzerinde, $\lambda = \lambda_0$ ise $x = R e_1$ noktası dışında, $u(x) = 0$ ve $x^\lambda \in A$'dır. Demek ki $\partial \Sigma_\lambda$ üzerinde $w_\lambda \ge 0$'dır ve özdeş olarak $0$ değildir. İspatın 1-3 adımları her $\lambda > \lambda_0$ için işler ve süreklilik gereğince $w_{\lambda_0} \ge 0$'dır. 1\. adımdaki iddia, $\lambda_0 \le \lambda < R$ için, $A$'nın $x_1 = \lambda$ olan noktalarında $\partial_1 u < 0$ verir. $x = r e_1$'de bu, radyal türevdir ve her yön $e_1$ olabilir.

Demek ki maksimumda $|x| < \frac{\rho + R}2$'dir. @fig:emx-annulus şeklinin (b) parçasında maksimum için $1 < |x| < \frac32$'dir.

*Madde 2.* $\lambda > 0$ ile $x \in \Sigma_\lambda$ için $|x^\lambda| < |x|$'tir, dolayısıyla $f(|x^\lambda|, s) \ge f(|x|, s)$'dir. Buradan $|c_\lambda| \le \gamma$ ile
$$ -\Delta w_\lambda = f(|x^\lambda|, u(x^\lambda)) - f(|x|, u(x)) \ge f(|x|, u(x^\lambda)) - f(|x|, u(x)) = -c_\lambda w_\lambda $$
olur. Demek ki $-\Delta w_\lambda + c_\lambda w_\lambda \ge 0$'dır. Küçük hacim ilkesi ve @cor:emx-positive yalnızca bu eşitsizliği gerektirir. Sınır değerleri ve 2-4 adımları olduğu gibi kalır.
:::

::: solution exr:emx-sliding
*Madde 1.* $D_\tau = (-a, a - \tau) \times \omega$ olsun. $D_\tau$'da, $\gamma$, $f$'nin Lipschitz sabiti olmak üzere $|c_\tau| \le \gamma$ ile, $-\Delta w_\tau + c_\tau w_\tau = 0$'dır. Şimdi sınır. $x_1 = -a$ ve $y \in \omega$ için $w_\tau = u(-a + \tau, y) + 1 > 0$'dır. $x_1 = a - \tau$ için $w_\tau = 1 - v(a - \tau, y) \ge 0$'dır. $y \in \partial \omega$ için iki fonksiyonun artan sınır değerleri aynıdır, dolayısıyla $w_\tau \ge 0$'dır. $w_\tau$ fonksiyonu $\bar D_\tau$ üzerinde $C^2$ sınıfındandır.

$2a$'ya yakın $\tau$ için $D_\tau$'nun hacmi küçüktür ve @prop:emx-small-volume $w_\tau \ge 0$ verir. $\tau^*$, her $\sigma \in [\tau, 2a)$ için $w_\sigma \ge 0$ olan bütün $\tau$ sayılarının infimumu olsun ve $\tau^* > 0$ olduğunu varsayın. Süreklilik gereğince $w_{\tau^*} \ge 0$'dır. $x_1 = -a$'nın yakınında $0$ değildir ve $D_{\tau^*}$ bağlantılıdır. Demek ki @cor:emx-positive gereğince $w_{\tau^*} > 0$'dır. Geri kalanın hacmi, izin verilen hacmin yarısından küçük olacak biçimde bir kompakt $K \subset D_{\tau^*}$ seçin. $\tau^*$'a yakın $\tau < \tau^*$ için $K$ üzerinde $w_\tau > 0$'dır ve $|D_\tau \setminus K|$ izin verilen hacimden küçüktür. $D_\tau \setminus K$'nin sınırında $w_\tau \ge 0$'dır. Demek ki $D_\tau$'da $w_\tau \ge 0$'dır. Bu, $\tau^*$'ın seçimiyle çelişir ve $\tau^* = 0$'dır.

*Madde 2.* $\tau \to 0$ için 1. madde $u \ge v$ verir. $u$ ve $v$ yer değiştirince $v \ge u$ olur. Demek ki $u = v$'dir. O zaman $w_\tau = u(x + \tau e_1) - u(x) \ge 0$'dır ve yukarıdaki akıl yürütme gereğince her $\tau > 0$ için $D_\tau$'da pozitiftir. Demek ki $u$, $x_1$'e göre kesin artar.
:::

::: solution exr:emx-first-mu
$100$ aralıkla program $(0, 1)$ üzerinde $9.88$ verir. Izgara için $\lambda_1 = 40000 \sin^2 \frac{\pi}{200} = 9.869$, aralık için $\pi^2 = 9.870$'tir. $20 \times 20$ kareyle $19.72$ verir. Izgara için $\lambda_1 = 3200 \sin^2 \frac{\pi}{40} = 19.698$, kare için $2 \pi^2 = 19.739$'dur.

İkiye bölme yönteminin doğruluğu $0.01$'dir. $\lambda_1$'den biraz büyük $\mu$ için çözüm $s \varphi_1$'e yakındır ve @eq:emx-logistic-test $s = \big( 1 - \frac{\lambda_1}\mu \big) \int \varphi_1^2 / \int \varphi_1^3$ verir. $\varphi_1 = \sin \pi x$ için integrallerin oranı $\frac{3\pi}8 = 1.178$'dir. Demek ki $\mu - \lambda_1 < 0.0084$ ise $s < 0.001$'dir. Kare üzerinde oran $1.178^2 = 1.388$'dir ve sayı $0.014$'tür. Yanıt bu miktarlarda fazla büyüktür. $\lambda_1$'in yakınında yineleme yavaştır da, çünkü her adım yineleme terimlerini $1$'e yakın bir çarpanla değiştirir.
:::

::: solution exr:emx-lean-maximum
Bir yerel maksimumda $u' = 0$'dır. $u'' > 0$ olduğundan nokta aynı zamanda bir yerel minimumdur. Demek ki $u$ noktanın yakınında sabittir ve orada $u'' = 0$'dır.

```lean
import Mathlib

theorem no_local_max (u : ℝ → ℝ) (hu : ContDiffOn ℝ 2 u (Set.Ioo 0 1))
    (h : ∀ x ∈ Set.Ioo (0 : ℝ) 1, -deriv (deriv u) x < 0) :
    ∀ x ∈ Set.Ioo (0 : ℝ) 1, ¬ IsLocalMax u x := by
  intro x hx hmax
  have hc : ContinuousAt u x := hu.continuousOn.continuousAt (isOpen_Ioo.mem_nhds hx)
  have hpos : 0 < deriv (deriv u) x := by linarith [h x hx]
  have hmin := isLocalMin_of_deriv_deriv_pos hpos hmax.deriv_eq_zero hc
  have heq : u =ᶠ[nhds x] fun _ => u x := by
    filter_upwards [hmax, hmin] with y h1 h2 using le_antisymm h1 h2
  have h0 : deriv (deriv u) x = 0 := by
    rw [heq.deriv.deriv_eq]
    simp
  linarith
```
:::
