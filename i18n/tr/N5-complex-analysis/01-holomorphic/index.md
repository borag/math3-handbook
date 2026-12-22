---
title: Karmaşık sayılar ve holomorf fonksiyonlar
source: content/N5-complex-analysis/01-holomorphic/index.md
source_hash: "526d694a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$z = x + iy$ karmaşık değişkeninin $f(z) = z^2$ fonksiyonu, düzlemin $(x, y) \mapsto (x^2 - y^2, 2xy)$ dönüşümüdür. @fig:hol-opening bu fonksiyonun kare bir ızgaraya ne yaptığını gösteriyor. Izgaranın doğruları parabollere gider ve paraboller hâlâ dik açıyla kesişir. Izgaranın her küçük karesi, eğri bir kareye gider. Bu eğri kare, döndürülmüş ve ölçeklenmiş bir kareye yakındır. Karmaşık türevi olan bir fonksiyonun belirtisi budur ve kitabın tamamı bu tür fonksiyonları inceler.

::: figure fig:hol-opening {fig=n5-hol-opening width=1}
(a) $z$-düzleminde $x = k/4$ ve $y = k/4$, $k = 0, \dots, 6$ doğrularından oluşan ızgara. (b) Izgaranın $z \mapsto z^2$ altındaki görüntüsü. $x = a$ doğrusu $u = a^2 - v^2/4a^2$ parabolüne, $y = b$ doğrusu $u = v^2/4b^2 - b^2$ parabolüne gider. $1 + i$ noktası $2i$ noktasına gider ve $x = 1$ ile $y = 1$ doğrularının görüntüleri burada dik açıyla kesişir.
:::

Bu bölümde karmaşık sayılar, döndüren ve ölçekleyen bir çarpımla birlikte gerçek sayı çiftleri olarak kurulur. Sonra sonsuzdaki bir nokta eklenerek düzlem kompakt bir küre yapılır. Ardından karmaşık türev, N1'deki fark bölümüyle ve karmaşık bir artımla tanımlanır. Türevin var olması Cauchy-Riemann denklemlerine denktir. Bu denklemler, gerçek türevin bir dönme ve bir ölçekleme olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- karmaşık sayılarla Kartezyen ve kutupsal biçimde hesap yapmak, bir sayının $n$. dereceden köklerini bulmak, modülün ve eşleniğin kurallarını kullanmak;
- $\mathbb{C}$'de neden bir sıralama olmadığını ve esas argümanın neden $\mathbb{C} \setminus \{0\}$ üzerinde sürekli olamayacağını açıklamak;
- düzlemi bir metrik uzay olarak kullanmak, bölgeleri tanımak ve bir bölgenin noktalarını çokgensel yollarla birleştirmek;
- stereografik izdüşümü ve kiriş uzaklığını hesaplamak ve çemberleri ile doğruları küre üzerinde çemberlere götürdüğünü ispatlamak;
- bir fonksiyonun nerede karmaşık türevlenebilir olduğuna Cauchy-Riemann denklemleriyle ya da $\partial / \partial \bar z$ Wirtinger türeviyle karar vermek;
- bir bölgede holomorf olan ve türevi sıfır, modülü sabit ya da gerçek kısmı sabit olan bir fonksiyonun sabit olduğunu ispatlamak;
- bir holomorf fonksiyonun ızgara görüntülerini ve seviye eğrilerini bir programla çizmek ve eğrilerin neden dik açıyla kesiştiğini açıklamak.

## Ön koşullar

N3'ten $\mathbb{R}^2$ içinde metrik uzayları, açık kümeleri, tamlığı, kompaktlığı ve bağlantılılığı bilmeniz gerekir (@def:ms-ball, @def:mtop-open-set, @prop:cmpl-rm-complete, @thm:cpt-heine-borel, @thm:mcon-open-path-connected). N2'den tam türevi ve Jacobi matrisini, sürekli kısmi türevleri, Schwarz teoremini ve harmonik fonksiyonları bilmeniz gerekir (@def:total-derivative, @thm:jacobian-represents-derivative, @thm:c1-implies-differentiable, @thm:schwarz, @def:harmonic). N1'den türevi ve kurallarını, ayrıca sinüs ve kosinüsü ve toplam formüllerini bilmeniz gerekir (@def:derivative, @thm:derivative-rules, @thm:chain-rule, @prop:elem-addition, @prop:elem-circle).
