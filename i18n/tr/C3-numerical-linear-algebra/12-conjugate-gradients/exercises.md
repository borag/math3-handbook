---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/exercises.md
source_hash: "c74238a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cgm-hand {level=1}
$A = \begin{pmatrix} 4 & 1 \\ 1 & 3 \end{pmatrix}$ ve $b = (1, 2)^{\mathsf T}$ olsun.

1. @alg:cgm-cg algoritmasının iki adımını elle uygulayın. $\alpha_0 = 5/20$ ve $x_2 = (1/11, 7/11)^{\mathsf T}$ olduğunu gösterin.
2. $p_0^{\mathsf T} A p_1 = 0$ olduğunu kontrol edin.
3. @thm:cgm-lanczos-cg gereğince $J_2$ matrisini oluşturun ve özdeğerlerini $A$'nın özdeğerleriyle karşılaştırın.
:::

::: exercise exr:cgm-sigma {level=1}
$\kappa = 100$ için $\sigma = 9/11$ olduğunu gösterin. $1/T_1(\gamma)$ değerini bulun ve $2/(\sigma + \sigma^{-1})$ ile karşılaştırın.
:::

::: exercise exr:cgm-t3 {level=1}
$T_3(x) = 4x^{3} - 3x$ olduğunu gösterin. $[-1, 1]$ aralığındaki alternans noktalarını bulun ve bunları @fig:cgm-equioscillation içindeki gibi $[1, 10]$ aralığına taşıyın.
:::

::: exercise exr:cgm-gamma {level=2}
$1/T_k((\kappa + 1)/(\kappa - 1)) = 2/(\sigma^{k} + \sigma^{-k})$ eşitliğini doğrudan $T_k(\cosh t) = \cosh k t$ eşitliğinden gösterin.
:::

::: exercise exr:cgm-steps-100 {level=2}
$\kappa = 100$ ve $\varepsilon = 10^{-6}$ için @prop:cgm-steps önermesinin 80 adım istediğini, oysa $2\sigma^{k} \le \varepsilon$ eşitsizliğinin $k = 73$ için zaten sağlandığını ve $k = 72$ için sağlanmadığını gösterin.
:::

::: exercise exr:cgm-outliers-m {level=2}
@thm:cgm-outlier teoremini $b$'nin üstünde kalan $m$ özdeğere genişletin: bunların en çok $m$ adıma mal olduğunu gösterin. C1 (@exr:itm-cg-cluster) bu sayıyla karşılaşmıştı; burada onu ispatlıyoruz.
:::

::: exercise exr:cgm-small-outlier {level=2}
$\lambda_1 < a$ olsun ve diğer özdeğerler $[a, b]$ aralığında yer alsın. $\lVert e_k \rVert_A / \lVert e_0 \rVert_A \le \tfrac{b - \lambda_1}{\lambda_1} \cdot 2 \sigma_{b/a}^{k - 1}$ olduğunu gösterin ve gereken ek adım sayısını kestirin.
:::

::: exercise exr:cgm-cgnr {level=2}
Tekil değer ayrışımından yararlanarak $\kappa(A^{\mathsf T} A) = \kappa(A)^{2}$ olduğunu ve CGNR yönteminin hızının $1 - 2/(\kappa(A) + 1)$ olduğunu gösterin.
:::

::: exercise exr:cgm-conjugate {level=2}
@thm:cgm-lanczos-cg teoreminin ispatındaki $P_k^{\mathsf T} A P_k = D_k$ eşitliğini kullanarak @alg:cgm-cg algoritmasının $p_0, \dots, p_{k - 1}$ doğrultularının eşlenik doğrultular olduğunu gösterin. Eşlenik doğrultuların doğrusal bağımsız olduğunu gösterin.
:::

::: exercise exr:cgm-stop {level=2}
@eq:cgm-stop eşitsizliğini ispatlayın. $A = \operatorname{diag}(1, 100)$ ve $e = A^{-1} r$ için, $\lVert e \rVert_A = 1$ olan bir birim $r$ vektörü ve $\lVert e \rVert_A = 1/10$ olan bir birim $r$ vektörü bulun.
:::

::: exercise exr:cgm-minmax-unique {level=3}
@thm:cgm-chebyshev-minmax teoremindeki teklik ifadesini, 2. adımdaki gibi sıfırları sayarak ispatlayın. $[a, b]$ üzerinde $\lvert p \rvert \le M$ olsun ve $d = p^{*}_k - p$ polinomunun $\{0\} \cup [a, b]$ içinde katlılıklarıyla sayıldığında $k + 1$ sıfırı olduğunu gösterin.
:::

::: exercise exr:cgm-lanczos-cg {level=3}
@thm:cgm-lanczos-cg teoreminin 2. maddesini ve 1. maddedeki işaretleri ispatlayın. $v_{j + 1} = (-1)^j r_j / \lVert r_j \rVert$ eşitliğini ve @alg:cgm-cg algoritmasının indirgeme bağıntılarını kullanarak $A v_{j + 1}$ vektörünü $v_j, v_{j + 1}, v_{j + 2}$ cinsinden yazın.
:::

::: exercise exr:cgm-error-estimate {level=3}
@thm:cgm-error-estimate teoremini Gauss kuadratürüyle ispatlayın. $\lVert e_k \rVert_A^{2} = \lVert b \rVert^{2} \bigl( v_1^{\mathsf T} A^{-1} v_1 - e_1^{\mathsf T} J_k^{-1} e_1 \bigr)$ olduğunu ve $\lVert b \rVert^{2} e_1^{\mathsf T} J_k^{-1} e_1 = \sum_{j < k} \alpha_j \lVert r_j \rVert^{2}$ olduğunu gösterin.
:::

::: exercise exr:cgm-lsqr-cgls {level=3}
@eq:cgm-gkl bağıntısının ortonormal $u_j$ ve $v_j$ verdiğini ve @eq:cgm-gkl-relation bağıntısının sağlandığını ispatlayın. $B_k^{\mathsf T} B_k$ matrisinin, $A^{\mathsf T} b$ vektöründen başlayan $A^{\mathsf T} A$ için Lanczos matrisi olduğunu gösterin.
:::

::: exercise exr:cgm-hestenes {level=4 source=hestenes1952}
Hestenes ve Stiefel, CG yönteminin hatasının 2-normunda da azaldığını ispatladı: $r_k \ne 0$ olduğu sürece $\lVert e_{k + 1} \rVert < \lVert e_k \rVert$. [@hestenes1952] çalışmasını izleyerek bunu ispatlayın.
:::

::: exercise exr:cgm-greenbaum {level=4 source=greenbaum1989}
[@greenbaum1989] çalışmasını izleyerek, pertürbe edilmiş bir Lanczos indirgeme bağıntısının $k$ adımının, özdeğerleri $A$'nın özdeğerlerine yakın olan daha büyük bir matris için kesin bir Lanczos indirgeme bağıntısına devam ettirilebileceğini gösterin. Buradan @thm:cgm-greenbaum teoremini çıkarın.
:::

::: exercise exr:cgm-compute {level=2 compute=true}
`examples/C3/cg` programını ya da kendi programınızı kullanın. $m = 15, 31, 63, 127, 255$ için model problemde CG yöntemini enerji normunda $10^{-6}$ değerine kadar çalıştırın ve her adımda @cor:cgm-kappa-bound sonucundaki sınırı kontrol edin. Adım sayılarını $m$'ye karşı çizin ve sınırın verdiği adım sayısıyla karşılaştırın.
:::

::: exercise exr:cgm-lean {level=2 lean=true}
Lean ve Mathlib ile, derecesi en çok $n$ olan ve $[-1, 1]$ üzerinde $\lvert P(x) \rvert \le 1$ sağlayan gerçek bir $P$ polinomunun, $x \ge 1$ için $P(x) \le T_n(x)$ eşitsizliğini sağladığını ispatlayın. $k = 0$ ile `Polynomial.Chebyshev.eval_iterate_derivative_le_of_forall_abs_le_one` kullanın. Bu, @thm:cgm-chebyshev-minmax teoreminin teklik ispatındaki eşitsizliktir.
:::

::: lean exr:cgm-lean
:::

## Konuşalım

- @cor:cgm-kappa-bound sonucundaki sınır, $\kappa$'nın verebileceği en iyi sınırdır ve CG çoğu zaman bu sınırın verdiği adım sayısının yaklaşık yarısıyla yetinir. Bir hesaplama planlayan birine sınırı mı, yoksa ölçülmüş bir adım sayısını mı bildirirsiniz?
- Kayan noktalı aritmetikte CG, türetildiği özelliği kaybeder ve yine de yakınsar. Bu, kesin aritmetikteki ispatlar hakkında size ne söylüyor?
