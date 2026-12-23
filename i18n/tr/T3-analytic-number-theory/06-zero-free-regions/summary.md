---
title: "Özet"
source: content/T3-analytic-number-theory/06-zero-free-regions/summary.md
source_hash: "5082fe6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $\beta + i\gamma$ sıfırı, göreli büyüklüğü $\frac{x^{\beta - 1}}{|\rho|}$ olan bir dalga oluşturur. Sıfırsız bir $\sigma \ge 1 - \frac{c}{\log|t|}$ bölgesi, $e^{-\sqrt{c \log x}}$ biçiminde hatalara götürür.
- Bir çember üzerinde $\operatorname{Re} f$ için bir üst sınır, içeride $f$ ve $f'$'yi sınırlar (@lem:anzr-borel-caratheodory). Demek ki $f$ için bir sınır, $\frac{f'}{f}$'yi küçük bir hatayla yakın sıfırlar üzerinden bir toplam olarak verir (@lem:anzr-local).
- $\zeta(s)$'nin $\sigma \ge 1 - \frac{c}{\log(|t| + 2)}$ olan sıfırı yoktur (@thm:anzr-zeta). Bu bölgenin iç yarısında $\frac{\zeta'}{\zeta}$ ve $\frac1\zeta$, $|t| \ge 2$ için $O(\log|t|)$'dir (@prop:anzr-bounds).
- $q$ modülündeki L-fonksiyonlarının hepsinin birlikte $\sigma \ge 1 - \frac{c}{\mathcal{L}}$ olan en çok bir sıfırı vardır. Bu sıfır gerçektir ve basittir, karakteri de gerçektir (@thm:anzr-characters). Ona [[exceptional-zero|istisnai sıfır]] denir.
- Farklı gerçek ilkel karakterlere ait iki gerçek sıfırdan en çok biri $1$'e yakındır (@thm:anzr-landau). Demek ki $Q$'ya kadar bütün modüller için en çok bir kötü ilkel karakter vardır (@thm:anzr-page).
- Bir istisnai sıfır için, etkin bir sabitle, $\beta_1 \le 1 - \frac{c_1}{\sqrt q \log^3 q}$'dur (@prop:anzr-effective).
- $\sigma \ge 1 - \theta$ için bir $|\zeta| \le e^\varphi$ sınırı, genişliği $\frac{c \theta}{\varphi}$ olan bir bölge verir (@thm:anzr-general-region).
- $\zeta'$ için bir sınırla, $\zeta$'nın sonlu sayıda değeri bir dikdörtgendeki sıfırları sayar (@alg:anzr-certificate). Aynı yolla $[\frac12, 1]$ üzerinde $L(\sigma, \chi_D) > 0$ olduğu gösterilir (@alg:anzr-real-zeros).

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $\rho = \beta + i\gamma$ | $\zeta(s)$'nin veya $L(s, \chi)$'nin bir sıfırı | 6.1 |
| $s_0$ | yerel formüldeki diskin merkezi | 6.2 |
| $R$ | bu diskin yarıçapı | 6.2 |
| $M$ | yerel formülde $\log\lvert f(s)/f(s_0) \rvert$ için sınır | 6.2 |
| $\delta$ | $\sigma - 1$, yani $\sigma = 1$ doğrusuna uzaklık | 6.3 |
| $\mathcal{L}$ | $\log(q (\lvert t \rvert + 2))$ | 6.5 |
| $C_1$ | L-fonksiyonları için yerel formülün sabiti | 6.5 |
| $c$ | sıfırsız bölgenin sabiti | 6.5 |
| $\beta_1$ | istisnai sıfır | 6.5 |
| $\theta(t)$ | $\zeta$ için sınırı olan bir şeridin genişliği | 6.8 |
| $\varphi(t)$ | bu sınırın logaritması | 6.8 |
| $S(x)$ | $\chi(n)$'nin $n \le x$ üzerinden toplamı | 6.9 |
