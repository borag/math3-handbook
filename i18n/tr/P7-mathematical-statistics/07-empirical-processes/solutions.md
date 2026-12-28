---
title: Çözümler
source: content/P7-mathematical-statistics/07-empirical-processes/solutions.md
source_hash: "e242c399"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dnkc-opening
1. İkisi için. Bir örneklemin bütün değerleri ötekininkilerin altında olmalıdır.
2. O zaman iki değer eşit olabilir. Sıra hangisinin önce geldiğini söylemez ve iki fonksiyon da aynı noktada sıçrayabilir.
3. $x = \frac{28}{200} \sqrt{100} = 1.4$ elde ederiz.
:::

::: answer chk:dnkc-glivenko
1. $0$'a giden sonlu sayıda dizinin en büyüğü $0$'a gider. Sonsuz sayıda parantez için bu doğru olmayabilir.
2. $F(X_i) \le M$ olan $X_i$'lere eşit kütleler veren dağılım; burada eşit noktaların kütleleri toplanır. Bu dağılım altında $\lVert F \rVert_{Q,2} \le M$'dir, dolayısıyla $\varepsilon \lVert F \rVert_{Q,2}$ yarıçapı en çok $\varepsilon M$'dir. $P_n$ altında $F$'nin tek bir büyük değeri yarıçapı büyük yapabilir.
3. Evet. $[0, 2\pi]$ kümesi kompakttır, fonksiyon $\theta$'ya göre süreklidir ve mutlak değeri en çok $1$'dir. @ex:dnkc-criteria uygulanır.
:::

::: answer chk:dnkc-weak
1. Her $h(X_n)$'nin ölçülebilir olduğu bütün dönüşümler için, örneğin Borel ölçülebilir olanlar için.
2. Sonlu sayıda yuvar $T$'yi örter, dolayısıyla merkezlerindeki sonlu vektör bütün yola yaklaşır.
3. Hayır. $n \delta > 2 \pi$ için, uzunluğu $\delta$'dan küçük ve $\delta$'ya yakın olan her aralıkta tam bir dalga vardır, dolayısıyla $w_\delta(X_n) = 2$'dir.
:::

::: answer chk:dnkc-donsker
1. Öteki bütün terimler birbirini götürdüğünden $P(f + c)(g + c) - P(f + c) \, P(g + c) = P f g - P f \, P g$'dir.
2. Adım 3'te, $Q$'ya göre yoğunluğu $F^2 / Q F^2$ olan $R$ dağılımı için.
3. Evet. Sınıfın VC boyutu $4$ (P8, Kısım 9.3) ve zarfı $1$'dir. Küçülerek verilen dikdörtgene giden, kenarları rasyonel olan dikdörtgenler, sınıfın supremumlar için kurala uyduğunu gösterir.
:::

::: answer chk:dnkc-kolmogorov
1. Kelime $-$ ile başlar ve uzunluğu $4$'tür. Yol $B_1, \ldots, B_4$ ve $A_1, A_2, A_3$ kümelerindedir; bunlar $7$ kümedir. İşaretlerin toplamı $0 + 1 = 1$'dir.
2. Eşit büyüklükler için adımların toplamı $0$'dır ve bütün yolların olasılığı aynıdır. Demek ki sayım kesin dağılımı verir. Tek bir örneklem için böyle bir sayım yoktur.
3. $x = 0.2 \sqrt{80 \cdot 120 / 200} = 1.3856$ ve $1 - K(x) = 0.0430$ elde ederiz.
:::

::: answer chk:dnkc-functional-delta
1. Teoremde $h_n = r_n (T_n - \theta)$, $n$ ile değişir ve yalnızca limiti sabittir. $\sqrt n \, (F_n - F)$ yollarının sıçramaları vardır, dolayısıyla $\mathbb{D}_0$'da değildirler.
2. $h_j(y) = h(q(u)) + o(1)$ eşitliğinde: $y$ noktası $j$'ye bağlıdır ve $u$'ya göre düzgün olarak $q(u)$'ya gider.
3. Burada $f = 1$'dir, dolayısıyla limit $-B(\frac12)$'dir ve varyansı $\frac12 - \frac14 = \frac14$'tür.
:::

::: answer chk:dnkc-m-estimators
1. Adım 1, çünkü @eq:dnkc-size için $P (\delta L)^2 < \infty$ gerekir. O zaman Adım 2 ve 3 de geçerli olmaz.
2. Koşul 3. $\lvert \theta \rvert \le 1$ için $[\theta - 2, \theta + 2]$ aralığı $[-3, 3]$'ün içindedir, dolayısıyla $P m_\theta$ orada sabittir ve $V = 0$'dır.
3. Hızı: Adım 2, $\sqrt n \, (\hat\theta_n - \theta_0) = O_P(1)$ verir. Limit dağılımını vermez.
:::

::: answer chk:dnkc-rates
1. $\frac8c 2^{(\alpha - 2) j}$ sınırlarının kabuklar üzerinden toplamında.
2. $d' = \sqrt d$ olsun. O zaman 1. koşul, kare ile, $d'$ için sağlanır ve $d' \le \delta$ kümesi, sınırı $\omega_n(\delta^2) = \delta$ olan $d \le \delta^2$ kümesidir. Demek ki $d'(\hat\theta_n) = O_P(n^{-1/2})$ ve $d(\hat\theta_n) = O_P(1/n)$ olur.
3. Yoğunluk $-1$ ve $1$'de sıçrar, dolayısıyla $\theta_0 \pm 1$ yakınında sürekli değildir. $\lvert \theta \rvert \le 2$ için $P m_\theta = 1 - \frac12 \lvert \theta \rvert$'dir, dolayısıyla $\theta_0 = 0$'dır. Bu maksimum, 2. sorudaki gibi, bir köşedir.
:::

::: answer chk:dnkc-computing
1. $\frac{\sqrt{2\pi}}{0.5} e^{-\pi^2 / 2} = 0.0361$ elde ederiz.
2. Veriyi öteler ve pozitif bir sayıyla çarparsak $(X_i - \bar X)/s$ değerleri değişmez ve $\hat D$ yalnızca onlara bağlıdır.
3. $\sqrt{\ln 40 / 800} = 0.0679$, yani $0.1358$'in yarısını elde ederiz.
:::

## Alıştırmalar

::: solution exr:dnkc-three-atoms
Sıfır kümeleri farkıyla, $t < 0$, $0 \le t < 1$, $1 \le t < 2$ ve $t \ge 2$ için dört fonksiyon vardır. Ortalamaları $0$, $\frac12$, $\frac34$ ve $1$'dir. Aynı parantezdeki fonksiyonların ortalamaları en çok $P(u - l)$ kadar farklıdır.

$\varepsilon = \frac14$ için hiçbir parantez dört türden ikisini içermez, dolayısıyla en az $4$ parantez gerekir. $(a, b) = (0, 1)$, $(1, 2)$, $(2, \infty)$ olmak üzere $\mathbf{1}_{(-\infty, a]}$'dan $\mathbf{1}_{(-\infty, b)}$'ye olan parantezler ve $0$'dan $\mathbf{1}_{(-\infty, 0)}$'a olan parantez için $P(u - l) = 0$'dır ve bunlar bütün sınıfı içerir. Demek ki sayı $4$'tür.

$\varepsilon = 0.3$ için $\mathbf{1}_{(-\infty, 0]}$'dan $\mathbf{1}_{(-\infty, 2)}$'ye olan, $P(u - l) = \frac14$ olan tek bir parantez ikinci ve üçüncü türü içerir. $0$, $\frac12$ ve $1$ ortalamaları $0.3$'ten fazla farklıdır, dolayısıyla üç parantez gerekir. Sayı $3$'tür.
:::

::: solution exr:dnkc-bridge-covariance
$s \le t$ için $f_s f_t = f_s$'dir, dolayısıyla kovaryans $P f_s - P f_s \, P f_t = s - s t$'dir. Genel olarak $\min(s, t) - s t$'dir. Brown hareketi için şu sağlanır:
$$ \operatorname{Cov}(W_s - s W_1, W_t - t W_1) = \min(s, t) - s t - s t + s t = \min(s, t) - s t . $$
İki süreç de ortalaması $0$ olan bir Gauss sürecidir, dolayısıyla bütün vektörlerinin dağılımları aynıdır. $t (1 - t)$ varyansı $t = \frac12$'de en büyüktür ve orada $\frac14$'tür.
:::

::: solution exr:dnkc-size-three
$\binom63 = 20$, $\binom64 = 15$, $\binom65 = 6$ ve $\binom66 = 1$ ile şunları elde ederiz:
$$ \begin{aligned} P(D \ge \tfrac13) &= \tfrac{2}{20} (15 - 6 + 1) = 1 , \\ P(D \ge \tfrac23) &= \tfrac{2}{20} \cdot 6 = 0.6 , \\ P(D \ge 1) &= \tfrac2{20} = 0.1 . \end{aligned} $$
Demek ki $D$, sırasıyla $0.4$, $0.5$ ve $0.1$ olasılıklarıyla $\frac13$, $\frac23$ ve $1$'dir. Uzaklık, $XXXYYY$ ve $YYYXXX$ sıralarının ikisi için $1$'dir.
:::

::: solution exr:dnkc-rational-intervals
$\varepsilon > 0$ olsun. Her $X_i$'nin çevresinde, uçları rasyonel ve uzunluğu en çok $\frac\varepsilon n$ olan bir aralık alın. Bu $n$ aralığın $A$ birleşimi için $P_n(A) = 1$ ve $P(A) \le \varepsilon$'dur. Demek ki supremum her $\varepsilon$ için en az $1 - \varepsilon$'dur. $P_n(A)$ ve $P(A)$, $[0, 1]$'de olduğundan supremum en çok $1$'dir.

Bir sıfır kümesi dışında ona ulaşılmaz. $1$ değeri için $P_n(A) = 1$ ve $P(A) = 0$ ya da $P_n(A) = 0$ ve $P(A) = 1$ gerekir. Birinci durumda $A$, rasyonel noktaların sonlu bir kümesidir ve bütün veriyi içerir; bunun olasılığı $0$'dır. İkinci durumda $[0, 1] \setminus A$, rasyonel noktaların sonlu bir kümesidir ve aynısı geçerlidir.
:::

::: solution exr:dnkc-finite
*Teoremle.* Sonlu bir sınıf, $F = \max_i \lvert f_i \rvert$ zarfıyla supremumlar için kurala uyar ve $P F^2 \le \sum_i P f_i^2 < \infty$'dur. Bütün örtme sayıları en çok $m$'dir, dolayısıyla $H(\varepsilon) \le \ln m$ ve $J(1) \le \sqrt{\ln m}$ olur.

*Merkezî limit teoremiyle.* $\ell^\infty(\mathcal{F})$ uzayı, normu en büyük mutlak değer olan $\mathbb{R}^m$'dir. $G_n$ dönüşümü bir rastgele vektördür. Demek ki @def:dnkc-weak içindeki yakınsama olağan yakınsamadır ve @thm:lind-multivariate, $\Sigma_{ij} = P f_i f_j - P f_i \, P f_j$ olmak üzere $N(0, \Sigma)$ limitini, yani $P$-köprüsünün dağılımını verir. Sonlu bir küme, farklı herhangi iki nokta için $1$ olan uzaklık için tümüyle sınırlıdır ve üzerindeki bütün fonksiyonlar düzgün süreklidir.
:::

::: solution exr:dnkc-union
$\mathcal{H} = \mathcal{F} \cup \mathcal{G}$ olsun. İki sayılabilir alt sınıfın birleşimi, $\mathcal{H}$'nin supremumlar için kurala uyduğunu gösterir ve iki zarfın toplamı karesi integrallenebilir bir zarftır.

$\rho_1$ ve $\rho_2$, @def:dnkc-donsker tanımındaki, $\mathcal{F}$ ve $\mathcal{G}$ için uzaklıklar olsun. $\mathcal{H}$ üzerinde $\rho$, $\mathcal{F}$'nin iki noktası için $\min(\rho_1, 1)$, $\mathcal{G} \setminus \mathcal{F}$'nin iki noktası için $\min(\rho_2, 1)$ ve öteki durumlarda $1$ olsun. Bu bir uzaklıktır: bir üçgen eşitsizliğinin üç noktası aynı parçada değilse sağdaki terimlerden biri $1$'dir ve sol taraf en çok $1$'dir. İki parça da öyle olduğundan $\mathcal{H}$ kümesi $\rho$ için tümüyle sınırlıdır.

@thm:dnkc-criterion teoreminden sonraki karşıt gereğince $G_n$, $\mathcal{F}$ üzerinde $\rho_1$ için ve $\mathcal{G}$ üzerinde $\rho_2$ için asimptotik eş süreklidir. $\delta < 1$ için $\rho < \delta$ olan iki nokta aynı parçadadır. Demek ki $\mathcal{H}$ üzerindeki en büyük değişim, en çok iki en büyük değişimin büyüğü kadardır ve $G_n$, $\mathcal{H}$ üzerinde asimptotik eş süreklidir. Vektörler @thm:lind-multivariate gereğince yakınsar. @thm:dnkc-criterion gereğince $\ell^\infty(\mathcal{H})$'de $G_n \Rightarrow G_P$ olur ve $G_P$'nin yolları $UC_\rho(\mathcal{H})$'dedir.
:::

::: solution exr:dnkc-one-side
1. @thm:dnkc-two-samples teoreminin ispatında olay, yolun $k$ yüksekliğindeki doğruya değmesidir. Bu, $A_1$ kümesidir. Yolun ilk değmeden sonraki kısmını yansıtın. Bu, $0$'dan $2k$'ye giden yollar üzerine birebir bir dönüşüm verir ve bunlardan $\binom{2n}{n+k}$ tane vardır.
2. Düzgün dağılımlı veri ve büyüklüğü aynı $n$ olan iki örneklem alın. $z \mapsto \sup_t z(t)$ sürekli olduğundan, @thm:dnkc-kolmogorov teoreminin ispatındaki gibi, $\sqrt{n/2} \, D^+ \Rightarrow \sup B$ olur. $x > 0$ için $k = \lceil x \sqrt{2n} \rceil$ olsun. O zaman $k^2/n \to 2 x^2$ olur ve @eq:dnkc-ratio ile ondan sonraki satır gereğince şu sağlanır:
$$ P \big( \sqrt{n/2} \, D^+ \ge x \big) = \binom{2n}{n+k} \Big/ \binom{2n}{n} \to e^{-2x^2} . $$
@thm:wconv-portmanteau gereğince kapalı yarı doğru için $P(\sup B \ge x) \ge e^{-2x^2}$, açık yarı doğru için ise her $y > 0$ ile $P(\sup B > y) \le e^{-2 y^2}$ olur. $y < x$ için $P(\sup B \ge x) \le P(\sup B > y) \le e^{-2y^2}$ elde ederiz ve $y \to x$, her $x > 0$ için $P(\sup B \ge x) = e^{-2x^2}$ verir. Bu, $x$'e göre süreklidir, dolayısıyla $P(\sup B > x) = e^{-2x^2}$ de sağlanır.
:::

::: solution exr:dnkc-discs
*Boyut.* Merkezi $c$ ve yarıçapı $r$ olan diskin tümleyeni, $\lvert x \rvert^2 - 2 \langle c, x \rangle + \lvert c \rvert^2 - r^2 > 0$ olan kümedir. Bu fonksiyonlar $1$, $x_1$, $x_2$ ve $\lvert x \rvert^2$'nin gerdiği, boyutu $4$ olan doğrusal uzaydadır. @prop:vcu-linear gereğince tümleyenlerin sınıfının VC boyutu en çok $4$'tür; bir küme sınıfı ile tümleyenlerin sınıfı aynı noktaları parçalar. @ex:dnkc-vc-classes örneğinin 1. maddesi gereğince göstergelerin alt grafiklerinin boyutu en çok $4$'tür.

*Supremumlar için kural.* Bir diskin merkezi $c$ ve yarıçapı $r \ge 0$ olsun. $\lvert c_k - c \rvert \le \frac1k$ olan rasyonel $c_k$ merkezleri ve $[r + \frac1k, r + \frac3k]$'de rasyonel $r_k$ yarıçapları seçin. $c_k$ ve $r_k$'li disk verilen diski içerir. Verilen diskin dışındaki bir noktanın $c$'ye uzaklığı, $\eta > 0$ olmak üzere, $r + \eta$'dır, dolayısıyla $\frac4k < \eta$ için yeni disklerin dışındadır. Demek ki göstergeler her noktada yakınsar.

Zarf $1$'dir. @cor:dnkc-vc-donsker iddiayı verir.
:::

::: solution exr:dnkc-cramer-mises
$F$ sürekli olduğundan $F(X_i)$ değişkenleri $[0, 1]$ üzerinde düzgün dağılımlıdır. $U_n$ onların ampirik dağılım fonksiyonu olsun. Hemen hemen kesin olarak $F_n = U_n \circ F$'dir. Demek ki $Z_n(t) = \sqrt n \, (U_n(t) - t)$ ile $C_n = \int_0^1 Z_n(t)^2 \, dt$ olur. Sınırlı ölçülebilir fonksiyonlar, $\ell^\infty([0, 1])$'in, $Z_n$'nin ve $B$'nin bütün yollarını içeren kapalı bir $\mathbb{D}$ alt uzayını oluşturur. @lem:dnkc-portmanteau lemmasının 3. maddesi gereğince $Z_n \Rightarrow B$ yakınsaması $\mathbb{D}$'de de sağlanır. $\mathbb{D}$ üzerinde $z \mapsto \int_0^1 z(t)^2 \, dt$ dönüşümü süreklidir, çünkü şu sağlanır:
$$ \Big\lvert \int_0^1 (y^2 - z^2) \, dt \Big\rvert \le \lVert y - z \rVert \, ( \lVert y \rVert + \lVert z \rVert ) . $$
@prop:dnkc-mapping limiti verir. Her $t$ için $n U_n(t)$ değişkeni binomdur, dolayısıyla $E Z_n(t)^2 = t (1 - t)$'dir. Tonelli teoremi gereğince her $n$ için $E \, C_n = \int_0^1 t (1 - t) \, dt = \frac12 - \frac13 = \frac16$ olur. $E B(t)^2 = t (1 - t)$ olduğundan limitin ortalaması da aynıdır.
:::

::: solution exr:dnkc-trimmed-mean
$\varphi$, $a = \alpha$ ve $b = 1 - \alpha$ ile @lem:dnkc-quantile lemmasının kantil dönüşümü olsun ve $\Lambda(g) = \frac{1}{1 - 2\alpha} \int_\alpha^{1-\alpha} g(u) \, du$ olsun. Bu, $\ell^\infty([\alpha, 1 - \alpha])$'daki ölçülebilir fonksiyonlar üzerinde sürekli doğrusal bir dönüşümdür ve $T = \Lambda \circ \varphi$'dir. $\Lambda$ doğrusal ve sürekli olduğundan onu @eq:dnkc-hadamard içindeki fark bölümüne uygulayabiliriz. Demek ki $T$'nin türevi $\Lambda \circ \varphi_F'$'dür. $u = F(y)$, $q = F^{-1}(\alpha)$ ve $q' = F^{-1}(1 - \alpha)$ ile şu elde edilir:
$$ T_F'(h) = - \frac{1}{1 - 2\alpha} \int_\alpha^{1 - \alpha} \frac{h(F^{-1}(u))}{f(F^{-1}(u))} \, du = - \frac{1}{1 - 2\alpha} \int_q^{q'} h(y) \, dy . $$
@thm:dnkc-functional-delta gereğince limit $T_F'(B \circ F)$'dir ve olasılıkta $\sqrt n \, (T(F_n) - T(F)) - T_F'(\sqrt n \, (F_n - F)) \to 0$ olur. Tek bir $x$ gözlemi için, $c(x) = \max(q, \min(q', x))$ olmak üzere, $\int_q^{q'} \mathbf{1}\{x \le y\} \, dy = q' - c(x)$'tir. Demek ki şu sağlanır:
$$ T_F' \big( \sqrt n \, (F_n - F) \big) = \frac{1}{1 - 2\alpha} \, \frac{1}{\sqrt n} \sum_{i=1}^n \big( c(X_i) - E c(X_1) \big) . $$
Limit dağılımı, $\sigma^2 = \operatorname{Var} c(X_1) / (1 - 2\alpha)^2$ olmak üzere $N(0, \sigma^2)$'dir; bu, $[q, q']$'ne taşınmış verinin varyansının, kalan payın karesine bölümüdür.

$N(0, 1)$ ve $\alpha = 0.1$ için $q' = -q = 1.2816$'dır ve $N(0, 1)$'in $\varphi_0$ yoğunluğuyla varyans şudur:
$$ \sigma^2 = \frac{1 - 2\alpha - 2 q' \varphi_0(q') + 2 \alpha q'^2}{(1 - 2\alpha)^2} = 1.0604 . $$
Ortalamanın varyansı $1$, ortancanınki $1.5708$'dir.
:::

::: solution exr:dnkc-lipschitz-functions
$0 < \varepsilon \le 1$, $m = \lfloor 1/\varepsilon \rfloor$ ve $0 \le i \le m$ için $t_i = i \varepsilon$ olsun. $f \in \mathcal{F}$ için $k_i = \lfloor f(t_i)/\varepsilon \rfloor$ olsun. O zaman $k_0 = 0$'dır. $f(t_i)/\varepsilon$ ve $f(t_{i+1})/\varepsilon$ sayıları en çok $1$ kadar farklıdır, dolayısıyla $\lvert k_{i+1} - k_i \rvert \le 1$'dir. Demek ki en çok $3^m \le 3^{1/\varepsilon}$ tane $(k_0, \ldots, k_m)$ dizisi vardır.

Ortaya çıkan her dizi için, dizisi o olan bir $g \in \mathcal{F}$ seçin. $f$'nin dizisi $g$'ninkiyle aynı olsun. O zaman bütün $i$'ler için $\lvert f(t_i) - g(t_i) \rvert < \varepsilon$'dur. Her $t \in [0, 1]$ için $t - t_i \le \varepsilon$ olan bir $t_i \le t$ vardır, dolayısıyla şu sağlanır:
$$ \lvert f(t) - g(t) \rvert \le \lvert f(t) - f(t_i) \rvert + \lvert f(t_i) - g(t_i) \rvert + \lvert g(t_i) - g(t) \rvert < 3 \varepsilon . $$
Demek ki $3 \varepsilon$ yarıçaplı $3^{1/\varepsilon}$ yuvar $\mathcal{F}$'yi örter.

$\lvert f(t) \rvert \le t \le 1$ olduğundan sınıfın zarfı $1$'dir. $[0, 1]$ üzerindeki her $Q$ dağılımı için $\lVert f - g \rVert_{Q,2} \le \sup \lvert f - g \rvert$'dir. Demek ki $0 < \varepsilon \le 1$ için $H(\varepsilon) \le \frac{3 \ln 3}{\varepsilon}$'dur ve şu elde edilir:
$$ J(1) \le \sqrt{3 \ln 3} \int_0^1 \varepsilon^{-1/2} \, d\varepsilon = 2 \sqrt{3 \ln 3} < \infty . $$
$\varepsilon = 1, \frac12, \frac13, \ldots$ için seçilen fonksiyonlar sayılabilir bir alt sınıf oluşturur ve her $f \in \mathcal{F}$ onların düzgün bir limitidir. Demek ki supremumlar için kural sağlanır ve @thm:dnkc-donsker uygulanır. Burada alt grafiklerin VC boyutu sonsuzdur, dolayısıyla @cor:dnkc-vc-donsker yardımcı olmaz.
:::

::: solution exr:dnkc-jump
Burada $t < 0$ için $F(t) = 0$ ve $0 \le t \le 1$ için $F(t) = \frac{1 + t}{2}$'dir. @eq:dnkc-donsker-line ve sürekli $z \mapsto \sup_t z(t)$ dönüşümü gereğince limit $S = \sup_t B(F(t))$'dir. $F$'nin değerleri $0$ ve $[\frac12, 1]$'in bütün noktalarıdır. $B(0) = B(1) = 0$ olduğundan limit $S = \max_{1/2 \le u \le 1} B(u) \ge 0$'dır. $t = 0$ sıçramasında limit sürecin değeri, dağılımı $N(0, \frac14)$ olan $B(\frac12)$'dir.

*Bir Brown hareketi.* $[0, 1)$ üzerindeki $(1 - u) \, W(u/(1-u))$ süreci, yolları sürekli olan bir Gauss sürecidir ve $s \le u$ için kovaryansı $(1 - s)(1 - u) \frac{s}{1-s} = s (1 - u)$'dur. Demek ki dağılımı $B$'nin $[0, 1)$ üzerindeki dağılımıdır. $r = \frac{u}{1-u}$ ve $1 - u = \frac{1}{1 + r}$ ile şunlar elde edilir:
$$ \begin{aligned} P(S \le x) &= P \big( W(r) \le x (1 + r) \text{ şunların hepsi için: } r \ge 1 \big) , \\ P(\sup B > x) &= P \big( W(r) > x (1 + r) \text{ şunların bazısı için: } r \ge 0 \big) . \end{aligned} $$

*Bir doğru.* $a, x > 0$ için $W(a r / x) \sqrt{x/a}$ süreci de bir Brown hareketidir. Demek ki $r = a r'/x$ ve @exr:dnkc-one-side ile şu elde edilir:
$$ \begin{aligned} & P \big( W(r) > a + x r \text{ şunların bazısı için: } r \ge 0 \big) \\ & \quad = P \big( W(r') > \sqrt{a x} \, (1 + r') \text{ şunların bazısı için: } r' \ge 0 \big) = e^{-2 a x} . \end{aligned} $$

*Dağılım.* $w = W(1)$ olsun; dağılımı $N(0, 1)$'dir. $1$ zamanından sonra $W(1 + r) - w$ süreci, $w$'ye bağlı olmayan bir Brown hareketidir. $x (2 + r) - w = (2x - w) + x r$'nin üstüne çıkmamalıdır. Bunun olasılığı $w < 2x$ için $1 - e^{-2x(2x - w)}$, $w \ge 2x$ için $0$'dır. $N(0, 1)$'in $\varphi_0$ yoğunluğuyla şu elde edilir:
$$ \begin{aligned} P(S \le x) &= \int_{-\infty}^{2x} \varphi_0(w) \big( 1 - e^{-4x^2 + 2xw} \big) \, dw \\ &= \Phi(2x) - e^{-2x^2} \int_{-\infty}^{2x} \varphi_0(w - 2x) \, dw , \end{aligned} $$
çünkü $\varphi_0(w) e^{2xw} = \varphi_0(w - 2x) e^{2x^2}$'dir. Son integral $\frac12$'dir. Demek ki $P(S \le x) = \Phi(2x) - \frac12 e^{-2x^2}$ olur.

Sürekli bir $F$ için $x = 1.2239$'un üstündeki olasılık $e^{-2x^2} = 0.05$'tir. Burada $1 - \Phi(2x) + \frac12 e^{-2x^2} = 0.0322$'dir. Sürekli dağılımlar için olan tablo fazla büyük bir olasılık verir.
:::

::: solution exr:dnkc-regression-jump
$m_\theta(x, y) = - (y - \mathbf{1}\{x > \theta\})^2$ olsun. Kestirici $P_n m_\theta$'yı en büyük yapar.

*Ortalama.* $\theta > \theta_0$ için iki ölçüt yalnızca $\theta_0 < x \le \theta$ için farklıdır. Orada $y = 1 + e$'dir ve şu sağlanır:
$$ m_\theta - m_{\theta_0} = - (1 + e)^2 + e^2 = - (1 + 2e) . $$
$\theta < \theta_0$ için yalnızca $\theta < x \le \theta_0$ için farklıdırlar. Orada $y = e$ ve $m_\theta - m_{\theta_0} = - (e - 1)^2 + e^2 = - (1 - 2 e)$'dir. $e$, $X$'e bağlı olmadığından ve ortalaması $0$ olduğundan iki durumda da $P(m_\theta - m_{\theta_0}) = - \lvert \theta - \theta_0 \rvert = - d(\theta)^2$'dir. Demek ki @thm:dnkc-rate teoreminin 1. koşulu $[0, 1]$'in tamamında $c = 1$ ile sağlanır ve $\delta_0 = 1$ alabiliriz.

*Süreç.* $d(\theta) \le \delta$ kümesi $\lvert \theta - \theta_0 \rvert \le \delta^2$ kümesidir. Önce $\theta > \theta_0$ alın. Fonksiyonlar, $g = -(1 + 2e)$ ve $I_\theta = (\theta_0, \theta]$ ile $g \, \mathbf{1}_{I_\theta}$'dır. Zarf, $A = (\theta_0, \theta_0 + \delta^2]$ ile $F_\delta = \lvert g \rvert \, \mathbf{1}_A$'dır. $Q$ için $\lVert F_\delta \rVert_{Q,2} > 0$ olsun ve $R$, $Q$'ya göre yoğunluğu $F_\delta^2 / Q F_\delta^2$ olan dağılım olsun. O zaman şu sağlanır:
$$ \lVert g \mathbf{1}_{I_\theta} - g \mathbf{1}_{I_{\theta'}} \rVert_{Q,2} = \lVert F_\delta \rVert_{Q,2} \, \lVert \mathbf{1}_{I_\theta} - \mathbf{1}_{I_{\theta'}} \rVert_{R,2} . $$
İki $I_\theta$ aralığından biri ötekini içerir, dolayısıyla VC boyutları en çok $1$'dir ve @eq:dnkc-subgraph-bound gereğince $\varepsilon < 1$ için $H(\varepsilon) \le 7 \ln(4/\varepsilon)$ olur. @eq:dnkc-size gereğince $\lvert G_n(m_\theta - m_{\theta_0}) \rvert$'nin supremumunun ortalaması en çok $\lVert F_\delta \rVert_{P,2} \le \delta \, (E (1 + 2e)^2)^{1/2}$'nin bir sabit katıdır. Öteki yan, $1 - 2e$ ile, aynıdır. Demek ki 2. koşul $\omega_n(\delta) = C \delta$ ve $\alpha = 1$ ile sağlanır. Azalarak limitlerine giden rasyonel $\theta$'lar supremumlar için kuralı verir.

*Hız.* Koşul 3, $C \ge 1$ olmak üzere $r_n = \sqrt n / C$ ve $n \ge C^2$ için sağlanır. Koşul 4 için $P_n m_{\hat\theta_n} \ge P_n m_{\theta_0}$'dır. Tutarlılık için $\delta = 1$ kullanın: $\sup_\theta \lvert (P_n - P)(m_\theta - m_{\theta_0}) \rvert$'nin ortalaması en çok $C / \sqrt n$'dir. $\hat\theta_n$ alınırsa bu supremumun en az $d(\hat\theta_n)^2$ olduğu görülür, dolayısıyla olasılıkta $d(\hat\theta_n) \to 0$ olur. Teorem $\sqrt n \, \lvert \hat\theta_n - \theta_0 \rvert^{1/2} = O_P(1)$, yani $n (\hat\theta_n - \theta_0) = O_P(1)$ verir.
:::

::: solution exr:dnkc-bridge-eigenvalues
1. $g(t)$ sol taraf olsun. O zaman şu sağlanır:
$$ g(t) = (1 - t) \int_0^t s \sin(\pi j s) \, ds + t \int_t^1 (1 - s) \sin(\pi j s) \, ds . $$
Demek ki $g(0) = g(1) = 0$'dır. İki kez türev alırız. $g'$'nde integrallerin uçlarından gelen iki terim birbirini götürür ve $g''(t) = - t \sin(\pi j t) - (1 - t) \sin(\pi j t) = - \sin(\pi j t)$ olur. $\frac{1}{\pi^2 j^2} \sin(\pi j t)$ fonksiyonunun ikinci türevi ve $0$ ile $1$'deki değerleri aynıdır. Demek ki ikisi eşittir.
2. $\phi_j(t) = \sqrt2 \sin(\pi j t)$ ve $Z_j = \pi j \int_0^1 B(t) \phi_j(t) \, dt$ olsun. İntegraller Riemann toplamlarının limitleridir, dolayısıyla $Z_j$'ler ortalaması $0$ olan ortak normal değişkenlerdir. 1\. madde şunu verir:
$$ E Z_i Z_j = \pi^2 i j \int_0^1 \! \int_0^1 (\min(s, t) - s t) \, \phi_i(s) \phi_j(t) \, ds \, dt = \frac{j}{i} \int_0^1 \phi_i(t) \phi_j(t) \, dt . $$
Bu, $i = j$ için $1$, öteki durumda $0$'dır, dolayısıyla $Z_j$'ler bağımsızdır ve dağılımları $N(0, 1)$'dir. $\phi_j$ fonksiyonları $L_2([0, 1])$'in tam bir ortonormal sistemidir: bir fonksiyonu $[-1, 1]$'e tek fonksiyon olarak genişletin ve onun Fourier serisini kullanın. $B$'nin yolu için Parseval özdeşliği $\int_0^1 B^2 \, dt = \sum_j \big( \int B \phi_j \, dt \big)^2 = \sum_j Z_j^2 / (\pi^2 j^2)$'dir.
3. $\sum_j j^{-2} = \frac{\pi^2}{6}$ ve $\sum_j j^{-4} = \frac{\pi^4}{90}$ olduğundan ortalama $\frac16$, varyans $\sum_j \frac{2}{\pi^4 j^4} = \frac{1}{45}$'tir. $\lambda \ge 0$ ve dağılımı $N(0, 1)$ olan $Z$ için $E e^{-\lambda a Z^2} = (1 + 2 \lambda a)^{-1/2}$'dir. Baskın yakınsaklık ve Euler'in $\sinh z = z \prod_j \big( 1 + \frac{z^2}{\pi^2 j^2} \big)$ çarpımı şunu verir:
$$ E \exp \Big( - \lambda \int_0^1 B^2 \, dt \Big) = \prod_{j=1}^\infty \Big( 1 + \frac{2 \lambda}{\pi^2 j^2} \Big)^{-1/2} = \Big( \frac{\sqrt{2\lambda}}{\sinh \sqrt{2 \lambda}} \Big)^{1/2} . $$

Anderson ve Darling, ağırlıklı böyle istatistikleri bu yolla ele alır [@andersondarling1952].
:::

::: solution exr:dnkc-normality-table
@ex:dnkc-normality içindeki gibi $N(0, 1)$ verisi alın. Büyüklüğü $20$ olan $100\,000$ simüle edilmiş örneklemde (tohum $20$, $7$, `TestNormalityExercise`) ikinci satırdaki noktaları buluruz. Üçüncü satır yayımlanmış bir tablodur [@abdimolin2007].

| | $\%10$ | $\%5$ | $\%1$ |
| --- | --- | --- | --- |
| simülasyon | $0.1765$ | $0.1920$ | $0.2225$ |
| yayımlanan | $0.1764$ | $0.1920$ | $0.2226$ |

Program, normal ve üstel örneklemleri sırayla aynı rastgele sayı akışından alır. Demek ki ilkinden sonra normal örneklemler, tohum aynı olsa da, örnektekiler değildir. $\%5$ noktasının $0.1918$'den farkı bir standart hatadan küçüktür. Metindeki $0.1918$ kesim noktasıyla test, üstel bir dağılımdan gelen örneklemlerin $\%58.3$'ünü reddeder.
:::

::: solution exr:dnkc-lean
$\frac\varepsilon2$ için olan parantezleri kullanın. Bütün büyük $n$'ler için sonlu sayıdaki uçların ortalamalarının integrallerinden farkı $\frac\varepsilon2$'den küçüktür. Bu, `Filter.eventually_all_finset`'tir. Gerisi monotonluk ve `linarith`'tir.

```lean
open MeasureTheory Filter Topology

example {S : Type*} [MeasurableSpace S] {P : Measure S} (E : ℕ → (S → ℝ) → ℝ)
    (hE : ∀ n, Monotone (E n)) (F : Set (S → ℝ)) (hF : ∀ f ∈ F, Integrable f P)
    (hB : ∀ ε > 0, ∃ B : Finset ((S → ℝ) × (S → ℝ)),
      (∀ b ∈ B, Integrable b.1 P ∧ Integrable b.2 P ∧ ∫ x, b.2 x ∂P < ∫ x, b.1 x ∂P + ε ∧
        Tendsto (E · b.1) atTop (𝓝 (∫ x, b.1 x ∂P)) ∧
        Tendsto (E · b.2) atTop (𝓝 (∫ x, b.2 x ∂P))) ∧
      ∀ f ∈ F, ∃ b ∈ B, b.1 ≤ f ∧ f ≤ b.2) :
    ∀ ε > 0, ∀ᶠ n in atTop, ∀ f ∈ F, |E n f - ∫ x, f x ∂P| < ε := by
  intro ε hε
  obtain ⟨B, hB₁, hB₂⟩ := hB (ε / 2) (by positivity)
  have h : ∀ᶠ n in atTop, ∀ b ∈ B,
      ∫ x, b.1 x ∂P - ε / 2 < E n b.1 ∧ E n b.2 < ∫ x, b.2 x ∂P + ε / 2 := by
    rw [Filter.eventually_all_finset]
    intro b hb
    obtain ⟨-, -, -, h₁, h₂⟩ := hB₁ b hb
    exact (h₁.eventually_const_lt (by linarith)).and (h₂.eventually_lt_const (by linarith))
  filter_upwards [h] with n hn f hf
  obtain ⟨b, hb, hl, hu⟩ := hB₂ f hf
  obtain ⟨i₁, i₂, hw, -, -⟩ := hB₁ b hb
  have a₁ := integral_mono i₁ (hF f hf) hl
  have a₂ := integral_mono (hF f hf) i₂ hu
  have c₁ := hE n hl
  have c₂ := hE n hu
  have := hn b hb
  rw [abs_lt]
  constructor <;> linarith
```
:::
