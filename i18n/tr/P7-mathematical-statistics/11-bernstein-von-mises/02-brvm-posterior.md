---
title: Rastgele bir ölçü olarak sonsal dağılım
source: content/P7-mathematical-statistics/11-bernstein-von-mises/02-brvm-posterior.md
source_hash: "cf403e22"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Theta$, $\mathbb{R}^k$'nin bir Borel alt kümesi olsun ve $X_1, X_2, \ldots$ bağımsız olsun; yoğunlukları σ-sonlu bir $\mu$ ölçüsüne göre $p_\theta$ olsun, burada $(\theta, x) \mapsto p_\theta(x)$ iki değişkene birlikte göre ölçülebilirdir. $\pi$ önseli $\Theta$ üzerinde bir olasılık dağılımıdır. $L_n(\theta) = \prod_{i=1}^n p_\theta(X_i)$ ile @eq:dcsn-posterior içindeki sonsal dağılım şudur:
$$ \Pi_n(B) = \frac{\int_B L_n \, d\pi}{\int_\Theta L_n \, d\pi} \qquad \text{şu Borel kümeleri için: } B \subseteq \Theta . $$ {#eq:brvm-posterior}
Payda pozitif ve sonlu değilse $\Pi_n = \pi$ alırız. Payda, $\mu^n$'ye göre hemen her veri için sonludur, çünkü $\mu^n$ üzerinden integrali $1$'dir (@thm:fub-tonelli). Aşağıdaki teoremlerde $0$ olma olasılığı $0$'a gider. Demek ki $\Pi_n$ rastgele bir dağılımdır. $\mathbb{R}^k$ üzerindeki iki rastgele dağılımın $d_{TV}$ uzaklığı bir rastgele değişkendir, çünkü köşeleri rasyonel olan kutuların sonlu birleşimleri aynı supremumu verir.

$\pi(B) = 0$ ise her veri için $\Pi_n(B) = 0$'dır (@pit:conj-zero-prior). Bundan sonra gerçek bir $\theta_0$ parametresini sabitler ve veriyi $P_{\theta_0}$'dan alırız.

::: definition def:brvm-consistent (Sonsal tutarlılık)
$P_{\theta_0}$ altında her $\varepsilon > 0$ için şu sağlanıyorsa sonsal dağılımın $\theta_0$'da **sonsal tutarlılık** (posterior consistency) özelliği vardır:
$$ \Pi_n \{ \theta : \lvert \theta - \theta_0 \rvert \ge \varepsilon \} \to 0 \quad \text{olasılıkta} . $$ {#eq:brvm-consistent}
Yakınsaklık $1$ olasılıkla sağlanıyorsa sonsal dağılım *güçlü* tutarlıdır.
:::

::: example ex:brvm-two-priors (İki önsel ve aynı atışlar)
Atışların $\%30$'u tura olsun. $\operatorname{Beta}(1, 1)$ ve $\operatorname{Beta}(20, 5)$ önselleri için sonsal ortalamalar $\frac{0.3n + 1}{n + 2}$ ve $\frac{0.3n + 20}{n + 25}$'tir. $n = 10$ için bunlar $0.333$ ve $0.657$, $n = 100$ için $0.304$ ve $0.400$'dür (@fig:brvm-two-priors). @prop:conj-concentration gereğince iki sonsal dağılım da gerçek tura olasılığının çevresinde yoğunlaşır.
:::

::: figure fig:brvm-two-priors {fig=p7-brvm-two-priors width=0.98 panels=3}
$\%30$ tura gösteren bir para için iki sonsal dağılımın yoğunlukları: $\operatorname{Beta}(1, 1)$ önseli (düz) ve $\operatorname{Beta}(20, 5)$ önseli (kesikli). (a) $n = 0$, iki önsel. (b) $n = 10$. (c) $n = 100$. Noktalı doğru $0.3$'ü gösterir.
:::

## Schwartz teoremi

@def:ldev-relative-entropy içindeki $D(P_{\theta_0} \Vert P_\theta) = E_{\theta_0} \ln \frac{p_{\theta_0}(X_1)}{p_\theta(X_1)}$ [[relative-entropy|göreli entropisini]] hatırlayın. $\varepsilon > 0$ için
$$ K_\varepsilon = \{ \theta \in \Theta : D(P_{\theta_0} \Vert P_\theta) < \varepsilon \} $$ {#eq:brvm-kl}
kümesine $\theta_0$'ın bir **Kullback-Leibler komşuluğu** (Kullback-Leibler neighbourhood) denir. Tonelli teoremi gereğince ölçülebilirdir.

Bir $\phi_n = \phi_n(X_1, \ldots, X_n)$ test fonksiyonunun değerleri $[0, 1]$'dedir. $\theta_0$'ı içermeyen bir $B \subseteq \Theta$ kümesi için, şunu sağlayan $C, c > 0$ sabitleri varsa **hata olasılıkları üstel hızla küçülen testler**den (tests with exponentially small errors) söz ederiz:
$$ E_{\theta_0} \phi_n \le C e^{-cn} , \qquad \sup_{\theta \in B} E_\theta (1 - \phi_n) \le C e^{-cn} \qquad (n \ge 1) . $$ {#eq:brvm-exponential}

::: theorem thm:brvm-schwartz (Schwartz) {lean="none: not in Mathlib"}
Her $\varepsilon > 0$ için $\pi(K_\varepsilon) > 0$ olsun ve her $\varepsilon > 0$ için $\{ \lvert \theta - \theta_0 \rvert \ge \varepsilon \}$'a karşı hata olasılıkları üstel hızla küçülen testler bulunsun. O zaman sonsal dağılım $\theta_0$'da güçlü tutarlıdır.
:::

::: proof
$\varepsilon > 0$'ı sabitleyin, $B = \{ \lvert \theta - \theta_0 \rvert \ge \varepsilon \}$ olsun ve $\phi_n$, $C$ ve $c$'yi @eq:brvm-exponential koşulundan alın. $1$ olasılıkla bütün $p_{\theta_0}(X_i)$ değerleri pozitif ve sonludur. $N_n$ ve $I_n$, $L_n(\theta)/L_n(\theta_0)$'ın önsele göre $B$ üzerindeki ve $\Theta$ üzerindeki integralleri olsun. O zaman $0 < I_n < \infty$ ise $\Pi_n(B) = N_n/I_n$'dir. $E I_n \le 1$ olduğundan $1$ olasılıkla $I_n < \infty$'dur.

*Payda.* $\delta > 0$ ve $\theta \in K_\delta$ olsun. $Y_i = \ln \frac{p_\theta}{p_{\theta_0}}(X_i)$ değişkenlerinin ortalaması sonlu olan $-D(P_{\theta_0} \Vert P_\theta) > -\delta$ sayısıdır. Güçlü yasa (@prop:slaw-iid-truncation) gereğince $1$ olasılıkla $n\delta + \sum_{i \le n} Y_i \to \infty$ olur. Demek ki @thm:fub-tonelli gereğince hemen her veri için bu limit, $\pi$'ye göre hemen her $\theta \in K_\delta$ için geçerlidir. Böyle bir veri için Fatou lemması (@thm:mct-fatou) şunu verir:
$$ \liminf_n \, e^{n\delta} I_n \ge \int_{K_\delta} \liminf_n \, e^{n\delta} \frac{L_n(\theta)}{L_n(\theta_0)} \, \pi(d\theta) = \infty . $$
Dolayısıyla $1$ olasılıkla, bütün büyük $n$'ler için $I_n \ge e^{-n\delta}$ olur.

*Pay.* Tonelli teoremi $\theta_0$ altındaki bir ortalamayı $\theta \in B$ parametreleri üzerinden bir ortalamaya dönüştürür. @eq:brvm-exponential gereğince şu sağlanır:
$$ E [ (1 - \phi_n) N_n ] = \int_B \int_{\{L_n(\theta_0) > 0\}} (1 - \phi_n) L_n(\theta) \, d\mu^n \, \pi(d\theta) \le C e^{-cn} . $$ {#eq:brvm-swap}
Markov eşitsizliği gereğince $(1 - \phi_n) N_n > e^{-cn/2}$ olayının olasılığı en çok $C e^{-cn/2}$'dir. @thm:borel-cantelli-first gereğince bu, $1$ olasılıkla, yalnızca sonlu sayıda kez olur. $E \sum_n \phi_n < \infty$ olması da $1$ olasılıkla $\phi_n \to 0$ verir.

*Sonuç.* $\delta = c/4$ alın. $1$ olasılıkla, bütün büyük $n$'ler için şu sağlanır:
$$ \Pi_n(B) \le \phi_n + (1 - \phi_n) \frac{N_n}{I_n} \le \phi_n + e^{-cn/2} e^{cn/4} \to 0 . $$
Bu, $\varepsilon = 1, \frac12, \frac13, \ldots$ için birlikte, dolayısıyla her $\varepsilon > 0$ için geçerlidir.
:::

::: example ex:brvm-schwartz-coin (Para)
$\theta_0 \in (0, 1)$ olsun. Göreli entropi $\theta \in (0, 1)$'e göre süreklidir, bu yüzden her $K_\varepsilon$, $\theta_0$ çevresinde bir aralık içerir. Önselin böyle her aralığa pozitif kütle vermesi yeterlidir. Testler için, turaların oranı $\theta_0$'dan en az $\frac{\varepsilon}{2}$ kadar farklıysa $\phi_n = 1$ olsun. Hoeffding eşitsizliği (@thm:hoeffding) gereğince iki hata da en çok $2 e^{-n\varepsilon^2/2}$'dir.
:::

*Testler olmadan.* Doob'un bir teoremi daha azını ister ve daha azını söyler. Onu ispatsız ifade ediyoruz [@miller2018]. $X_i$'lerin değerleri bir Öklid uzayında olsun, $\theta \mapsto P_\theta(A)$ her $A$ için ölçülebilir olsun ve $\theta \mapsto P_\theta$ birebir olsun. O zaman sonsal dağılım, $\pi$'ye göre hemen her $\theta_0$'da güçlü tutarlıdır.

::: check chk:brvm-posterior
1. $\theta_0$ çevresindeki her yuvarın kütlesi pozitif olsa bile $K_\varepsilon$'un önsel kütlesi neden $0$ olabilir?
2. Bir para için önsel, $(0, \frac12)$ üzerindeki düzgün dağılımdır ve gerçek değer $0.6$'dır. @eq:brvm-consistent geçerli olabilir mi?
:::
