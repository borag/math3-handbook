---
title: "Çarpım ölçüleri ve Fubini-Tonelli teoremi"
source: content/N6-measure/07-fubini-tonelli/index.md
source_hash: "f7026be6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki bir bölgenin alanını nasıl bulursunuz? Bölgeyi düşey doğrularla kesin, her kesitin uzunluğunu ölçün ve uzunlukları toplayın. @fig:fub-opening içindeki resim bunu, merkezi kaymış bir deliği olan bir daire için yapıyor. $x$ noktasındaki kesitin uzunluğu $m(E_x)$, $x$'in bir fonksiyonudur ve $E$'nin alanı bu fonksiyonun integralidir. Yatay kesitler de aynı alanı vermelidir. N2 bunu bir kutu üzerindeki Riemann integralleri için ispatladı (@thm:fubini-box). Bu bölüm bunu herhangi iki σ-sonlu ölçü için ispatlar ve iki integralin sırasının ne zaman değiştirilebileceğini gösterir.

::: figure fig:fub-opening {fig=n6-fub-opening width=0.95}
Solda: $E$ kümesi, yani birim daireden $(0.25, 0)$ merkezli ve yarıçapı $0.7$ olan açık dairenin çıkarılmasıyla elde edilen küme. $x' = -0.7$ noktasındaki düşey kesiti tek bir aralıktır, $x = 0.4$ noktasındaki kesiti ise deliğin üstünde ve altında olmak üzere iki aralıktır. Sağda: $-1 \le x \le 1$ için $x$ noktasındaki kesitin uzunluğu $m(E_x)$. Bu grafiğin altındaki alan, $E$'nin alanıdır: $\pi (1 - 0.49) = 0.51 \pi \approx 1.602$.
:::

Önce $X \times Y$ çarpımının hangi kümelerini ölçebileceğimizi söyler ve bu kümelerin kesitlerinin ölçülebilir olduğunu gösteririz (@sec:fub-rectangles). Sonra kesitlerin uzunlukları $X \times Y$ üzerinde bir ölçü verir: çarpım ölçüsü (@sec:fub-product-measure). Tonelli teoremi, $f \ge 0$ olan bir fonksiyonun iki integralinin sırasını değiştirir (@sec:fub-tonelli). Fubini teoremi aynı işi integrallenebilir bir $f$ için yapar (@sec:fub-fubini). Üç örnek, koşulların gerekli olduğunu gösterir (@sec:fub-counterexamples). Kullanımlar arasında katmanlı pasta formülü, evrişim ve $e^{-x^2}$ fonksiyonunun integrali vardır (@sec:fub-uses). Son iki kısım, P1'in kullandığı bağımsız değişkenlerin sonsuz dizilerini ve büyük sayılar güçlü yasasını verir (@sec:fub-link-p1, @sec:fub-strong-law).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin ve bir fonksiyonun kesitlerini bulmak ve bunların ölçülebilir olduğunu göstermek;
- iki σ-sonlu ölçünün çarpımını kurmak ve neden tek olduğunu söylemek;
- $f \ge 0$ için Tonelli teoremiyle, integrallenebilir $f$ için Fubini teoremiyle integral sırasını değiştirmek;
- iki ardışık integralin farklı çıktığı örnekler vermek ve hangi koşulun sağlanmadığını söylemek;
- katmanlı pasta formülünü ve evrişimi kullanmak;
- tek bir düzgün sayının ikili basamaklarından bağımsız rastgele değişkenler kurmak ve büyük sayılar güçlü yasasını ispatlamak.

## Ön koşullar

Bölüm 2'den σ-sonlu ölçüleri, π-λ teoremini ve ölçülerin tekliğini bilmeniz gerekir (@def:salg-measure, @thm:salg-pi-lambda, @prop:salg-sigma-finite-uniqueness). Bölüm 3'ten $\mathbb{R}^n$ üzerinde Lebesgue ölçüsünü ve kantilleri bilmeniz gerekir (@thm:omeas-translation-unique, @prop:omeas-quantile). Bölüm 4, 5 ve 6'dan ölçülebilir fonksiyonları ve onlara yaklaşan basamakları (@thm:mfn-simple-approx), integrali (@def:lint-nonnegative, @def:lint-integral), monoton yakınsaklık teoremini (@thm:mct-monotone) ve Borel ile Cantelli'nin birinci lemmasını (@prop:mct-borel-cantelli) bilmeniz gerekir. P1'den bağımsız rastgele değişkenleri ve Chebyshev eşitsizliğini bilmeniz gerekir (@def:independent-random-variables, @thm:chebyshev-inequality).
