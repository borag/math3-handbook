---
title: "Özet"
source: content/N8-fourier-analysis/05-fourier-transform/summary.md
source_hash: "441f6b12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $f \in L^1(\mathbb{R}^n)$ fonksiyonunun $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$ Fourier dönüşümü (@def:ftr-fourier-transform), gittikçe uzayan periyotlar için $f$'nin Fourier katsayılarının limitidir. Kutunun, $e^{-|x|}$'in, Gauss fonksiyonunun ve Cauchy yoğunluğunun dönüşümleri $\frac{\sin \pi\xi}{\pi\xi}$, $\frac{2}{1 + 4\pi^2\xi^2}$, $e^{-\pi\xi^2}$ ve $e^{-2\pi|\xi|}$'dir (@ex:ftr-four).
- Dönüşüm $\lVert f \rVert_1$ ile sınırlıdır, düzgün süreklidir ve sonsuzda $0$'a yakınsar (@thm:ftr-riemann-lebesgue). Ötelemeleri modülasyonlara, $\delta$ ile bir genleşmeyi $\frac1\delta$ ile bir genleşmeye dönüştürür (@prop:ftr-rules) ve radyal fonksiyonları radyal bırakır (@prop:ftr-radial).
- Dönüşüm evrişimi çarpıma (@thm:ftr-convolution), türevleri $2\pi i \xi_j$ ile çarpmaya, $x_j$ ile çarpmayı türevlere dönüştürür (@prop:ftr-derivative). $f$'nin pürüzsüzlüğü $\hat f$'nin azalması olur.
- $e^{-\pi|x|^2}$ Gauss fonksiyonu kendi dönüşümüdür ve $e^{-\pi\delta|x|^2}$'nin dönüşümü $\delta^{-n/2} e^{-\pi|\xi|^2/\delta}$'dır (@thm:ftr-gaussian).
- Hızlı azalan fonksiyonların $\mathcal{S}(\mathbb{R}^n)$ Schwartz uzayını (@def:ftr-schwartz) dönüşüm sürekli olarak kendi içine götürür (@thm:ftr-schwartz-invariant) ve bu uzay $L^1$'de yoğundur (@prop:ftr-schwartz-dense).
- $\int \hat f g = \int f \hat g$ çarpma formülü (@thm:ftr-multiplication) ve Gauss çekirdekleri, $f(x) = \int \hat f(\xi) e^{2\pi i x\cdot\xi} \, d\xi$ Fourier ters çevirme formülünü $\mathcal{S}(\mathbb{R}^n)$ üzerinde, $f, \hat f \in L^1$ olduğunda da hemen her yerde verir (@def:ftr-inverse, @thm:ftr-inversion). Demek ki $\hat f$, $f$'yi belirler (@cor:ftr-injective).
- Ters çevirme, $e^{-|x|}$ satırını Cauchy satırına dönüştürür, kutuyu has olmayan bir integral olarak her noktada geri elde eder (@prop:ftr-dirichlet-integral) ve $\int (\frac{\sin \pi\xi}{\pi\xi})^2 \, d\xi = 1$ verir (@eq:ftr-sinc-square). $\mathbb{R}^n$'de $e^{-|x|}$'in dönüşümü @eq:ftr-exp-rn, yuvarınki Bessel fonksiyonlu @eq:ftr-ball dönüşümüdür.
- Yamuk kuralı dönüşümleri ve ters dönüşümleri hesaplar (@alg:ftr-quadrature, @alg:ftr-inverse, @alg:ftr-table); $h$ adımıyla $e^{-|x|}$ için hatası $\frac{h^2}{6}$'ya yakındır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat f(\xi)$ | $L^1(\mathbb{R}^n)$ içindeki $f$'nin Fourier dönüşümü, $f(x) e^{-2\pi i x \cdot \xi} \, dx$ integrali | @sec:ftr-examples |
| $\mathcal{S}(\mathbb{R}^n)$ | $\mathbb{R}^n$ üzerinde hızlı azalan pürüzsüz fonksiyonların Schwartz uzayı | @sec:ftr-schwartz |
| $\check{f}$ | $f$'nin ters Fourier dönüşümü, $f(\xi) e^{2\pi i x \cdot \xi} \, d\xi$ integrali | @sec:ftr-inversion |
