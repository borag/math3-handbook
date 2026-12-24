---
title: "Özet"
source: content/N13-harmonic-analysis/12-kakeya/summary.md
source_hash: "1d3a1fbd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Besicovitch kümesinin ölçüsü $0$'dır ve küme her yönde bir birim doğru parçası içerir (@def:hkk-besicovitch-set). $\mathbb{R}^2$'de bunların kompakt olanları (@thm:hkk-besicovitch), $\mathbb{R}^n$'de de onların küplerle çarpımları vardır.
- Perron'un ağacı bir üçgenin $2^k$ ince parçasını üst üste kaydırır. Alanı, üçgenin alanının en çok $\alpha^{2k} + 2(1 - \alpha)$ katıdır (@thm:hkk-perron) ve parçaların köşelerine göre yansımaları ayrıktır (@lem:hkk-reach).
- Bir iğne, her $\varepsilon > 0$ için, alanı $\varepsilon$'dan küçük olan bir kümede dönebilir (@thm:hkk-needle), ama ölçüsü $0$ olan bir kümede dönemez.
- Bütün yönlerdeki dikdörtgenler üzerindeki maksimal fonksiyon $p < \infty$ için $L^p$ üzerinde sınırsızdır (@thm:hkk-rectangles).
- Düzlemde Kakeya maksimal fonksiyonunun $L^2$ üzerindeki normu, $\delta \le \frac12$ için, en çok $C (\log \frac1\delta)^{1/2}$'dir (@thm:hkk-cordoba). Demek ki her yönde bir birim doğru parçası içeren düzlem kümelerinin boyutu $2$'dir (@thm:hkk-davies).
- $n \ge 2$ olmak üzere $\mathbb{R}^n$'deki bir yuvarın gösterge fonksiyonu yalnızca $p = 2$ için bir $L^p$ çarpanıdır (@thm:hkk-fefferman). İspat yuvardan bütün yönlerdeki yarı düzlemlere (@lem:hkk-meyer), sonra ağaca gider.
- $\mathbb{R}^n$'de çalı $\frac{n+1}{2}$ boyutunu verir (@thm:hkk-bush). Sanı, boyutun $n$ olduğudur (@def:hkk-conjecture). Kutu sayma boyutu için bu, kısıtlama sanısından çıkar (@prop:hkk-restriction-kakeya).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\alpha$, $\alpha_k$ | ağacın bir adımının oranı ve en iyi eşit oran | @sec:hkk-perron |
| $V_j$, $R_j$ | $T_j$'nin köşesi ve $T_j$'nin bu köşeye göre yansıması | @sec:hkk-perron |
| $E_\delta$ | $E$'nin kapalı $\frac\delta2$ komşuluğu | @sec:hkk-maximal |
| $T_\delta^e(a)$ | $a$ çevresinde, $e$ yönünde, uzunluğu $1$ ve genişliği $\delta$ olan tüp | @sec:hkk-maximal |
| $K_\delta f$ | Kakeya maksimal fonksiyonu | @sec:hkk-maximal |
| $P_v$ | sembolü $1_{\{\xi \cdot v > 0\}}$ olan operatör | @sec:hkk-ball |
