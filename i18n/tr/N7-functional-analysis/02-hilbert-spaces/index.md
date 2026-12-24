---
title: "Hilbert uzayları ve ortogonal izdüşüm"
source: content/N7-functional-analysis/02-hilbert-spaces/index.md
source_hash: "930bd35c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Derecesi en çok $2$ olan hangi polinom, $[-1, 1]$ üzerinde $f(x) = |x|$ fonksiyonuna en yakındır? Cevap, farkı nasıl ölçtüğümüze bağlıdır. Fark $|f - p|$'nin en büyük değeri ise en iyi ikinci dereceden polinom $x^2 + \frac18$'dir ve fark $\frac18$'dir. Fark, karenin integralinin karekökü $\big( \int_{-1}^{1} |f - p|^2 \, dx \big)^{1/2}$ ise en iyi ikinci dereceden polinom $\frac{3}{16} + \frac{15}{16} x^2$'dir ve fark $1/\sqrt{96} \approx 0.102$'dir. İkinci cevap bir doğrusal denklem sisteminden gelir, çünkü ikinci fark bir iç çarpımdan gelir. @fig:hilb-opening içindeki resim iki cevabı da gösteriyor.

::: figure fig:hilb-opening {fig=n7-hilb-opening width=0.95}
Solda: $[-1, 1]$ üzerinde $f(x) = |x|$ fonksiyonu (siyah), sup normunda en iyi ikinci dereceden polinomu $q(x) = x^2 + \frac18$ ve $L^2$ normunda en iyi ikinci dereceden polinomu $p(x) = \frac{3}{16} + \frac{15}{16} x^2$ ile birlikte. Sağda: $f - q$ ve $f - p$ hataları. $f - q$ hatası beş noktada sırayla $\pm \frac18$ değerlerini alır.
:::

Bu bölüm, normu bir iç çarpımdan gelen tam uzayları, yani Hilbert uzaylarını inceler. Bu uzaylarda her noktanın her kapalı alt uzayda bir en yakın noktası vardır ve her sınırlı doğrusal fonksiyonel, sabit bir vektörle iç çarpımdır. Her vektör, bir ortonormal tabandaki serisinin toplamıdır. Bu olgular, yaklaşım ve diferansiyel denklem sorularını doğrusal cebire dönüştürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- paralelkenar yasasıyla, bir normun bir iç çarpımdan gelip gelmediğine karar vermek;
- bir vektörü kapalı bir alt uzay ve onun ortogonal tümleyeni boyunca ayırmak ve Gram matrisiyle bir en iyi yaklaşım hesaplamak;
- sınırlı bir doğrusal fonksiyonelin vektörünü ve normunu bulmak;
- bir vektörü bir tam ortonormal sistemde açmak ve Parseval özdeşliğiyle serilerin toplamını bulmak;
- bir sınır değer problemini zayıf biçiminde, Lax-Milgram teoremi ve Galerkin yöntemiyle çözmek.

## Ön koşullar

A1 ve A2'den iç çarpım uzaylarını (@def:inner-product-space, @def:cip-hermitian-inner-product), Cauchy-Schwarz eşitsizliğini (@thm:cip-cauchy-schwarz), Gram-Schmidt yöntemini (@alg:gram-schmidt, @alg:cip-gram-schmidt), sonlu bir liste için Bessel eşitsizliğini (@prop:cip-bessel) ve Zorn lemmasını (@thm:fld-zorn) bilmeniz gerekir. N6'dan Riesz-Fischer teoremiyle birlikte $L^p$ uzaylarını (@thm:lsp-riesz-fischer), basamak fonksiyonlarının ve sürekli fonksiyonların yoğunluğunu (@thm:lsp-dense) ve izdüşüm teoremini (@thm:lsp-projection) bilmeniz gerekir. N6'dan ayrıca $L^2$ üzerinde bir fonksiyonelin Riesz temsilini (@prop:lsp-l2-functional) ve mutlak sürekli fonksiyonları (@def:ldiff-absolutely-continuous, @thm:ldiff-ftc) bilmeniz gerekir. N3'ten Weierstrass teoremini ve onun trigonometrik biçimini (@thm:sw-weierstrass, @cor:sw-trigonometric), ayrılabilir metrik uzayları (@def:mtop-separable) ve büzülme ilkesini (@thm:cmap-banach) bilmeniz gerekir. Legendre polinomlarının formülleri için N4 ve C1'e de bakın (@thm:frob-legendre-orthogonal, @eq:frob-legendre-norm, @eq:bap-legendre). Bölüm 1'den $\ell^p$, $c_{00}$ ve $C[0, 1]$ uzaylarını (@sec:bsp-examples) bilmeniz gerekir.

Bu bölümde $\mathbb{K}$ skaler cismi $\mathbb{R}$ ya da $\mathbb{C}$'dir. $\langle x, y \rangle$ iç çarpımı, A2'deki gibi $y$'ye göre doğrusal, $x$'e göre eşlenik doğrusaldır: $\langle c x, y \rangle = \overline{c} \langle x, y \rangle$. @sec:hilb-examples kısmındaki $H_0^1$ uzayı ve @sec:hilb-lax-milgram kısmındaki Lax-Milgram teoremi yalnızca gerçek skalerler kullanır.
