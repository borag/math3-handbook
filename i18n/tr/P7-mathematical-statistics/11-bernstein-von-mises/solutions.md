---
title: Çözümler
source: content/P7-mathematical-statistics/11-bernstein-von-mises/solutions.md
source_hash: "a3b0d3fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:brvm-opening
1. En çok $0.0074$, yani $n = 1000$ için olan uzaklık kadar.
2. Ayşe için. O, $\theta$'nın değerlerine olasılık verir ve onun için bu aralığın olasılığı $0.95$'e yakındır. Bob için $\theta$ sabit bir sayıdır. $0.95$, aralığı üreten yöntemin bir özelliğidir.
:::

::: answer chk:brvm-posterior
1. Göreli entropi $\theta_0$'a istediğimiz kadar yakın noktalarda sonsuz olabilir. $(\theta, \theta + 1)$ üzerindeki düzgün dağılımlar için her $\theta \ne \theta_0$'da sonsuzdur. O zaman $K_\varepsilon = \{ \theta_0 \}$'dır ve yoğunluğu olan her önsel ona $0$ kütlesini verir.
2. Hayır. Sonsal dağılım her veri için $(0, \frac12)$'ye $1$ kütlesini verir ve orada $\lvert \theta - 0.6 \rvert \ge 0.1$'dir.
:::

::: answer chk:brvm-tests
1. @eq:brvm-cut-score yalnızca $\theta \to \theta_0$ iken geçerlidir. Uzakta, kesilmiş skorun ortalaması yeniden $0$'a yakın olabilir.
2. $1$'e yakın $\theta$ için açı $0$ açısına yakındır, bu yüzden $P_\theta$, $P_{\theta_0}$'a yakındır, ama $\lvert \theta - \theta_0 \rvert$, $1$'e yakındır. Her $n$ ve her test için $\theta \to 1$ iken $E_\theta (1 - \psi_n)$, $1 - E_{\theta_0} \psi_n$'ye gider. Demek ki iki hata birden $0$'a gidemez.
:::

::: answer chk:brvm-theorem
1. $w_n$ ağırlıkları $\pi(\theta)/\pi(\theta_0)$'ı içerir; 3. adımdaki paydanın sınırı da öyledir. $\frac32 \theta^2$ yoğunluğu için $h$'nin yoğunluğu $h^2 \exp(h \Delta_n - \frac12 I h^2)$ ile neredeyse orantılıdır. $h = 0$'da $0$'dır ve iki tepesi vardır. Bu, normal bir dağılım değildir.
2. Evet. $0.3$ yakınında önselin sabit $\frac12$ yoğunluğu vardır ve para için testler vardır. $0.9$ noktası $\theta_0$'dan uzaktır ve önsel orada herhangi bir dağılım olabilir.
:::

::: answer chk:brvm-consequences
1. Madde 2. Toplam varyasyon uzaklığı yalnızca uzaktaki kütleyi görür, uzaklığı görmez. Uzakta küçük bir kütlesi olan bir sonsal dağılımın ortalaması sonsuz olabilir.
2. $1$'e. @eq:brvm-consistent gereğince kütle gerçek $\theta < \theta_0$'ın yakınında yoğunlaşır.
:::

::: answer chk:brvm-misspecified
1. Şimdi $\bar X$'in standart sapması $\frac{1}{2 \sqrt n}$'dir. Kapsama $2 \Phi(2 \cdot 1.96) - 1 = 0.9999$'dur.
2. Kapsamalar $\eta = 1$ için $0.95$ ve $0.673$, $\eta = \frac14$ için $0.9999$ ve $0.95$'tir. İkisi için birden doğru olan bir $\eta$ yoktur.
:::

::: answer chk:brvm-laplace
1. Tepenin genişliği $k$ yönün her birinde $n^{-1/2}$'dir. İntegral için yalnızca bu küçük kutu önemlidir.
2. $\ln B_{10}$, $\ln 10 = 2.30$ kadar küçülür. Ölçütte önsel yoktur ve ölçüt değişmez.
:::

::: answer chk:brvm-failures
1. Karesel ortalamada türevlenebilirliği. $h > 0$ için $P_{\theta_0 + h}$ dağılımı $\{ p_{\theta_0} = 0 \}$'a $\frac{h}{\theta_0 + h}$ olasılığını verir ve @eq:cgla-new-mass gereğince bu $o(h^2)$ olmalıydı.
2. $0.9^{20} = 0.1216$.
:::

::: answer chk:brvm-computing
1. Yürüyüş yalnızca $f(y) - f(x)$ farkını kullanır ve marjinal olabilirliğin logaritması $f$'nin içinde bir sabittir.
2. Bu olasılık $0.95^{20} = 0.358$'dir. O zaman Bob'un aralığı $0$ noktasıdır ve $0.05$'i içermez. Demek ki kapsama en çok $0.642$'dir.
:::

## Alıştırmalar

::: solution exr:brvm-poisson
Olabilirlik, $\theta^{30} e^{-10 \theta}$'nın bir katıdır. Demek ki sonsal yoğunluk $\theta^{31} e^{-11 \theta}$'nın bir katıdır. Bu, şekil parametresi $32$ ve hız parametresi $11$ olan gama dağılımıdır. Ortalaması $\frac{32}{11} = 2.909$, standart sapması $\frac{\sqrt{32}}{11} = 0.514$'tür. En çok olabilirlik kestirimi $3$'tür ve bilgi $I(\theta) = \frac1\theta$'dır. $\hat I_n = \frac13$ ile normal dağılım, standart sapması $0.548$ olan $N(3, 0.3)$'tür. Kısım 11.9'un yöntemi iki dağılımın uzaklığını $0.101$ verir.
:::

::: solution exr:brvm-three-of-twenty
Merkez $0.15$, standart hata $\sqrt{0.15 \cdot 0.85/20} = 0.0798$'dir. Demek ki aralık $0.15 \pm 1.96 \cdot 0.0798 = (-0.006, 0.306)$'dır. Olasılık olamayacak negatif sayılar içerir. $\operatorname{Beta}(4, 18)$ sonsal dağılımı çarpıktır ve sağda daha çok kütlesi vardır. Bu kadar az veri için, önseliyle birlikte kesin $(0.054, 0.363)$ aralığını bildiririz.
:::

::: solution exr:brvm-shrink
@thm:conj-normal-normal gereğince sonsal dağılımın kesinliği $n + 1$, ortalaması $\frac{n \bar X}{n + 1}$'dir. $n = 4$ için bu $N(0.8, 0.2)$'dir. Teorem onun yerine $N(1, 0.25)$'i koyar. Merkezler arasındaki fark $\frac{\bar X}{n + 1}$, standart sapma $(n + 1)^{-1/2}$'dir. $\bar X = 1$ için oran $(n + 1)^{-1/2}$'dir ve $n \ge 100$ ise $\frac{1}{10}$'dan küçüktür.
:::

::: solution exr:brvm-stirling
$x = nu$ ve $f(u) = \ln u - u + 1$ ile $n! = n^{n + 1} e^{-n} \int_0^\infty e^{n f(u)} \, du$ elde ederiz. $f(1) = f'(1) = 0$ ve $f''(1) = -1$'dir. $u = 1 + s/\sqrt n$ ile şu bulunur:
$$ \sqrt n \int_0^\infty e^{n f(u)} \, du = \int_{-\sqrt n}^\infty e^{n f(1 + s/\sqrt n)} \, ds . $$
Sabit $s$ için üs $-\frac{s^2}{2}$'ye gider. $0 < u \le 2$ için $f''(u) = -u^{-2} \le -\frac14$'tür, dolayısıyla $f(u) \le -\frac18 (u - 1)^2$ olur. $u \ge 2$ için fonksiyon içbükeydir ve $f(1) = 0$'dır; $f(2) = -0.307$ olduğundan $f(u) \le (u - 1) f(2) \le -\frac18 (u - 1)$ olur. Dolayısıyla üs, bütün $n \ge 1$ için en çok $-\frac18 \min(s^2, \lvert s \rvert)$'dir. Baskın yakınsaklıkla integral $\int e^{-s^2/2} \, ds = \sqrt{2\pi}$'ye gider. Demek ki $n! = n^{n + 1} e^{-n} \sqrt{2 \pi/n} \, (1 + o(1))$'dir ve iddia budur.
:::

::: solution exr:brvm-two-normals
$x \mapsto \Sigma^{-1/2} x$ dönüşümü ve bir dönme uzaklığı değiştirmez. Bu yüzden $\Sigma = \mathbf{1}_k$, $b = 0$ ve $\delta = \lvert \Sigma^{-1/2} (a - b) \rvert$ ile $a = \delta e_1$ alabiliriz. İki yoğunluğun oranı $\exp(\delta x_1 - \frac{\delta^2}{2})$'dir. $x_1 > \frac\delta2$ için $1$'den büyüktür. Demek ki uzaklık, bu kümenin olasılıklarının farkıdır:
$$ \Phi \big( \tfrac\delta2 \big) - \Phi \big( {-\tfrac\delta2} \big) = 2 \Phi \big( \tfrac\delta2 \big) - 1 . $$
$\delta = 0.1$ için bu $0.0399$'dur. $t_n = \sqrt n \, (T_n - \theta_0) - I^{-1} \Delta_n$ olsun. @thm:brvm-main teoreminin iki maddesi de geçerliyse $N(0, I^{-1})$ ile $N(t_n, \hat I_n^{-1})$'in uzaklığı olasılıkta $0$'a gider. $t_n \ne 0$ için $\{ x : t_n^{\mathsf T} I x \le t_n^{\mathsf T} I t_n \}$ yarı uzayının kütlesi birinci dağılım altında $\Phi(\lvert I^{1/2} t_n \rvert)$, ikincisi altında $\frac12$'dir. Demek ki olasılıkta $t_n \to 0$ olur. Dolayısıyla $T_n$ koşulu gereklidir de.
:::

::: solution exr:brvm-no-mean
*Madde 1.* $\frac14 < g(\theta) < \frac34$'tür, dolayısıyla her veri için $L_n(\theta) \ge 4^{-n}$'dir. Buradan $\int \lvert \theta \rvert L_n \, d\pi \ge 4^{-n} \int \lvert \theta \rvert \, d\pi = \infty$ çıkar.

*Madde 2.* $g$ fonksiyonunun sürekli $g'(\theta) = \frac{1}{4 (1 + \lvert \theta \rvert)^2} > 0$ türevi vardır. Örnek uzayın iki noktası vardır. $\sqrt g$ ve $\sqrt{1 - g}$ fonksiyonları türevlenebilirdir, bu yüzden @eq:cgla-dqm içindeki integral iki $o(h^2)$ teriminin toplamıdır. $I = \frac{g'^2}{g (1 - g)}$ bilgisi pozitiftir. $\varepsilon > 0$ olsun ve $2d$, $g(\theta_0 + \varepsilon) - g(\theta_0)$ ile $g(\theta_0) - g(\theta_0 - \varepsilon)$'un küçüğü olsun. $g$ arttığından $\lvert \theta - \theta_0 \rvert \ge \varepsilon$ ise $\lvert g(\theta) - g(\theta_0) \rvert \ge 2d$ olur. Turaların oranı $g(\theta_0)$'dan en az $d$ kadar farklıysa reddeden testin hataları @thm:hoeffding gereğince en çok $2 e^{-2nd^2}$'dir. Demek ki $\theta_0$ ayrılmıştır. Cauchy yoğunluğu sürekli ve pozitiftir. @thm:brvm-bayes-estimators gereğince sonsal ortancanın limit dağılımı normaldir.

*Madde 3.* Olabilirlik $e^{-n (\theta - \bar X)^2/2}$'nin bir katıdır ve $\frac{\lvert \theta \rvert}{1 + \theta^2} \le 1$'dir. Demek ki $\lvert \theta \rvert L_n$'nin önsel üzerinden integrali sonludur.
:::

::: solution exr:brvm-point
*Madde 1.* Olabilirliğin $0$'daki değerine bölümü $\exp(n \bar X \theta - \frac n2 \theta^2)$'dir. $N(0, 1)$ üzerinden integrali şudur:
$$ \int \frac{1}{\sqrt{2\pi}} \, e^{n \bar X \theta - (n + 1) \theta^2/2} \, d\theta = \frac{1}{\sqrt{n + 1}} \exp \Big( \frac{n^2 \bar X^2}{2 (n + 1)} \Big) , $$
Burada $n^2 \bar X^2 = n Z^2$'dir. Bu integral $1/B_{01}$'dir. $\frac12$ önsel olasılıklarıyla $M_0$'ın sonsal olasılığı $\frac{B_{01}}{1 + B_{01}}$'dir. $Z = 1.96$ için bu, $n = 10$'da $0.367$, $n = 1000$'de $0.823$ ve $n = 10^6$'da $0.993$'tür. p-değeri her seferinde $0.05$'tir.

*Madde 2.* Şimdi her $n$ için $Z \sim N(h, 1)$'dir. Demek ki $Z^2$ olasılıkta sınırlıdır ve olasılıkta $B_{01} \ge \sqrt{1 + n} \, e^{-Z^2/2} \to \infty$ olur. $\lvert Z \rvert \ge 1.96$ için reddeden testin $h = 5$ altındaki gücü her $n$ için $0.999$'dur, ama Bayes faktörü sonunda $M_0$'ı yeğleyecektir. O yalnızca, $Z^2$'nin en az yaklaşık $\ln n$ olduğu etkileri görür.
:::

::: solution exr:brvm-price-one
Burada $\hat\ell_1 - \hat\ell_0 = \frac n2 \bar X^2$'dir. $M_0$ altında $n \bar X^2$ değişkeninin dağılımı her $n$ için $\chi^2_1$'dir. $c_n = 1$ için kural, $n \bar X^2 > 2$ ise $M_1$'i alır ve bunun olasılığı $2 \Phi(-\sqrt 2) = 0.1573$'tür.

Genel olarak kural, $n \bar X^2 > 2 c_n$ ise $M_1$'i alır. $M_0$ altında bunun olasılığı ancak ve ancak $c_n \to \infty$ ise $0$'a gider. $\theta \ne 0$ olsun. O zaman olasılıkta $\bar X^2 \to \theta^2$ olur. $\frac{c_n}{n} \to 0$ ise kural $M_1$'i $1$'e giden bir olasılıkla alır. $M_0$'ın gerektirdiği gibi $c_n \to \infty$ olsun. $\frac{c_n}{n}$ $0$'a gitmiyorsa sonsuz sayıda $n$ için bir $c > 0$'ın üstündedir. $0 < \theta^2 < 2c$ ve bu $n$'ler için $M_1$'in olasılığı $0$'a gider. Demek ki kural doğru modeli her dağılım altında ancak ve ancak $c_n \to \infty$ ve $\frac{c_n}{n} \to 0$ ise bulur. $c_n = \frac12 \ln n$ bedeli ikisini de sağlar.
:::

::: solution exr:brvm-finite
$S_j = \sum_{i \le n} \ln \frac{p_{\theta_j}(X_i)}{p_{\theta_0}(X_i)}$ ve $D_j = D(P_{\theta_0} \Vert P_{\theta_j})$ olsun. O zaman $j \ge 1$ için $D_j > 0$'dır ve şu sağlanır:
$$ \Pi_n \{ \theta_j \} = \frac{\pi_j e^{S_j}}{\pi_0 + \sum_{l=1}^m \pi_l e^{S_l}} . $$
$D_j$ sonluysa $1$ olasılıkla $\frac1n S_j \to -D_j$ olur (@prop:slaw-iid-truncation). $D_j = \infty$ ise $Y_i = \ln \frac{p_{\theta_j}}{p_{\theta_0}}(X_i)$ yerine $\max(Y_i, -K)$ değişkenlerini alın. $E e^{Y_i} \le 1$ olduğundan bunların ortalaması sonludur ve $K \to \infty$ iken $-\infty$'a gider. Demek ki $1$ olasılıkla $\frac1n S_j \to -\infty$ olur. İki durumda da $j \ge 1$ için $S_j \to -\infty$ olur, dolayısıyla payda $\pi_0 > 0$'a gider. Buradan $\frac1n \ln \Pi_n \{ \theta_j \}$'nin limiti $\frac1n S_j$'ninkiyle aynıdır. $D_j = \infty$ olsa da bu $-D_j$'dir.
:::

::: solution exr:brvm-jeffreys
*Madde 1.* $\pi(\hat\theta_n)/\sqrt{\det I} = \frac1C \sqrt{\det I(\hat\theta_n)/\det I(\theta_0)}$'dır ve bu $\frac1C$'ye gider. Demek ki marjinal olabilirlik şudur:
$$ \frac1C \Big( \frac{2\pi}{n} \Big)^{k/2} L_n(\hat\theta_n) \, (1 + o_P(1)) . $$
Bilgi ortadan kalkmıştır. Marjinal olabilirlikteki sabit her $\theta_0$'da aynıdır.

*Madde 2.* Bir para için $C = \int_0^1 (\theta (1 - \theta))^{-1/2} \, d\theta = \pi$'dir; bu, $\pi$ sayısıdır. En büyük olabilirliğin $2^{-100}$'e bölümünün logaritması $36 \ln 0.72 + 64 \ln 1.28 = 3.9729$'dur. Demek ki $\ln B_{10}$ yaklaşık $3.9729 + \frac12 \ln \frac{2\pi}{100} - \ln \pi = 1.4445$'tir. $\operatorname{Beta}(\frac12, \frac12)$ önseliyle kesin değer $1.4419$'dur.

*Madde 3.* Hayır. Yoğunluk $\theta_0$'da sürekli ve pozitiftir ve limit dağılımı böyle bir önsele bağlı değildir. $g' \ne 0$ ile başka bir $\eta = g(\theta)$ parametresinde Jeffreys önseli yine Jeffreys önselidir (@prop:conj-jeffreys-invariant).
:::

::: solution exr:brvm-start
*Madde 1.* Olabilirlik $\theta < m_n$ için $e^{n \theta}$'nın bir katı, $\theta > m_n$ için $0$'dır. $P(m_n > \theta_0 + \varepsilon) = e^{-n \varepsilon}$'dur, dolayısıyla $1$ olasılıkla $m_n \to \theta_0$ olur. Böyle bir veri sabitleyin ve merkezi $\theta_0$, yarıçapı $\varrho$ olan yuvarda $\pi \le 2 \pi(\theta_0)$ olsun. $t = n (m_n - \theta)$ ile, $0 < t < n \varrho$ için yoğunluk, büyük $n$ için, şununla orantılıdır:
$$ w_n(t) = \frac{\pi(m_n - t/n)}{\pi(\theta_0)} \, e^{-t} \le 2 e^{-t} , $$
ve $w_n(t) \to e^{-t}$ olur. Baskın yakınsaklık ve @eq:brvm-weights gereğince $t$'nin $t < n \varrho$'ya kısıtlanmış dağılımı üstel dağılıma gider. İntegralin kalanı, aynı birimlerle, en çok $\frac{n}{\pi(\theta_0)} e^{-n \varrho} \to 0$'dır. @prop:brvm-uniform önermesinin ispatındaki gibi, kısıtlama limitte hiçbir şeyi değiştirmez.

*Madde 2.* $n (m_n - \theta_0)$ değişkeninin dağılımı kesin olarak, ortalaması $1$ olan üstel dağılımdır. Aralık $\theta_0$'ı, bu değişken en çok $c$ ise, yani $1 - e^{-c}$ olasılıkla içerir. Demek ki $c = \ln \frac1\alpha$'dır. Madde 1 gereğince sonsal kütle de $1 - \alpha$'ya gider.

*Madde 3.* Şimdi $t$'nin sonsal dağılımı kesin olarak üstel dağılımdır. Sonsal ortalama $m_n - \frac1n$, ortanca $m_n - \frac{\ln 2}{n}$'dir. $Y = n (m_n - \theta_0)$ için $m_n - \frac cn$ kestiricisinin hata kareler ortalaması $\frac{1}{n^2} E (Y - c)^2 = \frac{1 + (1 - c)^2}{n^2}$'dir. $c = 0$, $1$ ve $\ln 2$ için bu, $\frac{1}{n^2}$'nin $2$, $1$ ve $1.094$ katıdır.
:::

::: solution exr:brvm-boundary
*Madde 1.* $\varrho$'yu, $[0, \varrho]$ üzerinde $\pi \le 2 \pi(0)$ olacak kadar küçültürüz. $z = \sqrt n \, \bar X$ sabit bir sayı olsun. $h = \sqrt n \, \theta$ için olabilirliğin $0$'daki değerine bölümü $v(h) = e^{zh - h^2/2}$'dir. $0 \le h \le \varrho \sqrt n$ üzerinde $h$'nin yoğunluğu $w_n(h) = \frac{\pi(h/\sqrt n)}{\pi(0)} v(h) \le 2 v(h)$ ile orantılıdır ve her $h$'de $w_n \to v$ olur. Demek ki daha büyük $h$ için $w_n = 0$ alınınca $\int \lvert w_n - v \rvert \, dh \to 0$ olur. $\sqrt n \, \theta z \le z^2 + \frac14 n \theta^2$ eşitsizliği gereğince integralin kalanı en çok şudur:
$$ \frac{\sqrt n}{\pi(0)} \int_{\{\theta > \varrho\}} e^{\sqrt n \theta z - n \theta^2/2} \, \pi(d\theta) \le \frac{\sqrt n}{\pi(0)} \, e^{z^2 - n \varrho^2/4} \to 0 . $$
@eq:brvm-weights ve @eq:brvm-condition gereğince $F_n(z)$ uzaklığı her $z$ için $0$'a gider. $P_{\theta_0}$ altında $Z$ değişkeninin dağılımı her $n$ için $N(0, 1)$'dir. Demek ki baskın yakınsaklıkla $P(F_n(Z) > \varepsilon) \to 0$ olur.

*Madde 2.* Önselin $0$ noktasında kütlesi yoktur, bu yüzden sonsal dağılımın da yoktur. $\beta > 0$ için $q$ $\beta$-kantili $\Pi_n [0, q] \ge \beta > 0$ koşulunu sağlar. Demek ki $q > 0$'dır ve aralığın alt ucu pozitiftir.

*Madde 3.* $\sqrt n \, \theta$'nın dağılımı kesin olarak $Q_Z$'dir. Yoğunluğu $Z$'ye uzaklıkla azalır. Demek ki aralık bu birimlerle $[Z - r, Z + r] \cap [0, \infty)$'dur. $Z \le 0$ için $0$'da başlar. $Z > 0$ için $0$'ı ancak ve ancak $r \ge Z$ ise, yani $[0, 2Z]$'nin kütlesi en çok $1 - \alpha$ ise içerir. Bu kütle şudur:
$$ \frac{\Phi(Z) - \Phi(-Z)}{\Phi(Z)} = 2 - \frac{1}{\Phi(Z)} . $$
Demek ki koşul $\Phi(Z) \le \frac{1}{1 + \alpha}$'dır ve $Z \le 0$ için de sağlanır. $\Phi(Z)$'nin dağılımı düzgün olduğundan olasılık $\frac{1}{1 + \alpha}$'dır. $\alpha = 0.05$ için bu $0.952$'dir.
:::

::: solution exr:brvm-regression
$\hat\theta = \sum_i x_i Y_i / \sum_i x_i^2$ olsun. Olabilirlik $\exp(-\frac12 \sum_i x_i^2 (\theta - \hat\theta)^2)$'nin bir katıdır, dolayısıyla sonsal dağılım $N(\hat\theta, 1/\sum_i x_i^2)$'dir. Gerçekte şu sağlanır:
$$ \sqrt n \, (\hat\theta - \theta_0) = \frac{n^{-1/2} \sum_i x_i \sigma(x_i) e_i}{\frac1n \sum_i x_i^2} \Rightarrow N \Big( 0, \frac{S}{V^2} \Big) $$
Burada $V = E x^2 = 0.9 + 0.9 = 1.8$ ve $S = E x^2 \sigma(x)^2 = 0.9 + 0.1 \cdot 9 \cdot 4 = 4.5$'tir. Aralık $\hat\theta \pm 1.96/\sqrt{\sum_i x_i^2}$'dir ve $\frac1n \sum_i x_i^2 \to V$ olur. Demek ki limitteki kapsama şudur:
$$ 2 \Phi \Big( 1.96 \sqrt{V/S} \Big) - 1 = 2 \Phi(1.2396) - 1 = 0.785 . $$
Olabilirliğin $\eta$ kuvveti, $\frac{1}{n \eta V}$'ye yakın olan $1/(\eta \sum_i x_i^2)$ sonsal varyansını verir. Bunun $\frac{S}{n V^2}$ olması gerekir. Demek ki $\eta = \frac VS = 0.4$'tür.
:::

::: solution exr:brvm-sequence
$v_i = \frac{1}{n + i^{2a + 1}}$, $c_i = n v_i$ ve $N = n^{1/(2a + 1)}$ olsun.

*Madde 1.* $(\theta_i, X_i)$ çiftleri bağımsızdır. @thm:conj-normal-normal gereğince sonsal dağılımda $\theta_i$'ler bağımsızdır ve dağılımları $N(c_i X_i, v_i)$'dir. $i \le N$ için $v_i \le \frac1n$, $i > N$ için $v_i \le i^{-2a - 1}$'dir. Demek ki şu sağlanır:
$$ \sum_i v_i \le \frac Nn + N^{-2a - 1} + \int_N^\infty x^{-2a - 1} \, dx \le \Big( 2 + \frac{1}{2a} \Big) \, n^{-2a/(2a + 1)} , $$
çünkü $\frac Nn = N^{-2a}$ ve $N^{-2a - 1} \le N^{-2a}$'dır. Sonsal dağılım altında $\sum_i (\theta_i - \hat\theta_i)^2$'nin ortalaması $\sum_i v_i$'dir. Markov eşitsizliği gereğince bu toplam, en çok $0.05$ olasılıkla $20 \sum_i v_i$'nin üstündedir. Dolayısıyla $r_n^2 \le 20 \sum_i v_i$'dir.

*Madde 2.* $\hat\theta_i$'nin yanlılığı $-(1 - c_i) \theta_{0, i}$'dir. $i \ge N$ için $1 - c_i \ge \frac12$'dir. Demek ki yanlılığın karesi en az şudur:
$$ \frac14 \sum_{i \ge N} i^{-2b - 1} \ge \frac14 \int_{N + 1}^\infty x^{-2b - 1} \, dx \ge \frac{(2N)^{-2b}}{8b} = c \, n^{-2b/(2a + 1)} . $$

*Madde 3.* $B$ yanlılığı ve $R_i = c_i n^{-1/2} e_i$ rastgele kısmıyla $\hat\theta - \theta_0 = B + R$'dir. $E R_i^2 = \frac{c_i^2}{n} \le v_i$ olduğundan Madde 1, $E \lvert R \rvert^2 \le C n^{-2a/(2a + 1)}$ verir. Yuvar gerçek değeri içeriyorsa $\lvert B \rvert \le r_n + \lvert R \rvert$'dir. $b < a$ olduğundan $r_n/\lvert B \rvert$ ve $\lvert R \rvert/\lvert B \rvert$, ikisi de olasılıkta $0$'a gider. Demek ki bu olayın olasılığı $0$'a gider.
:::

::: solution exr:brvm-rare
Her $j = 0, \ldots, 50$ sayımı için aralığı hesaplar ve aralığı $\theta$'yı içeren $j$'lerin binom olasılıklarını toplarız.

| $\theta$ | $\operatorname{Beta}(1, 1)$ | $\operatorname{Beta}(\frac12, \frac12)$ | $\operatorname{Beta}(1, 19)$ | Bob |
| --- | --- | --- | --- | --- |
| $0.005$ | $0.974$ | $0.974$ | $0.974$ | $0.222$ |
| $0.01$ | $0.911$ | $0.986$ | $0.986$ | $0.395$ |
| $0.02$ | $0.922$ | $0.982$ | $0.982$ | $0.635$ |
| $0.03$ | $0.937$ | $0.983$ | $0.983$ | $0.781$ |
| $0.05$ | $0.962$ | $0.885$ | $0.988$ | $0.920$ |

Yalnızca $51$ aralık vardır. $\theta$ bunlardan birinin bir ucundan geçerse bu sayımın olasılığı toplama bir anda girer ya da toplamdan bir anda çıkar. Böyle iki nokta arasında kapsama $\theta$'ya göre bir polinomdur.
:::

::: solution exr:brvm-lean
Her terimi, metindeki gibi, $w_t \lvert \frac1W - \frac1V \rvert + \frac1V \lvert w_t - v_t \rvert$ ile sınırlarız. Birinci parçanın toplamı $\frac1V \lvert V - W \rvert$'dir.

```lean
example {Θ : Type*} [Fintype Θ] (w v : Θ → ℝ) (hw : ∀ t, 0 ≤ w t)
    (hW : 0 < ∑ t, w t) (hV : 0 < ∑ t, v t) :
    (∑ t, |w t / (∑ s, w s) - v t / (∑ s, v s)|) / 2 ≤
      (∑ t, |w t - v t|) / ∑ s, v s := by
  set W := ∑ s, w s with hWdef
  set V := ∑ s, v s with hVdef
  -- one point: the bound by two parts
  have h1 : ∀ t, |w t / W - v t / V| ≤ w t * |1 / W - 1 / V| + |w t - v t| / V := by
    intro t
    have e : w t / W - v t / V = w t * (1 / W - 1 / V) + (w t - v t) / V := by ring
    rw [e]
    refine (abs_add_le _ _).trans ?_
    rw [abs_mul, abs_of_nonneg (hw t), abs_div, abs_of_pos hV]
  -- the first part has the sum |V - W| / V
  have h2 : W * |1 / W - 1 / V| = |V - W| / V := by
    have e : 1 / W - 1 / V = (V - W) / (W * V) := by field_simp
    rw [e, abs_div, abs_of_pos (mul_pos hW hV)]
    field_simp
  have h3 : |V - W| ≤ ∑ t, |w t - v t| := by
    rw [abs_sub_comm, hWdef, hVdef, ← Finset.sum_sub_distrib]
    exact Finset.abs_sum_le_sum_abs _ _
  have h4 : ∑ t, |w t / W - v t / V| ≤ |V - W| / V + (∑ t, |w t - v t|) / V := by
    refine (Finset.sum_le_sum fun t _ => h1 t).trans (le_of_eq ?_)
    rw [Finset.sum_add_distrib, ← Finset.sum_mul, ← Finset.sum_div, ← hWdef, h2]
  have h5 : |V - W| / V ≤ (∑ t, |w t - v t|) / V :=
    div_le_div_of_nonneg_right h3 hV.le
  linarith
```
:::
