---
title: "Çözümler"
source: content/N13-harmonic-analysis/09-weights/solutions.md
source_hash: "9f3f0c01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hwt-opening
1. Burada $n = 2$ ve $p = 3$'tür. Demek ki $M$ ancak ve ancak $-2 < a < 4$ ise sınırlıdır.
2. $f = 1_{[1, 2]}$ için sağ taraf $0$'dır. $[0, 1]$ üzerinde $Mf \ge \frac16$'dır, dolayısıyla sol taraf pozitiftir.
3. $f_Q$ ile bölmede. $f_Q$ sonsuz olabilecekse $Q$ üzerinde sınırlı olan $f = (w + \varepsilon)^{-1/(p-1)}$'i alın. O zaman $f^p w \le f$'dir ve bölmeden sonra $\varepsilon \to 0$ yaparız.
:::

::: answer chk:hwt-condition
1. Aynı sayıdır. Birinci çarpan $5$ ile, ikincisi $(5^{-1/(p-1)})^{p-1} = \frac15$ ile çarpılır.
2. $\frac32$'dir, çünkü $p = p' = 2$'dir. Ağırlık $A_1$'dedir. @ex:hwt-log-weight örneğindeki gibi $|a| \le b$ olsun. $[a, b]$ üzerindeki ortalama en çok $[0, \frac b2]$ üzerindeki $2 (\frac b2)^{-1/2}$ ortalamasıdır ve bu $2 \sqrt2 \, w(b)$'dir.
3. Yakın parçada. Kolmogorov eşitsizliğinin çarpanı $\frac{1}{1-s}$'dir. $Mf_1$ fonksiyonu yalnızca zayıf $L^1$'dedir ve $Q$ üzerindeki integrali sonsuz olabilir.
:::

::: answer chk:hwt-weak
1. @eq:hwt-share gereğince $\frac14 \le 4 \, \frac{w(E)}{w(Q)}$'dur. Demek ki pay en az $\frac{1}{16}$'dır.
2. Merkezli yuvarlar için @thm:hmx-radon, her Radon ölçüsü için yalnızca $n$'ye bağlı bir sabitle geçerlidir. $x$'i içeren bütün yuvarlar için böyle bir teoremimiz yoktur, dolayısıyla sabit $w$'ye bir yoldan daha bağlı olabilirdi.
3. $p > 2$ için. O zaman @prop:hwt-power gereğince $M$, $L^p(|x| \, dx)$ üzerinde sınırlıdır, dolayısıyla zayıf sınır geçerlidir. $1 < p \le 2$ için $|x|^{-1/(p-1)}$'in $[0, 1]$ üzerindeki ortalaması sonsuzdur, dolayısıyla $|x|$, $A_p$'de değildir. $p = 1$ için @eq:hwt-a1 koşulu da geçersizdir, çünkü $|x|$'in $[0, 1]$ üzerindeki esas infimumu $0$'dır.
:::

::: answer chk:hwt-reverse-holder
1. Yalnızca $\varepsilon < 1$ için, çünkü $w^{1 + \varepsilon} = |x|^{-(1 + \varepsilon)/2}$, $0$ yakınında integrallenebilir olmalıdır.
2. $2^{nk}$ ile $|Q_j \cap U_{k+1}|$ için sınır $\frac{2^n \alpha_k}{\alpha_{k+1}} |Q_j| = |Q_j|$ olurdu ve bu hiçbir şey söylemez. İki yüksekliğin oranı $2^n$'den büyük olmalıdır.
3. $L^4(w)$ üzerinde evet, çünkü $A_3 \subseteq A_4$'tür. $L^{2.9}(w)$ üzerinde bu $w$'ye bağlıdır. Bir $q < 3$ için $w \in A_q$ olduğunu biliriz, ama $q$, $2.9$'un üstünde olabilir. Bir örnek, yalnızca $q > 2.95$ için $A_q$'da olan $|x|^{1.95}$'tir.
:::

::: answer chk:hwt-factors
1. $S = 0$ için $\mathcal{R} h = h$ verir. $Sh = h$ ve $B = 1$ için $\mathcal{R} h = \sum_k 2^{-k} h = 2h$ verir, dolayısıyla 2. özellikteki $2$ çarpanına ulaşılır.
2. $w_1 = 1$ ve $w_2 = |x|^{-1/2}$ ile $|x|^{1/2} = \frac{1}{|x|^{-1/2}}$.
3. $h = 0$ için $g = \mathcal{R} h = 0$ da olur. O zaman $w_1$ ve $w_2$, $0$'dır; bunlar ağırlık değildir.
:::

::: answer chk:hwt-singular
1. İspat, $\{T^* f > \alpha\}$ kümesinin açık olduğunu ve o tek $z$ noktasındaki bütün kesilmiş integrallerin en çok $\alpha$ olduğunu kullanır. $Tf$ fonksiyonu yalnızca hemen her yerde tanımlıdır ve $|Tf(z)| \le \alpha$ kesilmiş integraller hakkında hiçbir şey söylemezdi.
2. $A_p$ koşulu @thm:hwt-muckenhoupt teoreminde kullanılır: $I_N < \infty$ için ve @eq:hwt-t-by-m içindeki son eşitsizlik için. @eq:hwt-good-lambda için $A_\infty$ sınıfı yeter.
3. Hayır. $|x|$ ağırlığı $A_2$'de değildir ve @prop:hwt-necessary uygulanabilir.
:::

::: answer chk:hwt-extrapolation
1. $W = w \cdot (\mathcal{R}' h) (\mathcal{R} k)^{-1} = w$.
2. $f$ büyük bir küme üzerinde ya da her yerde $0$ ise ispat yine pozitif bir $\mathcal{R} k$ fonksiyonu gerektirir. Yoksa $W$'nin $(\mathcal{R} k)^{1 - r}$ çarpanı sonsuzdur.
3. Hayır. $\mathcal{F}$, $\lVert g \rVert_r \le \lVert f \rVert_r$ olan bütün çiftlerin ailesi olsun. $p > r$ için bu aile $f \in L^p$ ve $g \notin L^p$ olan bir çift içerir, örneğin $\frac np < b < \frac nr$ ile $f = c \, 1_{[0, 1]^n}$ ve $g = |x|^{-b} \, 1_{\{|x| < 1\}}$.
:::

::: answer chk:hwt-sharp
1. $\frac12$ ve $2$ kuvvetlerini.
2. Hayır. Her uzunluktaki aralıkların toplam uzunluğu $1$'dir, dolayısıyla $\sum_Q |Q| = \infty$'dur. Ama $|E_Q| \ge \eta |Q|$ olan ayrık $E_Q \subseteq [0, 1)$ kümeleri $\eta \sum_Q |Q| \le 1$ verirdi.
3. $M_w^\tau$ ve $M_v^\tau$'nun sınırlarında. @thm:hmx-dyadic gereğince bunların normları bütün ölçüler için en çok $p$ ve $p'$'dür. Bunun nedeni maksimal dyadik küplerin ayrık olmasıdır.
:::

::: answer chk:hwt-computing
1. Tek bir hücre $1$ çarpımını verir. İki hücre birlikte $\frac52 \cdot \frac58 = \frac{25}{16}$ verir ve sonuç budur.
2. Eski hücrelerin her bloğu, ortalamaları aynı olan, yeni hücrelerin de bir bloğudur. Demek ki en büyük değer daha çok blok üzerinden alınır.
3. Terimler küçülür, dolayısıyla $g$, $h$'ye daha yakındır ve 1. ve 2. özellikler yine geçerlidir. Ama 3. özelliğin çarpanı $2B$'dir, dolayısıyla bu özellik zayıflar.
:::

## Alıştırmalar

::: solution exr:hwt-two-values
$p = 2$ için çarpım $\frac{a + b}{2} \cdot \frac12 \big( \frac1a + \frac1b \big) = \frac{(a + b)^2}{4ab}$'dir. Genel $p$ için şudur:
$$ \frac{a + b}{2} \, \Big( \frac{a^{-1/(p-1)} + b^{-1/(p-1)}}{2} \Big)^{p-1} . $$
Yalnızca $\frac ba$ oranı önemlidir. Bu oran $0$'a yakınsarsa ya da $\infty$'a ıraksarsa çarpım $\infty$'a ıraksar.
:::

::: solution exr:hwt-dual
$v = w^{1-p'}$ olsun. $(1 - p')(1 - p) = 1$ olduğundan $v^{-1/(p'-1)} = v^{1-p} = w$'dir. Demek ki $v$ ve $p'$ için ortalamaların çarpımı $v_Q \, (w_Q)^{p'-1} = \big( w_Q \, (v_Q)^{p-1} \big)^{p'-1}$'dir, çünkü $(p-1)(p'-1) = 1$'dir. $Q$ üzerinden supremum $[w]_{A_p}^{p'-1}$'dir. Bu sonludur. $v$ fonksiyonu bir ağırlıktır, çünkü $w_Q > 0$ ve bu yüzden $v_Q < \infty$'dur.

$w = |x|$ ve $p = 3$ için $p' = \frac32$ ve $v = |x|^{-1/2}$'dir. $[0, 1]$ üzerindeki ortalamalar $\frac12$ ve $2$'dir. İki çarpım $\frac12 \cdot 2^2 = 2$ ve $2 \cdot (\frac12)^{1/2} = \sqrt2 = 2^{p'-1}$'dir.
:::

::: solution exr:hwt-constant
$1 = w^{1/2} w^{-1/2}$ için Cauchy-Schwarz eşitsizliği her $Q$ küpü için $1 \le w_Q \, (\frac1w)_Q$ verir; burada ikinci ortalama sonsuz olabilir. Demek ki $[w]_{A_2} \ge 1$'dir. $[w]_{A_2} = 1$ olsun. O zaman her küp için eşitlik geçerlidir ve $Q$ üzerinde hemen her yerde $w^{1/2}$, $w^{-1/2}$'nin bir sabit katıdır. Demek ki $w$, $Q$ üzerinde hemen her yerde sabittir. $[-i, i]^n$, $i = 1, 2, \dots$, küpleri için sabitler aynıdır, dolayısıyla $w$ hemen her yerde sabittir.
:::

::: solution exr:hwt-dilation
$\{rx : x \in Q\}$ kümesi bir küptür. $y = rx$ değişken değiştirmesi, $W$ ve $W^{-1/(p-1)}$'in $Q$ üzerindeki ortalamalarının, $w$ ve $w^{-1/(p-1)}$'in bu küp üzerindeki ortalamaları olduğunu gösterir. $Q$ bütün küpleri dolaşırken bu küp de bütün küpleri dolaşır. Buradan $[W]_{A_p} = [w]_{A_p}$'dir.
:::

::: solution exr:hwt-power
*Gereklilik, $a \le -n$.* $f$, $\{1 < |x| < 2\}$'nin gösterge fonksiyonu olsun. O zaman $\int |f|^p \, |x|^a \, dx < \infty$'dur. $|x| < 1$ için $B_3(x)$ yuvarı $\{1 < |y| < 2\}$'yi içerir, dolayısıyla $Mf(x) \ge c > 0$'dır. $\int_{|x| < 1} |x|^a \, dx = \infty$ olduğundan $Mf$ fonksiyonu $L^p(|x|^a \, dx)$'te değildir.

*Gereklilik, $a \ge n(p - 1)$.* $|x| < \frac12$ için $f(x) = \frac{1}{|x|^n \log(1/|x|)}$ ve başka yerde $f = 0$ olsun. $|x| < \frac12$ için $|x|^a \le |x|^{n(p-1)}$'dir. Kutupsal koordinatlarda
$$ \int f^p \, |x|^a \, dx \le n \omega_n \int_0^{1/2} \frac{dr}{r \log^p (1/r)} = \frac{n \omega_n}{(p-1) (\log 2)^{p-1}} , \qquad \int f \, dx = n \omega_n \int_0^{1/2} \frac{dr}{r \log(1/r)} = \infty . $$
Demek ki $f \in L^p(|x|^a \, dx)$'tir ve her yerde $Mf = \infty$'dur.

*$A_1$'deki kuvvetler.* $0 \le b < n$ ve yerel integrallenebilir olan $u = |x|^{-b}$ alalım. $Q$, çapı $d = \sqrt n \, \ell(Q)$ olan bir küp ve $x \in Q$, $x \ne 0$ olsun. Bütün $y \in Q$ için $|y| \ge d$ ise bu $y$'ler için $|x| \le |y| + d \le 2 |y|$ ve $u(y) \le 2^b u(x)$'tir. Demek ki $u_Q \le 2^b u(x)$'tir. Öteki durumda $Q$, $\{|y| < 2d\}$ yuvarının içindedir. O zaman $u(x) \ge (2d)^{-b}$'dir ve
$$ u_Q \le \frac{1}{\ell(Q)^n} \int_{|y| < 2d} |y|^{-b} \, dy = \frac{n \omega_n}{n - b} \cdot \frac{(2d)^{n-b}}{\ell(Q)^n} \le \frac{n \omega_n (2 \sqrt n)^n}{n - b} \, u(x) . $$
Demek ki $u \in A_1$'dir ve $[u]_{A_1}$, $2^b$ ile son sabitin büyüğünü aşmaz.

*Yeterlilik.* $-n < a < n(p-1)$ olsun. @ex:hwt-factor-power gereğince $|x|^a = w_1 w_2^{1-p}$'dir; burada çarpanlardan biri $1$, öteki $0 \le b < n$ olan bir $|x|^{-b}$ kuvvetidir. İkisi de $A_1$'dedir ve bu yüzden @eq:hwt-jones gereğince $|x|^a \in A_p$'dir. @thm:hwt-muckenhoupt $M$'nin sınırını verir.
:::

::: solution exr:hwt-nested
$\theta = \frac{q-1}{p-1} > 1$ ve $u = w^{-1/(q-1)}$ olsun. O zaman $u^\theta = w^{-1/(p-1)}$'dir. Jensen eşitsizliği gereğince $(u_Q)^\theta \le (u^\theta)_Q$'dur. Bunun $p - 1$'inci kuvvetini alırız ve $(u_Q)^{q-1} \le \big( (w^{-1/(p-1)})_Q \big)^{p-1}$ olduğunu buluruz. $w_Q$ ile çarpın ve $Q$ üzerinden supremum alın.

@prop:hwt-power ve @thm:hwt-muckenhoupt gereğince $|x|^{1/2}$, $\frac12 < q - 1$ için, yani $q > \frac32$ için $A_q$'dadır. $1 < q \le \frac32$ için değildir.
:::

::: solution exr:hwt-doubling
@eq:hwt-share eşitsizliğini $rQ$ küpündeki $E = Q$ kümesi için kullanın. $\frac{|Q|}{|rQ|} = r^{-n}$ olduğundan $r^{-np} \le [w]_{A_p} \, \frac{w(Q)}{w(rQ)}$ elde ederiz. Bu, birinci iddiadır.

$Q$ bir küp olsun. $3Q$ küpü, $Q$'nun, sıfır ölçülü bir küme farkıyla $Q$'dan ayrık bir $Q'$ ötelenmişini içerir. @eq:hwt-share gereğince $c = \frac{3^{-np}}{[w]_{A_p}}$ ile $w(Q') \ge c \, w(3Q)$'dur ve $0 < c < 1$'dir. Demek ki $w(3Q) \ge w(Q) + w(Q') \ge w(Q) + c \, w(3Q)$ ve $w(3Q) \ge \frac{w(Q)}{1 - c}$'dir. Tümevarımla $w(3^k Q) \ge (1 - c)^{-k} \, w(Q)$'dur ve bu $\infty$'a ıraksar.
:::

::: solution exr:hwt-jump-general
Bir aralığın $\theta$ payı $x > 0$'da bulunsun. $0 < \theta < 1$ ise ortalama $1 - \theta + \theta t$, esas infimum $1$'dir. $\theta \to 1$ için oran $t$'ye yakınsar ve hiçbir zaman $t$'nin üstünde değildir. $\theta = 0$ ya da $\theta = 1$ ise oran $1$'dir. Demek ki $[w]_{A_1} = t$'dir.

$[w]_{A_p} \le [w]_{A_1}$ olduğundan üst sınır çıkar. Alt sınır için $\theta = \frac12$ alın. $w$'nin ortalaması en az $\frac t2$'dir. $w^{-1/(p-1)}$ fonksiyonu bir yarıda $1$'dir, dolayısıyla ortalaması en az $\frac12$'dir. Çarpım en az $\frac t2 \cdot 2^{-(p-1)} = 2^{-p} \, t$'dir.
:::

::: solution exr:hwt-small-power
$0 < s < 1$ olduğundan içbükey $y^s$ fonksiyonu için Jensen eşitsizliği $(w^s)_Q \le (w_Q)^s$ verir. $v = w^{-1/(p-1)}$ için $(v^s)_Q \le (v_Q)^s$ verir. Burada $v^s = (w^s)^{-1/(p-1)}$'dir. Demek ki
$$ (w^s)_Q \, \big( (v^s)_Q \big)^{p-1} \le \big( w_Q \, (v_Q)^{p-1} \big)^s \le [w]_{A_p}^s . $$
$w^s$ fonksiyonu hemen her yerde pozitiftir ve birinci eşitsizlik onun yerel integrallenebilir olduğunu gösterir. Demek ki bir ağırlıktır.
:::

::: solution exr:hwt-log
*Madde 1.* $b = \log w$ olsun. $|b| \le w + \frac1w$ olduğundan $b$ fonksiyonu yerel integrallenebilirdir. Üstel fonksiyon için Jensen eşitsizliği gereğince $e^{b_Q} \le w_Q$ ve $e^{-b_Q} \le (\frac1w)_Q$'dur. Demek ki
$$ (e^{b - b_Q})_Q = w_Q \, e^{-b_Q} \le w_Q \Big( \frac1w \Big)_Q \le [w]_{A_2} , \qquad (e^{b_Q - b})_Q = \Big( \frac1w \Big)_Q e^{b_Q} \le [w]_{A_2} . $$
$e^{|y|} \le e^y + e^{-y}$ olduğundan $e^{|b - b_Q|}$'nun $Q$ üzerindeki ortalaması en çok $2 [w]_{A_2}$'dir. Yine Jensen eşitsizliği $\exp \big( \frac{1}{|Q|} \int_Q |b - b_Q| \, dx \big) \le 2 [w]_{A_2}$ verir. Logaritmayı ve $Q$ üzerinden supremumu alın.

*Madde 2.* $\lVert b \rVert_{\mathrm{BMO}} = 0$ ise $b$ hemen her yerde sabittir ve $[e^{cb}]_{A_2} = 1$'dir. Öteki durumda @eq:hbm-exponential uygulanabilir. $e^{c(b - b_Q)}$ ve $e^{-c(b - b_Q)}$'nun $Q$ üzerindeki ortalamalarının ikisi de en çok $1 + \frac{ea}{1-a}$'dır. $e^{cb}$ ve $e^{-cb}$'nin ortalamalarının çarpımında $e^{c b_Q}$ ve $e^{-c b_Q}$ çarpanları sadeleşir. Demek ki bu çarpım en çok $\big( 1 + \frac{ea}{1-a} \big)^2$'dir.
:::

::: solution exr:hwt-necessary
$I$ ve $J$, uzunluğu $\ell$ olan komşu aralıklar ve $f \ge 0$, $I$'nın dışında $f = 0$ olan sınırlı bir fonksiyon olsun. Hemen her $x \in J$ için $Hf(x) = \frac1\pi \int_I \frac{f(y)}{x - y} \, dy$'dir. $x - y$ sayısının bütün $y \in I$ için tek bir işareti vardır ve $|x - y| \le 2 \ell$'dir. Demek ki
$$ |Hf(x)| \ge \frac{1}{2 \pi \ell} \int_I f \, dy = \frac{f_I}{2\pi} \qquad \text{şu noktaların hemen hepsi için: } x \in J . $$
Varsayım şunu verir:
$$ (f_I)^p \, w(J) \le (2\pi B)^p \int_I f^p \, w \, dx . $$
$f = 1_I$ için bu, $w(J) \le (2\pi B)^p \, w(I)$'dır. $I$ ve $J$'nin yerlerini değiştirir ve $w(I) \le (2\pi B)^p \, w(J)$ elde ederiz.

Şimdi $\varepsilon > 0$ ve $f = (w + \varepsilon)^{-1/(p-1)} 1_I$ olsun. Bu fonksiyon sınırlıdır ve $f^p w \le f$'dir. Demek ki varsayımın eşitsizliği $(f_I)^p \, w(J) \le (2\pi B)^p \, \ell f_I$ verir. $\ell f_I$'ya böleriz ve $\varepsilon \to 0$, $v = w^{-1/(p-1)}$ ile $w_J \, (v_I)^{p-1} \le (2\pi B)^p$ verir. $w_I \le (2\pi B)^p \, w_J$ olduğundan $w_I \, (v_I)^{p-1} \le (2\pi B)^{2p}$'dir. $I$ aralığı keyfîdir.
:::

::: solution exr:hwt-riesz
$j = 1$ olsun; öteki $j$'ler için koordinatların yerlerini değiştirin. $|x| < \frac12$ için $f(x) = \frac{1}{|x|^n \log (1/|x|)}$ ve başka yerde $f = 0$ olsun. @exr:hwt-power alıştırmasının çözümü gereğince $f \in L^p(w)$ ve $\int f \, dx = \infty$'dur. $i \ge 3$ için $|x| > \frac1i$ olan yerde $f_i = f$ ve başka yerde $f_i = 0$ olsun. Bu fonksiyonlar kompakt destekli ve sınırlıdır. Ayrıca $\lVert f_i \rVert_{L^p(w)} \le \lVert f \rVert_{L^p(w)}$ ve $\lVert f_i \rVert_1 \to \infty$'dur.

$G = \{x : 2 < |x| < 3, \ x_1 > \frac12 |x|\}$ olsun. $x \in G$ ve $|y| < \frac12$ için $x_1 - y_1 \ge 1 - \frac12 = \frac12$ ve $|x - y| \le 4$'tür. Demek ki
$$ R_1 f_i(x) = c_n \int \frac{x_1 - y_1}{|x - y|^{n+1}} \, f_i(y) \, dy \ge \frac{c_n}{2 \cdot 4^{n+1}} \, \lVert f_i \rVert_1 \qquad (x \in G) . $$
Buradan $\lVert R_1 f_i \rVert_{L^p(w)} \ge \frac{c_n}{2 \cdot 4^{n+1}} \, w(G)^{1/p} \, \lVert f_i \rVert_1 \to \infty$'dur. $f_i$'lerin normları sınırlı kalır, dolayısıyla böyle bir $C$ sabiti yoktur.
:::

::: solution exr:hwt-fefferman-stein
@thm:hwt-buckley gereğince $T_j = M$ operatörleri @cor:hwt-vector sonucunun varsayımını $\varphi(t) = C t$ ile sağlar. $w = 1$ ağırlığı $A_p$'dedir ve $[w]_{A_p} = 1$'dir. Demek ki @eq:hlp-fefferman-stein, kompakt destekli sınırlı fonksiyonların bütün dizileri için geçerlidir.

Şimdi $f_j$ fonksiyonları ölçülebilir olsun. $M f_j$ yalnızca $|f_j|$'ye bağlı olduğundan $f_j \ge 0$ olsun. $|x| \le i$ için $f_{j,i} = \min(f_j, i)$ ve başka yerde $f_{j,i} = 0$ olsun. $i \to \infty$ için bu fonksiyonlar artarak $f_j$'ye yakınsar. Monoton yakınsaklık gereğince her yuvar üzerindeki ortalamaları artarak $f_j$'nin ortalamasına yakınsar. Demek ki $M f_{j,i}$ her noktada artarak $M f_j$'ye yakınsar. Her $i$ için eşitsizlik $f_{j,i}$ fonksiyonları için geçerlidir ve sağ tarafı $f_j$ için olanı aşmaz. Solda monoton yakınsaklık, $f_j$'ler için eşitsizliği verir.
:::

::: solution exr:hwt-sharp-exponent
$0 < \delta < 1$ olsun. $u = |x|^{-(1-\delta)}$ ile $w = 1 \cdot u^{1-p}$'dir. $n = 1$ ve $b = 1 - \delta$ ile @exr:hwt-power alıştırmasının çözümü gereğince $[u]_{A_1} \le \frac4\delta$'dır. Demek ki @eq:hwt-jones gereğince $[w]_{A_p} \le \big( \frac4\delta \big)^{p-1}$'dir.

$(0, 1)$ üzerinde $f^p w = x^{(\delta - 1) p + (1 - \delta)(p-1)} = x^{\delta - 1}$'dir. Demek ki $\lVert f \rVert_{L^p(w)}^p = \frac1\delta < \infty$'dur. $0 < x < 1$ için merkezi $x$ olan $(0, 2x)$ yuvarı şunu verir:
$$ Mf(x) \ge \frac{1}{2x} \int_0^x y^{\delta - 1} \, dy = \frac{x^{\delta - 1}}{2 \delta} = \frac{f(x)}{2 \delta} . $$
Buradan $\lVert Mf \rVert_{L^p(w)} \ge \frac{1}{2\delta} \lVert f \rVert_{L^p(w)}$'dir. $[w]_{A_p} \ge 1$ olduğundan $s \ge 0$ olduğunu varsayabiliriz. Varsayılan sınır, bütün küçük $\delta$'lar için $\frac{1}{2 \delta} \le C \big( \frac4\delta \big)^{s(p-1)}$ olduğunu söyler. Demek ki $s(p-1) \ge 1$'dir.
:::

::: solution exr:hwt-rubio-de-francia
*Madde 1, ağırlıklardan dizilere.* $F = (\sum_j |f_j|^2)^{1/2}$ ve $G = (\sum_j |T_j f_j|^2)^{1/2}$ olsun. $s$, $\frac p2$'nin eşlenik üssü olduğundan $\lVert G \rVert_p^2 = \lVert G^2 \rVert_{p/2}$, $\lVert u \rVert_s = 1$ olan $u \ge 0$'lar üzerinden $\int G^2 u \, dx$'in supremumudur. $u$ için $U$ fonksiyonuyla
$$ \int G^2 \, u \, dx = \sum_j \int |T_j f_j|^2 \, u \, dx \le B^2 \sum_j \int |f_j|^2 \, U \, dx = B^2 \int F^2 \, U \, dx \le B^2 \, \lVert F \rVert_p^2 . $$

*Madde 1, dizilerden ağırlıklara.* $\lVert u \rVert_s = 1$ olan $u \ge 0$ alalım. Öteki $u \ne 0$ fonksiyonları için sonuç bir çarpanla çıkar, $u = 0$ için ise $U = 0$ alın. $E = \{U \in L^s : U \ge 0, \ \lVert U \rVert_s \le 1\}$ kümesi dışbükeydir ve normda kapalıdır, dolayısıyla zayıf kapalıdır. $L^s$'nin birim yuvarının içindedir ve bu yuvar @prop:refl-ellp ve @thm:wtop-reflexive-ball gereğince zayıf kompakttır. Demek ki $E$ zayıf kompakttır. $T \in \mathcal{T}$ ve $f \in L^p$ için
$$ \Lambda_{T, f}(U) = \int |Tf|^2 \, u \, dx - B^2 \int |f|^2 \, U \, dx $$
fonksiyonu $E$ üzerinde zayıf süreklidir, çünkü $|f|^2 \in L^{p/2}$'dir. Bütün $T$ ve $f$ için $\Lambda_{T, f}(U) \le 0$ olan ortak bir $U \in E$ arıyoruz. $\{U \in E : \Lambda_{T, f}(U) \le 0\}$ kümeleri zayıf kapalıdır. Kompaktlık gereğince, sonlu çoklukta $(T_1, f_1), \dots, (T_N, f_N)$ çifti için $U$ bulmak yeter.

Bu çiftler için böyle bir $U$ olmadığını varsayalım. $\Lambda = (\Lambda_{T_1, f_1}, \dots, \Lambda_{T_N, f_N})$ olsun. $\Lambda(E) \subset \mathbb{R}^N$ kümesi kompakttır ve her bileşen afin olduğundan dışbükeydir. Kapalı dışbükey $(-\infty, 0]^N$ kümesiyle kesişmez. @thm:hahn-separation-strict gereğince şunu sağlayan bir $\lambda \in \mathbb{R}^N$ vardır:
$$ \sup \Big\{ \sum_j \lambda_j y_j : y \in (-\infty, 0]^N \Big\} < \min_{U \in E} \sum_j \lambda_j \Lambda_{T_j, f_j}(U) . $$
Supremum sonludur, dolayısıyla bütün $\lambda_j \ge 0$'dır ve supremum $0$'dır. $g_j = \lambda_j^{1/2} f_j$, $F = (\sum_j |g_j|^2)^{1/2}$ ve $G = (\sum_j |T_j g_j|^2)^{1/2}$ koyun. $|T_j g_j|^2 = \lambda_j |T_j f_j|^2$ olduğundan şunu elde ederiz:
$$ \int G^2 \, u \, dx > B^2 \int F^2 \, U \, dx \qquad \text{şunların hepsi için: } U \in E . $$
$\int F^2 U \, dx = \lVert F^2 \rVert_{p/2}$ olan bir $U \in E$ seçin. $F \ne 0$ için bu, $F^{p-2}$'nin bir sabit katıdır; $F = 0$ için ise $U = 0$ alın. O zaman $\lVert G^2 \rVert_{p/2} \ge \int G^2 u \, dx > B^2 \lVert F^2 \rVert_{p/2}$'dir. Bu, birinci önermeyle çelişir.

*Madde 2.* $u_0 = u$ ve $u_{k+1}$, $u_k$ için $U$ fonksiyonu olsun. O zaman $\lVert u_k \rVert_s \le \lVert u \rVert_s$'dir. $W = \sum_{k \ge 0} 2^{-k} u_k$ olsun. Demek ki $W \ge u$ ve $\lVert W \rVert_s \le 2 \lVert u \rVert_s$'dir. Monoton yakınsaklık gereğince
$$ \int |Tf|^2 \, W \, dx = \sum_{k=0}^\infty 2^{-k} \int |Tf|^2 \, u_k \, dx \le B^2 \sum_{k=0}^\infty 2^{-k} \int |f|^2 \, u_{k+1} \, dx \le 2 B^2 \int |f|^2 \, W \, dx . $$
$\mathcal{T} = \{H\}$ olsun ve diziler için sınır $L^p(\mathbb{R})$ üzerinde geçerli olsun. $u > 0$ ise $W$ bir ağırlıktır, çünkü $L^s \subset L^1_{\mathrm{loc}}$'dur. @prop:hwt-necessary gereğince $W \in A_2$'dir. Demek ki $L^s$'deki her $u > 0$'ın $A_2$'de, normu en çok $2 \lVert u \rVert_s$ olan bir majorantı vardır ve $[W]_{A_2}$'nin yalnızca $B$'ye bağlı bir sınırı vardır.

[@rubiodefrancia1984] makalesi çarpanlar ve ekstrapolasyon teorisini böyle denklikler üzerine kurar. Bütün $p$'ler ve bütün $w \in A_p$ için $L^p(w)$'ye geçiş, @thm:hwt-extrapolation teoreminin daha kısa yöntemiyle, metindedir.
:::

::: solution exr:hwt-a2-theorem
*Madde 1.* $k \in \mathbb{Z}$ için $\alpha_k = 2^{(n+1)k}$ ve $U_k$, $f_Q > \alpha_k$ olan maksimal dyadik $Q$ küplerinin birleşimi olsun. Bunlar vardır, çünkü $f_Q \le \frac{\lVert f \rVert_1}{|Q|}$ büyük küpler için küçüktür. @eq:hwt-stopping içindeki gibi $\alpha_k < f_Q \le 2^n \alpha_k < \alpha_{k+1}$'i sağlarlar. Demek ki bir küp en çok bir $k$ için seçilir. $\mathcal{S}$ bütün bu küplerin ailesi olsun. $U_k$'nin bir $Q$ küpü için $E_Q = Q \setminus U_{k+1}$ olsun. @thm:hwt-reverse-holder teoreminin ispatındaki gibi, $w$ yerine $f$ ile, $|Q \cap U_{k+1}| \le \frac12 |Q|$'dur. Demek ki $|E_Q| \ge \frac12 |Q|$'dur. Aynı $U_k$'nin küpleri ayrıktır ve $E_Q \subseteq U_k \setminus U_{k+1}$'dir. Demek ki bütün $E_Q$ kümeleri ayrıktır ve $\mathcal{S}$ seyrektir.

$M_d f(x) > 0$ olsun. Bu sayı sonludur, çünkü $f$ sınırlıdır. $\alpha_k < M_d f(x) \le \alpha_{k+1}$ olan $k$'yi seçin. O zaman $x$, $U_k$'nin bir $Q$ küpündedir ve $M_d f(x) \le \alpha_{k+1} = 2^{n+1} \alpha_k < 2^{n+1} f_Q \le 2^{n+1} \mathcal{A}_{\mathcal{S}} f(x)$'tir.

*Madde 2.* $f$ kompakt destekli ve sınırlı olsun. $|f|$'ye uygulanan @thm:hwt-sparse gereğince @eq:hwt-domination eşitsizliğinin sağındaki her norm en çok $\frac4\eta [w]_{A_2} \lVert f \rVert_{L^2(w)}$'dir. Bu, böyle $f$'ler için @eq:hwt-a2-theorem eşitsizliğini verir. Bunlar $L^2(w)$'de yoğundur ve @thm:hwt-singular teoreminin genişlemesinin sınırı aynıdır. @eq:hwt-domination eşitsizliği, kaynak göstererek aldığımız kısımdır. Bunun [@lerner2013] içindeki ispatı önce $Tf$'yi bir seyrek ailenin küpleri üzerindeki salınımlarla sınırlar.

*Madde 3.* $p = 2$ için @exr:hwt-sharp-exponent alıştırmasındaki gibi $w = |x|^{1 - \delta}$ ve $f = |x|^{\delta - 1} 1_{[0, 1]}$ alın. O zaman $[w]_{A_2} \le \frac4\delta$ ve $f \in L^2(w)$'dir. $0 < x < 1$ ve $0 < y < x$ için $x + y < 2x$'tir ve bu yüzden
$$ |Hf(-x)| = \frac1\pi \int_0^1 \frac{y^{\delta - 1}}{x + y} \, dy \ge \frac{1}{2 \pi x} \int_0^x y^{\delta - 1} \, dy = \frac{x^{\delta - 1}}{2 \pi \delta} . $$
$w$ çift fonksiyon olduğundan $\lVert Hf \rVert_{L^2(w)} \ge \frac{1}{2 \pi \delta} \lVert f \rVert_{L^2(w)}$'dir. $\min(f, i)$ kesilmeleri sınırlıdır ve $-x$'teki görüntüleri, işaret farkıyla, artarak $Hf(-x)$'e yakınsar. $[w]_{A_2} \ge 1$ olduğundan $s \ge 0$ olduğunu varsayabiliriz. Demek ki sınırlı fonksiyonlar için sınır, bütün küçük $\delta$'lar için $\frac{1}{2 \pi \delta} \le C \big( \frac4\delta \big)^s$ verir. Buradan $s \ge 1$'dir.
:::

::: solution exr:hwt-compute-hilbert
$y_i = w_i^{1/2} x_i$ koyun. O zaman norm, köşegeninde $0$ olan $\frac1\pi w_i^{1/2} \frac{1}{i - j} w_j^{-1/2}$ matrisinin $\ell^2$ üzerindeki normudur. Matris ile devriğinin çarpımı için kuvvet yöntemi $40$ adımdan sonra alt sınırlar verir (`HilbertNorm`):

| $a$ | $\frac{1}{1 - a^2}$ | $N = 100$ | $N = 200$ | $N = 400$ |
|---|---|---|---|---|
| $0$ | $1$ | $0.984$ | $0.990$ | $0.993$ |
| $\pm 0.5$ | $1.333$ | $1.456$ | $1.533$ | $1.602$ |
| $0.8$ | $2.778$ | $1.935$ | $2.103$ | $2.263$ |
| $0.9$ | $5.263$ | $2.144$ | $2.359$ | $2.569$ |

$a$ ve $-a$ için değerler aynıdır. $-a$ için matris, $a$ için matrisin devriğinin $-1$ ile çarpımıdır.

$a = 0.9$ için $N$'nin her ikiye katlanması yaklaşık $0.21$ ekler, dolayısıyla bu sayılar normdan uzaktır. Doğru üzerinde $H$, $b = \frac{1 + a}{2}$ ile $|x|^{-b}$'yi, çarpanı $\tan \frac{\pi b}{2}$ olmak üzere, $\operatorname{sgn}(x) \, |x|^{-b}$'nin bir sabit katına götürür. $|x|^{-2b} |x|^a = \frac{1}{|x|}$'in integrali bir logaritma gibi ıraksar. Demek ki bu fonksiyonu kesmeliyiz ve her yanda $N$ hücresi olan bir tablo bunun yalnızca yaklaşık $\log N$'lik parçasını görür. Bu, $a = 0.9$ için normun en az $\tan \frac{\pi \cdot 0.95}{2} = 12.7$ olduğunu düşündürür. Bu sayı, $A_2$ teoreminin izin verdiği gibi, $\frac{1}{1 - a^2}$'nin $2.4$ katıdır.
:::

::: solution exr:hwt-lean
$\sum_{i,j} \frac{(w_i - w_j)^2}{w_i w_j}$ çift toplamı $2 \big( \sum_i w_i \big) \big( \sum_i \frac{1}{w_i} \big) - 2n^2$'dir, çünkü her terim $\frac{w_i}{w_j} + \frac{w_j}{w_i} - 2$'dir. Terimleri $\ge 0$'dır ve toplam ancak ve ancak bütün $w_i$'ler eşitse $0$'dır.

```lean
import Mathlib.Algebra.Order.BigOperators.Group.Finset
import Mathlib.Algebra.BigOperators.Field
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic

theorem one_le_mean_mul_mean_inv {ι : Type*} {s : Finset ι} (hs : s.Nonempty)
    {w : ι → ℝ} (hw : ∀ i ∈ s, 0 < w i) :
    1 ≤ (∑ i ∈ s, w i) / s.card * ((∑ i ∈ s, (w i)⁻¹) / s.card) ∧
    ((∑ i ∈ s, w i) / s.card * ((∑ i ∈ s, (w i)⁻¹) / s.card) = 1 ↔
      ∀ i ∈ s, ∀ j ∈ s, w i = w j) := by
  have key : ∑ i ∈ s, ∑ j ∈ s, (w i - w j) ^ 2 / (w i * w j) =
      2 * ((∑ i ∈ s, w i) * ∑ i ∈ s, (w i)⁻¹) - 2 * (s.card * s.card) := by
    have h1 : ∀ i ∈ s, ∀ j ∈ s, (w i - w j) ^ 2 / (w i * w j) =
        w i * (w j)⁻¹ + (w i)⁻¹ * w j - 2 := by
      intro i hi j hj
      have := (hw i hi).ne'
      have := (hw j hj).ne'
      field_simp
      ring
    rw [Finset.sum_congr rfl fun i hi => Finset.sum_congr rfl (h1 i hi)]
    simp only [Finset.sum_sub_distrib, Finset.sum_add_distrib, ← Finset.mul_sum,
      ← Finset.sum_mul, Finset.sum_const, nsmul_eq_mul]
    ring
  have h0 : ∀ i ∈ s, ∀ j ∈ s, 0 ≤ (w i - w j) ^ 2 / (w i * w j) := fun i hi j hj =>
    div_nonneg (sq_nonneg _) (mul_pos (hw i hi) (hw j hj)).le
  have hn : (0 : ℝ) < s.card := by exact_mod_cast hs.card_pos
  have hS := Finset.sum_nonneg fun i hi => Finset.sum_nonneg (h0 i hi)
  rw [div_mul_div_comm, one_le_div (mul_pos hn hn), div_eq_one_iff_eq (mul_pos hn hn).ne']
  refine ⟨by linarith, fun h i hi j hj => ?_, fun h => ?_⟩
  · have h2 := (Finset.sum_eq_zero_iff_of_nonneg fun i hi =>
      Finset.sum_nonneg (h0 i hi)).1 (by linarith) i hi
    have h3 := (Finset.sum_eq_zero_iff_of_nonneg (h0 i hi)).1 h2 j hj
    have h4 := (div_eq_zero_iff.1 h3).resolve_right (mul_pos (hw i hi) (hw j hj)).ne'
    linarith [pow_eq_zero_iff two_ne_zero |>.1 h4]
  · have h2 : ∑ i ∈ s, ∑ j ∈ s, (w i - w j) ^ 2 / (w i * w j) = 0 :=
      Finset.sum_eq_zero fun i hi => Finset.sum_eq_zero fun j hj => by simp [h i hi j hj]
    linarith
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
