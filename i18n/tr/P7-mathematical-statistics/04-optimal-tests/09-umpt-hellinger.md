---
title: İki dağılım ne kadar iyi ayırt edilebilir?
source: content/P7-mathematical-statistics/04-optimal-tests/09-umpt-hellinger.md
source_hash: "3cdcfea7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verilen bir veri sayısı için ve bu sayı büyürken, iki dağılım arasındaki bir testin hataları ne kadar küçük olabilir?

## Hataların en iyi toplamı

$P$ ve $Q$'nun σ-sonlu bir $\mu$ ölçüsüne, örneğin $\mu = P + Q$'ya göre yoğunlukları $p$ ve $q$ olsun. $P$'nin $Q$ karşısında bir $\phi$ testinin iki hatası $E_P \phi$ ve $E_Q (1 - \phi)$'dir. @eq:pexp-total-variation içindeki gibi $d_{TV}(P, Q) = \sup_A \lvert P(A) - Q(A) \rvert = \frac12 \int \lvert p - q \rvert \, d\mu$ olsun.

::: proposition prop:umpt-error-sum (İki hatanın en iyi toplamı) {lean="none: Mathlib has no randomized tests with two errors"}
$E_P \phi + E_Q (1 - \phi)$'nin bütün testler üzerindeki en küçük değeri şudur:
$$ \int \min(p, q) \, d\mu = 1 - d_{TV}(P, Q) , $$ {#eq:umpt-overlap}
$P$'yi $q > p$ için reddeden testin hata toplamı bu değerdir.
:::

::: proof
Toplam $1 + \int \phi \, (p - q) \, d\mu$'dür. $p < q$ olan yerde $\phi = 1$, $p > q$ olan yerde $\phi = 0$ için en küçüktür. Değeri $\int q \, d\mu - \int_{\{p < q\}} (q - p) \, d\mu = \int \min(p, q) \, d\mu$'dür. $\min(p, q) = \frac12 (p + q - \lvert p - q \rvert)$ olduğundan bu $1 - \frac12 \int \lvert p - q \rvert \, d\mu$'dür.
:::

$n$ bağımsız veri için ortak alanı hesaplamak zordur. Sıradaki nicelik çarpımlar için kolaydır.

::: definition def:umpt-hellinger (Hellinger uzaklığı ve afinite)
$P$ ve $Q$'nun **afinite**si (affinity) ve **Hellinger uzaklığı** (Hellinger distance) $H(P, Q) \ge 0$ şöyle verilir:
$$ \begin{aligned} \rho(P, Q) &= \int \sqrt{p q} \, d\mu , \\ H^2(P, Q) &= \int \big( \sqrt p - \sqrt q \big)^2 \, d\mu = 2 - 2 \rho(P, Q) . \end{aligned} $$ {#eq:umpt-hellinger}
:::

İki sayı da $\mu$'ye bağlı değildir: başka bir ölçü için yoğunluklar ortak bir çarpanla değişir. Bazı yazarlar $H^2$ için integralin önüne $\frac12$ çarpanını koyar. $D(P \Vert Q) = \int p \ln \frac pq \, d\mu$ [[relative-entropy|göreli entropi]] (@def:ldev-relative-entropy) olsun; $P$'nin $q = 0$ olan yerde kütlesi varsa değeri $\infty$'dur.

::: proposition prop:umpt-affinity-bounds (Afinite ile sınırlar) {lean="none: Mathlib has relative entropy, but no Hellinger distance"}
1. $P = P_1 \otimes P_2$ ve $Q = Q_1 \otimes Q_2$ ise $\rho(P, Q) = \rho(P_1, Q_1) \, \rho(P_2, Q_2)$ olur. $n$ bağımsız veri için afinite $\rho^n$'dir.
2. $\rho = \rho(P, Q)$ ile şu geçerlidir:
$$ \tfrac12 \rho^2 \le 1 - \sqrt{1 - \rho^2} \le 1 - d_{TV}(P, Q) \le \rho . $$ {#eq:umpt-affinity-bounds}
3. $\rho^2 \ge e^{-D(P \Vert Q)}$'dur. Demek ki $1 - d_{TV}(P, Q) \ge \frac12 e^{-D(P \Vert Q)}$ olur.
:::

::: proof
*Madde 1*, $\sqrt{p_1 q_1} \sqrt{p_2 q_2}$ için Tonelli teoremidir.

*Madde 2.* $\min(p, q) \le \sqrt{pq}$ eşitsizliğinden son eşitsizliği elde ederiz. Cauchy-Schwarz eşitsizliği şunu verir:
$$ \begin{aligned} d_{TV}(P, Q)^2 &= \frac14 \Big( \int \lvert \sqrt p - \sqrt q \rvert \, \big( \sqrt p + \sqrt q \big) \, d\mu \Big)^2 \\ &\le \frac14 (2 - 2 \rho)(2 + 2 \rho) = 1 - \rho^2 . \end{aligned} $$
Bu, ikinci eşitsizliktir. Birincisi, $u = \rho^2$ ile $\sqrt{1 - u} \le 1 - \frac u2$ eşitsizliğidir.

*Madde 3.* $D(P \Vert Q) = \infty$ ise ispatlanacak bir şey yoktur. Değilse $P$ altında hemen hemen kesin olarak $q > 0$'dır, $\ln \frac pq$, $P$ altında integrallenebilirdir ve Jensen eşitsizliği (@prop:lsp-jensen) gereğince $\rho = E_P \exp \big( -\frac12 \ln \frac pq \big) \ge \exp \big( -\frac12 D(P \Vert Q) \big)$ olur.
:::

$n$ veri ve tek bir gözlemin $n$'ye bağlı olabilen $P_n$, $Q_n$ dağılımları için $H_n = H(P_n, Q_n)$ olsun. Afinite $(1 - \frac12 H_n^2)^n$'dir. Demek ki @eq:umpt-affinity-bounds gereğince hataların en iyi toplamı $n H_n^2 \to 0$ ise $1$'e, $n H_n^2 \to \infty$ ise $0$'a yakınsar. Demek ki $n$ veri iki dağılımı $H \approx 1/\sqrt n$ uzaklığında ayırmaya başlar.

::: example ex:umpt-two-normal (100 veriyle 0.2'lik bir öteleme)
$N(0, 1)$ ve $N(h, 1)$'in afinitesi $e^{-h^2/8}$'dir (@exr:umpt-normal-affinity). $h = 0.2$ ve $n = 100$ için örneklemlerin afinitesi $e^{-0.5} = 0.6065$'tir. $\bar X$ ortalaması yeterlidir ve en iyi test $\bar X > 0.1$ için reddeder. Hatalarının her biri $0.1587$, toplamları $0.3173$'tür (@fig:umpt-error-sum). @eq:umpt-affinity-bounds sınırları onun çevresinde $0.1839$, $0.2049$ ve $0.6065$ değerlerini verir. Burada örneklemlerin göreli entropisi $\frac{n h^2}{2} = 2$'dir ve madde 3 yalnızca $\frac12 e^{-2} = 0.0677$ alt sınırını verir.
:::

::: figure fig:umpt-error-sum {fig=p7-umpt-error-sum width=0.8}
$N(0, 1)$'den ve $N(0.2, 1)$'den alınan $100$ değerin ortalamasının $p$ (düz) ve $q$ (kesikli) yoğunlukları. İki eğrinin de altında kalan alan (açık renkli), hataların en iyi toplamı olan $0.3173$'tür. Noktalı eğri $\sqrt{pq}$'dur. Altındaki alan, afinite olan $0.6065$'tir.
:::

## Stein lemması

Şimdi büyüklük $\alpha$'da kalsın ve $n$ büyüsün. İkinci tür hata $0$'a ne kadar hızlı gider? $P^n$ ve $Q^n$, $n$ bağımsız verinin dağılımları olsun. $0 < \alpha < 1$ için şunu yazın:
$$ \beta_n(\alpha) = \min \{E_{Q^n} (1 - \phi) : E_{P^n} \phi \le \alpha\} . $$ {#eq:umpt-second-error}
Minimum @thm:hyt-neyman-pearson gereğince vardır.

::: theorem thm:umpt-stein (Stein lemması) {lean="none: Mathlib has relative entropy and the strong law, but no errors of tests"}
$0 < \alpha < 1$ olan her $\alpha$ için
$$ - \frac1n \ln \beta_n(\alpha) \to D(P \Vert Q) , \qquad n \to \infty . $$ {#eq:umpt-stein}
Bu, $-\ln 0 = \infty$ alındığında, $D(P \Vert Q)$, $0$ ya da $\infty$ iken de doğrudur.
:::

Limit $\alpha$'ya bağlı değildir. Fikir şudur: $P$ altında $\ln \frac pq$'nun veri üzerindeki ortalaması $D$'ye yakındır ve orada $Q^n$'nin yoğunluğu yaklaşık $P^n$'ninkinin $e^{-nD}$ katıdır.

::: proof
Önce $P$ altında hemen hemen kesin olarak $q > 0$ olduğunu varsayın. $l(x) = \ln \frac{p(x)}{q(x)}$ olsun. $P$ altında sonludur ve negatif kısmı integrallenebilirdir, çünkü $E_P (e^{-l}) \le 1$ ve $l^- \le e^{-l}$'dir. Demek ki $E_P l = D(P \Vert Q) = D$, $[0, \infty]$ içinde vardır. $L_n = \frac1n \sum_{i \le n} l(X_i)$ olsun.

*Hata daha küçük değildir.* $D < \infty$ ve $\delta > 0$ olsun ve $B_n$, $L_n \le D + \delta$ olayı olsun. Büyük sayılar yasası (@prop:slaw-iid-truncation) gereğince $P^n(B_n) \to 1$ olur. $B_n$ üzerinde $Q^n$'nin yoğunluğu en az $P^n$'nin yoğunluğunun $e^{-n(D + \delta)}$ katıdır. Demek ki $E_{P^n} \phi \le \alpha$ olan her test için
$$ E_{Q^n} (1 - \phi) \ge e^{-n(D + \delta)} E_{P^n} \big[ (1 - \phi) \, ; \, B_n \big] \ge e^{-n(D + \delta)} \big( P^n(B_n) - \alpha \big) . $$
Son çarpan $1 - \alpha > 0$'a yakınsar. Buradan her $\delta > 0$ için $\limsup_n -\frac1n \ln \beta_n(\alpha) \le D + \delta$ çıkar. $D = \infty$ için ispatlanacak bir şey yoktur.

*Hata o kadar küçüktür.* $d < D$ gerçek bir sayı olsun ve $\phi$, $P$'yi $L_n < d$ için reddetsin. Sonlu bir $D$ için büyük sayılar yasası $P^n(L_n < d) \to 0$ verir. $D = \infty$ için $E_P \min(l, M) > d$ olan bir $M$ alın; monoton yakınsaklık gereğince böyle bir $M$ vardır. $L_n$ en az $\min(l(X_i), M)$ sayılarının ortalaması kadar olduğundan aynı sonuç geçerlidir. Demek ki büyüklük bütün büyük $n$'ler için en çok $\alpha$'dır. $\phi$'nin kabul ettiği yerde $Q^n$'nin yoğunluğu en çok $P^n$'nin yoğunluğunun $e^{-nd}$ katıdır ya da bir $x_i$ için $p(x_i) = 0$'dır. İkinci durumda $\phi$ reddetsin. Bu, büyüklüğü değiştirmez. Demek ki bütün büyük $n$'ler için $\beta_n(\alpha) \le e^{-nd}$ olur.

*Kalan durum.* $P(q = 0) = \varepsilon > 0$ olsun. O zaman $D = \infty$'dur. Bir $x_i$ için $q(x_i) = 0$ ise $P$'yi kabul edin. Bu, $Q^n$ altında hiçbir zaman olmaz, $P^n$ altında ise $(1 - \varepsilon)^n$ olasılıkla olmaz. Demek ki bütün büyük $n$'ler için $\beta_n(\alpha) = 0$'dır.
:::

::: example ex:umpt-coin (0.6 olasılığı karşısında hilesiz bir para)
Tura olasılığı $P$ altında $0.5$, $Q$ altında $0.6$ ise $D(P \Vert Q) = 0.5 \ln \frac{0.5}{0.6} + 0.5 \ln \frac{0.5}{0.4} = 0.0204$ elde ederiz. Öteki yönde bu $0.0201$'dir. $0.05$ büyüklüğü için $-\frac1n \ln \beta_n$'nin kesin değeri, $\beta_n = 0.359$ olan $n = 100$ için $0.0103$, $n = 2000$ için $0.0151$'dir (@fig:umpt-stein). Demek ki $e^{-nD}$ hatanın kendisi için kötü bir yaklaşımdır.
:::

::: figure fig:umpt-stein {fig=p7-umpt-stein width=0.8}
Tura olasılığı $P$ altında $0.5$, $Q$ altında $0.6$ olan bir paranın $n$ atışı için $-\frac1n \ln \beta_n(0.05)$ sayısı. Yatay çizgi limit olan $0.0204$'tür.
:::

İki hatanın rolleri burada farklıdır: yalnızca ikincisi $0$'a gider. İkisi de $0$'a gidiyorsa ve toplamlarının küçük olmasını istiyorsak üs başka bir sayıdır: $-\ln \inf_{0 < s < 1} \int p^{1 - s} q^s \, d\mu$. @sec:ldev-uses bunu bir para için ispatlar. P5, Kısım 2.8 lemmanın bilgi teorisi için bir biçimini ispatlar.

::: check chk:umpt-hellinger
1. $P = Q$ için ve ayrık kümelerde yaşayan iki dağılım için $\rho$, $H$ ve $d_{TV}$ nedir?
2. @prop:umpt-affinity-bounds önermesinin 2. maddesindeki üç eşitsizlikten hangileri $P = Q$ için eşitliktir? $\rho^2 \ge e^{-D}$ bir eşitlik midir?
3. @thm:umpt-stein teoreminin ispatı $\alpha = 1$ için nerede geçerli olmazdı?
:::
