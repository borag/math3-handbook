---
title: Özet
source: content/P7-mathematical-statistics/03-unbiased-estimation/summary.md
source_hash: "77308665"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yansız bir kestirici ancak ve ancak sıfırın $\theta_0$ noktasında sonlu varyanslı her kestiricisiyle o noktada korelasyonsuzsa $\theta_0$ noktasında en iyidir (@thm:unbi-zero-covariance). Tam ve yeterli bir istatistiğin yansız bir fonksiyonu her dışbükey kayıp için en iyidir (@thm:unbi-convex-loss).
- $(-2)^X$ gibi, işe yaramaz olabilir (@ex:unbi-useless).
- Bilgi koşulları altında (@def:unbi-regular) türevler integralin içine girer (@lem:unbi-interchange). Bir istatistik, skorun ortalama koşullu kovaryansını kaybeder (@thm:unbi-information-loss).
- $T$'nin kovaryans matrisi en az $\dot\psi I^{-1} \dot\psi^{\mathsf T}$'dir (@thm:unbi-cramer-rao). Bilinmeyen bir rahatsız edici parametre bilgiyi $I_{11 \cdot 2}$'ye düşürür (@prop:unbi-nuisance).
- İki dağılım, türev kullanmayan bir sınır verir (@thm:unbi-hcr).
- Bir önselle bütün kestiriciler için bir sınır (@thm:unbi-van-trees) ve büyük $n$ için yerel bir sınır vardır (@cor:unbi-local).
- Yalnızca bir yoğunluk varsayılıyorsa U-istatistikleri en iyi yansızdır (@thm:unbi-u-best). Büyük $n$ için varyansları yaklaşık $r^2 \zeta_1/n$'dir (@thm:unbi-u-variance).
- Dengeli rastgele etkiler modelinde varyans bileşenlerinin olağan kestiricileri en iyi yansızdır (@thm:unbi-variance-components), ama biri negatif olabilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $s_\theta$, $I(\theta)$ | skor ve bilgi matrisi | @sec:unbi-information |
| $I_T(\theta)$ | $T$ istatistiğindeki bilgi | @sec:unbi-information |
| $\tilde s_1$, $I_{11 \cdot 2}$ | etkin skor ve etkin bilgi | @sec:unbi-cramer-rao |
| $J(w)$ | önsel yoğunluk $w$'deki bilgi | @sec:unbi-van-trees |
| $U_n$, $\zeta_c$ | U-istatistiği, $c$ değişkeni bilinen çekirdeğin varyansı | @sec:unbi-u-statistics |
| $\sigma_A^2$ | parti etkilerinin varyansı | @sec:unbi-random-effects |
