---
title: "Özet"
source: content/N8-fourier-analysis/06-plancherel/summary.md
source_hash: "52f7745c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Dönüşüm, $\mathcal{S}(\mathbb{R}^n)$ üzerinde $L^2$ normunu korur (@thm:plch-schwartz); kutunun ve $\frac{\sin \pi \xi}{\pi \xi}$'nin enerjileri aynıdır.
- Dönüşüm, $\mathcal{S}(\mathbb{R}^n)$'den $L^2(\mathbb{R}^n)$'nin bir üniter operatörüne, Fourier-Plancherel dönüşümüne genişler (@def:plch-transform-l2). $L^1 \cap L^2$ üzerinde integralle çakışır ve kesilmiş fonksiyonların dönüşümlerinin $L^2$'deki limitidir (@thm:plch-plancherel, @prop:plch-limit).
- $h_n$ Hermite fonksiyonları $\hat h_n = (-i)^n h_n$ eşitliğini sağlar (@prop:plch-hermite-transform) ve normalleştirilmiş biçimleri $L^2(\mathbb{R})$'nin bir tam ortonormal sistemidir (@thm:plch-hermite-basis). Dönüşümün özdeğerleri $1, -i, -1, i$'dir ve $\mathcal{F}^4 = I$'dır (@cor:plch-eigenvalues).
- İki $L^2$ fonksiyonunun çarpımının dönüşümü, dönüşümlerinin evrişimidir (@prop:plch-product); otokorelasyon, $|\hat f|^2$ enerji spektrumunun ters dönüşümüdür (@prop:plch-autocorrelation). Bu, $\int (\frac{\sin x}{x})^4 \, dx = \frac{2\pi}{3}$ verir.
- Hilbert dönüşümü $-i \operatorname{sgn}(\xi)$ çarpanıdır. $H^2 = -I$ olan bir üniter operatördür (@thm:plch-hilbert-unitary) ve $\frac{1}{\pi x}$ ile evrişimin esas değeridir (@prop:plch-principal-value).
- $1 \le p \le 2$ için dönüşüm $L^p$'yi, normu en çok $1$ olacak biçimde $L^{p'}$'ye götürür (@thm:plch-hausdorff-young). Ölçekleme ve cıvıltı fonksiyonları, başka hiçbir üs çiftinin işe yaramadığını gösterir.
- Algoritmalar Hermite fonksiyonlarını kararlı bir indirgeme bağıntısıyla hesaplar (@alg:plch-hermite), bir fonksiyonun ve dönüşümünün normlarını karşılaştırır (@alg:plch-check) ve Hilbert dönüşümünü hızlı Fourier dönüşümüyle hesaplar (@alg:plch-hilbert).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{F}$ | $L^2(\mathbb{R}^n)$ üzerinde Fourier-Plancherel dönüşümü | @sec:plch-extension |
| $H_n$ | $n$-inci Hermite polinomu | @sec:plch-hermite |
| $h_n$ | $n$-inci Hermite fonksiyonu | @sec:plch-hermite |
| $e_n$ | normalleştirilmiş Hermite fonksiyonu | @sec:plch-hermite |
| $A_f$ | $f$'nin otokorelasyonu | @sec:plch-convolution |
| $H$ | Hilbert dönüşümü | @sec:plch-hilbert |
| $p'$ | $p/(p - 1)$ eşlenik üssü | @sec:plch-lp |
