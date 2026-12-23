---
title: "Çözümler"
source: content/G8-riemannian-geometry/01-riemannian-metrics/solutions.md
source_hash: "145eeb43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rmet-opening
1. Hız $1$'dir, dolayısıyla uzunluk $2\pi$'dir.
2. Düzdür: $(\theta, z)$ koordinatlarında metriği $d\theta^2 + dz^2$'dir. Sınırlı değildir, dolayısıyla orijine en uzak bir noktası yoktur.
:::

::: answer chk:rmet-frames
1. $(dx + x \, dy)^2 + dy^2$'dir. Demek ki $\omega^1 = dx + x \, dy$, $\omega^2 = dy$ bir ortonormal koçatıdır ve çatısı $E_1 = \partial_x$, $E_2 = \partial_y - x \, \partial_x$'tir.
2. $\nabla x = e^{-2x} \partial_x$'tir, dolayısıyla $|\nabla x| = e^{x} e^{-2x} = e^{-x}$'tir.
:::

::: answer chk:rmet-warped
1. Evet. $\tanh$ fonksiyonu tek fonksiyondur ve pürüzsüzdür, $0$'daki türevi de $1$'dir.
2. Hayır. $r > 0$ için fonksiyon $r + r^2$'dir. Tek fonksiyon olan bir genişleme $r < 0$ için $r - r^2$ olurdu ve onun ikinci türevi $0$'da $-2$'den $2$'ye sıçrar.
3. $2\pi \sin \frac{\pi}{6} = \pi$.
:::

::: answer chk:rmet-submersions
1. $\partial_t$'nin yatay yükseltmesi, karesi $\frac12$ olan $(\frac12, \frac12)$'dir. Demek ki $c = \frac12$'dir.
2. $2\pi$, çünkü bunlar birim kürenin büyük çemberleridir.
3. Hayır. $\partial_x$'in $(x, y)$'ye yatay yükseltmesi, uzunluğu $\frac1y$ olan $\partial_x$'tir ve bu uzunluk lif boyunca değişir.
:::

::: answer chk:rmet-quotients
1. Evet, iki kafes eşittir, çünkü $(1, 2) = (1, 0) + (0, 2)$'dir.
2. $(1, 1), (1, -1)$ tabanı indirgenmiştir; sayıları $2, 0, 2$'dir. Kenarı $\sqrt2$ olan bir kare simittir.
:::

::: answer chk:rmet-hyperbolic
1. $\tanh \frac12 = 0.4621$ ile $(\tanh \frac12, 0, \dots, 0)$.
2. $\kappa(0) = -e + 2e = e$.
3. $\int_1^5 \frac{dy}{y} = \ln 5$.
:::

::: answer chk:rmet-symmetry
1. Evet. Birinci çarpanda bir dönme, ikincide bir öteleme kullanın.
2. Orada her $h$ için $R_h = L_h$'dir.
3. $\cosh d = 2$'dir, dolayısıyla $d = \operatorname{arcosh} 2 = 1.3170$'tir.
:::

::: answer chk:rmet-volume
1. $\frac12 \, \mathrm{vol}(S^3) = \pi^2$.
2. $2\pi \int_0^R \sinh r \, dr = 2\pi(\cosh R - 1)$.
3. $\int_0^1 \int_1^\infty \frac{dy}{y^2} \, dx = 1$.
:::

::: answer chk:rmet-computing
1. $16$ tane vardır: $m = 1$ için olan $8$ adım ve $(\pm 1, \pm 2)$, $(\pm 2, \pm 1)$ olan $8$ adım.
2. Çizgedeki bir yol bir çokgen çizgidir, yani $p$'den $q$'ya giden parçalı pürüzsüz bir eğridir; uzaklık ise böyle bütün eğrilerin uzunluklarının infimumudur.
:::

## Alıştırmalar

::: solution exr:rmet-sphere-matrix
Parametrelemenin $\theta$ ve $\varphi$'ye göre türevleri birbirine diktir ve uzunlukları $1$ ve $\sin\theta$'dır. Demek ki $(g_{ij}) = \begin{pmatrix} 1 & 0 \\ 0 & \sin^2\theta \end{pmatrix}$'dır.

$\rho = \cot\frac{\theta}{2}$ olsun. O zaman $1 + \rho^2 = \sin^{-2}\frac{\theta}{2}$ ve $d\rho = -\frac12 \sin^{-2}\frac{\theta}{2} \, d\theta$'dır, dolayısıyla $d\theta = -\frac{2 \, d\rho}{1 + \rho^2}$'dir. Ayrıca $\sin\theta = 2\sin\frac{\theta}{2}\cos\frac{\theta}{2} = \frac{2\rho}{1 + \rho^2}$'dir. Bu nedenle
$$ g = d\theta^2 + \sin^2\theta \, d\varphi^2 = \frac{4}{(1 + \rho^2)^2} \big( d\rho^2 + \rho^2 d\varphi^2 \big) = \frac{4(du^2 + dv^2)}{(1 + u^2 + v^2)^2} , $$
ve matris, birim matrisin $\frac{4}{(1 + u^2 + v^2)^2}$ katıdır.
:::

::: solution exr:rmet-three-circles
$dr^2 + f(r)^2 d\theta^2$'de $r = 1$ çemberinin uzunluğu $2\pi f(1)$'dir. Bu, $S^2$'de $2\pi\sin 1 = 5.2871$, $\mathbb{R}^2$'de $2\pi = 6.2832$ ve $\mathbb{H}^2$'de $2\pi\sinh 1 = 7.3840$'tır.
:::

::: solution exr:rmet-saddle
Türevler $(1, 0, y)$ ve $(0, 1, x)$'tir. Demek ki $g_{11} = 1 + y^2$, $g_{12} = xy$, $g_{22} = 1 + x^2$'dir. Determinant $(1 + y^2)(1 + x^2) - x^2y^2 = 1 + x^2 + y^2$, yoğunluk ise $\sqrt{1 + x^2 + y^2}$'dir.
:::

::: solution exr:rmet-double-sine
$f(r) = \sin 2r$ fonksiyonu tek fonksiyondur, ama $f'(0) = 2$'dir. @prop:rmet-rotational gereğince metrik $r = 0$'da pürüzsüz değildir. $0$'ın yakınında $f(r)$, $2r$'ye yakındır. Demek ki metrik, @ex:rmet-cone örneğinin $a = 2$ olan, toplam açısı $4\pi$ olan konisine benzer: bir yarı doğru boyunca kesilip çapraz yapıştırılmış iki düzlem.
:::

::: solution exr:rmet-inversion
@eq:rmet-inversion eşitliğindeki gibi $d\iota_x v = \frac{1}{|x|^2} \big( v - 2\frac{x \cdot v}{|x|^2} x \big)$'tir ve parantezin içi $v$'nin bir yansımasıdır. Demek ki $|d\iota_x v| = |x|^{-2} |v|$'dir ve iddia budur. $e^{2u} = |x|^{-2}$, yani $u = -\ln|x|$ ile
$$ \iota^*(e^{2u}\bar{g}) = |\iota(x)|^{-2} \, \iota^*\bar{g} = |x|^2 |x|^{-4} \bar{g} = |x|^{-2} \bar{g} = e^{2u}\bar{g} . $$
Kutupsal koordinatlarda, $t = \ln r$ ile bu metrik $dt^2 + ds^2$'dir, yani bir silindirdir ve $\iota$, $t \mapsto -t$'dir.
:::

::: solution exr:rmet-ball-volume
@eq:rmet-hyperbolic-polar ve @eq:rmet-warped-volume gereğince hacim $4\pi \int_0^r \sinh^2 t \, dt$'dir. $\sinh^2 t = \frac12(\cosh 2t - 1)$ olduğundan bu, $4\pi \big( \frac14 \sinh 2r - \frac12 r \big) = \pi(\sinh 2r - 2r)$'dir. Taylor formülüne göre $\frac43\pi r^3 + \frac{4}{15}\pi r^5 + \dots$'dır, dolayısıyla küçük $r$ için Öklid yuvarının $\frac43\pi r^3$ hacminden biraz büyüktür. $r = 2$ için $73.167$'dir, Öklid yuvarınınki ise $33.510$'dur.
:::

::: solution exr:rmet-lens-volume
$S^3 \to L(p, q)$ dönüşümü bir yerel izometri ve $p$ yapraklı bir örtüdür, dolayısıyla $2\pi^2 = \mathrm{vol}(S^3) = p \, \mathrm{vol}(L(p, q))$'dur. Bir izometri hacmi korur (@prop:rmet-density). Demek ki izometrik mercek uzaylarının $p$'si aynıdır.
:::

::: solution exr:rmet-product-composition
1. $(x_1, x_2)$'deki düşey uzay iki düşey uzayın toplamıdır, dolayısıyla yatay uzay iki yatay uzayın toplamıdır. $d\pi_1 \oplus d\pi_2$ diferansiyeli her toplanan üzerinde iç çarpımı korur ve toplananlar birbirine diktir.
2. $p \in M$ olsun. $d(\rho \circ \pi)_p$'nin çekirdeği, $d\pi_p v \in \ker d\rho$ olan $v$'lerden oluşur. $\ker d\pi_p$'yi içerir. Demek ki $\rho \circ \pi$ için yatay olan bir $v$ vektörü $\pi$ için de yataydır. $p$'ye yatay yükseltmesi $\bar{w}$ olan bir $w \in \ker d\rho$ için $\bar{w}$, $d(\rho \circ \pi)_p$'nin çekirdeğindedir, dolayısıyla $\langle d\pi_p v, w \rangle = \langle v, \bar{w} \rangle = 0$'dır. Demek ki $d\pi_p v$, $\rho$ için yataydır. Bu nedenle $|d\rho \, d\pi_p v| = |d\pi_p v| = |v|$'dir.
:::

::: solution exr:rmet-hopf-volume
$\chi, \alpha, \beta$'ya göre türevler birbirine diktir ve uzunlukları $1$, $\cos\chi$, $\sin\chi$'dir. Demek ki $g = d\chi^2 + \cos^2\chi \, d\alpha^2 + \sin^2\chi \, d\beta^2$'dir ve
$$ \mathrm{vol}(S^3) = \int_0^{2\pi} \! \int_0^{2\pi} \! \int_0^{\pi/2} \cos\chi \sin\chi \, d\chi \, d\alpha \, d\beta = 4\pi^2 \cdot \tfrac12 = 2\pi^2 . $$
Lifler, $\alpha$ ile $\beta$'nın aynı hızla büyüdüğü eğrilerdir, dolayısıyla $T = \partial_\alpha + \partial_\beta$ düşeydir ve $|T| = 1$'dir. $\partial_\alpha$'nın yatay bileşeni, karesi $\sin^4\chi\cos^2\chi + \cos^4\chi\sin^2\chi = \sin^2\chi\cos^2\chi$ olan $\partial_\alpha - \cos^2\chi \, T = \sin^2\chi \, \partial_\alpha - \cos^2\chi \, \partial_\beta$'dır. Bu, $\delta = \alpha - \beta$ olmak üzere $\partial_\delta$'nın yatay yükseltmesidir. Demek ki $\mathbb{C}P^1$'in metriği $d\chi^2 + \frac14 \sin^2 2\chi \, d\delta^2$, alanı ise $2\pi \int_0^{\pi/2} \frac12 \sin 2\chi \, d\chi = \pi$'dir. Liflerin uzunluğu $2\pi$'dir ve $2\pi \cdot \pi = 2\pi^2$'dir.
:::

::: solution exr:rmet-torus-isometries
@prop:rmet-flat-tori ispatı gereğince her izometri, $A \in O(2)$ ve $A\Lambda = \Lambda$ olan $x \mapsto Ax + c$'ye yükselir. @eq:rmet-lattice-minima ve $|a| < |b|$ gereğince $\Lambda$'nın sıfırdan farklı en kısa vektörleri $a$ ve $-a$'dır. Demek ki $Aa = \pm a$'dır. $-A$'ya geçerek $Aa = a$ olduğunu varsayabiliriz. O zaman $A$ birim dönüşüm ya da $a$'nın doğrusuna göre yansımadır. Yansıma $b$'yi $\frac{2\langle a, b \rangle}{|a|^2} a - b$'ye gönderir. Bu, yalnızca $\frac{2\langle a, b \rangle}{|a|^2}$ bir tam sayı ise $\Lambda$'dadır, ama bu sayı kesin olarak $0$ ile $1$ arasındadır. Demek ki $A = \pm 1$'dir.

$\langle a, b \rangle = 0$ ise yansıma $b$'yi $-b$'ye gönderir. $2\langle a, b \rangle = |a|^2$ ise $b$'yi $a - b$'ye gönderir. $|a| = |b|$ ise $a$ ile $b$'nin yerini değiştiren yansıma $\Lambda$'yı kendisine gönderir. Bu durumlarda başka izometriler de vardır. $A$ matrislerinin grubunun en az $4$ elemanı vardır; kare kafes için $8$, altıgen kafes için $12$ elemanı vardır.
:::

::: solution exr:rmet-sl2
Bir tane olduğunu varsayalım ve $h = \begin{pmatrix} 2 & 0 \\ 0 & \frac12 \end{pmatrix}$ ve $X = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ olsun; $\det(1 + tX) = 1$ olduğundan $X$, birim elemanda bir teğet vektördür. O zaman $\operatorname{Ad}(h)X = hXh^{-1} = 4X$'tir. @eq:rmet-ad-invariant gereğince $|X| = |4X| = 4|X|$'tir, dolayısıyla $X = 0$ olur ki bu yanlıştır.
:::

::: solution exr:rmet-so3-invariant
$\bar{g}$ yuvarlak metrik ve $N$ kuzey kutbu olsun. $N$'den geçen eksen çevresindeki dönmeler $T_NS^2$ üzerinde, bu düzlemin bütün dönmeleri olarak etki eder. Demek ki $g_N(u, u)$'nun değeri, $\bar{g}(u, u) = 1$ olan her $u$ vektörü için aynı $c$'dir ve $g_N = c \, \bar{g}_N$'dir. $p \in S^2$ için $AN = p$ olan bir $A \in SO(3)$ vardır. $A$ iki metrik için de bir izometridir, dolayısıyla $g_p = c \, \bar{g}_p$'dir.
:::

::: solution exr:rmet-berger
1. Metriğin $e$ birim elemanındaki değeri $B$ olsun. $h \in SU(2)$ için $C_h(x) = hxh^{-1}$ olsun ve $B'(X, Y) = B(\operatorname{Ad}(h)X, \operatorname{Ad}(h)Y)$ olsun. $C_h \circ L_x = L_{C_h(x)} \circ C_h$ olduğundan $C_h$ dönüşümü, $B'$'nün sol değişmez metriğinden $B$'ninkine bir izometridir: bu, $e$'de geçerlidir ve sol ötelemeler onu her noktaya taşır. Geriye $h$'yi seçmek kalır. $T_eSU(2)$ üzerinde $X_1, X_2, X_3$ tabanı $\frac12 \operatorname{Re} \operatorname{tr}(X^*Y)$ için ortonormaldir. Spektral teoreme göre bu çarpım için, $B$'ye göre de dik olan ikinci bir $w_1, w_2, w_3$ ortonormal tabanı vardır. $w_3$'ün işareti değiştirildikten sonra $X_i \mapsto w_i$ dönüşümü bir dönmedir. @thm:lgp-su2-so3 gereğince her dönme, bir $h$ için $\operatorname{Ad}(h)$'dir. Bu $h$ için, $i \ne j$ ise $B'(X_i, X_j) = B(w_i, w_j) = 0$'dır.
2. $k$, $|\lambda| = 1$ olmak üzere, elemanları $\lambda, \bar{\lambda}$ olan köşegen matris olsun. O zaman $\operatorname{Ad}(k)X_1 = X_1$'dir ve $\operatorname{Ad}(k)$, $X_2$ ile $X_3$'ün düzlemini döndürür. Demek ki $B$'yi korur ve $R_k$, @eq:rmet-ad-invariant ispatındaki gibi, bir izometridir. @eq:lgp-su2 gereğince $Ak$'nin birinci sütunu $(\lambda\alpha, \lambda\beta)$'dır, dolayısıyla $H$'nin lifleri $\{ Ak \}$ kümeleridir. $A$'daki düşey uzayı $d(L_A)X_1$, yatay uzayı $d(L_A)X_2$, $d(L_A)X_3$ gerer. İkisi de $\epsilon$'a bağlı değildir; yatay uzay üzerindeki metrik de bağlı değildir. $\epsilon = 1$ için metrik $S^3$'ünküdür ve $\frac12 H$ bir Riemann batırmasıdır. Demek ki her $\epsilon$ için öyledir. $0 \le t \le 2\pi$ olan $t \mapsto A \exp(tX_1)$ lifinin uzunluğu $2\pi\epsilon$'dur.
:::

::: solution exr:rmet-cpn-isotropic
$U \in U(n + 1)$ olsun. $U$, $S^{2n+1}$'in bir izometrisidir ve $z$'nin çemberini $Uz$'nin çemberine gönderir. Demek ki birebir örten bir $[z] \mapsto [Uz]$ dönüşümü indükler; bu dönüşüm @cor:sie-characteristic gereğince pürüzsüzdür, tersi de öyledir. Düşey uzayları düşey uzaylara, dolayısıyla yatay uzayları yatay uzaylara gönderir ve oradaki uzunlukları korur. Bu nedenle $\mathbb{C}P^n$'nin bir izometrisidir.

$u$, $[z]$'de bir birim teğet vektör, $u'$ de $[z']$'de bir birim teğet vektör olsun; bunların $z$'ye ve $z'$'ye yatay yükseltmeleri $v$ ve $v'$ olsun. O zaman $z, v$ karmaşık iç çarpım için ortonormaldir, $z', v'$ de öyledir. İkisini de $\mathbb{C}^{n+1}$'in ortonormal tabanlarına tamamlayın. Birinci tabanı ikinciye gönderen $U$ matrisi üniterdir ve $Uz = z'$, $Uv = v'$'dür. Demek ki izometri $u$'yu $u'$'ye gönderir.
:::

::: solution exr:rmet-isothermal
$\omega = E \, dx + (F + iW) \, dy$ olsun. $F^2 + W^2 = EG$ olduğundan $\omega\bar{\omega} = E^2 dx^2 + 2EF \, dx \, dy + EG \, dy^2 = E g$'dir. $dw$, $\omega$'nın bir katı olacak biçimde bir $w$ fonksiyonu arıyoruz.

$E$, $F$ ve $W$'nin kuvvet serileri, $0$'ın yakınındaki karmaşık $x, y$ için yakınsar. $x = X(y, c)$, $\frac{dx}{dy} = -\frac{F + iW}{E}$'nin $X(0, c) = c$ olan çözümü olsun. $(y, c)$'ye göre analitiktir ve $y = 0$'da $\frac{\partial X}{\partial c} = 1$'dir. Kapalı fonksiyon teoremine göre $x = X(y, c)$'yi $c = w(x, y)$ için çözebiliriz; $w$, $0$'ın yakınında $w(x, 0) = x$ olan analitik bir fonksiyondur. Her çözüm üzerinde sabittir, dolayısıyla $-w_x \frac{F + iW}{E} + w_y = 0$'dır. Bu nedenle
$$ dw = w_x \, dx + w_y \, dy = \frac{w_x}{E} \, \omega . $$
Şimdi $x, y$ gerçek ve $w = u + iv$ olsun. O zaman $du^2 + dv^2 = dw \, d\bar{w} = \frac{|w_x|^2}{E^2} \, \omega\bar{\omega} = \frac{|w_x|^2}{E} \, g$'dir. $w_x(0, 0) = 1$ olduğundan çarpan $0$'ın yakınında pozitiftir. Demek ki $du^2 + dv^2$ pozitif tanımlıdır, $du$ ile $dv$ bağımsızdır ve $(u, v)$, $0$'ın yakınında koordinatlardır. Bu koordinatlarda $\lambda = \frac{E}{|w_x|^2}$ ile $g = \lambda(du^2 + dv^2)$'dir.
:::

::: solution exr:rmet-revolution
1. $F$'nin $r$ ve $\theta$'ya göre türevleri birbirine diktir ve kareleri $f'^2 + z'^2$ ve $f^2$'dir. Demek ki $F$, $g$'yi ancak ve ancak $f'^2 + z'^2 = 1$ ise indükler.
2. $z' > 0$ ise $f'^2 = 1 - z'^2 < 1$'dir. Tersine, $(0, L)$ üzerinde $|f'| < 1$ olsun. O zaman $z' = \sqrt{1 - f'^2}$ pürüzsüz ve pozitiftir ve $z$ arttığından $F$ birebirdir. Merkezleri incelemeliyiz. $r = 0$'ın yakınında $f'$ çift fonksiyondur ve $f'(0) = 1$'dir, dolayısıyla pürüzsüz ve çift fonksiyon olan bir $\chi$ ile $1 - f'(r)^2 = r^2\chi(r)$'dir (@lem:rmet-even). $K = -\frac{f''}{f}$ olduğundan merkezdeki eğrilik $-f'''(0)$'dır ve $\chi(0) = -f'''(0) = K > 0$'dır. Demek ki $z' = r\sqrt{\chi(r)}$ pürüzsüz ve tek fonksiyon olan bir fonksiyona, $z$ de $r$'nin pürüzsüz ve çift fonksiyon olan bir fonksiyonuna genişler. $\rho = f(r)$ fonksiyonu tek fonksiyondur ve $f'(0) = 1$'dir, dolayısıyla tersi $0$'ın yakınında pürüzsüzdür ve tek fonksiyondur; $z$ de $\rho$'nun pürüzsüz ve çift fonksiyon olan bir $\zeta(\rho)$ fonksiyonudur. @lem:rmet-even gereğince yüzey, merkezin yakınında, pürüzsüz bir fonksiyonun $z = \zeta(\sqrt{x^2 + y^2})$ grafiğidir. Öteki merkez için de aynısı geçerlidir.
3. $K \, dV_g = -\frac{f''}{f} f \, dr \, d\theta$'dır, dolayısıyla integral $-2\pi(f'(s) - f'(0)) = 2\pi(1 - f'(s))$'dir. Bir $F$ varsa, 1. maddeye göre bu, her $s$ için $0$ ile $4\pi$ arasındadır. $(0, \pi)$ üzerinde $f(r) = \sin r \, (1 + \sin^2 r)$ alın. Bu, tek fonksiyondur, $f'(0) = 1$ ve $f(\pi - r) = f(r)$'dir, dolayısıyla $g$, $S^2$ üzerinde pürüzsüz bir metriğe kapanır. Ama $f(r) = r + \frac56 r^3 + \dots$'dır, dolayısıyla küçük $r > 0$ için $f'(r) > 1$'dir ve hiçbir $F$ yoktur. Burada merkezlerde $K = -5$'tir.
:::

::: solution exr:rmet-grid-error
Çıktılar $1.763802$, $1.763767$ ve $1.763746$, hatalar $0.001055$, $0.001019$ ve $0.000999$'dur. $m = 10$ ve $200$ adımla çıktı $1.762891$, hata ise $0.000144$'tür; hata $6.93$'e bölünmüştür.

Bu çarpanın büyüklüğünün bir nedeni vardır. Komşu iki adım arasındaki $a$ açılı bir aralıkta kalan bir yönün maliyeti, en çok yaklaşık $a^2/8$'lik bir fazlalıktır. Jeodeziğin eğimi $1$'den $-1$'e kadar bütün değerleri alır, dolayısıyla yayın, yönleri bu aralıkta olan parçası $a$ mertebesindedir. Aralık, hataya $a^3$ mertebesinde bir terim ekler. En geniş aralıklar $0$ ve $\pm 1$ eğimlerinin yanındadır. Büyüklükleri $0$'ın yanında yaklaşık $1/m$, $\pm 1$'in yanında yaklaşık $1/(2m)$'dir. Demek ki hata $1/m^3$ mertebesindedir ve $m = 5$'ten $m = 10$'a geçerken $8$'e yakın bir çarpan bekleriz. Izgara da bir hata ekler ve orta nokta kuralı bunun bir parçasını gizler. Kesin ağırlıklarla $200$ adımdaki çarpan yalnızca $2.6$'dır.
:::

::: solution exr:rmet-lean-speed
Bölüm kuralına göre türevler $\frac{2(1 - t^2)}{(1 + t^2)^2}$ ve $\frac{-4t}{(1 + t^2)^2}$'dir. Karelerin toplamı $\frac{4(1 - t^2)^2 + 16t^2}{(1 + t^2)^4} = \frac{4(1 + t^2)^2}{(1 + t^2)^4}$, yani $\frac{2}{1 + t^2}$'nin karesidir.

Lean'de ilk iki parça türevleri ifade eder, üçüncüsü karelerin toplamıdır.

```lean
example (t : ℝ) :
    HasDerivAt (fun s : ℝ => 2 * s / (1 + s ^ 2))
      (2 * (1 - t ^ 2) / (1 + t ^ 2) ^ 2) t ∧
    HasDerivAt (fun s : ℝ => (1 - s ^ 2) / (1 + s ^ 2))
      (-4 * t / (1 + t ^ 2) ^ 2) t ∧
    (2 * (1 - t ^ 2) / (1 + t ^ 2) ^ 2) ^ 2
      + (-4 * t / (1 + t ^ 2) ^ 2) ^ 2 = (2 / (1 + t ^ 2)) ^ 2 := by
  have h : 1 + t ^ 2 ≠ 0 := by positivity
  have hsq : HasDerivAt (fun s : ℝ => s ^ 2) (2 * t) t := by
    simpa using hasDerivAt_pow 2 t
  have hlin : HasDerivAt (fun s : ℝ => 2 * s) 2 t := by
    simpa using (hasDerivAt_id t).const_mul 2
  have hd := hsq.const_add 1
  refine ⟨?_, ?_, ?_⟩
  · refine (hlin.div hd h).congr_deriv ?_
    ring
  · refine ((hsq.const_sub 1).div hd h).congr_deriv ?_
    ring
  · field_simp
    ring
```
:::
