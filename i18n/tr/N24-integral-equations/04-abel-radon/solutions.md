---
title: "Çözümler"
source: content/N24-integral-equations/04-abel-radon/solutions.md
source_hash: "8b0f19d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:abeq-opening
1. 1 yüksekliğinden serbest düşüş $\sqrt{2/g} = 0.4515$ saniye sürer. Bu, doğru için $h = 0.5$'teki sayıdır. Orada $S' = \sqrt2$ süreyi $\sqrt2$ çarpanıyla büyütür, yüksekliğin yarısı ise aynı çarpanla küçültür.
2. Hiçbir tel, $\sqrt{2h/g} = 0.4515 \sqrt h$ süresini gerektiren serbest düşüşten hızlı değildir. Bu, $0.4 \sqrt h$'den büyüktür.
3. Hayır. $S(y)$ uzunluğu her $y$ için aynıdır ve @eq:abeq-descent yalnızca $S'$'yü içerir.
:::

::: answer chk:abeq-inversion
1. Burada $\alpha = \frac13$ ve $\sin \frac\pi3 = \frac{\sqrt3}{2}$'dir. @eq:abeq-smooth-data gereğince $u(t) = \frac{\sqrt3}{2\pi} \int_0^t (t - s)^{-2/3} \, ds = \frac{3\sqrt3}{2\pi} \, t^{1/3}$'tür.
2. Evet. $x < \frac12$ için $g(x) = 0$ ve $x \ge \frac12$ için $g(x) = \frac1\alpha (x - \frac12)^\alpha$'dır. Bu, integrallenebilir bir fonksiyonun integralidir, dolayısıyla mutlak süreklidir. Çözüm $x > \frac12$ için $u(x) = \frac{\sin \pi\alpha}{\pi} (x - \frac12)^{\alpha - 1}$ ve $x < \frac12$ için $u(x) = 0$'dır.
3. $J^\beta w = 0$ olsun ve bir $n > \beta$ tam sayısı alın. $J^{n - \beta}$'yı uygulayarak $J^n w = 0$ elde edin. Bu, $n$ kez alınan 1 mertebeli bir integraldir. $n$ kez türev alın: önce $J^{n-1} w = 0$ ve sonunda hemen her yerde $w = 0$ elde edilir.
:::

::: answer chk:abeq-loss
1. $(\pi n)^{-1/2} \ge 0.01$, $n \le \frac{10^4}{\pi}$ için, yani yaklaşık 3183 sayı için geçerlidir. $V$ için koşul $(n - \frac12) \pi \le 100$'dür ve bu, $n \le 32$ için geçerlidir.
2. @thm:abeq-singular-values gereğince $\sum_n s_n^2$ ancak ve ancak $2\beta > 1$ ise yakınsar. Çekirdek aynısını verir: $\frac{1}{\Gamma(\beta)^2} \int_0^1 \int_0^t (t - s)^{2\beta - 2} \, ds \, dt$ ancak ve ancak $2\beta - 2 > -1$ ise sonludur (@thm:cst-hilbert-schmidt-kernel).
3. $\beta = 1$ için $k$ fonksiyonu $x > 0$ için 1, $x \le 0$ için 0'dır. Demek ki $d$, $(-h, 0]$ üzerinde $d = 1$ ve başka yerde 0'dır ve $\lVert d \rVert_1 = h$'dir. İkinci integral 0'dır, dolayısıyla 2 çarpanı yoktur.
:::

::: answer chk:abeq-general
1. @eq:abeq-second-derivative gereğince $\partial_1 L(s, s) = c \int_0^1 (1 - \tau)^{\alpha - 1} \tau^{1 - \alpha} \, d\tau = c \, B(2 - \alpha, \alpha)$'dır. Bu, $c \, \Gamma(2 - \alpha) \Gamma(\alpha) = c \, (1 - \alpha) \frac{\pi}{\sin \pi\alpha}$'dır.
2. $\int_0^t \frac{t - cs}{\sqrt{t - s}} \, ds = 2t^{3/2} - \frac{4c}{3} t^{3/2}$'dir, dolayısıyla $c = \frac32$'dir. Burada $k(t, t) = -\frac t2$, $t = 0$'da 0'dır ve @def:abeq-general buna izin vermez.
3. Denklemi $e^{-\lambda t}$ ile çarpın. $e^{-\lambda t} u(t)$ fonksiyonu için, sağ yanı $f_1(t) = e^{-\lambda t} f(t)$ olan Abel denklemi elde edilir. Demek ki $u(t) = e^{\lambda t} v(t)$'dir; burada $v$, $f_1$ için @eq:abeq-inversion çözümüdür.
:::

::: answer chk:abeq-tautochrone
1. $R = \frac{g T_0^2}{\pi^2}$'dir, dolayısıyla $R$ dört katına çıkmalıdır.
2. Hayır. @eq:abeq-smooth-data gereğince $S'(y) = \frac{c \sqrt{2g}}{\pi} \int_0^y \frac{ds}{\sqrt{y - s}} = \frac{2c \sqrt{2g}}{\pi} \sqrt y$'dir. Bu, küçük $y$ için 1'den küçüktür, ama bir kaydırak için $S' \ge 1$'dir.
3. $\cos \frac{\pi t}{2T_0} = \frac12$, $t = \frac23 T_0$ verir.
:::

::: answer chk:abeq-radial
1. Dairede $r^2 = 1 - (1 - r^2)$'dir ve dönüşüm doğrusaldır. Demek ki $p \le 1$ için $F(p) = 2\sqrt{1 - p^2} - \frac43 (1 - p^2)^{3/2}$'dir.
2. @eq:abeq-radial-transform içinde $t = a\tau$ alın: $2 \int_0^\infty f \big( \frac1a \sqrt{p^2 + t^2} \big) \, dt = a \, F(\frac pa)$.
3. $p \ge \frac12$ için. @eq:abeq-radial-inversion formülünde yalnızca $p \ge r$ olan uzaklıklar vardır.
:::

::: answer chk:abeq-radon
1. Doğru integrali dönüşümü $e^{-\pi p^2}$'dir, dolayısıyla $\frac{F'(p)}{p} = -2\pi e^{-\pi p^2}$'dir. Formül $2 \int_0^\infty e^{-\pi p^2} \, dp = 1 = f(0)$ verir.
2. $q \ge b + |x|$ için. $x$'ten böyle bir uzaklıktaki doğrunun 0'a uzaklığı en az $b$'dir.
3. Hayır. $f$'nin $x$ çevresindeki çemberler üzerindeki $M(r)$ ortalaması küçük $r$ için 0'dır. $q < |x| - 1$ için $F_x(q) = 2 \int M(r) \frac{r \, dr}{\sqrt{r^2 - q^2}}$, $r > q$ olan sabit bir $r$ kümesi üzerindendir ve bu, $q$ ile birlikte artar. Büyük $q$ için $F_x$ fonksiyonu 0'dır, dolayısıyla sonra yeniden azalmalıdır. $\frac{F_x'(q)}{q}$'nun pozitif ve negatif değerleri integralde birbirini götürür.
:::

::: answer chk:abeq-support
1. $g_1(p) = \frac p2 e^{-\pi p^2}$ ve $g_1'(p) = \frac12 (1 - 2\pi p^2) e^{-\pi p^2}$'dir. $p^2 = r^2 + q^2$ ile $\frac{p \, dp}{\sqrt{p^2 - r^2}} = dq$'dur. Demek ki sağ yan şudur:
$$ - \frac{1}{2\pi r} \int_0^\infty (1 - 2\pi r^2 - 2\pi q^2) \, e^{-\pi (r^2 + q^2)} \, dq = - \frac{e^{-\pi r^2}}{2\pi r} \Big( \frac12 - \pi r^2 - \frac12 \Big) = \frac r2 e^{-\pi r^2} . $$
Burada $\int_0^\infty e^{-\pi q^2} \, dq = \frac12$ ve $\int_0^\infty q^2 e^{-\pi q^2} \, dq = \frac{1}{4\pi}$'dir.
2. Hayır. @eq:abeq-even gereğince $-p = Rf(\varphi + \pi, -p) = Rf(\varphi, p) = p$ olması gerekirdi.
3. $r = \frac{p}{\cos \psi}$ ile $\sqrt{r^2 - p^2} = p \tan \psi$ ve $dr = \frac{p \sin \psi}{\cos^2 \psi} \, d\psi$'dir. Demek ki $f_{-2}(r) \frac{r \, dr}{\sqrt{r^2 - p^2}} = \frac{d\psi}{p}$ ve $T_2(\cos \psi) = \cos 2\psi$'dir. İntegral $\frac2p \int_0^{\pi/2} \cos 2\psi \, d\psi = 0$'dır.
:::

::: answer chk:abeq-stability
1. $e^{-2\pi i \sigma \, a \cdot \theta}$ çarpanını. Mutlak değeri 1'dir, dolayısıyla @eq:abeq-stability değişmez.
2. Hayır. $p$ üzerinden integral $1 + \cos 2\varphi$'dir. $m = 0$ için sabit olması gerekirdi.
3. Bu $\varphi$'ler için $\sin^2 \varphi \ge \sin^2 5^\circ$'dir. @eq:abeq-wave gereğince integrallerin büyüklüğü en çok $e^{-256 \pi \sin^2 5^\circ} = 0.0022$'dir.
:::

## Alıştırmalar

::: solution exr:abeq-constant
@eq:abeq-smooth-data gereğince $f = 1$, $u(t) = \frac{\sin \pi\alpha}{\pi} \, t^{\alpha - 1}$ verir; $f = t$ ise $u(t) = \frac{\sin \pi\alpha}{\pi} \int_0^t (t - s)^{\alpha - 1} \, ds = \frac{\sin \pi\alpha}{\pi\alpha} \, t^\alpha$ verir.

Birincisinin kontrolü: $s$ ve $x$'in yerlerinde 0 ve $t$ ile (ve üsler yer değiştirmiş olarak) @eq:abeq-reflection gereğince $\frac{\sin \pi\alpha}{\pi} \int_0^t s^{\alpha - 1} (t - s)^{-\alpha} \, ds = 1$'dir.
:::

::: solution exr:abeq-half-twice
$\Gamma(\frac12) = \sqrt\pi$'dir. Demek ki $(J^{1/2} 1)(t) = \frac{1}{\sqrt\pi} \int_0^t \frac{ds}{\sqrt{t - s}} = 2 \sqrt{\frac t\pi}$'dir. O zaman şu geçerlidir:
$$ (J^{1/2} J^{1/2} 1)(t) = \frac2\pi \int_0^t \frac{\sqrt s}{\sqrt{t - s}} \, ds = \frac{2t}{\pi} \int_0^1 \frac{\sqrt\tau}{\sqrt{1 - \tau}} \, d\tau = \frac{2t}{\pi} \cdot \frac\pi2 = t . $$
Son integral, $\tau = \sin^2 \psi$ ile, $\int_0^{\pi/2} 2 \sin^2 \psi \, d\psi$'dir.
:::

::: solution exr:abeq-ring
Halka, 2 yarıçaplı daireden 1 yarıçaplı dairenin çıkarılmışıdır. Demek ki $F(p)$ iki kirişin farkıdır:
$$ F(p) = 2\sqrt{4 - p^2} - 2\sqrt{1 - p^2} \quad (0 \le p \le 1) , \qquad F(p) = 2\sqrt{4 - p^2} \quad (1 \le p \le 2) , $$
ve $p \ge 2$ için $F(p) = 0$'dır. $0 < p < 1$ için türev $2p \big( \frac{1}{\sqrt{1 - p^2}} - \frac{1}{\sqrt{4 - p^2}} \big) > 0$'dır ve $p > 1$ için fonksiyon azalır. En büyük değer, deliğe teğet olan doğrularda, $F(1) = 2\sqrt3 \approx 3.464$'tür. Merkezde $F(0) = 2$'dir.
:::

::: solution exr:abeq-line-time
Doğrunun $dy$ yüksekliğindeki bir parçasının uzunluğu $\frac{dy}{\sin \vartheta}$'dır. Demek ki $S' = \frac{1}{\sin \vartheta}$'dır ve @eq:abeq-descent, $T(h) = \frac{1}{\sin \vartheta} \int_0^h \frac{dy}{\sqrt{2g(h - y)}} = \frac{1}{\sin \vartheta} \sqrt{\frac{2h}{g}}$ verir. Serbest düşüş $\sqrt{2h/g}$ sürer. Boncuk $\sin \vartheta = \frac12$, yani $\vartheta = 30^\circ$ için iki katı süreye gerek duyar.
:::

::: solution exr:abeq-beta-integral
1. $\tau = \frac{1}{1 + w}$ alın. O zaman $1 - \tau = \frac{w}{1 + w}$ ve $|d\tau| = \frac{dw}{(1 + w)^2}$'dir ve $w$, $(0, \infty)$'u dolaşır. İntegralin altındaki fonksiyon $(1 + w)^\alpha \, w^{\alpha - 1} (1 + w)^{1 - \alpha} (1 + w)^{-2} = \frac{w^{\alpha - 1}}{1 + w}$ olur.
2. $0 < \arg z < 2\pi$ ile $z^{\alpha - 1} = |z|^{\alpha - 1} e^{i(\alpha - 1) \arg z}$ olsun. İntegral yolu, pozitif eksenin üst yanı boyunca $\varepsilon$'dan $A$'ya, $|z| = A$ çemberi boyunca, alt yan boyunca geri ve $|z| = \varepsilon$ çemberi boyunca gider. Alt yanda fonksiyonun ek bir $e^{2\pi i(\alpha - 1)} = e^{2\pi i\alpha}$ çarpanı vardır. Büyük çember üzerinden integralin büyüklüğü en çok $2\pi A \cdot \frac{A^{\alpha - 1}}{A - 1}$'dir; bu, $\alpha < 1$ olduğundan $A \to \infty$ iken 0'a yakınsar. Küçük çember üzerinden integralin büyüklüğü en çok $2\pi\varepsilon \cdot \frac{\varepsilon^{\alpha - 1}}{1 - \varepsilon}$'dur; bu, $\alpha > 0$ olduğundan 0'a yakınsar. $-1 = e^{i\pi}$'deki rezidü $e^{i\pi(\alpha - 1)} = -e^{i\pi\alpha}$'dır. Demek ki $(1 - e^{2\pi i\alpha}) \, I = -2\pi i \, e^{i\pi\alpha}$'dır. $-e^{i\pi\alpha}$'ya bölün:
$$ I = \frac{2\pi i}{e^{i\pi\alpha} - e^{-i\pi\alpha}} = \frac{\pi}{\sin \pi\alpha} . $$
Kesin olması için iki doğrusal parça, açıları $\pm\delta$ olan ışınlar üzerinde alınır ve $\delta \to 0$ limitine geçilir. Fonksiyon, eksenin her yanına kadar sürekli olduğundan buna izin vardır.
:::

::: solution exr:abeq-unbounded
1. $|u| \le M$ ise hemen her $t$ için ve süreklilik gereğince her $t > 0$ için $|f(t)| \le M \int_0^t (t - s)^{-\alpha} \, ds = \frac{M}{1 - \alpha} \, t^{1 - \alpha}$'dır. Bu, $t \to 0$ iken 0'a yakınsar, dolayısıyla $f(0) = 0$'dır.
2. $0 < \gamma < 1 - \alpha$ ile $f(t) = t^\gamma$ alın, örneğin $\gamma = \frac{1 - \alpha}{2}$. @eq:abeq-power-solution gereğince $u(t)$, $t^{\gamma + \alpha - 1}$'in pozitif bir katıdır ve üs negatiftir.
:::

::: solution exr:abeq-other-side
$v(s) = u(1 - s)$ ve $f_1(t) = f(1 - t)$ olsun. $s \to 1 - s$ değişken değiştirmesi denklemi $\int_0^t \frac{v(s)}{(t - s)^\alpha} \, ds = f_1(t)$'ye dönüştürür. @eq:abeq-smooth-data gereğince tam olarak bir çözüm vardır. $f_1(0) = f(1)$ ve $f_1'(s) = -f'(1 - s)$'dir. Geri dönerek şunu elde ederiz:
$$ u(t) = \frac{\sin \pi\alpha}{\pi} \bigg( \frac{f(1)}{(1 - t)^{1 - \alpha}} - \int_t^1 \frac{f'(s)}{(s - t)^{1 - \alpha}} \, ds \bigg) . $$
$f(t) = 1 - t$ için bu, $u(t) = \frac{\sin \pi\alpha}{\pi\alpha} (1 - t)^\alpha$'dır.
:::

::: solution exr:abeq-disc-center
1. Merkezden $q$ uzaklığındaki bütün doğruların integrali $q \le b$ için $F_0(q) = 2c\sqrt{b^2 - q^2}$ ve $q \ge b$ için 0'dır. Demek ki şu geçerlidir:
$$ - \frac1\pi \int_0^b \frac{F_0'(q)}{q} \, dq = \frac{2c}{\pi} \int_0^b \frac{dq}{\sqrt{b^2 - q^2}} = \frac{2c}{\pi} \cdot \frac\pi2 = c . $$
Formül $f(0) = c$ verir. @thm:abeq-radon teoreminin ispatı yalnızca noktanın çevresindeki $M$ ortalamasını gerektirir ve merkez için $M$, $r$'nin fonksiyonu olarak $f$'nin kendisidir. Hemen her $r > 0$ için onun ters çevirme formülünü @pit:abeq-far-lines tuzağından sonraki açıklama verir. 0 noktası için bunu yukarıdaki hesap gösterir.
2. $\frac{2c}{\pi} \arcsin \frac12 = \frac c3$, yani değerin üçte biri.
3. Fonksiyon, 1'deki gibi, yarıçapları $b$ ve $\varepsilon$ olan iki fonksiyonun farkıdır. Demek ki $q \le \varepsilon$ için $F_0(q) = 2c\sqrt{b^2 - q^2} - 2c\sqrt{\varepsilon^2 - q^2}$'dir ve $\varepsilon \le q \le b$ için yalnızca birinci terim vardır. Formül $c - c = 0 = f(0)$ verir.
:::

::: solution exr:abeq-moment-test
1. Merkezin doğruya uzaklığı $|p - a \cdot \theta|$'dır, dolayısıyla $|p - a \cdot \theta| \le \rho$ ise $Rf(\varphi, p) = 2\sqrt{\rho^2 - (p - a \cdot \theta)^2}$'dir. $w$'li terim tek fonksiyon olduğundan $p = a \cdot \theta + w$ ile
$$ \int Rf(\varphi, p) \, dp = 2 \int_{-\rho}^\rho \sqrt{\rho^2 - w^2} \, dw = \pi\rho^2 , \qquad \int p \, Rf(\varphi, p) \, dp = \pi\rho^2 \, a \cdot \theta , $$
olur. Öte yandan $\int f = \pi\rho^2$, $\int x_j f \, dx = \pi\rho^2 a_j$ ve $a \cdot \theta = a_1 \cos \varphi + a_2 \sin \varphi$'dir.
2. Kütle $m = \int Rf(0, p) \, dp$'dir ve öteki açı aynı sayıyı vermelidir. @eq:abeq-moments gereğince kütle merkezi $\frac1m \big( \int p \, Rf(0, p) \, dp, \int p \, Rf(\frac\pi2, p) \, dp \big)$'dir.
3. $\int p^2 e^{-\pi p^2} \, dp = \frac{1}{2\pi}$'dir. Demek ki $m = 1$ için integraller $\frac{\cos \varphi}{2\pi}$ ve $\frac{\cos 3\varphi}{2\pi}$'dir. $1$, $\cos \varphi$, $\sin \varphi$ ve $\cos 3\varphi$ doğrusal bağımsız olduğundan ikincisi $a_1 \cos \varphi + a_2 \sin \varphi$ biçiminde değildir. Demek ki ikinci fonksiyon bir dönüşüm değildir. Birincisi bir dönüşümdür: $(1 + x_1) e^{-\pi |x|^2}$'ye aittir. Doğru üzerinde $x_1 = p \cos \varphi - t \sin \varphi$'dir ve $t$'li terim tek fonksiyondur.
:::

::: solution exr:abeq-parabola
1. Parabolün bir yarısında $x = 2\sqrt{ay}$ ve $x'(y) = \sqrt{\frac ay}$'dir, dolayısıyla $S'(y) = \sqrt{1 + \frac ay}$'dir. @eq:abeq-descent-sine içinde $y = h \sin^2 \psi$ alın:
$$ T(h) = \sqrt{\frac{2h}{g}} \int_0^{\pi/2} \sqrt{1 + \frac{a}{h \sin^2 \psi}} \, \sin \psi \, d\psi = \sqrt{\frac2g} \int_0^{\pi/2} \sqrt{h \sin^2 \psi + a} \, d\psi . $$
2. İntegralin altındaki fonksiyon $h$ ile birlikte artar. $h \to 0$ için $\sqrt a$'ya düzgün yakınsar, dolayısıyla $T(h) \to \sqrt{\frac2g} \cdot \frac\pi2 \sqrt a = \pi \sqrt{\frac{a}{2g}}$'dir. $R = \frac a2$ olan sikloidin süresi budur. Bu sikloit küçük $y$ için parabole yakındır: @eq:abeq-tautochrone-length gereğince uzunluğu $S^2 = 8Ry = 4ay$'yi sağlar, parabol için ise $x^2 = 4ay$'dir.
3. $\sqrt{a + h \sin^2 \psi} \approx \sqrt a \, (1 + \frac{h}{2a} \sin^2 \psi)$'dir ve $\sin^2 \psi$'nin ortalaması $\frac12$'dir. Demek ki $T(h) \approx \pi \sqrt{\frac{a}{2g}} \, (1 + \frac{h}{4a})$'dır. Tabloda $a = 2$'dir ve $h = 0.25$ için bu, $1.0030 \cdot 1.03125 = 1.0344$ verir. Tabloda $1.0337$ vardır.
:::

::: solution exr:abeq-cauchy-function
1. $F(p) = 2 \int_0^\infty \frac{dt}{1 + p^2 + t^2} = \frac{\pi}{\sqrt{1 + p^2}}$.
2. $F'(p) = -\frac{\pi p}{(1 + p^2)^{3/2}}$'dir. $p^2 = r^2 + q^2$ ile $\frac{p \, dp}{\sqrt{p^2 - r^2}} = dq$'dur. $c^2 = 1 + r^2$ alın. @eq:abeq-radial-inversion formülünün sağ yanı şudur:
$$ \int_0^\infty \frac{dq}{(c^2 + q^2)^{3/2}} = \bigg[ \frac{q}{c^2 \sqrt{c^2 + q^2}} \bigg]_0^\infty = \frac{1}{c^2} = \frac{1}{1 + r^2} . $$
:::

::: solution exr:abeq-residues
1. $(p + it)^{-k}$'nin tek kutbu $t = ip$'dedir. Yolu, kutbun bulunmadığı yarı düzlemde $A$ yarıçaplı bir yarım çemberle kapatın: $p > 0$ için alt, $p < 0$ için üst yarı düzlem. Kapalı yol üzerinden integral 0'dır. Yarım çember üzerinde fonksiyonun büyüklüğü en çok $(A - |p|)^{-k}$, uzunluk ise $\pi A$'dır. Demek ki $k \ge 2$ için bu parça 0'a yakınsar ve integral 0'dır.
2. $\frac{1}{p + it} = \frac{p - it}{p^2 + t^2}$'dir ve tek fonksiyon olan parça 0 verir. Demek ki integral $\int_{-L}^L \frac{p \, dt}{p^2 + t^2} = 2 \arctan \frac Lp$'dir ve limit $p > 0$ için $\pi$, $p < 0$ için $-\pi$'dir. $(A - |p|)^{-1} \pi A$ 0'a yakınsamadığından yarım çember şimdi katkı verir.
3. $(z - c)^{-k}$ fonksiyonu, $c$ kadar ötelenmiş $z^{-k}$'dir. Demek ki $c$'den geçmeyen her doğru üzerinden integrali 0'dır. $\frac{1}{z^2} + \frac{1}{(z - 1)^2}$ fonksiyonunun, 0'dan ve 1'den geçmeyen her doğru üzerinden integrali 0'dır.
:::

::: solution exr:abeq-decay
1. Büyük $r$ için @eq:abeq-radial-transform ifadesinde integralin altındaki fonksiyonun büyüklüğü en çok $r^{-1 - \varepsilon}$'un bir katıdır ve $r = p$ yakınında yalnızca $(r - p)^{-1/2}$ tekilliği vardır. $p = 0$ için fonksiyon $f(r)$'dir. Demek ki integral mutlak yakınsar. $H$ fonksiyonu için integrallerin yerini değiştirin. $r > p_1$ için $m = \min(r, p_2)$ olsun. O zaman, $w(r) = 2\sqrt{r^2 - p_1^2} - 2\sqrt{r^2 - m^2}$ ile, şu geçerlidir:
$$ \int_{p_1}^{p_2} |H(p)| \, dp \le \int_{p_1}^\infty |f'(r)| \int_{p_1}^m \frac{2p \, dp}{\sqrt{r^2 - p^2}} \, dr = \int_{p_1}^\infty |f'(r)| \, w(r) \, dr , $$
$r \le p_2$ ise $w(r) = 2\sqrt{r^2 - p_1^2} \le 2\sqrt{p_2^2 - p_1^2}$'dir. $r > p_2$ ise $w$, $r$'ye göre azalır, dolayısıyla aynı sınır geçerlidir. $f'$ integrallenebilir olduğundan integral sonludur. Bu, $H(p)$'nin hemen her $p$ için var olduğunu da gösterir. Fubini teoremi gereğince $\int_{p_1}^{p_2} H(p) \, dp = \int_{p_1}^\infty f'(r) \, w(r) \, dr$'dir. Bu, $A \to \infty$ için şunun limitidir:
$$ \int_{p_1}^A f'(r) \cdot 2\sqrt{r^2 - p_1^2} \, dr - \int_{p_2}^A f'(r) \cdot 2\sqrt{r^2 - p_2^2} \, dr . $$
Kısmi integral alın. Birinci integral $2 f(A) \sqrt{A^2 - p_1^2} - \int_{p_1}^A f(r) \frac{2r}{\sqrt{r^2 - p_1^2}} \, dr$'dir ve $A f(A) \to 0$ olduğundan $-F(p_1)$'e yakınsar. Aynı biçimde ikincisi $-F(p_2)$'ye yakınsar. Fark $F(p_2) - F(p_1)$'dir.
2. $w = p^2$ alın. $r > 0$ için integral $\frac12 \int_{r^2}^{\rho^2} \frac{dw}{\sqrt{(w - r^2)(\rho^2 - w)}} = \frac12 B(\frac12, \frac12) = \frac\pi2$'dir. $r = 0$ için $\int_0^\rho \frac{dp}{\sqrt{\rho^2 - p^2}} = \frac\pi2$'dir.
3. Madde 1 gereğince @eq:abeq-radial-inversion formülünün sağ yanı şudur:
$$ - \frac2\pi \int_r^\infty \frac{p}{\sqrt{p^2 - r^2}} \int_p^\infty \frac{f'(\rho)}{\sqrt{\rho^2 - p^2}} \, d\rho \, dp = - \frac2\pi \int_r^\infty f'(\rho) \int_r^\rho \frac{p \, dp}{\sqrt{(p^2 - r^2)(\rho^2 - p^2)}} \, d\rho . $$
$f'$'nün yerinde $|f'|$ ile son çift katlı integral, işaret dışında, $\int_r^\infty |f'(\rho)| \, d\rho$'dur ve bu sonludur. Demek ki yer değiştirmeye izin vardır. Madde 2 gereğince sonuç, $f(\rho) \to 0$ olduğundan, $-\int_r^\infty f'(\rho) \, d\rho = f(r)$'dir.
4. Gauss fonksiyonu, $\varepsilon = 1$ ile $\frac{1}{1 + r^2}$ fonksiyonu ve gaz sütunu. Sonuncunun türevi $r = 1$'de 0'dır, dolayısıyla fonksiyon $C^1$'dedir. Aynı nedenle $m \ge 2$ olan $(1 - r^2)^m$ fonksiyonları da $C^1$'dedir. Dairedeki $1 - r^2$ fonksiyonunun $r = 1$'de bir köşesi, dairenin ise orada bir sıçraması vardır. Bunlar $C^1$'de değildir.
:::

::: solution exr:abeq-cosine-kernel
1. $X = t^2$, $Y = s^2$ ve $w(Y) = \frac{u(\sqrt Y)}{2\sqrt Y}$ alın. $\int |w| \, dY = \int |u| \, ds$ olduğundan $w \in L^1(0, T^2)$'dir. Denklem şu olur:
$$ \int_0^X \frac{k(X, Y)}{\sqrt{X - Y}} \, w(Y) \, dY = f(\sqrt X) , \qquad k(X, Y) = \cos \big( c \sqrt{X - Y} \big) . $$
$\cos(c\sqrt z) = \sum_n \frac{(-1)^n c^{2n} z^n}{(2n)!}$ serisi $z$'nin bir tam fonksiyonudur. Demek ki $k$ ve $\partial_1 k$ süreklidir ve $k(X, X) = 1$'dir. @thm:abeq-general teoreminin 2. maddesi gereğince en çok bir çözüm vardır ve $f(\sqrt X)$ mutlak sürekliyse çözüm vardır.
2. $a = c \sqrt{x^2 - s^2}$ olsun. $t^2 = s^2 + (x^2 - s^2) \sin^2 \psi$ ile $\sqrt{x^2 - t^2} = \sqrt{x^2 - s^2} \cos \psi$, $\sqrt{t^2 - s^2} = \sqrt{x^2 - s^2} \sin \psi$ ve $t \, dt = (x^2 - s^2) \sin \psi \cos \psi \, d\psi$ elde ederiz. Demek ki integral şudur:
$$ \int_0^{\pi/2} \cosh(a \cos \psi) \cos(a \sin \psi) \, d\psi = \int_0^{\pi/2} \operatorname{Re} \cosh \big( a e^{i\psi} \big) \, d\psi . $$
$\psi$'nin yerine $-\psi$ ya da $\pi - \psi$ koyarsak integralin altındaki fonksiyon değişmez. Demek ki integral, tam çember üzerinden integralin dörtte biridir. Holomorf fonksiyonların ortalama değer özelliği gereğince bu, $\frac14 \cdot 2\pi \cosh 0 = \frac\pi2$'dir.
3. @eq:abeq-cosine-kernel denklemini $\frac{t \cosh(c\sqrt{x^2 - t^2})}{\sqrt{x^2 - t^2}}$ ile çarpın ve $t$ üzerinden 0'dan $x$'e integral alın. $\cos$ ve $\cosh$ çarpanları sınırlıdır ve @eq:abeq-cosine-identity eşitliğinin $c = 0$ durumu gereğince gerisinin $|u|$ ile integrali sonludur. Demek ki integrallerin yerini değiştirebilir ve şunu elde ederiz:
$$ \int_0^x u(s) \, ds = \frac2\pi \int_0^x \frac{t \, \cosh \big( c \sqrt{x^2 - t^2} \big)}{\sqrt{x^2 - t^2}} \, f(t) \, dt . $$
4. $f = 1$ için $v = \sqrt{x^2 - t^2}$ alın. Sağ yan $\frac2\pi \int_0^x \cosh(cv) \, dv = \frac{2 \sinh cx}{\pi c}$'dir. Demek ki $u(x) = \frac2\pi \cosh cx$'tir. Madde 1 gereğince bir çözüm vardır, dolayısıyla çözüm budur.
:::

::: solution exr:abeq-three-space
1. Düzlemin noktaları $y \perp \omega$ ile $p\omega + y$'dir ve 0'a uzaklıkları $r = \sqrt{p^2 + |y|^2}$'dir. Düzlemde kutupsal koordinatlarla $P(\omega, p) = 2\pi \int_0^\infty h(\sqrt{p^2 + \rho^2}) \, \rho \, d\rho = 2\pi \int_{|p|}^\infty h(r) \, r \, dr$'dir. $p > 0$ için bu, $\partial_p P = -2\pi p \, h(p)$ verir, dolayısıyla şu geçerlidir:
$$ h(r) = - \frac{\partial_p P(\omega, r)}{2\pi r} \quad (r > 0) , \qquad h(0) = - \frac{1}{2\pi} \, \partial_p^2 P(\omega, 0) . $$
2. Frekans için $\tau$ yazarız. @eq:abeq-slice eşitliğindeki gibi, Fubini teoremi $\int P(\omega, p) \, e^{-2\pi i p \tau} \, dp = \hat f(\tau\omega)$ verir. Önce $\hat f$'nin integrallenebilir olduğunu gösteririz. $f$ ve $\Delta f$ fonksiyonları kompakt destekli ve süreklidir, dolayısıyla $L^2$'dedir ve $(1 + 4\pi^2 |\xi|^2) \hat f(\xi)$, $f - \Delta f$'nin dönüşümüdür. Cauchy ile Schwarz'ın eşitsizliği gereğince $\int |\hat f| \le \lVert f - \Delta f \rVert_2 \, \big( \int (1 + 4\pi^2 |\xi|^2)^{-2} \, d\xi \big)^{1/2}$'dir. $\mathbb{R}^3$'te son integral sonludur. Ters çevirme formülü (@thm:ftr-inversion) ve kutupsal koordinatlar (@thm:cvar-polar) gereğince şu geçerlidir:
$$ f(x) = \int_{S^2} \int_0^\infty \hat f(\tau\omega) \, e^{2\pi i \tau x \cdot \omega} \, \tau^2 \, d\tau \, d\sigma(\omega) = \frac12 \int_{S^2} \int_{-\infty}^\infty \tau^2 \hat f(\tau\omega) \, e^{2\pi i \tau x \cdot \omega} \, d\tau \, d\sigma(\omega) . $$
$(\tau, \omega)$ ve $(-\tau, -\omega)$ aynı noktayı verdiğinden ikinci biçim geçerlidir. İntegralin altında türev alabildiğimizden $P(\omega, \cdot)$ fonksiyonu kompakt destekli ve $C^2$'dedir. İki kısmi integral, $\partial_p^2 P$'nin dönüşümünün $-4\pi^2 \tau^2 \hat f(\tau\omega)$ olduğunu gösterir. Hemen her $\omega$ için bu, $\tau$'ya göre integrallenebilirdir ve o zaman içteki integral, ters çevirme formülü gereğince $-\frac{1}{4\pi^2} \partial_p^2 P(\omega, x \cdot \omega)$'dır. $\partial_p^2 P$, $p$'ye göre sürekli olduğundan bu her noktada geçerlidir. Bu, @eq:abeq-three-space formülünü verir. Sabitin $f = e^{-\pi |x|^2}$ ve $x = 0$ ile kontrolü: burada $P = e^{-\pi p^2}$, $\partial_p^2 P(\omega, 0) = -2\pi$ ve $\frac{1}{8\pi^2} \cdot 4\pi \cdot 2\pi = 1$'dir.
3. Yalnızca $x$'ten geçen düzlemler ve $x$'e yakın olanlar, çünkü ikinci bir türev yalnızca o yerin yakınındaki değerleri gerektirir. Düzlemde @eq:abeq-radon bütün doğruları gerektirir. Demek ki $\mathbb{R}^3$'te düzlemlerle olan problem, $\mathbb{R}^2$'de doğrularla olandan daha basittir.
:::

::: solution exr:abeq-step
$\beta = 1 - \alpha$ ve $v = Au$ olsun. $0 < t < t + h < 1$ için $v(t + h) - v(t)$ farkı şunların toplamıdır:
$$ \begin{aligned} & \int_t^{t + h} \frac{k(t + h, s) \, u(s)}{(t + h - s)^\alpha} \, ds , \qquad \int_0^t \frac{k(t + h, s) - k(t, s)}{(t + h - s)^\alpha} \, u(s) \, ds , \\ & \int_0^t k(t, s) \Big( \frac{1}{(t + h - s)^\alpha} - \frac{1}{(t - s)^\alpha} \Big) u(s) \, ds . \end{aligned} $$
$|u|$'yu 0 ile genişletin. O zaman her terimin büyüklüğü en çok, $|u|$'nun negatif olmayan bir fonksiyonla evrişimidir. Bu üç fonksiyonun integralleri en çok şunlardır:
$$ \begin{aligned} & M \int_0^h x^{-\alpha} \, dx = \frac{M h^\beta}{\beta} , \qquad M_1 h \int_0^1 x^{-\alpha} \, dx = \frac{M_1 h}{\beta} \le \frac{M_1 h^\beta}{\beta} , \\ & M \int_0^\infty \big( x^{-\alpha} - (x + h)^{-\alpha} \big) \, dx = \frac{M h^\beta}{\beta} . \end{aligned} $$
İkincisinde $t + h - s < 1$'dir; üçüncüsü @prop:abeq-smoothing önermesinin ispatındandır. Young eşitsizliği gereğince şu geçerlidir:
$$ \Big( \int_0^{1 - h} |v(t + h) - v(t)|^2 \, dt \Big)^{1/2} \le C_0 h^\beta \lVert u \rVert_2 , \qquad C_0 = \frac{2M + M_1}{\beta} . $$
Bu, başka bir sabitle @eq:abeq-square-modulus eşitsizliğidir. @thm:abeq-singular-values teoremindeki üst sınırın ispatı $J^\beta$ hakkında başka hiçbir şey kullanmadı. Demek ki $\lVert A - P_N A \rVert \le C_0 N^{-\beta}$'dır. Buna göre $A$, sonlu ranklı operatörlerin bir limitidir ve kompakttır. $n \ge 2$ için $N = n - 1 \ge \frac n2$ alın ve $s_n(A) \le 2^\beta C_0 \, n^{-\beta}$ elde edin. $n = 1$ için Young eşitsizliği $s_1(A) = \lVert A \rVert \le \frac M\beta \le C_0$ verir. Demek ki $C = 2^{1 - \alpha} \, \frac{2M + M_1}{1 - \alpha}$ yeterince büyüktür ve $n^{-\beta} = n^{\alpha - 1}$'dir.
:::

::: solution exr:abeq-convex
1. $K$ boşsa bu açıktır. Değilse $y$, $K$'nin $x$'e en yakın noktası, $\nu = \frac{x - y}{|x - y|}$ ve $e = \frac12 |x - y| > 0$ olsun. $z \in K$ için $y$'den $z$'ye doğru parçası $K$'nin içindedir. Hiçbir noktası $x$'e $y$'den daha yakın değildir, dolayısıyla $\nu \cdot (z - y) \le 0$'dır. $d$, $K$ üzerinde $|z - y|$'nin en büyük değeri ve $R > e$ olsun ve $R$ yarıçaplı, $m = y - (R - e)\nu$ merkezli kapalı daireyi alın. $z \in K$ için şu geçerlidir:
$$ |z - m|^2 = |z - y|^2 + 2(R - e) \, \nu \cdot (z - y) + (R - e)^2 \le d^2 + (R - e)^2 , $$
$d^2 + e^2 \le 2Re$ ise bu en çok $R^2$'dir. Demek ki büyük $R$ için daire $K$'yi içerir. $x = y + 2e\nu$ noktasının $m$'ye uzaklığı $R + e$'dir, dolayısıyla bu nokta dairede değildir.
2. $x \notin K$ olsun ve madde 1'den $m$ merkezli ve $R$ yarıçaplı bir $D$ dairesi alın. $D$'ye değmeyen bir doğru $K$'ye de değmez, dolayısıyla integrali 0'dır. $f(\cdot + m)$ fonksiyonu kompakt destekli ve süreklidir ve $|x| \le R$ kapalı dairesine değmeyen her doğru üzerinden integrali 0'dır. @thm:abeq-support gereğince bu dairenin dışında 0'dır. Demek ki $f(x) = 0$'dır.
3. $\eta$, $\mathbb{R}^2$ üzerinde bir yumuşatıcı (@def:lsp-mollifier) ve $\eta_\varepsilon(y) = \varepsilon^{-2} \eta(\frac y\varepsilon)$ olsun. Demek ki $\eta_\varepsilon \ge 0$ süreklidir, integrali 1'dir ve $|y| > \varepsilon$ için $\eta_\varepsilon(y) = 0$'dır. O zaman $f_\varepsilon = f * \eta_\varepsilon$ kompakt destekli ve süreklidir ve Fubini teoremi gereğince her $\varphi$ ve hemen her $p$ için
$$ Rf_\varepsilon(\varphi, p) = \int_{\mathbb{R}^2} \eta_\varepsilon(y) \, Rf(\varphi, p - y \cdot \theta) \, dy $$
olur. $K$'ye uzaklığı en çok $\varepsilon$ olan noktaların $K_\varepsilon$ kümesi dışbükey ve kompakttır. Bir doğru $K_\varepsilon$'a değmiyorsa ona uzaklığı en çok $\varepsilon$ olan paralel doğrular $K$'ye değmez. Hemen her $\varphi$ için, doğrunun $K$'ye değmediği hemen her $p'$ için $Rf(\varphi, p') = 0$'dır. Böyle bir $\varphi$ için integral, $(\varphi, p)$ doğrusunun $K_\varepsilon$'a değmediği hemen her $p$ için 0'dır. $K_\varepsilon$'a değmeyen doğrular açık bir $(\varphi, p)$ ikilileri kümesi oluşturur ve $Rf_\varepsilon$ süreklidir. Demek ki bu kümenin tamamında $Rf_\varepsilon = 0$'dır. Madde 2 gereğince $K_\varepsilon$'un dışında $f_\varepsilon = 0$'dır. $\varepsilon \to 0$ iken $L^1$ içinde $f_\varepsilon \to f$'dir (@prop:lsp-mollify) ve $K$'nin dışındaki her nokta küçük $\varepsilon$ için $K_\varepsilon$'un dışındadır. Demek ki $K$'nin dışında hemen her yerde $f = 0$'dır.
4. Hayır. $K$, $|x| = 1$ çemberi olsun ve $f$ sürekli ve yalnızca $|x| < 1$ için $f \ne 0$ olsun. $K$'yi kesmeyen bir doğru dairenin dışında kalır, dolayısıyla integrali 0'dır. Ama $|x| < 1$ olan noktalar $K$'de olmadığından $f$'nin $K$'nin dışında 0'dan farklı değerleri vardır.
:::

::: solution exr:abeq-phantom
1. Fantom üç dairenin toplamıdır: 1 yarıçaplı ve 1 değerli, 0.9 yarıçaplı ve $-0.6$ değerli, 0.35 yarıçaplı ve 0.3 değerli. $w < 0$ için $\sqrt w = 0$ sayarak şu geçerlidir:
$$ F(p) = 2\sqrt{1 - p^2} - 1.2 \sqrt{0.81 - p^2} + 0.6 \sqrt{0.1225 - p^2} . $$
2. Program şu sayıları verir. $r = 0.6$'daki değer, bu yarıçapı içeren halkanınkidir.

| $n$ | 32 | 64 | 128 |
| --- | --- | --- | --- |
| hatanın kareler ortalamasının karekökü | 0.0269 | 0.0297 | 0.0245 |
| en büyük hata | 0.1324 | 0.1888 | 0.2679 |
| en büyük hatalı halkanın ortası | 0.3594 | 0.3516 | 0.9023 |
| merkezdeki değer (kesin 0.7) | 0.6984 | 0.6995 | 0.7000 |
| $r = 0.6$'daki değer (kesin 0.4) | 0.4012 | 0.4007 | 0.4003 |

3. En büyük hatalı halka, $f$'nin 0.35 ya da 0.9 yarıçapındaki bir sıçramasını içerir. Böyle bir halkada $f$'nin iki değeri vardır ve program bunların arasında bir sayı verir. Ortada $f$ ikisinden birini alır, dolayısıyla sıçramanın bir parçası büyüklüğünde bir hata kalır. Ne kadar büyük olduğu, sıçramanın halkasındaki yerine bağlıdır ve bu yer $n$ ile değişir. $d$ büyüklüğündeki sıçrama, iç kenardan sayarak, halkanın genişliğinin $x$ kesrinde olsun. İç kenardaki doğrunun bu halkadaki kirişinin yaklaşık $\sqrt x$ kadarı sıçramadan öncedir. Demek ki ortadaki hata $x < \frac12$ için yaklaşık $d\sqrt x$ ve $x > \frac12$ için $d(1 - \sqrt x)$'tir. $n = 32$ ve $n = 64$ için en büyük hata, $d = 0.3$ ve $x = 0.2$ ile $x = 0.4$ olmak üzere, 0.35 yarıçapındadır. $n = 128$ için, $d = 0.6$ ve $x = 0.2$ ile, 0.9'dadır. Bu, 0.134, 0.190 ve 0.268 verir. Demek ki daha büyük bir $n$ daha büyük bir hata bile verebilir. $n$, 20'nin bir katıysa iki sıçrama da iki halkanın arasındadır ve program yuvarlama dışında kesindir. Sıçramalardan uzakta değerler iyidir. Yalnızca birkaç halka kötüdür, dolayısıyla hatanın kareler ortalamasının karekökü en büyük hatadan çok küçüktür.
:::

::: solution exr:abeq-lean
Mathlib'de karmaşık üslü integral `Complex.betaIntegral`'dir. $1 - \alpha$ ve $\alpha$ için `Complex.Gamma_mul_Gamma_eq_betaIntegral`'de $\Gamma(1) = 1$ çarpanı vardır ve sağ yanı `Complex.Gamma_mul_Gamma_one_sub` verir. Gerisi karmaşık kuvvetlerden gerçek kuvvetlere geçiş adımıdır; negatif olmayan bir taban için bu `Complex.ofReal_cpow`'dur.

```lean
import Mathlib.Analysis.SpecialFunctions.Gamma.Beta

open Real

theorem abel_beta (α : ℝ) (h0 : 0 < α) (h1 : α < 1) :
    ∫ τ in (0 : ℝ)..1, τ ^ (-α) * (1 - τ) ^ (α - 1) = π / sin (π * α) := by
  have hs : 0 < ((1 - α : ℝ) : ℂ).re := by
    rw [Complex.ofReal_re]; linarith
  have ht : 0 < ((α : ℝ) : ℂ).re := by
    rw [Complex.ofReal_re]; exact h0
  have key := Complex.Gamma_mul_Gamma_eq_betaIntegral hs ht
  have h2 : ((1 - α : ℝ) : ℂ) + (α : ℂ) = 1 := by push_cast; ring
  rw [h2, Complex.Gamma_one, one_mul, Complex.ofReal_sub, Complex.ofReal_one,
    mul_comm, Complex.Gamma_mul_Gamma_one_sub] at key
  have h3 : Complex.betaIntegral (1 - (α : ℂ)) α =
      ((∫ τ in (0 : ℝ)..1, τ ^ (-α) * (1 - τ) ^ (α - 1) : ℝ) : ℂ) := by
    rw [Complex.betaIntegral, ← intervalIntegral.integral_ofReal]
    refine intervalIntegral.integral_congr fun τ hτ => ?_
    rw [Set.uIcc_of_le zero_le_one] at hτ
    have h4 : (0 : ℝ) ≤ 1 - τ := by linarith [hτ.2]
    simp only [Complex.ofReal_mul, Complex.ofReal_cpow hτ.1, Complex.ofReal_cpow h4]
    push_cast
    ring_nf
  rw [h3] at key
  exact_mod_cast key.symm
```
:::
