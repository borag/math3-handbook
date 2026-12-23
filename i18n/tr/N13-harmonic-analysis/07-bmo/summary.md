---
title: "Özet"
source: content/N13-harmonic-analysis/07-bmo/summary.md
source_hash: "5f966997"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir fonksiyonun bütün küpler üzerindeki ortalama salınımlarının ortak bir sınırı varsa o fonksiyonda sınırlı ortalama salınım vardır (@def:hbm-bmo). $\log |x|$ buna örnektir.
- Ortalamanın yerine, en çok bir $2$ çarpanı farkıyla, herhangi bir sabit konabilir (@prop:hbm-equivalent). $2^j Q$ üzerindeki ortalamanın $Q$ üzerindeki ortalamadan farkı en çok $2^n j \lVert f \rVert_{\mathrm{BMO}}$'dur.
- Bir küpün $|f - f_Q| > \alpha$ olan parçası $\alpha$'ya göre üstel olarak azalır (@thm:hbm-john-nirenberg). Demek ki bütün $p < \infty$ üsleri denk yarı normlar verir (@cor:hbm-lp-norms).
- $Tf$'yi bir sabit farkıyla tanımladığımızda, bir Calderón-Zygmund operatörü $L^\infty$'u BMO'ya götürür (@thm:hbm-singular).
- $1 < p < \infty$ ise ve $f$, $1 \le p_0 \le p$ olan bir $L^{p_0}$'daysa $\lVert f \rVert_p \le C \lVert f^\# \rVert_p$'dir (@thm:hbm-fefferman-stein). Demek ki $L^2$ üzerindeki ve $L^\infty$'dan BMO'ya sınırlar, $2 < p < \infty$ için $L^p$ üzerinde sınırlar verir (@thm:hbm-interpolation).
- $1 < p < \infty$ olsun. Yarı uzay üzerindeki bir ölçü, ancak ve ancak bir Carleson ölçüsüyse bütün Poisson genişlemeleri için $\int |u|^p \, d\mu \le C \lVert f \rVert_p^p$'yi sağlar (@thm:hbm-carleson). $b \in \mathrm{BMO}$ için $|\nabla u|^2 \, t \, dx \, dt$ ölçüsü böyledir (@thm:hbm-bmo-carleson).
- $b \in \mathrm{BMO}$ için $\Pi_b$ paraçarpımı $L^2$ üzerinde sınırlıdır (@thm:hbm-paraproduct). $bf$ çarpımı $\Pi_b f + \Pi_f b + R(b, f)$'dir (@prop:hbm-product).
- $1 < p < \infty$ ve $b \in \mathrm{BMO}$ için $[b, T]$ komütatörü $L^p$ üzerinde sınırlıdır (@thm:hbm-commutator); $T = H$ için $L^2$ üzerinde yalnızca o zaman sınırlıdır (@prop:hbm-commutator-converse). $b \in \mathrm{VMO}$ için kompakttır (@cor:hbm-compact).
- @alg:hbm-seminorm bir tablonun dyadik yarı normunu, @alg:hbm-paraproduct bir çarpımın üç parçasını hesaplar.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\mathrm{BMO}$ | sınırlı ortalama salınımlı fonksiyonların uzayı | @sec:hbm-space |
| $\lVert f \rVert_{\mathrm{BMO}}$ | $f$'nin küpler üzerindeki en büyük ortalama salınımı | @sec:hbm-space |
| $\lVert f \rVert_{\mathrm{BMO}_d}$ | aynısı, dyadik küpler üzerinde | @sec:hbm-space |
| $\mathcal{D}(Q)$ | bir $Q$ küpünün dyadik küplerinin ailesi | @sec:hbm-john-nirenberg |
| $Q^*$ | $2 \sqrt n \, Q$ küpü | @sec:hbm-singular |
| $f^\#$ | keskin maksimal fonksiyon | @sec:hbm-sharp |
| $\mathcal{T}(B)$ | $B$ üzerindeki çadır | @sec:hbm-carleson |
| $NF$ | $F$'nin teğetsel olmayan maksimal fonksiyonu | @sec:hbm-carleson |
| $\Pi_b f$ | paraçarpım | @sec:hbm-paraproduct |
| $R(b, f)$ | bir çarpımın köşegen parçası | @sec:hbm-paraproduct |
| $[b, T]$ | bir fonksiyon ile bir operatörün komütatörü | @sec:hbm-commutator |
| $\mathrm{VMO}$ | $C_c^\infty$'un BMO'daki kapanışı | @sec:hbm-commutator |
