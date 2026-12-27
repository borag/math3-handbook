---
title: Liouville sayıları ile $e$ ve $\pi$'nin aşkınlığı
source: content/T8-diophantine-approximation/03-liouville-e-pi/index.md
source_hash: "a36dcc93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sayının tam sayı katsayılı ve sıfırdan farklı hiçbir polinomun kökü olmadığını nasıl ispatlarız? @fig:dliu-constant içinde bir sayının ondalık basamakları bunu gösterir: kesirler fazla iyidir. $e$ ve $\pi$ için hiçbir kesir yeterince iyi değildir. Orada ispat, birkaç sayı için bir ortak payda gerektirir.

::: figure fig:dliu-constant {fig=t8-dliu-constant width=0.95}
Liouville sabitinin ilk $30$ ondalık basamağı ve paydaları $10$, $10^2$, $10^6$ ve $10^{24}$ olan kesirler. Art arda gelen sıfırların her dizisi, paydasının düşündürdüğünden çok daha iyi bir kesir verir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Liouville sayıları kümesinin hangi anlamda büyük, hangi anlamda küçük olduğunu söylemek;
- iyi kesirlerden oluşan bir diziden bütün kesirler için bir alt sınır elde etmek;
- $e$ ve $\pi$'nin aşkın olduğunu Hermite integraliyle ispatlamak;
- bir aşkınlık ispatının dört adımını adlandırmak;
- $\pi$'nin bir Liouville sayısı olmadığını ispatlamak.

## Ön koşullar

A5'ten [[algebraic-number|cebirsel sayılar]], Liouville teoremi (@thm:aclo-liouville) ve simetrik polinomlar (@thm:splf-symmetric-fundamental) gerekir. N3'ten Baire teoremi (@cor:baire-category), N6'dan Hausdorff boyutu (@def:haus-dimension), N5'ten de bir doğru parçası boyunca integraller (@thm:cint-primitive-integral) gerekir. @sec:dliu-zeta-two, T1'den Chebyshev fonksiyonunu (@def:cheb-theta-psi) ve N2'den has olmayan çift katlı integralleri kullanır. Bu cildin Bölüm 2'sinden irrasyonellik üssü (@def:dcfr-irrationality-exponent) gerekir.
