---
title: Seriler ve elipsoitler
source: content/P7-mathematical-statistics/08-minimax-bounds/07-mnlb-series.md
source_hash: "0bae1d99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ortonormal bir tabanda bir fonksiyon bir katsayılar dizisidir. O zaman bir fonksiyonun kestirimi, çok sayıda normal ortalamanın kestirimi olur.

## Regresyondan bir diziye

Hataları $N(0, \sigma^2)$'den gelen @eq:mnlb-regression regresyon modelini ve tek sayı olan bir $n$ alın. $\varphi_1 = 1$ ve $k \ge 1$ için
$$ \varphi_{2k}(x) = \sqrt2 \cos 2\pi k x , \qquad \varphi_{2k+1}(x) = \sqrt2 \sin 2\pi k x $$ {#eq:mnlb-basis}
fonksiyonları $L^2[0, 1]$'de ortonormaldir. $j, k \le n$ için $\frac1n \sum_i \varphi_j(x_i) \varphi_k(x_i) = \mathbf{1}_{j = k}$ de sağlanır. Gerçekten, çarpımlar, $\lvert q \rvert < n$ olan $q$ frekanslı kosinüslerin ve sinüslerin toplamlarıdır. $0 < \lvert q \rvert < n$ için de $\sum_i e^{2\pi \mathrm{i} q i/n} = 0$'dır. Demek ki $y_j = \frac1n \sum_i Y_i \varphi_j(x_i)$ sayıları bağımsız ve normaldir, varyansları $\varepsilon^2 = \frac{\sigma^2}{n}$'dir. Ortalamaları olan $\frac1n \sum_i g(x_i) \varphi_j(x_i)$ sayıları neredeyse $\theta_j = \int_0^1 g \varphi_j$ katsayılarıdır. Bu küçük farkı incelemiyoruz. Buradan sonra şu modeli alırız:
$$ y_j = \theta_j + \varepsilon \xi_j , \qquad j = 1, 2, \ldots , $$ {#eq:mnlb-sequence}
burada $\xi_j \sim N(0, 1)$ değişkenleri bağımsızdır ve $\varepsilon > 0$ gürültü düzeyi bilinir. $\hat g = \sum_j \hat\theta_j \varphi_j$ için integralli hata karesi $\sum_j (\hat\theta_j - \theta_j)^2$'dir. Sabit $c_j$ sayılarıyla bir $\hat g = \sum_j c_j y_j \varphi_j$ kestirimine **ortogonal seri kestiricisi** (orthogonal series estimator) denir.

Pürüzsüz bir fonksiyonun katsayıları büyük $j$ için küçüktür. $\beta > 0$ ve $Q > 0$ için **Sobolev elipsoidi** (Sobolev ellipsoid) şudur:
$$ \Theta(\beta, Q) = \Big\{ \theta : \sum_{j=1}^\infty j^{2\beta} \theta_j^2 \le Q \Big\} . $$ {#eq:mnlb-ellipsoid}
$\beta$ bir doğal sayı ve $g$, periyodu $1$ olan pürüzsüz bir fonksiyon ise $\int (g^{(\beta)})^2 = \sum_k (2\pi k)^{2\beta} (\theta_{2k}^2 + \theta_{2k+1}^2)$'dir. $2k \le 2k + 1 \le 3k$ olduğundan, bu integral ve $\theta_1$ için bir sınır $\theta$'yı bir elipsoidin içine koyar.

::: theorem thm:mnlb-projection (İlk katsayılara izdüşüm) {lean="none: Mathlib has no sequence model"}
$\varepsilon^2 \le Q$ olsun, $N$, $(Q/\varepsilon^2)^{1/(2\beta + 1)}$'in tam kısmı olsun ve $r = Q^{1/(2\beta + 1)} \varepsilon^{4\beta/(2\beta + 1)}$ olsun. $j \le N$ için $\hat\theta_j = y_j$ ve $j > N$ için $\hat\theta_j = 0$ olan izdüşüm kestiricisi şunu sağlar:
$$ \sup_{\theta \in \Theta(\beta, Q)} E \sum_{j=1}^\infty (\hat\theta_j - \theta_j)^2 \le 2 r . $$ {#eq:mnlb-projection}
Her kestirici için supremum en az $\frac{r}{13}$'tür.
:::

::: proof
*Üst sınır.* Risk $N \varepsilon^2 + \sum_{j > N} \theta_j^2$'dir. Birinci terim en çok $(Q/\varepsilon^2)^{1/(2\beta + 1)} \varepsilon^2 = r$'dir. İkincisi en çok $(N + 1)^{-2\beta} \sum_{j > N} j^{2\beta} \theta_j^2 \le (\varepsilon^2/Q)^{2\beta/(2\beta + 1)} Q = r$'dir.

*Alt sınır.* $j \le N$ için $\theta_j = \pm \varepsilon$ ve $j > N$ için $\theta_j = 0$ olan $2^N$ noktayı alın. $\sum_{j \le N} j^{2\beta} \varepsilon^2 \le N^{2\beta + 1} \varepsilon^2 \le Q$ olduğundan bunlar elipsoittedir. İkisinin uzaklığının karesi, farklı işaretlerin sayısının $4 \varepsilon^2$ katıdır. İki komşunun dağılımları yalnızca bir koordinatta farklıdır: $N(-\varepsilon, \varepsilon^2)$'ye karşı $N(\varepsilon, \varepsilon^2)$; dolayısıyla $1 - d_{TV} = 2 \Phi(-1) = 0.3173$'tür. $s = \varepsilon$ ile @thm:mnlb-assouad gereğince en kötü risk en az $\frac N2 \varepsilon^2 \cdot 0.3173$'tür. Bir $t \ge 1$ sayısının tam kısmı en az $\frac t2$'dir. Demek ki sınır en az $0.0793 \, r > \frac{r}{13}$'tür.
:::

Demek ki $r$, büyük $n$ için olanla aynı anlamda, küçük $\varepsilon$ için minimaks hızdır. $\varepsilon^2 = \frac{\sigma^2}{n}$ ile bu hız bir kez daha $n^{-2\beta/(2\beta + 1)}$'dir. İki sınır $26$ çarpanı kadar farklıdır. Kesin sabiti bulabilir miyiz?

## En iyi doğrusal kural

Katsayıları adım adım büzmek, onları tutmaktan ya da atmaktan iyidir. $t_+ = \max(t, 0)$ olsun.

::: proposition prop:mnlb-linear-minimax (Bir elipsoit için doğrusal minimaks kural) {lean="none: Mathlib has no sequence model"}
$a_j \to \infty$ olmak üzere $0 < a_1 \le a_2 \le \cdots$ olsun ve $\Theta = \{\theta : \sum_j a_j^2 \theta_j^2 \le Q\}$ olsun. Şunu sağlayan tam olarak bir $\mu > 0$ sayısı vardır:
$$ \varepsilon^2 \sum_{j=1}^\infty a_j \Big( \frac1\mu - a_j \Big)_+ = Q . $$ {#eq:mnlb-mu}
$c_j = (1 - \mu a_j)_+$ olsun. $\hat\theta_j = c_j y_j$ kuralının $\Theta$ üzerindeki en kötü riski, bütün $\hat\theta = C y$ doğrusal kuralları arasında en küçüktür; burada $C$, toplamlar yakınsasın diye her $j$ için $\sum_k C_{jk}^2 < \infty$ olan sonsuz bir matristir. Bu risk şudur:
$$ \varepsilon^2 \sum_{j=1}^\infty (1 - \mu a_j)_+ . $$ {#eq:mnlb-linear-risk}
:::

::: proof
@eq:mnlb-mu denkleminin sol tarafı sonlu bir toplamdır. $t = \frac1\mu$'nün fonksiyonu olarak $t \le a_1$ için $0$'dır, ondan sonra süreklidir ve $\infty$'a artar. Demek ki tek bir çözüm vardır.

*Bu kural için en kötü nokta.* Kuralın riski $\varepsilon^2 \sum_j c_j^2 + \sum_j (1 - c_j)^2 \theta_j^2$'dir ve $1 - c_j = \min(1, \mu a_j)$'dir. Demek ki $\theta \in \Theta$ için risk en çok şudur:
$$ \varepsilon^2 \sum_j c_j^2 + \mu^2 Q = \varepsilon^2 \sum_j c_j^2 + \varepsilon^2 \sum_j \mu a_j (1 - \mu a_j)_+ = \varepsilon^2 \sum_j c_j . $$ {#eq:mnlb-linear-upper}
İlk adım @eq:mnlb-mu denklemini, son adım $c_j > 0$ için $\mu a_j = 1 - c_j$'yi kullanır.

*Hiçbir doğrusal kural daha iyi değildir.* $\theta_j^{*2} = \varepsilon^2 \big( \frac{1}{\mu a_j} - 1 \big)_+$ olsun. @eq:mnlb-mu gereğince $\sum_j a_j^2 \theta_j^{*2} = Q$'dur. $\eta_j = \pm 1$ işaretleriyle bütün $(\eta_j \theta^*_j)$ noktaları $\Theta$'dadır. $\mu a_j \ge 1$ olduğunda $\theta^*_j = 0$ olduğundan bunların sayısı sonludur ve $Cy$'nin en kötü riski, risklerin bu noktalar üzerinden ortalamasından küçük değildir. Bu ortalamada $j \ne k$ olan $\eta_j \eta_k$ çarpımları yok olur. Demek ki $j$ numaralı koordinatın katkısı şudur:
$$ \begin{aligned} & \sum_k C_{jk}^2 (\theta_k^{*2} + \varepsilon^2) - 2 C_{jj} \theta_j^{*2} + \theta_j^{*2} \\ & \qquad \ge C_{jj}^2 (\theta_j^{*2} + \varepsilon^2) - 2 C_{jj} \theta_j^{*2} + \theta_j^{*2} \ge \frac{\varepsilon^2 \theta_j^{*2}}{\theta_j^{*2} + \varepsilon^2} . \end{aligned} $$
Son adım $C_{jj}$ üzerinden en küçük değeri alır; buna $\theta_j^{*2}/(\theta_j^{*2} + \varepsilon^2)$'de ulaşılır. Seçilen $\theta^*$ için bu oran $\mu a_j < 1$ ise $1 - \mu a_j$, öteki durumda $0$'dır. Demek ki $j$ üzerinden toplam $\varepsilon^2 \sum_j c_j$'dir.
:::

$a_j = j^\beta$ için $\varepsilon \to 0$ limiti, toplamların yerine integraller koyarak hesaplanabilir. En iyi doğrusal kuralın riski, @thm:mnlb-projection teoremindeki $r$ ile, $(1 + o(1)) P_\beta \, r$'dir ve burada
$$ P_\beta = \Big( \frac{\beta}{\beta + 1} \Big)^{2\beta/(2\beta + 1)} (2\beta + 1)^{1/(2\beta + 1)} . $$ {#eq:mnlb-pinsker-constant}
Bunu @exr:mnlb-pinsker yapar. Mark Pinsker 1980'de doğrusal olmayan kuralların limitte yardımcı olmadığını ispatladı. Onun teoremini ispatsız ifade ediyoruz.

::: theorem thm:mnlb-pinsker (Pinsker teoremi) {lean="none: not in Mathlib"}
@eq:mnlb-sequence modelinde $a_j$, $\Theta$ ve $\mu$, @prop:mnlb-linear-minimax önermesindeki gibi olsun. $\varepsilon \to 0$ için bütün kestiriciler arasında $\Theta$ üzerindeki minimaks risk $(1 + o(1)) \, \varepsilon^2 \sum_j (1 - \mu a_j)_+$'dır. Demek ki $\Theta(\beta, Q)$ için $(1 + o(1)) P_\beta \, r$'dir.
:::

$P_\beta$ sayısına bu elipsoit için **Pinsker sabiti** (Pinsker's constant) denir [@pinsker1980; @nussbaum1999]. $P_1 = \big( \frac34 \big)^{1/3} = 0.9086$, $P_2 = 0.9975$ ve $P_3 = 1.0319$'dur. Limit çabuk gelir. $\beta = Q = 1$ için en iyi doğrusal kuralın riskinin $r$'ye oranı $\varepsilon = 0.01$ için $0.8855$, $\varepsilon = 0.001$ için $0.9036$'dır. En iyi izdüşümün limiti $\beta = 1$ için $3 \cdot 2^{-2/3} = 1.890$'dır, dolayısıyla $2.08$ çarpanı kadar kaybeder.

::: check chk:mnlb-series
1. $\varepsilon = 0.01$, $Q = 1$ ve $\beta = 1$ olsun. $N$'yi ve @thm:mnlb-projection teoreminin iki sınırını bulun.
2. En iyi doğrusal kural hangi katsayıları $0$ yapar?
3. $\Theta(1, 1)$ elipsoidi için minimaks bir kural $\Theta(2, 1)$ için de iyi midir?
:::
