---
title: "Özet"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/summary.md
source_hash: "8214ee40"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $q$ modülündeki bir sınıfın hatası, $q$ modülündeki karakterler üzerinden bir ortalamadır. $O(\log^2 qy)$ maliyetle bunların yerini ilkel karakterler alabilir (@lem:anbv-reduction). O zaman $r$ modülündeki bir ilkel karakter, bir logaritma çarpanı farkıyla, yaklaşık $\frac{1}{\varphi(r)}$ ağırlığıyla sayılır (@lem:anbv-phi-sum).
- $\log x$'in bir kuvvetine kadar olan kondüktörler için Siegel-Walfisz teoremi gerekir (@lem:anbv-small-conductors). Büyük kuvvetler için bu teoremin ispatı, hata terimindeki sabiti hesaplamanın bir yolunu vermez.
- Daha büyük kondüktörler için Vaughan özdeşliği ve büyük elek, bütün $\max_y |\psi(y, \chi)|$'lerin toplamını $(x + x^{5/6} Q + x^{1/2} Q^2) \log^4 x$ ile sınırlar (@thm:anbv-vaughan-mean).
- Bütün $q \le \sqrt x \, (\log x)^{-A - 5}$ için en büyük hataların toplamı $O_A(x (\log x)^{-A})$'dır (@thm:anbv-bombieri-vinogradov). Aynısı $\pi$ için (@cor:anbv-pi-form), $\tau(q)^k$ ağırlıkları ve daha büyük bir kuvvet ile (@cor:anbv-weighted) ve $\mu$ için (@thm:anbv-mobius) geçerlidir.
- Bütün sınıflar üzerinden kareler ortalaması, $x (\log x)^{-A}$'ya kadar olan modüller için küçüktür (@thm:anbv-bdh). En kötü sınıf ya da sabit tutulan tek bir sınıf hakkında hiçbir şey söylemez.
- $p \le x$ olan $p - 1$ sayılarının, daha küçük bir hata farkıyla, hepsi birlikte $1.9436 x$ böleni vardır (@thm:anbv-titchmarsh).
- Asallar $\frac12$ dağılım düzeyine sahiptir (@def:anbv-level). Elliott ve Halberstam'ın sanısı 1 der. $\frac12$'nin üstündeki her düzey, asallar arasında sınırlı boşluklar verir; Zhang ve Maynard ise sınırlı boşlukları onsuz ispatladı.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E(y; q, a)$ | $\psi(y; q, a) - \frac{y}{\varphi(q)}$ | @sec:anbv-opening |
| $E^*(x, q)$ | $1 \le y \le x$ ve $q$ ile aralarında asal $a$'lar üzerinden en büyük $\lvert E(y; q, a) \rvert$ | @sec:anbv-opening |
| $\psi(y, \chi)$ | $\sum_{n \le y} \Lambda(n) \chi(n)$ | @sec:anbv-reduction |
| $C$ | $\prod_p \big( 1 + \frac{1}{p(p - 1)} \big) = 1.9436\ldots$ | @sec:anbv-reduction |
| $R_1$ | küçük ve büyük kondüktörler arasındaki sınır, $\log x$'in bir kuvveti | @sec:anbv-theorem |
| $M(y, \chi)$ | $\sum_{n \le y} \mu(n) \chi(n)$ | @sec:anbv-forms |
| $\theta$ | $x$'in bir üssü, bir dağılım düzeyi | @sec:anbv-level |
