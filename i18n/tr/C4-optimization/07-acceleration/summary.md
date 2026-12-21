---
title: Özet
source: content/C4-optimization/07-acceleration/summary.md
source_hash: "83ee4119"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ağır top yöntemi, bir gradyan adımına $\beta (x_k - x_{k-1})$ momentumunu ekler. Özdeğerleri $[\mu, L]$ aralığında olan bir kuadratik fonksiyonda hatalar ikişerli gruplar hâlinde doğrusal bir indirgeme bağıntısını izler ve hız, $2n \times 2n$ boyutlu bir matrisin spektral yarıçapıdır. $\alpha = 4/(\sqrt{L} + \sqrt{\mu})^2$ ve $\beta = ((\sqrt{L} - \sqrt{\mu})/(\sqrt{L} + \sqrt{\mu}))^2$ için her özdeğerin modülü $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ olur. Kuadratik olmayan kuvvetli dışbükey bir fonksiyonda aynı parametreler yöntemin bir devre girmesine yol açabilir (@def:nest-heavy-ball, @alg:nest-heavy-ball, @thm:nest-heavy-ball-quadratic, @prop:nest-heavy-ball-fails).
- Birinci mertebeden bir yöntem, $x_k$ noktasını $x_0$ ile gördüğü gradyanların germesinin toplamı içine yerleştirir. Nesterov'un üç köşegenli en kötü fonksiyonunda her gradyan bir koordinatı daha ortaya çıkarır, bu yüzden $x_k$ noktasının $k$. koordinattan sonraki koordinatları sıfırdır. Hiçbir birinci mertebeden yöntem, dışbükey $L$-pürüzsüz fonksiyonlarda $3L \lVert x_0 - x^* \rVert^2 / (32 (k + 1)^2)$ değerini, kuvvetli dışbükey fonksiyonlarda ise $((\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1))^{2k}$ çarpanını geçemez (@def:nest-first-order-model, @prop:nest-worst-function, @alg:nest-worst, @prop:nest-krylov-zeros, @thm:nest-lower-convex, @thm:nest-lower-strong).
- Nesterov yöntemi gradyan adımını momentumun eriştiği noktada atar; momentum $(t_k - 1)/t_{k+1}$, dizi ise $t_{k+1} = (1 + \sqrt{1 + 4 t_k^2})/2$ ile verilir. $2L \lVert x_0 - x^* \rVert^2 / (k + 1)^2$ hızı, alt sınırla bir sabit çarpan farkıyla örtüşür. İspat, $t_{k+1}^2 - t_{k+1} = t_k^2$ özdeşliği sayesinde bir enerjinin artmadığını gösterir. $f(x_k)$ değerlerinin azalması gerekmez (@def:nest-accelerated, @prop:nest-t-sequence, @alg:nest-agd, @thm:nest-convex-rate, @prop:nest-lyapunov, @prop:nest-not-monotone).
- $\mu$-kuvvetli dışbükey bir fonksiyonda $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ sabit momentumu $(1 - 1/\sqrt{\kappa})^k$ hızını verir. Bu, $\kappa \log(1/\varepsilon)$ adım yerine yaklaşık $\sqrt{\kappa} \log(1/\varepsilon)$ adım demektir (@alg:nest-agd-strong, @thm:nest-strong-rate).
- $f$ arttığında momentumu yeniden başlatmak, yöntemin dalgalanmalarını ortadan kaldırır. $K + 1 \ge \sqrt{8 \kappa}$ olacak şekilde her $K$ adımda bir yeniden başlatmak her devirde farkı yarıya indirir, böylece dışbükey yöntem doğrusal hâle gelir. Hızlandırma gradyandaki hatalara duyarlıdır ve adım sıfıra yakınsarken yöntem $\ddot x + (3/t) \dot x + \nabla f(x) = 0$ denklemini izler (@def:nest-restart, @alg:nest-restart, @prop:nest-restart-linear, @prop:nest-ode).
- Kuadratik bir fonksiyonda her birinci mertebeden yöntem, ilk hataya matrisin bir polinomunu uygular. Ölçeklenmiş Chebyshev polinomu adım başına $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ çarpanını verir, Chebyshev yinelemesi parametreleri değişen bir ağır toptur ve eşlenik gradyan yöntemi $\kappa$'yı bilmeden bu hıza ulaşır, ama yalnızca kuadratik fonksiyonlarda.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\beta$ | ağır top yönteminin ve sabit momentumlu Nesterov yönteminin momentum katsayısı | @sec:nest-heavy-ball |
| $t_k$ | Nesterov yönteminin dizisi, $t_0 = 1$ ve $t_{k+1} = (1 + \sqrt{1 + 4 t_k^2})/2$ | @sec:nest-method |
