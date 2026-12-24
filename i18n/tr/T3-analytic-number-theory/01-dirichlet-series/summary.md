---
title: "Özet"
source: content/T3-analytic-number-theory/01-dirichlet-series/summary.md
source_hash: "d0c86db2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kısmi toplama, bir $\sum a_n f(n)$ toplamını, $A(x) = \sum_{n \le x} a_n$ içeren bir integrale çevirir (@thm:ands-partial-summation).
- Bir Dirichlet serisi bir $\sigma > \sigma_c$ yarı düzleminde yakınsar ve yakınsaklık, köşesi bir yakınsaklık noktasında olan her açıda düzgündür (@thm:ands-convergence). Seri $\sigma > \sigma_a$ için mutlak yakınsar ve $\sigma_c \le \sigma_a \le \sigma_c + 1$'dir (@prop:ands-abscissas).
- $\sigma > \max(0, \sigma_c)$ için fonksiyon $s \int_1^\infty A(x) x^{-s-1}\, dx$'tir (@prop:ands-integral-formula).
- Bir fonksiyonun en çok bir Dirichlet serisi vardır (@thm:ands-uniqueness). Fonksiyonların çarpımı evrişime karşılık gelir (@thm:ands-product) ve çarpımsal bir fonksiyonun bir Euler çarpımı vardır (@thm:ands-euler-product).
- $\mu$'nün serisi $\frac{1}{\zeta(s)}$, $\Lambda$'nın serisi $-\frac{\zeta'(s)}{\zeta(s)}$'dir (@prop:ands-first-series).
- Katsayılar $\ge 0$ ise gerçek $\sigma_c$ noktasında bir tekillik vardır (@thm:ands-landau) ve aynısı integraller için de geçerlidir (@cor:ands-landau-integral).
- $f = \mathbf{1} * g$ ise ve $\sum \frac{\lvert g(n) \rvert}{n}$ yakınsıyorsa, $f$'nin ortalama değeri $\sum \frac{g(n)}{n}$'dir (@thm:ands-mean-value).
- Hiperbol yöntemi (@lem:ands-hyperbola) $D(x) = x \log x + (2\gamma - 1)x + O(\sqrt x)$ verir (@thm:ands-divisor).
- Mertens'e göre $\sum_{p \le x} \frac1p = \log \log x + B + O(\frac{1}{\log x})$ ve $\prod_{p \le x} (1 - \frac1p) \sim \frac{e^{-\gamma}}{\log x}$'tir (@thm:ands-mertens).
- $\frac{\varphi(n) \log \log n}{n}$'nin alt limiti $e^{-\gamma}$'dır (@prop:ands-phi-minimal).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f \sim g$ | $f$, $g$'ye asimptotik olarak eşittir: $x$ sonsuza giderken $f(x)/g(x)$ oranı 1'e yakınsar | @sec:ands-partial-summation |
| $\sigma_c$ | bir Dirichlet serisinin yakınsaklık apsisi | @sec:ands-convergence |
| $\sigma_a$ | bir Dirichlet serisinin mutlak yakınsaklık apsisi | @sec:ands-convergence |
| $B$ | Mertens sabiti: $1/p$'nin en çok $x$ olan $p$'ler üzerinden toplamı eksi $\log \log x$'in limiti | @sec:ands-mertens |
| $M(x)$ | $\mu(n)$ Möbius fonksiyonunun en çok $x$ olan $n$'ler üzerinden toplamı | @sec:ands-computing |
