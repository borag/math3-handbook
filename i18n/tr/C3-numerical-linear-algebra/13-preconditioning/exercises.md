---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/13-preconditioning/exercises.md
source_hash: "e27d8756"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pcd-pcg-hand {level=1}
$A = \begin{pmatrix} 4 & 1 \\ 1 & 3 \end{pmatrix}$, $b = (1, 2)^{\mathsf T}$ ve $M = \operatorname{diag}(A)$ olsun.

1. @alg:pcd-pcg algoritmasının iki adımını elle uygulayın. $\alpha_0 = 19/23$ ve $x_2 = (1/11, 7/11)^{\mathsf T}$ olduğunu gösterin.
2. @prop:pcd-pcg önermesinin söylediği gibi $r_0^{\mathsf T} M^{-1} r_1 = 0$ olduğunu kontrol edin.
:::

::: exercise exr:pcd-scaling-2x2 {level=1}
$A = \begin{pmatrix} 100 & 1 \\ 1 & 1 \end{pmatrix}$ olsun. $\kappa(A) \approx 101.03$ olduğunu ve $D = \operatorname{diag}(A)$ için $\kappa(D^{-1/2} A D^{-1/2}) = 11/9 \approx 1.2222$ olduğunu gösterin. @thm:pcd-van-der-sluis teoremi, $A$'nın diğer her köşegen ölçeklemesi için ne söylüyor?
:::

::: exercise exr:pcd-ic0-tridiagonal {level=1}
Simetrik pozitif tanımlı bir üç köşegenli matrisin IC(0) ayrışımının, onun Cholesky ayrışımı olduğunu gösterin. Çarpanın hangi konumlarında dolgu oluşabilir?
:::

::: exercise exr:pcd-breakdown {level=1}
@eq:pcd-breakdown matrisinin IC(0) ayrışımını @alg:pcd-ic0 algoritmasıyla hesaplayın ve $3$, $5/3$, $3/5$ ile $-5$ pivotlarını doğrulayın. $(1, \sqrt{2}, 1, 0)^{\mathsf T}$ vektörünün, $A$'nın $3 - 2\sqrt{2} > 0$ özdeğerine ait bir özvektörü olduğunu kontrol edin.
:::

::: exercise exr:pcd-three-eigenvalues {level=2}
$n = 2$, $m = 1$, $A = I$ ve $B = (1, 0)$ olsun. @thm:pcd-saddle-three teoremindeki $K$, $S$ ve $P$ matrislerini yazın ve $P^{-1} K$ matrisinin özdeğerlerini doğrudan bulun. 1 özdeğerine hangi özvektör aittir?
:::

::: exercise exr:pcd-left-right {level=2}
1. $\lVert M^{-1} r_k \rVert \le \epsilon \lVert M^{-1} b \rVert$ ise $\lVert r_k \rVert \le \kappa(M) \, \epsilon \lVert b \rVert$ olduğunu gösterin.
2. $A = I$, $M = \operatorname{diag}(1, 2)$ ve $b = (1, 1)^{\mathsf T}$ olsun. Soldan ve sağdan ön koşullandırmayla ilk GMRES yaklaşık çözümünü bulun ve bunların farklı olduğunu gösterin.
:::

::: exercise exr:pcd-neumann {level=2}
$A$, pozitif köşegeni $D$ olan ve satırlara göre kesin olarak köşegen baskın bir matris, $D^{-1/2} A D^{-1/2} = I - B$ olsun. $\rho(B) < 1$ olduğunu, dolayısıyla @prop:pcd-neumann önermesinin uygulanabildiğini gösterin. $p_2$ için ön koşullandırıcı, $A$ ve $D$ cinsinden nedir?
:::

::: exercise exr:pcd-spai-columns {level=2}
@prop:pcd-spai-columns önermesini kendi sözlerinizle ispatlayın. $A = \operatorname{tridiag}(-1, 2, -1)$ ve $A$'nın deseni için, bir iç sütunda $\lvert J_j \rvert$ ve $\lvert I_j \rvert$ değerlerini bulun.
:::

::: exercise exr:pcd-split-symmetric {level=2}
$A$ ve $M = C C^{\mathsf T}$ simetrik pozitif tanımlı olsun. $C^{-1} A C^{-\mathsf T}$ matrisinin simetrik pozitif tanımlı olduğunu, buna karşılık $M^{-1} A$ matrisinin genelde simetrik olmadığını gösterin. $M^{-1} A$ matrisinin $\langle x, y \rangle_M = x^{\mathsf T} M y$ iç çarpımında öz-eşlenik olduğunu gösterin.
:::

::: exercise exr:pcd-ilu1-diagonal {level=2}
Doğal sıralamayla alınan $m \times m$ ızgaranın 5 noktalı matrisi için, ILU(1) ayrışımının $L$'ye $m - 1$ uzaklığında, $(m - 1)^{2}$ elemanlı bir köşegen daha eklediğini gösterin. @fig:pcd-ilu-pattern içindeki $225 - 176 = 49$ sayımını kontrol edin.
:::

::: exercise exr:pcd-equivalence-proof {level=3}
@thm:pcd-equivalence teoremini $M$'nin bir ayrışımını kullanmadan ispatlayın: $A x = \lambda M x$ genelleştirilmiş özdeğer problemini ve özvektörlerin $M$-ortonormal bir tabanını kullanın.
:::

::: exercise exr:pcd-van-der-sluis {level=3}
@thm:pcd-van-der-sluis teoremini ispatlayın. İspat, $A$'nın pozitif tanımlı olduğunu nerede, bir satırın en çok $q$ sıfırdan farklı eleman içerdiğini nerede kullanıyor?
:::

::: exercise exr:pcd-meijerink {level=3}
Pozitif köşegenli, kesin olarak köşegen baskın bir Z-matrisin ILU(0) ayrışımı için @thm:pcd-meijerink teoremini, her indirgenmiş matrisin kesin olarak köşegen baskın kaldığını göstererek ispatlayın.
:::

::: exercise exr:pcd-saddle-three {level=3}
@thm:pcd-saddle-three teoremini ispatlayın. Sonra bunun yerine $P = \operatorname{diag}(A, -S)$ alın ve $P^{-1} K$ matrisinin 1 ile $(1 \pm \sqrt{3} i)/2$ özdeğerlerine sahip olduğunu gösterin.
:::

::: exercise exr:pcd-mic-order {level=4 source=gustafsson1978}
Gustafsson'un değiştirilmiş eksik ayrışımlar üzerindeki analizini okuyun ve @thm:pcd-mic teoremindeki $c h^{2} \operatorname{diag}(A)$ pertürbasyonunun neden $\kappa(M^{-1} A) = O(h^{-1})$ verdiğinin ana hatlarını yazın. $L U e = A e$ satır toplamı koşulu nerede devreye giriyor?
:::

::: exercise exr:pcd-survey {level=4 source=benzi2002}
Benzi'nin ön koşullandırma teknikleri üzerine derlemesini okuyun. Bu bölümün ele almadığı iki ön koşullandırıcı seçin, örneğin çarpanlara ayrılmış yaklaşık tersler ya da çok düzeyli ILU, ve her birinin hangi matrisler için tasarlandığını söyleyin.
:::

::: exercise exr:pcd-compute {level=2 compute=true}
`examples/C3/precond` programını ya da kendi programınızı kullanın. $m = 15, 31, 63, 127$ olan model problem ve birlerden oluşan $b$ vektörü için, ön koşullandırıcı olmadan, Jacobi, $\omega_{\mathrm{opt}}$ değerinde SSOR, IC(0) ve MIC ile $10^{-8}$ doğruluğuna kadar gereken PCG adımlarını sayın. Her sayının $h^{-1}$ ile büyümesini bulun ve @fig:pcd-kappa-h ile @prop:cgm-steps sonuçlarıyla karşılaştırın.
:::

::: exercise exr:pcd-lean {level=2 lean=true}
Lean ve Mathlib ile $\varphi = (1 + \sqrt{5})/2$ sayısının $\varphi^{2} - \varphi - 1 = 0$ eşitliğini sağladığını, dolayısıyla @thm:pcd-saddle-three teoremindeki bir özdeğer olduğunu ispatlayın. `Real.sq_sqrt` ve `ring` kullanın.
:::

::: lean exr:pcd-lean
:::

## Konuşalım

- Adım sayısını yarıya indiren ama bir adımın maliyetini iki katına çıkaran bir ön koşullandırıcı hiçbir şey kazandırmaz. Kazancı kendi makinenizde nasıl ölçerdiniz ve bir meslektaşınıza neyi bildirirdiniz?
- @thm:pcd-saddle-three teoremi, kimsenin oluşturmadığı kesin Schur tümleyenini gerektirir. Böyle ideal bir sonucu bilmek yine de neden değerlidir?
