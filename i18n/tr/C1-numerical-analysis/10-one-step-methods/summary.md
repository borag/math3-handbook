---
title: Özet
source: content/C1-numerical-analysis/10-one-step-methods/summary.md
source_hash: "fc66e451"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- *Problemler.* $f$ Lipschitz ise $\mathbb{R}^{n}$ içindeki $y' = f(t, y)$, $y(t_0) = y_0$ başlangıç değer probleminin tek bir çözümü vardır ve çözümler arasındaki farklar en çok $e^{L t}$ gibi büyür (@eq:osm-growth). Yüksek mertebeden bir denklem, birinci mertebeden bir sisteme dönüşür.
- *Tek adımlı yöntemler.* Tek adımlı yöntem $y_{n + 1} = y_n + h \Phi(t_n, y_n; h)$ biçimindedir (@def:osm-one-step). Yerel kesme hatası, çözümden başlayan tek bir adımın hatasıdır (@def:osm-local-error). Bu hata $O(h^{p + 1})$ ise yöntemin mertebesi $p$'dir (@def:osm-order). Tutarlılık, yani $\Phi(t, y; 0) = f(t, y)$, mertebenin en az 1 olmasını sağlar (@prop:osm-consistent-order-one).
- *Yakınsama.* Ayrık Gronwall lemması (@lem:osm-discrete-gronwall) ile, $\Phi$ Lipschitz olmak üzere mertebesi $p$ olan bir yöntemin global hatası en çok $(C h^{p}/\Lambda)(e^{\Lambda (t_n - t_0)} - 1)$ olur (@thm:osm-convergence). Bu sınır çoğu zaman kötümserdir. Yuvarlama, $u/h$ büyüklüğünde bir terim ekler. Bu terim yalnızca çok küçük adımlarda ya da düşük duyarlıkta önem taşır.
- *Taylor yöntemleri.* $p$. mertebeden Taylor yöntemi, $f$'nin çözümler boyunca türevlerini, yani $f^{[k]}$ terimlerini kullanır ve mertebesi $p$'dir (@prop:osm-taylor-order). Otomatik türev alma bunu uygulanabilir kılar.
- *Runge-Kutta yöntemleri.* Runge-Kutta yöntemi Butcher tablosuyla verilir (@def:osm-runge-kutta). Her köklü ağaç için bir koşul olmak üzere, 1, 2, 4 ya da 8 polinom koşulu sağlandığında mertebe sırasıyla 1, 2, 3 ya da 4 olur (@thm:osm-order-conditions). Klasik yöntemin 4 aşaması ve mertebesi 4'tür (@thm:osm-rk4-order). Açık bir yöntemin mertebesi en çok aşama sayısı kadardır. Mertebe 5 için 6 aşama gerekir (@prop:osm-butcher-barrier).
- *Adım uzunluğu kontrolü.* Gömülü bir çift, düşük mertebeli sonucunun yerel hatasını ek bir maliyet olmadan kestirir (@thm:osm-embedded-estimate). @eq:osm-step-formula adım formülüyle Dormand-Prince 5(4) çifti, Arenstorf yörüngesini, en büyüğü en küçüğünün 200 katından fazla olan adımlarla izler. Tolerans yerel hatayı sınırlar, global hatayı değil.
- *Kapalı yöntemler.* Kapalı Euler yöntemi ile yamuk yönteminin mertebeleri 1 ve 2'dir (@thm:osm-trapezoid-order). Bu yöntemlerin denklemleri $hL < 1$ olduğunda sabit nokta yinelemesiyle (@prop:osm-implicit-solvable), bu sınırlama olmadan da Newton yöntemiyle çözülebilir. Katı bir problemde bu yöntemler, açık yöntemlerin kararlılık sınırının çok ötesinde adımlara izin verir.
- *Uzun zamanlar.* Osilatörde Euler yöntemi enerjiyi üstel olarak kazanır, RK4 ise zamanla doğrusal olarak kaybeder. Yamuk yöntemi enerjiyi tam olarak korur. Simplektik Euler yöntemi yakın bir enerjiyi korur, bu yüzden enerji hatası sınırlı kalır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $h$ | tek adımlı bir yöntemin adım uzunluğu | @sec:osm-one-step |
| $\Phi(t, y; h)$ | tek adımlı bir yöntemin artım fonksiyonu | @sec:osm-one-step |
| $\tau_{n + 1}$ | tek adımlı bir yöntemin $n + 1$. adımdaki yerel kesme hatası | @sec:osm-one-step |
