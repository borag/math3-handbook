---
title: "Özet"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/summary.md
source_hash: "979a2a68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\zeta(s) = X(s) \zeta(1 - s)$'dir. [[critical-strip|Kritik şeridin]] dışındaki sıfırlar $-2, -4, \dots$'tür, ötekiler gerçek eksene ve kritik doğruya göre simetriktir (@prop:anzf-zeros).
- Sönümlü bir $C^2$ fonksiyonu için $\sum f(n + x) = \sum \hat f(n) e(nx)$'tir (@thm:anzf-poisson). Bu, $\theta(\frac1t) = \sqrt t \, \theta(t)$'yi, bir ötelemeyle de, verir (@cor:anzf-theta-shift).
- $\zeta(s)$; $N$ kuvvetin, Bernoulli sayılı birkaç terimin ve sınırı açıkça verilmiş bir hatanın toplamıdır (@thm:anzf-zeta-em). $|t| \le 2x$ için $n \le x$ üzerinden toplam ve bir terim daha onu $O(x^{-\sigma})$ hatasıyla verir (@lem:anzf-approximation).
- $|\arg z| \le \pi - \delta$ sektöründe $\log\Gamma(z) = (z - \frac12) \log z - z + \frac12 \log 2\pi + O_\delta(\frac{1}{|z|})$'dir (@thm:anzf-stirling). Demek ki $|X(s)|$'nin büyüklüğü $(\frac{|t|}{2\pi})^{1/2 - \sigma}$'dır (@prop:anzf-factor-size).
- Bir şeritte ölçülü büyüyen bir fonksiyon, kenarlardaki sınırıyla sınırlanır (@thm:anzf-phragmen-lindelof). Demek ki $\zeta(\frac12 + it) = O_\varepsilon(|t|^{1/4 + \varepsilon})$'dur (@thm:anzf-convexity).
- $\sigma = 1$ yakınında $\zeta$, $O(\log|t|)$'dir ve $\zeta'$, $O(\log^2|t|)$'dir (@prop:anzf-near-one).
- $\xi(s) = \frac12 e^{Bs} \prod_\rho (1 - \frac s\rho) e^{s/\rho}$'dur ve sonsuz sayıda aşikâr olmayan sıfır vardır (@thm:anzf-product, @cor:anzf-infinitely-many).
- $\frac{\zeta'}{\zeta}$, sıfırlar üzerinden bir toplam ile basit terimlerin toplamıdır; $B = \frac12 \log 4\pi - 1 - \frac\gamma2$'dir (@cor:anzf-log-derivative).
- $\sigma > \frac12$ için $|\zeta(\sigma + it)|^2$'nin ortalaması $\zeta(2\sigma)$'dır (@thm:anzf-mean-square).
- $\zeta'(0) = -\frac12 \log 2\pi$'dir ve $|\gamma_\rho| \le 14$ olan aşikâr olmayan sıfır yoktur (@prop:anzf-no-low-zero).

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $X(s)$ | $\zeta(s) = X(s) \zeta(1 - s)$'deki çarpan | 2.1 |
| $\rho = \beta_\rho + i\gamma_\rho$ | aşikâr olmayan bir sıfır | 2.1 |
| $\hat f(\xi)$ | $\int f(x) e(-\xi x) \, dx$ | 2.2 |
| $\tilde B_k(x)$ | periyodik Bernoulli fonksiyonu | 2.3 |
| $T_k(s, N)$ | Euler-Maclaurin formülünün terimi | 2.3 |
| $\log\Gamma(z)$ | $z > 0$ için gerçek olan logaritma | 2.4 |
| $\xi(s)$ | Riemann ksi fonksiyonu | 2.6 |
| $B$ | çarpımdaki sabit, $-0.0230957\ldots$ | 2.6 |
| $Z(t)$ | Hardy fonksiyonu | 2.8 |
| $\vartheta(t)$ | Hardy fonksiyonunun açısı | 2.8 |
