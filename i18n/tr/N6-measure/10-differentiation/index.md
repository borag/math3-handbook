---
title: "Maksimal fonksiyonlar ve Lebesgue türev teoremi"
source: content/N6-measure/10-differentiation/index.md
source_hash: "9ed06dcb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ fonksiyonunun ortalamasını $x$ çevresindeki küçük bir pencere üzerinde alın. Sürekli bir $f$ için pencere küçüldükçe bu ortalama $f(x)$'e yaklaşır. Bölüm 1, bu özelliğin her integrallenebilir $f$ için hemen her $x$ noktasında geçerli olduğunu söylemişti (@rem:riem-milestone). Bu bölüm bunu ispatlar. @fig:ldiff-opening bir basamak fonksiyonunun ortalamalarını ve bunların en büyüğünü, yani ispatı yöneten maksimal fonksiyonu gösterir.

::: figure fig:ldiff-opening {fig=n6-ldiff-opening width=0.95}
Solda: $[0, 1)$ üzerinde $f = 1$, $[1, 1.5]$ üzerinde $f = 2$ ve başka yerde $f = 0$ olan basamak fonksiyonu $f$ (mürekkep rengi) ve $(x - r, x + r)$ pencereleri üzerindeki $A_r f$ ortalamaları: $r = 0.3$ için gri, $r = 0.05$ için vurgu rengi. Sağda: bütün bu ortalamaların en büyüğü olan $Mf$ maksimal fonksiyonu (vurgu rengi) ve mürekkep renginde $f$. Basamaklardan uzakta $Mf(x)$, $\frac{1}{|x|}$ gibi azalır ve integrallenebilir değildir.
:::

$\mathbb{R}^n$ içinde yuvarlar üzerinden ortalama alırız (@sec:ldiff-averages). Vitali'nin bir örtü lemması, sonlu bir aileden ayrık yuvarlar seçer (@sec:ldiff-vitali-lemma). Bu lemma Hardy ve Littlewood'un maksimal eşitsizliğini verir (@sec:ldiff-maximal). Onunla birlikte Lebesgue türev teoremi ve yoğunluk teoremi elde edilir (@sec:ldiff-theorem). Yuvarlar, dyadik aralıklar gibi iyi biçimde büzülen kümelerle değiştirilebilir (@sec:ldiff-nicely). Doğru üzerinde teorem, Lebesgue integrali için analizin temel teoremini ve mutlak sürekli fonksiyonları verir (@sec:ldiff-ftc). Son olarak her artan fonksiyon hemen her yerde türevlenebilirdir (@sec:ldiff-monotone).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yuvarlar üzerinde ortalamaları ve maksimal fonksiyonları hesaplamak ve $Mf$'nin neden integrallenebilir olmadığını açıklamak;
- Vitali örtü lemmasını ve maksimal eşitsizliği ispatlamak ve bunları kullanarak türev teoremini ispatlamak;
- bir fonksiyonun Lebesgue noktalarını ve bir kümenin yoğunluk noktalarını bulmak;
- iyi biçimde büzülen kümeler ve yaklaşık birimler üzerinden ortalama almak;
- mutlak sürekli fonksiyonlar için analizin temel teoremini ispatlamak;
- artan fonksiyonların ve sınırlı değişimli fonksiyonların hemen her yerde türevlenebilir olduğunu ispatlamak.

## Ön koşullar

Bölüm 3'ten bir ön ölçünün genişletilmesini, düzenliliği, Lebesgue-Stieltjes ölçülerini ve $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsünü bilmeniz gerekir (@thm:omeas-extension, @thm:omeas-regularity, @thm:omeas-stieltjes, @prop:omeas-dilation). Bölüm 5'ten 7'ye kadar Markov eşitsizliğini, integralin mutlak sürekliliğini, baskın yakınsaklığı ve Tonelli teoremini bilmeniz gerekir (@prop:lint-markov, @thm:lint-absolute-continuity, @thm:mct-dominated, @thm:fub-tonelli). Bölüm 8'den yoğun sınıfları ve yumuşatıcıları (@thm:lsp-dense, @def:lsp-mollifier), Bölüm 9'dan Radon-Nikodym teoremini ve Lebesgue ayrışımını bilmeniz gerekir (@thm:radn-radon-nikodym, @thm:radn-lebesgue-decomposition). N3'ten sınırlı değişimli fonksiyonları ve Cantor fonksiyonunu bilmeniz gerekir (@thm:bv-jordan, @prop:bv-cantor-function).
