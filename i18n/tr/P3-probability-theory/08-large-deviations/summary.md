---
title: Özet
source: content/P3-probability-theory/08-large-deviations/summary.md
source_hash: "1598567b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Hilesiz bir madenî paranın $n$ atışta en az $xn$ kez tura gelme olasılığı, $x > \frac12$ için $e^{-nI(x)}$ gibi azalır; burada $I(x) = x \log(2x) + (1 - x)\log(2(1 - x))$ (@eq:ldev-coin-bounds). Normal yaklaşım, ortalamadan uzakta üssü yanlış bulur (@pit:ldev-clt-tails).
- Kümülant üreten fonksiyon $\Lambda(\theta) = \log \mathbb{E}[e^{\theta X}]$ dışbükeydir (@def:ldev-cumulant, @prop:ldev-convex). Legendre dönüşümü $I(x) = \sup_\theta (\theta x - \Lambda(\theta))$ oran fonksiyonudur (@def:ldev-rate). Bu fonksiyon dışbükeydir, alttan yarı süreklidir ve yalnızca ortalamada $0$ değerini alır (@prop:ldev-rate-properties). @prop:ldev-rate-table bu fonksiyonu Bernoulli, Poisson, normal ve üstel dağılımlar için verir, @alg:ldev-rate ise onu hesaplar.
- Cramér üst sınırı (@thm:ldev-upper): $x \ge m$ için her $n$ değerinde $\mathbb{P}(S_n \ge nx) \le e^{-nI(x)}$. Hoeffding eşitsizliği, daha küçük bir oranla (@eq:ldev-hoeffding-rate) aynı sınırdır.
- Eğilmiş dağılım $\mu_\theta(dy) = e^{\theta y - \Lambda(\theta)} \mu(dy)$ için ortalama $\Lambda'(\theta)$, varyans $\Lambda''(\theta)$'dır (@def:ldev-tilted, @prop:ldev-tilted-mean). Eğilmiş dağılım seyrek bir olayı tipik hâle getirir; $e^{-\theta S_n + n\Lambda(\theta)}$ ağırlığı da bu değişimi düzeltir.
- Cramér teoremi (@thm:ldev-cramer): $S_n/n$ dağılımları $I$ oranıyla büyük sapmalar ilkesini sağlar (@def:ldev-ldp) ve $\frac1n \log \mathbb{P}(S_n \ge nx) \to -I(x)$ olur. Alt sınır için ortalama $x$ olacak şekilde eğme yapılır ve zayıf yasa uygulanır.
- Göreli entropi $H(\nu \mid \mu) = \sum_a \nu_a \log(\nu_a/\mu_a)$ en az $0$'dır ve eşitlik yalnızca $\nu = \mu$ için sağlanır (@def:ldev-relative-entropy, @prop:ldev-gibbs). Tipler yöntemi, her ampirik dağılımın olasılığını $(n + 1)^k$ çarpanı farkıyla $e^{-nH(\nu \mid \mu)}$ ile sınırlar (@prop:ldev-types-count).
- Sanov teoremi (@thm:ldev-sanov): sonlu bir alfabedeki ampirik dağılım, $H(\cdot \mid \mu)$ oranıyla büyük sapmalar ilkesini sağlar. Daraltma ilkesine göre Cramér oranı, ortalaması $x$ olan dağılımların en küçük göreli entropisidir ve bu değere eğilmiş dağılımda ulaşılır (@thm:ldev-contraction).
- Seyrek bir olasılığın eğilmiş kestiriminin göreli varyansı en çok $e^{-nI(x)}/p - 1$ olur; para için bu değer en çok $n + 1$ gibi büyür (@prop:ldev-importance, @alg:ldev-tilted). Lundberg eşitsizliği, iflas olasılığını $e^{-Ru}$ ile sınırlar (@prop:ldev-lundberg). Chernoff bilgisi (@eq:ldev-chernoff-information), iki dağılım arasındaki olabilirlik oranı testinin hata üssüdür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Lambda(\theta)$ | kümülant üreten fonksiyon $\log \mathbb{E}[e^{\theta X}]$ | @sec:ldev-legendre |
| $D_\Lambda$ | $\Lambda(\theta) < \infty$ olan $\theta$ değerlerinin kümesi | @sec:ldev-legendre |
| $I(x)$ | oran fonksiyonu, $\Lambda$'nın Legendre dönüşümü | @sec:ldev-rare |
| $\mu_\theta$, $\mathbb{P}_\theta$ | eğilmiş dağılım ve eğilmiş olasılık | @sec:ldev-tilting |
| $W$ | $e^{-\theta S_n + n\Lambda(\theta)}$ ağırlığı | @sec:ldev-tilting |
| $r$ | $X_1$'in esas infimumu | @sec:ldev-cramer |
| $s$ | $X_1$'in esas supremumu | @sec:ldev-cramer |
| $H(\nu \mid \mu)$ | $\nu$'nün $\mu$'ye göre göreli entropisi | @sec:ldev-sanov |
| $h(\nu)$ | $-\sum_a \nu_a \log \nu_a$ entropisi | @sec:ldev-sanov |
| $L_n$, $T_n(\nu)$ | ampirik dağılım ve $\nu$'nün tip sınıfı | @sec:ldev-sanov |
| $\Delta$ | sonlu bir alfabedeki dağılımların simpleksi | @sec:ldev-sanov |
| $\psi(u)$, $R$ | iflas olasılığı ve Lundberg üssü | @sec:ldev-uses |
| $C$ | iki dağılımın Chernoff bilgisi | @sec:ldev-uses |
