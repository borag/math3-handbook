---
title: "Özet"
source: content/N13-harmonic-analysis/01-maximal-function/summary.md
source_hash: "221fd701"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Ortalaması $\alpha$'nın üstünde olan en büyük dyadik küpler ayrıktır. Bu, her Radon ölçüsü için, $1$ sabitiyle zayıf sınırı ve $p'$ sabitiyle $L^p$ sınırını verir (@thm:hmx-dyadic).
- Dağılım fonksiyonu, $|f|$'nin her kuvvetinin integralini verir (@eq:hmx-power). Zayıf $L^p$, $d_f(\alpha) \le C \alpha^{-p}$ ile tanımlanır (@def:hmx-weak-lp) ve ölçüsü sonlu olan kümeler üzerinde $q < p$ için $L^q$'nun içindedir (@prop:hmx-kolmogorov).
- Merkezli küpler üzerindeki ortalamaların $4^n \alpha$'nın üstünde olduğu küme, durma küplerinin iki katlarının içindedir (@prop:hmx-compare). $2^n$ kaydırılmış ızgarayla her noktada bir sınır vardır (@lem:hmx-shifted-grids).
- Doğru üzerinde, tek yanlı ortalamalar için zayıf sınır bir eşitliktir (@lem:hmx-rising-sun). Demek ki bütün aralıklar için $2$ sabiti yeter.
- Besicovitch teoremi (@thm:hmx-besicovitch) gereğince, her Radon ölçüsünün merkezli maksimal fonksiyonunun alışılmış sınırları vardır (@thm:hmx-radon) ve bir Radon ölçüsünün başka birine göre türevini alabiliriz (@cor:hmx-differentiation).
- Bir $B$ yuvarının dışında $f = 0$ için $Mf$, ancak ve ancak $|f| \log^+ |f|$ integrallenebilir ise $B$ üzerinde integrallenebilirdir (@thm:hmx-llogl).
- Solda $w$ ve sağda $Mw$ ile $M$, her $w$ ağırlığı için sınırlıdır (@thm:hmx-weighted).
- Eksenlere paralel dikdörtgenler üzerindeki ortalamalar $p > 1$ için $L^p$ üzerinde sınırlıdır (@thm:hmx-strong); $p = 1$'de zayıf sınır yoktur. Düzlemde bütün yönlerdeki dikdörtgenler için $p \le 2$ iken hiçbir sınır yoktur (@prop:hmx-all-directions).
- $k$'nin bir $\psi$ radyal majorantı için, $k_t$ ile bir evrişim en çok $\lVert \psi \rVert_1 Mf$'dir (@thm:hmx-majorant). $f \in L^p$'nin Poisson genişlemesinin her Lebesgue noktasında teğetsel olmayan limiti $f(x)$'tir (@thm:hmx-fatou).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $Mf$ | $f$'nin Hardy-Littlewood maksimal fonksiyonu | @sec:hmx-opening |
| $\widetilde{M}f$ | $f$'nin merkezsiz maksimal fonksiyonu | @sec:hmx-opening |
| $\mathcal{D}$ | bütün dyadik küplerin kümesi | @sec:hmx-dyadic |
| $M_d f$, $M_d^\mu f$ | Lebesgue ölçüsü ve bir $\mu$ ölçüsü için dyadik maksimal fonksiyon | @sec:hmx-dyadic |
| $d_f$ | $f$'nin dağılım fonksiyonu | @sec:hmx-weak-spaces |
| $L^{p,\infty}$ | zayıf $L^p$ uzayı | @sec:hmx-weak-spaces |
| $M_c f$ | merkezli küpler üzerindeki maksimal fonksiyon | @sec:hmx-comparison |
| $M_+ f$, $M_- f$ | doğru üzerindeki tek yanlı maksimal fonksiyonlar | @sec:hmx-comparison |
| $M_\mu f$ | bir $\mu$ ölçüsü için merkezli maksimal fonksiyon | @sec:hmx-besicovitch |
| $M_s f$ | güçlü maksimal fonksiyon | @sec:hmx-strong |
| $P_t$ | yarı uzayın Poisson çekirdeği | @sec:hmx-kernels |
