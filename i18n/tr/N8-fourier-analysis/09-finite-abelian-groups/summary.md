---
title: "Özet"
source: content/N8-fourier-analysis/09-finite-abelian-groups/summary.md
source_hash: "9312aeb5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $G$ sonlu değişmeli grubunun bir karakteri, değerlerinin modülü $1$ olan ve $\chi(x + y) = \chi(x)\chi(y)$ eşitliğini sağlayan bir fonksiyondur (@def:fagr-character). $\mathbb{Z}/N\mathbb{Z}$ üzerinde karakterler $\chi_k(j) = e^{2\pi i jk/N}$'dir (@prop:fagr-cyclic-characters), bir çarpım üzerinde ise çarpımlardır (@prop:fagr-product).
- Karakterler ortonormaldir (@thm:fagr-orthogonality) ve sayıları $|G|$'dir (@thm:fagr-dual-size).
- $\hat f(\chi)$ dönüşümü $f \overline{\chi}$'nin ortalamasıdır (@def:fagr-fourier). Bir ters çevirme formülü vardır (@thm:fagr-inversion), iç çarpımları korur (@thm:fagr-plancherel) ve evrişimi çarpıma dönüştürür (@prop:fagr-convolution). Dualin duali $G$'dir (@thm:fagr-double-dual).
- Dirichlet karakterleri $q$ modülündeki tersinir elemanlardan gelir (@def:fagr-dirichlet-character) ve bunların bir doğrusal bileşimi tek bir kalan sınıfını seçer (@prop:fagr-progression).
- Karakterler ötelemelerle değişmeli olan dönüşümleri köşegenleştirir (@prop:fagr-circulant). $\mathbb{Z}/N\mathbb{Z}$ üzerindeki tembel yürüyüşün özdeğerleri $\cos^2 \frac{\pi k}{N}$'dir ve karışması yaklaşık $N^2$ adım gerektirir.
- Walsh-Hadamard dönüşümü yalnızca işaretleri kullanır ve $n 2^n$ toplama ve çıkarma gerektirir (@prop:fagr-walsh).
- 2 tabanlı dönüşüm $N^2$ yerine $\frac N2 \log_2 N$ çarpma gerektirir (@thm:fagr-fft). Üç dönüşüm iki polinomu çarpar (@cor:fagr-multiplication).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\chi(x)$ | bir sonlu değişmeli grubun bir karakterinin ya da bir Dirichlet karakterinin değeri | @sec:fagr-characters |
| $\chi_k$ | $\mathbb{Z}/N\mathbb{Z}$'nin $e^{2\pi i jk/N}$ karakteri; aşikâr karakter, indisi 0 olandır | @sec:fagr-characters |
| $\hat G$ | $G$'nin dual grubu, çarpma altında karakterler | @sec:fagr-fourier |
| $\hat f(\chi)$ | $f$'nin $G$ üzerindeki Fourier dönüşümü, $f$ ile karakterin eşleniğinin çarpımının ortalaması | @sec:fagr-fourier |
| $f * g$ | $G$ üzerinde evrişim, $f(x - y) g(y)$'nin $y$ üzerinden ortalaması | @sec:fagr-fourier |
| $W_n$ | mertebesi $2^n$ olan Walsh-Hadamard matrisi | @sec:fagr-uses |
| $\omega_N$ | $e^{2\pi i/N}$ birim kökü | @sec:fagr-fft |
