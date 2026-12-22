---
title: "Primer ayrışım"
source: content/A7-commutative-algebra/04-primary-decomposition/index.md
source_hash: "351f2d09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}$ içinde $n \ge 2$ olan her $(n)$ ideali asal kuvvetlerinin bir kesişimidir ve parçalar biriciktir: $(360) = (8) \cap (9) \cap (5)$. A4, bir Noether halkasının bir idealinin yine primer ideallerin bir kesişimi olduğunu ispatladı. Ama $k[x, y]$ içinde $(x^2, xy)$ ideali hem $(x) \cap (x^2, y)$ hem de $(x) \cap (x^2, y + x)$'tir. Sıfır kümesi $x = 0$ doğrusudur ve ikinci parça, orijinde birçok yönü gösterebilen bir kalın noktadır (@fig:pdec-opening). Öyleyse ideal neyi belirler?

::: figure fig:pdec-opening {fig=a7-pdec-opening width=0.6}
$(x^2, xy)$'nin sıfır kümesi, düşey eksen olarak çizilen $x = 0$ doğrusudur. İdeal, orijinde bir koşul daha içerir: okun yönündeki türev orada sıfır olmalıdır. Bu kalın nokta, $(x^2, y)$ bileşenidir.
:::

Bu bölümün yanıtı iki kısımlıdır. Parçaların radikallerini ideal belirler: bunlar ilişkili asallardır, yani $A/I$'nın tek tek elemanlarının sıfırlayanları olarak ortaya çıkan asallardır. Sıfır bölenleri ve minimal asalları verirler. Minimal asallardaki parçalar da belirlidir, gömülü asallardaki parçalar ise değişebilir. Teori, bir Noether modülünün alt modüllerine genişler ve tek terimli idealler için tek bir özdeşlik bir ayrışımı hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir idealin primer olup olmadığına karar vermek ve bir asalın bir kuvveti primer olmadığında $\mathfrak{p}^{(n)}$ sembolik kuvvetini kullanmak;
- bir primer ayrışımı minimal yapmak ve radikallerinin yalnızca ideale bağlı olduğunu ispatlamak;
- $\mathbb{Z}/12$ ya da $k[x, y]/(x^2, xy)$ gibi bir modülün ilişkili asallarını bulmak ve sıfır bölenlerini bunlardan okumak;
- yalıtılmış asalları gömülü asallardan ayırt etmek ve bir ayrışımın hangi bileşenlerinin biricik olduğunu söylemek;
- bir Noether halkası üzerindeki sonlu üreteçli bir modülün alt modüllerini ayrıştırmak;
- $(xy, xz, yz)$ gibi bir tek terimli ideali, üreteçleri ayırarak, elle ya da programla ayrıştırmak.

## Ön koşullar

A4'ten [[primary-ideal|primer idealler]] ile Lasker-Noether teoremi, [[noetherian-ring|Noether halkaları]], [[noetherian-module|Noether modülleri]] ve [[monomial-ideal|tek terimli idealler]] (Bölüm 11) gerekir. A4'ten ayrıca [[zero-divisor|sıfır bölenler]] (Bölüm 1) ve [[unique-factorization-domain|tek türlü çarpanlama]] (Bölüm 4) gerekir. A2'den [[short-exact-sequence|kısa tam diziler]] (Bölüm 2) gerekir. Bu kitaptan [[radical-ideal|radikaller]], [[minimal-prime-ideal|minimal asallar]] ve [[irreducible-component|indirgenemez bileşenler]] (Bölüm 1) gerekir. Ayrıca bir modülün [[module-support|desteği]] ve [[module-annihilator|sıfırlayanı]] ile birlikte bir asalda [[ring-localization|yerelleştirme]] (Bölüm 2) ve Bölüm 3'ün zincir koşulları gerekir.
