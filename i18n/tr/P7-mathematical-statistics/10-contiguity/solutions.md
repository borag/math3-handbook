---
title: Çözümler
source: content/P7-mathematical-statistics/10-contiguity/solutions.md
source_hash: "76d7a0de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cgla-opening
1. $\Phi(1 - 1.6449) = \Phi(-0.6449) = 0.2595$.
2. $2h = z_{0.05}$ için, yani $h = 0.8224$.
3. Birinci durumda $h = n^{1/4} \to \infty$'dur ve güç $1$'e gider. İkinci durumda $h = 1/\sqrt n \to 0$'dır ve güç, $0.05$ büyüklüğüne gider.
:::

::: answer chk:cgla-experiments
1. Dağılımların kendileri $n$ ile değişmez ve sıfır olasılıklı kümeleri aynıdır, dolayısıyla karşılıklı bitişiktirler. Örneklemler için afinite, sabit bir $\rho < 1$ ile $\rho^n$'dir. Demek ki $d_{TV}(P_n^n, Q_n^n) \to 1$ olur. O zaman $P_n^n(A_n) \to 0$ ve $Q_n^n(A_n) \to 1$ olan $A_n$ kümeleri vardır ve hiçbir yönde bitişiklik yoktur.
2. $(0, 1)$ üzerinde $\frac{dQ}{dP} = \frac12$'dir, dolayısıyla $E_P \frac{dQ}{dP} = \frac12$'dir. Öteki oran $(0, 1)$ üzerinde $\frac{dP}{dQ} = 2$, $(1, 2)$ üzerinde $0$'dır, dolayısıyla $E_Q \frac{dP}{dQ} = 1$'dir.
3. Evet. $P_n(A_n) \to 0$ ise $Q_n(A_n) \to 0$, dolayısıyla $R_n(A_n) \to 0$ olur.
:::

::: answer chk:cgla-first-lemma
1. $E V = 1$'dir, dolayısıyla $Q_n$, $P_n$'ye bitişiktir. Ama $P(V > 0) = \frac12$'dir, dolayısıyla $P_n$, $Q_n$'ye bitişik değildir.
2. $E V = e^{-1 + 1/2} = 0.6065$'tir. Kaybolan kütle $1 - 0.6065 = 0.3935$'tir.
3. $P(U = 0) = 0$'da. Bu, $L_n$'lerin düzgün integrallenebilirliğini ve $E_{P_n} L_n \to 1$ limitini verir.
:::

::: answer chk:cgla-third-lemma
1. Kovaryans $\tau = \frac12 \cdot 1 \cdot 2 = 1$'dir. $-2$ ortalaması $-\frac12 \cdot 4$'tür, dolayısıyla @cor:cgla-shift uygulanabilir ve limit dağılımı $N(1, 1)$'dir.
2. $P(N(0.3989 \, h, \frac14) > 0) = \Phi(0.7979 \, h)$.
3. O zaman $E V < 1$'dir ve $R$ bir olasılık dağılımı değildir. $Q_n$'nin kütlesinin bir parçası, $P_n$ altındaki olasılığın $0$'a gittiği yerdedir. $P_n$ altındaki limit dağılımı, $X_n$'nin orada ne yaptığını bilmez.
:::

::: answer chk:cgla-dqm
1. $t > 0$ için $H^2 = 2 - (2 + t) e^{-t/2} = 2 - (2 + t) \big( 1 - \frac t2 + \frac{t^2}{8} \big) + O(t^3) = \frac{t^2}{4} + O(t^3)$. Bu, $I = 1$ ile @eq:cgla-hellinger açılımıdır.
2. Hayır. $\theta_0 = 0$'da turanın olasılığı $0$, $h$'de $h^2$'dir. Bu $o(h^2)$ değildir, dolayısıyla @eq:cgla-new-mass sağlanmaz.
3. Skor $2 s_{\theta_0}$'dır, çünkü @eq:cgla-dqm içinde $h \, s_{\theta_0}$'ın yerini $2 \eta \, s_{\theta_0}$ alır.
:::

::: answer chk:cgla-lan
1. Oranın logaritması, $\Delta_n = \sqrt n \, (\bar X - \theta_0)$ ve $I = 1$ ile, $h \Delta_n - \frac12 h^2$'dir. $h_n = h$ için hata $0$'dır.
2. O zaman $h^{\mathsf T} \Delta_n$'nin varyansı $0$'dır ve oran olasılıkta $1$'e gider. Ayrıca @eq:cgla-hellinger gereğince $n H^2 \to 0$ olur. Demek ki örneklemlerin toplam varyasyon uzaklığı @prop:cgla-products gereğince $0$'a gider.
3. Adım 2'de. $W_{n1}$'in ortalaması $-H^2$'dir ve $H^2$, $q_n$'nin $\{p > 0\}$ dışındaki kütlesini içerir.
:::

::: answer chk:cgla-power
1. $1/(\frac12)^2 = 4$ katı.
2. Laplace dağılımı için $1.5/2 = 0.75$, düzgün dağılım için $1/\frac13 = 3$.
3. @lem:cgla-sample-sizes lemmasının 2. koşulu, $n$ ile değişen $\theta_n$ parametrelerinden söz eder. Sabit her $\theta$ için ayrı bir sınır, $\theta_n$ altında $R_n$ hakkında hiçbir şey söylemez.
:::

::: answer chk:cgla-representation
1. $\frac n2$ verinin ortalamasının dağılımı $N(\frac{h}{\sqrt n}, \frac2n)$'dir. Demek ki $L_h = N(h, 2)$'dir ve bir çekirdek $\kappa(x, \cdot) = N(x, 1)$'dir.
2. Her $x$ için $\kappa(x, \cdot) = N(0, 1)$. Limitte $T_n$ yalnızca gürültüdür ve $h$ hakkında hiçbir şey söylemez.
3. $X = I^{-1} \Delta$'da. $I$ tekil ise $N(h, I^{-1})$ dağılımı yoktur.
:::

::: answer chk:cgla-test-bounds
1. $I^{-1}$'in köşegenindeki ilk eleman $1/(1 - \rho^2)$'dir. Demek ki sınır $\Phi(h_1 \sqrt{1 - \rho^2} - z_\alpha)$'dır. $\theta_2$ biliniyorsa $\Phi(h_1 - z_\alpha)$'dır. Bilinmeyen $\theta_2$, veri sayısında $1/(1 - \rho^2)$ çarpanına mal olur.
2. Şimdi ispatta yalnızca $\pi(0) \le \alpha$ verilir. $0$'ın $h$'ye karşı testi için Neyman-Pearson lemması $\Phi(\sqrt{h^{\mathsf T} I h} - z_\alpha) = \Phi(\sqrt{2 + 2 \rho} - z_\alpha)$ verir.
3. Uzaklık $1 - (1 - \frac{h}{\sqrt n \, \theta_0})^n$'dir ve $1$'e gider.
:::

::: answer chk:cgla-computing
1. $X \sim N(0, 1)$ için $E e^{tX} = e^{t^2/2}$'dir. Demek ki ortalama $1$, ikinci moment $E e^{2hX - h^2} = e^{2h^2 - h^2} = e^{h^2}$'dir.
2. $5^2 = 25$ katına.
3. Hayır. $\theta_0$ altındaki bir örneklemin $\theta_0$'ın üstünde hiçbir değeri yoktur. $P_\theta^n$'nin oradaki kütlesi kaybolur ve hiçbir ağırlıkta görünmez.
:::

## Alıştırmalar

::: solution exr:cgla-bounded-shift
$\lvert a_n \rvert \le C$ olsun. Oran $e^{a_n x - a_n^2/2} \le e^{C \lvert x \rvert}$'tir ve $X \sim N(0, 1)$ için $G = e^{C \lvert X \rvert}$'in ortalaması sonludur. Demek ki her $M > 0$ için $Q_n(A_n) \le M P_n(A_n) + E[G \, \mathbf{1} \{G > M\}]$'dir. $P_n(A_n) \to 0$ ise önce $n \to \infty$, sonra $M \to \infty$ alın. Bu, $Q_n(A_n) \to 0$ verir.

$a_n$ sınırsız olsun. O zaman bir alt dizi boyunca $\lvert a_n \rvert \to \infty$ olur. Bu $n$'ler için $A_n = \{ \lvert x \rvert > \frac12 \lvert a_n \rvert \}$, ötekiler için $A_n = \emptyset$ olsun. O zaman $P_n(A_n) \to 0$ olur. Ama alt dizi boyunca $Q_n(A_n) \ge \Phi(\frac12 \lvert a_n \rvert) \to 1$'dir.
:::

::: solution exr:cgla-total-variation
$\lvert P_n(A_n) - Q_n(A_n) \rvert \le d_{TV}(P_n, Q_n) \to 0$'dır. Demek ki iki olasılıktan biri $0$'a gidiyorsa öteki de gider.

Karşıtı yanlıştır. Sabit $P_n = N(0, 1)$ ve $Q_n = N(1, 1)$ dizilerinin sıfır olasılıklı kümeleri aynıdır, dolayısıyla karşılıklı bitişiktirler. Uzaklıkları pozitif bir sabittir.
:::

::: solution exr:cgla-mean-limit
$P_n = N(0, 1)$ olsun ve $Q_n$'nin yoğunluğu $(1 - c) \varphi_0(x) + c \, \varphi_0(x - n)$ olsun. Oran $1 - c + c \, e^{nx - n^2/2}$'dir. Her $x$ için $1 - c$'ye gider, dolayısıyla $V = 1 - c$'dir.

$L_n = dQ_n/dP_n$ olsun. @eq:cgla-split gereğince, $p_n > 0$ ve $L_n \le K$ olmasının $Q_n$ altındaki olasılığı $E_{P_n}[L_n \, \mathbf{1} \{L_n \le K\}]$'dir. $x \, \mathbf{1} \{x \le K\}$ fonksiyonu $[0, \infty)$ üzerinde sınırlıdır ve $K$ dışında süreklidir. Demek ki @thm:wconv-mapping gereğince bu ortalama $E[V \, \mathbf{1} \{V \le K\}]$'ye gider.
:::

::: solution exr:cgla-poisson-zeros
Skor $s(x) = \frac{x - \lambda_0}{\lambda_0}$, bilgi $\frac{1}{\lambda_0}$'dır. Bilgi koşulları sağlanır, dolayısıyla @prop:cgla-dqm-sufficient ve @thm:cgla-lan gereğince @thm:cgla-slope teoremini kullanabiliriz.

*Ortalama.* Burada $\psi(x) = x - \lambda_0$, $\tau^2 = \lambda_0$ ve $E \psi s = 1$'dir. Eğim $1/\sqrt{\lambda_0}$'dır; bu, mümkün olan en büyük eğimdir.

*Sıfırların payı.* Test, az sayıda sıfır için reddeder. Bu yüzden $T_n$, sıfırların payının eksi işaretlisi olsun; o zaman $\psi(x) = e^{-\lambda_0} - \mathbf{1} \{x = 0\}$'dır. $E s = 0$ ve $s(0) = -1$ olduğundan $\tau^2 = e^{-\lambda_0} (1 - e^{-\lambda_0})$ ve $E \psi s = - P(X_1 = 0) \cdot (-1) = e^{-\lambda_0}$'dır. Eğim şudur:
$$ \frac{e^{-\lambda_0}}{\sqrt{e^{-\lambda_0} (1 - e^{-\lambda_0})}} = \frac{1}{\sqrt{e^{\lambda_0} - 1}} . $$
Karelerin oranı $\lambda_0/(e^{\lambda_0} - 1)$'dir. $\lambda_0 = 1$ için $0.582$'dir.
:::

::: solution exr:cgla-rare-heads
$S$ turaların sayısı olsun. Önce $a > 0$ olsun. $0^0 = 1$ ile oran şudur:
$$ \Big( \frac ba \Big)^S \Big( \frac{1 - b/n}{1 - a/n} \Big)^{n - S} . $$
$P_n$ altında $S$ sayısı dağılımda, ortalaması $a$ olan bir $N_a$ Poisson değişkenine yakınsar ve olasılıkta $\frac Sn \to 0$ olur. Demek ki oran dağılımda $V = (\frac ba)^{N_a} e^{a - b}$'ye yakınsar. $E \, t^{N_a} = e^{a(t - 1)}$'dir, dolayısıyla $E V = e^{a - b} e^{b - a} = 1$'dir. Buradan $Q_n$, her $b \ge 0$ için $P_n$'ye bitişiktir. $b > 0$ ise $V > 0$'dır ve $P_n$, $Q_n$'ye bitişiktir. $b = 0$ ise $P(V = 0) = P(N_a \ge 1) > 0$'dır ve bitişik değildir.

$a = 0$ olsun. O zaman $P_n$ altında $S = 0$'dır ve oran $(1 - \frac bn)^n \to e^{-b}$'dir. Demek ki $P_n$, $Q_n$'ye bitişiktir ve $Q_n$ yalnızca $b = 0$ için $P_n$'ye bitişiktir.

Birlikte: $Q_n$ ancak ve ancak $a > 0$ ya da $b = 0$ ise $P_n$'ye bitişiktir. Ters yön ancak ve ancak $b > 0$ ya da $a = 0$ ise sağlanır.
:::

::: solution exr:cgla-independent
$L_n = dQ_n/dP_n$ olsun. @eq:cgla-tight ve @thm:wconv-prokhorov gereğince her alt dizinin, boyunca $P_n$ altında $L_n \Rightarrow V$ olan bir alt dizisi vardır. $X_n$ ve $L_n$ bağımsız olduğundan, $X$ ve $V$ bağımsız olmak üzere, $(X_n, L_n) \Rightarrow (X, V)$ olur. @thm:cgla-third-lemma gereğince $X_n$'nin bu alt dizi boyunca $Q_n$ altındaki limit dağılımı şudur:
$$ R(B) = E [ \mathbf{1}_B(X) V ] = P(X \in B) \, E V = P(X \in B) . $$
Limit bütün alt diziler için aynıdır, dolayısıyla $Q_n$ altında $X_n \Rightarrow X$ olur.

@ex:cgla-normal-shift içinde oran $\bar X$'in bir fonksiyonudur ve normal veri için $S^2$ örneklem varyansı $\bar X$'ten bağımsızdır. Demek ki $\sqrt n \, (S^2 - 1)$'in limit dağılımı iki dizi altında aynıdır. Aslında her $n$ için dağılımı iki dizi altında aynıdır. Yalnızca $S^2$'yi kullanan bir testin ortalama için eğimi $0$'dır.
:::

::: solution exr:cgla-location
*$g = \sqrt f$ fonksiyonu.* $f = 0$ olan ve $f'$'nün var olduğu bir noktada $f' = 0$'dır, çünkü $f \ge 0$'ın orada bir minimumu vardır. $\{f > 0\}$ üzerinde $w = f'/(2 \sqrt f)$, başka yerde $w = 0$ olsun. O zaman $\int w^2 = \frac14 I$'dır, dolayısıyla $w$ sınırlı aralıklar üzerinde integrallenebilirdir. $\varepsilon > 0$ için $\sqrt{f + \varepsilon}$ fonksiyonu sınırlı aralıklar üzerinde mutlak süreklidir, çünkü karekökün $[\varepsilon, \infty)$ üzerindeki türevi sınırlıdır. Buradan şu çıkar:
$$ \sqrt{f(y) + \varepsilon} - \sqrt{f(x) + \varepsilon} = \int_x^y \frac{f'}{2 \sqrt{f + \varepsilon}} \, du . $$
İntegralin içi mutlak değerce en çok $\lvert w \rvert$'dir ve $\varepsilon \to 0$ iken hemen hemen her yerde $w$'ye gider. Baskın yakınsaklık gereğince $g(y) - g(x) = \int_x^y w$'dir.

*$L^2$'deki türev.* $t \ne 0$ için $g(x - t) - g(x) = - t \int_0^1 w(x - ut) \, du$'dur. İntegraller için Minkowski eşitsizliği gereğince şu sağlanır:
$$ \lVert g(\cdot - t) - g + t w \rVert \le \lvert t \rvert \int_0^1 \lVert w(\cdot - ut) - w \rVert \, du \le \lvert t \rvert \sup_{\lvert u \rvert \le \lvert t \rvert} \lVert w(\cdot - u) - w \rVert . $$
Ötelemeler $L^2(\mathbb{R})$'de süreklidir, dolayısıyla son çarpan $0$'a gider. Bu, $\frac12 s \sqrt f = - w$, yani $s = - f'/f$ ile, $\theta = 0$'daki @eq:cgla-dqm koşuludur. Başka bir $\theta$'da bütün fonksiyonlar $\theta$ kadar ötelenir.
:::

::: solution exr:cgla-triangle
*Madde 1.* Modelin $0$'da, $s$ skoruyla, karesel ortalamada türevlenebilir olduğunu varsayın. O zaman $t \to 0$ iken $L^2$'de $(\sqrt{f(x - t)} - \sqrt{f(x)})/t \to \frac12 s(x) \sqrt{f(x)}$ olur ve bir alt dizi boyunca hemen hemen her yerde de böyledir. $0 < \lvert x \rvert < 1$ için limit $- f'(x)/(2 \sqrt{f(x)})$'tir. Demek ki $(-1, 1)$ üzerinde hemen hemen her yerde $s = - f'/f$'dir ve şu sağlanır:
$$ E s^2 = \int_{-1}^1 \frac{f'(x)^2}{f(x)} \, dx = 2 \int_0^1 \frac{dx}{1 - x} = \infty . $$
Bu, @prop:cgla-dqm-score ile çelişir.

*Madde 2.* $t < x < 1$ için $u = 1 - x$ olsun. O zaman $0 < u < 1 - t$ ile $f(x) = u$ ve $f(x - t) = u + t$'dir. Köklerin farkı $t/(\sqrt{u + t} + \sqrt u) \ge t/(2 \sqrt{u + t})$'dir. Buradan şu çıkar:
$$ H^2(P_t, P_0) \ge \int_0^{1 - t} \frac{t^2}{4 (u + t)} \, du = \frac{t^2}{4} \ln \frac1t . $$
$h > 0$ ile $t = h/\sqrt n$ için bu, $n H^2 \ge \frac{h^2}{4} \ln \frac{\sqrt n}{h} \to \infty$ verir. @prop:cgla-products gereğince örneklemlerin uzaklığı $1$'e gider. Demek ki veri burada, uzaklığı $1/\sqrt n$'den biraz daha küçük olan parametreleri de birbirinden ayırır.
:::

::: solution exr:cgla-logistic-median
$T_n$ örneklem ortancası olsun. $T_n - \theta$'nın dağılımı $\theta$'ya bağlı değildir, dolayısıyla $\mu(\theta) = \theta$'dır. @prop:sdist-quantile-asymptotic gereğince $\tau = 1/(2 f(0))$'dır. Lojistik dağılım için $f(0) = \frac14$'tür, dolayısıyla $\tau = 2$ ve $\mu'(0)/\tau(0) = \frac12$'dir. Bu, işaret testinin eğimidir. Lemmanın 1. koşulu, @thm:cgla-wilcoxon teoreminin ispatındaki gibi sağlanır.

Wilcoxon işaretli rank testinin eğimi @ex:cgla-logistic gereğince $1/\sqrt3$'tür. @eq:cgla-efficiency gereğince ortanca, onun $\frac{1/3}{1/4} = \frac43$ katı veriye ihtiyaç duyar.
:::

::: solution exr:cgla-four-cells
$\theta$ ilk üç olasılık olsun; $\theta_0 = (\frac14, \frac14, \frac14)$'tür ve yerel parametre $(d_1, d_2, d_3)$'tür. Bilgi koşulları $\theta_0$ yakınında sağlanır. $x$ hücresindeki bir gözlem için $h^{\mathsf T} s(x) = 4 d_x$'tir.

$N_i$ hücrelerdeki sayılar olsun ve $Y_n$'nin elemanları $(N_i - \frac n4)/\sqrt{n/4}$ olsun. Demek ki $\psi_i(x) = 2 (\mathbf{1} \{x = i\} - \frac14)$ ile $Y_n = n^{-1/2} \sum_j \psi(X_j)$'dir ve Pearson istatistiği $\lvert Y_n \rvert^2$'dir. $\psi$'nin kovaryans matrisi, $u = \frac12 (1, 1, 1, 1)$ ile $\Pi = \mathbf{1}_4 - u u^{\mathsf T}$'dir. Bu, toplamı $0$ olan vektörlerin üzerine izdüşümdür. $\sum_x d_x = 0$ olduğundan $\psi_i \cdot h^{\mathsf T} s$'nin ortalaması $\frac14 \sum_x \psi_i(x) \, 4 d_x = 2 d_i$'dir. @cor:cgla-linear gereğince alternatifler altında $Y_n \Rightarrow N(2d, \Pi)$ olur.

$2d$ vektörü $\Pi$'nin görüntüsündedir ve bu görüntünün boyutu $3$'tür. Demek ki $\lvert Y_n \rvert^2$, $\lambda = 4 \lvert d \rvert^2$ ile $\chi^2(3, \lambda)$'ya yakınsar. Güç, bu değişkenin, $\chi^2_3$'ün $0.95$ kantili olan $7.815$'ten büyük olma olasılığına gider. $d = \frac12 (1, 1, -1, -1)$ için $\lambda = 4$'tür. Ortalaması $\frac\lambda2 = 2$ olan Poisson ağırlıklarıyla $\chi^2_{3 + 2j}$ dağılımlarının bir karışımı olarak bu olasılık $0.359$'dur.
:::

::: solution exr:cgla-regression
Bütün olasılıklar $P_n$ altındadır. $t_i = h x_i/\sqrt n$ olsun. O zaman $\sum_i t_i^2 \to h^2 v$ ve $m_n = \max_i \lvert t_i \rvert \to 0$ olur. $e_i$ hatalarının yoğunluğu $f$'dir ve oran $\prod_i f(e_i - t_i)/f(e_i)$'dir. $W_i = 2 \big( \sqrt{f(e_i - t_i)/f(e_i)} - 1 \big)$ ve $s_i = s(e_i)$ olsun. $x_i$ sayıları, @thm:cgla-lan teoreminin ispatındaki sabitlerin yerini alır.

*Birinci mertebe.* @eq:cgla-dqm gereğince, $t \to 0$ iken $\omega(t) \to 0$ ve $E(W_i - t_i s_i)^2 \le t_i^2 \, \omega(t_i)$ olan bir $\omega$ fonksiyonu vardır. Buradan şu çıkar:
$$ e_n = \sum_i E (W_i - t_i s_i)^2 \le \sup_{\lvert t \rvert \le m_n} \omega(t) \, \sum_i t_i^2 \to 0 . $$
@eq:cgla-hellinger gereğince, $i$'ye göre düzgün olarak, $E W_i = - H^2 = - t_i^2 (\frac14 I + o(1))$'dir, dolayısıyla $\sum_i E W_i \to - \frac14 h^2 v I$ olur. $\sum_i (W_i - t_i s_i)$'nin varyansı en çok $e_n$'dir. Demek ki $\sum_i W_i = \sum_i t_i s_i - \frac14 h^2 v I + o_P(1)$'dir.

*Kareler.* Cauchy-Schwarz eşitsizliği gereğince $\sum_i E \lvert W_i^2 - t_i^2 s_i^2 \rvert \to 0$ olur. Olasılıkta $\sum_i t_i^2 s_i^2 \to h^2 v I$ olduğunu gösteririz. $K > 0$ için $s_i^2$'yi $s_i^2 \, \mathbf{1} \{s_i^2 \le K\}$ ve kalan diye ayırın. İlk parçayla kurulan toplamın varyansı en çok $K^2 \sum_i t_i^4 \le K^2 m_n^2 \sum_i t_i^2 \to 0$'dır. Kalanla kurulan toplamın ortalaması $\sum_i t_i^2 \, E [ s_1^2 \, \mathbf{1} \{s_1^2 > K\} ]$'dir. Büyük $K$ için bu, bütün $n$'ler için küçüktür. Demek ki olasılıkta $\sum_i t_i^2 (s_i^2 - I) \to 0$ olur.

*En büyük terim.* $\varepsilon > 0$ için şu sağlanır:
$$ P \big( \max_i \lvert W_i \rvert > \varepsilon \big) \le \frac{4}{\varepsilon^2} \Big( \sum_i t_i^2 \, E \big[ s_1^2 \, \mathbf{1} \{ m_n \lvert s_1 \rvert > \tfrac \varepsilon2 \} \big] + e_n \Big) \to 0 . $$

*Logaritma.* @thm:cgla-lan teoreminin ispatındaki adım 4 değişmeden geçerlidir. Şunu verir:
$$ \ln \frac{dQ_n}{dP_n} = \sum_i W_i - \tfrac14 \sum_i W_i^2 + o_P(1) = h \Delta_n - \tfrac12 h^2 v I + o_P(1) . $$

*Limit dağılımı.* $n^{-1/2} x_i s_i$ terimleri bağımsızdır, ortalamaları $0$'dır ve varyanslarının toplamı $v I$'ya gider. $I = 0$ ise hemen hemen kesin olarak $\Delta_n = 0$'dır. $I > 0$ ise Lindeberg koşulu sağlanır, çünkü $c_n = \max_i \lvert x_i \rvert/\sqrt n \to 0$ ile şu geçerlidir:
$$ \sum_i \frac{x_i^2}{n} \, E \big[ s_1^2 \, \mathbf{1} \{ c_n \lvert s_1 \rvert > \varepsilon \} \big] \to 0 . $$
Demek ki @thm:lind-lindeberg-feller, $\Delta_n \Rightarrow N(0, v I)$ verir.
:::

::: solution exr:cgla-jump
*İndirgeme.* Bütün verilerden $h_0/n$ çıkarırsak $h$ için olan dağılım $h - h_0$ için olan dağılıma dönüşür. Aynısı $h + Z$ gözlemi için de doğrudur. Demek ki $h_0 = 0$'ı ve bütün gerçek $h_1, \ldots, h_J$'leri almak yeterlidir.

*Üs.* $P_0^n$ altında bütün $X_i$'ler pozitiftir. $Z_n = n \min_i X_i$ olsun. $1$ olasılıkla $h$ için oran şudur:
$$ \mathbf{1} \{ Z_n > h \} \, \exp \Big( \sum_{i=1}^n \big( g(X_i - \tfrac hn) - g(X_i) \big) \Big) . $$
Ortalama değer teoremi gereğince $\{Z_n > h\}$ üzerinde üs $- \frac hn \sum_i g'(X_i) + r_n$'dir. Burada $\lvert r_n \rvert \le \frac{\lvert h \rvert}{n} \sum_i \omega_n(X_i)$'dir; $\omega_n(x)$, $y \ge 0$ ve $\lvert y - x \rvert \le \lvert h \rvert/n$ için en büyük $\lvert g'(y) - g'(x) \rvert$'tir. $\omega_n$ fonksiyonları sınırlıdır ve her noktada $0$'a gider. Demek ki $E \omega_n(X_1) \to 0$ olur ve $r_n = o_P(1)$'dir.

$f' = g' f$ türevi integrallenebilirdir, dolayısıyla $x \to \infty$ iken $f(x)$'in bir limiti vardır. Bu limit $0$'dır, çünkü $f$ integrallenebilirdir. Büyük sayılar yasası gereğince $\frac1n \sum_i g'(X_i)$, $\int_0^\infty g' f \, dx = \int_0^\infty f' \, dx = -a$'ya gider. Demek ki üs olasılıkta $a h$'ye gider.

*En küçük değer.* $x \ge 0$ için $P(Z_n > x) = \big( 1 - \int_0^{x/n} f \big)^n \to e^{-ax}$ olur. Demek ki $Z_n \Rightarrow Z$'dir. @thm:wconv-slutsky ve @thm:wconv-mapping gereğince oranlar dağılımda, $h_1, \ldots, h_J$ için birlikte, $e^{a h_j} \, \mathbf{1} \{ Z > h_j \}$'lere yakınsar. $\mathbf{1} \{z > h_j\}$ fonksiyonu, $h_j > 0$ ise olasılığı $0$ olan, $h_j \le 0$ ise rol oynamayan tek bir nokta dışında süreklidir.

*Limit.* $h + Z$ değişkeninin yoğunluğu $x > h$ için $a e^{-a(x - h)}$'dir. Bunun $Z$'nin yoğunluğuna oranı, $Z$'de, $e^{ah} \, \mathbf{1} \{Z > h\}$'dir. Bunlar yukarıdaki limitlerdir.
:::

::: solution exr:cgla-best-scores
$F$, $f$'nin dağılım fonksiyonu ve $\varphi_f(u) = - \frac{f'}{f} (F^{-1}(u))$ olsun. $h = 0$ için bütün $F(X_i)$'ler ve $F(Y_j)$'ler düzgün dağılımlıdır. Konum modelinin skoru $s(y) = \varphi_f(F(y))$'dir, dolayısıyla $\int_0^1 \varphi_f = 0$ ve $\int_0^1 \varphi_f^2 = I$'dır.

*Oran.* Yalnızca $n$ tane $Y_j$ verisi değişir ve $h_n \to h \sqrt{1 - \nu}$ ile $\frac{h}{\sqrt N} = \frac{h_n}{\sqrt n}$'dir. @exr:cgla-location ve @thm:cgla-lan gereğince oranın logaritması şudur:
$$ \frac{h}{\sqrt N} \sum_{j=1}^n \varphi_f(F(Y_j)) - \tfrac12 h^2 (1 - \nu) I + o_P(1) . $$

*İstatistik.* $T_N$ skorların toplamı olsun. @thm:dlth-rank içindeki $c$ sabitleri ikinci örneklem için $1$, birincisi için $0$'dır ve $C_N^2 = \frac{mn}{N}$'dir. Teorem $h = 0$ için şunu verir:
$$ \frac{T_N - E T_N}{C_N} = \frac{1}{C_N} \Big( \frac mN \sum_{j=1}^n \varphi(F(Y_j)) - \frac nN \sum_{i=1}^m \varphi(F(X_i)) \Big) + o_P(1) . $$
Her örneklem için @thm:lind-multivariate gereğince iki ifadenin ortak normal bir limit dağılımı vardır. Kovaryansı yalnızca $Y_j$'lerden gelir:
$$ \tau = \lim \frac{1}{C_N} \cdot \frac mN \cdot \frac{h}{\sqrt N} \cdot n \int_0^1 \varphi \varphi_f \, du = h \sqrt{\nu (1 - \nu)} \int_0^1 \varphi \varphi_f \, du . $$

*Güç.* @cor:cgla-shift gereğince alternatifler altında $(T_N - E T_N)/C_N \Rightarrow N(\tau, \sigma_\varphi^2)$ olur. Aynı biçimde merkezlenip bölünen kritik değerler $\sigma_\varphi z_\alpha$'ya gider. Demek ki güç şuna gider:
$$ \Phi \Big( h \sqrt{\nu (1 - \nu)} \; \frac{1}{\sigma_\varphi} \int_0^1 \varphi \varphi_f \, du - z_\alpha \Big) . $$
$\int \varphi_f = 0$ olduğundan $\varphi$ yerine $\varphi - \bar\varphi$ koyabiliriz. Cauchy-Schwarz eşitsizliği gereğince oran en çok $\sqrt I$'dır ve eşitlik ancak ve ancak hemen hemen her yerde, $c_1 > 0$ ile $\varphi = c_0 + c_1 \varphi_f$ ise sağlanır. Demek ki $h > 0$ için bu testler arasında en büyük limit gücünü $\varphi_f$ verir.

*Üç dağılım.* Normal dağılım için $-f'/f = x$ ve $\varphi_f(u) = \Phi^{-1}(u)$'dur. Lojistik dağılım için $-f'/f = 2F - 1$ ve $\varphi_f(u) = 2u - 1$'dir: bu, Wilcoxon testidir. Laplace dağılımı için $\varphi_f(u) = \operatorname{sgn}(u - \frac12)$'dir. $\varphi_f \big( \frac{i}{N + 1} \big)$ skorlarıyla bu test, $Y_j$'lerden kaçının bütün verinin ortancasının üstünde olduğunu sayar. Limit aynıdır (@thm:dlth-rank). $N$ tek sayı ise, ortanca olan bir $Y_j$ yarım sayılır.
:::

::: solution exr:cgla-exponential-kernel
*Madde 1.* $\theta_0$ altında $T_n$ ve $Z_n$ istatistikleri dağılımda yakınsar, dolayısıyla çiftler sıkıdır. @thm:wconv-prokhorov gereğince bir alt dizi boyunca $\theta_0$ altında $(T_n, Z_n) \Rightarrow (S, Z)$ olur. $h \ge 0$ için @eq:cgla-uniform-ratio içindeki oran $Z_n$'nin bir fonksiyonudur ve $T_n$ ile birlikte $e^{h/\theta_0} \, \mathbf{1} \{Z > h\}$'ye yakınsar. @prop:cgla-uniform gereğince $h$ için olan dağılımlar $0$ için olanlara bitişiktir. Demek ki @thm:cgla-third-lemma şunu verir:
$$ L_h(B) = E \big[ \mathbf{1}_B(S) \, e^{h/\theta_0} \, \mathbf{1} \{ Z > h \} \big] . $$
$\kappa$, $S$'nin $Z$ verildiğinde bir düzenli koşullu dağılımı olsun (@lem:smod-regular-vector). O zaman şu sağlanır:
$$ L_h(B) = \int_h^\infty \kappa(z, B) \, \frac{1}{\theta_0} e^{-(z - h)/\theta_0} \, dz = E \kappa(h + Z, B) . $$ {#eq:cgla-exponential-kernel}
Alt dizi ve $\kappa$, $h$'ye bağlı değildir.

*Madde 2, yeni bir taban.* $b \in \{0, 1, 2, \ldots\}$ ve $\theta'_n = \theta_0 + \frac bn$ olsun. @prop:cgla-uniform önermesinin 1. maddesindeki hesap gereğince $\theta'_n$ altında $n (\theta'_n - M_n) \Rightarrow Z$ olur. $h \ge -b$ ve $u = h + b \ge 0$ için $\theta_0 - \frac hn = \theta'_n - \frac un$'dir. Bu dağılımların oranı $(1 - \frac{u}{n \theta'_n})^{-n} \, \mathbf{1} \{ n(\theta'_n - M_n) > u \}$'dur ve $e^{u/\theta_0} \, \mathbf{1} \{Z > u\}$'ya yakınsar. Bu limitin ortalaması $1$'dir, dolayısıyla dağılımlar $\theta'_n$ için olanlara bitişiktir. Madde 1'deki gibi, bütün $h \ge -b$ için $L_h(B) = E \kappa'_b(h + b + Z, B)$ olan bir $\kappa'_b$ çekirdeği vardır. $x > -b$ için $\kappa_b(x, B) = \kappa'_b(x + b, B)$ olsun. O zaman bütün $h \ge -b$ için şu sağlanır:
$$ \int_h^\infty \kappa_b(x, B) \, e^{-x/\theta_0} \, dx = \theta_0 \, e^{-h/\theta_0} L_h(B) . $$

*Çekirdekler uyuşur.* Sağ taraf $b$'ye bağlı değildir. $b < c$ olsun. $\kappa_b(x, B) e^{-x/\theta_0}$ ve $\kappa_c(x, B) e^{-x/\theta_0}$'ın $(-b, \infty)$ içindeki her aralık üzerindeki integralleri eşittir. Demek ki hemen hemen bütün $x > -b$ için $\kappa_b(x, B) = \kappa_c(x, B)$'dir. Bunu bütün $b < c$ için ve rasyonel bir $q$ ile sayılabilir sayıdaki $B = (-\infty, q]$ kümesi için kullanırız. Bunlar $\mathbb{R}$ üzerinde bir dağılımı belirler. Demek ki ölçüsü sıfır olan, hepsi için ortak bir $\mathcal{N}$ kümesi vardır: $x \notin \mathcal{N}$ için $b > -x$ olan bütün $\kappa_b(x, \cdot)$ dağılımları eşittir.

$x \notin \mathcal{N}$ için $\kappa(x, \cdot)$ bu dağılım, $x \in \mathcal{N}$ için $0$'daki $1$ kütlesi olsun. Bu bir olasılık çekirdeğidir. Her $h$ için $h \ge -b$ olan bir $b \ge 0$ tam sayısı seçin. O zaman $L_h(B) = E \kappa_b(h + Z, B) = E \kappa(h + Z, B)$'dir, çünkü $h + Z$'nin bir yoğunluğu vardır.
:::

::: solution exr:cgla-weights
İstatistiğin hipotez altındaki kesin dağılımı $\prod_{i=1}^n \frac12 (1 + x^i)$'den gelir. Bir örneklemin ağırlığı, $Z_n = \sqrt n \, \bar X$ ile $e^{h Z_n - h^2/2}$'dir. `examples/P7/local/` içindeki `SignedRankCritical` ve `Weighted` fonksiyonları, sabit bir tohumla, aşağıdaki değerleri verir. $\pm$'den sonraki sayı, kestirilen bir standart hatadır.

| $n$ | reddetme sınırı | büyüklük | $h = 1$ için güç | $h = 2$ için güç |
| --- | --- | --- | --- | --- |
| $10$ | $45$ | $0.0420$ | $0.206 \pm 0.004$ | $0.545 \pm 0.028$ |
| $20$ | $150$ | $0.0487$ | $0.238 \pm 0.004$ | $0.593 \pm 0.018$ |
| $40$ | $534$ | $0.0486$ | $0.243 \pm 0.004$ | $0.593 \pm 0.020$ |
| limit | | $0.05$ | $0.2522$ | $0.6216$ |

Limit $\Phi(h \sqrt{3/\pi} - z_{0.05})$'tir. $n = 10$ için daha küçük olan büyüklük, limitle olan farkın bir bölümünü açıklar. $h = 2$ için olabilirlik oranının varyansı $e^4 - 1 = 53.6$'dır. Ağırlık ile testin çarpımının karelerinin ortalaması, $2h$'deki gücün $e^{h^2}$ katıdır. Bu, $h = 2$ için yaklaşık $0.023$'lük gerçek standart hatalar verir. Bunlar $h = 1$ için olanların yaklaşık $6$ katıdır ve kestirimleri çok değişir. Orada alternatifin kendisi altında bir simülasyon daha iyidir.
:::

::: solution exr:cgla-lean
Soldan sağa, $\lvert T_n \rvert > \varepsilon$ olan kümeleri kullanırız. Sağdan sola, $A_n$ kümelerinin göstergelerini kullanırız.

```lean
open MeasureTheory Filter Topology

example {Ω : ℕ → Type*} [∀ n, MeasurableSpace (Ω n)] (P Q : ∀ n, Measure (Ω n)) :
    (∀ A : ∀ n, Set (Ω n), (∀ n, MeasurableSet (A n)) →
      Tendsto (fun n => P n (A n)) atTop (𝓝 0) →
      Tendsto (fun n => Q n (A n)) atTop (𝓝 0)) ↔
    (∀ T : ∀ n, Ω n → ℝ, (∀ n, Measurable (T n)) →
      (∀ ε > 0, Tendsto (fun n => P n {ω | ε < |T n ω|}) atTop (𝓝 0)) →
      ∀ ε > 0, Tendsto (fun n => Q n {ω | ε < |T n ω|}) atTop (𝓝 0)) := by
  constructor
  · intro hc T hT h ε hε
    exact hc _ (fun n => measurableSet_lt measurable_const (hT n).abs) (h ε hε)
  · intro hT A hA h
    -- the indicator of `A n` is larger than 1/2 on `A n` and nowhere else
    have key : ∀ n, {ω | (1 / 2 : ℝ) < |(A n).indicator (fun _ => (1 : ℝ)) ω|} = A n := by
      intro n
      ext ω
      by_cases hω : ω ∈ A n <;> norm_num [hω]
    have := hT (fun n => (A n).indicator fun _ => 1)
      (fun n => measurable_const.indicator (hA n)) ?_ (1 / 2) (by norm_num)
    · simpa only [key] using this
    · intro ε hε
      refine tendsto_of_tendsto_of_tendsto_of_le_of_le tendsto_const_nhds h
        (fun _ => zero_le) (fun n => measure_mono fun ω hω => ?_)
      by_contra hn
      simp [hn, hε.not_gt] at hω
```
:::
