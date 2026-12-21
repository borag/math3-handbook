---
title: Özet
source: content/C4-optimization/06-gradient-descent/summary.md
source_hash: "79cdd47a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Gradyan inişi, bir iniş yönü olan negatif gradyan boyunca, sabit, kesin ya da bir doğru araması ile bulunan bir adım uzunluğuyla ilerler. $L$-pürüzsüz bir fonksiyon için sabit bir $t$ adımı $f$ değerini en az $t(1 - Lt/2) \lVert \nabla f \rVert^2$ kadar düşürür; bu yüzden $(0, 2/L)$ aralığındaki her adım $f$ değerini azaltır ve en iyi sınırı $t = 1/L$ verir (@def:gdes-descent-direction, @def:gdes-step-size, @prop:gdes-one-step, @alg:gdes-fixed).
- Dışbükey ve $L$-pürüzsüz bir fonksiyonda $1/L$ adımıyla yinelemeler minimum noktalarından uzaklaşmaz ve $f(x_k) - f^* \le L \lVert x_0 - x^* \rVert^2 / (2k)$ olur; bu, alt doğrusal bir hızdır. İspat, tek adımlık eşitsizliği adımlar üzerinden toplar ve toplam teleskopik olarak sadeleşir. Dışbükeylik olmadan en küçük gradyan karesi $1/k$ gibi azalır (@prop:gdes-monotone-distance, @thm:gdes-convex-rate, @thm:gdes-nonconvex-rate).
- Kuvvetli dışbükeylik altında fark her adımda $1 - \mu/L$ çarpanıyla azalır. Adım bir büzülme dönüşümüdür; $2/(\mu + L)$ en iyi sabit adımı uzaklık için $(\kappa - 1)/(\kappa + 1)$ çarpanını verir ve $\varepsilon$ toleransına ulaşmak için yaklaşık $\kappa \log(1/\varepsilon)$ adım gerekir (@thm:gdes-strong-rate, @prop:gdes-contraction, @prop:gdes-optimal-step, @cor:gdes-iteration-count).
- En küçük kareler için $L = \sigma_{\max}^2$ ve $\mu = \sigma_{\min}^2$ olur; bu yüzden problemin koşul sayısı, matrisin koşul sayısının karesidir. Gradyan inişi Landweber yinelemesidir ve gürültülü verili kötü koşullu bir problemde erken durdurma, kesin çözümden daha iyi bir sonuç verir (@prop:gdes-least-squares-constants).
- Kuadratik bir fonksiyon üzerinde kesin doğru araması, farkı $((\kappa - 1)/(\kappa + 1))^2$ çarpanıyla düşürür. Armijo koşuluyla geri izleme, en az $\min(t_0, \beta/L)$ uzunluğunda bir adım bulur ve $L$ bilinmeden, $L$ yerine $L/\beta$ konularak aynı hızları korur (@prop:gdes-exact-line-search, @def:gdes-armijo, @alg:gdes-backtracking, @prop:gdes-armijo-step-bound, @thm:gdes-backtracking).
- Kapalı bir dışbükey küme üzerinde izdüşümlü gradyan yöntemi, her adımı yeniden kümeye izdüşürür. Gradyanın yerini gradyan dönüşümü alır ve kısıtsız yöntemin hızları geçerli kalır. Frank-Wolfe yöntemi yalnızca küme üzerinde doğrusal minimizasyon ister ve $2LD^2/(k + 2)$ hızına sahiptir (@def:gdes-projected-gradient, @alg:gdes-projected, @def:gdes-gradient-mapping, @prop:gdes-gradient-mapping, @thm:gdes-projected-rate, @alg:gdes-frank-wolfe, @prop:gdes-frank-wolfe).
- Kuvvetli dışbükeylik altında küçük bir gradyan farkı sınırlar. Ölçekleme $\kappa$ değerini değiştirir ve bir büzülme dönüşümünün yuvarlama hataları birikmez. Kuadratik bir fonksiyon üzerinde rastgele koordinat inişi, beklenen farkı her adımda $1 - \mu/(n L_{\max})$ çarpanıyla düşürür ve devirli bir tarama, Gauss-Seidel yönteminin bir adımıdır (@alg:gdes-coordinate, @prop:gdes-coordinate).
- Bir doğrusal sistem üzerinde sabit adımlı gradyan inişi Richardson yinelemesidir, kesin doğru aramasıyla ise C1'deki en dik iniş yöntemidir. Eşlenik gradyanlar $(\sqrt\kappa - 1)/(\sqrt\kappa + 1)$ çarpanına ulaşır; Bölüm 7 genel kuvvetli dışbükey fonksiyonlar için bu çarpana ulaşır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\kappa$ | $L$-pürüzsüz ve $\mu$-kuvvetli dışbükey bir fonksiyonun $L/\mu$ koşul sayısı | @sec:gdes-strong |
| $G_t(x)$ | izdüşümlü gradyan yönteminin $(x - P_C(x - t \nabla f(x)))/t$ gradyan dönüşümü | @sec:gdes-projected |
