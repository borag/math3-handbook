---
title: Çözümler
source: content/P7-mathematical-statistics/08-minimax-bounds/solutions.md
source_hash: "cf24df45"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mnlb-opening
1. $E \hat f_h$ ortalaması, bir veri ile bağımsız bir $N(0, h^2)$ değişkeninin toplamının yoğunluğu olan $\varphi_{1 + h^2}$'dir. Demek ki integral $\frac{1}{\sqrt{2\pi (2 + h^2)}}$'dir. Hataya $-2$ çarpanıyla girer ve bu, üçüncü terimdir.
2. $2^{1/r}$ katına.
3. Varyansın mertebesi $\frac{1}{nh}$'dir. Daha büyük bir $n$ için daha küçük bir $h$ ile de küçüktür ve o zaman yanlılık daha küçüktür.
:::

::: answer chk:mnlb-kernel
1. $\beta = 1$ için evet, çünkü $\big\lvert \lvert x \rvert - \lvert y \rvert \big\rvert \le \lvert x - y \rvert$'dir. $\beta = 2$ için hayır, çünkü fonksiyonun $0$'da türevi yoktur.
2. Hız $n^{-1/2}$'dir. $m \ge \beta$ sağlandığından $m = 1$ mertebesi yeterlidir.
3. $q(u) = \frac{9 - 15 u^2}{8}$ polinomunun derecesi $3$'ten küçüktür. Demek ki $\int K^2 = \int q K = q(0) = \frac98$'dir.
:::

::: answer chk:mnlb-regression
1. $l = 0$ için $U = 1$'dir, dolayısıyla $w_i = K(u_i)/\sum_k K(u_k)$'dir.
2. @lem:mnlb-weights lemmasının 2. maddesi gereğince $g(x) = a + bx$ için. $g''(x) \ne 0$ olan pürüzsüz bir $g$ ve simetrik bir $K$ için bir $x$ iç noktasındaki yanlılığın mertebesi $h^2$'dir ve küçük $h$ ve büyük $nh$ için $0$ değildir.
3. O zaman $B_x$, $U(u_i) U(u_i)^{\mathsf T}$'nin bir katıdır ve rankı $1$'dir. $l \ge 1$ için en küçük özdeğeri $0$'dır ve birçok polinomun kareler toplamı aynı en küçük değerdedir. $nh \ge c_0$ koşulu bunu dışarıda bırakır.
:::

::: answer chk:mnlb-two-points
1. İki riskin büyüğü her $n$ için en az $\frac{s^2}{2}$'dir. Ne kadar çok olursa olsun, veri yardımcı olmaz.
2. Çünkü $f_1$ bir olasılık yoğunluğu olmalıdır ve $\int f_0 = 1$ zaten sağlanır.
3. Örneğin gösterimiyle $s = 1$'dir. Demek ki $1 - d_{TV} = 2 \Phi(-1) = 0.3173$'tür ve sınır $\frac{1 \cdot \Phi(-1)}{100} = 0.0016$'dır.
:::

::: answer chk:mnlb-fano
1. Sağ taraf $- \frac{D(P_1 \Vert P_2) + D(P_2 \Vert P_1)}{4 \ln 2} \le 0$'dır. Demek ki hiçbir şey söylemez. İki dağılım için @prop:umpt-error-sum gerekir.
2. Bir tümsek kullanır. İntegralli uzaklık karesinin de tek bir gözlemin göreli entropisinin de mertebesi $m^{-2\beta - 1}$'dir. Demek ki $m^{2\beta + 1}$, $n$ mertebesindedir ve sınırın mertebesi yalnızca $\frac1n$'dir.
3. O zaman bazı çiftler yalnızca bir tümsekte farklıdır. @lem:mnlb-reduction içindeki $4 s^2$ sayısı en küçük uzaklık karesidir, dolayısıyla $m$ mertebesinde bir çarpan kadar daha küçük olurdu.
:::

::: answer chk:mnlb-assouad
1. Aralarındaki uzaklık en az $2s$ olan iki nokta için iki riskin ortalaması en az $\frac{s^2}{2} (1 - d_{TV})$'dir. Bu, @eq:mnlb-le-cam sınırıdır.
2. $10 \cdot 2^9 = 5120$ ayrıt vardır.
3. İlk adımda. $\hat w$ kelimesi $T$'nin her değeri için tanımlıdır ve $d(q(\hat w), q(w)) \le 2 d(T, q(w))$ yalnızca üçgen eşitsizliğini gerektirir.
:::

::: answer chk:mnlb-series
1. $(10^4)^{1/3} = 21.5$'tir, dolayısıyla $N = 21$'dir. $r = 0.01^{4/3} = 0.00215$'tir. Sınırlar $0.0043$ ve $0.00017$'dir.
2. $a_j \ge \frac1\mu$ olanları. $a_j = j^\beta$ için bunlar bütün $j \ge \mu^{-1/\beta}$'lardır.
3. $\Theta(2, 1)$, $\Theta(1, 1)$'in bir alt kümesi olduğundan güvenlidir. Ama hızı orada iyi olmayabilir. $\Theta(1, 1)$ için en iyi doğrusal kuralın varyansı, $\theta = 0$ için bile, $\varepsilon^{4/3}$ mertebesindedir. $\Theta(2, 1)$ için minimaks hız ise daha küçük olan $\varepsilon^{8/5}$'tir.
:::

::: answer chk:mnlb-adaptation
1. Teorem $2 \ln d + 1$ verir. İspat $d \cdot \rho(0) \le 1$ verir.
2. $d$ koordinat vardır ve $\theta_j$'lerin neredeyse hepsi $0$ olabilir. $\rho(0) \le 1$ ile sınır, hiç eşik olmadan elde edilen risk olan $d$ olurdu.
3. Değerler $-1.5$, $0$ ve $0.5$'tir.
:::

::: answer chk:mnlb-privacy
1. $\varepsilon = \ln \frac{0.75}{0.25} = \ln 3 = 1.099$.
2. Cevabın dağılımı bütün $x$ değerleri için aynıdır. Demek ki cevapta bilgi yoktur.
3. $p = 0.7311$ ile $\hat\pi = \frac{0.4 - 0.2689}{0.4621} = 0.284$ elde ederiz.
:::

::: answer chk:mnlb-computing
1. $x_i$'deki kestirim, $x_i$'nin kendi tümseğini de içerir; bunun yüksekliği $\frac{K(0)}{nh}$'dir. Demek ki $h \to 0$ için $\frac1n \sum_i \hat f_h(x_i)$ sonsuza gider. Bu toplamı kullanan bir ölçüt en küçük bant genişliğini alırdı.
2. Evet. @eq:mnlb-cv-mean gereğince ortalaması, hata eksi $\int f^2$'dir ve iyi bir $h$ için bu negatiftir.
3. Eğim $-\frac23$'tür.
:::

## Alıştırmalar

::: solution exr:mnlb-histogram
$x$, $[a, a + h)$ hücresinde olsun ve $p = \int_a^{a+h} f$ olsun. Hücredeki veri sayısı binomdur, dolayısıyla $E \hat f(x) = \frac ph$, $f$'nin hücre üzerindeki ortalamasıdır. $f \in \mathcal{P}(1, L)$ için $f(x)$'ten farkı en çok $Lh$'dir. Varyans, @lem:mnlb-bounded lemmasındaki $F$ ile, $\frac{p(1-p)}{n h^2} \le \frac{Fh}{n h^2} = \frac{F}{nh}$'dir. Demek ki hata kareler ortalaması en çok $L^2 h^2 + \frac{F}{nh}$'dir. $h = n^{-1/3}$ için mertebesi $n^{-2/3}$'tür.

$x = a$ bir hücrenin sol ucu olsun. O zaman yanlılık şudur:
$$ \frac1h \int_0^h \big( f(x + t) - f(x) \big) \, dt = \frac1h \int_0^h \big( f'(x) t + o(t) \big) \, dt = \frac h2 f'(x) + o(h) . $$
Demek ki histogram daha fazla pürüzsüzlükten yararlanmaz. $\beta = 2$ için çekirdek kestirimlerinin hızı $n^{-4/5}$'tir. $x$ her $n$ için bir hücrenin sol ucuysa histogramın oradaki hızı en iyi durumda $n^{-2/3}$'tür.
:::

::: solution exr:mnlb-two-normals
Mertebesi tek sayı olan momentler simetri gereğince $0$'dır ve bütün momentler sonludur. İntegral $a + b$, ikinci moment $a + b c^2$'dir. Demek ki $a + b = 1$ ve $a + b c^2 = 0$ gerekir. Bu şunu verir:
$$ b = - \frac{1}{c^2 - 1} , \qquad a = \frac{c^2}{c^2 - 1} . $$
$c^2 = 2$ için çekirdek $2 \varphi_1 - \varphi_2$'dir.
:::

::: solution exr:mnlb-uniform-kernel
$R = \int_{-1}^1 \frac14 \, du = \frac12$ ve $\kappa = \int_{-1}^1 \frac12 u^2 \, du = \frac13$'tür. Demek ki $S = \frac19 \cdot \frac{3}{8 \sqrt\pi \, \sigma^5} = \frac{1}{24 \sqrt\pi \, \sigma^5}$'tir. Dolayısıyla şu elde edilir:
$$ h = \Big( \frac{R}{S n} \Big)^{1/5} = (12 \sqrt\pi)^{1/5} \, \sigma n^{-1/5} = 1.843 \, \sigma n^{-1/5} . $$
:::

::: solution exr:mnlb-die
Doğru cevabın olasılığı $p = \frac56$'dır. İki farklı gerçek için bir cevabın olasılıklarının oranı en çok $\frac{5/6}{1/6} = 5$'tir, dolayısıyla $\varepsilon = \ln 5 = 1.609$'dur. @eq:mnlb-warner kestirimi $\hat\pi = \frac{0.4 - 1/6}{2/3} = 0.35$'tir. @ex:mnlb-private-survey gereğince varyans, açık cevaplar için olanın $\big( \frac{5 + 1}{5 - 1} \big)^2 = 2.25$ katıdır. Demek ki böyle $2250$ cevap gerekir.
:::

::: solution exr:mnlb-uniform-end
İki örneklemin yoğunlukları $[0, 1]^n$ üzerinde $1$ ve $[0, 1 + \delta]^n$ üzerinde $(1 + \delta)^{-n}$'dir. Minimumlarının integrali $1 - d_{TV} = (1 + \delta)^{-n}$'dir. Demek ki $d_{TV} = 1 - (1 + \delta)^{-n}$ olur.

$\delta = \frac2n \le 2$ alın. İki parametre $2s = \delta$ kadar farklıdır. @thm:mnlb-le-cam ve $\big( 1 + \frac2n \big)^n \le e^2$ gereğince iki riskin büyüğü en az şudur:
$$ \frac{\delta^2}{8} (1 + \delta)^{-n} \ge \frac{1}{2 n^2} \, e^{-2} \ge \frac{0.067}{n^2} . $$
Verinin $M$ maksimumunun hızı budur. $\theta = 1$ için yoğunluğu $n t^{n-1}$'dir, dolayısıyla şu sağlanır:
$$ E (1 - M)^2 = 1 - \frac{2n}{n + 1} + \frac{n}{n + 2} = \frac{2}{(n + 1)(n + 2)} . $$
Öteki $\theta$'lar için bu, $\theta^2 \le 9$ ile çarpılır. Dağılımın desteği $\theta$'ya bağlı olduğundan hız $n^{-1}$ değil, $n^{-2}$'dir.
:::

::: solution exr:mnlb-derivative
*Alt sınır.* @thm:mnlb-point-lower teoreminin ispatını $K(u) = u \, \eta(u)$ tümseğiyle izleyin. Bu, tek fonksiyondur, dolayısıyla $\int K = 0$'dır. $[-1, 1]$ dışında $0$'dır ve $\lvert K \rvert \le 1$ ve $K'(0) = \eta(0) = 1$'dir. @eq:mnlb-bump içindeki $f_1$ ile $x_0$'daki türevler $2s = L_1 h^{\beta - 1}$ kadar farklıdır. Sınıf ve @eq:mnlb-chi-bound değişmez, dolayısıyla $h = (2Cn)^{-1/(2\beta + 1)}$ yine $d_{TV} \le \frac12$ verir. İki riskin büyüğü en az $\frac{s^2}{4} = \frac{L_1^2}{16} h^{2\beta - 2}$'dir ve bunun mertebesi $n^{-2(\beta - 1)/(2\beta + 1)}$'dir.

*Üst sınır.* $\hat f_h'(x) = - \frac{1}{n h^2} \sum_i K' \big( \frac{X_i - x}{h} \big)$'dir. Kısmi integrasyon şunu verir:
$$ E \hat f_h'(x) = - \frac1h \int K'(u) f(x + hu) \, du = \int K(u) f'(x + hu) \, du . $$
$f'$ fonksiyonu $\Sigma(\beta - 1, L)$'dedir. @thm:mnlb-kernel-upper teoremindeki gibi yanlılık mutlak değerce en çok $\frac{L}{(l-1)!} h^{\beta - 1} \int \lvert u \rvert^{\beta - 1} \lvert K \rvert$'dir. Varyans en çok $\frac{1}{n h^4} E K' \big( \frac{X_1 - x}{h} \big)^2 \le \frac{F}{n h^3} \int (K')^2$'dir. $h = n^{-1/(2\beta + 1)}$ için hem $h^{2\beta - 2}$ hem $\frac{1}{n h^3}$, $n^{-2(\beta - 1)/(2\beta + 1)}$'e eşittir.
:::

::: solution exr:mnlb-many-dimensions
*Üst sınır.* $K \ge 0$, $\mathbb{R}^d$ üzerinde, birim yuvarın dışında $0$ olan sınırlı bir yoğunluk olsun. $\frac{1}{n h^d} \sum_i K \big( \frac{X_i - x}{h} \big)$ kestirimini alın. Ortalaması $\int K(u) f(x + hu) \, du$'dur, dolayısıyla yanlılık en çok $L h^\beta \int \lvert u \rvert^\beta K(u) \, du$'dur. $h = 1$ için bu, @lem:mnlb-bounded lemmasındaki gibi, sınıfın bütün yoğunlukları için $F = \sup K + L$ sınırını da verir. Varyans en çok $\frac{F}{n h^d} \int K^2$'dir. $h = n^{-1/(2\beta + d)}$ için iki terimin de mertebesi $n^{-2\beta/(2\beta + d)}$'dir.

*Alt sınır.* $f_0$ için, ortalaması $x_0$ ve kovaryans matrisi $\tau^2 \mathbf{1}_d$ olan normal yoğunluğu alın. Büyük bir $\tau$ için koşulu $\frac L2$ ile sağlar. $e_1$ birinci birim vektör olmak üzere $K(u) = \eta(\lvert u \rvert) - \eta(\lvert u - 2 e_1 \rvert)$ tümseğini alın. İntegrali $0$'dır ve $K(0) = 1$'dir. @eq:mnlb-chi-bound içinde tümseğin hacmi şimdi $h$ değil, $h^d$'dir. Demek ki örneklemlerin göreli entropisi en çok $n C h^{2\beta + d}$'dir. $h = (2Cn)^{-1/(2\beta + d)}$ ile $\frac{L_1^2}{16} h^{2\beta}$ sınırının mertebesi $n^{-2\beta/(2\beta + d)}$'dir.

$\beta = 1$ ve $d = 10$ için üs $\frac{2}{12} = \frac16$'dır. Hatanın yarısı, verinin $2^6 = 64$ katına mal olur.
:::

::: solution exr:mnlb-fano-normal
$W$, $m = d$ ile @lem:mnlb-varshamov-gilbert lemmasındaki bir kelimeler kümesi olsun ve $w \in W$ için $\theta_w = \delta w$ olsun. Bu noktaların ikisinin uzaklığının karesi en az $\frac{\delta^2 d}{8}$'dir. Buna $(2s)^2$ diyoruz. İki örneklemin göreli entropisi $\frac n2 \lvert \theta_w - \theta_{w'} \rvert^2 \le \frac{n \delta^2 d}{2}$'dir. $\ln M \ge \frac d8 \ln 2$ olduğundan @lem:mnlb-fano içindeki ortalama hata en az şudur:
$$ 1 - \frac{4 n \delta^2}{\ln 2} - \frac8d . $$
$\delta^2 = \frac{\ln 2}{16 n}$ alın. $d \ge 32$ için ortalama hata en az $1 - \frac14 - \frac14 = \frac12$'dir. @lem:mnlb-reduction gereğince risklerden biri en az $\frac{s^2}{2} = \frac{\delta^2 d}{64} = \frac{\ln 2}{1024} \cdot \frac dn$'dir. Sayı $c = \frac{\ln 2}{1024} \approx 0.00068$'dir.
:::

::: solution exr:mnlb-assouad-normal
Koordinatları $\pm \delta$ olan $2^d$ tane $\theta$ noktasını alın. Uzaklıklarının karesi, farklı işaretlerin sayısının $4 \delta^2$ katıdır, dolayısıyla @eq:mnlb-cube-distance $s = \delta$ ile sağlanır. İki komşunun ortalamaları bir koordinatta $2\delta$ kadar farklıdır. O koordinatın örneklem ortalaması yeterlidir, dolayısıyla $1 - d_{TV} = 2 \Phi(-\sqrt n \, \delta)$'dır. $v = \sqrt n \, \delta$ ile @thm:mnlb-assouad teoreminin sınırı şudur:
$$ \frac d2 \, \delta^2 \cdot 2 \Phi(-v) = \frac dn \, v^2 \Phi(-v) . $$
@ex:mnlb-normal-mean gereğince en büyük değer $0.1657 \, \frac dn$'dir. Gerçek minimaks risk $\frac dn$'dir, dolayısıyla kayıp her $d$ için $6$ çarpanı kadardır. Önceki alıştırmadaki Fano sınırı yaklaşık $1500$ çarpanı kadar kaybeder.
:::

::: solution exr:mnlb-finite-variance
Tek bir gözlem için $N(t, \sigma^2)$ ve $N(-t, \sigma^2)$ dağılımlarını alın ve $\psi$, $s = t$ olmak üzere $q = \pm t$ noktaları için @lem:mnlb-reduction lemmasındaki test olsun. Bu lemma gereğince $\psi$'nin her hatası en çok $\lvert T - \mu \rvert \ge t$ olmasının olasılığıdır, dolayısıyla en çok $\delta$'dır. Örneklemlerin göreli entropisi $n \frac{(2t)^2}{2 \sigma^2} = \frac{2 n t^2}{\sigma^2}$'dir. @prop:umpt-error-sum ve @prop:umpt-affinity-bounds önermesinin 3. maddesi gereğince şu sağlanır:
$$ 2 \delta \ge 1 - d_{TV} \ge \tfrac12 \exp \Big( - \frac{2 n t^2}{\sigma^2} \Big) . $$
Bunu $t$ için çözün: $t \ge \sigma \sqrt{\ln (\frac{1}{4\delta})/(2n)}$ elde ederiz.

Ortalamaların ortancasının hatası $1 - \delta$ olasılıkla en çok yaklaşık $5.7 \, \sigma \sqrt{\ln(\frac1\delta)/n}$'dir. Küçük $\delta$ için bunun mertebesi alt sınırınkiyle aynıdır ve yalnızca sabiti daha büyüktür. Demek ki varyansı sonlu olan bütün dağılımlar için hiçbir kestiricinin mertebesi daha iyi değildir.
:::

::: solution exr:mnlb-square-integral
$B = \sup f$, $\Psi = \Psi(f)$ ve $g = f - \Psi$ olsun. O zaman $E g(X) = \int f^2 - \Psi = 0$ ve $\lvert g \rvert \le B$'dir. $\lvert t \rvert \le \frac1B$ için $f_t = f (1 + t g)$ fonksiyonu bir yoğunluktur. $\int f^2 g = E \big( g(X) f(X) \big) = \operatorname{Var} f(X) = V$ olduğundan şu sağlanır:
$$ \Psi(f_t) = \int f^2 (1 + tg)^2 = \Psi + 2 t V + t^2 \int f^2 g^2 \ge \Psi + 2 t V . $$
@eq:mnlb-chi-bound içindeki ilk adım gereğince göreli entropi en çok şudur:
$$ D(f_t \Vert f) \le \ln \int \frac{f_t^2}{f} = \ln (1 + t^2 V) \le t^2 V . $$
$t = \frac{1}{\sqrt{2 n V}}$ alın; bu, $n \ge \frac{B^2}{2V}$ için en çok $\frac1B$'dir. O zaman örneklemlerin göreli entropisi en çok $\frac12$'dir ve $d_{TV} \le \frac12$ olur. $s = tV$ ile @thm:mnlb-le-cam gereğince $f$ ve $f_t$ için iki riskin büyüğü en az $\frac{t^2 V^2}{4} = \frac{V}{8n}$'dir.

Ancak ve ancak $f(X)$ hemen hemen kesin olarak sabitse, yani $f$, $\{f > 0\}$ kümesi üzerinde, uzunluğu $0$ olan bir küme dışında, sabitse $V = 0$'dır. Bir örnek düzgün yoğunluktur. O zaman bu küme üzerinde $g = 0$ ve $f_t = f$'dir. Düzgün yoğunluk için $\Psi$ en küçük değeri olan $1$'i alır, dolayısıyla yoğunluktaki $t$ mertebesinde küçük bir değişim $\Psi$'yi yalnızca $t^2$ mertebesinde değiştirir.
:::

::: solution exr:mnlb-hard-threshold
$\lvert y \rvert > \lambda$ için $h(y) = y$, öteki durumda $h(y) = 0$ olsun. Tek bir $y = \theta + \xi$ koordinatına ve onun $\rho(\theta)$ riskine bakarız ve $\theta \ge 0$ olsun.

*$\theta \ge 1$ olsun.* $y$ tutulursa hata $\lvert \xi \rvert$'dir. Tutulmazsa hata $\theta \le \lvert y \rvert + \lvert \xi \rvert \le \lambda + \lvert \xi \rvert$'dir. Demek ki $\rho(\theta) \le E (\lambda + \lvert \xi \rvert)^2 \le 2 \lambda^2 + 2$ olur.

*$\theta \le 1$ olsun.* O zaman $\rho(\theta) \le \theta^2 + q(\theta)$'dır ve burada
$$ q(\theta) = E \, \xi^2 \mathbf{1}_{\lvert \theta + \xi \rvert > \lambda} = \int_{\lambda - \theta}^\infty x^2 \varphi(x) \, dx + \int_{\lambda + \theta}^\infty x^2 \varphi(x) \, dx . $$
$\psi(x) = x^2 \varphi(x)$ olsun. O zaman $q'(\theta) = \psi(\lambda - \theta) - \psi(\lambda + \theta)$ ve $q''(\theta) = - \psi'(\lambda - \theta) - \psi'(\lambda + \theta)$'dır. Burada $\psi'(x) = 2x \varphi(x) - x^3 \varphi(x)$'tir. $x \ge 0$ için birinci kısım $[0, 0.484]$'te, ikincisi $[0, 0.463]$'tedir ve maksimumları $x = 1$ ve $x = \sqrt3$'tedir. Demek ki, $x < 0$ için de, $\lvert \psi' \rvert \le \frac12$'dir ve $\lvert q'' \rvert \le 1$'dir. $q'(0) = 0$ olduğundan $q(\theta) \le q(0) + \frac{\theta^2}{2}$ elde ederiz.

Kısmi integrasyon $q(0) = 2 \big( \lambda \varphi(\lambda) + \Phi(-\lambda) \big)$ verir. $e^{-\lambda^2/2} = \frac1d$'dir, dolayısıyla $\varphi(\lambda) = \frac{1}{\sqrt{2\pi} \, d}$'dir. @thm:mnlb-oracle teoreminin ispatındaki gibi $\Phi(-\lambda) \le \frac12 e^{-\lambda^2/2} = \frac{1}{2d}$'dir. Demek ki $q(0) \le \frac{\lambda + 1}{d}$'dir ve şu elde edilir:
$$ \rho(\theta) \le \tfrac32 \theta^2 + \frac{\lambda + 1}{d} \le (2 \lambda^2 + 2) \Big( \theta^2 + \frac1d \Big) . $$

İki durumda da $\rho(\theta) \le (4 \ln d + 2) \big( \frac1d + \min(\theta^2, 1) \big)$'dir. $d$ koordinat üzerinden toplam, iddianın kendisidir.
:::

::: solution exr:mnlb-unbiased-risk
$\rho_N = \sum_{j > N} \theta_j^2$, $W_N = \sum_{j \le N} (\xi_j^2 - 1)$ ve $S_N = \sum_{j \le N} \theta_j \xi_j$ olsun.

*Madde 1.* $y_j^2 = \theta_j^2 + 2 \varepsilon \theta_j \xi_j + \varepsilon^2 \xi_j^2$'yi $C_N$'de yerine koyun. Bu şunu verir:
$$ C_N + \sum_j \theta_j^2 = R_N - \varepsilon^2 W_N - 2 \varepsilon S_N . $$
$W_N$'nin ve $S_N$'nin ortalamaları $0$'dır.

*Madde 2.* $0 \le v \le \frac14$ için $\ln E e^{v (\xi^2 - 1)} = - v - \frac12 \ln(1 - 2v) = \sum_{k \ge 2} \frac{(2v)^k}{2k} \le \frac{v^2}{1 - 2v} \le 2 v^2$'dir. $v = \frac a4$ ile $e^{v W_N}$ için Markov eşitsizliği gereğince olasılık en çok şudur:
$$ \exp \Big( 2 N \frac{a^2}{16} - \frac a4 (aN + t) \Big) = e^{-a^2 N/8 - at/4} . $$

*Madde 3.* İlk $N$ katsayıya izdüşümün kaybı $L_N = R_N + \varepsilon^2 W_N$'dir. $N_0$, $N \le m$ için $R_N$'si en küçük olan bir sayı olsun. $C_{\hat N} \le C_{N_0}$'dan şunu elde ederiz:
$$ R_{\hat N} \le R_{N_0} + \varepsilon^2 (W_{\hat N} - W_{N_0}) + 2 \varepsilon (S_{\hat N} - S_{N_0}) . $$
Bilinmeyen $\hat N$ yerindeki iki rastgele kısma sınır buluruz. $0 < a < \frac12$ olsun.

Önce $Z_1 = \max_N (W_N - aN)_+$ olsun. Madde 2 ve $\sum_{N \ge 1} e^{-a^2 N/8} \le \frac{8}{a^2}$ gereğince şu sağlanır:
$$ E Z_1 = \int_0^\infty P(Z_1 \ge t) \, dt \le \frac{8}{a^2} \int_0^\infty e^{-at/4} \, dt = \frac{32}{a^3} . $$
Ayrıca $\varepsilon^2 W_{\hat N} \le a \varepsilon^2 \hat N + \varepsilon^2 Z_1 \le a R_{\hat N} + \varepsilon^2 Z_1$'dir.

Sonra $M_N = R_N + R_{N_0}$ ve $Z_2 = \max_N \big( 2 \varepsilon (S_N - S_{N_0}) - a M_N \big)_+$ olsun. Sabit $N$ için $2 \varepsilon (S_N - S_{N_0})$ değişkeni normaldir, ortalaması $0$ ve varyansı, $\rho = \rho_N + \rho_{N_0}$ olmak üzere, $4 \varepsilon^2 \lvert \rho_N - \rho_{N_0} \rvert \le 4 \varepsilon^2 \rho$'dur. $M_N \ge \rho + N \varepsilon^2$ olduğundan $M_N^2 \ge 2 \rho N \varepsilon^2$ ve $M_N \ge \rho$'dur. Demek ki $t > 0$ için şu sağlanır:
$$ P \big( 2 \varepsilon (S_N - S_{N_0}) \ge a M_N + t \big) \le \exp \Big( - \frac{(a M_N + t)^2}{8 \varepsilon^2 \rho} \Big) \le e^{-a^2 N/4 - at/(4 \varepsilon^2)} . $$
$\rho = 0$ için olasılık $0$'dır. $e^{-a^2 N/4}$'ün $N \ge 0$ üzerinden toplamı en çok $1 + \frac{4}{a^2} \le \frac{5}{a^2}$'dir. Demek ki $E Z_2 \le \frac{5}{a^2} \cdot \frac{4 \varepsilon^2}{a} = \frac{20 \varepsilon^2}{a^3}$ olur.

Bu maddenin ilk eşitsizliğinde ortalamayı alın. $E W_{N_0} = 0$ olduğundan şu sağlanır:
$$ E R_{\hat N} \le R_{N_0} + a E R_{\hat N} + \frac{32 \varepsilon^2}{a^3} + a E R_{\hat N} + a R_{N_0} + \frac{20 \varepsilon^2}{a^3} . $$
Demek ki $(1 - 2a) E R_{\hat N} \le (1 + a) R_{N_0} + 52 \varepsilon^2/a^3$'tür. Risk şudur:
$$ E L_{\hat N} = E R_{\hat N} + \varepsilon^2 E W_{\hat N} \le (1 + a) E R_{\hat N} + \frac{32 \varepsilon^2}{a^3} . $$
$a = \frac18$ için $R_{N_0}$'ın çarpanı $\frac{(9/8)^2}{3/4} = 1.6875 \le 2$'dir. $\varepsilon^2$'nin çarpanı $512 \, (1.5 \cdot 52 + 32) = 56\,320$'dir. İspat onu küçük yapmaya çalışmaz.

*Elipsoitler.* $m$, $m \ge \varepsilon^{-2}$ olan en küçük tam sayı olsun ve $\beta$ ile $Q$ sabit olsun. Küçük $\varepsilon$ için @thm:mnlb-projection teoremindeki $N$ en çok $m$'dir ve $\varepsilon^2 \le r$'dir. Demek ki $\Theta(\beta, Q)$ üzerindeki en kötü risk en çok $4 r + C \varepsilon^2 \le (4 + C) r$'dir. Kural ne $\beta$'yı ne $Q$'yu kullanır. Demek ki bütün bu elipsoitlerin ailesi için, logaritma olmadan, bir uyarlanır kestiricidir.
:::

::: solution exr:mnlb-pinsker
*Madde 1.* $T = \mu^{-1/\beta}$ olsun; demek ki $\frac1\mu = T^\beta$'dır. O zaman @eq:mnlb-mu, $\varepsilon^2 \sum_{j < T} j^\beta (T^\beta - j^\beta) = Q$ biçimini alır. $\varepsilon \to 0$ için $T \to \infty$ olur ve toplamların $T$'ye bölümleri integrallere gider. Demek ki sol taraf şudur:
$$ (1 + o(1)) \, \varepsilon^2 T^{2\beta + 1} \int_0^1 x^\beta (1 - x^\beta) \, dx = (1 + o(1)) \, \varepsilon^2 T^{2\beta + 1} \frac{\beta}{(\beta + 1)(2\beta + 1)} . $$
Dolayısıyla $T = (1 + o(1)) \big( \frac{Q}{\varepsilon^2} \cdot \frac{(\beta + 1)(2\beta + 1)}{\beta} \big)^{1/(2\beta + 1)}$ olur. Risk şudur:
$$ \varepsilon^2 \sum_{j < T} \Big( 1 - \frac{j^\beta}{T^\beta} \Big) = (1 + o(1)) \, \varepsilon^2 T \int_0^1 (1 - x^\beta) \, dx = (1 + o(1)) \, \varepsilon^2 T \frac{\beta}{\beta + 1} . $$
$T$'yi burada yerine koyun. $\varepsilon^2 (Q/\varepsilon^2)^{1/(2\beta + 1)} = r$'dir. Öteki çarpanlar $\big( \frac{\beta}{\beta + 1} \big)^{1 - 1/(2\beta + 1)} (2\beta + 1)^{1/(2\beta + 1)} = P_\beta$'dır.

*Madde 2.* $N$ katsayı için risk $N \varepsilon^2 + \sum_{j > N} \theta_j^2$'dir. Elipsoit üzerindeki en büyük değeri, bütün ağırlık $\theta_{N+1}$'deyken, $N \varepsilon^2 + Q (N + 1)^{-2}$'dir. $N = (c + o(1)) (Q/\varepsilon^2)^{1/3}$ için bu $(c + c^{-2} + o(1)) \, r$'dir. $c + c^{-2}$'nin en küçük değeri $c = 2^{1/3}$'tedir ve $2^{1/3} + 2^{-2/3} = 3 \cdot 2^{-2/3}$'tür. Mertebesi başka olan bir $N$ daha büyük bir risk verir.

*Madde 3.* Bir $t$ doğal sayısı için $\sum_{j < t} j (t - j) = \frac{t (t^2 - 1)}{6}$'dır. Demek ki $Q = 1$ ile @eq:mnlb-mu, $\varepsilon^2 = \frac{6}{t (t^2 - 1)}$ der. Risk $\varepsilon^2 \sum_{j < t} \big( 1 - \frac jt \big) = \varepsilon^2 \frac{t - 1}{2}$'dir. $t = 40$ için bu $\varepsilon = \sqrt{\frac{6}{40 \cdot 1599}} = 0.00969$ verir. $r = \varepsilon^{4/3}$ ile risk $0.8860 \, r$'dir. Limit $0.9086 \, r$'dir, dolayısıyla fark $\%2.5$'tir.
:::

::: solution exr:mnlb-jump
$E \hat f_h(x) = \frac{1}{2h} \int_{x - h}^{x + h} f$'dir. $h \le x \le 1 - h$ için bu $1$'dir. $-h \le x \le h$ için $\frac{x + h}{2h}$'dir ve sağ uç simetriktir.

*Yanlılık.* $[-h, 0]$ üzerinde yanlılığın karesi, integrali $\frac{h}{12}$ olan $\big( \frac{x + h}{2h} \big)^2$'dir. $[0, h]$ üzerinde, integrali yine $\frac{h}{12}$ olan $\big( \frac{h - x}{2h} \big)^2$'dir. İki uç birlikte $\frac h3$ verir.

*Varyans.* $\frac1h K \big( \frac{\cdot}{h} \big)$ çekirdeğinin karesi, çekirdeğin $\frac{1}{2h}$ katıdır. Demek ki $\hat f_h(x)$'in varyansı $\frac1n \big( \frac{1}{2h} E \hat f_h(x) - (E \hat f_h(x))^2 \big)$'dir. $E \hat f_h$'nin integrali $1$'dir. Karesinin integrali $1 - 2h + 2 \int_{-h}^h \big( \frac{x + h}{2h} \big)^2 dx = 1 - 2h + \frac{4h}{3} = 1 - \frac{2h}{3}$'tür. İki kısmın toplamı formülün kendisidir.

$h$'ye göre türev $\frac13 + \frac{2}{3n} - \frac{1}{2 n h^2}$'dir. Demek ki en küçük hata $h = \sqrt{\frac{3}{2n + 4}}$'tedir. `examples/P7/rates/` içindeki `TestJump` fonksiyonu tabloyu hesaplar:

| $n$ | En küçük hata | Önceki satırdan eğim |
| --- | --- | --- |
| $10^2$ | $0.0725$ | |
| $10^3$ | $0.0248$ | $-0.465$ |
| $10^4$ | $0.00807$ | $-0.489$ |
| $10^5$ | $0.00257$ | $-0.496$ |
| $10^6$ | $0.000815$ | $-0.499$ |

Büyük $n$ için ana terimler, en küçük değeri $\sqrt{\frac{2}{3n}}$ olan $\frac h3 + \frac{1}{2nh}$'dir. Demek ki eğimin limiti $-\frac12$'dir. Düzgün yoğunluğun $0$'da ve $1$'de sıçramaları vardır ve $\mathbb{R}$ üzerinde hiçbir $\Sigma(\beta, L)$ sınıfında değildir. Her sıçramanın çevresinde $h$ mertebesinde bir uzunluk üzerinde yanlılığın mertebesi $1$'dir. Demek ki yanlılık karesinin integralinin mertebesi $h^4$ değil, $h$'dir ve $-\frac45$ eğimi daha fazla pürüzsüzlük gerektirir.
:::

::: solution exr:mnlb-lean
Her $x$ için sağdaki iki terim, karelerin en az $\min(p_0, p_1)$ katıdır ve $2 (T - a)^2 + 2 (T - b)^2 = (b - a)^2 + (2T - a - b)^2$'dir.

```lean
example {X : Type*} [Fintype X] (p₀ p₁ T : X → ℝ) (a b : ℝ)
    (h₀ : ∀ x, 0 ≤ p₀ x) (h₁ : ∀ x, 0 ≤ p₁ x) :
    (b - a) ^ 2 / 2 * ∑ x, min (p₀ x) (p₁ x) ≤
      ∑ x, p₀ x * (T x - a) ^ 2 + ∑ x, p₁ x * (T x - b) ^ 2 := by
  rw [Finset.mul_sum, ← Finset.sum_add_distrib]
  apply Finset.sum_le_sum
  intro x _
  have hm : 0 ≤ min (p₀ x) (p₁ x) := le_min (h₀ x) (h₁ x)
  have h1 := mul_le_mul_of_nonneg_right (min_le_left (p₀ x) (p₁ x)) (sq_nonneg (T x - a))
  have h2 := mul_le_mul_of_nonneg_right (min_le_right (p₀ x) (p₁ x)) (sq_nonneg (T x - b))
  have h3 := mul_nonneg hm (sq_nonneg (2 * T x - a - b))
  nlinarith
```
:::
