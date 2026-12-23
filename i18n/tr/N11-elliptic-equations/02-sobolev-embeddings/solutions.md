---
title: "Çözümler"
source: content/N11-elliptic-equations/02-sobolev-embeddings/solutions.md
source_hash: "943ca8b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:esm-opening
Yalnızca $q = 1^* = \frac{2}{2-1} = 2$ için. İkinci eşitsizlikte, @prop:esm-scaling önermesinin ispatındaki $r$'nin $1 - \frac np + \frac nq$ üssü, $p = q = 2$ için $1 \ne 0$'dır. Demek ki eşitsizlik her $C$ ve her $n$ için yanlıştır.
:::

::: answer chk:esm-sobolev
$u$ sınırlıdır ve desteği kompakttır. $u = 1$ fonksiyonu hiçbir $L^{p^*}(\mathbb{R}^n)$'de değildir, dolayısıyla bölemeyiz. Ayrıca $u$ doğrular boyunca $0$'a yakınsamadığından @eq:esm-lines onun için yanlıştır.
:::

::: answer chk:esm-morrey
$|z|^{-(n-1)p'}$'nün $B_R$ üzerindeki integrali. $p = n$ için kuvvet $-n$'dir ve integral sonsuzdur. Bu bir rastlantı değildir: $p = n \ge 2$ için $W^{1,n}(\mathbb{R}^n)$'de sınırlı olmayan fonksiyonlar vardır, örneğin düzlemde bir kesme fonksiyonu çarpı $\log\log \frac{e}{|x|}$.
:::

::: answer chk:esm-domains
$1 \le q \le 4$ için $H^1(U) \subset L^q(U)$'dur. $H^2(U)$ için $kp = 4 = n$'dir, dolayısıyla bütün $q < \infty$ için $H^2(U) \subset L^q(U)$'dur. $H^3(U)$ için $\frac np = 2$ bir tam sayıdır ve $m = 0$'dır. Demek ki her $\gamma < 1$ için $H^3(U) \subset C^{0,\gamma}(\bar U)$'dur.
:::

::: answer chk:esm-compactness
Düzlemde $p = n = 2$'dir ve gömme her $q < \infty$ için kompakttır. Uzayda $6 = 2^*$'dır ve gömme kompakt değildir: @eq:esm-bubbles kabarcıklarını $U$'da küçük bir yuvarın içine koyun.
:::

::: answer chk:esm-poincare
$x \to \frac{\pi x}{L}$ değişken değiştirmesiyle, @eq:esm-wirtinger eşitsizliğinden $C = \frac L\pi$. Küme bir Lipschitz bölgesidir, ama bağlantılı değildir.
:::

::: answer chk:esm-limit
$\frac32$ kuvveti. $n \to \infty$ için $\frac{n}{n-1}$ kuvveti $1$'e yakınsar.
:::

::: answer chk:esm-best-constant
$\frac{\Gamma(4)}{\Gamma(2)} = 6$ ve $\pi n (n-2) = 8\pi$'dir, dolayısıyla $S_4 = \frac{6^{1/4}}{\sqrt{8\pi}} = \frac{1.5651}{5.0133} = 0.3122$'dir. Fonksiyon $u = (1 + |x|^2)^{-1}$'dir: $a = 1$ ve $b = 1$.
:::

::: answer chk:esm-computing
Noktalar $e^{i/m}$'dir. Yeni fonksiyonun $i$ numaralı noktadaki değeri, eski fonksiyonun $i + 1$ numaralı noktadaki değeridir. Toplamlarda yalnızca terimin numarası değişir ve iki toplam da @eq:esm-scaling eşitliklerindekiyle aynı çarpanları alır: $t = e^{1/m}$ ile bunlar $t^{-n}$ ve $t^{p-n}$'dir. Bu çarpanların $p^*$ ve $p$ mertebeli kökleri eşittir.
:::

## Alıştırmalar

::: solution exr:esm-pairs
$2$, $\frac32$, $6$, $4$ ve $\frac{15}{2}$. $\frac12 = \frac1p - \frac1n$'den $p = \frac{2n}{n+2}$ elde ederiz. Bu, $n \ge 2$ için en az $1$'dir.
:::

::: solution exr:esm-holder-plane
$\gamma = 1 - \frac24 = \frac12$. $W^{2,4}(U)$ için $k - \frac np = 2 - \frac12 = \frac32$'dir, dolayısıyla $m = 1$ ve $\gamma = \frac12$'dir: uzay $C^{1,1/2}(\bar U)$'dur.
:::

::: solution exr:esm-h1-space
@thm:esm-sobolev ve @eq:esm-between gereğince, $2 \le q \le 6$ için.

*$q < 2$.* $\frac34 < a \le \frac{3}{2q}$ ile $u = (1 + |x|^2)^{-a}$ olsun. O zaman $4a > 3$ ile $u^2 \le |x|^{-4a}$'dır, dolayısıyla $u \in L^2$'dir ve gradyan daha da hızlı azalır. Ama büyük $|x|$ için $u^q$'nun büyüklüğü, $2aq \le 3$ ile $|x|^{-2aq}$'dur, dolayısıyla $u \notin L^q$'dur.

*$q > 6$.* $0$'ın yakınında $1$ olan bir $\chi$ kesme fonksiyonuyla ve $\frac3q \le a < \frac12$ ve $a > 0$ ile $u = \chi(x) |x|^{-a}$ olsun. @prop:esb-powers ve @lem:esb-leibniz gereğince $u \in H^1(\mathbb{R}^3)$'tür ve $aq \ge 3$, $u \notin L^q$ verir.
:::

::: solution exr:esm-interval
$u \in H^1(0, L)$ ve $(0, \pi)$ üzerinde $v(y) = u(\frac{Ly}{\pi})$ olsun. Ortalamalar aynıdır, $\int_0^\pi (v - v_{(0,\pi)})^2 \, dy = \frac\pi L \int_0^L (u - u_U)^2 \, dx$ ve $\int_0^\pi v'^2 \, dy = \frac L\pi \int_0^L u'^2 \, dx$'tir. Demek ki @eq:esm-wirtinger, $C = \frac L\pi$ verir. $u = \cos \frac{\pi x}{L}$ ve katları için eşitlik vardır.
:::

::: solution exr:esm-box
1. $i$ yönündeki gölge, hacmi $\prod_{j \ne i} a_j$ olan bir kutudur. Bütün gölgelerin çarpımında her $a_j$, $n - 1$ kez geçer. Demek ki çarpım $(a_1 \cdots a_n)^{n-1} = |E|^{n-1}$'dir.
2. Hacim $\frac{4\pi}{3}$'tür ve her gölge, alanı $\pi$ olan bir disktir. Sol taraf $\frac{16\pi^2}{9} = 17.55$, sağ taraf $\pi^3 = 31.01$'dir.
:::

::: solution exr:esm-plane
@eq:esm-lines gereğince $|u(x_1, x_2)| \le \frac12 \int |\partial_1 u(s, x_2)| \, ds =: g(x_2)$ ve $|u(x_1, x_2)| \le \frac12 \int |\partial_2 u(x_1, t)| \, dt =: f(x_1)$'dir. Demek ki $u^2 \le f(x_1) \, g(x_2)$'dir ve Tonelli teoremi gereğince şu geçerlidir:
$$ \int u^2 \, dx \le \int f \, dx_1 \int g \, dx_2 = \frac14 \int |\partial_1 u| \, dx \int |\partial_2 u| \, dx . $$
$ab \le \frac14 (a + b)^2$ ve $|\partial_1 u| + |\partial_2 u| \le \sqrt2 \, |\nabla u|$ ile sağ taraf en çok $\frac{1}{16} \cdot 2 \, \lVert \nabla u \rVert_{L^1}^2 = \frac18 \lVert \nabla u \rVert_{L^1}^2$'dir.
:::

::: solution exr:esm-strip
$S$, aralarındaki uzaklık $1$ olan iki paralel doğrunun arasındadır, dolayısıyla $d = 1$ ile @prop:psv-poincare birinci iddiayı verir.

*Gömme.* $Q_j = (j, j+1) \times (0, 1)$ olsun. $p = n = 2$ ile @thm:esm-embedding gereğince, bütün $j$'ler için tek bir $C$ ile $\lVert u \rVert_{L^q(Q_j)} \le C \lVert u \rVert_{H^1(Q_j)}$'dir. $q \ge 2$ olduğundan, $a_j \ge 0$ olan $a_j^{q/2}$ terimlerinin bir toplamı en çok $(\sum_j a_j)^{q/2}$'dir. Demek ki $\int_S |u|^q \le C^q \sum_j \lVert u \rVert_{H^1(Q_j)}^q \le C^q \lVert u \rVert_{H^1(S)}^q$'dur.

*Kompakt değil.* $Q_0$ üzerinde bir $\varphi \ne 0$ test fonksiyonu ve $u_k(x) = \varphi(x_1 - k, x_2)$ alın. Dizi $H_0^1(S)$'de sınırlıdır ve $j \ne k$ için $\lVert u_j - u_k \rVert_{L^q}^q = 2 \lVert \varphi \rVert_{L^q}^q$'dur. Hiçbir alt dizi bir Cauchy dizisi değildir.
:::

::: solution exr:esm-nash
@eq:esm-between içinde $a = 1$, $q = 2$ ve $b = 2^* = \frac{2n}{n-2}$ alın. $\frac12 = \theta + (1 - \theta) \frac{n-2}{2n}$'den $\theta = \frac{2}{n+2}$ elde ederiz. @thm:esm-sobolev ile şu geçerlidir:
$$ \lVert u \rVert_{L^2} \le \lVert u \rVert_{L^1}^{2/(n+2)} \big( K_{n,2} \lVert \nabla u \rVert_{L^2} \big)^{n/(n+2)} . $$
Bunun $\frac{n+2}{n} = 1 + \frac2n$ kuvvetini alın. $u(rx)$ için sol tarafın çarpanı $r^{-\frac n2 (1 + \frac2n)} = r^{-n/2 - 1}$'dir. Sağ tarafınki $r^{1 - n/2} \cdot r^{-n \cdot \frac2n} = r^{-1 - n/2}$'dir.
:::

::: solution exr:esm-zero-set
$Z$ üzerinde hemen her yerde $|u - u_U| = |u_U|$'dur. Demek ki şu geçerlidir:
$$ |Z| \, |u_U|^p = \int_Z |u - u_U|^p \, dx \le \lVert u - u_U \rVert_{L^p(U)}^p . $$
$u_U$ sabit fonksiyonunun normu $|U|^{1/p} |u_U| \le \big( \frac{|U|}{|Z|} \big)^{1/p} \lVert u - u_U \rVert_{L^p(U)}$'dur. Minkowski eşitsizliği gereğince $\lVert u \rVert_{L^p(U)} \le \lVert u - u_U \rVert_{L^p(U)} + |U|^{1/p} |u_U|$'dur. Şimdi @eq:esm-poincare-wirtinger eşitsizliğini kullanın.
:::

::: solution exr:esm-differentiable
1. Koordinatları rasyonel olan her $c$ vektörü için, yerel integrallenebilir $|\nabla u - c|^p$ fonksiyonuna uygulanan @thm:ldiff-lebesgue-differentiation, hemen her $x$ için $|\nabla u(z) - c|^p$'nin $B_r(x)$ üzerindeki ortalamasının $|\nabla u(x) - c|^p$'ye yakınsadığını söyler. Bunun bütün bu $c$'ler için geçerli olduğu bir $x$ alın. $\varepsilon > 0$ için $|\nabla u(x) - c| < \varepsilon$ olan bir $c$ seçin. $|a + b|^p \le 2^p (|a|^p + |b|^p)$ gereğince $|\nabla u(z) - \nabla u(x)|^p$'nin ortalamalarının üst limiti en çok $2^{p+1} \varepsilon^p$'dir. Bu, her $\varepsilon$ için geçerlidir ve $|B_r| = \omega_n r^n$'dir.
2. $\chi$, $B_2(x)$ üzerinde $\chi = 1$ olan bir kesme fonksiyonu olsun. O zaman $\chi w \in W^{1,p}(\mathbb{R}^n)$'dir ve $|y - x| = r < 1$ iken $\chi w$ için Morrey eşitsizliği yalnızca $B_{2r}(x)$'i kullanır; orada $\nabla (\chi w) = \nabla u - \nabla u(x)$'tir. $w(x) = 0$ ve $\gamma = 1 - \frac np$ olduğundan şu geçerlidir:
$$ |w(y)| \le C r^{1 - n/p} \Big( \int_{B_{2r}(x)} |\nabla u(z) - \nabla u(x)|^p \, dz \Big)^{1/p} = C r \Big( r^{-n} \int_{B_{2r}(x)} |\nabla u(z) - \nabla u(x)|^p \, dz \Big)^{1/p} . $$
1\. madde gereğince bu $o(r)$'dir ve bu, türevin tanımıdır.
:::

::: solution exr:esm-radial
1. $u$ radyal bir test fonksiyonu, yani $r = |x|$'in bir fonksiyonu olsun. O zaman $u(r)^2 = -2 \int_r^\infty u u' \, ds$'dir ve integralde $r \le s$ olması şunu verir:
$$ r^{n-1} u(r)^2 \le 2 \int_r^\infty |u u'| \, s^{n-1} \, ds \le \frac{2}{n \omega_n} \int_{\mathbb{R}^n} |u| \, |\nabla u| \, dx \le \frac{2}{n \omega_n} \lVert u \rVert_{L^2} \lVert \nabla u \rVert_{L^2} . $$
$u \in H$ için, $H^1$'de $u_j \to u$ olan ve hemen her yerde yakınsayan radyal $u_j$ test fonksiyonları alın.
2. $u_j \in H$ ile $\lVert u_j \rVert_{H^1} \le M$ olsun. 1\. madde gereğince $|x| > R$ için $|u_j(x)|^2 \le C M^2 R^{1-n}$'dir, dolayısıyla $\int_{|x| > R} |u_j|^q \, dx \le (C M^2 R^{1-n})^{(q-2)/2} M^2$'dir. $q > 2$ ve $n \ge 2$ olduğundan bu, $R \to \infty$ için $j$'ye göre düzgün olarak $0$'a yakınsar. $R$ tam sayı olmak üzere her $B_R$ yuvarı üzerinde $H^1(B_R) \to L^q(B_R)$ gömmesi kompakttır (@thm:esm-rellich-kondrachov). Köşegen bir alt dizi bütün bu $R$'ler için $L^q(B_R)$'de yakınsar. Kuyruklar için olan sınırla birlikte bu, $L^q(\mathbb{R}^n)$'de bir Cauchy dizisidir.
3. Sonsuza ötelemeyi kapatır. $q = 2$ için gömme kompakt değildir. Radyal bir $\varphi \ne 0$ test fonksiyonuyla $u_k(x) = k^{-n/2} \varphi(x/k)$ olsun. $L^2$'deki norm sabittir ve gradyan $0$'a yakınsar, dolayısıyla dizi sınırlıdır. Ama $\sup |u_k| \to 0$'dır, dolayısıyla olabilecek biricik limit $0$'dır.
:::

::: solution exr:esm-convex
@thm:esb-meyers-serrin gereğince $u \in C^\infty(K) \cap W^{1,p}(K)$ alabiliriz. $x, y \in K$ için doğru parçası $K$'nin içindedir ve $u(y) - u(x) = \int_0^1 (y - x) \cdot \nabla u(x + t(y-x)) \, dt$ için Hölder eşitsizliği alıştırmanın sınırını verir. Jensen eşitsizliği gereğince şu geçerlidir:
$$ \int_K |u - u_K|^p \, dx \le \frac{1}{|K|} \int_K \int_K |u(x) - u(y)|^p \, dy \, dx \le \frac{d^p}{|K|} \int_0^1 \int_K \int_K |\nabla u(x + t(y - x))|^p \, dy \, dx \, dt . $$
$x$ ile $y$'nin yerini değiştirirsek $t$, $1 - t$ olur. Demek ki $t \le \frac12$ olan parça, $t \ge \frac12$ olan parçaya eşittir. $t \ge \frac12$ ve sabit tutulan $x$ için $z = x + t(y - x) \in K$ koyun. O zaman $dy = t^{-n} dz \le 2^n dz$'dir ve $y$ üzerinden integral en çok $2^n \int_K |\nabla u|^p \, dz$'dir. $x$ üzerinden integral $|K|$ verir. Hepsi birlikte, sağ taraf en çok $\frac{d^p}{|K|} \cdot 2 \cdot \frac12 \cdot 2^n |K| \int_K |\nabla u|^p \, dz$'dir.
:::

::: solution exr:esm-iso-constant
1. Oran $\frac{1}{2\sqrt n} \cdot n \omega_n^{1/n} = \frac{\sqrt n}{2} \, \omega_n^{1/n}$'dir. $n = 2$ için $\frac{\sqrt{2\pi}}{2} = 1.2533$, $n = 3$ için $\frac{\sqrt3}{2} \big( \frac{4\pi}{3} \big)^{1/3} = 1.3960$'tır. $\omega_n = \pi^{n/2} / \Gamma(\frac n2 + 1)$ için Stirling formülü gereğince $\sqrt n \, \omega_n^{1/n} \to \sqrt{2\pi e}$'dir. Demek ki limit $\sqrt{\pi e / 2} = 2.0664$'tür.
2. @thm:esm-sobolev teoreminin ispatı $\lVert u \rVert_{L^{n/(n-1)}} \le \frac12 \prod_i \lVert \partial_i u \rVert_{L^1}^{1/n}$ verir. @prop:esm-isoperimetric önermesinin ispatındaki gibi $u_\varepsilon$ için, $\nabla u_\varepsilon$ formülünün $i$ koordinatı $\lVert \partial_i u_\varepsilon \rVert_{L^1} \le \int_{\partial E} |\nu_i| \, dS$ verir. $\varepsilon \to 0$ olsun. Eksenlere paralel $a_j$ kenarları olan bir kutu için $\int_{\partial E} |\nu_i| \, dS = 2 \prod_{j \ne i} a_j$'dir. Sağ taraf $\big( |E|^{n-1} \big)^{1/n}$'dir, dolayısıyla eşitlik vardır.
:::

::: solution exr:esm-trudinger-sharp
1. Fonksiyon Lipschitz'dir ve küre üzerinde $0$'dır, dolayısıyla $W_0^{1,n}(B_1)$'dedir (@prop:esb-zero-boundary). Gradyanı $|x| < \frac1k$ için $0$'dır, $|x| > \frac1k$ için uzunluğu $(n \omega_n \log k)^{-1/n} |x|^{-1}$'dir. $|x|^{-n}$'nin $\frac1k < |x| < 1$ üzerindeki integrali $n \omega_n \log k$'dir.
2. $|x| < \frac1k$ için $w_k = (n \omega_n)^{-1/n} (\log k)^{1 - 1/n}$'dir. Demek ki şu geçerlidir:
$$ \int_{B_1} \exp(c \, w_k^\beta) \, dx \ge \omega_n \exp \big( c \, (n\omega_n)^{-\beta/n} (\log k)^{\beta(n-1)/n} - n \log k \big) . $$
$\beta \frac{n-1}{n} > 1$ olduğundan üs $\infty$'a gider.
3. Şimdi üs $\big( c \, (n\omega_n)^{-1/(n-1)} - n \big) \log k$'dir. $c > n \, (n \omega_n)^{1/(n-1)}$ için $\infty$'a gider. $n = 2$ için bu $c > 4\pi$'dir. Moser teoremi, integrallerin daha küçük bütün $c$'ler için ve eşitlik için sınırlı olduğunu söyler.
:::

::: solution exr:esm-talenti
1. $u = e^{-s/2} v$'den $r u'(r) = \frac{du}{ds} = e^{-s/2} (v' - \frac v2)$ elde ederiz. $r^2 \, dr = e^{3s} \, ds$ ve $u'^2 = e^{-2s} \cdot e^{-s} (v' - \frac v2)^2$ ile şu geçerlidir:
$$ \int_0^\infty u'^2 r^2 \, dr = \int_{\mathbb{R}} \Big( v' - \frac v2 \Big)^2 ds = \int_{\mathbb{R}} \Big( v'^2 + \frac{v^2}{4} \Big) ds - \int_{\mathbb{R}} v v' \, ds . $$
Son integral $0$'dır: $v = e^{s/2} u$, $s \to -\infty$ için $0$'a yakınsar ve büyük $s$ için $0$'dır. Aynı biçimde $u^6 r^2 \, dr = v^6 \, ds$'dir. Birim küre $4\pi$ çarpanını verir.
2. $g(v)^2 = \frac{v^2}{4} - \frac{v^6}{4m^4}$'tür. Demek ki $A = \int (v'^2 + g(v)^2) \, ds + \frac{B}{4m^4} \ge 2 \int |v'| \, g(v) \, ds + \frac{B}{4m^4}$'tür. $v$ fonksiyonu $0$'dan $m$'ye çıkar ve $0$'a geri döner. Demek ki integral en az $2 \int_0^m g(t) \, dt$'dir. $y = t^2/m^2$ ile bu $\frac{m^2}{2} \int_0^1 \sqrt{1 - y^2} \, dy = \frac{\pi m^2}{8}$'dir ve iki katı $\frac{\pi m^2}{4}$'tür.
3. $z = m^2$ olsun. $\frac{B}{4z^2} + \frac{\pi z}{4}$ fonksiyonunun $z > 0$ üzerindeki minimumu $z^3 = \frac{2B}{\pi}$'dedir. Orada $\frac{B}{4z^2} = \frac{\pi z}{8}$'dir ve değer $\frac{3\pi}{8} z$'dir. Demek ki $A^3 \ge \frac{27\pi^3}{512} \cdot \frac{2B}{\pi} = \frac{27\pi^2}{256} B$'dir. Buradan şu çıkar:
$$ \frac{\lVert u \rVert_{L^6}^6}{\lVert \nabla u \rVert_{L^2}^6} = \frac{4\pi B}{(4\pi A)^3} \le \frac{1}{16\pi^2} \cdot \frac{256}{27\pi^2} = \frac{16}{27\pi^4} . $$
$6$ mertebeli kök $\frac{2^{2/3}}{\sqrt3 \, \pi^{2/3}} = S_3$'tür. 2\. maddede eşitlik $|v'| = g(v)$ gerektirir. Bu, $v = m (\cosh(s - s_0))^{-1/2}$ verir ve o zaman $u$, $b = e^{-s_0}$ ile $(1 + b^2 r^2)^{-1/2}$'nin bir katıdır. Desteği kompakt değildir, ama @ex:esm-extremal örneğindeki limittir.
:::

::: solution exr:esm-rellich
1. $\int_Q u^2 = \int_Q (u - u_Q)^2 + |Q| u_Q^2$ ve $|Q| u_Q^2 = h^{-n} \big( \int_Q u \big)^2$'dir. Küp dışbükeydir ve çapı $h \sqrt n$'dir, dolayısıyla $p = 2$ ile @exr:esm-convex birinci terimi $2^n n h^2 \int_Q |\nabla u|^2$ ile sınırlar.
2. Her ızgaranın sonlu sayıda küpü $\bar U$ ile kesişir, dolayısıyla sayılabilir çoklukta küpe ihtiyacımız vardır. Bunların her biri için $\int_Q u_j$ sayıları sınırlıdır, çünkü $|\int_Q u_j| \le |Q|^{1/2} \lVert u_j \rVert_{L^2}$'dir. Köşegen bir alt dizi hepsi için yakınsar.
3. $\lVert u_j \rVert_{H^1} \le M$ olsun. Genişletilmiş fonksiyonlar $H^1(\mathbb{R}^n)$'dedir. 1\. maddeyi $w = u_j - u_k$ için kullanır ve kenarı $h$ olan ızgaranın $\bar U$ ile kesişen $Q$ küpleri üzerinden toplarız:
$$ \int_U (u_j - u_k)^2 \, dx \le h^{-n} \sum_Q \Big( \int_Q (u_j - u_k) \, dx \Big)^2 + 2^n n h^2 (2M)^2 . $$
$\varepsilon > 0$ için $h$'yi, son terim $\varepsilon$'dan küçük olacak denli küçük seçin. Bu $h$ için sonlu toplam, alt dizi boyunca $j, k \to \infty$ iken $0$'a yakınsar.
:::

::: solution exr:esm-compute-dumbbell
`examples/N11/embeddings` içindeki `Dumbbell(w, 64).FirstNeumann(6)` şunları verir:

| $w$ | $\lambda$ | $\lambda^{-1/2}$ | $\frac{4w}{2 + w/3}$ | $\frac{\lambda}{2w}$ |
| --- | --- | --- | --- | --- |
| $\frac14$ | $0.3653$ | $1.655$ | $0.4800$ | $0.731$ |
| $\frac18$ | $0.2014$ | $2.228$ | $0.2449$ | $0.806$ |
| $\frac1{16}$ | $0.1085$ | $3.035$ | $0.1237$ | $0.868$ |

Özdeğerler, olması gerektiği gibi, @eq:esm-dumbbell sınırının altındadır. $\frac{\lambda}{2w}$ oranı $1$'e doğru büyür. Basit fonksiyonun $w \to 0$ için öngördüğü budur: odalar $\pm 1$ sıcaklıklarındadır ve enerjinin tamamı koridordadır. Koridorun köşeleri yakınsamayı yavaşlatır.
:::

::: solution exr:esm-lean-exponent
Sol tarafı tek bir kesir olarak yazın. Bu kesir, ancak ve ancak $pq - nq + np$ payı $0$ ise $0$'dır ve bu, $q (n - p) = np$ denklemidir.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Linarith

theorem sobolev_exponent (n p q : ℝ) (hp : 0 < p) (hpn : p < n) (hq : 0 < q) :
    1 - n / p + n / q = 0 ↔ q = n * p / (n - p) := by
  have hnp : n - p ≠ 0 := (sub_pos.mpr hpn).ne'
  have hpq : p * q ≠ 0 := (mul_pos hp hq).ne'
  have h : 1 - n / p + n / q = (p * q - n * q + n * p) / (p * q) := by
    field_simp
  rw [h, eq_div_iff hnp, div_eq_zero_iff, or_iff_left hpq]
  constructor <;> intro h1 <;> linarith
```
:::
