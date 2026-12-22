---
title: Klasik yinelemeli yöntemler
source: content/C3-numerical-linear-algebra/09-classical-iteration/index.md
source_hash: "a9306361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$31 \times 31$ ızgarasında Jacobi yinelemesi, 5 noktalı sistemin artığını $10^{6}$'da birine indirmek için 2825 adım ister. Gauss-Seidel 1414 adım ister. En iyi parametreyle SOR 94 adım, Jacobi'nin Chebyshev hızlandırması ise 147 adım ister. @fig:cit-opening dört yöntemin geçmişini gösteriyor.

::: figure fig:cit-opening {fig=c3-cit-opening width=0.85}
$31 \times 31$ ızgarasının 5 noktalı matrisi için dört yöntemin $\lVert b - A x_k \rVert / \lVert b \rVert$ bağıl artığı; $n = 961$, $b$ birlerden oluşan vektör, $x_0 = 0$ ve eksenler logaritmik. Her eğri $10^{-6}$'da durur: $\omega = 1.8215$ ile SOR 94 adımda, Chebyshev hızlandırması 147 adımda, Gauss-Seidel 1414 adımda ve Jacobi 2825 adımda.
:::

C1 bu yöntemleri tanıttı ve model problemdeki hızlarını doğrudan bir hesapla buldu. Bu bölüm, bu sayıların arkasındaki genel teoriyi verir. M-matrisler ve düzenli parçalanışlar, Jacobi ve Gauss-Seidel'in neden yakınsadığını ve Gauss-Seidel'in neden daha hızlı olduğunu açıklar. Young'ın teorisi, tutarlı sıralı her matris için en iyi SOR parametresini bulur. Chebyshev polinomları, gerçek spektrumlu her yinelemeyi hızlandırır. Programlar `examples/C3/classical/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir M-matrisi tanımak ve tersinin negatif olmadığını ispatlamak;
- bir düzenli parçalanışın ancak ve ancak $A^{-1} \ge 0$ olduğunda yakınsadığını ispatlamak ve iki parçalanışı karşılaştırmak;
- Stein-Rosenberg teoremini ifade etmek ve ispatlamak;
- SOR ile Jacobi'nin özdeğerleri arasındaki Young bağıntısını ispatlamak ve en iyi $\omega$ değerini bulmak;
- bir yinelemeyi Chebyshev polinomlarıyla hızlandırmak ve hızını bulmak;
- SSOR, satır Jacobi ve satır Gauss-Seidel yöntemlerini kullanmak ve klasik yöntemlerin neden pürüzsüz bir hata bıraktığını söylemek.

## Ön koşullar

C1'den: [[matrix-splitting|matris parçalanışları]] (@def:itm-splitting) ve yakınsamaları (@thm:itm-splitting-converges), [[jacobi-iteration|Jacobi]], [[gauss-seidel-iteration|Gauss-Seidel]] ve [[successive-over-relaxation|SOR]] (@def:itm-sor), [[discrete-laplacian|ayrık Laplasyen]] ve özdeğerleri (@prop:itm-laplacian-eigen) ve Chebyshev polinomları (@def:bap-chebyshev-t). A2'den: [[spectral-radius|spektral yarıçap]], Gelfand formülü (@thm:man-gelfand) ve Perron-Frobenius teoremi (@thm:man-perron-frobenius).
