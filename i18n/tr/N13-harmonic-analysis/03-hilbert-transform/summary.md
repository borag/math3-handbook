---
title: "Özet"
source: content/N13-harmonic-analysis/03-hilbert-transform/summary.md
source_hash: "277ebc11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $H$'nin $L^2(\mathbb{R})$ üzerindeki sembolü $-i \operatorname{sgn} \xi$'dir. Bir bloğun dönüşümünün uçlarda logaritmaları vardır ve $\frac1x$ gibi azalır, dolayısıyla $L^\infty$ ya da $L^1$ üzerinde sınır yoktur (@eq:hht-block).
- $f \in L^2 \cap L^\infty$ için $(Hf)^2 = f^2 + 2 H(f \, Hf)$'dir (@lem:hht-square). Demek ki $H$, $1 < p < \infty$ için $L^p(\mathbb{R})$ üzerinde sınırlıdır ve $p = 2, 4, 8, \dots$ için sabit $\cot \frac{\pi}{2p}$'dir (@thm:hht-riesz).
- $f \in L^1(\mathbb{R})$ için $\alpha \, |\{ |Hf| > \alpha \}| \le 9 \lVert f \rVert_1$'dir (@thm:hht-kolmogorov). İspat $f$'yi sınırlı bir parçaya ve integrali $0$ olan parçalara ayırır.
- Ölçüsü sonlu her $E$ kümesi ve $\alpha > 0$ için $|\{ |H 1_E| > \alpha \}| = \frac{2|E|}{\sinh \pi \alpha}$'dır (@thm:hht-stein-weiss).
- $f \in L^p(\mathbb{R})$, $1 \le p < \infty$, için $Hf$ ve $f$'nin maksimal fonksiyonları $H^* f$'yi denetler (@thm:hht-cotlar) ve hemen her $x$ için $H_\varepsilon f(x) \to Hf(x)$'tir (@cor:hht-pointwise).
- $S_R$ ve $S_N$, $H$'nin modüle edilmiş kopyalarından oluşur. Demek ki kısmi toplamlar $1 < p < \infty$ için $L^p$'de yakınsar ve bu, $p = 1$ için geçerli değildir (@thm:hht-partial-sums).
- $\sum |a_k|^2 (1 + \log_2 k)^2 < \infty$ olan bir ortogonal seri hemen her yerde yakınsar (@thm:hht-rademacher-menshov). Carleson teoremi Fourier serileri için logaritmayı kaldırır (@rem:hht-carleson).
- $L^2(\mathbb{R})$ üzerinde ötelemelerle ve genleşmelerle değişmeli, yansımayla ters değişmeli olan sınırlı bir operatör $H$'nin bir katıdır (@prop:hht-characterization).
- $\frac{1}{i - j}$, $i \ne j$, matrisinin $\ell^2(\mathbb{Z})$ üzerindeki normu $\pi$'dir (@thm:hht-discrete) ve matris $1 < p < \infty$ için $\ell^p(\mathbb{Z})$ üzerinde sınırlıdır (@cor:hht-discrete-lp).
- Ayrık Fourier dönüşümü $H$'yi, periyottan gelen bir hatayla hesaplar (@alg:hht-fft) ve ikiye bölme yöntemi $H 1_E$'nin düzey kümelerini bulur (@alg:hht-level-set).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $N_p$ | $H$'nin, üssü $p$ olan uzay üzerindeki normu | @sec:hht-riesz |
| $H_\varepsilon f$ | kesilmiş dönüşüm | @sec:hht-truncations |
| $H^* f$ | maksimal Hilbert dönüşümü | @sec:hht-truncations |
| $\tilde f$ | periyodik eşlenik fonksiyon | @sec:hht-fourier |
| $S_R, S_N$ | kısmi integraller ve kısmi toplamlar | @sec:hht-fourier |
| $\mathcal{C}$ | Carleson operatörü | @sec:hht-fourier |
| $H_d$ | ayrık Hilbert dönüşümü | @sec:hht-discrete |
