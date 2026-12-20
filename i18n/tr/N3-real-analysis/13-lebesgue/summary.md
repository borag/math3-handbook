---
title: Özet
source: content/N3-real-analysis/13-lebesgue/summary.md
source_hash: "605dd40e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir küme, toplam uzunluğu istenildiği kadar küçük olan sayılabilir çoklukta açık aralıkla örtülebiliyorsa sıfır ölçülüdür (@def:leb-measure-zero). Sıfır ölçülü kümelerin sayılabilir birleşimleri de sıfır ölçülüdür (@prop:leb-countable-union). Bu yüzden sayılabilir kümeler sıfır ölçülüdür, Cantor kümesi de öyledir (@ex:leb-cantor-null). Kompaktlık sayesinde $[a, b]$ aralığı sıfır ölçülü değildir (@thm:leb-interval-not-null).
- $\omega_f(x)$ salınımı, $f$ fonksiyonunun $x$ çevresindeki küçük aralıklardaki salınımlarının limitidir (@def:leb-oscillation). Salınım, süreklilik noktalarında ve yalnızca onlarda $0$'dır (@prop:leb-oscillation-continuity). Salınımın en az $\varepsilon$ olduğu $D_\varepsilon$ kümeleri kapalıdır (@prop:leb-oscillation-closed).
- Lebesgue ölçütü: $[a, b]$ üzerinde sınırlı bir fonksiyon ancak ve ancak süreksizlik noktaları kümesi sıfır ölçülü ise Riemann integrallenebilirdir (@thm:leb-criterion). Buna denk olarak, salınımın en az $\varepsilon$ olduğu hücrelerin toplam uzunluğu $0$'a yakınsar (@prop:leb-bad-length, @alg:leb-bad-intervals).
- İntegrallenebilir fonksiyonların toplamları, çarpımları, mutlak değerleri ve sürekli fonksiyonları integrallenebilirdir (@prop:leb-compositions). Monoton fonksiyonlar ve Thomae fonksiyonu integrallenebilirdir. Şişman Cantor kümesi kapalıdır, hiçbir aralık içermez ve sıfır ölçülü değildir. Bu yüzden gösterge fonksiyonu integrallenebilir değildir (@prop:leb-fat-cantor). Volterra fonksiyonunun türevi sınırlıdır ama integrallenebilir değildir (@rem:leb-volterra).
- Bir özellik, yalnızca sıfır ölçülü bir kümede sağlanmıyorsa hemen her yerde sağlanır (@def:leb-almost-everywhere). Hemen her yerde $0$ olan integrallenebilir bir fonksiyonun integrali $0$'dır (@prop:leb-ae-zero-integral). Aralık üzerindeki basamak fonksiyonları (@def:leb-step-function) ve Riemann integrallenebilir fonksiyonlar, $d_1(f, g) = \int |f - g|$ uzaklığı için tam değildir (@prop:leb-l1-not-complete).
- Hemen her yerde limiti $0$ olan azalan basamak fonksiyonu dizilerinin integralleri $0$'a yakınsar. İntegralleri sınırlı olan artan diziler ise hemen her yerde yakınsar (@thm:leb-monotone-lemmas). Bunların limitleri üst fonksiyonlardır (@def:leb-upper-function) ve üst fonksiyonların integrali iyi tanımlıdır (@thm:leb-well-defined). Üst fonksiyonların farkları, Lebesgue integrali ile birlikte Lebesgue integrallenebilir fonksiyonlardır (@def:leb-integrable, @def:leb-integral).
- Her Riemann integrallenebilir fonksiyon, aynı integral değeriyle Lebesgue integrallenebilirdir (@thm:leb-riemann-agree). Yeni integral, $[0, 1]$ üzerinde integrali $2$ olan $x^{-1/2}$ fonksiyonunu (@ex:leb-unbounded) ve integrali $\frac12$ olan şişman Cantor kümesinin gösterge fonksiyonunu da ele alır.
- N6 için ifade edilenler: monoton ve baskın yakınsaklık teoremleri (@thm:leb-monotone-convergence, @thm:leb-dominated-convergence) ve basamak fonksiyonlarının tamlaması olan $L^1$ uzayının tamlığı (@thm:leb-l1-complete). Bir kümenin Lebesgue ölçüsü, gösterge fonksiyonunun integralidir.
