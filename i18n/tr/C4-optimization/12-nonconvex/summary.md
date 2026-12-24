---
title: "Özet"
source: content/C4-optimization/12-nonconvex/summary.md
source_hash: "11393ee9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Dışbükeylik olmadan bir kritik nokta minimum noktası olmayabilir. L-pürüzsüz ve alttan sınırlı bir fonksiyonda $1/L$ adımlı gradyan inişi, bir ε-durağan noktaya $2L(f(x_0) - f_{\inf})/\varepsilon^2$ adım içinde ulaşır ve birinci mertebeden hiçbir yöntem $1/\varepsilon^2$ mertebesini iyileştiremez. Yinelemelerin yığılma noktaları kritiktir (@def:ncvx-eps-stationary, @thm:ncvx-gd-stationary, @alg:ncvx-gd-stationary, @prop:ncvx-limit-points).
- $\frac12 \lVert \nabla f(x) \rVert^2 \ge \mu (f(x) - f_{\inf})$ PL eşitsizliği, kuvvetli dışbükey fonksiyonlar için, $x^2 + 3\sin^2 x$ gibi dışbükey olmayan bazı fonksiyonlar için ve $\mu = \sigma_r^2$ ile her ranktan en küçük kareler için sağlanır. Onun altında gradyan inişi global bir minimum noktasına doğrusal olarak yakınsar. Łojasiewicz eşitsizliği onun analitik fonksiyonlar için yerel biçimidir (@def:ncvx-pl, @prop:ncvx-strongly-convex-pl, @prop:ncvx-pl-example, @thm:ncvx-pl-linear, @prop:ncvx-least-squares-pl).
- İkinci mertebeden bir durağan noktada gradyan sıfırdır ve Hesse matrisi pozitif yarı tanımlıdır. Bir kesin eyer noktasında Hesse matrisinin negatif bir özdeğeri vardır. $\frac12 x^2 - \frac12 y^2 + \frac14 y^4$ üzerinde eyer noktasının kararlı manifoldu $y = 0$ doğrusudur ve eyer noktasının yakınında geçen süre $\log(1/\delta)$ gibi büyür (@def:ncvx-second-order-stationary, @def:ncvx-strict-saddle, @prop:ncvx-saddle-example).
- Adımı $1/L$'nin altında olan gradyan inişi, bir kesin eyer noktasına yalnızca sıfır ölçülü bir başlangıç kümesinden yakınsar. Pertürbasyonlu gradyan inişi, ikinci mertebeden ε-durağan bir noktayı, logaritmalar farkıyla, $O(L(f(x_0) - f_{\inf})/\varepsilon^2)$ adımda bulur. Eyer noktaları Newton yöntemini çeker (@thm:ncvx-saddle-measure-zero, @alg:ncvx-perturbed, @thm:ncvx-perturbed, @prop:ncvx-newton-saddle).
- Bir noktanın yerel minimum noktası olup olmadığına karar vermek NP-zordur. L-Lipschitz bir fonksiyonun global minimumunu $\varepsilon$ hatayla bulmak, tek değişkende en az $L(b - a)/(2\varepsilon)$ değerlendirme gerektirir ve Piyavskii algoritmasına en çok $L(b - a)/\varepsilon + 1$ değerlendirme gerekir. $n$ değişkende yaklaşık $(L/(2\varepsilon))^n$ değerlendirme gerekir. Dal ve sınır yöntemi gevşetmeleri sınır olarak kullanır (@thm:ncvx-local-min-hard, @def:ncvx-piyavskii, @alg:ncvx-piyavskii, @prop:ncvx-piyavskii-count, @prop:ncvx-lower-bound-dimension, @alg:ncvx-branch-bound).
- İyi huylu bir fonksiyonda her yerel minimum noktası globaldir ve öteki kritik noktalar kesin eyer noktalarıdır. Küre üzerindeki Rayleigh bölümü iyi huyludur, kuvvet yöntemi onun üzerinde gradyan çıkışıdır ve temel bileşenlerin ve $UV^{\mathsf T}$ çarpanlara ayırmasının kötü yerel minimumu yoktur (@def:ncvx-benign, @thm:ncvx-rayleigh-landscape, @alg:ncvx-power, @prop:ncvx-baldi-hornik).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varepsilon$ | gradyanın normu ya da $f$'nin değeri üzerinde bir $\varepsilon > 0$ toleransı | @sec:ncvx-stationary |
| $L$ | $f$'nin gradyanının ya da, global bir yöntem için, $f$'nin kendisinin bir Lipschitz sabiti | @sec:ncvx-stationary |
| $\mu$ | Polyak-Łojasiewicz eşitsizliğinin $\mu > 0$ sabiti | @sec:ncvx-pl |
| $\theta$ | Łojasiewicz eşitsizliğinin $[1/2, 1)$ içindeki $\theta$ üssü | @sec:ncvx-pl |
| $\lambda_{\min}(\cdot)$ | simetrik bir matrisin en küçük özdeğeri | @sec:ncvx-saddles |
| $\rho$ | $f$'nin Hesse matrisinin $\rho$ Lipschitz sabiti | @sec:ncvx-escape |
| $\ell_k$ | Piyavskii algoritmasının $k$ değerlendirmeden sonraki $\ell_k$ testere dişi alt sınırı | @sec:ncvx-hard |
| $\lambda_i$ | simetrik bir matrisin $i$'inci en büyük özdeğeri | @sec:ncvx-benign |
