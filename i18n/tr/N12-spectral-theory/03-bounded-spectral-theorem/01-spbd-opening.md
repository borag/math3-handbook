---
title: Özvektörsüz köşegen
source: content/N12-spectral-theory/03-bounded-spectral-theorem/01-spbd-opening.md
source_hash: "5c544f86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2[0, 1]$ üzerinde $(M_x f)(x) = x f(x)$ ile verilen $M_x$ çarpma operatörü sınırlı ve öz-eşleniktir, spektrumu $[0, 1]$'dir (@prop:sptr-multiplication). Özvektörü yoktur: hemen her yerde $x f(x) = \lambda f(x)$ ise sıfır ölçülü $\{ x = \lambda \}$ kümesinin dışında $f = 0$'dır, dolayısıyla $L^2$ içinde $f = 0$ olur. Yine de $M_x$, köşegen bir operatörün modelidir. “Köşegen elemanları”, her nokta için bir tane olmak üzere $x \in [0, 1]$ sayılarıdır; “taban” ise noktaların oluşturduğu kontinuumdur ve bu noktaların hiçbiri $L^2$'nin sıfırdan farklı bir fonksiyonunu taşımaz.

İkinci örnek ayrık bir örnektir. $\ell^2(\mathbb{Z})$ üzerinde şöyle alalım:
$$ (\Delta u)(n) = u(n + 1) + u(n - 1) - 2 u(n) , \qquad A = -\Delta . $$ {#eq:spbd-laplacian}
$u(n) \mapsto u(n \pm 1)$ kaydırmaları üniterdir, dolayısıyla $\lVert A \rVert \le 4$'tür; toplama indisinin kaydırılmasıyla $\langle u, A v \rangle = \langle A u, v \rangle$ olur, dolayısıyla $A$ öz-eşleniktir. $e^{in\theta}$ fonksiyonları, $d\theta / 2\pi$ ölçüsüyle $L^2(\mathbb{T})$'nin tam bir ortonormal sistemini oluşturur; dolayısıyla Parseval özdeşliği (@thm:hilb-parseval) gereğince
$$ (U u)(\theta) = \sum_{n \in \mathbb{Z}} u(n) e^{in\theta} $$
Fourier serisi, $\ell^2(\mathbb{Z})$'den $L^2(\mathbb{T}, d\theta / 2\pi)$ üzerine üniter bir dönüşümdür. $\sum_n u(n + 1) e^{in\theta} = e^{-i\theta} (U u)(\theta)$ olduğundan şu elde edilir:
$$ (U A u)(\theta) = (2 - e^{-i\theta} - e^{i\theta}) (U u)(\theta) = (2 - 2 \cos \theta) (U u)(\theta) . $$ {#eq:spbd-laplacian-symbol}
Demek ki $U A U^{-1}$, $g(\theta) = 2 - 2 \cos \theta$ ile çarpmadır. Spektrumu, $g$'nin $[0, 4]$ esas görüntüsüdür (@thm:ubd-multiplication-spectrum) ve özdeğeri yoktur, çünkü her $\{ g = \lambda \}$ düzey kümesinin en çok iki noktası vardır.

Özdeğerlerin yerini ne alır? $U \delta_0 = 1$ olan $\delta_0$ birim vektörünü alın. Her $p$ polinomu için şu geçerlidir:
$$ \langle \delta_0, p(A) \delta_0 \rangle = \int_{-\pi}^{\pi} p(2 - 2 \cos \theta) \, \frac{d\theta}{2\pi} = \int_0^4 p(\lambda) \, \frac{d\lambda}{\pi \sqrt{\lambda (4 - \lambda)}} . $$ {#eq:spbd-arcsine}
İkinci eşitlik için $(0, \pi)$ üzerinde $\lambda = 2 - 2 \cos \theta$ koyun. O zaman $d\lambda = 2 \sin \theta \, d\theta$ ve $\sin \theta = \frac12 \sqrt{\lambda (4 - \lambda)}$ olur; $(-\pi, 0)$ yarısı da aynı integrali verir. Yoğunluk, arksinüs yasasıdır (@fig:spbd-opening). Bu yoğunluk, bir matrisin özdeğerleri üzerinde bir vektörün $|\langle e_j, x \rangle|^2$ ağırlıklarının rolünü oynar ve @sec:spbd-borel kısmındaki anlamda $\delta_0$'ın spektral ölçüsüdür.

Demek ki “köşegen” iki anlama gelecek. Birincisi, $A$, @eq:spbd-laplacian-symbol eşitliğindeki gibi, bir çarpma operatörüne üniter olarak denktir (@sec:spbd-multiplication). İkincisi, değerleri ortogonal izdüşümler olan bir $E$ ölçüsü için $A = \int \lambda \, dE(\lambda)$'dır; bu, $\sum_j \lambda_j P_j$'nin sürekli benzeridir (@sec:spbd-theorem). İkisi de @eq:spbd-arcsine içindeki ölçülerden gelir.

::: check chk:spbd-opening
1. $\langle \delta_0, A^2 \delta_0 \rangle$'ı $A \delta_0$'dan, sonra bir kez de @eq:spbd-arcsine içindeki birinci integralden hesaplayın.
2. $U \delta_1$'i bulun. @eq:spbd-arcsine içindeki ölçü, $\delta_1$ için $\delta_0$ için olanla aynı mıdır?
:::
