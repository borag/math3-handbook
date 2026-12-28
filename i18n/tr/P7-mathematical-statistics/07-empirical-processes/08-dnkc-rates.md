---
title: Soyma yöntemiyle hızlar
source: content/P7-mathematical-statistics/07-empirical-processes/08-dnkc-rates.md
source_hash: "7fc675a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 7.7'nin 2. adımında sürecin bir yuvar üzerindeki büyüklüğü $C \delta$ idi. Kabuklara aynı bölme her büyüklük için işe yarar.

## Genel teorem

$\Theta$, $\theta_0 \in \Theta$ olan bir küme olsun ve $d : \Theta \to [0, \infty)$, $d(\theta_0) = 0$ olan herhangi bir fonksiyon olsun; onu $\theta_0$'a uzaklık olarak okuyun.

::: theorem thm:dnkc-rate (Yakınsama hızı) {lean="none: no theory of estimators"}
Bütün $\theta \in \Theta$ için $m_\theta - m_{\theta_0}$ integrallenebilir olsun. $c, \delta_0 > 0$, $\alpha < 2$ ve $r_n > 0$ olsun. Şunları varsayın.

1. $d(\theta) \le \delta_0$ ise $P(m_\theta - m_{\theta_0}) \le - c \, d(\theta)^2$'dir.
2. $0 < \delta \le \delta_0$ için şunu sağlayan $\omega_n(\delta)$ sayıları vardır:
$$ E^* \sup_{d(\theta) \le \delta} \lvert G_n(m_\theta - m_{\theta_0}) \rvert \le \omega_n(\delta) , $$ {#eq:dnkc-size-function}
ve $\delta \mapsto \delta^{-\alpha} \omega_n(\delta)$ artmayandır.
3. $r_n^2 \, \omega_n(1/r_n) \le \sqrt n$ ve $1/r_n \le \delta_0$'dır.
4. Dış olasılıkta $d(\hat\theta_n) \to 0$ olur ve $P_n m_{\hat\theta_n} \ge P_n m_{\theta_0} - O_P(r_n^{-2})$'dir.

O zaman, dış olasılıkta, $r_n \, d(\hat\theta_n) = O_P(1)$ olur.
:::

::: proof
Daha büyük bir $\alpha$ 2. koşulu koruduğundan $\alpha \ge 0$ alabiliriz. $A > 0$ olsun ve 4. koşuldaki hatanın en çok $A r_n^{-2}$ ve $d(\hat\theta_n) \le \delta_0$ olduğunu varsayın. Büyük bir $A$ için bunun olasılığı bütün büyük $n$'ler için $1$'e yakındır. $\hat\theta_n$, $c \, 4^{j-1} \ge 2A$ olan $2^{j-1} < r_n d(\theta) \le 2^j$ kabuğunda olsun (@fig:dnkc-shells). O zaman şu sağlanır:
$$ \frac1{\sqrt n} \, G_n (m_{\hat\theta_n} - m_{\theta_0}) \ge - P(m_{\hat\theta_n} - m_{\theta_0}) - \frac{A}{r_n^2} \ge \frac{c \, 4^{j-1} - A}{r_n^2} \ge \frac{c \, 4^j}{8 r_n^2} . $$
$\delta = \min(2^j/r_n, \delta_0)$ olsun. O zaman $1/r_n \le \delta \le 2^j / r_n$'dir, dolayısıyla 2. koşul $\omega_n(\delta) \le 2^{\alpha j} \omega_n(1/r_n)$ verir. Markov eşitsizliği ve 3. koşul gereğince bu kabuğun dış olasılığı en çok şudur:
$$ \frac{8 r_n^2}{c \, 4^j \sqrt n} \, 2^{\alpha j} \, \omega_n(1/r_n) \le \frac8c \, 2^{(\alpha - 2) j} . $$ {#eq:dnkc-shell}
$\alpha < 2$ olduğundan $j > j_0$ üzerinden toplam, $j_0 \to \infty$ iken, $n$'ye göre düzgün olarak $0$'a gider.
:::

::: figure fig:dnkc-shells {fig=p7-dnkc-shells width=0.85}
$d(\theta) = \lvert \theta - \theta_0 \rvert$ için kabuklar; düşey çizgiler $1/r_n$, $2/r_n$, $4/r_n$ ve $8/r_n$ uzaklıklarındadır. Düz çizgili eğri ortalamanın $c \, d^2$ kaybı, kesikli eğri $\omega_n(\delta) = \sqrt\delta$ için $\omega_n(d)/\sqrt n$ gürültüsüdür. İlk çizginin ötesinde kayıp daha büyüktür.
:::

Kabuklara bu bölmeye **soyma yöntemi** (peeling argument) denir. Hızı bulmak için $\delta^2$ kaybını $\omega_n(\delta)/\sqrt n$ gürültüsüyle dengeleyin. $\beta < 2$ ile $\omega_n(\delta) = C \delta^\beta$ ise sabit bir çarpan farkıyla $r_n = n^{1/(4 - 2\beta)}$'dır. $\beta = 1$ için bu $\sqrt n$, $\beta = \frac12$ için $n^{1/3}$'tür. Birgé ve Massart hızları modellerin entropisinden elde eder [@birgemassart1993].

## En iyi aralık

Uzunluğu $2$ olan ve en çok gözlemi içeren aralık nerededir? $m_\theta = \mathbf{1}_{(\theta - 1, \theta + 1]}$ olsun ve $\hat\theta_n$ en iyi aralığın merkezi olsun.

::: proposition prop:dnkc-cube-root (En iyi aralığın merkezi) {lean="none: it rests on chaining"}
$P$'nin $\mathbb{R}$ üzerinde bir $p$ yoğunluğu olsun. $\theta_0$, $\theta \mapsto P m_\theta = P(\theta - 1 < X \le \theta + 1)$'in tek maksimum noktası olsun. $p$, $\theta_0 - 1$ ve $\theta_0 + 1$ yakınında sürekli olsun ve orada şunu sağlayan türevleri olsun:
$$ V = p'(\theta_0 - 1) - p'(\theta_0 + 1) > 0 . $$ {#eq:dnkc-cube-v}
$P_n m_{\hat\theta_n} \ge \sup_\theta P_n m_\theta - O_P(n^{-2/3})$ ise $\hat\theta_n - \theta_0 = O_P(n^{-1/3})$ olur.
:::

::: proof
*Tutarlılık.* Rasyonel $\theta$'lı $(\theta - 1, \theta + 1]$ aralıkları supremumlar için kuralı verir: $\theta$ azalarak limitine gitsin. Demek ki @thm:dnkc-gc-vc gereğince hemen hemen kesin olarak $\sup_\theta \lvert (P_n - P) m_\theta \rvert \to 0$ olur. $M(\theta) = P m_\theta$ fonksiyonu süreklidir, $\lvert \theta \rvert \to \infty$ iken $0$'a gider ve $M(\theta_0) > 0$'dır. Demek ki tek maksimumu ayrılmıştır ve @thm:mzes-argmax uygulanır.

*Koşul 1.* $\theta_0$ yakınında $M'(\theta) = p(\theta + 1) - p(\theta - 1)$'dir. Bu, maksimumda $0$'dır ve oradaki türevi $-V$'dir, dolayısıyla $M(\theta) = M(\theta_0) - \frac12 V (\theta - \theta_0)^2 + o((\theta - \theta_0)^2)$ olur. Koşul 1, $d(\theta) = \lvert \theta - \theta_0 \rvert$ ve $c = \frac V4$ ile sağlanır.

*Koşul 2.* $\delta \le \delta_0 < 1$ olsun. $\theta_0 < \theta \le \theta_0 + \delta$ için şu sağlanır:
$$ m_\theta - m_{\theta_0} = \mathbf{1}_{(\theta_0 + 1, \, \theta + 1]} - \mathbf{1}_{(\theta_0 - 1, \, \theta - 1]} , $$
ve $\theta < \theta_0$ için bu, aynı biçimde bir farktır. Demek ki bu fonksiyonlar dört aralık sınıfından gelir. Her sınıfta iki aralıktan biri her zaman ötekini içerir, dolayısıyla VC boyutu en çok $1$'dir. Bütün bu aralıklar, $\theta_0 - 1$'e ya da $\theta_0 + 1$'e uzaklığı en çok $\delta$ olan noktaların $A_\delta$ kümesindedir. $\mathbf{1}_{A_\delta}$ zarfıyla @eq:dnkc-subgraph-bound ve @eq:dnkc-size sınırları her sınıf için en çok $P(A_\delta)^{1/2}$'nin bir sabit katını verir. $p$, iki noktanın yakınında sınırlı olduğundan $P(A_\delta) \le C_1 \delta$'dır. Dört sınırın toplamı $\omega_n(\delta) = C \sqrt\delta$'dır ve $\alpha = \frac12$'dir.

*Hız.* Koşul 3, $r_n = (n / C^2)^{1/3}$ ve büyük $n$ için sağlanır.
:::

Süreç burada küçük yuvarlar üzerinde daha büyüktür, çünkü $m_\theta$ sıçrar: kütlesi $\delta$ mertebesinde olan bir küme üzerinde $1$ kadar değişir.

::: theorem thm:dnkc-kim-pollard (En iyi aralığın limit dağılımı, yalnızca ifade) {lean="none: no such weak convergence"}
@prop:dnkc-cube-root önermesinde $P_n m_{\hat\theta_n} \ge \sup_\theta P_n m_\theta - o_P(n^{-2/3})$ ve $a = p(\theta_0 - 1) + p(\theta_0 + 1) > 0$ olsun. $t \ge 0$ için $W(t)$ ve $W(-t)$, $W(0) = 0$ olan iki bağımsız Brown hareketi olsun. O zaman şu sağlanır:
$$ n^{1/3} (\hat\theta_n - \theta_0) \Rightarrow \operatorname*{arg\,max}_{t \in \mathbb{R}} \Big( \sqrt a \, W(t) - \tfrac12 V t^2 \Big) . $$ {#eq:dnkc-chernoff}
:::

Bu biçimdeki limit dağılımlarına **küpkök asimptotiği** (cube-root asymptotics) denir. Chernoff [@chernoff1964] bu kestiricinin limit dağılımını buldu, Kim ve Pollard [@kimpollard1990] genel bir teorem ispatladı. $P_n$'den çeken olağan bootstrap bu limit dağılımını vermez; Cattaneo, Jansson ve Nagasawa, bunu veren değiştirilmiş bir ölçüt sunar [@cattaneo2020].

::: example ex:dnkc-best-interval (Normal veri için merkezler)
$N(0, 1)$ için $\theta_0 = 0$ ve $a = V = 2 p(1) = 0.4839$'dur. Tablo, $500$ simüle edilmiş örneklemde, en iyi aralığın merkezi ve ortanca için hata kareler ortalamasının karekökünü verir.

| $n$ | $100$ | $1000$ | $10\,000$ |
| --- | --- | --- | --- |
| en iyi aralık | $0.225$ | $0.107$ | $0.049$ |
| ortanca | $0.124$ | $0.037$ | $0.013$ |

$100$ kat veri birinci hatayı $4.6$'ya böler, bu $100^{1/3} = 4.64$'e yakındır; ikincisini $9.7$'ye böler, bu $100^{1/2} = 10$'a yakındır (@fig:dnkc-cube-root).
:::

::: figure fig:dnkc-cube-root {fig=p7-dnkc-cube-root width=0.8}
$N(0, 1)$'den $500$ simüle edilmiş örneklemdeki hatalar, logaritmik ölçeklerde: en iyi aralığın merkezi (içi dolu) ve ortanca (içi boş). Düz çizginin eğimi $-\frac13$, kesikli çizginin eğimi $-\frac12$'dir.
:::

::: check chk:dnkc-rates
1. @thm:dnkc-rate teoreminin ispatı $\alpha < 2$'yi nerede kullanır?
2. Koşul 1'de $c \, d(\theta)^2$ yerine $c \, d(\theta)$ varsa $\omega_n(\delta) = \sqrt{\delta}$ için hızı bulun.
3. @prop:dnkc-cube-root önermesinde $p$, $[-1, 1]$ üzerinde düzgün olsun. Önerme neden uygulanmaz ve $\theta_0$ nedir?
:::
