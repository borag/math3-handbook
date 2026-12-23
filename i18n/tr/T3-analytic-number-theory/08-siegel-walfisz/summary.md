---
title: "Özet"
source: content/T3-analytic-number-theory/08-siegel-walfisz/summary.md
source_hash: "59757b4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $q \le e^{\sqrt{\log x}}$ için $\psi(x; q, a)$ fonksiyonu, $\frac{x}{\varphi(q)}$ payı, eksi en çok bir istisnai sıfırın terimi, artı $O(x e^{-\kappa \sqrt{\log x}})$'tir (@thm:ansg-exceptional). Buradaki bütün sabitler hesaplanabilir.
- Dört L-fonksiyonunun çarpımının katsayıları $b(n) \ge 0$'dır (@lem:ansg-four-factors). Böyle bir çarpım, rezidüsü küçükse, $1$'in solunda küçük olamaz (@lem:ansg-disc).
- Her $\varepsilon > 0$ için $L(1, \chi) \ge C(\varepsilon) q^{-\varepsilon}$'dur (@thm:ansg-siegel). Demek ki gerçek sıfırlar $\beta \le 1 - C(\varepsilon) q^{-\varepsilon}$'u sağlar (@cor:ansg-zero).
- $\varepsilon < \frac12$ için ispat bir $C(\varepsilon)$ sayısı vermez (@def:ansg-ineffective). Olası tek bir istisnayla açıkça verilmiş bir sınır vardır (@thm:ansg-tatuzawa).
- $q \le (\log x)^A$ için bütün sınıflar, $O_A(x e^{-\kappa \sqrt{\log x}})$ hatasıyla, eşit payı alır (@thm:ansg-siegel-walfisz). $\mu(n) \chi(n)$'nin toplamlarının sınırı aynıdır (@cor:ansg-mobius).
- $h(D)$ sınıf sayısı $|D|^{\frac12 - \varepsilon}$'dan hızlı büyür (@cor:ansg-class-number), ama yalnızca @thm:ansg-goldfeld-gross-zagier etkindir.
- Büyük her $n$, bir asal artı bir karesiz sayıdır (@thm:ansg-prime-squarefree). $q$ ile aralarında asal her sınıf, $K(\varepsilon) \exp(q^\varepsilon)$'a kadar bir asal içerir (@cor:ansg-least-prime).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\kappa$ | hata terimlerinin üssündeki sabit | @sec:ansg-exceptional-term |
| $\beta_1$, $\chi_1$ | bir istisnai sıfır ve onun karakteri | @sec:ansg-exceptional-term |
| $F(s)$, $b(n)$ | dört serinin çarpımı ve katsayıları | @sec:ansg-siegel |
| $\lambda$ | böyle bir çarpımın 1'deki rezidüsü | @sec:ansg-siegel |
| $C(\varepsilon)$ | Siegel teoreminin sabiti, etkin değil | @sec:ansg-siegel |
| $h(D)$ | sınıf sayısı | @sec:ansg-class-number |
| $R(n)$, $S(n)$ | gösterimlerin sayısı ve onun çarpanı | @sec:ansg-applications |
