---
title: Bağlantılılık
source: content/N3-real-analysis/06-connectedness/index.md
source_hash: "9e204352"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'deki ara değer teoremi, bir aralık üzerindeki sürekli bir fonksiyonun, kendi iki değeri arasındaki her değeri aldığını söyler. İspatı $\mathbb{R}$'nin tamlığını kullandı ve $[0, 1] \cup [2, 3]$ gibi boşluklu bir kümede teorem geçersizdir. Bu bölüm, teoremin arkasında aralığın hangi özelliğinin yattığını bulur. Bir uzay, ayrık ve boş olmayan iki açık kümeye ayrılmıyorsa bağlantılıdır, @fig:mcon-opening içindeki gibi.

::: figure fig:mcon-opening {fig=n3-mcon-opening width=1}
Solda, düzlemin bağlantılı bir $A$ kümesi. Sağda, iki parçadan oluşan bir $B$ kümesi. Kesikli çizgili $U$ ve $V$ diskleri açık ve ayrıktır ve her biri tek bir parçayı içerir, bu yüzden $B$'yi ikiye ayırırlar ve $B$ bağlantılı değildir.
:::

$\mathbb{R}$'nin bağlantılı alt kümeleri aralıklardır ve sürekli dönüşümler bağlantılı kümeleri bağlantılı kümelere götürür. Bu iki olgu birlikte her metrik uzayda ara değer teoremini verir. Her uzay, en büyük bağlantılı parçalarına, yani bileşenlerine ayrışır. $\mathbb{Q}$'da, Cantor kümesinde ve $\mathbb{Q}_p$'de bu parçalar tek noktalardır.

Özelliğin ikinci bir biçimi, herhangi iki noktanın bir yolla, yani $[0, 1]$ üzerinde tanımlı sürekli bir dönüşümle birleştirilmesini ister. Bu biçim daha güçlüdür ve iki biçim $\mathbb{R}^n$'nin açık kümeleri için birbirine uyar. Bölüm uygulamalarla biter: bağlantılılık, $\mathbb{R}$ ile $\mathbb{R}^2$ gibi uzayları ya da hiçbir homeomorfizmanın birbirine eşleyemeyeceği T, O ve X harflerini birbirinden ayırt eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin bağlantılı olup olmadığına karar vermek ve bağlantılı olmayan bir kümenin ayrışımını bulmak;
- $\mathbb{R}$'nin bağlantılı alt kümelerinin aralıklar olduğunu ispatlamak ve bundan ara değer teoremini çıkarmak;
- kümelerin bağlantılı olduğunu göstermek için görüntüleri, ortak noktalı birleşimleri ve kapanışları kullanmak;
- bir kümenin bileşenlerini ve sonlu bir kümenin ε-bileşenlerini bir programla bulmak;
- bağlantılı kümeleri yol bağlantılı kümelerden ayırt etmek, örnek olarak topoloğun sinüs eğrisini kullanmak;
- iki uzayın homeomorf olmadığını göstermek için bağlantılılığı ve kesim noktalarını kullanmak.

## Ön koşullar

Bölüm 2'den açık ve kapalı kümeleri, kapanışı ve bir alt uzayın açık kümelerini bilmeniz gerekir (@def:mtop-open-set, @def:mtop-closed-set, @def:mtop-closure, @thm:mtop-closure-limits, @prop:mtop-relatively-open). Bölüm 4'ten kompakt kümeleri ve Cantor kümesini bilmeniz gerekir (@def:cpt-compact, @thm:cpt-cantor-set). Bölüm 5'ten sürekli dönüşümleri ve homeomorfizmaları bilmeniz gerekir (@def:mcont-continuous, @thm:mcont-open-preimage, @def:mcont-homeomorphism, @def:mcont-topological-property). N1'den supremumu, aralıkları ve ara değer teoremini bilmeniz gerekir (@def:reals-supremum, @def:reals-interval, @thm:intermediate-value).
