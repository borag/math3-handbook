---
title: "Özet"
source: content/T4-elliptic-curves/12-bsd-modularity/summary.md
source_hash: "f52edd05"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $r$ rank olmak üzere, $\prod_{p \le X} N_p/p$ çarpımları $(\log X)^r$ gibi büyür (@eq:bsdm-heuristic, @alg:bsdm-ap, @alg:bsdm-partial-product).
- Kötü bir asalda indirgeme, sırasıyla $a_p = 1, -1, 0$ olmak üzere, parçalanan, parçalanmayan ya da toplamsaldır. Kondüktör bunu kaydeder (@def:bsdm-conductor).
- Yerel çarpanlar, $\operatorname{Re} s > 3/2$ için yakınsayan bir $L(E, s)$ Euler çarpımı verir (@prop:bsdm-local-factor, @def:bsdm-l-function, @prop:bsdm-convergence). Bunun, işareti $w(E)$ olan bir fonksiyonel denklemle devamı vardır (@thm:bsdm-continuation).
- Analitik rank $s = 1$ noktasındaki sıfırın mertebesidir ve $w(E) = (-1)^{r_{\mathrm{an}}}$ olur (@def:bsdm-analytic-rank). Sanı, rankın $r_{\mathrm{an}}$ olduğunu söyler ve $L^{(r)}(E, 1)/r!$ değerini Ш, $\Omega_E$, $R_E$, $c_p$'ler ve burulmadan öngörür (@eq:bsdm-strong).
- Hızlı seriler $L^{(r)}(E, 1)/r!$ değerini hesaplar (@alg:bsdm-l-value). 37a için on basamağa kadar $L'(E, 1) = \Omega_E\hat{h}(P)$ olur (@prop:bsdm-37-check).
- $\Gamma_0(N)$ için ağırlığı 2 olan modüler formların ve sivri formların $q$-açılımları vardır (@def:bsdm-modular-form, @def:bsdm-cusp-form). Düzeyi 11 olan sivri formun katsayıları $y^2 + y = x^3 - x^2$ eğrisininkilerdir; bu, $n < 100$ için kontrol edilmiştir (@prop:bsdm-level-11).
- $\mathbb{Q}$ üzerindeki her eliptik eğri modülerdir (@thm:bsdm-modularity). $a^p + b^p = c^p$'nin bir çözümünün Frey eğrisi yarı kararlıdır ve diskriminantı $16(abc)^{2p}$'dir (@prop:bsdm-frey-discriminant). Ribet teoremiyle birlikte bu, Fermat'nın son teoremini ispatlar (@thm:bsdm-ribet, @thm:bsdm-flt).
- $r_{\mathrm{an}} \le 1$ için zayıf biçim doğrudur ve Ш sonludur (@thm:bsdm-gross-zagier-kolyvagin). $r_{\mathrm{an}} \ge 2$ için, Aralık 2026 itibarıyla, genel olarak hakem değerlendirmesinden geçmiş bir ispat yoktur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $N$ | $\mathbb{Q}$ üzerindeki bir eliptik eğrinin kondüktörü | @sec:bsdm-l-function |
| $L(E, s)$ | $\mathbb{Q}$ üzerindeki bir $E$ eliptik eğrisinin L-fonksiyonu | @sec:bsdm-l-function |
| $\Lambda(E, s)$ | tamamlanmış L-fonksiyonu $(\sqrt{N}/(2\pi))^s \Gamma(s) L(E, s)$ | @sec:bsdm-l-function |
| $w(E)$ | $E$ eğrisinin kök numarası, fonksiyonel denkleminin işareti | @sec:bsdm-l-function |
| $r_{\mathrm{an}}$ | analitik rank, $L(E, s)$ fonksiyonunun $s = 1$ noktasındaki sıfır olma mertebesi | @sec:bsdm-conjecture |
| $R_E$ | $E$ eğrisinin regülatörü, burulma alt grubu modülünde $E(\mathbb{Q})$ grubunun bir tabanı üzerinde yükseklik eşleşmesinin determinantı | @sec:bsdm-conjecture |
| $\Gamma_0(N)$ | $\mathrm{SL}_2(\mathbb{Z})$ içinde sol alt elemanı $N$ ile bölünen matrislerin kongrüans alt grubu | @sec:bsdm-modular |
| $M_2(\Gamma_0(N))$ | $\Gamma_0(N)$ için ağırlığı 2 olan modüler formların uzayı | @sec:bsdm-modular |
| $S_2(\Gamma_0(N))$ | $\Gamma_0(N)$ için ağırlığı 2 olan sivri formların uzayı | @sec:bsdm-modular |
| $\mathbb{H}$ | üst yarı düzlem, sanal kısmı pozitif olan karmaşık sayılar | @sec:bsdm-modular |
| $q$ | $e^{2 \pi i \tau}$ sayısı | @sec:bsdm-modular |
