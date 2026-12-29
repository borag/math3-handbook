---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/summary.md
source_hash: "60cac4c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Momentleri sonlu ve desteği sonsuz olan pozitif bir $\mu$ ölçüsünün, baş katsayıları pozitif olan tam olarak bir $p_n$ ortonormal polinomlar dizisi vardır (@def:opol-orthonormal). Bunlar $a_n > 0$ ve gerçek $b_n$ ile $x p_n = a_{n+1} p_{n+1} + b_n p_n + a_n p_{n-1}$'i sağlar (@thm:opol-recurrence).
- Christoffel-Darboux formülü, $\sum_{j<n} p_j(x) \, p_j(y)$ çekirdeğini yalnızca $p_n$ ve $p_{n-1}$ ile yazar (@thm:opol-christoffel-darboux). $\lambda_n(x) = 1/K_n(x, x)$ sayısı, derecesi $n$'den küçük ve $p(x) = 1$ olan polinomlar için $\int |p|^2 \, d\mu$'nün en küçük değeridir (@prop:opol-christoffel-function).
- $p_n$'nin sıfırları gerçek ve basittir ve desteği içeren en küçük aralığın içindedir. $p_n$'nin sıfırları $p_{n+1}$'inkileri birbirinden ayırır (@thm:opol-zeros). Bunlar $J_n$ üç köşegenli Jacobi matrisinin özdeğerleridir (@prop:opol-jacobi-matrix). $P_n$ için sıfırların açılarının aralarındaki uzaklıklar $\frac{\pi}{n + 1/2}$'den küçüktür (@prop:opol-legendre-spacing).
- Gauss kuralının düğümleri $p_n$'nin sıfırları, ağırlıkları $\lambda_n(x_k)$ sayılarıdır. $2n - 1$. dereceye kadar kesindir ve $n$ düğümlü hiçbir kural $2n$. dereceye kadar kesin değildir (@thm:opol-gauss). Hatası $\frac{f^{(2n)}(\xi)}{(2n)! \, \kappa_n^2}$'dir (@thm:opol-gauss-error). Sınırlı bir aralıkta kurallar her sürekli fonksiyon için yakınsar (@cor:opol-gauss-convergence).
- Favard teoremi: $a_n > 0$ ve $b_n \in \mathbb{R}$ olan her dizi çifti, toplam kütlesi 1 olan bir ölçüden gelir. Sınırlı diziler için böyle yalnızca bir ölçü vardır (@thm:opol-favard). İspat, bir seçme lemmasıyla (@lem:opol-selection) Gauss kurallarının bir limitini alır.
- $(0, \infty)$ üzerindeki $x^{-\ln x} (1 + \varepsilon \sin(2\pi \ln x))$ ağırlıklarının momentleri bütün $\varepsilon \in [-1, 1]$ için aynıdır (@prop:opol-stieltjes).
- Destek kompaktsa (@prop:opol-complete-compact) ya da bir $c > 0$ için $\int e^{c|x|} w \, dx < \infty$ ise (@thm:opol-complete) polinomlar $L^2(\mu)$ içinde yoğundur.
- Jacobi, Gegenbauer, Laguerre ve Hermite polinomlarının (@def:opol-classical) Rodrigues formülleri (@thm:opol-rodrigues), ikinci mertebeden diferansiyel denklemleri (@prop:opol-classical-ode) ve açık normları (@prop:opol-norms) vardır. Kitaplar farklı sabit çarpanlar kullanır (@pit:opol-normalization).
- Üreteç fonksiyonları: $\sum C_n^{(\lambda)}(x) \, r^n = (1 - 2xr + r^2)^{-\lambda}$ ve Laguerre ile Hermite polinomları için benzer formüller (@thm:opol-generating). Mehler formülü, $H_n(x) \, H_n(y)$ çarpımlarının toplamını iki değişkenli bir Gauss fonksiyonu olarak verir (@thm:opol-mehler).
- Büyük $n$ için ve aralığın içinde $P_n(\cos\theta) \approx \sqrt{\frac{2}{\pi n \sin\theta}} \, \cos \big( (n + \frac12) \theta - \frac\pi4 \big)$'tür (@thm:opol-legendre-asymptotic). Ucun yakınında $n^{-\alpha} P_n^{(\alpha,\beta)}(\cos\frac zn)$, $(z/2)^{-\alpha} J_\alpha(z)$'ye yakınsar (@thm:opol-mehler-heine).
- Bir program düğümleri $J_n$'nin özdeğerleri olarak, ağırlıkları özvektörlerin ilk girdilerinden bulur (@prop:opol-golub-welsch). $p_n$'nin katsayıları kötü bir başlangıçtır (@pit:opol-coefficients).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu$ | doğru üzerinde, momentleri sonlu ve desteği sonsuz olan pozitif bir ölçü | @sec:opol-recurrence |
| $s_n$ | $\int x^n \, d\mu$ momentleri | @sec:opol-recurrence |
| $p_n$, $\kappa_n$ | $n$. dereceden ortonormal polinom ve baş katsayısı | @sec:opol-recurrence |
| $\pi_n$ | baş katsayısı 1 olan $p_n/\kappa_n$ polinomu | @sec:opol-recurrence |
| $a_n$, $b_n$ | indirgeme bağıntısının sayıları | @sec:opol-recurrence |
| $K_n(x, y)$ | $\sum_{j<n} p_j(x) \, p_j(y)$ çekirdeği | @sec:opol-recurrence |
| $\lambda_n(x)$ | Christoffel fonksiyonu | @sec:opol-recurrence |
| $J_n$ | $n$ satırlı üç köşegenli Jacobi matrisi | @sec:opol-zeros |
| $x_k$, $w_k$ | Gauss kuralının düğümleri ve ağırlıkları | @sec:opol-quadrature |
| $w_\varepsilon$ | Stieltjes örneğinin ağırlıkları | @sec:opol-favard |
| $P_n^{(\alpha,\beta)}$ | Jacobi polinomu | @sec:opol-classical |
| $C_n^{(\lambda)}$ | Gegenbauer polinomu | @sec:opol-classical |
| $L_n^{(\alpha)}$ | Laguerre polinomu | @sec:opol-classical |
| $H_n$ | $e^{-x^2}$ ağırlığı için Hermite polinomu | @sec:opol-classical |
| $P_n$ | Legendre polinomu | @sec:opol-classical |
