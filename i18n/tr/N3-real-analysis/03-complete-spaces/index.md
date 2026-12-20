---
title: Tamlık ve tamlama
source: content/N3-real-analysis/03-complete-spaces/index.md
source_hash: "fea789b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rasyonel sayıların boşlukları vardır. $\sqrt 2$ sayısının $1$, $1.4$, $1.41$, $1.414$, $\dots$ ondalık yaklaşımları rasyoneldir ve bir yerden itibaren bunlardan herhangi ikisi istediğimiz kadar yakındır. Yine de hiçbir rasyonel sayı bunların limiti değildir, çünkü $\sqrt 2$ rasyonel değildir. N1'de tamlık aksiyomu bu boşlukları doldurur ve Cauchy ölçütü ondan çıkar: terimleri birbirine yaklaşan bir gerçek sayı dizisinin limiti vardır.

::: figure fig:cmpl-opening {fig=n3-cmpl-opening width=1}
$\sqrt 2$ sayısının ondalık yaklaşımları, art arda büyütmelerden oluşan bir çağlayan olarak. Her satır bir aralığı on parçaya böler ve $\sqrt 2$ sayısını içeren parçayı gölgeler, bir sonraki satır da bu parçayı büyütür. $1$, $1.4$, $1.41$, $1.414$ sol uçları rasyoneldir ve birbirine yaklaşır, ama yaklaştıkları nokta rasyonel değildir.
:::

Bu bölüm aynı soruyu her metrik uzayda sorar. Terimleri birbirine yaklaşan bir diziye Cauchy dizisi denir ve her Cauchy dizisinin yakınsadığı bir uzaya tam uzay denir. @fig:cmpl-opening ile gösterilen çağlayan, $\mathbb{Q}$'nun $\mathbb{Q}$ içinde limiti olmayan bir Cauchy dizisini gösterir. $\mathbb{R}^m$, $\ell^1$, $\ell^2$, $\ell^\infty$, $B(X)$ uzayları ve düzgün uzaklıkla $C[a, b]$ uzayı tamdır, $L^1$ uzaklığıyla $C[a, b]$ ise tam değildir. Tam bir uzayda, çapları $0$'a küçülen iç içe kapalı kümeler dizisinin tek bir ortak noktası vardır. Her metrik uzay, tamlaması denen tam bir uzayın içinde yoğun bir alt küme olarak yer alır ve düzgün sürekli bir dönüşüm tamlamaya genişler. $\mathbb{Q}$'nun tamlaması $\mathbb{R}$'dir. $\mathbb{Q}$'nun $p$-adik uzaklığa göre tamlaması ise yeni bir cisimdir: içinde $-1$'in bir karekökü olabilen $p$-adik sayılar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir metrik uzaydaki bir dizinin Cauchy dizisi olduğunu ispatlamak ve bir Cauchy dizisinin limiti olmadığını göstermek;
- bir metrik uzayın tam olup olmadığına karar vermek ve tam bir uzayın kapalı alt kümelerinin tam olduğunu kullanmak;
- $B(X)$, $C[a, b]$, $\ell^2$ ve $\ell^\infty$ uzaylarının tam olduğunu, $L^1$ uzaklığıyla $C[a, b]$ uzayının tam olmadığını ispatlamak;
- bir nokta bulmak için tam bir uzayda iç içe kapalı kümeleri kullanmak;
- bir metrik uzayın tamlamasını Cauchy dizilerinin sınıflarından kurmak ve düzgün sürekli dönüşümleri ona genişletmek;
- $p$-adik sayılarda bir karekökün basamaklarını hesaplamak.

## Ön koşullar

Bölüm 1'den metrik uzayları, sınırlı kümeleri, çapı, dizi uzaylarını, $B(X)$ uzayını, $L^1$ uzaklığını, $p$-adik uzaklığı ve izometrileri bilmeniz gerekir (@def:ms-metric-space, @def:ms-bounded, @def:ms-diameter, @def:ms-sequence-spaces, @thm:ms-uniform-distance, @prop:ms-l1-distance, @def:ms-p-adic, @def:ms-isometry). Bölüm 2'den limitleri, kapalı kümeleri ve dizilerini, kapanışları ve yoğun kümeleri bilmeniz gerekir (@def:mtop-limit, @thm:mtop-closed-sequential, @thm:mtop-closure-limits, @def:mtop-dense). N1'den gerçek sayıların Cauchy dizilerini ve Cauchy ölçütünü (@def:cauchy-sequence, @thm:cauchy-criterion), tamlık aksiyomunu (@def:reals-complete-field), iç içe aralıkları (@prop:reals-nested-intervals), düzgün sürekliliği (@def:uniformly-continuous) ve sürekli fonksiyonların düzgün limitlerini (@thm:uniform-limit-continuous) bilmeniz gerekir. F1'den denklik bağıntılarını ve bölüm kümelerini bilmeniz gerekir (@def:equivalence-relation, @def:quotient-set, @prop:well-defined-quotient-map).
