---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/09-classical-iteration/exercises.md
source_hash: "2a85ef3d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cit-omega-08 {level=1}
Tutarlı sıralı bir matrisin $G_J$ matrisinin özdeğerleri gerçektir ve $\rho_J = 0.8$'dir.

1. $\rho(G_{GS})$, $\omega_{\mathrm{opt}}$ ve $\rho(G_{\omega_{\mathrm{opt}}})$ değerlerini bulun.
2. Jacobi, Gauss-Seidel ve en iyi SOR için altı basamak doğruluğa gereken adım sayısını kestirin.
:::

::: exercise exr:cit-m-2x2 {level=1}
1. $A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ matrisinin @thm:cit-m-matrix içindeki üç yolla bir M-matris olduğunu gösterin.
2. Hangi $a \ge 0$ için $\begin{pmatrix} 2 & -a \\ -a & 2 \end{pmatrix}$ bir M-matristir?
:::

::: exercise exr:cit-richardson-19 {level=1}
Bir simetrik $A$ matrisinin özdeğerleri $[1, 9]$ aralığında yer alıyor ve 1 ile 9 da özdeğerler arasında.

1. En iyi Richardson adımını, spektral yarıçapı ve altı basamak doğruluğa gereken adım sayısını bulun.
2. $\alpha = 0.25$ ile ne olur?
:::

::: exercise exr:cit-line-numbers {level=1}
$m = 15$ olan model problem için nokta Jacobi, nokta Gauss-Seidel, satır Jacobi ve satır Gauss-Seidel yöntemlerinin spektral yarıçaplarını ve her birinin altı basamak doğruluğa gereken adım sayısını hesaplayın.
:::

::: exercise exr:cit-gs-square-2x2 {level=2}
$A = \begin{pmatrix} 1 & a \\ b & 1 \end{pmatrix}$ olsun.

1. $G_J$ ve $G_{GS}$ matrislerini hesaplayın ve her gerçek $a, b$ için $\rho(G_{GS}) = \rho(G_J)^{2}$ olduğunu gösterin.
2. Köşegeni sıfır olmayan, mertebesi 2 olan her matrisin tutarlı sıralı olduğunu gösterin.
:::

::: exercise exr:cit-tridiagonal {level=2}
$A$, köşegeni sıfır olmayan üç köşegenli bir matris olsun. $S = \operatorname{diag}(1, \alpha, \alpha^{2}, \dots, \alpha^{n-1})$ ile $J(\alpha) = S G_J S^{-1}$ olduğunu ve böylece $A$'nın tutarlı sıralı olduğunu gösterin. Köşegen blokları tersinir olan blok üç köşegenli bir matrisin, @exr:cit-block-young içindeki blok anlamında tutarlı sıralı olduğunu çıkarın.
:::

::: exercise exr:cit-property-a {level=2}
1. $m \times m \times m$ ızgarasının 7 noktalı matrisinin A özelliği taşıdığını gösterin.
2. Kare ızgaranın 9 noktalı matrisi her noktayı dört çapraz komşusuyla da birleştirir. Bu matrisin A özelliği taşımadığını gösterin.
:::

::: exercise exr:cit-dominant-m {level=2}
$A$, her $i$ için $a_{ii} > \sum_{j \ne i} \lvert a_{ij} \rvert$ koşulunu sağlayan bir Z-matris olsun. $A$'nın bir M-matris olduğunu ve $A$ için Jacobi ile Gauss-Seidel yöntemlerinin yakınsadığını gösterin.
:::

::: exercise exr:cit-chebyshev-omegas {level=2}
$\sigma > 1$ olsun ve $\omega_k$, @def:cit-chebyshev-iteration içindeki parametreler olsun.

1. $\sigma = 5/4$ için $\omega_2$, $\omega_3$ ve $\omega_4$ değerlerini kesir olarak hesaplayın.
2. $\omega_2 > \omega_3 > \dots$ olduğunu ve limitin $2/(1 + \sqrt{1 - \sigma^{-2}})$ olduğunu gösterin.
:::

::: exercise exr:cit-ssor-2x2 {level=2}
$A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ ve $\omega = 1$ olsun.

1. @prop:cit-ssor-split içindeki $M$ ve $N$ matrislerini hesaplayın.
2. $M^{-1} A$ matrisinin ve SSOR yineleme matrisinin özdeğerlerini bulun ve $\rho(G_{GS})$ ile karşılaştırın.
:::

::: exercise exr:cit-block-young {level=3}
$A$, köşegen blokları $D_i$ tersinir olan blok üç köşegenli bir matris olsun. $D$, $L$ ve $U$ de onun blok köşegen, blok alt ve blok üst kısımları olsun.

1. @thm:cit-young teoremini blok SOR için ispatlayın. Burada $G_J = D^{-1}(L + U)$ blok Jacobi matrisidir.
2. Izgara satırlarını blok alarak model problem için $m = 15$ iken satır SOR yönteminin $\omega_{\mathrm{opt}}$ ve $\rho$ değerlerini bulun ve nokta SOR ile karşılaştırın.
:::

::: exercise exr:cit-stein-rosenberg-pf {level=3}
@thm:cit-stein-rosenberg koşulları altında $\rho(G_J) \ge 1$ ise $\rho(G_{GS}) \ge \rho(G_J)$ olduğunu gösterin.
:::

::: exercise exr:cit-m-real-eigenvalues {level=3}
Bir Z-matrisin ancak ve ancak her gerçek özdeğeri pozitifse M-matris olduğunu gösterin.
:::

::: exercise exr:cit-chebyshev-optimal {level=3}
$0 < \lambda_{\mathrm{lo}} < \lambda_{\mathrm{hi}}$ olsun. @eq:cit-chebyshev-p içindeki $p_k$ polinomunun, $p(0) = 1$ koşulunu sağlayan ve derecesi en çok $k$ olan polinomlar arasında $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ üzerinde $\lvert p \rvert$ için en küçük maksimuma sahip tek polinom olduğunu gösterin.
:::

::: exercise exr:cit-ordering-vector {level=4 source=young1954}
Young, bir tam sayı vektörü $\gamma$ için şu koşulları verdi: $i \ne j$ iken $a_{ij} \ne 0$ ise $\lvert \gamma_i - \gamma_j \rvert = 1$ olsun; ayrıca $j < i$ iken $\gamma_j = \gamma_i - 1$, $j > i$ iken $\gamma_j = \gamma_i + 1$ olsun. Böyle bir vektöre $A$'nın sıralama vektörü dedi. Sıralama vektörü olan bir matrisin tutarlı sıralı olduğunu gösterin. Izgara karelerinden oluşan L biçimli bir bölgenin doğal sırayla 5 noktalı matrisi için bir sıralama vektörü bulun ve böyle bir bölge için $\omega_{\mathrm{opt}}$ değerini bir programla hesaplayın.
:::

::: exercise exr:cit-strict-comparison {level=4 source=varga2000}
$A = M_1 - N_1 = M_2 - N_2$, $A^{-1} > 0$, $N_1 \ne 0$, $N_1 \le N_2$ ve $N_1 \ne N_2$ olacak şekilde düzenli parçalanışlar olsun. Varga'nın kesin karşılaştırması olan $0 < \rho(M_1^{-1} N_1) < \rho(M_2^{-1} N_2) < 1$ eşitsizliğini ispatlayın. Buradan, 5 noktalı matris için satır Jacobi yönteminin nokta Jacobi yönteminden kesin olarak daha hızlı olduğunu çıkarın.
:::

::: exercise exr:cit-compute-omega {level=2 compute=true}
`examples/C3/classical` paketini ya da kendi programınızı kullanın. $m = 31$ olan model problem için $b$ birlerden oluşan vektör ve $x_0 = 0$ iken, $\omega = 1.70, 1.71, \dots, 1.95$ değerleri için SOR yöntemini bağıl artık en çok $10^{-6}$ olana kadar çalıştırın. Hangi $\omega$ en az adım ister? Sonucu @eq:cit-omega-opt içindeki $\omega_{\mathrm{opt}}$ ile karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:cit-lean-omega {level=2 lean=true}
Lean ve Mathlib ile, $0 \le \rho < 1$ olan her gerçek $\rho$ için $1 \le 2/(1 + \sqrt{1 - \rho^{2}}) < 2$ olduğunu ispatlayın. Böylece $\omega_{\mathrm{opt}}$, SOR yönteminin yakınsayabileceği aralıkta yer alır.
:::

::: lean exr:cit-lean-omega
:::

## Konuşalım

- $31 \times 31$ ızgarasında $\omega_{\mathrm{opt}}$ ile SOR 94 adım ister ve eşlenik gradyan yöntemi hiçbir parametre olmadan daha az adım ister. Klasik yöntemleri öğretmek için hâlâ bir neden var mı?
- En iyi $\omega$, nadiren bilinen $\rho_J$ değerine bağlıdır. Yineleme sürerken onu nasıl kestirirsiniz?
- Kırmızı-siyah Gauss-Seidel'in hızı doğal sıradakiyle aynıdır ama paralel çalışır. Çok çekirdekli bir bilgisayarda sıralamanın bedeli nedir?
- Küçük proje: model problem için düzgünleştirici olarak iki kırmızı-siyah Gauss-Seidel taraması kullanan bir çok ızgaralı V-döngüsü yazın ve $m = 15, 31, 63$ için adım sayısını sayın.
