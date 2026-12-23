---
title: "Çözümler"
source: content/C8-classical-mechanics/11-perturbation-kam/solutions.md
source_hash: "c680526c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kam-opening
1. $\varphi = \varphi_0 + \nu t$ ve $I' = \varepsilon\sin\varphi$'dir. Demek ki $\nu \ne 0$ için $I = I_0 + \frac\varepsilon\nu\bigl( \cos\varphi_0 - \cos(\varphi_0 + \nu t) \bigr)$'dir ve değişim bütün $t$'ler için en çok $2\varepsilon/\lvert\nu\rvert$'dür. $\varepsilon t$ sınırı büyük $t$ için kötüdür.
2. Burada $\varphi_2$ sabittir ve $I_2' = \varepsilon\sin\varphi_2$ de sabittir. Etki $t$ ile orantılı büyür ve $\varphi_2 = \pi/2$ için sınır keskindir. $(1, 0)$ frekans vektörü rezonanslıdır.
3. Seriyi $u = \varepsilon t$'nin kuvvetlerine göre yazın. $u$'ya göre Taylor formülü gereğince, $k$ kuvvetinden sonraki hata en çok $u^{k + 1}/(k + 1)!$'dir. $u = 1$ ve $k = 6$ için bu $1/5040$'tır. Demek ki yedi terim yeter.
:::

::: answer chk:kam-averaging
1. $\cos^2t$'nin ortalaması $\frac12$'dir. Demek ki $Y' = \frac12Y^2$ ve $Y = 1/(1 - \tau/2)$'dir. Bu $\tau < 2$ için vardır, dolayısıyla, $D$ sınırlı bir aralık olmak üzere, her $T < 2$'ye izin vardır.
2. Periyot $G(x, t) = \int_0^tg\,ds$'yi sınırlı yapar. $f(t) = \cos(\ln(1 + t))$ için $[0, t]$ üzerindeki ortalama sonsuza dek salınır. O zaman $x(T/\varepsilon) - x(0) = \varepsilon\int_0^{T/\varepsilon}f\,dt$'nin $\varepsilon \to 0$ iken limiti yoktur ve ortalaması alınmış hiçbir denklem onu veremez.
3. $V$'nin maksimumları $\cos\psi = 2g\ell/(d\,\Omega)^2 = 2 \cdot 9.81 \cdot 0.2/9 \approx 0.436$'dadır. Demek ki çubuk yaklaşık $64^\circ$'ye kadar eğilebilir.
:::

::: answer chk:kam-adiabatic
1. $q$ ve $p$ düzlemindeki yörünge, kenarları $L$ ve $2v$ olan bir dikdörtgendir. Demek ki $I = Lv/\pi$'dir. $L$ yarıya inerse $v$ iki katına, enerji dört katına çıkar.
2. Çocuk her salınımda iki kez hareket eder. Parametre yavaş değişmez, çünkü değişim hızı salınımın frekansıyla karşılaştırılabilir büyüklüktedir.
:::

::: answer chk:kam-small-divisors
1. İndisler $\pm(1, 0)$ ve $\pm(1, -1)$, bölenler $\pm1$ ve $\pm(1 - \alpha)$'dır. Demek ki $S = -\sin\varphi_1 - \frac1{1 - \alpha}\sin(\varphi_1 - \varphi_2)$'dir. $\alpha = 1$ için çözüm yoktur.
2. Hayır. $z = (1, 1, -1)$ için $\langle z, \nu\rangle = 0$'dır. Demek ki $\nu$ rezonanslıdır.
3. $x_0 = A\cos s$ ile birinci mertebenin sağ tarafı $r_1 = 2\nu_1A\cos s + A\sin s$'dir. $\sin s$'li terim her $\nu_1$ için kalır, dolayısıyla algoritma durur. Gerçekten de çözümler söner ve hiçbiri periyodik değildir.
:::

::: answer chk:kam-theorem
1. Birinci matris, determinantı $0$ olan $\operatorname{diag}(1, 0)$'dır, dolayısıyla hayır. İkincisi, determinantı $-1$ olan $\operatorname{diag}(1, -1)$'dir, dolayısıyla evet.
2. $D_0$'da olup frekans vektörleri @eq:kam-diophantine koşulunu sabit $\gamma$ ve $\tau$ ile sağlayanları. Öteki torlar burada yalnızca pertürbasyon olmadığı için varlığını korur.
3. $H_0'(I_*) \ne 0$ olsun. Kapalı fonksiyon teoremi ve çemberin kompaktlığı gereğince, küçük $\varepsilon$ için, $H = H_0(I_*)$ düzeyi $I_*$'ın yakınında bir $I = I(\varphi)$ kapalı eğrisidir. Üzerinde $\varphi' \ne 0$'dır, dolayısıyla yörünge bütün eğriyi dolanır.
:::

::: answer chk:kam-standard-map
1. $(\pi/2, 0) \mapsto (\pi, \pi/2) \mapsto (3\pi/2, \pi/2) \mapsto (3\pi/2, 0)$. Örneğin son adımda $\sin(3\pi/2) = -1$'dir.
2. Tekerlek iki darbe arasında bir tam tur atar. Darbe anında hep, $\sin q = 0$ olan $\pi$ açısındadır.
3. İz $2 - K = 2\cos\frac\pi2 = 0$'dır, dolayısıyla $K = 2$'dir.
:::

::: answer chk:kam-resonances
1. $I_1 = I_2$ rezonansı için $z = (1, -1)$'dir. O zaman $a = 1 + 1 = 2$ ve $c = 1$'dir ve $J$'ye göre genişlik, $O(\varepsilon)$ farkıyla, $4\sqrt{\varepsilon/2}$'dir. Etkiler $(1, -1)$ boyunca hareket eder ve $I_1 + I_2$ sabittir.
2. Rezonanslar $p = 0$ ve $p = 1$'dedir ve ikisinde de $a = 1$ ve $c = 1$'dir. $4\sqrt\varepsilon = 1$ ise adalar birbirine değer, dolayısıyla $\varepsilon = \frac1{16}$'dır.
3. Matris belirsiz olabilir. $H_0 = \frac12I_1^2 - \frac12I_2^2$ ve $z = (1, 1)$ için $a = 1 - 1 = 0$'dır.
:::

## Alıştırmalar

::: solution exr:kam-mean-sin
$\sin^2t = \frac12 - \frac12\cos2t$ olduğundan ortalama $\frac12$'dir. Ortalaması alınmış denklem $Y' = -\frac12Y$'dir, dolayısıyla $Y(\varepsilon t) = e^{-\varepsilon t/2}$'dir. Kesin çözüm $x(t) = e^{-\varepsilon(t/2 - \frac14\sin2t)}$'dir. Dolayısıyla $\lvert x - Y\rvert = e^{-\varepsilon t/2}\lvert e^{\frac\varepsilon4\sin2t} - 1\rvert \le e^{\varepsilon/4} - 1$'dir ve bu, $\varepsilon \le 1$ için $\varepsilon/2$'den küçüktür.
:::

::: solution exr:kam-rotor-area
$p' = p + K\sin q$ ve $q' = q + p + K\sin q$'dan, $(q, p)$'ye göre türev
$$ \begin{pmatrix}1 + K\cos q & 1\\K\cos q & 1\end{pmatrix} , $$
matrisidir ve determinantı $1$'dir. Dönüşüm, $(q, p) \mapsto (q, p + K\sin q)$ kayması ile ardından gelen $(q, p) \mapsto (q + p, p)$ kaymasıdır. Ters dönüşüm onları ters sırada geri alır: $q = q' - p'$ ve $p = p' - K\sin q$.
:::

::: solution exr:kam-fixed-points
Silindir üzerinde bir sabit nokta $K\sin q = 0$ ve $p' = p \in 2\pi\mathbb{Z}$ gerektirir. Demek ki $q \in \{0, \pi\}$ ve $p \in 2\pi\mathbb{Z}$'dir. Determinant $1$'dir ve özdeğerler, $s$ iz olmak üzere, $\lambda^2 - s\lambda + 1 = 0$'ı çözer. $q = 0$'da $s = 2 + K > 2$'dir. Demek ki $\lambda = 1 + \frac K2 \pm \sqrt{K + \frac{K^2}4}$ gerçek, pozitif ve $1$'den farklıdır ve nokta bir eyer noktasıdır. $q = \pi$'de $s = 2 - K$ ve $\lambda = 1 - \frac K2 \pm \sqrt{\frac{K^2}4 - K}$'dir. $0 < K < 4$ için özdeğerler gerçek değildir ve modülleri $1$'dir, dolayısıyla nokta eliptiktir. $K > 4$ için gerçek ve negatiftirler, çarpımları $1$'dir, dolayısıyla nokta bir eyer noktasıdır. $K = 4$ için katlı bir $-1$ özdeğeri vardır ve matris köşegenleştirilebilir değildir.
:::

::: solution exr:kam-accelerator
$q = \pi/2$'de darbe $p$'ye $2\pi$ ekler. Demek ki her darbeden sonra $p$, $2\pi$'nin bir katıdır ve $q$ çember üzerinde değişmez. $j$ darbeden sonra yörünge $(\pi/2, 2\pi j)$'dedir ve $p$ sınırsızdır. Silindiri dolanan bir değişmez çemberin, $2\pi$'nin katları kadar kaydırılmış sonsuz sayıda kopyası vardır. Bunların ikisi başlangıcı aralarına alırdı ve yörünge onların arasında kalırdı. Bu bir çelişkidir.
:::

::: solution exr:kam-kapitza
*1. iddia.* @eq:kam-kapitza-w ve @eq:kam-kapitza gereğince
$$ w' = \phi'' + \frac{a\,\Omega}\ell\cos\Omega t\sin\phi + \frac a\ell\sin\Omega t\cos\phi\;\phi' = \frac g\ell\sin\phi + \frac a\ell\sin\Omega t\cos\phi\;\phi' , $$
çünkü $d\,\Omega^2 = a\,\Omega$'dır. $\phi' = w - \frac a\ell\sin\Omega t\sin\phi$ ve $s = \Omega t$ ile bu, @eq:kam-kapitza-system sistemidir. $\sin s$'nin ortalaması $0$, $\sin^2s$'ninki $\frac12$'dir. Demek ki $\tau = s/\Omega = t$ yavaş zamanında ortalaması alınmış sistem şudur:
$$ \psi' = \bar w , \qquad \bar w' = \frac g\ell\sin\psi - \frac{a^2}{2\ell^2}\sin\psi\cos\psi = -V'(\psi) . $$
$\sin0 = 0$ olduğundan başlangıç değerleri $\psi(0) = \phi(0)$ ve $\bar w(0) = w(0) = \phi'(0)$'dır. $\frac12\bar w^2 + V(\psi)$ fonksiyonu sabit ve $V$ sınırlıdır, dolayısıyla bir $R_0$ için $\lvert\bar w\rvert \le R_0$'dır. $D = \mathbb{R} \times (-R_0 - 2, R_0 + 2)$ ve $\rho = 1$ alın. $D$ üzerinde, @eq:kam-kapitza-system sisteminin $1/\Omega$ çarpanı olmadan sağ tarafları ve bunların birinci türevleri sınırlıdır. Şimdi $\varepsilon = 1/\Omega$ ile @thm:kam-averaging, iddiayı $0 \le s \le T\Omega$ için, yani $0 \le t \le T$ için verir.

*2. ve 3. iddialar.* $c = \cos\psi$ ve $W(c) = \frac g\ell c + \frac{a^2}{4\ell^2}(1 - c^2)$ olsun. O zaman $V(\psi) = W(\cos\psi)$'dir ve $W'(c) = \frac g\ell - \frac{a^2}{2\ell^2}c$ yalnızca $c_* = 2g\ell/a^2$'de sıfırdır. Demek ki $W$, $c < c_*$ için kesin artan, $c > c_*$ için kesin azalandır. $a^2 > 2g\ell$ ise $0 < c_* < 1$'dir. $\psi = 0$'ın yakınında $c_* < \cos\psi \le 1$'dir ve $V$'nin, $\cos\psi$'nin en büyük olduğu yerde, $\psi = 0$'da, kesin bir minimumu vardır. $\lvert\psi\rvert$ büyüdükçe $V$, $\cos\psi = c_*$ olana kadar artar, sonra azalır. $a^2 \le 2g\ell$ ise $c_* \ge 1$'dir ve $W$, $[-1, 1]$ üzerinde kesin artandır. Demek ki $V$'nin $\psi = 0$'da kesin bir maksimumu vardır.
:::

::: solution exr:kam-section-area
*1. iddia*, @exr:kam-rotor-area alıştırmasıdır.

*2. iddia.* $g^t$, $0$ anındaki durumdan $t$ anındaki duruma giden dönüşüm ve $M(t) = Dg^t(x)$ olsun. O zaman, çözüm boyunca alınan
$$ A = \begin{pmatrix}H_{pq} & H_{pp}\\-H_{qq} & -H_{qp}\end{pmatrix} , $$
ile $M' = AM$'dir. $A$'nın izi $0$'dır, dolayısıyla $(\det M)' = 0$ ve $\det M(t) = \det M(0) = 1$'dir. $t = T$ için bu, iddiadır.

*3. iddia.* $\partial H/\partial p_2 > 0$ olduğundan $q^2 = c$ üzerinde $H = E$, $p_2$ için çözülebilir ve $(q^1, p_1)$ koordinatlardır. $(q^2)' = \partial H/\partial p_2 \ne 0$ olduğundan ilk dönüşün $\vartheta(x)$ zamanı kapalı fonksiyon teoremi gereğince pürüzsüzdür. Dönüş dönüşümü $P(x) = g^{\vartheta(x)}(x)$'tir. Kesitin bir $v$ teğet vektörü için
$$ DP\,v = Dg^\vartheta v + d\vartheta(v)X_H . $$
$\omega = dq^1 \wedge dp_1 + dq^2 \wedge dp_2$ olsun. $\omega(X_H, u)$ sayısı $\pm dH(u)$'dur, dolayısıyla $H = E$ yüzeyine teğet her $u$ vektörü için $0$'dır. $Dg^\vartheta v$, $Dg^\vartheta w$ ve $X_H$ vektörleri ona teğettir. Dolayısıyla
$$ \omega(DP\,v, DP\,w) = \omega(Dg^\vartheta v, Dg^\vartheta w) = \omega(v, w) , $$
çünkü akış $\omega$'yı korur. Kesit üzerinde $dq^2 = 0$'dır, dolayısıyla $\omega$ orada $dq^1 \wedge dp_1$'dir.
:::

::: solution exr:kam-homological
$\cos\varphi_1\cos\varphi_2 = \frac12\cos(\varphi_1 + \varphi_2) + \frac12\cos(\varphi_1 - \varphi_2)$'dir. $S = b\sin\langle z, \varphi\rangle$ için @eq:kam-homological denkleminin sol tarafı $b\langle z, \nu\rangle\cos\langle z, \varphi\rangle$, $S = b\cos\langle z, \varphi\rangle$ için ise $-b\langle z, \nu\rangle\sin\langle z, \varphi\rangle$'dir. Demek ki
$$ S = -\frac{\sin(\varphi_1 + \varphi_2)}{2(1 + \sqrt2)} - \frac{\sin(\varphi_1 - \varphi_2)}{2(1 - \sqrt2)} + \frac{\cos(3\varphi_1 - 2\varphi_2)}{3 - 2\sqrt2} . $$
Katsayıların büyüklükleri yaklaşık $0.21$, $1.21$ ve $5.83$'tür. Sonuncusu en büyüktür, çünkü $3 - 2\sqrt2 \approx 0.17$ küçük bir bölendir. $\nu_1 = -\nu_2$, $\nu_1 = \nu_2$ ya da $3\nu_1 = 2\nu_2$ ise çözüm yoktur.
:::

::: solution exr:kam-golden
$x^2 + x - 1$'in kökleri, $\alpha + \alpha' = -1$ ve $\alpha\alpha' = -1$ olmak üzere, $\alpha$ ve $\alpha' = -1 - \alpha$'dır. Demek ki
$$ (z_1 + z_2\alpha)(z_1 + z_2\alpha') = z_1^2 - z_1z_2 - z_2^2 . $$
Bu bir tam sayıdır. $\alpha$ ve $\alpha'$ irrasyonel olduğundan $z \ne 0$ için $0$ değildir. Demek ki mutlak değeri en az $1$'dir. Ayrıca
$$ \lvert z_1 + z_2\alpha'\rvert \le \lvert z\rvert(1 + \lvert\alpha'\rvert) = \lvert z\rvert(2 + \alpha) = \lvert z\rvert\,\frac{3 + \sqrt5}2 . $$
Dolayısıyla $\lvert z_1 + z_2\alpha\rvert \ge \frac2{3 + \sqrt5}\cdot\frac1{\lvert z\rvert} = \frac{3 - \sqrt5}2\cdot\frac1{\lvert z\rvert}$'dir. $1 - \alpha = (3 - \sqrt5)/2$ olduğundan $z = (1, -1)$ için eşitlik vardır. Demek ki sabit en iyisidir.
:::

::: solution exr:kam-duffing
*Seri.* $s = \nu t$ ile denklem $\nu^2x_{ss} + x + \varepsilon x^3 = 0$'dır. $0$ mertebesi $x_0 = A\cos s$ verir. $1$ mertebesi şunu verir:
$$ x_1'' + x_1 = -2\nu_1x_0'' - x_0^3 = 2\nu_1A\cos s - A^3\bigl( \tfrac34\cos s + \tfrac14\cos3s \bigr) . $$
$\cos s$'li terim $\nu_1 = \frac38A^2$ için kaybolur. $x_1'' + x_1 = -\frac14A^3\cos3s$ denkleminin bir çözümü $\frac1{32}A^3\cos3s$'dir. $x_1(0) = x_1'(0) = 0$ ile $x_1 = \frac1{32}A^3(\cos3s - \cos s)$ elde ederiz.

*Sınırlar.* $\frac12x'^2 + \frac12x^2 + \frac14\varepsilon x^4$ enerjisi sabittir, dolayısıyla
$$ x'^2 = (A^2 - x^2)\bigl( 1 + \tfrac12\varepsilon(A^2 + x^2) \bigr) . $$
$x = A\sin u$ için bu, $w = \frac12\delta(1 + \sin^2u) \ge 0$ ile $u'^2 = 1 + w$ verir. Bir periyot $u$'nun $2\pi$ kadar büyümesine karşılık gelir. Demek ki $2\pi/\nu = \int_0^{2\pi}(1 + w)^{-1/2}\,du$'dur ve $1/\nu$, $(1 + w)^{-1/2}$'nin $u$ üzerinden ortalamasıdır. $\sin^2u$ ve $\sin^4u$'nun ortalamaları $\frac12$ ve $\frac38$'dir. Demek ki $w$'nin ortalaması $\frac34\delta$, $w^2$'ninki $\frac14\delta^2(1 + 1 + \frac38) = \frac{19}{32}\delta^2$'dir.

$(1 + w)^{-1/2}$ fonksiyonu dışbükeydir. Jensen eşitsizliği gereğince $1/\nu \ge (1 + \frac34\delta)^{-1/2}$'dir, dolayısıyla $\nu \le \sqrt{1 + \frac34\delta} \le 1 + \frac38\delta$'dır. Öteki sınır için, Taylor formülü gereğince, $w \ge 0$ için $(1 + w)^{-1/2} \le 1 - \frac12w + \frac38w^2$'yi kullanırız. Dolayısıyla
$$ \frac1\nu \le 1 - y , \qquad y = \tfrac38\delta - \tfrac{57}{256}\delta^2 . $$
$1/\nu > 0$ olduğundan $y < 1$ ve $\nu \ge 1/(1 - y) \ge 1 + y$'dir. İki sınır, gerçek frekans için $\nu = 1 + \frac38\delta + O(\delta^2)$ verir.
:::

::: solution exr:kam-rope
Küçük $q$ için @eq:kam-rope fonksiyonu, daha yüksek mertebeler farkıyla, $-g\ell + \frac{p^2}{2\ell^2} + \frac12g\ell q^2$'dir. En alçak noktanın üzerindeki enerjisi $E$ olan eğri, yarı eksenleri $\sqrt{2E/(g\ell)}$ ve $\ell\sqrt{2E}$ olan bir elipstir. Alanı $2\pi E\sqrt{\ell/g}$'dir, dolayısıyla $I = E\sqrt{\ell/g} = E/\nu$'dür. $I$ sabitse $E \propto \ell^{-1/2}$'dir. $E = \frac12g\ell q_{\max}^2$'den $q_{\max}^2 \propto \ell^{-3/2}$ elde ederiz, dolayısıyla $q_{\max} \propto \ell^{-3/4}$'tür. $\ell q_{\max}$ yatay yer değiştirmesi $\ell^{1/4}$ ile orantılıdır ve $\ell$ iki katına çıktığında $1.19$ çarpanıyla büyür.

Değişim bir salınıma göre yavaş olmalıdır. Periyot $2\pi\sqrt{\ell/g}$'dir; $\ell = 1$ m için yaklaşık $2$ s, $\ell = 2$ m için $2.8$ s'dir. Tablonun birimlerinde zaman birimi $\sqrt{\ell/g} \approx 0.32$ s'dir ve $\varepsilon = 0.01$, $100$ birim, yani yaklaşık $32$ s verir. Orada bu sürede etki $\%1$'den az değişti. Demek ki yarım dakikalık bir süre iyidir.
:::

::: solution exr:kam-averaging
*Ortalaması $0$ olan bir fonksiyon için bir sınır.* $h(t)$'nin, $\lvert h\rvert \le M$ ile, periyodu $2\pi$ ve ortalaması $0$ olsun. O zaman bütün $t$'ler için $\lvert\int_0^th\rvert \le \pi M$'dir. Gerçekten de $0 \le t \le 2\pi$ alabiliriz. $t \le \pi$ için sınır hemen görülür ve $t > \pi$ için integral $-\int_t^{2\pi}h$'dir.

$g = f - \bar f$ ve $G(x, t) = \int_0^tg(x, s)\,ds$ olsun. O zaman $\lvert g\rvert \le 2B$ ve $\lVert\partial_xg\rVert \le 2L$'dir ve ikisinin de $t$'ye göre ortalaması $0$'dır. Demek ki $\lvert G\rvert \le 2\pi B$ ve $\lVert\partial_xG\rVert \le 2\pi L$'dir.

*Ortalama boyunca integral.* $y(t) = Y(\varepsilon t)$ olsun, dolayısıyla $y' = \varepsilon\bar f(y)$'dir. $\frac d{ds}G(y(s), s) = g(y(s), s) + \varepsilon\,\partial_xG\,\bar f(y(s))$'den, $0 \le t \le T/\varepsilon$ için şunu elde ederiz:
$$ \Bigl\lvert\int_0^tg(y(s), s)\,ds\Bigr\rvert \le 2\pi B + \varepsilon t \cdot 2\pi L \cdot B \le 2\pi B(1 + LT) . $$

*Fark.* $x(s)$ var olduğu ve $y(s)$ etrafındaki $\rho$ yarıçaplı kapalı yuvarda bulunduğu sürece, bu yuvar $D$'nin dışbükey bir alt kümesidir ve $\lvert f(x, s) - f(y, s)\rvert \le L\lvert x - y\rvert$'dir. $x' - y' = \varepsilon\bigl( f(x, t) - f(y, t) \bigr) + \varepsilon g(y, t)$ ve $x(0) = y(0)$ olduğundan
$$ \lvert x(t) - y(t)\rvert \le \varepsilon L\int_0^t\lvert x - y\rvert\,ds + 2\pi B(1 + LT)\varepsilon . $$
Gronwall eşitsizliği (@cor:dep-gronwall-affine) $\lvert x(t) - y(t)\rvert \le 2\pi B(1 + LT)e^{\varepsilon Lt}\varepsilon \le C\varepsilon < \rho$ verir.

*Çözüm dışarı çıkmaz.* $\lvert x - y\rvert$'nin $\rho$ değerine ilk kez bir $t_1 \le T/\varepsilon$ anında ulaştığını varsayın. $t_1$'e kadar kestirim geçerlidir, dolayısıyla $\lvert x(t_1) - y(t_1)\rvert \le C\varepsilon < \rho$'dur; bu bir çelişkidir. Demek ki $x$, $0 \le t \le T/\varepsilon$ olmak üzere, $y(t)$ noktaları etrafındaki kapalı yuvarların birleşiminde kalır. Bu, $D$'nin kompakt bir alt kümesidir. @thm:exu-blowup gereğince $T/\varepsilon$ anından önce sona eren bir çözüm her kompakt kümeden çıkar. Demek ki $x$, $[0, T/\varepsilon]$ üzerinde vardır ve kestirim orada geçerlidir.
:::

::: solution exr:kam-adiabatic
$I = \mathcal{I}(q, p, \tau)$ ve $\varphi = \Phi(q, p, \tau)$ yazın; tersleri $q = Q(\varphi, I, \tau)$, $p = P(\varphi, I, \tau)$ olsun.

*Denklemler.* Dondurulmuş $\tau$ için $I' = 0$ ve $\varphi' = \nu(I, \tau)$'dur. $\tau = \varepsilon t$ ile $\varepsilon\,\partial_\tau\mathcal{I}$ ve $\varepsilon\,\partial_\tau\Phi$ ek terimleri gelir. Demek ki $I' = \varepsilon g(\varphi, I, \tau)$ ve $\varphi' = \nu(I, \tau) + \varepsilon h(\varphi, I, \tau)$'dur; burada $g$ ve $h$ pürüzsüzdür ve $\varphi$'ye göre periyotları $2\pi$'dir.

*$g$'nin ortalaması $0$'dır.* $\mathcal{I}(Q, P, \tau) = I$'nın $\tau$'ya göre türevini alın. Bu, $g = -\mathcal{I}_qQ_\tau - \mathcal{I}_pP_\tau$ verir. Jacobi determinantı $1$'dir, dolayısıyla ters matriste $Q_\varphi = \mathcal{I}_p$ ve $P_\varphi = -\mathcal{I}_q$'dur. Dolayısıyla $g = P_\varphi Q_\tau - Q_\varphi P_\tau$'dur. Alan koşulu, bütün $\tau$'lar için $2\pi I = \int_0^{2\pi}PQ_\varphi\,d\varphi$'dir. $\tau$'ya göre türevini alın ve kısmi integrasyon yapın:
$$ 0 = \int_0^{2\pi}(P_\tau Q_\varphi + PQ_{\varphi\tau})\,d\varphi = \int_0^{2\pi}(P_\tau Q_\varphi - P_\varphi Q_\tau)\,d\varphi = -\int_0^{2\pi}g\,d\varphi . $$

*Daha iyi bir değişken.* Demek ki $G(\varphi, I, \tau) = \int_0^\varphi g\,d\varphi$'nin $\varphi$'ye göre periyodu $2\pi$'dir. $J_* = I - \varepsilon G/\nu$ koyun. $I'$ ve $\tau'$, $O(\varepsilon)$ ve $\varphi' = \nu + O(\varepsilon)$ olduğundan
$$ J_*' = \varepsilon g - \frac\varepsilon\nu\,g\,\nu + O(\varepsilon^2) = O(\varepsilon^2) . $$
$a < a'' < a'$ ve $b' < b'' < b$ seçin. $a'' \le I \le b''$, $0 \le \tau \le 1$ kompakt kümesi üzerinde $\lvert J_*'\rvert \le C_1\varepsilon^2$ ve $\lvert I - J_*\rvert \le C_2\varepsilon$ olan sabitler vardır. Demek ki çözüm bu kümede kaldığı ve $t \le 1/\varepsilon$ olduğu sürece
$$ \lvert I(t) - I(0)\rvert \le C_1\varepsilon^2t + 2C_2\varepsilon \le (C_1 + 2C_2)\varepsilon = C\varepsilon . $$
$C\varepsilon_0 < \min(a' - a'', b'' - b')$ olan $\varepsilon_0$ seçin. O zaman çözüm $I = a''$'ye ya da $I = b''$'ye ulaşamaz. Kompakt bir kümede kalır, dolayısıyla $1/\varepsilon$ anına kadar vardır ve sınır orada geçerlidir.
:::

::: solution exr:kam-diophantine-measure
$R > 0$'ı sabit tutun ve $B_R$, $0$ etrafındaki $R$ yarıçaplı yuvar olsun. $\gamma > 0$ için $E_\gamma$, bir $z \ne 0$ için $\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$ olan bütün $\nu \in B_R$'lerin kümesi olsun.

Bir $z$ için bu $\nu$'ler iki paralel hiperdüzlem arasındaki bir dilimdedir. Dilimin kalınlığı, $2\gamma\lvert z\rvert^{-\tau}$'nun $z$'nin Öklid uzunluğuna bölümüdür, dolayısıyla en çok $2\gamma\lvert z\rvert^{-\tau - 1}$'dir. $B_R$'deki parçası, öteki kenarları $2R$ olan döndürülmüş bir kutudadır ve hacmi en çok $2\gamma\lvert z\rvert^{-\tau - 1}(2R)^{n - 1}$'dir.

$\lvert z\rvert = m$ ise bir eleman $\pm m$'dir ve öteki elemanların en çok $2m + 1 \le 3m$ değeri vardır. Demek ki böyle en çok $2n\,3^{n - 1}m^{n - 1}$ tane $z$ vardır. Bütün hacimlerin toplamı en çok şudur:
$$ C_R\,\gamma , \qquad C_R = 4n(6R)^{n - 1}\sum_{m = 1}^\infty m^{n - 2 - \tau} . $$
$\tau > n - 1$ olduğundan toplam yakınsar. Hacmi $v$ olan döndürülmüş bir kutu, kenarları eksenlere paralel olan ve toplam hacmi en çok $2v$ olan sonlu sayıda kutuyla örtülebilir. Demek ki $E_\gamma$'nın, toplam hacmi $2C_R\gamma$ olan kutularla sayılabilir bir örtüsü vardır.

$B_R$'de @eq:kam-diophantine koşulunu hiçbir $\gamma$ için sağlamayan bir vektör, her $\gamma > 0$ için $E_\gamma$'dadır. Demek ki bu vektörlerin kümesi sıfır ölçülüdür (@rem:mult-measure-zero). Bütün küme, $R = 1, 2, 3, \dots$ üzerinden birleşimdir. Sıfır ölçülü kümelerin sayılabilir bir birleşimi sıfır ölçülüdür: $k$ numaralı kümeyi toplam hacmi $2^{-k}\eta$ olan kutularla örtün.
:::

::: solution exr:kam-resonance-pendulum
*1. iddia.* Hamilton denklemleri $\varphi' = \nu(I)$ ve $I' = \varepsilon cz\sin\langle z, \varphi\rangle$'dir. Demek ki $I'$'nün yönü $z$'dir ve $I = I_* + Jz$, $J' = \varepsilon c\sin\psi$ ile, doğru üzerinde kalır. $G(J) = H_0(I_* + Jz)$ olsun. O zaman $\psi' = \langle z, \nu(I_* + Jz)\rangle = G'(J)$'dir. Bunlar, $\mathcal{K} = G(J) + \varepsilon c\cos\psi$ için $\psi' = \partial\mathcal{K}/\partial J$ ve $J' = -\partial\mathcal{K}/\partial\psi$ denklemleridir. Ayrıca $G'(0) = \langle z, \nu(I_*)\rangle = 0$ ve $G''(0) = a$'dır ve Taylor formülü @eq:kam-pendulum eşitliğini verir.

*2. iddia.* $J = 0$ ve $\sin\psi = 0$ olan noktalar denge noktalarıdır. $\cos\psi = \sigma = \pm1$ ile, $\psi$'nin $u$ sapması için doğrusal kısım $u' = aJ$, $J' = \varepsilon c\sigma u$'dur. Demek ki $u'' = \varepsilon ac\sigma u$'dur. $\sigma = -\operatorname{sign}(ac)$ için bu, frekansı $\sqrt{\varepsilon\lvert ac\rvert}$ olan bir osilatördür. $a$ ve $-\varepsilon c\sigma$'nın işaretleri aynı olduğundan orada $\mathcal{K}$'nin kesin bir minimumu ya da maksimumu vardır. Demek ki bu noktanın yakınındaki yörüngeler kapalı eğrilerdir ve nokta bir merkezdir. Öteki işaret için nokta bir eyer noktasıdır.

*3. iddia.* $a > 0$ varsayabiliriz, çünkü aksi hâlde $-\mathcal{K}$'yi alırız. Eyer noktasında $c\cos\psi = \lvert c\rvert$ ve $J = 0$'dır. $\mathcal{K}$'nin ondan geçen düzeyi şudur:
$$ G(J) - G(0) = \varepsilon(\lvert c\rvert - c\cos\psi) =: u , \qquad 0 \le u \le 2\varepsilon\lvert c\rvert . $$
$0$'ın yakınında $G$ fonksiyonu, minimumu $J = 0$'da olmak üzere, kesin dışbükeydir. Demek ki küçük $\varepsilon$ için her $u > 0$, $0$'ın yakınında tek bir $J_+ > 0$'a ve tek bir $J_- < 0$'a aittir. $G(J) - G(0) = \frac12aJ^2(1 + O(J))$'den $J_\pm = \pm\sqrt{2u/a} + O(u)$ elde ederiz. $J_+ - J_-$ genişliği $u$ ile büyür. En büyük değeri, merkezin üzerinde, $u = 2\varepsilon\lvert c\rvert$'dedir ve $2\sqrt{4\varepsilon\lvert c\rvert/a} + O(\varepsilon) = 4\sqrt{\varepsilon\lvert c/a\rvert} + O(\varepsilon)$'dur.
:::

::: solution exr:kam-kolmogorov
Üreteç fonksiyon, türevler $\varphi$'de olmak üzere, şunları verir:
$$ I = I' + \varepsilon\Bigl( \frac{\partial X}{\partial\varphi} + \xi + \frac{\partial\langle Y, I'\rangle}{\partial\varphi} \Bigr) , \qquad \varphi' = \varphi + \varepsilon Y(\varphi) . $$
Küçük $\varepsilon$ için bu, birim dönüşüme yakın bir simplektik dönüşüm tanımlar. $\partial_\nu = \langle\nu, \partial/\partial\varphi\rangle$ yazın ve $I$'yı $H$'de yerine koyun. Sınırlı $I'$ için, $O(\varepsilon^2)$ farkıyla,
$$ H = \langle\nu, I'\rangle + \tfrac12\langle QI', I'\rangle + \varepsilon\bigl( \partial_\nu X + \langle\nu, \xi\rangle + A \bigr) + \varepsilon\Bigl\langle\partial_\nu Y + Q\Bigl( \frac{\partial X}{\partial\varphi} + \xi \Bigr) + B, \; I'\Bigr\rangle + \varepsilon R , $$
burada $R = \langle QI', \partial\langle Y, I'\rangle/\partial\varphi\rangle$, $I'$'ye göre kuadratiktir.

*$X$'in seçimi.* $\bar A$, $A$'nın ortalaması olsun. $\partial_\nu X = -(A - \bar A)$'yı çözün. Pürüzsüz bir fonksiyonun Fourier katsayıları $\lvert z\rvert$'nin her kuvvetinden daha hızlı azalır. Demek ki @prop:kam-homological gereğince bir çözüm vardır. Her mertebeden türevler için aynı kestirim, $X$'in pürüzsüz olduğunu gösterir.

*$\xi$ ve $Y$'nin seçimi.* $\partial_\nu Y = -Q(\partial X/\partial\varphi + \xi) - B$ gerekir. Sol tarafın ortalaması $0$'dır. Demek ki $\xi$ şunu sağlamalıdır:
$$ \bar Q\xi = -\overline{Q\,\partial X/\partial\varphi} - \bar B , $$
burada üst çizgiler ortalamalardır. $\bar Q$ tersinir olduğundan bunun bir çözümü vardır ve bunu kullandığımız tek yer burasıdır. O zaman $Y$ vardır ve önceki gibi pürüzsüzdür.

Şimdi $E' = \varepsilon(\bar A + \langle\nu, \xi\rangle)$ ile $H = E' + \langle\nu, I'\rangle + \frac12\langle QI', I'\rangle + \varepsilon R + O(\varepsilon^2)$'dir. Burada $Q$ ve $R$, $\varphi = \varphi' + O(\varepsilon)$'un fonksiyonlarıdır. Onları $\varphi'$'nün fonksiyonları olarak yazarsak, $\varepsilon$ mertebesinde yalnızca $I'$'ye göre kuadratik terimler değişir. Demek ki kuadratik kısım, $Q' = Q + O(\varepsilon)$ ile, $\frac12\langle Q'(\varphi')I', I'\rangle$'dür ve $I'$ içermeyen terimler ile $I'$'ye göre doğrusal terimler $O(\varepsilon^2)$'dir. Küçük $\varepsilon$ için $\bar Q'$ hâlâ tersinir olduğundan adım yinelenebilir.
:::

::: solution exr:kam-poincare
(a) Kanonik koordinatlarda $\{F, H\} = \sum_j(\partial_{\varphi_j}F\,\partial_{I_j}H - \partial_{I_j}F\,\partial_{\varphi_j}H)$'dir. $0$ mertebesi $\langle\nu(I), \partial F_0/\partial\varphi\rangle = 0$ verir. Demek ki $F_0$, $\varphi + t\nu(I)$ yörüngeleri boyunca sabittir. $\nu(I)$ rezonanssızsa bu yörüngeler torda yoğundur (@prop:larn-weyl) ve bu $I$'da $\partial F_0/\partial\varphi = 0$'dır. $\nu$ dönüşümü bir yerel difeomorfizmadır ve rezonanssız vektörler yoğundur. Demek ki rezonanssız $I$'lar $D$'de yoğundur ve süreklilik gereğince her yerde $\partial F_0/\partial\varphi = 0$'dır.

(b) $1$ mertebesi $\langle\nu, \partial F_1/\partial\varphi\rangle - \langle\partial F_0/\partial I, \partial H_1/\partial\varphi\rangle = 0$ verir. İndisi $z$ olan Fourier katsayısı $i\langle z, \nu\rangle f_z - i\langle z, \partial F_0/\partial I\rangle h_z = 0$'dır.

(c) $\nu(I)$, $\langle z, \nu(I)\rangle = 0$ ve $z \ne 0$ ile rezonanslı olsun. (b) ve $h_z(I) \ne 0$ gereğince $\langle z, \partial F_0/\partial I\rangle = 0$'dır da. Demek ki $\mathbb{R}^2$'nin $\nu(I)$ ve $\partial F_0/\partial I$ vektörlerinin ikisi de aynı $z \ne 0$ vektörüne diktir ve doğrusal bağımlıdırlar. Dolayısıyla bütün rezonanslı $I$'larda $\det(\partial H_0/\partial I, \partial F_0/\partial I) = 0$'dır. Bunlar @prop:larn-resonant-dense gereğince yoğundur, dolayısıyla determinant $D$ üzerinde $0$'dır. $F_0$ ve $H_0$ yalnızca $I$'ya bağlı olduğundan $dF_0$ ve $dH_0$ her yerde bağımlıdır. Demek ki $F$ serisi, $\varepsilon \to 0$ için $H$'den bağımsız olan ikinci bir integral değildir.

(d) $H_1(\varphi) = \sum_{z \in \mathbb{Z}^2}e^{-\lvert z\rvert}\cos\langle z, \varphi\rangle$ alın. $z$ ve $-z$ için terimler eşittir, dolayısıyla $h_z = e^{-\lvert z\rvert} > 0$'dır. Katsayılar üstel olarak azalır, dolayısıyla seri sanal kısımları küçük olan karmaşık $\varphi$ için yakınsar ve $H_1$ analitiktir.
:::

::: solution exr:kam-compute-rotor
Adımları `examples/C8/kam` içindeki `Rotor` fonksiyonu yapar. Resimler @fig:kam-rotor-small ve @fig:kam-rotor-large şekilleridir. $K = 0.5$ için en büyük $\lvert p\rvert$, $1.44$ ile $1.47$ arasındadır. Başlangıcın $10^{-9}$ kadar değişmesi, $40$ darbeden sonraki noktayı $10^{-6}$'dan az değiştirir. $K = 2$ için en büyük $\lvert p\rvert$, bizim hesabımızda, $50$'den fazladır. $40$ darbeden sonra iki yörüngenin ortak hiçbir yanı yoktur ve uzaklıkları $1$'den fazladır. Demek ki sizin değeriniz bizimkinden farklı olacaktır: yuvarlama hataları başlangıçtaki bir değişiklik gibi etki eder. Uyuşan şey, bir bütün olarak resim ve $p$'nin büyüdüğü olgusudur.
:::

::: solution exr:kam-lean
Mathlib'deki teorem, $0 < b \le N$ ve $\lvert bx - m\rvert \le 1/(N + 1)$ olan $m$ ve $b$ tam sayılarını verir. $a = -m$ alırız.

```lean
example (x : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ a b : ℤ, 0 < b ∧ b ≤ N ∧ |a + b * x| ≤ 1 / (N + 1) := by
  obtain ⟨m, b, hb, hbN, h⟩ := Real.exists_int_int_abs_mul_sub_le x hN
  refine ⟨-m, b, hb, hbN, ?_⟩
  have e : ((-m : ℤ) : ℝ) + b * x = b * x - m := by push_cast; ring
  rw [e]
  exact h
```
:::
