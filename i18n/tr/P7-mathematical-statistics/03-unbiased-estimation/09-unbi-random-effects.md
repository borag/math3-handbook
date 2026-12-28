---
title: Rastgele etkiler
source: content/P7-mathematical-statistics/03-unbiased-estimation/09-unbi-random-effects.md
source_hash: "a57a7544"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ara ürünün altı partisinin her birinden beşer boyar madde numunesi hazırlandı. Aşağıdaki verimler, bir boyama denemesiyle bulunan, gram cinsinden standart renktir (@fig:unbi-batches). Veriler Davies ve Goldsmith'in kitabındandır [@davies1972]. Biz bunları R dilinin `lme4` paketinden aldık [@bates2015].

| parti | verimler |
| --- | --- |
| $1$ | $1545, 1440, 1440, 1520, 1580$ |
| $2$ | $1540, 1555, 1490, 1560, 1495$ |
| $3$ | $1595, 1550, 1605, 1510, 1560$ |
| $4$ | $1445, 1440, 1595, 1465, 1545$ |
| $5$ | $1595, 1630, 1515, 1635, 1625$ |
| $6$ | $1520, 1455, 1450, 1480, 1445$ |

::: figure fig:unbi-batches {fig=p7-unbi-batches width=0.8}
Partilere göre verimler (noktalar) ve her partinin ortalaması (çubuklar). Kesikli çizgi bütün değerlerin ortalaması $1527.5$'tir.
:::

## Model

Altı parti, bütün partilerden bir örneklemdir, bu yüzden her partinin rastgele bir etkisi vardır.

::: definition def:unbi-random-effects (Rastgele etkiler modeli)
$k \ge 2$ ve $m \ge 2$ olsun. Dengeli, tek yönlü **rastgele etkiler modeli** (random effects model) şudur:
$$ X_{ij} = \mu + A_i + \varepsilon_{ij} , \qquad i = 1, \ldots, k , \quad j = 1, \ldots, m , $$ {#eq:unbi-random-effects}
Burada bütün $A_i$ ve $\varepsilon_{ij}$'ler bağımsızdır, $A_i$'nin dağılımı $N(0, \sigma_A^2)$, $\varepsilon_{ij}$'nin dağılımı $N(0, \sigma^2)$'dir. Parametreler $\mu \in \mathbb{R}$, $\sigma_A^2 \ge 0$ ve $\sigma^2 > 0$'dır. $\sigma_A^2$ ve $\sigma^2$ sayılarına **varyans bileşeni** (variance component) denir.
:::

$\bar X_i$, $i$ partisinin ortalaması ve $\bar X$ bütün değerlerin ortalaması olsun. P2'deki gibi
$$ S_B = m \sum_{i=1}^k (\bar X_i - \bar X)^2 , \qquad S_W = \sum_{i=1}^k \sum_{j=1}^m (X_{ij} - \bar X_i)^2 , $$
olsun; $M_B = \frac{S_B}{k - 1}$ ve $M_W = \frac{S_W}{k(m - 1)}$ de kareler ortalamaları olsun.

::: theorem thm:unbi-variance-components (Varyans bileşenlerinin en iyi kestiricileri) {lean="none: Mathlib has no complete statistics"}
@eq:unbi-random-effects modelinde $\tau^2 = \sigma^2 + m \sigma_A^2$ olsun.

1. $\bar X$, $S_B$ ve $S_W$ istatistikleri bağımsızdır. $\bar X$'in dağılımı $N(\mu, \frac{\tau^2}{km})$, $\frac{S_B}{\tau^2}$'nin dağılımı $\chi^2(k - 1)$ ve $\frac{S_W}{\sigma^2}$'nin dağılımı $\chi^2(k(m - 1))$'dir.
2. $(\bar X, S_B, S_W)$ istatistiği yeterli ve tamdır.
3. $\mu$, $\sigma^2$ ve $\sigma_A^2$'nin en iyi yansız kestiricileri sırasıyla $\bar X$, $M_W$ ve $\frac1m (M_B - M_W)$'dir.
:::

::: proof
1. $\bar\varepsilon_i$, $i$ partisindeki hataların ortalaması olsun. @thm:sdist-normal-sample gereğince $\bar\varepsilon_i$, $\sum_j (\varepsilon_{ij} - \bar\varepsilon_i)^2$ toplamından bağımsızdır ve bu toplamın $\sigma^2$'ye bölümünün dağılımı $\chi^2(m - 1)$'dir. Partiler ve etkiler bağımsızdır. Demek ki $S_W$, bütün $\bar X_i = \mu + A_i + \bar\varepsilon_i$'lerden bağımsızdır ve $\frac{S_W}{\sigma^2}$'nin dağılımı $\chi^2(k(m - 1))$'dir. $\bar X_i$'ler bağımsızdır ve dağılımları $N(\mu, \frac{\tau^2}{m})$'dir. Aynı teoremi onlara uygulayın.
2. Her partide koordinatları, birincisi $\sqrt m \, \bar X_i$ olacak biçimde döndürün. Onun dağılımı $N(\sqrt m \, \mu, \tau^2)$'dir. Öteki $m - 1$ koordinatın dağılımı $N(0, \sigma^2)$'dir ve karelerinin toplamı $\sum_j (X_{ij} - \bar X_i)^2$'dir. Hepsi bağımsızdır. $\sum_i m (\bar X_i - \mu)^2 = S_B + km (\bar X - \mu)^2$ olduğundan verinin yoğunluğu, bir sabit çarpı şudur:
$$ \frac{1}{\sigma^{k(m - 1)} \tau^k} \exp \Big( -\frac{S_W}{2 \sigma^2} - \frac{S_B + km (\bar X - \mu)^2}{2 \tau^2} \Big) . $$ {#eq:unbi-random-density}
Demek ki dağılımlar, istatistiği $(S_W, \, S_B + km \bar X^2, \, km \bar X)$ ve parametreleri $\eta = ( -\frac{1}{2 \sigma^2}, -\frac{1}{2\tau^2}, \frac{\mu}{\tau^2} )$ olan bir üstel aile oluşturur. $\mu$, $\sigma_A^2$ ve $\sigma^2$ değişirken $\eta$, $\eta_1 \le \eta_2 < 0$ ve $\eta_3 \in \mathbb{R}$ olan bütün değerleri alır. Bu küme açık $\{\eta_1 < \eta_2 < 0\}$ kümesini içerir, bu yüzden istatistik tamdır (@thm:smod-full-rank-complete). @thm:smod-factorization gereğince yeterlidir. $(\bar X, S_B, S_W)$'nin, tersi ölçülebilir olan birebir bir fonksiyonudur.
3. Madde 1 gereğince üç kestiricinin ortalamaları $\mu$, $\sigma^2$ ve $\frac1m (\tau^2 - \sigma^2) = \sigma_A^2$'dir ve varyansları sonludur. @thm:unbi-convex-loss teoremini uygulayın.
:::

Boyar madde için $M_B = 11271.5$ ve $M_W = 2451.25$'tir. $\sigma_A^2$'nin kestirimi $\frac{11271.5 - 2451.25}{5} = 1764.05$'tir. Demek ki standart sapma partiler arasında yaklaşık $42.0$ gram, bir partinin içinde yaklaşık $49.5$ gramdır.

## Bir varyansın negatif kestirimi

$\sigma_A^2$'nin en iyi yansız kestiricisi $M_B < M_W$ ise negatiftir. Madde 1 gereğince $\frac{M_B/\tau^2}{M_W/\sigma^2}$ oranının dağılımı $F(k - 1, k(m - 1))$'dir, bu yüzden şu geçerlidir:
$$ P(M_B < M_W) = P \Big( F < \frac{\sigma^2}{\tau^2} \Big) = P \Big( F < \frac{1}{1 + m \sigma_A^2/\sigma^2} \Big) . $$ {#eq:unbi-negative}
Beşer değerlik altı parti ve $\sigma_A^2 = 0.1 \sigma^2$ için bu olasılık $0.35$'tir.

*$0$ kestirimi.* $\delta = \frac1m (M_B - M_W)$ ve $\delta^+ = \max(\delta, 0)$ olsun. $\delta < 0$ ise $\sigma_A^2 \ge 0$ olduğundan $\lvert \delta^+ - \sigma_A^2 \rvert < \lvert \delta - \sigma_A^2 \rvert$ olur. Bunun olasılığı pozitiftir. Demek ki her parametre için $\delta^+$'nın hata kareler ortalaması $\delta$'nınkinden küçüktür. Artık yansız değildir, çünkü $E \, \delta^+ > E \, \delta = \sigma_A^2$'dir.

*Artıkların olabilirliği.* $(S_B, S_W)$'nin dağılımı $\mu$'ye bağlı değildir. $\sigma^2 \le \tau^2$ için olabilirliği şununla orantılıdır:
$$ \Big( \frac{1}{\tau^2} \Big)^{(k - 1)/2} e^{-S_B/(2\tau^2)} \cdot \Big( \frac{1}{\sigma^2} \Big)^{k(m - 1)/2} e^{-S_W/(2\sigma^2)} . $$ {#eq:unbi-residual-likelihood}
Birinci çarpan $\tau^2 = M_B$'ye kadar artar, sonra azalır; ikincisi $\sigma^2 = M_W$ ile aynısını yapar. $M_B \ge M_W$ ise iki maksimuma da izin vardır ve yine en iyi yansız kestirimleri elde ederiz. $M_B < M_W$ ve $\sigma^2 < \tau^2$ ise iki sayıdan birini ötekine doğru kaydırıp olabilirliği artırabiliriz. Demek ki maksimumda $\sigma^2 = \tau^2$'dir; bu, $\hat\sigma_A^2 = 0$ ve $\hat\sigma^2 = \frac{S_B + S_W}{km - 1}$ demektir. Buna kısıtlanmış en çok olabilirlik (REML) denir. `lme4` paketi, başka bir şey istenmezse bunu kullanır.

::: check chk:unbi-random-effects
1. İkişer değerlik iki parti $1, 3$ ve $4, 8$'dir. $M_B$, $M_W$'yi ve varyans bileşenlerinin kestirimlerini hesaplayın.
2. Boyar madde için $\bar X$'in standart sapmasını kestirin. Varyansı $M_W$ olan otuz bağımsız değerle karşılaştırın.
3. $\sigma_A^2 = 0$ ve $k$ büyük olsun. Negatif bir kestirimin olasılığı yaklaşık nedir?
:::
