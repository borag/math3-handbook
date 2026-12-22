---
title: Üreten fonksiyonlar ve dönüşümler
source: content/P1-probability/09-generating-functions-and-transforms/index.md
source_hash: "e01668ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1873'te Francis Galton, aile adları hakkında bir soru sordu [@watson1875]. Bir adamın rastgele sayıda oğlu vardır ve her oğul adı sürdürür. Oğulların da kendi oğulları olur; bu oğulların sayısı aynı dağılıma uyar ve birbirinden bağımsızdır. Adın tükenme olasılığı nedir? @fig:gf-branching-tree, böyle bir ailenin beş kuşağını gösteriyor. Bazı kollar bir ya da iki kuşak sonra durur. Ad ancak en az bir kol sonsuza kadar sürerse yaşar.

::: figure fig:gf-branching-tree {fig=p1-branching-tree width=1}
Oğul sayısı için $p_0 = \frac14$, $p_1 = \frac14$, $p_2 = \frac12$ dağılımına sahip bir dallanma sürecinin soy ağacı. Her nokta bir adamdır ve ayrıtlar bir adamı oğullarına bağlar. $Z_0, Z_1, \ldots, Z_5$ kuşaklarının büyüklükleri 1, 2, 3, 3, 4 ve 6'dır. Duran kollar gridir. 5. kuşağa ulaşan kollar vurgu renginde gösterilmiştir.
:::

Bir kuşağın büyüklüğü, rastgele sayıda rastgele terimin toplamıdır ve dağılımını yazmak zordur. Henry William Watson daha iyi bir araç buldu. Oğul sayısının dağılımını tek bir fonksiyonda sakladı: $G(s) = p_0 + p_1 s + p_2 s^2 + \cdots$. O zaman $n$'inci kuşağın dağılımı $n$'inci yineleme olan $G(G(\cdots G(s)))$ içinde saklıdır ve tükenme olasılığı $G$'nin bir sabit noktasıdır. Bu bölüm iki olguyu da ispatlar ve tam cevabı verir. Her adamın tek bir oğlu olduğu durum dışında, ad ancak ve ancak bir adamın ortalama oğul sayısı en çok bir ise 1 olasılıkla tükenir.

Böyle bir fonksiyona üreten fonksiyon denir. Üreten fonksiyon bir dağılımı kuvvet serisine, bağımsız değişkenlerin toplamlarını çarpımlara, momentleri de türevlere dönüştürür. Değerleri $\{0, 1, 2, \ldots\}$ kümesinde olan değişkenler için olasılık üreten fonksiyon $\mathbb{E}[s^X]$'i kullanırız. Bütün gerçek değişkenler için moment üreten fonksiyon $\mathbb{E}[e^{tX}]$'i kullanırız. Bu fonksiyon 0 civarında sonluysa dağılımı belirler. Bu da bağımsız normal değişkenlerin toplamının normal, bağımsız Poisson değişkenlerinin toplamının Poisson olduğunu gösteren en kısa ispatları verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- klasik kesikli dağılımların olasılık üreten fonksiyonlarını hesaplamak ve bunlardan olasılıkları, beklenen değeri ve varyansı bulmak;
- üreten fonksiyonların çarpımları ve bileşkeleriyle, bağımsız değişkenlerin toplamının ve terim sayısı rastgele olan bir toplamın dağılımını bulmak;
- bir dallanma sürecini tanımlamak ve tükenme olasılığını bir üreten fonksiyonun en küçük sabit noktası olarak bulmak;
- moment üreten fonksiyonları hesaplamak ve momentleri bunların 0'daki türevlerinden elde etmek;
- bir toplamın dağılımını belirlemek için moment üreten fonksiyonun tekliğini kullanmak ve moment üreten fonksiyonun sonsuz olduğu dağılımları tanımak.

## Ön koşullar

Bölüm 1'den olasılığın sürekliliğini bilmeniz gerekir (@thm:continuity-of-probability). Bölüm 3 ve 4'ten olasılık kütle fonksiyonlarını, yoğunlukları, beklenen değeri, momentleri ve varyansı bilmeniz gerekir (@def:pmf, @def:density, @def:expectation-general, @def:moment, @prop:variance-formula). Bölüm 5'ten klasik kesikli dağılımları bilmeniz gerekir (@sec:dl-table). Bölüm 6'dan üstel, normal ve gama dağılımlarını, Bölüm 7'den bağımsız rastgele değişkenleri ve bir çarpımın beklenen değerini bilmeniz gerekir (@def:independent-random-variables, @thm:expectation-product-independent). Bölüm 8'den Wald özdeşliğini bilmeniz gerekir (@thm:wald-identity). Analiz dersinden kuvvet serilerini, yakınsaklık yarıçaplarını ve türevlerini (@def:power-series, @def:radius-of-convergence, @thm:power-series-differentiable), kuvvet serilerinin çarpımını (@prop:ps-product), ara değer teoremini (@thm:intermediate-value) ve ortalama değer teoremini (@thm:mean-value) bilmeniz gerekir.
