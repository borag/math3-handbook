---
title: Özet
source: content/P3-probability-theory/10-martingales/summary.md
source_hash: "f244abd4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bahislere ya da durma zamanına konan hiçbir kural, bir şey sınırsız olmadıkça adil bir oyunu avantajlı yapmaz. İki katına çıkarma stratejisi hemen hemen kesin olarak $1$ kazanır, ama yalnızca sınırsız bahislerle.
- Martingal, $\mathbb{E}[X_{n+1} \mid \mathcal{F}_n] = X_n$ koşulunu sağlayan, uyarlanmış ve integrallenebilir bir süreçtir (@def:mart-martingale). Toplamlar, karelerden varyansın çıkarılmasıyla elde edilen süreçler, ortalaması $1$ olan çarpanların çarpımları ve tek bir değişkenin koşullu beklenen değerleri martingal verir (@prop:mart-examples). Dışbükey fonksiyonlar alt martingal verir (@prop:mart-convex).
- Öngörülebilir bir süreçle yapılan dönüşüm bir martingaldir (@thm:mart-transform), durdurulmuş bir martingal de öyledir (@prop:mart-stopped).
- İsteğe bağlı durdurma, sınırlı durma zamanlarında ortalamayı korur. Sınırsız durma zamanlarında da, artımlar sınırlıyken $\mathbb{E}[\tau] < \infty$ ise ya da hemen hemen kesin olarak $\tau < \infty$ ise ve durdurulmuş süreç sınırlıysa ortalamayı korur (@thm:mart-optional-stopping). Bu teorem, kumarbazın iflas olasılıklarını ve sürelerini (@prop:mart-gambler-ruin) ve bir kelimenin bekleme süresi olan $\sum_j m^j$ değerini verir (@prop:mart-abracadabra).
- Wald özdeşlikleri $\mathbb{E}[S_\tau] = \mathbb{E}[\xi_1] \mathbb{E}[\tau]$ ve $\mathbb{E}[S_\tau^2] = \sigma^2 \mathbb{E}[\tau]$ eşitliklerini (@thm:mart-wald) ve ortalama çıkış zamanları için sınırları verir (@prop:mart-exit-time).
- Uyarlanmış ve integrallenebilir her süreç, $X_0$ ile bir martingalin ve öngörülebilir bir sürecin toplamıdır (@thm:mart-doob-decomposition). Doob maksimal eşitsizliği (@thm:mart-doob-maximal) ve $L^p$ eşitsizliği (@thm:mart-doob-lp) maksimumu son noktayla sınırlar.
- Artımları $c_k$ ile sınırlı bir martingalin kuyrukları Gauss tipindedir: $e^{-s^2/(2 \sum c_k^2)}$. Farkları sınırlı olan, bağımsız değişkenlerin her fonksiyonu için de aynısı geçerlidir (@prop:mart-azuma).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(\mathcal{F}_n)$ | bir filtrasyon | @sec:mart-martingales |
| $\mathcal{F}_\tau$ | $\tau$ durma zamanındaki geçmişin σ-cebiri | @sec:mart-stopping |
| $(H \cdot X)_n$ | $X$'in $H$ ile martingal dönüşümü | @sec:mart-transforms |
| $\tau \wedge n$, $\tau \vee \sigma$ | minimum ve maksimum | @sec:mart-stopping |
| $X_\tau$ | $X$'in $\tau$ durma zamanındaki değeri | @sec:mart-stopping |
| $X^\tau$ | $\tau$ anında durdurulmuş $X$ süreci, $X^\tau_n = X_{\tau \wedge n}$ | @sec:mart-stopping |
| $\rho$ | kumarbazın iflasındaki $q/p$ oranı | @sec:mart-optional-stopping |
| $r_i$, $k_i$ | $i$'den başlayan iflas olasılığı ve ortalama süre | @sec:mart-optional-stopping |
| $A_n$ | Doob ayrışımındaki dengeleyici | @sec:mart-doob |
| $\langle M \rangle_n$ | öngörülebilir karesel değişim | @sec:mart-doob |
| $\bar X_n$ | o ana kadarki maksimum $\max_{k \le n} X_k$ | @sec:mart-doob |
