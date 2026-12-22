---
title: "Monoton ve baskın yakınsaklık teoremleri"
source: content/N6-measure/06-convergence-theorems/index.md
source_hash: "9046ab56"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5 integrali kurdu. Bu bölüm, bir limitin integralinin ne zaman integrallerin limitine eşit olduğunu soruyor. $[0, \infty)$ üzerinde, @fig:mct-opening içinde çizilen üç fonksiyon dizisine bakın. $\mathbf{1}_{[n, n + 1]}$ tümseği sağa doğru kayar. $n \mathbf{1}_{(0, 1/n)}$ iğnesi daha uzun ve daha ince olur. $\frac1n \mathbf{1}_{[0, n]}$ platosu daha geniş ve daha alçak olur. Her noktada her dizi $0$'a yakınsar, ama her fonksiyonun integrali $1$'dir. Böylece limitte bütün kütle kaybolur.

::: figure fig:mct-opening {fig=n6-mct-opening width=0.95}
Kütle kaybetmenin üç yolu, her biri $n = 1, 2, 4$ için çizildi. Solda: kayan tümsekler $\mathbf{1}_{[n, n + 1]}$. Ortada: iğneler $n \mathbf{1}_{(0, 1/n)}$. Sağda: yayılan platolar $\frac1n \mathbf{1}_{[0, n]}$. Her fonksiyonun alanı $1$'dir ve her dizi her noktada $0$'a yakınsar.
:::

Bu bölümün teoremleri, bunun ne zaman olamayacağını söyler. Fonksiyonlar artıyorsa hiç kütle kaybolmaz (@sec:mct-monotone). $f_n \ge 0$ olan fonksiyonlarda kütle yalnızca kaybolabilir, hiçbir zaman kazanılmaz (@sec:mct-fatou). Bütün fonksiyonlar ortak bir integrallenebilir fonksiyonun altında kalıyorsa hiç kütle kaybolmaz (@sec:mct-dominated). Bu üç teorem integral işareti altında türev almamızı (@sec:mct-parameter), sonlu bir ölçü uzayında baskınlık koşulunu daha zayıf bir koşulla değiştirmemizi (@sec:mct-uniform-integrability) ve serilerin terim terim integralini almamızı (@sec:mct-series) sağlar. Son kısım bunları P1'in beklenen değerlerine uygular (@sec:mct-link-p1).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- her teoremin kütle kaybetmenin üç yolundan hangisini engellediğini söylemek ve bir dizinin en küçük zarfını bulmak;
- monoton yakınsaklık teoremini, Fatou lemmasını ve baskın yakınsaklık teoremini ispatlamak ve onları hemen her yerde geçerli koşullarla kullanmak;
- bir fonksiyon serisinin terim terim integralini almak ve bir yoğunluktan bir ölçü kurmak;
- bir integralin bir parametreye göre türevini, türev için bir baskın fonksiyonla almak;
- bir fonksiyon ailesinin düzgün integrallenebilir olup olmadığını test etmek ve Vitali yakınsaklık teoremini kullanmak;
- gösterge fonksiyonlarından oluşan bir toplamın integralini alarak Borel ve Cantelli'nin birinci lemmasını ispatlamak.

## Ön koşullar

Bölüm 2'den ölçüleri bilmeniz gerekir (@def:salg-measure). Bölüm 4'ten ölçülebilir fonksiyonları, limitlerini ve merdivenlerini bilmeniz gerekir (@def:mfn-measurable, @thm:mfn-limits, @thm:mfn-simple-approx). Bölüm 5'ten $f \ge 0$ fonksiyonunun integralini, onun ana lemmasını ve toplamsallığını bilmeniz gerekir (@def:lint-nonnegative, @thm:lint-simple-increasing, @thm:lint-additive). İntegrallenebilir fonksiyonları (@def:lint-integrable, @def:lint-integral) ve sıfır ölçülü bir kümenin integrali değiştirmediğini, integrallenebilir bir fonksiyonun hemen her yerde sonlu olduğunu (@prop:lint-zero-ae, @prop:lint-finite-ae) bilmeniz gerekir. Ayrıca @prop:lint-markov, @thm:lint-absolute-continuity, @prop:lint-counting, @thm:lint-improper ve @prop:lint-sinc kullanılır. N1'den gama fonksiyonunu (@def:gamma-function) ve ortalama değer teoremini (@thm:mean-value) bilmeniz gerekir.
