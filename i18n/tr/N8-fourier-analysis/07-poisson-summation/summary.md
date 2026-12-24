---
title: "Özet"
source: content/N8-fourier-analysis/07-poisson-summation/summary.md
source_hash: "124082c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $f \in L^1(\mathbb{R})$ fonksiyonunun $f_{\mathrm{per}}(x) = \sum_n f(x + n)$ periyodikleştirmesinin (@def:psum-periodization) Fourier katsayıları $\hat f(k)$'dir (@prop:psum-periodization-coefficients). Çember üzerinde ısı çekirdeği periyodikleştirilmiş bir Gauss fonksiyonudur, dolayısıyla pozitiftir (@prop:psum-heat-positive).
- $\sum_n f(n) = \sum_k \hat f(k)$ Poisson toplama formülü, $f$ sürekli olduğunda ve $f$ ile $\hat f$, $\frac{1}{|x|}$'ten bir kuvvet kadar daha hızlı azaldığında geçerlidir (@thm:psum-poisson). $\sum_n \frac{1}{1 + n^2} = \pi \coth \pi$ verir (@prop:psum-coth) ve azalma olmadan geçersiz olabilir (@ex:psum-failure).
- Dual kafesi $L^*$ olan bir $L$ kafesi için (@def:psum-lattice-dual) $\sum_{v \in L} f(v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \hat f(w)$ olur (@thm:psum-lattice).
- Teta fonksiyonu $\vartheta(\frac1t) = \sqrt t \, \vartheta(t)$ yasasını (@thm:psum-theta), iki karmaşık değişkenle de (@prop:psum-theta-two) sağlar. Demek ki onu en çok yedi terim hesaplar (@alg:psum-theta).
- Karesel Gauss toplamı $G(N) = \frac{(1 + i)(1 + i^{-N})}{2} \sqrt N$'dir (@prop:psum-gauss-sum).
- $[-\frac W2, \frac W2]$'ye bant sınırlı bir fonksiyon (@def:psum-band-limited), $f(\frac nW) \operatorname{sinc}(Wx - n)$'lerin toplamıdır (@thm:psum-sampling). Daha düşük bir hız $\xi + kW$ frekanslarını üst üste katlar (@cor:psum-aliasing).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f_{\mathrm{per}}$ | $f$'nin periyodikleştirmesi, $f(x + n)$'nin $n$ tam sayıları üzerinden toplamı | @sec:psum-periodization |
| $\operatorname{vol}(L)$ | bir $L$ kafesinin bir hücresinin hacmi | @sec:psum-formula |
| $L^*$ | $L$'nin dual kafesi, $L$'deki her $v$ için $w \cdot v$ tam sayı olan $w$ vektörleri | @sec:psum-formula |
| $\vartheta(t)$ | teta fonksiyonu, $e^{-\pi n^2 t}$'nin $n$ tam sayıları üzerinden toplamı | @sec:psum-theta |
| $G(N)$ | karesel Gauss toplamı, $e^{2\pi i n^2/N}$'nin $n \bmod N$ üzerinden toplamı | @sec:psum-zeta |
| $\operatorname{sinc}(u)$ | 0'daki değeri 1 olan $\sin(\pi u)/(\pi u)$ fonksiyonu | @sec:psum-sampling |
