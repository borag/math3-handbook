---
title: "Çözümler"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/solutions.md
source_hash: "1835c307"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dhol-opening
1. $(1, \frac12)$ için $\frac{1}{1 - z}$'yi, $(i, -1)$ için $\frac{1}{1 + w}$'yi alın. İkisi de $\Delta^2$ üzerinde holomorftur.
2. $p$'den geçen bir doğru, $v \ne 0$ ile $p + \tau v$ noktalarından oluşur. $\lvert p + \tau v \rvert^2 = 1 + 2 \operatorname{Re}(\tau v_1) + \lvert \tau \rvert^2 \lvert v \rvert^2$'dir. $v_1 \ne 0$ ise bu, küçük bir $\tau$ için 1'den küçüktür. $v_1 = 0$ ise hiçbir zaman 1'den küçük değildir. Demek ki böyle doğru yalnızca $z = 1$'dir.
3. Hayır. $t \to 1$ için $(t, 0)$'daki değerler $h(t) + h(0) = h(t)$'dir ve $\infty$'a yaklaşırlar.
:::

::: answer chk:dhol-definitions
1. $\sqrt z$'nin $V$ üzerinde $g(\frac12) < 0$ olan dalı. $V$'nin alt yarısında $f$ için $\theta$ açısı $2\pi$'ye yakındır, dolayısıyla $f(z)$ orada $-\frac{1}{\sqrt2}$'ye yakındır.
2. Düzlemin bir açık kümesidir, dolayısıyla @prop:dhol-first gereğince bir holomorfluk bölgesidir. Bağlantılı değildir, çünkü merkezler arasındaki uzaklık 3, yarıçapların toplamı 2'dir.
3. $\frac1w$ fonksiyonu $\Omega$ üzerinde holomorftur ve $(0, 0)$ yakınında sınırlı değildir.
:::

::: answer chk:dhol-hull
1. $\{a\}$'dır. $z_j - a_j$ fonksiyonları $a$'da 0'dır, dolayısıyla örtü üzerinde 0'dır.
2. $\{ (z, 0) : \lvert z \rvert \le 1 \}$ diskidir. $z$ ve $w$ fonksiyonları örtünün diskin içinde olduğunu, $f(\cdot, 0)$ için maksimum ilkesi ise diskin tamamının örtüye ait olduğunu gösterir.
3. $\lvert z_0 \rvert < a$ için $\{ (z_0, w) : \lvert w \rvert < 1 \}$ diskinin tamamı $H$'nin içindedir. Maksimum ilkesi ile $z - z_0$ ve $w$ fonksiyonları gereğince örtü $\{ (z_0, w) : \lvert w \rvert \le c \}$'dir. Kompakttır.
:::

::: answer chk:dhol-radius
1. Merkezi 0, yarıçapları $(t, 2t)$ olan polidisk, $2t \le 1$ için $\Delta^2$'nin içindedir. Demek ki $\delta_r(0, 0) = \frac12$'dir. $(0, \frac12)$ merkezi için $\frac12 + 2t \le 1$ gerekir. Demek ki $\delta_r(0, \frac12) = \frac14$'tür.
2. $h^{\lvert \nu \rvert} \partial^\nu f$ fonksiyonu $\mathcal{O}(\Omega)$'ya ait olmalıdır. $K$ üzerindeki sınırı ancak o zaman örtünün $a$ noktasında geçerlidir. Yalnızca sürekli olan bir $h$ fonksiyonu için ispat $a$ hakkında hiçbir şey söylemez.
3. Hayır. @cor:dhol-radius gereğince $\hat K_\Omega$ üzerinde $\delta_r \ge 1$'dir ve $r = (1, \ldots, 1)$ için $\delta_r(z)$ sayısı, $\max_j \lvert z_j \rvert$ normunda tümleyene uzaklıktır.
:::

::: answer chk:dhol-theorem
1. $f(z) = \frac{1}{1 - z}$ fonksiyonunun değerleri $f(z_k) = k$'dir.
2. Son adımda $D_a \subseteq C$ olan bir $a$ rasyonel noktası vardır. $g$'nin, $D_a$'daki $z_j$ noktalarının limitinde her mertebeden sıfırı olsun diye, bu noktalardan sonsuz çoklukta gerekir.
3. Hayır. Örtünün tanımı gereğince örtü üzerinde $\lvert f \rvert \le \max_K \lvert f \rvert$'dir.
:::

::: answer chk:dhol-examples
1. @eq:dhol-by-functions içinde $\Omega = \mathbb{C}^2$, $f_1 = z$ ve $f_2 = zw - 1$ alın.
2. Birinci küme öyledir: $f = zw - 1$'i ve $f \ne 0$ olan kümeyi alın. İkinci küme, bir noktası çıkarılmış $\mathbb{C}^2$'dir. @cor:hart-isolated gereğince üzerindeki bütün fonksiyonlar bu noktaya genişler, dolayısıyla bir holomorfluk bölgesi değildir.
3. Burada $N = \Omega$'dır. $N$'nin $\mathbb{C}^2$'deki kapanışı kapalı bidisktir. $\Omega$'nın bir altkümesi değildir, dolayısıyla $N$, $\Omega$ içinde bir analitik çokyüzlü değildir. @ex:dhol-center gereğince bir holomorfluk bölgesi de değildir.
:::

::: answer chk:dhol-reinhardt
1. Evet. Logaritmalar düzlemindeki küme $2s + t < 0$ yarı düzlemidir. $\sum_k (z^2 w)^k$ serisi, ancak ve ancak $\lvert z \rvert^2 \lvert w \rvert < 1$ ise yakınsar.
2. Ayırma teoremi gerçek bir $\lambda$ verir ve rasyonel sayılar hakkında hiçbir şey söylemez. Onu değiştirebiliriz, çünkü yalnızca sonlu sayıda kesin eşitsizliğin doğru kalması gerekir.
3. $L \subseteq \Omega$ adımı $\Omega$'nın tam olduğunu kullanır. Burada $0 \in L$'dir, ama $0 \notin \Omega$'dır.
:::

::: answer chk:dhol-polynomial
1. $\lvert z \rvert \le 2$ kapalı diski. Tümleyenin sınırlı bileşeni olan $\lvert z \rvert < 1$ örtüye aittir ve $z$ polinomu $\lvert z \rvert \le 2$ verir.
2. Hayır. $z$ ve $w - 1$ polinomları ile maksimum ilkesi gereğince örtüsü $\{ (\zeta, 1) : \lvert \zeta \rvert \le 1 \}$ diskidir.
3. $M = \{ (u, 2u) : \lvert u \rvert < \frac12 \}$'dir. Bu, $v = 2u$ doğrusunun $\Delta^2$'deki parçasıdır.
:::

## Alıştırmalar

::: solution exr:dhol-two-points
$z \in \Omega$, $z \ne a$ ve $z \ne b$ olsun. $z_i \ne a_i$ ve $z_j \ne b_j$ olan $i$ ve $j$ vardır. Şu fonksiyonu alın:
$$ f(\zeta) = \frac{\zeta_i - a_i}{z_i - a_i} \cdot \frac{\zeta_j - b_j}{z_j - b_j} . $$
O zaman $f(a) = f(b) = 0$ ve $f(z) = 1$'dir. Demek ki $z \notin \hat K_\Omega$ ve $\hat K_\Omega = K$'dir. Sonlu bir küme için her nokta için bir çarpan alın. Sonlu bir kümenin örtüsü kümenin kendisidir.
:::

::: solution exr:dhol-shell
$f \in \mathcal{O}(\Omega)$ olsun. @cor:hart-isolated sonucunun 1. maddesi gereğince bir $F \in \mathcal{O}(B(0, 1))$ genişlemesi vardır. $\frac12 < \lvert z \rvert \le \frac34$ olsun. Yarıçapı $\frac34$ olan yuvar için @thm:hsev-maximum gereğince $\lvert f(z) \rvert = \lvert F(z) \rvert \le \max_K \lvert f \rvert$'dir. Demek ki bu noktalar örtüye aittir. @prop:dhol-hull önermesinin 2. maddesi gereğince örtü, yarıçapı $\frac34$ olan kapalı yuvarın içindedir. Demek ki örtü şudur:
$$ \hat K_\Omega = \{ z : \tfrac12 < \lvert z \rvert \le \tfrac34 \} . $$
Bu küme kompakt değildir. @thm:dhol-cartan-thullen gereğince kabuk bir holomorfluk bölgesi değildir.
:::

::: solution exr:dhol-annulus
$\mathbb{C}$ içinde $C$'nin örtüsü kapalı birim disk, $A$'nın örtüsü $\lvert z \rvert \le 2$ diskidir: bir kapsamayı $z$ fonksiyonu, ötekini maksimum ilkesi verir. $\mathbb{C} \setminus \{0\}$ içinde $\frac1z$ fonksiyonu da vardır. Bu, iki örtü üzerinde de $\lvert z \rvert \ge 1$ verir. Demek ki $\mathbb{C} \setminus \{0\}$ içinde $\hat C = C$ ve $\hat A = A$'dır.
:::

::: solution exr:dhol-ball-log
$\lvert z \rvert = e^s$ ve $\lvert w \rvert = e^t$ için $e^{2s} + e^{2t} < 1$ koşulu, $s < 0$ ve $t < \psi(s) = \frac12 \log(1 - e^{2s})$ demektir. Hesaplarız:
$$ \psi'(s) = - \frac{e^{2s}}{1 - e^{2s}} , \qquad \psi''(s) = - \frac{2 e^{2s}}{(1 - e^{2s})^2} < 0 . $$
Demek ki $\psi$ içbükeydir ve grafiğinin altındaki küme dışbükeydir. $s = t$ için $2 e^{2s} = 1$'dir, dolayısıyla $s = t = - \frac12 \log 2 \approx -0.347$'dir. Oradaki eğim $- \frac{1/2}{1/2} = -1$'dir.
:::

::: solution exr:dhol-hull-twice
1. $A \subseteq \hat A$'dır ve $\hat A$ üzerinde $\lvert f \rvert \le \sup_A \lvert f \rvert$'dir. Demek ki her $f$ için $\sup_{\hat A} \lvert f \rvert = \sup_A \lvert f \rvert$'dir. $\hat A$'nın örtüsü için ve $A$'nın örtüsü için koşullar aynıdır.
2. Daha büyük bir küme daha zayıf koşullar verir, dolayısıyla $K$'nin ve $L$'nin örtüleri $K \cup L$'nin örtüsünün içindedir. Her $S_i$ kenarı dışbükey ve kompakttır. @prop:dhol-hull önermesinin 2. maddesi gereğince örtüsü $S_i$'dir. Kenarların birleşimi üçgenin sınırıdır. Maksimum ilkesi gereğince üçgenin içi, birleşimin örtüsüne aittir. Demek ki bu örtü dolu üçgendir ve $S_1 \cup S_2 \cup S_3$'ten daha büyüktür.
:::

::: solution exr:dhol-two-domains
1. $z \in \hat K_{\Omega_1}$ ve $f \in \mathcal{O}(\Omega_2)$ olsun. $f$'nin $\Omega_1$'e kısıtlaması holomorftur, dolayısıyla $\lvert f(z) \rvert \le \max_K \lvert f \rvert$'dir.
2. 1\. madde gereğince sol taraf sağ tarafın içindedir. $z \in \hat K_{\Omega_2} \cap \Omega_1$ ve $f \in \mathcal{O}(\Omega_1)$ olsun. $K \cup \{z\} \subset \Omega_1$ kompakt kümesi üzerinde $f$'ye düzgün yakınsayan $f_k \in \mathcal{O}(\Omega_2)$ fonksiyonları vardır. $\lvert f_k(z) \rvert \le \max_K \lvert f_k \rvert$'de $k \to \infty$ alın. $\lvert f(z) \rvert \le \max_K \lvert f \rvert$ elde ederiz.
3. $\Omega_1 = \mathbb{C} \setminus \{0\}$, $\Omega_2 = \mathbb{C}$ olsun ve $K$ birim çember olsun. @exr:dhol-annulus gereğince $\hat K_{\Omega_1} = K$'dir ve $\hat K_{\Omega_2} \cap \Omega_1$, 0'ı çıkarılmış kapalı disktir.
:::

::: solution exr:dhol-hyperplane
$K \subset \Omega$ kompakt ve boş olmayan bir küme olsun ve $m = \min_K \lvert \ell \rvert > 0$ olsun. $\frac1\ell$ fonksiyonu $\hat K_\Omega$ üzerinde $\lvert \ell \rvert \ge m$ verir. Demek ki örtü, $K$'nin kapalı dışbükey örtüsünün $\lvert \ell \rvert \ge m$ olan bütün noktalarının kümesinin içindedir. Bu küme kapalı ve sınırlıdır ve $\Omega$'nın içindedir. @prop:dhol-hull önermesinin 3. maddesi gereğince $\hat K_\Omega$ kompakttır.

$V$, $W$ ve $g$'nin, $\Omega$'nın $f = \frac1\ell$'nin varlık bölgesi olmadığını gösterdiğini varsayın. $C$ ve $p$'yi @lem:dhol-boundary lemmasından alın. O zaman $\ell(p) = 0$'dır, çünkü $p \notin \Omega$'dır. $g$ fonksiyonu $p$ yakınında sınırlıdır. Ama $C$ üzerinde $g = \frac1\ell$'dir ve $\frac1\ell$, $C$ üzerinde, $C$'nin $p$ sınır noktasının yakınında sınırlı değildir. Bu bir çelişkidir.
:::

::: solution exr:dhol-real-line
@thm:hart-figure teoremini $n = 2$ için $D = \mathbb{C}$, $D_0 = \mathbb{C} \setminus \mathbb{R}$, $b = 0$ ve $R = \infty$ ile kullanın. Teoremdeki küme
$$ \{ (z, w) \in \mathbb{C}^2 : z \notin \mathbb{R} \text{ veya } \lvert w \rvert > 0 \} = \mathbb{C}^2 \setminus L , $$
kümesidir ve üzerindeki her fonksiyon $D \times \mathbb{C} = \mathbb{C}^2$'ye genişler. Demek ki $\mathbb{C}^2 \setminus L$ bir holomorfluk bölgesi değildir. $w = 0$ karmaşık doğrusunun tümleyeni ise @exr:dhol-hyperplane gereğince, $\frac1w$ fonksiyonuyla, öyledir. Gerçek doğru bir fonksiyonu durdurmak için fazla küçüktür.
:::

::: solution exr:dhol-increasing
1. $z$ ve $w$ birleşimde olsun. O zaman ikisi de aynı bir $\Omega_k$'dedir ve aralarındaki doğru parçası $\Omega_k$'nin içindedir. Demek ki birleşim dışbükey ve açıktır. @prop:dhol-operations önermesinin 1. maddesini kullanın.
2. @ex:hart-bidiscs içindeki iki bidiski alın. İkisi de dışbükeydir ve ikisi de 0'ı içerdiğinden $\Omega$ birleşimleri bağlantılıdır. Bu bir tam Reinhardt bölgesidir. $(1.2, 1.2)$ noktası $\Omega$'da değildir, ama $\hat\Omega$'dadır, çünkü $1.2^2 = 1.44 < 2$'dir. Demek ki $\Omega$ logaritmik dışbükey değildir. @thm:dhol-reinhardt gereğince bir holomorfluk bölgesi değildir.
:::

::: solution exr:dhol-preimage
1. Birinci küme, $D = \{ \operatorname{Re} \zeta > 0 \}$ yarı düzlemi için $f^{-1}(D)$'dir ve düzlemin bu açık kümesi bir holomorfluk bölgesidir. @prop:dhol-first gereğince $\Omega \times \mathbb{C}$ çarpımı bir holomorfluk bölgesidir. İkinci küme, $\Delta$'nın $(z, w) \mapsto w f(z)$ altındaki ters görüntüsüdür. İki kez de @prop:dhol-operations önermesinin 4. maddesini kullanın.
2. $\Omega = H$, @eq:dhol-figure Hartogs şekli, $D = \Delta^2$ olsun ve $F \colon H \to \mathbb{C}^2$, $F(z, w) = (z, w)$ dönüşümü olsun. O zaman $D$ bir holomorfluk bölgesidir ve $F^{-1}(D) = H$ değildir.
:::

::: solution exr:dhol-zero-set
$z \in \hat K_\Omega$ olsun. $f_i$ fonksiyonları $K$ üzerinde 0'dır, dolayısıyla her $i$ için $f_i(z) = 0$ ve $z \in Z$'dir. Demek ki $\hat K_\Omega \subseteq Z$'dir. Bir $z \in Z$ noktası, ancak ve ancak her $f \in \mathcal{O}(\Omega)$ için $\lvert f(z) \rvert \le \max_K \lvert f \rvert$ ise $\hat K_Z$'dedir, çünkü yalnızca $f$'nin $Z$ üzerindeki değerleri geçer. Demek ki $\hat K_Z = \hat K_\Omega \cap Z = \hat K_\Omega$'dır. @thm:dhol-cartan-thullen gereğince kompakttır.

$Z = \{ zw = 1 \}$ için $K$'nin noktaları, $\lvert \zeta \rvert = 1$ ile $(\zeta, \bar\zeta)$'dır. Bu, @ex:dhol-circles içindeki $K_2$ çemberidir ve kendi örtüsüdür.
:::

::: solution exr:dhol-times-c
$\Omega$ bir holomorfluk bölgesiyse @prop:dhol-first gereğince $\Omega \times \mathbb{C}$ de öyledir. Tersine, $\Omega \times \mathbb{C}$ bir holomorfluk bölgesi olsun ve $K \subset \Omega$ kompakt ve boş olmayan bir küme olsun. $K \times \{0\}$'ın $\Omega \times \mathbb{C}$ içindeki $Q$ örtüsünü bulalım. $w$ fonksiyonu $Q$ üzerinde $w = 0$ olduğunu gösterir. $f \in \mathcal{O}(\Omega)$ ise $(z, w) \mapsto f(z)$ çarpım üzerinde holomorftur, dolayısıyla $(z, 0) \in Q$ için $z \in \hat K_\Omega$'dır. $z \in \hat K_\Omega$ ve $F \in \mathcal{O}(\Omega \times \mathbb{C})$ ise $F(\cdot, 0) \in \mathcal{O}(\Omega)$ ve $\lvert F(z, 0) \rvert \le \max_{K \times \{0\}} \lvert F \rvert$'dir. Demek ki $Q = \hat K_\Omega \times \{0\}$'dır. @thm:dhol-cartan-thullen gereğince $Q$ kompakttır, dolayısıyla $\hat K_\Omega$ da kompakttır. Aynı teorem gereğince $\Omega$ bir holomorfluk bölgesidir.
:::

::: solution exr:dhol-compute
1. $\alpha = \frac{2j}{2j + k}$, $\beta = \frac{k}{2j + k}$, $x = \lvert z \rvert^2$ ve $y = \lvert w \rvert^4$ olsun. O zaman $\alpha + \beta = 1$'dir. $j, k > 0$ için ağırlıklı ortalamalar arasındaki eşitsizlik şunu verir:
$$ \Bigl( \frac x\alpha \Bigr)^\alpha \Bigl( \frac y\beta \Bigr)^\beta \le \alpha \cdot \frac x\alpha + \beta \cdot \frac y\beta = x + y \le 1 . $$
Bunun $\frac{2j + k}4$. kuvvetini alın. Sonuç $x^{j/2} y^{k/4} \le \alpha^{j/2} \beta^{k/4}$'tür ve eşitlik, $E$'nin sınırındaki $x = \alpha$, $y = \beta$'da geçerlidir. Demek ki $E$ üzerindeki supremum sağ taraftır. $j = 0$ ya da $k = 0$ için supremum, formüldeki gibi 1'dir.

2. $(z, w) \in E$ olsun. $(\frac zq, \frac wq) \in E$ olan bir $q < 1$ vardır, dolayısıyla $\lvert z^j w^k \rvert \le q^{j + k} M_{jk}$'dir. Seri, $\sum q^{j + k}$ ile karşılaştırma gereğince $E$ üzerinde yakınsar. Demek ki $E$, $G$ yakınsaklık bölgesinin içindedir.

$G \ne E$ olduğunu varsayın. @prop:hart-log-convex gereğince $G$ bir tam Reinhardt bölgesidir. $(z, w) \in G \setminus E$ ise yakınında $G$'nin, modülleri daha büyük olan noktaları vardır. Demek ki $G$, $\lvert z \rvert^2 + \lvert w \rvert^4 > 1$ ve $z, w \ne 0$ olan bir $(z, w)$ noktası içerir. $u = (\log \lvert z \rvert, \log \lvert w \rvert)$ ve $\psi(s, t) = e^{2s} + e^{4t}$ olsun. $\psi(u) > 1$ olduğundan, $v = u - \sigma (1, 1)$'in $\psi(v) = 1$'i sağladığı bir $\sigma > 0$ vardır. $\lambda = \nabla\psi(v)$ olsun. İki bileşeni de pozitiftir. $\psi$ fonksiyonu dışbükeydir, dolayısıyla $y \in \log \lvert E \rvert$ için $\psi(v) + \lambda \cdot (y - v) \le \psi(y) < 1$'dir. Demek ki $\lambda \cdot y \le \lambda \cdot v < \lambda \cdot u$'dur ve bu şu demektir:
$$ \log \sup_E \lvert z \rvert^{\lambda_1} \lvert w \rvert^{\lambda_2} < \lambda \cdot u . $$
1\. madde gerçek $j, k > 0$ üsleri için de doğrudur ve formülü bunlara göre süreklidir. Demek ki kesin eşitsizlik, $\lambda_1$ ve $\lambda_2$'ye yakın rasyonel sayılar için doğru kalır. Ortak bir payda ile çarpın. Bu, $\frac{\lvert z^j w^k \rvert}{M_{jk}} = \kappa > 1$ olan $j, k > 0$ tam sayıları verir. 1\. madde gereğince $M_{Nj, Nk} = M_{jk}^N$'dir. Demek ki indisi $(Nj, Nk)$ olan terim $\kappa^N$'dir ve seri $(z, w)$'de yakınsamaz. Bu, $(z, w) \in G$ ile çelişir.

3. `examples/N15/hulls/` içindeki program şu değerleri verir.

| $d$ | $\lvert w \rvert = 0.88$ | $\lvert w \rvert = 0.91$ |
| --- | --- | --- |
| 10 | 0.874 | 1.143 |
| 20 | 0.767 | 1.306 |
| 40 | 0.603 | 1.705 |
| 80 | 0.364 | 2.953 |

En büyük terimler solda 0'a gider, sağda büyür. Sınır $\lvert w \rvert^4 = 1 - 0.36 = 0.64$'tedir, dolayısıyla $\lvert w \rvert \approx 0.8944$'tür. Bu, iki deneme değerinin arasındadır.
:::

::: solution exr:dhol-triangle-smooth
@exr:hart-triangle gereğince $T$ üzerinde, kompakt altkümeler üzerinde normal yakınsaklıkla, $f(z, w) = \sum_{j \ge 0} \sum_{k \in \mathbb{Z}} c_{jk} z^j w^k$'dir. @thm:hsev-weierstrass gereğince terim terim türev alabiliriz. $0 < \lvert w \rvert < 1$ için $(0, w)$ noktası $T$'dedir ve şu geçerlidir:
$$ \partial_z^j f(0, w) = j! \sum_{k \in \mathbb{Z}} c_{jk} w^k . $$
Bu, $0 < \lvert w \rvert < 1$ üzerinde holomorf bir fonksiyonun Laurent serisidir. Varsayım gereğince fonksiyon sınırlıdır. @thm:laur-riemann-removable gereğince $w = 0$'a genişler. Demek ki $k < 0$ için $c_{jk} = 0$'dır. Bu her $j \ge 0$ için geçerlidir.

Demek ki Laurent serisi, $T$ üzerinde yakınsayan bir kuvvet serisidir. $0 < c < c' < 1$ olsun. $(c, c')$ noktası $T$'dedir. @lem:hart-abel gereğince seri $\{ \lvert z \rvert < c, \lvert w \rvert < c' \}$'nün kompakt altkümeleri üzerinde normal yakınsar. Bu bidiskler $\Delta^2$'yi doldurur. Toplam, $f$'nin genişlemesidir.

$\Delta^2$ kümesi bağlantılıdır ve $T$'nin içinde değildir. Demek ki $V = \Delta^2$ ve $W = T$, $T$'nin $f$'nin varlık bölgesi olmadığını gösterir.
:::

::: solution exr:dhol-powers
1. Bu, $p = 1$ ve $q = 2$ için 2. maddedir.

2. $K$ kümesi üzerinde $z^q w^p = \zeta^{pq} \bar\zeta^{pq} = 1$ ve $\lvert z \rvert = \lvert w \rvert = 1$'dir. Demek ki $\hat K$ üzerinde $z^q w^p = 1$, $\lvert z \rvert \le 1$ ve $\lvert w \rvert \le 1$'dir. Buradan $\lvert z \rvert = \lvert w \rvert = 1$ çıkar. $(z, w)$ böyle bir nokta olsun. $\alpha^p = z$ olan bir $\alpha$ seçin. O zaman $(w \alpha^q)^p = w^p z^q = 1$'dir. Demek ki $w \alpha^q$, $p$. dereceden bir birim köktür. $p$. dereceden $\eta$ birim kökleri için $\eta \mapsto \eta^q$ dönüşümü bir birebir eşlemedir, çünkü $p$ ile $q$'nun 1'den büyük ortak böleni yoktur. Demek ki $\eta^p = 1$ ve $\eta^q = (w \alpha^q)^{-1}$ olan bir $\eta$ vardır. $\zeta = \alpha \eta$ olsun. O zaman $\lvert \zeta \rvert = 1$, $\zeta^p = z$ ve $w \zeta^q = w \alpha^q \eta^q = 1$'dir. Demek ki $w = \bar\zeta^q$ ve $(z, w) \in K$'dir.

3. Örtü $D = \{ (t^p, t^q) : \lvert t \rvert \le 1 \}$'dir. Bir $P$ polinomu için $t \mapsto P(t^p, t^q)$ fonksiyonu disk üzerinde maksimum ilkesini sağlar. Demek ki $D$ örtünün içindedir. $K$ üzerinde ve bu yüzden örtü üzerinde $z^q - w^p = 0$ ve $\lvert z \rvert \le 1$'dir. $(z, w)$ bu özellikleri taşıyan bir nokta olsun. $z = 0$ ise $w = 0$'dır ve $t = 0$ alırız. Aksi hâlde $\alpha^p = z$ olan bir $\alpha$ seçin. O zaman $(w \alpha^{-q})^p = w^p z^{-q} = 1$'dir. 2\. maddedeki gibi, $\eta^p = 1$ ve $\eta^q = w \alpha^{-q}$ olan bir $\eta$ vardır. $t = \alpha\eta$ için $t^p = z$, $t^q = w$ ve $\lvert t \rvert \le 1$ elde ederiz.
:::

::: solution exr:dhol-tube
$x, y \in \mathbb{R}^2$ ile $z = x + iy$ yazın ve $q(z)$, @eq:dhol-tube denkleminin sol tarafı olsun. O zaman şu geçerlidir:
$$ \operatorname{Re} q(z) = x_1 + x_2 - \frac\varepsilon2 \lvert x \rvert^2 + \frac\varepsilon2 \lvert y \rvert^2 . $$
$\Theta$ üzerinde $0 \le x_j \le 1$'dir, dolayısıyla $x_1 + x_2 \ge \lvert x \rvert^2 \ge \frac\varepsilon2 \lvert x \rvert^2$'dir.

1. $z \in M_\lambda$ için bu, $\frac\varepsilon2 \lvert y \rvert^2 \le \lambda (1 - \frac\varepsilon2) \le 1$ verir, dolayısıyla $\lvert y \rvert^2 \le \frac2\varepsilon$'dur. $\Theta$'nın sınırı $L$'den ve $x_1 + x_2 = 1$ kenarından oluşur. Bu kenar üzerinde, $L$'de olan $e_1$ ve $e_2$ köşeleri dışında $\lvert x \rvert^2 < 1$'dir. Öteki noktalarda $\operatorname{Re} q(z) > 1 - \frac\varepsilon2$'dir, dolayısıyla $z \notin M_\lambda$'dır. Bu, ikinci iddiayı ispatlar. $\lambda = 0$ için $0 = \operatorname{Re} q(z) \ge (1 - \frac\varepsilon2) \lvert x \rvert^2 + \frac\varepsilon2 \lvert y \rvert^2$'dir, dolayısıyla $z = 0$'dır.

2. $M_\lambda$ kümesi kapalıdır ve 1. madde gereğince sınırlıdır, dolayısıyla kompakttır. $F \in \mathcal{O}(T_\omega)$ olsun ve $m$, $\lvert F \rvert$'nin $M_\lambda$ üzerindeki maksimumu olsun. $M_\lambda$'nın $\operatorname{Re} z \in L$ olan noktaları $K$'ye aittir. Bunların hepsinde $\lvert F \rvert < m$ olduğunu varsayın. O zaman $E = \{ z \in M_\lambda : \lvert F(z) \rvert = m \}$ kompakt kümesi yalnızca, $\operatorname{Re} z$'nin $\Theta$'nın bir iç noktası olduğu noktalar içerir. $a \in E$, $\operatorname{Re} z_1$'in en küçük olduğu bir nokta olsun. $\frac{\partial q}{\partial z_2}(a) = 1 - \varepsilon a_2 \ne 0$'dır, çünkü gerçek kısmı pozitiftir. @thm:hsev-inverse içindeki kapalı fonksiyon teoremi gereğince $a_1$ yakınında, $\varphi(a_1) = a_2$ ve $q(\zeta, \varphi(\zeta)) = q(a)$ olan holomorf bir $\varphi$ fonksiyonu vardır. $a_1$ yakınındaki $\zeta$ için $(\zeta, \varphi(\zeta))$ noktasının gerçek kısmı $\Theta$'dadır, dolayısıyla nokta $M_\lambda$'dadır. $F(\zeta, \varphi(\zeta))$'nin modülünün $a_1$'de bir yerel maksimumu vardır, dolayısıyla @thm:cif-maximum-modulus gereğince bu fonksiyon $a_1$ yakınında sabittir. Ama o zaman $E$, $\operatorname{Re} z_1$'in daha küçük olduğu noktalar içerir; bu bir çelişkidir. Demek ki her $F$ için $\max_{M_\lambda} \lvert F \rvert \le \max_K \lvert F \rvert$'dir ve $M_\lambda$, $K$'nin örtüsünün içindedir.

3. $T_\omega$ açık kümesi için $r = (1, 1)$ ve $\delta = \delta_r$ olsun. $\Lambda$, $M_\lambda \subset T_\omega$ olan bütün $\lambda \in [0, 1]$'lerin kümesi olsun. 1\. madde gereğince $0 \in \Lambda$'dır. $\Lambda$'nın $[0, 1]$ içinde açık ve kapalı olduğunu gösteririz.

*Açık.* Aksi hâlde bir $\lambda \in \Lambda$, $\lambda_k \to \lambda$ sayıları ve $z_k \in M_{\lambda_k} \setminus T_\omega$ noktaları vardır. 1\. madde gereğince bunlar sınırlıdır. Bir altdizi bir $z$ noktasına yakınsar ve $z \in M_\lambda$'dır. $T_\omega$'nın tümleyeni kapalıdır, dolayısıyla $z \notin T_\omega$'dır; bu bir çelişkidir.

*Kapalı.* $\lambda_k \in \Lambda$ ve $\lambda_k \to \lambda$ olsun. $z \in M_\lambda$ olsun. $\operatorname{Re} z \in L$ ise $z \in T_\omega$'dır. Aksi hâlde $\operatorname{Re} z$, $\Theta$'nın bir iç noktasıdır. $q(z_1, \cdot)$ fonksiyonu $z_2$ yakınında sabit değildir, dolayısıyla orada açıktır (@thm:argp-open-mapping). Demek ki büyük $k$ için $q(z_k) = \lambda_k (1 - \frac\varepsilon2)$ olan $z_k \to z$ noktaları vardır ve $z_k \in M_{\lambda_k}$'dir. $K$ kümesi $T_\omega$'nın kompakt bir altkümesidir, dolayısıyla $\delta(K) > 0$'dır. 2\. madde ve @cor:dhol-radius gereğince $\delta(z_k) \ge \delta(K)$'dir. Büyük $k$ için $z$ noktası $P(z_k, \delta(K) r) \subseteq T_\omega$ polidiskinin içindedir. Demek ki $z \in T_\omega$ ve $\lambda \in \Lambda$'dır.

$[0, 1]$ bağlantılı olduğundan $\Lambda = [0, 1]$'dir.

4. $x$, $\Theta$'nın bir iç noktası olsun. $\lambda = \bigl( x_1 + x_2 - \frac\varepsilon2 \lvert x \rvert^2 \bigr) / (1 - \frac\varepsilon2)$ koyun. $x_1 + x_2 < 1$ olduğundan, $\varepsilon$ küçükse $0 \le \lambda \le 1$'dir. Demek ki $x \in M_\lambda \subset T_\omega$'dır ve bu, $x \in \omega$ demektir. 2\. madde ve @cor:dhol-radius ile daha fazlasını biliyoruz: $\delta(x) \ge \delta(K)$'dir. $P(z, tr)$'nin noktalarının gerçek kısımları, merkezi $\operatorname{Re} z$ ve kenarı $2t$ olan açık karenin noktalarıdır. Demek ki $\delta(z)$ yalnızca $\operatorname{Re} z$'ye bağlıdır ve $\delta(K)$, $\delta$'nın $L$ üzerindeki minimumudur. Bu $t_0 > 0$ sayısı $\varepsilon$'a bağlı değildir. Demek ki $\Theta$'nın her $x$ iç noktası için, merkezi $x$ ve kenarı $2 t_0$ olan açık kare $\omega$'nın içindedir. Bu kareler $\Theta$ kapalı üçgenini örter. Demek ki $\Theta \subseteq \omega$'dır.
:::

::: solution exr:dhol-sheets
Bu örnek ve adımları bizimdir.

1. Üç kümenin her birinde $\theta$, uzunluğu en çok $\frac{7\pi}4 < 2\pi$ olan bir aralıkta dolaşır, dolayısıyla $\theta$ küme üzerinde sürekli bir fonksiyondur. Her $A_i$, $1 < \lvert z \rvert < 2$ dairesel halkasının bir açı dilimi ile $w$ düzlemindeki bir diskin ya da dairesel halkanın çarpımıdır, dolayısıyla bağlantılıdır. $A_0$ kümesi $A_1$ ve $A_2$ ile kesişir. Demek ki $\Omega$ bağlantılıdır. $A_0 \cap A_1$ üzerinde $\theta$'nın iki değeri $(-\pi, 0)$'da ve $(-\frac{7\pi}4, 0)$'dadır. Aralarındaki fark $2\pi$'nin bir katıdır ve $2\pi$'den küçüktür, dolayısıyla eşittirler. Aynısı $A_0 \cap A_2$ üzerinde $(-\pi, 0)$ ve $(-\pi, \frac{3\pi}4)$ aralıkları için doğrudur. $A_1$ ve $A_2$ kümeleri ayrıktır, çünkü birinde $\lvert w \rvert < 1$, ötekinde $\lvert w \rvert > 2$'dir. Demek ki $f$ iyi tanımlıdır. Her $A_i$ üzerinde $\sqrt z$'nin bir dalıdır, dolayısıyla holomorftur.

2. $D$, $1 < \rho < 2$, $-\pi < \theta < \frac{3\pi}4$ açı dilimi olsun ve $D_0 \subset D$, $\theta < 0$ olan parça olsun. O zaman şu geçerlidir:
$$ A_0 \cup A_2 = \{ (z, w) \in D \times \mathbb{C} : \lvert w \rvert < 3 , \ z \in D_0 \text{ veya } \lvert w \rvert > 2 \} . $$
$b = 2$ ve $R = 3$ ile @thm:hart-figure gereğince bu küme üzerindeki her holomorf fonksiyon $D \times D(0, 3) = V$'ye genişler.

3. $U$, $\frac\pi4 < \theta < \frac{3\pi}4$ ve $\lvert w \rvert < 1$ olan küme olsun. $U$, $V$'nin içindedir. Aynı noktaların açısı $(-\frac{7\pi}4, -\frac{5\pi}4)$'te $\theta - 2\pi$'dir, dolayısıyla $U \subset A_1$'dir. @thm:hsev-identity gereğince $V$ bölgesi üzerinde, $\theta$ $(-\pi, \frac{3\pi}4)$'te olmak üzere, $\tilde f = \rho^{1/2} e^{i\theta/2}$'dir. $U \subset A_1$ üzerinde $f = \rho^{1/2} e^{i(\theta - 2\pi)/2} = -\tilde f$'dir.

4. $\Omega'$'nın böyle bir küme olduğunu varsayın ve $f' \in \mathcal{O}(\Omega')$, $f$'nin bir genişlemesi olsun. *$V \subseteq \Omega'$ durumu.* O zaman $A_0$ üzerinde $f' = f = \tilde f$'dir, dolayısıyla @thm:hsev-identity gereğince $V$ üzerinde $f' = \tilde f$'dir. $U$ üzerinde bu, $f = f' = \tilde f = -f$ verir. Ama $f$'nin sıfırı yoktur. *$V \not\subseteq \Omega'$ durumu.* $W = A_0 \cup A_2$ olsun. Her $h \in \mathcal{O}(\Omega')$, $\Omega$ üzerinde bir fonksiyona kısıtlanır ve 2. madde gereğince $\mathcal{O}(V)$'de, $W$ üzerinde $h$ ile uyuşan bir fonksiyon vardır. Demek ki $\Omega'$ bir holomorfluk bölgesi değildir. İki durum da olanaksızdır.

$\Omega$ üzerindeki fonksiyonlar, $\mathbb{C}^2$'nin bir altkümesi olmayan daha büyük bir uzaya ihtiyaç duyar. $\Omega$'nın bir kopyasını ve $V$'nin bir kopyasını alır ve onları yalnızca $A_0 \cup A_2$ boyunca yapıştırırız. $U$'nun noktalarının üzerinde yeni uzayın iki yaprağı vardır. $\Omega$ üzerindeki bütün fonksiyonlar ona genişler ve $f$'nin iki yapraktaki değerleri farklıdır. Düzlemdeki benzeri, $\sqrt z$'nin yüzeyidir.
:::

::: solution exr:dhol-lean
$z$ kapalı dışbükey örtüde değilse, bir karmaşık doğrusal $f$ fonksiyonu her $w \in K$ için $\operatorname{Re} f(w) < u < \operatorname{Re} f(z)$'yi sağlar. Varsayımı $e^f$'ye uygularız.

```lean
import Mathlib.Analysis.Complex.Basic
import Mathlib.Analysis.LocallyConvex.Separation
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

theorem mem_closure_convexHull_of_norm_le {E : Type*} [NormedAddCommGroup E]
    [NormedSpace ℂ E] {K : Set E} {z : E}
    (hz : ∀ f : E → ℂ, Differentiable ℂ f → ∃ w ∈ K, ‖f z‖ ≤ ‖f w‖) :
    z ∈ closure (convexHull ℝ K) := by
  by_contra h
  obtain ⟨f, u, h1, h2⟩ := RCLike.geometric_hahn_banach_closed_point (𝕜 := ℂ)
    (convex_convexHull ℝ K).closure isClosed_closure h
  obtain ⟨w, hw, hle⟩ := hz (fun x => Complex.exp (f x)) f.differentiable.cexp
  have h3 : (f w).re < u := h1 w (subset_closure (subset_convexHull ℝ K hw))
  have h4 : u < (f z).re := h2
  rw [Complex.norm_exp, Complex.norm_exp, Real.exp_le_exp] at hle
  linarith
```

Kütüphane, kapalı kümeleri ve kesin eşitsizlikleri @cor:hahn-closed-convex ile aynı biçimde yazar. Hiçbir boyut gerekmez ve $K$'nin kompakt olması gerekmez.
:::
