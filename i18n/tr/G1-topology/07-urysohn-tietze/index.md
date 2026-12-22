---
title: Urysohn lemması ve Tietze genişleme teoremi
source: content/G1-topology/07-urysohn-tietze/index.md
source_hash: "01a21253"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayda, bir kapalı kümede $0$, başka bir kapalı kümede $1$ olan sürekli bir fonksiyonu bir formül verir. Normal uzayda uzaklık yoktur, ama yine de böyle fonksiyonlar vardır. @fig:ury-opening bu bölümün yöntemiyle piksellerden oluşan bir ızgara üzerinde kurulmuş bir fonksiyonu gösteriyor: renk, $A$ diskinde beyazdan başlar, $B$ kümesinin çevresinde en koyu tona ulaşır.

::: figure fig:ury-opening {fig=g1-ury-opening width=0.95}
Bir $A$ diskinde $f = 0$ ve küçük bir disk ile bir halkadan oluşan $B$ kümesinde $f = 1$ olan bir $f$ fonksiyonu. @alg:ury-dyadic programının $3$ derinliğindeki çıktısıdır. Her pikselin tonu, $0$ için beyazdan $1$ için en koyu tona kadar, değeri olan $k/8$'e göredir. $B$ kümesi gridir. Komşu iki piksel en fazla $1/8$ kadar farklıdır.
:::

Urysohn lemması, normal bir uzayda ayrık iki kapalı küme için böyle bir fonksiyon olduğunu söyler. Kümelerin açık kümelerle ayrılmasını fonksiyonlarla ayrılmaya dönüştürür ve böylece gerçek analizi genel topolojiye getirir. Bu bölümde ondan üç sonuç çıkar. Tietze teoremi, gerçek değerli sürekli fonksiyonları bir kapalı kümeden bütün uzaya genişletir. Birimin ayrışımları, bir fonksiyonu sonlu bir açık örtünün kümeleri üzerinde yaşayan parçalara böler ve her kompakt manifoldu bir $\mathbb{R}^N$ içine yerleştirir. Noktaların ve kapalı kümelerin ayırıcı fonksiyonları olduğu tam regüler uzaylar, tam olarak $[0, 1]^J$ küplerinin alt uzaylarıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dyadik rasyonel sayılarla indislenmiş iç içe bir açık küme ailesinden sürekli bir fonksiyon kurmak;
- Urysohn lemmasını ve karşıtını ispatlamak;
- normal bir uzayın kapalı kümelerinden sınırlı ve sınırsız sürekli fonksiyonları genişletmek;
- normal bir uzayda sonlu bir açık örtü için bir birimin ayrışımı kurmak ve bunu kompakt bir manifoldu $\mathbb{R}^N$ içine gömmek için kullanmak;
- bir uzayı metriklenebilir, normal, tam regüler, regüler, Hausdorff sırası içinde yerleştirmek ve her basamak için bir örnek vermek.

## Ön koşullar

N3'ten bir metrik uzaydaki $d(x, A)/(d(x, A) + d(x, B))$ fonksiyonunu ve metrik uzaylar için Tietze teoreminin ispatını bilmeniz gerekir (@prop:mcont-urysohn, @exr:mcont-tietze). F3'ten bir alıştırma için $\mathfrak{c}$ kardinalini bilmeniz gerekir (@prop:crd-continuum). Bölüm 1 ile 6 arasından kapanışları, bir noktada sürekliliği, alt taban testini, yapıştırma lemmasını, gömmeleri, çarpımları, kompakt Hausdorff uzaylarını ve normal uzayları bilmeniz gerekir (@def:tsp-closure, @def:tmap-continuous-at, @prop:tmap-subbasis-test, @thm:tmap-pasting, @def:tmap-embedding, @def:spq-product, @thm:tcpt-homeomorphism, @def:sax-normal, @prop:sax-regular-nbhd).
