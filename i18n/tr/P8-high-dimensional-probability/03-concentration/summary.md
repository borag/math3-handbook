---
title: Özet
source: content/P8-high-dimensional-probability/03-concentration/summary.md
source_hash: "b2f26a5e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $S^{n-1}$ küresinin $\langle \xi, u \rangle \ge \varepsilon$ takkesinin ölçüsü en çok $e^{-n\varepsilon^2/2}$ olur (@prop:cms-cap). @alg:cms-cap bu ölçüyü hesaplar.
- Yoğunlaşma fonksiyonu $\alpha(t)$, ölçünün en az yarısını taşıyan bir kümenin $t$-komşuluğunun dışında kalan ölçüyü sınırlar (@def:cms-concentration-function). Bu fonksiyon, $1$-Lipschitz fonksiyonlar üzerinde $\mu(f \ge Mf + t)$ için en iyi sınırdır (@prop:cms-equivalence). Gauss kuyrukları için ortanca ve ortalama, bir sabit farkıyla aynı sonucu verir (@lem:cms-median-mean).
- $\mathbb{R}^n$ üzerinde $L$-Lipschitz bir $f$ için her boyutta $\mathbb{P}(f(g) - \mathbb{E} f(g) \ge t) \le e^{-2t^2/(\pi^2L^2)}$ olur (@thm:cms-gauss).
- Küre üzerinde $1$-Lipschitz bir $f$ için $\mathbb{P}(\lvert f(\theta) - \mathbb{E} f(\theta) \rvert \ge t) \le 2e^{-cnt^2}$ olur (@thm:cms-sphere).
- Küre üzerinde en küçük komşuluklar takkelerinkilerdir (@thm:cms-sphere-isoperimetry), Gauss uzayında ise yarı uzaylarınkilerdir (@thm:cms-gauss-isoperimetry). Bu, $\gamma^n$ için $\alpha(t) = 1 - \Phi(t)$ verir.
- Hamming uzaklığıyla işaretler küpünde dalgalanmalar $\sqrt n$ mertebesindedir (@prop:cms-cube). Gauss uzayının $[0, 1]^n$ küpü ve yuvar gibi Lipschitz görüntüleri yoğunlaşmayı devralır (@prop:cms-lipschitz-image).
- $m$ boyuta rastgele bir izdüşüm, sabit bir uzunluğu yaklaşık olarak $\sqrt{m/n}$ ile çarpar (@thm:cms-projection). $N$ nokta ve $\varepsilon$ hatası için $\varepsilon^{-2} \log N$ mertebesinde bir boyut yeterlidir (@cor:cms-few-dimensions).
- $\lVert g \rVert_p$ normunun göreli dalgalanmaları, $p \le 2$ için en çok $n^{-1/2}$ mertebesinde, $2 < p < \infty$ için en çok $n^{-1/p}$ mertebesindedir (@prop:cms-lp).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Phi$ | $N(0, 1)$ dağılımının dağılım fonksiyonu | @sec:cms-isoperimetry |
| $A_t$ | bir $A$ kümesinin açık $t$-komşuluğu | @sec:cms-function |
| $\alpha(t)$ | yoğunlaşma fonksiyonu | @sec:cms-function |
| $Mf$ | $f$'nin bir ortancası | @sec:cms-function |
| $P$ | rastgele bir alt uzaya izdüşüm | @sec:cms-projection |
