---
title: "Bağlantı: sınıf sayısı formülü"
source: content/T3-analytic-number-theory/08-siegel-walfisz/10-ansg-link-t2.md
source_hash: "6c365364"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım T2'nin okurları içindir. Sonraki bölümler ona dayanmaz.

## Siegel teoremi ve kuadratik cisimler {#sec:ansg-t2-link link=T2}

*Tek bir cisim.* $D$ bir temel diskriminant ve $K = \mathbb{Q}(\sqrt D)$ olsun. $K$'nin zeta fonksiyonu $\zeta_K(s) = \zeta(s) L(s, \chi_D)$'dir (@prop:dzet-quadratic-factorization). T2'nin sınıf sayısı formülü onun $s = 1$'deki rezidüsünü verir ve bu rezidü $L(1, \chi_D)$'dir. $D < 0$ için sonuç, Kısım 8.7'nin aktardığı $L(1, \chi_D) = \frac{2 \pi h}{w \sqrt{|D|}}$'dir. Burada $h$, $K$'nin ideal sınıflarının sayısıdır ve tabanı $a$, $\frac{-b + \sqrt D}{2}$ olan ideal, $(a, b, c)$ indirgenmiş formuna aittir. T2 formülü sonlu bir toplama da dönüştürür (@thm:dzet-finite-formula).

*İki cisim.* $D_1 \neq D_2$ aralarında asal temel diskriminantlar ve $M = \mathbb{Q}(\sqrt{D_1}, \sqrt{D_2})$, derecesi $4$ olan bir cisim olsun. O zaman @lem:ansg-four-factors lemmasındaki dört fonksiyonun çarpımı $M$'nin zeta fonksiyonudur. Demek ki $b(n)$, $M$'de normu $n$ olan ideallerin sayısıdır ve bu yine $b(n) \ge 0$ olduğunu gösterir. $D_1 = -3$ ve $D_2 = -4$ için cisim $\mathbb{Q}(e^{2 \pi i / 12})$'dir. $p \equiv 1 \pmod{12}$ olan bir asal, normu $p$ olan dört ideale parçalanır ve $b(p) = 4$'tür.

*Gerçek cisimler.* $D > 0$ için formül, $\varepsilon_D > 1$ temel birimiyle, $L(1, \chi_D) = \frac{2 h \log \varepsilon_D}{\sqrt D}$'dir. O zaman Siegel teoremi yalnızca $h \log \varepsilon_D$ çarpımını alttan sınırlar. Sonsuz sayıda gerçek kuadratik cisim için $h = 1$ olup olmadığı çözülmemiş bir problemdir.
