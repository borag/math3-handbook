---
title: "Sürüklenme ile momentler"
source: content/P4-stochastic-processes/03-harmonic-drift/07-drift-comparison.md
source_hash: "d381bd39"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pozitif kalıcılık, $\rho < 1$ için kuyruğun bir $\pi$ durağan dağılımı olduğunu söyler. $\pi$ altında sıra ortalama ne kadar uzundur? $\varepsilon$ sabiti yerine bir $g$ fonksiyonu olan bir sürüklenme koşulu böyle soruları yanıtlar.

::: theorem thm:drift-comparison (Karşılaştırma teoremi) {lean="none: the proof needs the Cesàro limits from the ergodic theorem for Markov chains, which is not in Lean yet"}
$P$ indirgenemez ve pozitif kalıcı, durağan dağılımı $\pi$ olsun. $V, g, s : S \to [0, \infty)$ olsun, $s$ sınırlı olsun ve şunu varsayın:
$$ PV \le V - g + s \quad \text{şurada: } S . $$ {#eq:drift-comparison}
O zaman $\pi(g) \le \pi(s)$'dir. Özel olarak, bir $F \subseteq S$ kümesi ve bir $b \ge 0$ sayısı için $PV \le V - g + b \mathbf{1}_F$ ise $\pi(g) \le b \, \pi(F)$'dir.
:::

::: proof
Plan: eşitsizliği yol boyunca toplayın, zamana bölün ve zamanı büyütün.

@eq:drift-comparison eşitsizliğine $P^k$ uygularız ve $P^{k+1} V + P^k g \le P^k V + P^k s$ buluruz. Tümevarımla bu fonksiyonların hepsi sonludur. $k < n$ üzerinden toplarız ve $P^n V \ge 0$'ı atarız:
$$ \sum_{k=0}^{n-1} P^k g(x) \le V(x) + \sum_{k=0}^{n-1} P^k s(x) . $$ {#eq:drift-summed}
$x$'i ve bir $M$ sayısını sabitleyin ve $n$'ye bölün. @thm:cmc-ergodic gereğince sınırlı $g \wedge M$ ve $s$ fonksiyonlarının zaman ortalamaları hemen hemen kesin olarak $\pi(g \wedge M)$'ye ve $\pi(s)$'ye yakınsar. Baskın yakınsaklık gereğince aynısı onların $\mathbb{P}_x$ altındaki ortalamaları için de geçerlidir. $V(x)/n \to 0$ olduğundan $\pi(g \wedge M) \le \pi(s)$'dir. $M \to \infty$ alın.
:::

@eq:drift-comparison eşitsizliğini $\pi$'ye göre toplamak ve $\pi(PV) = \pi(V)$'yi sadeleştirmek daha kısa görünür. Buna yalnızca $\pi(V) < \infty$ ise izin vardır. Bu bilindiğinde ve @eq:drift-comparison bir eşitlik olduğunda kısa yol $\pi(g) = \pi(s)$ verir.

::: example ex:drift-mean-queue (Sıranın ortalama uzunluğu)
@eq:drift-queue kuyruğunda $\rho < 1$ olsun ve $V(x) = x^2$ olsun. Ortalaması $\rho$ olan bir $A$ Poisson değişkeni için $\mathbb{E}[A^2] = \rho + \rho^2$ ve $\mathbb{E}[(A - 1)^2] = 1 - \rho + \rho^2$'dir. Dolayısıyla
$$ PV(x) - V(x) = -2 (1 - \rho) x + 1 - \rho + \rho^2 \ (x \ge 1) , \qquad PV(0) - V(0) = \rho + \rho^2 . $$ {#eq:drift-queue-square}
Bu, $g(x) = 2(1 - \rho) x$ ile ve $s(0) = \rho + \rho^2$, $x \ge 1$ için $s(x) = 1 - \rho + \rho^2$ olan sınırlı $s$ fonksiyonuyla @eq:drift-comparison koşuludur. @eq:drift-queue-empty gereğince $\pi(0) = 1 - \rho$'dur. Demek ki
$$ \pi(s) = (1 - \rho)(\rho + \rho^2) + \rho (1 - \rho + \rho^2) = \rho (2 - \rho) , \qquad \sum_x x \, \pi(x) \le \frac{\rho (2 - \rho)}{2 (1 - \rho)} . $$ {#eq:drift-mean-queue}
Sınır $\rho = 0.8$ için $2.4$, $\rho = 0.9$ için $4.95$, $\rho = 0.99$ için yaklaşık $50$'dir. @exr:drift-general-arrivals, sınırın, varışların başka dağılımları için de, kesin ortalama olduğunu gösterir. Varışların varyansı, ortalama boşalma zamanında hiçbir rol oynamadığı hâlde, buraya girer.
:::

## Geometrik sürüklenme

Kuyruk için $V(x) = x$'in sürüklenmesi bir sabittir. $z > 1$ olmak üzere $V(x) = z^x$ için ise $V$'nin kendisinin bir katıdır: $x \ge 1$ için
$$ PV(x) = \lambda V(x) , \qquad \lambda = \mathbb{E}\big[z^{A - 1}\big] = \frac{e^{\rho (z - 1)}}{z} . $$ {#eq:drift-queue-geometric}
Bu, $z = 1/\rho$'da en küçüktür; orada $\lambda = \rho \, e^{1 - \rho}$'dur. $u \ne 0$ için $e^u > 1 + u$ olduğundan $e^{\rho - 1} > \rho$'dur ve dolayısıyla $\rho < 1$ için $\lambda < 1$'dir. $\rho = 0.8$ için yaklaşık $0.977$'dir.

$V \ge 1$ fonksiyonu, $0 < \lambda < 1$ ile, bir $F$ kümesinin dışında $PV \le \lambda V$ koşulunu sağlasın. O zaman @lem:drift-supermartingale lemmasının ispatı gereğince $\lambda^{-(n \wedge \tau_F)} V(X_{n \wedge \tau_F})$ negatif olmayan bir üst martingaldir. Ortalaması en çok $V(x)$'tir ve $V \ge 1$'dir. Fatou lemmasıyla $n \to \infty$ alın:
$$ \mathbb{E}_x\big[\lambda^{-\tau_F}\big] \le V(x) , \qquad \text{dolayısıyla} \quad \mathbb{P}_x(\tau_F \ge n) \le V(x) \lambda^n . $$ {#eq:drift-exponential-moment}
Demek ki $F$'ye ulaşma zamanının kuyruk olasılıkları üsteldir. Sürüklenme bu türden ise zincir durağan dağılımına da geometrik bir hızla yakınsar.

::: proposition prop:drift-geometric (Geometrik sürüklenme, ispatsız) {lean="none: the geometric ergodic theorem is not in Mathlib"}
$P$ indirgenemez ve aperiyodik olsun. $F$ sonlu, $V : S \to [1, \infty)$, $0 < \lambda < 1$ ve $b < \infty$ olsun ve şu sağlansın:
$$ PV \le \lambda V + b \mathbf{1}_F \quad \text{şurada: } S . $$ {#eq:drift-geometric}
O zaman $P$ pozitif kalıcıdır ve şu koşulu sağlayan $C < \infty$ ve $r < 1$ sabitleri vardır:
$$ \sum_{y \in S} |P^n(x, y) - \pi(y)| \, V(y) \le C \, V(x) \, r^n \quad \text{şu değerlerin hepsi için: } x \in S , \ n \ge 0 . $$ {#eq:drift-geometric-rate}
:::

Birinci iddia, $\varepsilon = 1 - \lambda$ ile @thm:drift-foster teoreminden çıkar: $V \ge 1$ olduğundan $F$ dışında $PV \le V - (1 - \lambda) V \le V - \varepsilon$'dur. @eq:drift-geometric-rate hızının bir ispatı, zincirin, ikisi de $F$'de iken buluşabilen iki kopyasını bağlaşıma sokar. Onu burada ispatlamıyoruz. Meyn ve Tweedie böyle bir teoremi genel durum uzayları için ispatlar [@meyn2009, Teorem 15.0.1]. $\rho < 1$ olan kuyruk aperiyodiktir, çünkü $P(0, 0) = e^{-\rho} > 0$'dır; dolayısıyla dağılımı $\pi$'ye geometrik bir hızla yakınsar.

::: check chk:drift-comparison
1. @thm:drift-comparison teoremini $V(x) = x$ ve $g = (1 - \rho) \mathbf{1}_{\{x \ge 1\}}$ ile kuyruğa uygulayın. $\pi(0)$ hakkında ne söyler?
2. $\rho = 0.5$ için @eq:drift-mean-queue ile verilen sınırı bulun.
3. $\rho = 0.8$ ve $10$ müşterilik bir sıra için, sıranın ilk $300$ adımın hiçbir anında boş olmamış olması olasılığını sınırlamak üzere @eq:drift-exponential-moment kullanın.
:::
