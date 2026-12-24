---
title: "Özet"
source: content/N8-fourier-analysis/11-uncertainty/summary.md
source_hash: "55ab3e23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $L^1(\mathbb{R})$'de kompakt destekli bir fonksiyonun dönüşümü tamdır, dolayısıyla $f = 0$ olmadıkça $f$ ve $\hat f$'nin ikisi birden kompakt destekli olamaz (@prop:uncp-compact-support).
- $\lVert f \rVert^2 \le 4\pi \lVert xf \rVert \lVert \xi \hat f \rVert$ Heisenberg eşitsizliği $L^2(\mathbb{R})$ üzerinde geçerlidir ve $\Delta(f) \Delta(\hat f) \ge \frac{1}{4\pi}$'dir (@thm:uncp-heisenberg). Eşitliği yalnızca Gauss fonksiyonları verir (@prop:uncp-equality).
- Hermite fonksiyonları, $2\pi(2n + 1)$ özdeğerleriyle, harmonik osilatörün özfonksiyonlarıdır. En küçük özdeğer Heisenberg eşitsizliğini verir (@prop:uncp-oscillator).
- $ab = 1$ olan iki Gauss sınırı geriye yalnızca $c \, e^{-\pi a x^2}$'yi, $ab > 1$ olanlar ise yalnızca $0$'ı bırakır (@thm:uncp-hardy). İspat, bir sektörde bir maksimum ilkesi kullanır (@prop:uncp-phragmen-lindelof).
- $L^2(\mathbb{R})$'deki bir fonksiyon, ancak ve ancak üstel tipi $2\pi M$ olan bir tam fonksiyona genişliyorsa $[-M, M]$'ye bant sınırlıdır (@thm:uncp-paley-wiener).
- $\mathbb{Z}/N\mathbb{Z}$ üzerinde $f$ ve $\hat f$'nin desteklerinin büyüklüklerinin çarpımı en az $N$'dir (@thm:uncp-donoho-stark) ve alt gruplar eşitliği verir (@prop:uncp-subgroups).
- Kısa zamanlı Fourier dönüşümü enerjiyi korur ve $f$'yi belirler (@prop:uncp-stft-inversion). Her atom, alanı en az $\frac1\pi$ olan bir kutu kaplar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu(f)$ | $L^2$'deki bir fonksiyonun yoğunluğunun ortalaması | @sec:uncp-heisenberg |
| $\Delta(f)$ | $L^2$'deki bir fonksiyonun yayılımı | @sec:uncp-heisenberg |
| $C$ | $x - \frac{1}{2\pi} \frac{d}{dx}$ yaratma operatörü | @sec:uncp-oscillator |
| $D$ | $x + \frac{1}{2\pi} \frac{d}{dx}$ yok etme operatörü | @sec:uncp-oscillator |
| $\operatorname{supp} f$ | $f$'nin 0 olmadığı noktalar | @sec:uncp-finite |
| $V_g f$ | $g$ pencereli kısa zamanlı Fourier dönüşümü | @sec:uncp-gabor |
