---
title: "Min-maks ilkesi"
source: content/N12-spectral-theory/09-min-max/index.md
source_hash: "dd242942"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$-\frac{d^2}{dx^2} + x^4$ operatörünün en küçük özdeğeri $1.0603620905$'tir ve bunun için bilinen bir formül yoktur. Form tanım kümesindeki her $u$ fonksiyonu $q(u)/\lVert u \rVert^2$ üst sınırını verir ve en iyi Gauss fonksiyonu $1.0817$ verir (@fig:mmax-opening). Bu bölüm böyle tahminleri teoremlere dönüştürür: esas spektrumun altındaki her özdeğer için üst sınırlar, alt sınırlar ve form olarak sıralanmış operatörlerin karşılaştırılması.

::: figure fig:mmax-opening {fig=n12-mmax-opening width=0.95}
(a) $-\frac{d^2}{dx^2} + x^4$ için $e^{-ax^2/2}$ Gauss fonksiyonunun $E(a) = \frac{a}{2} + \frac{3}{4a^2}$ Rayleigh bölümü, $a$'ya karşı; $a = 3^{1/3}$'teki $\frac34 \cdot 3^{1/3}$ minimumu, $1.0604$ gerçek değerinin (kesikli) üstündedir. (b) Aynısı hidrojen için: $\frac{3a}{2} - 2\sqrt{a/\pi}$; $-\frac{2}{3\pi}$ minimumu, $-\frac14$ temel durum enerjisinin (kesikli) üstündedir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- alttan sınırlı öz-eşlenik operatörler için min-maks ilkesini ifade edip ispatlamak ve onu formun bir öz tanım kümesiyle kullanmak;
- sıralı formların ve iç içe bölgelerin özdeğerlerini karşılaştırmak ve özdeğerleri Glazman lemmasıyla saymak;
- bir bölgenin sayma fonksiyonunu Dirichlet ve Neumann kıskacıyla sınırlamak;
- Rayleigh-Ritz yöntemiyle üst sınırlar, Temple eşitsizliğiyle alt sınırlar hesaplamak;
- bir potansiyelin bağlı durumlarının olup olmadığına ve kaç tane olduğuna karar vermek.

## Ön koşullar

Bölüm 4-7'den: spektral teorem (@thm:spub-spectral, @prop:spub-integral) ve kapalı formlar için temsil teoremi (@thm:qfrm-representation). Ayrıca bir kutunun Dirichlet ve Neumann Laplasyenleri (@def:qfrm-dirichlet-laplacian, @ex:qfrm-box, @prop:qfrm-neumann-box), KLMN teoremi ve Hardy eşitsizliği (@thm:krel-klmn, @thm:krel-hardy). Bölüm 8'den: esas spektrum (@def:essp-essential, @prop:essp-characterization, @thm:essp-schrodinger). N7'den: kompakt operatörler için min-maks ilkesi (@thm:cst-min-max). N8'den: $e^{-|x|}$'in dönüşümü (@ex:ftr-four) ve Plancherel teoremi (@thm:plch-plancherel).

Bölüm 8'in uzlaşımları geçerlidir: $\langle x, y \rangle$, $y$'ye göre doğrusaldır, $E$ ve $\mu_x$, $A$'nın ve $x$'in spektral ölçüleridir ve $H_0 = -\Delta$, $4\pi^2 |\xi|^2$ çarpanıdır. Alttan sınırlı $A$ için $q$ onun kapalı formu, $Q(A)$ da form tanım kümesidir (@thm:qfrm-representation).
