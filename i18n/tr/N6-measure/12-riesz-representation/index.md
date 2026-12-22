---
title: "Radon ölçüleri ve Riesz temsil teoremi"
source: content/N6-measure/12-riesz-representation/index.md
source_hash: "a8b5d2d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}$ üzerinde, sınırlı kümelerde sonlu olan bir $\mu$ ölçüsü, sınırlı bir kümenin dışında sıfır olan her sürekli $f$ fonksiyonunu bir $\int f \, d\mu$ sayısına götürür. Bu dönüşüm doğrusaldır ve $f \ge 0$ olan fonksiyonlarda $\ge 0$ değerini alır. Bu bölüm karşıtını ispatlar: böyle her dönüşüm, düzenli türden tek bir ölçüden gelir. İspat, bir kümenin ölçüsünü, dönüşümün kümenin gösterge fonksiyonuna yakın fonksiyonlardaki değerlerinden bulur. @fig:rmk-opening içindeki resim bunu $[1, 2]$ aralığı için yapar.

::: figure fig:rmk-opening {fig=n6-rmk-opening width=0.95}
$\Lambda f = \int_0^3 f(x) \, dx + \frac12 f(2)$ dönüşümü, yani $[0, 3]$ üzerindeki Lebesgue ölçüsü ile $2$ noktasındaki $\frac12$ büyüklüğünde nokta kütlesinin (çubuk) toplamı. Sol: $h = \frac12, \frac14, \frac18$ için $[1, 2]$ üzerinde $1$, $(1 - h, 2 + h)$ dışında $0$ olan $T_h$ çadırları ve $h = \frac18, \frac1{16}$ için $[1 + h, 2 - h]$ dışında $0$, $[1 + 2h, 2 - 2h]$ üzerinde $1$ olan $t_h$ çadırları (kesikli). Sağ: $h = 2^{-k}$, $k = 2, \dots, 10$ için $\Lambda T_h = \frac32 + h$ ve $\Lambda t_h = 1 - 3h$. Bunlar yukarıdan $\mu([1, 2]) = \frac32$ değerine, aşağıdan $\mu((1, 2)) = 1$ değerine yakınsar.
:::

Kümeler yerel kompakt bir Hausdorff uzayında yaşar ve ölçüler Radon ölçüleridir (@sec:rmk-radon). Test fonksiyonları kompakt destekli sürekli fonksiyonlardır ve bunların varlığı Urysohn lemmasından gelir (@sec:rmk-cc). Dönüşümler pozitif doğrusal fonksiyonellerdir (@sec:rmk-functionals) ve teoremi @sec:rmk-theorem kısmı ispatlar. $\mathbb{R}^n$ üzerinde kompakt kümelerde sonlu olan her ölçü bir Radon ölçüsüdür ve sürekli fonksiyonlar $L^p$ içinde yoğundur (@sec:rmk-regularity). Son iki kısım, sonsuzda sıfıra giden sürekli fonksiyonlar uzayının dualini ölçülerin zayıf yakınsamasıyla birlikte bulur (@sec:rmk-dual) ve gruplar üzerindeki değişmez ölçüleri bulur (@sec:rmk-haar).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Borel ölçüsünün ne zaman Radon ölçüsü olduğunu söylemek ve tanımı örnekler üzerinde test etmek;
- bir kompakt küme ile bir açık küme arasında kompakt destekli sürekli fonksiyonlar ve birimin ayrışımları kurmak;
- pozitif doğrusal fonksiyoneller için Riesz temsil teoremini ispatlamak ve bir fonksiyonelin ölçüsünü bulmak;
- $\mathbb{R}^n$ üzerinde kompakt kümelerde sonlu olan bir ölçünün düzenli olduğunu göstermek ve $L^p$ fonksiyonlarını sürekli fonksiyonlarla yaklaştırmak;
- $C_0(X)$ uzayının dualini yazmak, ölçülerin zayıf yakınsamasını test etmek ve gruplar üzerinde değişmez ölçüler bulmak.

## Ön koşullar

G1'den yerel kompakt uzayları, tek nokta kompaktlaştırmasını, normal uzayları, Urysohn lemmasını ve birimin ayrışımlarını bilmeniz gerekir (@def:tcpt-locally-compact, @thm:tcpt-one-point, @thm:sax-compact-normal, @thm:ury-urysohn, @thm:ury-partition). N3'ten $C[a, b]$ üzerinde Riesz temsil teoremini bilmeniz gerekir (@thm:bv-riesz). Bu ciltten Carathéodory teoremini, Lebesgue ölçüsünün düzenliliğini, yakınsaklık teoremlerini, $L^p$ uzaylarını ve işaretli ölçüleri bilmeniz gerekir (@thm:omeas-caratheodory, @thm:omeas-regularity, @thm:mct-monotone, @thm:mct-dominated, @thm:lsp-dense, @def:radn-signed).
