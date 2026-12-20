---
title: Özet
source: content/N5-complex-analysis/01-holomorphic/summary.md
source_hash: "f83c813e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Karmaşık sayılar, çarpımı @eq:hol-product ile verilen gerçek sayı çiftleridir ve $i^2 = -1$ ile bir cisim oluştururlar (@def:hol-complex-field, @thm:hol-field). Eşlenik alma ve modül $z\bar z = |z|^2$, $|zw| = |z||w|$ eşitliklerini ve üçgen eşitsizliğini sağlar (@def:hol-conjugate, @def:hol-modulus, @thm:hol-triangle). $\mathbb{C}$ üzerinde cisim işlemleriyle uyumlu bir sıralama yoktur (@prop:hol-no-order).
- $z \neq 0$ sayısının bir argümanı, $z = |z|(\cos\theta + i\sin\theta)$ eşitliğini sağlayan bir $\theta$ açısıdır. Esas argüman, $(-\pi, \pi]$ aralığındaki argümandır (@def:hol-argument, @def:hol-principal-arg). Bir çarpım modülleri çarpar ve argümanları toplar (@prop:hol-polar-product). Bundan de Moivre formülü ve her $w \neq 0$ için $n$ tane kök elde edilir (@prop:hol-roots). Esas argüman negatif gerçek eksen dışında süreklidir ve bu ekseni geçerken $2\pi$ kadar sıçrar (@prop:hol-arg-continuous).
- $|z - w|$ uzaklığıyla $\mathbb{C}$, tam metrik uzay $\mathbb{R}^2$'dir. Bölge, boş olmayan bağlantılı bir açık kümedir ve her bölge çokgensel yollarla bağlanır (@def:hol-region, @prop:hol-region-polygonal).
- Genişletilmiş düzlem $\infty$ noktasını ekler (@def:hol-extended-plane). Stereografik izdüşüm onu birim küre üzerine gönderir (@def:hol-stereographic). Kiriş uzaklığı onu kompakt bir metrik uzay yapar (@def:hol-riemann-sphere, @prop:hol-sphere-compact). Düzlemin çemberleri ve doğruları kürenin çemberlerine gider (@thm:hol-stereographic-circles).
- Karmaşık artımlı fark bölümünün bir limiti varsa, fonksiyon $a$ noktasında karmaşık türevlenebilirdir (@def:hol-complex-differentiable). N1'deki kurallar geçerlidir (@prop:hol-rules) ve $\bar z$ hiçbir noktada karmaşık türevlenebilir değildir (@prop:hol-conjugate-nowhere).
- Bir fonksiyon, ancak ve ancak bir dönme ve bir ölçeklemeden oluşan bir tam türevi varsa, yani Cauchy-Riemann denklemleri sağlanıyorsa karmaşık türevlenebilirdir (@thm:hol-cauchy-riemann). Denklemleri sağlayan sürekli kısmi türevler bir karmaşık türev verir (@thm:hol-cr-sufficient). Wirtinger türevleriyle denklemler $\partial f / \partial \bar z = 0$ biçiminde yazılır (@def:hol-wirtinger).
- Holomorf fonksiyonlar bir açık küme üzerinde karmaşık türevlenebilir fonksiyonlardır, tam fonksiyonlar ise bütün $\mathbb{C}$ üzerinde (@def:hol-holomorphic, @def:hol-entire). Bir bölgede $f' = 0$ olması ya da gerçek kısmın, sanal kısmın veya modülün sabit olması $f$'yi sabit yapar (@thm:hol-zero-derivative, @prop:hol-modulus-constant). Gerçek ve sanal kısımlar harmoniktir (@cor:hol-harmonic-parts).
- Izgara doğrularının ve seviye eğrilerinin görüntüleri, bir karmaşık değişkenli fonksiyonu düzlemde gösterir (@alg:hol-grid-image). $f' \neq 0$ olan yerde, gerçek ve sanal kısımların seviye eğrileri dik açıyla kesişir (@cor:hol-orthogonal-levels).
