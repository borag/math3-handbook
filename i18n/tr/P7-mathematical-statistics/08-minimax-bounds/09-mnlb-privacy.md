---
title: Mahrem cevaplar
source: content/P7-mathematical-statistics/08-minimax-bounds/09-mnlb-privacy.md
source_hash: "c35f3da6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir anket, bir kişinin belli bir uyuşturucuyu kullanıp kullanmadığını soruyor. Birçok kişi bu cevabı kimseye vermek istemez.

Bir **rastgeleleştirilmiş yanıt** (randomized response) yönteminde her kişi gizlice bir rastgele sayı çeker. $p > \frac12$ olasılıkla doğru cevabı, öteki durumda tersini gönderir. Stanley Warner böyle bir yöntemi 1965'te önerdi [@warner1965]. Tek başına hiçbir cevap bir şey ispatlamaz, ama “evet”lerin payı yine de gerçek “evet”lerin $\pi$ oranı hakkında bir şey söyler. Ortalaması $p \pi + (1 - p)(1 - \pi)$'dir, dolayısıyla $\bar Z$, $n$ cevap arasındaki “evet”lerin payı olmak üzere
$$ \hat\pi = \frac{\bar Z - (1 - p)}{2p - 1} $$ {#eq:mnlb-warner}
yansızdır. Bu koruma neye mal olur?

## Tanım

Bu kısımda $\varepsilon > 0$ bir gürültü düzeyi değil, bir mahremiyet düzeyidir. $i$ kişisinin değeri $X_i$'dir ve $Z_i$'yi gönderir. $Z_i$'nin dağılımı yalnızca $X_i$'ye bağlıdır: $x$ değeri için $Q_i(\cdot \mid x)$ dağılımıdır ve $Q_i(A \mid x)$, her $A$ olayı için $x$'e göre ölçülebilirdir.

::: definition def:mnlb-privacy (Yerel diferansiyel mahremiyet)
Bir $Q(\cdot \mid x)$ dağılımlar ailesi aşağıdaki koşulu sağlıyorsa $\varepsilon$ düzeyinde **yerel diferansiyel mahremiyet** (local differential privacy) sağlar denir:
$$ Q(A \mid x) \le e^\varepsilon \, Q(A \mid x') \quad \text{şunların hepsi için: olaylar } A \text{ ve değerler } x, x' . $$ {#eq:mnlb-privacy}
:::

$\frac{p}{1 - p} \le e^\varepsilon$ ise rastgeleleştirilmiş yanıtın bu özelliği vardır. $p = \frac{e^\varepsilon}{1 + e^\varepsilon}$ alırız. $\varepsilon = 1$ için bu $p = 0.7311$'dir.

Burada her kişi, ötekilerin cevaplarına bakmadan, bir kez cevap verir. Duchi, Jordan ve Wainwright'ın makalesi, bir sorunun önceki cevaplara bağlı olabildiği yöntemleri de ele alır [@duchi2018].

## Mahrem cevaplar bilgi kaybeder

::: lemma lem:mnlb-privacy-contraction (Büzülme) {lean="none: planned with InformationTheory.klDiv"}
$Q$, @eq:mnlb-privacy koşulunu sağlasın. $P_1$ ve $P_2$, $X$'in iki dağılımı olsun ve $k = 1, 2$ için $M_k(A) = \int Q(A \mid x) \, P_k(dx)$ cevabın dağılımları olsun. O zaman şu sağlanır:
$$ D(M_1 \Vert M_2) + D(M_2 \Vert M_1) \le (e^\varepsilon - 1)^2 \, d_{TV}(P_1, P_2)^2 . $$ {#eq:mnlb-contraction}
:::

::: proof
$\kappa = (e^\varepsilon - 1) \, d_{TV}(P_1, P_2)$ olsun. Bir $A$ olayını sabit tutun ve $a$ ile $b$, $Q(A \mid x)$'in $x$ üzerinden infimumu ve supremumu olsun. O zaman $b \le e^\varepsilon a$'dır ve $k = 1, 2$ için $a \le M_k(A)$'dır. Değerleri $[a, b]$'de olan bir fonksiyonun $P_1$ ve $P_2$ altındaki ortalamaları en çok $(b - a) \, d_{TV}(P_1, P_2)$ kadar farklıdır. Demek ki şu sağlanır:
$$ \begin{aligned} \lvert M_1(A) - M_2(A) \rvert &\le (e^\varepsilon - 1) \, a \, d_{TV}(P_1, P_2) \\ &\le \kappa \min \big( M_1(A), M_2(A) \big) . \end{aligned} $$ {#eq:mnlb-event-bound}
Demek ki $M_1$ ile $M_2$'nin kütlesi $0$ olan kümeleri aynıdır. $r$, $M_1$'in $M_2$'ye göre yoğunluğu olsun. @eq:mnlb-event-bound bütün $A$'lar için sağlandığından hemen hemen her yerde $\lvert r - 1 \rvert \le \kappa$ ve $\lvert r - 1 \rvert \le \kappa r$'dir. $r \ge 1$ için bu $\ln r \le r - 1 \le \kappa$, $r < 1$ için ise $\ln \frac1r \le \frac1r - 1 \le \kappa$ verir. Demek ki $\lvert \ln r \rvert \le \kappa$'dır ve şu elde edilir:
$$ D(M_1 \Vert M_2) + D(M_2 \Vert M_1) = \int (r - 1) \ln r \, dM_2 \le \kappa^2 . $$
:::

Değerleri bağımsız olan $n$ kişi için $Z_1, \ldots, Z_n$ cevapları bağımsızdır ve göreli entropiler toplanır. Örneklemlerin iki göreli entropisinden biri en çok $\frac n2 \kappa^2$'dir. Pinsker eşitsizliği gereğince bütün cevapların, $M_1^n$ ve $M_2^n$ diye yazdığımız dağılımları şunu sağlar:
$$ d_{TV}(M_1^n, M_2^n) \le \tfrac12 \sqrt n \, (e^\varepsilon - 1) \, d_{TV}(P_1, P_2) . $$ {#eq:mnlb-private-sample}

::: proposition prop:mnlb-private-mean (Bir oran için bedel) {lean="none: planned, after the contraction lemma"}
$X_1, \ldots, X_n$ bağımsız ve $P(X_i = 1) = \pi = 1 - P(X_i = 0)$ olsun. Her kişi, yukarıda anlatıldığı gibi, @eq:mnlb-privacy koşuluyla bir cevap göndersin.

1. $n (e^\varepsilon - 1)^2 \ge \frac{16}{9}$ ise cevaplardan elde edilen her $T$ kestiricisi için şu sağlanır:
$$ \sup_{0 \le \pi \le 1} E_\pi (T - \pi)^2 \ge \frac{4}{27} \cdot \frac{1}{n (e^\varepsilon - 1)^2} . $$ {#eq:mnlb-private-lower}
2. $p = \frac{e^\varepsilon}{1 + e^\varepsilon}$ olan rastgeleleştirilmiş yanıtın ve @eq:mnlb-warner kestiricisinin hatası şudur:
$$ \frac1n \Big( \pi (1 - \pi) + \frac{e^\varepsilon}{(e^\varepsilon - 1)^2} \Big) . $$ {#eq:mnlb-private-variance}
$\varepsilon \le 1$ için bu en çok $\frac{3.46}{n (e^\varepsilon - 1)^2}$'dir.
:::

::: proof
*Madde 1.* $\pi = \frac12 \pm s$, yani $d_{TV} = 2s$ olan iki dağılım alın. @eq:mnlb-private-sample gereğince cevapların dağılımları için, $v = \sqrt n \, (e^\varepsilon - 1) s$ ile, $d_{TV} \le v$'dir. @eq:mnlb-direct gereğince iki riskin büyüğü en az $s^2 (1 - v)$'dir. $v = \frac23$ için bu, iddianın kendisidir. Koşul $s \le \frac12$ olduğunu söyler.

*Madde 2.* $\rho = p \pi + (1 - p)(1 - \pi)$ olsun. Tek bir cevabın varyansı $\rho(1 - \rho) = p(1 - p) + (2p - 1)^2 \pi (1 - \pi)$'dir. $n (2p - 1)^2$'ye bölün ve $\frac{p (1 - p)}{(2p - 1)^2} = \frac{e^\varepsilon}{(e^\varepsilon - 1)^2}$ eşitliğini kullanın. Son iddia için $\frac14 (e^\varepsilon - 1)^2 + e^\varepsilon = \frac14 (e^\varepsilon + 1)^2$ ve $\frac14 (e + 1)^2 < 3.46$'dır.
:::

Demek ki $\varepsilon \le 1$ ve $n (e^\varepsilon - 1)^2 \ge \frac{16}{9}$ için, her kişiden böyle bir cevap alan hiçbir yöntemin mertebesi $\frac{1}{n (e^\varepsilon - 1)^2}$'den iyi değildir ve Warner'ın yönteminin mertebesi budur (@fig:mnlb-privacy).

::: example ex:mnlb-private-survey (Mahrem bir cevabın değeri nedir?)
$\pi = \frac12$ olsun. Açık bir cevabın varyansı $\frac14$, mahrem bir cevabınki $\frac14 \big( \frac{e^\varepsilon + 1}{e^\varepsilon - 1} \big)^2$'dir. $\varepsilon = 1$ için oran $4.683$'tür. Demek ki $1000$ mahrem cevap $214$ açık cevaba, bir mahrem cevap bir açık cevabın $0.21$'ine değer. $\varepsilon = 0.1$ için oran $400.7$'dir.
:::

::: figure fig:mnlb-privacy {fig=p7-mnlb-privacy width=0.8}
Logaritmik bir eksende $\frac12$ oranı için mahremiyetin bedeli. Düz çizgili eğri, rastgeleleştirilmiş yanıttan elde edilen kestiricinin varyansının $n$ katıdır. Noktalı doğru, açık cevaplar için $\frac14$ değeridir. Kesikli eğri $\frac{4}{27 (e^\varepsilon - 1)^2}$'dir. Bu, @prop:mnlb-private-mean önermesinin, bütün oranlar üzerinden en büyük hata için verdiği alt sınırın $n$ katıdır.
:::

::: check chk:mnlb-privacy
1. Doğru bir cevabın olasılığı $p = 0.75$ ise ona hangi $\varepsilon$ karşılık gelir?
2. @eq:mnlb-privacy $\varepsilon = 0$ için ne der?
3. $\varepsilon = 1$ iken mahrem cevaplar arasındaki “evet”lerin payı $0.4$'tür. $\hat\pi$ nedir?
:::
