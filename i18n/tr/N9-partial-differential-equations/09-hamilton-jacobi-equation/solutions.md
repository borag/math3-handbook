---
title: "Çözümler"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/solutions.md
source_hash: "555608ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:phj-opening
1. İki noktanın da en yakın olduğu $x_1 = 0$ doğrusu üzerinde ve $K$'nin iki noktasında. $K$'nin bir noktasında fonksiyon $|x - y|$'dir ve bunun $x = y$'de türevi yoktur.
2. $u(x) = \frac{x_2}{2}$. O zaman $|\nabla u| = \frac12 = \frac1c$ olur.
:::

::: answer chk:phj-characteristics
1. Burada $F = p_1 + p_2^2$'dir. Demek ki $x_1' = 1$, $x_2' = 2p_2$, $z' = p_1 + 2p_2^2$ ve $p_1' = p_2' = 0$'dır. Bir şerit üzerinde $z' = p_2^2$'dir.
2. $u(x, 0) = x$ için $q_1 = 1$ ve $q_1^2 + q_2^2 = 4$ gerekir, dolayısıyla $q = (1, \sqrt3)$ ya da $q = (1, -\sqrt3)$'tür. $u(x, 0) = 3x$ için $q_1 = 3$ ve $q_2^2 = -5$ gerekirdi, dolayısıyla böyle bir eğim ve bir çözüm yoktur.
:::

::: answer chk:phj-envelopes
1. Koşul $x - \frac{1}{a^2} = 0$'dır, dolayısıyla $a = x^{-1/2}$ ve $u = 2\sqrt x$ olur. Zarf $u = xu' + \frac{1}{u'}$ denklemini çözer.
2. Koşul $x - at = 0$'dır, dolayısıyla $a = \frac xt$ ve $u = \frac{x^2}{t} - \frac{x^2}{2t} = \frac{x^2}{2t}$ olur.
:::

::: answer chk:phj-eikonal
1. Sol normal merkeze bakar ve $\kappa = 1$'dir. Bütün odak noktaları merkezdedir.
2. $\sin \theta_2 = 2 \sin \theta_1 < 1$ gerekir, dolayısıyla $|\theta_1| < 30^\circ$ olur.
:::

::: answer chk:phj-hamilton
1. $x' = p$ ve $p' = -1$. Demek ki $p = p_0 - t$ ve $x = x_0 + p_0t - \frac{t^2}{2}$ olur; bu, düşen bir cismin hareketidir.
2. Bütün zamanlar için. Burada $H' \circ g' = g'$ azalmaz, dolayısıyla @eq:phj-lines doğruları birbirinden uzaklaşır ve @thm:pfo-breaking teoreminin $T$ zamanı sonsuzdur.
:::

::: answer chk:phj-duality
1. $L(q) = \max_p \big( p \cdot (q - b) - \frac12 |p|^2 \big) = \frac12 |q - b|^2$.
2. $q > 0$ için maksimum $p = \log q$'dadır ve $L(q) = q \log q - q$'dur. $q < 0$ için, $p \to -\infty$ iken $pq - e^p \to \infty$ olur. $q = 0$ için $0$ supremumuna ulaşılmaz. $e^p$ fonksiyonu $p \to -\infty$ iken süperlineer değildir.
:::

::: answer chk:phj-hopf-lax
1. $|q| > 2K$ için $L(q) - K|q| = |q| \big( \frac12 |q| - K \big) > 0 = L(0)$'dır.
2. $q = \frac{x - y}{t}$ ile $u = \min_q \big( tL(q) + b \cdot x - tb \cdot q \big) = b \cdot x - t \max_q (b \cdot q - L(q)) = b \cdot x - tH(b)$ olur. @eq:phj-lines karakteristiklerinin eğimi bütün $\xi$'ler için $b$'dir ve $u = b \cdot \xi + t(b \cdot DH(b) - H(b)) = b \cdot x - tH(b)$ verirler.
:::

::: answer chk:phj-uniqueness
1. İkisi de öyledir. Doğrusal fonksiyonların bir minimumunun sabiti $0$'dır, çünkü @eq:phj-semiconcave koşulunun sol tarafı en çok $0$'dır. $\cos x$ için ikinci türev en çok $1$'dir, dolayısıyla $C = 1$ işe yarar.
2. $t > 0$ olan $(0, t)$ noktalarında. Orada sol taraf küçük $z$ için $2|z|$'dir. $|x| = \frac t2$'de köşe yukarı bakar.
:::

::: answer chk:phj-computing
1. $U = \frac12 \sqrt2 = 0.7071$. Bu, değeri $0$ olan iki komşudan geçen doğruya uzaklıktır.
2. $-\infty$'da başlar ve her kesişim sonlu bir sayıdır. Demek ki kesişim her zaman onun başladığı yerin sağındadır.
:::

## Çözümler

::: solution exr:phj-square-hamiltonian
Burada $H(p) = p^2$ ve $H'(p) = 2p$'dir. @eq:phj-lines gereğince $\xi$'den çıkan karakteristik, $p = g'(\xi)$ ile $x = \xi + 2pt$'dir ve $u = g(\xi) + t(2p^2 - p^2) = g(\xi) + p^2t$ olur. $g = x^2$ için $p = 2\xi$ ve $x = \xi(1 + 4t)$'dir, dolayısıyla şu elde edilir:
$$ u = \xi^2 + 4\xi^2t = \xi^2(1 + 4t) = \frac{x^2}{1 + 4t} . $$
Kontrol: $u_t = -\frac{4x^2}{(1 + 4t)^2}$ ve $(u_x)^2 = \frac{4x^2}{(1 + 4t)^2}$.
:::

::: solution exr:phj-quartic
$pq - \frac{p^4}{4}$ fonksiyonu $p^3 = q$'da en büyüktür. Demek ki $L(q) = q^{4/3} - \frac14 q^{4/3} = \frac34 |q|^{4/3}$'tür. Bu, $a = 4$ ve $b = \frac43$ ile @ex:phj-powers örneğidir. İkinci maksimum için, $pq - \frac34 |q|^{4/3}$, $q$'ya göre içbükeydir ve türevi $p - q^{1/3}$'tür; burada kök $q$'nun işaretini taşır. Türev $q = p^3$'te $0$'dır ve değer $p^4 - \frac34 p^4 = \frac{p^4}{4} = H(p)$'dir.
:::

::: solution exr:phj-outside-disc
Çember üzerindeki eğim çembere normaldir ve uzunluğu $1$'dir, dolayısıyla $y$ noktasında $y$ ya da $-y$'dir. Karakteristikler, $u = s$ ile, $x = (1 + s)y$ ya da $x = (1 - s)y$ doğrularıdır. Bu, $u = |x| - 1$ ya da $u = 1 - |x|$ verir. $|x| \ge 1$ üzerinde $C^2$ sınıfından tam iki çözüm vardır. Gerçekten, $\nabla u(y) \cdot y$ çember üzerinde süreklidir ve yalnızca $1$ ve $-1$ değerlerini alır, dolayısıyla işareti değişmez. O zaman @prop:phj-characteristics her ışın üzerinde $u$'yu belirler, çünkü $\pm y$ eğimli karakteristik, pozitif ya da negatif $s$ için, bu ışındır ve bölgede kalır.
:::

::: solution exr:phj-parabola-data
$\frac{(x - y)^2}{2t} + y^2$'yi $y$ üzerinden en küçük yaparız. Türev $\frac{y - x}{t} + 2y$'dir ve $y = \frac{x}{1 + 2t}$'de $0$'dır. O zaman $x - y = \frac{2tx}{1 + 2t}$'dir ve şu elde edilir:
$$ u = \frac{2tx^2}{(1 + 2t)^2} + \frac{x^2}{(1 + 2t)^2} = \frac{x^2}{1 + 2t} . $$
Kontrol: $u_t = -\frac{2x^2}{(1 + 2t)^2}$ ve $\frac12 (u_x)^2 = \frac12 \cdot \frac{4x^2}{(1 + 2t)^2}$. Minimum vardır, çünkü fonksiyon $|y|$ ile birlikte $\infty$'a ıraksar. Lipschitz koşulu yalnızca minimum noktalarının bölgesini sınırlamak için kullanılmıştı.
:::

::: solution exr:phj-exponential
Eksen üzerinde $u = 1$ ve $u_x = 0$'dır, dolayısıyla $u_y = 1$ ya da $u_y = -1$'dir. @thm:phj-local gereğince her seçim, eksenin bir noktasının yakınında bir çözüm verir. $v = \log u$ fonksiyonu eksenin yakınında tanımlıdır, çünkü orada $u > 0$'dır, ve $\nabla v = \frac{\nabla u}{u}$'dur. Demek ki $|\nabla v| = 1$'dir ve eksen üzerinde $v = 0$'dır. Çözümler $v = \pm y$ ve $u = e^y$ ya da $u = e^{-y}$'dir. İki çözüm vardır.
:::

::: solution exr:phj-clairaut-plane
1. Düzlemin gradyanı $(a, b)$'dir ve $xa + yb + f(a, b)$, $u$'dur.
2. @eq:phj-envelope koşulu $(x, y) = -\nabla f(a, b)$'dir. Birinci $f$ için $(a, b) = (x, y)$ ve $u = x^2 + y^2 - \frac12 (x^2 + y^2) = \frac12 (x^2 + y^2)$ verir. İkinci $f$ için $w = \sqrt{1 + a^2 + b^2}$ olsun. O zaman $(x, y) = -\frac{(a, b)}{w}$'dir, dolayısıyla $1 - x^2 - y^2 = \frac{1}{w^2}$ olur ve şu elde edilir:
$$ u = -\frac{a^2 + b^2}{w} + w = \frac1w = \sqrt{1 - x^2 - y^2} . $$
Düzlemler, birim kürenin üst yarısının teğet düzlemleridir.
:::

::: solution exr:phj-smooth-duality
Sabit tutulan $q$ için $p \cdot q - H(p)$ fonksiyonu süreklidir ve $|p| \to \infty$ iken $-\infty$'a ıraksar, dolayısıyla bir $p$ maksimum noktası vardır. Orada $DH(p) = q$'dur. Demek ki $DH$ örtendir. Birebirdir, çünkü $p \ne r$ için şu geçerlidir:
$$ (DH(p) - DH(r)) \cdot (p - r) = \int_0^1 (p - r) \cdot D^2H(r + s(p - r))(p - r) \, ds > 0 . $$
$D^2H$ matrisi tersinirdir, dolayısıyla $P$ tersi $C^1$ sınıfındandır (@thm:inverse-function). Şimdi $L(q) = P(q) \cdot q - H(P(q))$'dur. Türev alırız:
$$ L_{q_i} = P_i + \sum_k \big( q_k - H_{p_k}(P) \big) \frac{\partial P_k}{\partial q_i} = P_i , $$
çünkü $DH(P(q)) = q$'dur. Demek ki $DL = P$'dir, $L$, $C^2$ sınıfındandır ve $D^2L(q) = D^2H(P(q))^{-1}$ olur; bu yine pozitif tanımlıdır. Demek ki $L$ dışbükeydir. Süperlineerdir, çünkü her $M > 0$ için $L(q) \ge M|q| - \max_{|p| = M} H(p)$'dir. Bu yüzden sabit tutulan $p$ için $p \cdot q - L(q)$'nun $q$'ya göre bir maksimumu vardır. Orada $p = DL(q) = P(q)$'dur, dolayısıyla $q = DH(p)$'dir ve değer $p \cdot q - (p \cdot q - H(p)) = H(p)$ olur. 2. madde, $H$ dışbükey olduğundan, $q = DH(p)$ ile sağlanır (@prop:ext-convex-tangent).
:::

::: solution exr:phj-ellipse
$\gamma = (a\cos\theta, b\sin\theta)$ ve $\gamma'$'nün uzunluğu $w = \sqrt{a^2\sin^2\theta + b^2\cos^2\theta}$ olsun. İçeri bakan birim normal $-\frac1w (b\cos\theta, a\sin\theta)$, eğrilik $\frac{ab}{w^3}$'tür. Demek ki odak noktası şudur:
$$ \gamma - \frac{w^2}{ab}(b\cos\theta, a\sin\theta) = \Big( \frac{a^2 - w^2}{a}\cos\theta , \; \frac{b^2 - w^2}{b}\sin\theta \Big) = \Big( \frac{a^2 - b^2}{a}\cos^3\theta , \; -\frac{a^2 - b^2}{b}\sin^3\theta \Big) . $$
Bu nokta $(aX)^{2/3} + (bY)^{2/3} = (a^2 - b^2)^{2/3}$'ü sağlar. Eğriye normal boyunca uzaklık $\frac{w^3}{ab}$'dir. $\sin\theta = 0$ olduğu yerde en küçüktür ve değeri $\frac{b^2}{a}$'dır. Demek ki ilk odak noktaları $\big( {\pm\frac{a^2 - b^2}{a}}, 0 \big)$'dır. $a = 2$ ve $b = 1$ için uzaklık $\frac12$'dir ve noktalar, kalın doğru parçasının uçları olan $(\pm\frac32, 0)$'dır.
:::

::: solution exr:phj-lipschitz-slope
1. Her $y$ için $tL(\frac{x - y}{t}) + g(y)$ değeri en çok $g_1$'li değerdir. Demek ki minimumların sırası da aynıdır.
2. $r = |x - y| > 0$ ve $0 < \lambda < 1$ ile $y' = y + \lambda(x - y)$ olsun. O zaman $|x - y'| = (1 - \lambda)r$ ve $g(y') \le g(y) + K\lambda r$ olur. $y$ bir minimum noktası olduğundan şu geçerlidir:
$$ \frac{r^2}{2t} + g(y) \le \frac{(1 - \lambda)^2r^2}{2t} + g(y) + K\lambda r . $$
Demek ki $(2\lambda - \lambda^2)\frac{r^2}{2t} \le K\lambda r$'dir. $\lambda r$'ye böler ve $\lambda \to 0$ alırız. Bu, $\frac rt \le K$ verir.
:::

::: solution exr:phj-steps
1. $m = 1$ için bu, tanımdır. $m - 1$ adım için doğru olduğunu varsayın. $s = t - \frac tm$ ile @eq:phj-steps gereğince $u(x, t) = \min_{y_{m-1}} \big\{ \frac tm L\big( \frac mt (x - y_{m-1}) \big) + u(y_{m-1}, s) \big\}$ elde ederiz. $u(y_{m-1}, s)$ için, uzunluğu $\frac{s}{m - 1} = \frac tm$ olan $m - 1$ adımlı formülü yerine koyarız.
2. Bir adımda $u(0, 1) = \min_y \{ (y^2 - 1)^2 + 2|y| \}$'dir. $r = |y| \le 1$ için değer $1 + 2r(1 - r) + r^4 \ge 1$'dir, $r \ge 1$ için ise en az $2$'dir. Demek ki $u(0, 1) = 1$'dir ve $y = 0$'da alınır. İki adımla $y_0 = 0$'dan $y_1 = \frac12$'ye gider ve $0$'a geri döneriz. Hızlar $1$ ve $-1$'dir, $L = 0$'dır ve $g(0) = 0$'dır. Demek ki değer $0$'dır ve daha küçük olamaz, çünkü $L$ ve $g$ negatif değildir. Bu yolun ortalama hızı $0$'dır ve $L(0) = 1 > \frac12 L(1) + \frac12 L(-1)$'dir. Dışbükey bir $L$ için dönmek hiçbir zaman işe yaramaz.
:::

::: solution exr:phj-stability
$c = \sup |g - g_1|$ olsun ve bunun sonlu olduğunu varsayın. O zaman $g \le g_1 + c$'dir. Formül $g_1 + c$ ile $v + c$ verir. İspatı buradaki her $H$ için işleyen @exr:phj-lipschitz-slope alıştırmasının 1. maddesi gereğince $u \le v + c$ olur. $g$ ile $g_1$'in yerlerini değiştirir ve $|u - v| \le c$ elde ederiz.

$H$, $C^2$ sınıfından ve düzgün dışbükey olsun. Veriler, $\sup |g - g_1|$ uzaklığıyla, sınırlı Lipschitz $g$ fonksiyonlarıdır. Çözümler, $t = 0$'da sınırlı olan ve @thm:phj-unique teoreminin 2 ve 3. özelliklerine sahip olan Lipschitz fonksiyonlarıdır. Uzaklıkları $\mathbb{R}^n \times [0, \infty)$ üzerinde $\sup |u - v|$'dir ve bu, sınır gereğince sonludur. Her $g$ için tek bir çözüm vardır ve sınır gereğince $g$'ye sürekli bağlıdır.
:::

::: solution exr:phj-semiconcave-data
$y$, $u(x, t)$ için bir minimum noktası olsun. $x + z$ için $y + z$'yi, $x - z$ için $y - z$'yi kullanırız. Üç hız vektörü de $\frac{x - y}{t}$'dir, dolayısıyla $L$'li terimler sadeleşir:
$$ u(x + z, t) - 2u(x, t) + u(x - z, t) \le g(y + z) - 2g(y) + g(y - z) \le C|z|^2 . $$
$L$ için bir üst sınır gerekmez, dolayısıyla $H$ düzgün dışbükey olmak zorunda değildir. @prop:phj-semiconcave içinde üç yolun üçü de aynı $y$'den başlar ve sınırı $H$'nin dışbükeyliği verir.
:::

::: solution exr:phj-oscillator
Denklemler $x' = p$ ve $p' = -x$'tir. $x(0) = \xi$ ve $p(0) = g'(\xi) = 0$ ile $x = \xi\cos t$ ve $p = -\xi\sin t$ elde ederiz. Değer $z' = p^2 - H = \frac12 (p^2 - x^2) = -\frac12 \xi^2\cos 2t$'yi sağlar, dolayısıyla $z = -\frac14 \xi^2\sin 2t = -\frac12 \xi^2\sin t\cos t$ olur. $\xi = \frac{x}{\cos t}$ ile bu şudur:
$$ u(x, t) = -\tfrac12 x^2\tan t . $$
Kontrol: $u_t = -\frac{x^2}{2\cos^2 t}$ ve $\frac12 (u_x^2 + x^2) = \frac12 x^2(\tan^2 t + 1) = \frac{x^2}{2\cos^2 t}$. $t = \frac\pi2$'de bütün karakteristikler $x = 0$'da buluşur ve her $x \ne 0$ için $u(x, t) \to -\infty$ olur. Pürüzsüz çözüm bütün $x$'ler için aynı anda sona erer.
:::

::: solution exr:phj-many-solutions
1. $u_m(x, t) = \min(0, m|x| - m^2t)$. Bunun negatif ve $x \ne 0$ olduğu yerde $u_t = -m^2$ ve $u_x = \pm m$'dir. $|x| > mt$ olduğu yerde $0$'dır. Öteki noktalar üç yarı doğru üzerindedir. $u_m(x, 0) = 0$ ile Lipschitz'dir.
2. Hemen her yerde $u_t = -(u_x)^2 \le 0$'dır. Fubini teoremi gereğince hemen her $x$ için bu, hemen her $t$ için geçerlidir. Böyle bir $x$ için $u(x, \cdot)$ Lipschitz fonksiyonu türevinin integralidir (@thm:ldiff-ftc), dolayısıyla $u(x, t) \le u(x, 0) = 0$ olur. Bu $x$'ler yoğundur ve $u$ süreklidir, dolayısıyla her yerde $u \le 0$'dır.
:::

::: solution exr:phj-hamilton1828
1. $V \in C^2$ ile $\nu = \nabla V$ ise $D\nu = D^2V$ simetriktir. $D\nu$ simetrikse $\nu$ bir yuvar üzerinde kapalı bir alandır ve @thm:poincare-lemma bir $V$ potansiyeli verir. Gradyanı $C^1$ sınıfından olduğundan $V$, $C^2$ sınıfındandır. O zaman $|\nabla V| = |\nu| = 1$'dir. $F = \frac12 (|p|^2 - 1)$ ile @prop:phj-characteristics gereğince karakteristikler $x' = p$ ve $p' = 0$'ı sağlar. Demek ki $\nu(x)$ yönündeki doğrulardır ve $\nu$ her biri boyunca sabittir.
2. $w(x) \in S$, $x$'e ulaşan ışının yansıma noktası olsun. $w$'nin $C^1$ sınıfından olduğunu varsayarız. O zaman, $e = \frac{w - O}{|w - O|}$ ve $e' = \frac{x - w}{|x - w|}$ ile, $V(x) = |w - O| + |x - w|$'dir. Bir $h$ vektörü için $\dot w = Dw(x)h$ olsun; bu, $S$'ye teğettir. $V$'nin $h$ yönündeki türevi şudur:
$$ e \cdot \dot w + e' \cdot (h - \dot w) = e' \cdot h + (e - e') \cdot \dot w = e' \cdot h , $$
çünkü $e - e'$, $S$'ye normaldir. Demek ki $\nabla V = e'$'dür.
3. Aranacak ifade, yansıyan ışınların $V = \text{sabit}$ yüzeylerini dik açılarla kestiğidir. Hamilton'ın bunu türetme yolunu 2. maddeyle karşılaştırın.
:::

::: solution exr:phj-hopf1965
1. $x$'e göre gradyan $p$, $t$'ye göre türev $-H(p)$'dir.
2. Bütün $y$ ve $p$'ler için $tL(\frac{x - y}{t}) \ge p \cdot (x - y) - tH(p)$ ve $g(y) \ge p \cdot y - G(p)$'dir. Toplam $\ge p \cdot x - G(p) - tH(p)$'dir. Demek ki Hopf-Lax değeri her $p$ için en az sağ taraftır. Şimdi $y$ bir minimum noktası, $q = \frac{x - y}{t}$ ve $p = \nabla g(y)$ olsun. $g$ dışbükey olduğundan bütün $r$'ler için $g(r) \ge g(y) + p \cdot (r - y)$'dir, dolayısıyla $G(p) = p \cdot y - g(y)$ olur. $L(q) + H(p) = p \cdot q$ olduğunu ileri sürüyoruz. $q'$ bir vektör ve $0 < \lambda < 1$ olsun. $y - \lambda t(q' - q)$ noktası için hız vektörü $q + \lambda(q' - q)$'dur. $y$'deki minimum ve $L$'nin dışbükeyliği şunu verir:
$$ \lambda t \big( L(q') - L(q) \big) \ge tL(q + \lambda(q' - q)) - tL(q) \ge g(y) - g\big( y - \lambda t(q' - q) \big) . $$
$\lambda t$'ye böler ve $\lambda \to 0$ alırız: $L(q') - L(q) \ge p \cdot (q' - q)$. Demek ki $p \cdot q - L(q)$, $p \cdot q' - L(q')$'nün maksimumudur; bu da $H(p)$'dir. Bu $p$ ile iki eşitsizlik de eşitliktir.
3. Aranacak nokta, $H$ dışbükey olmadığı hâlde formülün hemen her noktada bir çözüm vermesidir. Ana adım kısadır. $u$, $(x, t)$'de türevlenebilir olsun ve $p$ orada bir maksimum noktası olsun. $p \cdot x' - G(p) - t'H(p)$ fonksiyonu en çok $u(x', t')$'dür ve $(x, t)$'de eşitlik sağlanır. Demek ki ikisinin orada türevleri aynıdır, yani $\nabla u = p$ ve $u_t = -H(p)$'dir.
:::

::: solution exr:phj-points
`examples/N9/hopflax/hopflax.go` içindeki `Distance` programı şu sayıları verir.

| $h$ | en büyük hata | hatanın $h \lvert\log h\rvert$'ye oranı | tur sayısı |
| --- | --- | --- | --- |
| $\frac{1}{20}$ | $0.0341$ | $0.228$ | $3$ |
| $\frac{1}{40}$ | $0.0221$ | $0.239$ | $3$ |
| $\frac{1}{80}$ | $0.0136$ | $0.249$ | $3$ |
| $\frac{1}{160}$ | $0.0082$ | $0.258$ | $3$ |

Hata, bir kaynak için olduğu gibi, $h$'nin bir katından biraz daha büyüktür. Tur sayısı büyümez ve son tur yalnızca hiçbir şeyin değişmediğini doğrular. Hata, alt kenar üzerinde $x_1 = 0.54$ yakınında, kaynaklardan uzakta ve ikisine uzaklığın aynı olduğu doğruya yakın bir yerde en büyüktür.
:::

::: solution exr:phj-lean
$p - q$'nun normunun karesi negatif değildir ve `norm_sub_sq_real` onu açar.

```lean
import Mathlib.Analysis.InnerProductSpace.Basic
import Mathlib.Tactic.Linarith

theorem young_half {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (p q : E) : inner ℝ p q ≤ ‖p‖ ^ 2 / 2 + ‖q‖ ^ 2 / 2 := by
  have h := norm_sub_sq_real p q
  linarith [sq_nonneg ‖p - q‖]
```
:::
