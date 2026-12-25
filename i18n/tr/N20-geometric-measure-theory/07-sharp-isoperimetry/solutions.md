---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/solutions.md
source_hash: "540b22b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:isop-opening
1. Eşittirler. Uzunluklar $s$ ile çarpılırsa $A$ ve $L^2$'nin her ikisi de $s^2$ ile çarpılır.
2. Diskten başka hiçbir şeklin en iyi olmadığını ispatlar. Buna ek olarak, en iyi bir şeklin var olması gerekir.
3. Uzunluğu $\ell$ ve yarıçapı $\varepsilon$ olan ince bir silindirin çevresi $2\pi\varepsilon\ell + 2\pi\varepsilon^2$'dir. $\ell = \frac{1}{\varepsilon}$ için bu $2\pi$'ye yakındır ve çap $\infty$'a gider.
:::

::: answer chk:isop-steiner
1. Açık izdüşümün üzerinde her kesitte iki aralık vardır, dolayısıyla $N(z) = 4$ olur. Kesitin uzunluğu $v(z) = 4\sqrt{1 - z^2}$'dir. Dolayısıyla $E^s = \{ |t| < 2\sqrt{1 - z^2} \}$, yarı eksenleri $1$ ve $2$ olan bir elipstir. Çevresi $9.688$'dir ve $P(E) = 4\pi = 12.566$ olur.
2. Yarıçapı $1$ olan ve merkezleri $\{t = 0\}$ ekseni üzerinde bulunan iki disk. Yalnızca disklerin yüksekliği değişir.
3. Son kestirimde: $\int |g - g_\varepsilon| \to 0$ olması için $g = 1_{\{v > 0\}}$ integrallenebilir olmalıdır.
:::

::: answer chk:isop-inequality
1. Hepsi. Sınır üzerinde $T \cdot \nu_E = 1$ olur ve $DT = \frac1r I$ matrisinin köşegen elemanları eşittir.
2. Düzgün yoğunluk için $S_f$ özdeşliktir. $4xy$ için $f_1(x) = 2x$ olur. Dolayısıyla $S_1 = x^2$ ve $S_2 = \frac{1}{2x} \int_0^y 4xs \, ds = y^2$ olur.
3. $E$ kümesi eşitlikle birlikte verilmiştir. Böyle kümelerin var olduğu bilinir, çünkü yuvarlar eşitliği verir.
:::

::: answer chk:isop-brunn-minkowski
1. $A + B$, kenarı $1 + b$ ve alanı $(1 + b)^2$ olan bir karedir. Karekök $1 + b = |A|^{1/2} + |B|^{1/2}$'dir, dolayısıyla eşitlik vardır.
2. $B$ boşsa $A + B$ boştur ve $0 \ge |A|^{1/n}$ iddiası $|A| > 0$ için yanlıştır.
3. $B$'nin ötelenmesi $\frac{|B^+|}{|B|} = \theta^+$ oranını vermelidir. Oran $0$'dan $1$'e gider ve aralarındaki her değeri alır, çünkü süreklidir.
:::

::: answer chk:isop-sobolev
1. $u$'ya ait olan $g$ fonksiyonu için $\{u > t\}$ üzerinde Hölder eşitsizliği ve $\{u > t\}$ için izoperimetrik eşitsizlik. Hemen her $t > 0$ için her ikisi de eşitlik olmalıdır.
2. $\lVert u \rVert_2^2 = 2\pi \int_0^1 (1 - r)^2 r \, dr = \frac\pi6$ ve $\int |\nabla u| = \pi$ olur. İddia $0.7236 \le 0.2821 \cdot \pi = 0.8862$'dir.
3. Hayır. Sol taraf $(2 |B|)^{(n-1)/n}$, sağ taraf ise $\frac{2 P(B)}{n \omega_n^{1/n}} = 2 |B|^{(n-1)/n}$'dir.
:::

::: answer chk:isop-rearrangement
1. $u^* = 1_{A^*} + 1_{B^*}$; burada $A^*$ ve $B^*$, $0$ etrafındaki, hacimleri $|A|$ ve $|B|$ olan açık yuvarlardır.
2. Hepsi. Düzey kümeleri kürelerdir, $|\nabla u|$ bunların her biri üzerinde sabittir ve $\{u > 0\}$ üzerinde hemen her yerde $\nabla u \ne 0$ olur.
3. Bir küme $2$ ile ölçeklenirse özdeğer $4$'e bölünür. Dolayısıyla $\lambda_1(U) \ge \frac{\pi j_{0,1}^2}{4} = 4.54$ olur.
:::

::: answer chk:isop-first-variation
1. $\operatorname{div}_E X = n - 1$ ve $X \cdot \nu_E = r$ olur. Türevler $(n - 1) P(B(0, r))$ ve $r P(B(0, r)) = n |B(0, r)|$'dir. Bu, $P(B(0, (1 + t) r)) = (1 + t)^{n-1} P(B(0, r))$ ile uyuşur.
2. Hayır. Dış çember üzerinde $H = \frac12$'dir; iç çember üzerinde ise halkanın dış normali $0$'a doğru bakar, dolayısıyla $H = -1$ olur.
3. Merkezi $a$ olan birinci yuvarın yakınında $X = x - a$, merkezi $b$ olan ikincinin yakınında $X = -\mu (x - b)$ olsun. Düzlemde $2\pi = \mu \cdot 8\pi$ için hacim değişmez, dolayısıyla $\mu = \frac14$ olur. Çevrenin türevi $2\pi - \frac14 \cdot 4\pi = \pi \ne 0$'dır. $\mathbb{R}^n$ içinde aynı şey $\mu = 2^{-n}$ ile işler ve türev $(n - 1) n \omega_n (1 - \frac12)$'dir.
:::

::: answer chk:isop-neighbors
1. $W$, $B(0, 2)$ diskidir ve $P_f(W) = 2 \cdot 4\pi = 8\pi$ olur.
2. @prop:isop-functions içinde; orada Knothe dönüşümünün hedef üzerinde bir tersi olmalıdır. Eşitlik için $P(W) < \infty$ verir.
3. Alanlar eşittir, dolayısıyla şekil simetriktir ve $r_1 = r_2$ olur. O hâlde $\frac{1}{r_3} = 0$ olur ve duvar bir doğru parçasıdır.
:::

::: answer chk:isop-computing
1. Kesitlerin uzunluğu $0 \le x \le 1$ için $x$, $1 \le x \le 2$ için $2 - x$'tir. Dolayısıyla köşeleri $(0, 0), (1, -\frac12), (2, 0), (1, \frac12)$ olan eşkenar dörtgeni elde ederiz. Çevre $2 + 2\sqrt2 = 4.828$'den $2\sqrt5 = 4.472$'ye iner.
2. @thm:isop-steiner çevrenin artmadığını söyler. Dönmeler çevreyi değiştirmez.
3. Çokgen $2$ ile ölçeklenir, dolayısıyla özdeğer $4$'e bölünür. Bu, $\frac{18.59}{4} = 4.65$ verir.
:::

## Alıştırmalar

::: solution exr:isop-rectangle
$A = ab$ ve $L = 2(a + b)$ ile sayı $\frac{\pi ab}{(a + b)^2}$ olur. $b \to 0$ için $0$'a gider. $a = b$ için $\frac\pi4 = 0.785$'tir.
:::

::: solution exr:isop-best-rectangle
$\sqrt{ab} \le \frac{a + b}{2} = \frac L4$ olur, dolayısıyla $A = ab \le \frac{L^2}{16}$. Eşitlik yalnızca $a = b$ için vardır. Dolayısıyla kenarı $\frac L4$ olan kare en iyisidir.
:::

::: solution exr:isop-parallelogram
$y \in (0, h)$ yüksekliğindeki kesit, uzunluğu $b$ olan bir aralıktır. Dolayısıyla yeni küme, bir sıfır kümesi farkıyla $\{ |x| < \frac b2, \ 0 < y < h \}$ dikdörtgenidir. $s \ne 0$ ise çevre $2b + 2h\sqrt{1 + s^2}$'den $2b + 2h$'ye iner. Kesitler zaten aralıktı. Dolayısıyla @thm:isop-steiner içindeki son koşul eşitlik için yeterli değildir.
:::

::: solution exr:isop-segments
$A + B = \{ sp + tq : 0 \le s, t \le 1 \}$, $p$ ve $q$'nun gerdiği paralelkenardır. Alanı $|\det(p, q)|$'dur. Teorem yalnızca $|A + B| \ge 0$ olduğunu söyler, çünkü $|A| = |B| = 0$'dır. Dolayısıyla toplam, sınırdan çok daha büyük olabilir.
:::

::: solution exr:isop-wirtinger
Hız $1$'dir, dolayısıyla $2\pi = \int (x'^2 + y'^2)$ olur. Buradan şu elde edilir:
$$ 2\pi - 2\mathcal{A} = \int \big( x'^2 + y'^2 - 2xy' \big) \, d\theta = \int (x'^2 - x^2) \, d\theta + \int (y' - x)^2 \, d\theta . $$
Birinci integral @thm:fwrk-wirtinger gereğince en az $0$'dır, çünkü $x$'in ortalaması $0$'dır.

Basit kapalı bir eğrinin uzunluğu $L$ olsun. Eğriyi $2\pi$ uzunluğuna ölçekleyin, hızı $1$ olan parametreyi kullanın ve eğriyi $\int x = 0$ olacak şekilde öteleyin. Green formülü gereğince $\mathcal{A}$, eğrinin iki yönünden biri için alandır. Dolayısıyla $2A \le 2\pi$ olur; bu da $L = 2\pi$ için $4\pi A \le L^2$ demektir. Bu biçim ölçekleme altında değişmez.

Eşitlik için her iki integral de $0$'dır. Wirtinger eşitsizliğindeki eşitlik durumu gereğince $x = a \cos \theta + b \sin \theta$ olur. O hâlde $y' = x$, $y = a \sin \theta - b \cos \theta + c$ verir. Bu, merkezi $(0, c)$ olan bir çemberdir. Yarıçapı $1$'dir, çünkü uzunluk $2\pi$'dir.
:::

::: solution exr:isop-constants
$n = 2$ için oran $\frac{2\sqrt\pi}{2\sqrt2} = \sqrt{\pi/2} = 1.2533$'tür. $n = 3$ için $\kappa_3 = 3 \big( \frac{4\pi}{3} \big)^{1/3} = 4.8360$ olur ve oran $\frac{4.8360}{3.4641} = 1.3960$'tır. Genel olarak $\omega_n = \frac{\pi^{n/2}}{\Gamma(\frac n2 + 1)}$'dir. Stirling formülü gereğince $\Gamma \big( \frac n2 + 1 \big)^{1/n}$ bölü $\sqrt{\frac{n}{2e}}$, $1$'e gider. Dolayısıyla
$$ \frac{\kappa_n}{2\sqrt n} = \frac{\sqrt n}{2} \, \omega_n^{1/n} \to \frac{\sqrt n}{2} \cdot \sqrt{\frac{2\pi e}{n}} = \frac{\sqrt{2\pi e}}{2} = 2.0664 . $$
Demek ki N11'in basit ispatı en çok, bütün boyutlarda sınırlı kalan bir çarpan kaybeder.
:::

::: solution exr:isop-concave
$K_t \subset \mathbb{R}^{n-1}$, $t$ yüksekliğindeki kesit olsun ve $K_s$ ile $K_t$ boş olmasın. $K$ dışbükey olduğundan $0 < \lambda < 1$ için $(1 - \lambda) K_s + \lambda K_t \subset K_{(1 - \lambda) s + \lambda t}$ olur. $\mathbb{R}^{n-1}$ içinde @thm:isop-brunn-minkowski ve hacmin ölçeklenmesi gereğince şu elde edilir:
$$ v \big( (1 - \lambda) s + \lambda t \big)^{1/(n-1)} \ge (1 - \lambda) v(s)^{1/(n-1)} + \lambda v(t)^{1/(n-1)} . $$
:::

::: solution exr:isop-box
$e_i$'ye ortogonal olan iki yüzün her birinin alanı $\frac{|E|}{a_i}$'dir. Dolayısıyla @prop:lag-am-gm gereğince şu elde edilir:
$$ P(E) = 2 |E| \sum_i \frac{1}{a_i} \ge 2n |E| \Big( \prod_i \frac{1}{a_i} \Big)^{1/n} = 2n |E|^{(n-1)/n} . $$
Eşitlik yalnızca bütün kenarlar eşitse, yani bir küp için vardır. Birim yuvar, kenarı $2$ olan bir küpün içindedir. Dolayısıyla $\omega_n \le 2^n$ ve $\kappa_n = n \omega_n^{1/n} \le 2n$ olur. Kutular için olan sınır, bütün kümeler için olan sınırdan daha güçlüdür.
:::

::: solution exr:isop-extremal
*$w = |u|$ fonksiyonu.* $p = \frac{n}{n-1}$ olsun. @thm:isop-sobolev ispatı $\lVert w \rVert_p \le \frac{1}{\kappa_n} |Dw|(\mathbb{R}^n) \le \frac{1}{\kappa_n} |Du|(\mathbb{R}^n)$ olduğunu gösterir, dolayısıyla her iki adımda da eşitlik geçerlidir. @eq:isop-layers içinde $g = w^{p-1} / \lVert w \rVert_p^{p-1}$ alın. İlk terim $\lVert w \rVert_p$'dir ve sonuncusu da aynı sayıdır. Dolayısıyla hemen her $t > 0$ için $A_t = \{w > t\}$ kümesi şunları sağlar:
$$ \int_{A_t} g \, dx = |A_t|^{1/p} \qquad \text{ve} \qquad P(A_t) = \kappa_n |A_t|^{(n-1)/n} . $$
$|A_t| > 0$ olan böyle bir $t$'yi sabit tutalım. Birinci denklem, $1_{A_t}$ ve $g$ için Hölder eşitsizliğindeki eşitliktir. @thm:lsp-holder gereğince $g^n$ hemen her yerde $1_{A_t}$'nin bir katıdır. Dolayısıyla $w$, $A_t$ üzerinde bir tek $c > 0$ değerini alır ve başka yerlerde $0$'dır. İkinci denklem ve @thm:isop-equality, $A_t$'nin bir sıfır kümesi farkıyla bir $B$ yuvarı olduğunu gösterir.

*İşaret.* Dolayısıyla ayrık $A^\pm$ kümeleri ile $u = c (1_{A^+} - 1_{A^-})$ ve $|(A^+ \cup A^-) \Delta B| = 0$ olur. @thm:fper-coarea gereğince $|Du|(\mathbb{R}^n) = c P(A^+) + c P(A^-)$ olur. @thm:isop-inequality ile birlikte $u$ için eşitlik şunu verir:
$$ \big( |A^+| + |A^-| \big)^{1/p} \ge |A^+|^{1/p} + |A^-|^{1/p} . $$
$a, b > 0$ ve $p > 1$ için $(a + b)^{1/p} < a^{1/p} + b^{1/p}$ olur. Dolayısıyla iki kümeden biri bir sıfır kümesidir ve hemen her yerde $u = \pm c \, 1_B$ olur.
:::

::: solution exr:isop-lp
Katmanlı pasta formülü gereğince $\int |u|^p = \int_0^\infty p t^{p-1} |\{|u| > t\}| \, dt$ olur. $u^*$'ın üst düzey kümelerinin ölçüleri aynıdır, dolayısıyla normlar eşittir.

İkinci iddia için $u, v \ge 0$ alabiliriz, çünkü $\big| |u| - |v| \big| \le |u - v|$ olur. Önce $p > 1$ olsun. $a, b \ge 0$ sayıları için şu geçerlidir:
$$ \big( (a - b)^+ \big)^p = p (p - 1) \int_0^\infty \int_0^\infty \tau^{p-2} \, 1_{\{ a > s + \tau, \ b \le s \}} \, ds \, d\tau . $$
Gerçekten de $a > b$ ve $\tau < a - b$ için $s$'lerin kümesi, uzunluğu $a - b - \tau$ olan bir aralıktır ve $\int_0^c \tau^{p-2} (c - \tau) \, d\tau = \frac{c^p}{p(p-1)}$ olur. $A = \{u > s + \tau\}$ ve $B = \{v > s\}$ olsun. O hâlde
$$ |\{ u > s + \tau, \ v \le s \}| = |A| - |A \cap B| \ge |A| - \min(|A|, |B|) = |\{ u^* > s + \tau, \ v^* \le s \}| . $$
Son adım geçerlidir, çünkü $u^*$ ve $v^*$'ın üst düzey kümeleri $0$ etrafındaki yuvarlardır, dolayısıyla biri öbürünü içerir. İntegral alırız ve $\int ((u^* - v^*)^+)^p \le \int ((u - v)^+)^p$ buluruz. $u$ ile $v$'nin yerlerini değiştirin ve toplayın. $p = 1$ için $(a - b)^+ = \int_0^\infty 1_{\{a > s \ge b\}} \, ds$ eşitliğini aynı şekilde kullanın.
:::

::: solution exr:isop-product
Tonelli teoremi gereğince $\int uv = \int_0^\infty \int_0^\infty |\{u > s\} \cap \{v > t\}| \, ds \, dt$ olur. Kesişimin ölçüsü en çok $\min(|\{u > s\}|, |\{v > t\}|)$'dir. $u^*$ ve $v^*$ için iki küme $0$ etrafındaki yuvarlardır, dolayısıyla bu minimum kesişimin ölçüsüdür. Buradan $\int uv \le \int u^* v^*$ elde edilir.
:::

::: solution exr:isop-rope
Bölgeyi kıyıya göre yansıtın. Bölge ile görüntüsünün birlikte, uzunluğu en çok $2L$ olan bir sınırı vardır, çünkü kıyı içeridedir. Bölgenin alanı $A$ ise $n = 2$ için @thm:isop-inequality, $4\pi \cdot 2A \le (2L)^2$ verir, dolayısıyla $A \le \frac{L^2}{2\pi}$ olur. Merkezi kıyıda ve yarıçapı $\frac L\pi$ olan bir yarım diskin alanı $\frac\pi2 \cdot \frac{L^2}{\pi^2} = \frac{L^2}{2\pi}$'dir. @thm:isop-equality gereğince yalnızca bu türden yarım diskler eşitliği verir. En iyi bölgenin alanı, ipin kıyı olmadan çevrelediği $\frac{L^2}{4\pi}$ alanının iki katıdır.
:::

::: solution exr:isop-random
$1$ ile $5$ arasındaki tohumlar için bölümler $0.9944$, $0.9992$, $0.9997$, $0.9990$ ve $0.9916$'dır. L biçimindeki çokgenin kendisi için sayı $\frac{4\pi \cdot 5}{144} = 0.4363$'tür.

Yalnızca iki ekseni kullanırsak, her yönde bir adımdan sonra küme her iki eksene göre simetriktir. Bu, $12$ köşesi olan bir artı işaretidir. Her iki yöndeki kesitleri, orta noktası $0$ olan aralıklardır, dolayısıyla daha fazla adım onu değiştirmez. Çevre hâlâ $12$'dir ve bölüm $0.4363$'tür. Demek ki iki yöndeki hiçbir adımın değiştirmediği bir küme, bir diskten uzak olabilir.
:::

::: solution exr:isop-wulff-max
Bütün $\nu$'ler için $x \cdot \nu < \max(|\nu_1|, |\nu_2|)$ koşulu $|x_1| + |x_2| < 1$ demektir. Bu geçerliyse $x \cdot \nu \le (|x_1| + |x_2|) \max(|\nu_1|, |\nu_2|)$ olur. Karşıtı için $\nu = \frac{1}{\sqrt2} (\pm1, \pm1)$ dört yönünü alın. Dolayısıyla $W$, köşesi üzerinde duran, alanı $2$ olan bir karedir. Üzerlerinde $f = \frac{1}{\sqrt2}$ olan, $\sqrt2$ uzunluğunda dört kenarı vardır, dolayısıyla $P_f(W) = 4 = 2|W|$ olur.

@thm:isop-wulff, $P_f(E) \ge 2\sqrt2 \, |E|^{1/2}$ olduğunu söyler. Birim disk için $P_f = 8 \int_0^{\pi/4} \cos \theta \, d\theta = 4\sqrt2 = 5.657$'dir ve sınır $2\sqrt{2\pi} = 5.013$'tür. Kenarı $1$ olan ve kenarları eksenlere paralel olan kare için $P_f = 4$'tür ve sınır $2.828$'dir. Bu ağırlık için o kare diskten daha kötüdür.
:::

::: solution exr:isop-half-space
$R$, $\partial H$'ye göre yansıma ve $F = E \cup R(E)$ olsun, dolayısıyla $|F| = 2|E|$ olur. $P(E; H) < \infty$ varsayabiliriz. $|X| \le 1$ olan $X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ alalım ve $Y = X + R \circ X \circ R$ olsun. $R \circ X \circ R$'nin diverjansı $(\operatorname{div} X) \circ R$'dir. Dolayısıyla $\int_F \operatorname{div} X = \int_E \operatorname{div} Y$ olur. $|Y| \le 2$ ve $Y_n(x) = X_n(x) - X_n(Rx)$ olur. Dolayısıyla öyle bir $C$ vardır ki $H$ üzerinde $|Y_n(x)| \le C x_n$ olur.

$\varepsilon > 0$ için $\eta_\varepsilon(x) = \min \big( (\frac{x_n}{\varepsilon} - 1)^+, 1 \big)$ olsun. $H$ üzerindeki $\eta_\varepsilon Y$ alanı, $H$ içinde kompakt destekli bir Lipschitz alanıdır ve uzunluğu en çok $2$'dir. Dolayısıyla
$$ 2 P(E; H) \ge \int_E \operatorname{div}(\eta_\varepsilon Y) \, dx = \int_E \eta_\varepsilon \operatorname{div} Y \, dx + \frac1\varepsilon \int_{E \cap \{\varepsilon < x_n < 2\varepsilon\}} Y_n \, dx . $$
Son integralde $\frac1\varepsilon |Y_n| \le 2C$ olur ve $Y$'nin desteği sınırlıdır, dolayısıyla bu integral $\varepsilon$ ile birlikte $0$'a gider. Ondan önceki integral $\int_E \operatorname{div} Y = \int_F \operatorname{div} X$'e gider. $X$ üzerinden supremum $P(F) \le 2 P(E; H)$ verir. @thm:isop-inequality ile şu elde edilir:
$$ P(E; H) \ge \tfrac12 \kappa_n (2|E|)^{(n-1)/n} = 2^{-1/n} \kappa_n |E|^{(n-1)/n} . $$
$E = B(0, r) \cap H$ yarım yuvarı için $F$ kümesi bir sıfır kümesi farkıyla bir yuvardır ve $P(E; H) = \frac12 P(F)$ olur. Dolayısıyla eşitlik vardır.
:::

::: solution exr:isop-double-bubble
Her $\gamma_i$ yayına $p$'den $q$'ya doğru $1$ hızını verin. $\tau_i = \gamma_i'$ olsun, $N_i$ sola doğru $90°$ döndürülmüş $\tau_i$ olsun ve $\gamma_i'' = k_i N_i$ olsun. $\Gamma_1$ sol yay, $\Gamma_3$ duvar ve $\Gamma_2$ sağ yay olsun. Noktalar $X$ alanıyla hareket ederse $\Gamma_i$'nin uzunluğunun türevi $\int \tau_i \cdot (X \circ \gamma_i)' \, ds$ olur. Kısmi integrasyon yaparız. Dolayısıyla toplam uzunluğun türevi şudur:
$$ \delta L = \sum_i \big( X(q) \cdot \tau_i(q) - X(p) \cdot \tau_i(p) \big) - \sum_i \int_{\Gamma_i} k_i \, X \cdot N_i \, ds . $$
$I_i = \int_{\Gamma_i} X \cdot N_i \, ds$ olsun. @eq:isop-volume-variation gereğince sol ve sağ bölgenin alanlarının türevleri $\delta A_1 = I_1 - I_3$ ve $\delta A_2 = I_3 - I_2$'dir. $\delta L$ doğrusal fonksiyoneli, $\delta A_1$ ve $\delta A_2$'nin $0$ olduğu yerde $0$'dır. Dolayısıyla doğrusal cebir gereğince, iki $\lambda_1, \lambda_2$ sayısı ve bütün $X$'ler için $\delta L = \lambda_1 \, \delta A_1 + \lambda_2 \, \delta A_2$ olur.

*Yaylar.* $p$ ve $q$ yakınında $0$ olan ve desteği yalnızca bir yayla kesişen alanlar alın. $-k_1 = \lambda_1$, $-k_3 = \lambda_2 - \lambda_1$ ve $-k_2 = -\lambda_2$ elde ederiz. Dolayısıyla eğrilikler sabittir, her yay bir çemberin ya da bir doğrunun parçasıdır ve $k_1 + k_2 + k_3 = 0$ olur.

*Köşeler.* Şimdi iki taraftaki integraller her $X$ için eşittir. Geriye bütün $X$'ler için $X(q) \cdot \sum_i \tau_i(q) - X(p) \cdot \sum_i \tau_i(p) = 0$ kalır. Dolayısıyla $\sum_i \tau_i(p) = 0$ ve $\sum_i \tau_i(q) = 0$ olur. $|\tau_1 + \tau_2|^2 = |\tau_3|^2 = 1$ eşitliğinden $\tau_1 \cdot \tau_2 = -\frac12$ elde ederiz; öbür çiftler için de aynısı geçerlidir. Dolayısıyla bütün açılar $120°$'dir.

*Yarıçaplar.* Yarıçaplar $r_i = \frac{1}{|k_i|}$'dir. Toplamı $0$ olan üç sayıdan birinin mutlak değeri, öbür ikisinin mutlak değerlerinin toplamıdır. $p$'de duvar, $p$'den $q$'ya giden doğru parçasıyla $\theta$ açısını yapsın. Dış yaylar $\theta + 120°$ ve $\theta - 120°$ açılarını yapar. Üçü de $-180°$ ile $180°$ arasındadır, dolayısıyla $|\theta| < 60°$ olur ve dış açıların işaretleri terstir. Doğru parçasının soluna doğru başlayan bir çember yayı sağa doğru bükülür; sağına doğru başlayan da sola doğru bükülür. Dolayısıyla $k_1$ ve $k_2$'nin işaretleri terstir. $r_1 \le r_2$ olsun. O hâlde $|k_3| = |k_1| - |k_2|$ olur. Bu, @eq:isop-bubble-radii eşitliğidir.
:::

::: solution exr:isop-lean
Bir çarpan $0$ ise sol taraf $0$'dır. Aksi hâlde logaritma içbükeydir, dolayısıyla $\frac1n \sum_i \log a_i \le \log \big( \frac1n \sum_i a_i \big)$ olur. Her iki tarafın üstel fonksiyonunu alın ve $n$ ile çarpın. Mathlib'de ağırlıklı eşitsizlik vardır ve onu $\frac1n$ ağırlıklarıyla kullanırız.

```lean
import Mathlib.Analysis.MeanInequalities

theorem mul_geom_mean_le_sum {ι : Type*} [Fintype ι] [Nonempty ι]
    (a : ι → ℝ) (ha : ∀ i, 0 ≤ a i) :
    Fintype.card ι * (∏ i, a i) ^ (1 / (Fintype.card ι : ℝ)) ≤ ∑ i, a i := by
  have hn : (0 : ℝ) < Fintype.card ι := by exact_mod_cast Fintype.card_pos
  have h := Real.geom_mean_le_arith_mean_weighted Finset.univ
    (fun _ => 1 / (Fintype.card ι : ℝ)) a (fun _ _ => by positivity)
    (by simp [hn.ne']) (fun i _ => ha i)
  rw [Real.finsetProd_rpow _ _ (fun i _ => ha i), ← Finset.mul_sum] at h
  calc Fintype.card ι * (∏ i, a i) ^ (1 / (Fintype.card ι : ℝ))
      ≤ Fintype.card ι * (1 / (Fintype.card ι : ℝ) * ∑ i, a i) :=
        mul_le_mul_of_nonneg_left h hn.le
    _ = ∑ i, a i := by field_simp
```
:::

::: solution exr:isop-fuglede
$a = \int_0^{2\pi} u^2 \, d\theta$ ve $b = \int_0^{2\pi} u'^2 \, d\theta$ olsun. $u = \sum_k c_k e^{ik\theta}$ yazın, dolayısıyla $a = 2\pi \sum_k |c_k|^2$ ve $b = 2\pi \sum_k k^2 |c_k|^2$ olur. $|u| \le \frac1{10}$ olduğundan $a \le \frac{2\pi}{100}$ olur.

*Adım 1: $c_0$ ve $c_{\pm1}$ katsayıları küçüktür.* Alan $\frac12 \int (1 + u)^2 = \pi$'dir, dolayısıyla $\int u = -\frac a2$ ve $2\pi |c_0|^2 = \frac{a^2}{8\pi} \le 0.0025 \, a$ olur. Kütle merkezi $0$'dır, dolayısıyla $\int (1 + u)^3 e^{-i\theta} \, d\theta = 0$ olur. Bu, $3 \int u e^{-i\theta} = -\int (3u^2 + u^3) e^{-i\theta}$ eşitliğini ve şunu verir:
$$ 2\pi |c_1| \le \int \Big( u^2 + \frac{|u|^3}{3} \Big) \, d\theta \le \frac{31}{30} \, a , \qquad 2\pi \big( |c_1|^2 + |c_{-1}|^2 \big) \le \frac1\pi \Big( \frac{31}{30} \Big)^2 a^2 \le 0.0214 \, a . $$

*Adım 2: $a$, yaklaşık $\frac b4$'ten küçüktür.* Öbür katsayılar için $k^2 \ge 4$'tür. Dolayısıyla $b \ge 4 (1 - 0.0025 - 0.0214) \, a \ge 3.9 \, a$ olur.

*Adım 3: uzunluk.* $x \ge 0$ için $\sqrt{1 + x} \ge 1 + \frac x2 - \frac{x^2}{8}$ olur. $\rho = 1 + u$, $0.9 \le \rho \le 1.1$ ve $u'^2 \le 0.01$ ile şu elde edilir:
$$ \sqrt{\rho^2 + u'^2} \ge \rho + \frac{u'^2}{2\rho} - \frac{u'^4}{8 \rho^3} \ge 1 + u + \Big( \frac{1}{2.2} - \frac{0.01}{8 \cdot 0.9^3} \Big) u'^2 \ge 1 + u + 0.452 \, u'^2 . $$
İntegral alırız ve $\int u = -\frac a2 \ge -\frac{b}{7.8}$ kullanırız. Dolayısıyla $P(E) - 2\pi \ge \big( 0.452 - \frac{1}{7.8} \big) b \ge 0.32 \, b \ge \frac b4$ olur.

*Adım 4: farkın alanı.* Şu geçerlidir:
$$ |E \Delta D| = \int_0^{2\pi} \Big| u + \frac{u^2}{2} \Big| \, d\theta \le 1.05 \int_0^{2\pi} |u| \, d\theta \le 1.05 \sqrt{2\pi a} . $$
Dolayısıyla $|E \Delta D|^2 \le 6.93 \, a \le \frac{6.93}{3.9} \, b \le 1.78 \, b \le \frac{1.78}{0.32} (P(E) - 2\pi) \le 8 \, (P(E) - 2\pi)$ olur.
:::
