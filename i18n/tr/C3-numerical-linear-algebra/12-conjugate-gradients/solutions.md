---
title: Çözümler
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/solutions.md
source_hash: "bbf071bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cgm-opening
1. Küçük $x$ için $\cot x \approx 1/x$ olur, bu yüzden $\sqrt{\kappa} \approx 2(m + 1)/\pi$ bulunur. @prop:cgm-steps gereğince adım sayısı $\sqrt{\kappa}$ gibi, yani $m$ gibi büyür.
2. $\sqrt{414.3} = 20.35$ ve $\sigma = 19.35/21.35 = 0.9063$.
3. Enerji normu $\lVert x^{*} - x \rVert_A$.
:::

::: answer chk:cgm-derivation
1. $y \ne 0$ için $y^{\mathsf T} J_k y = \lVert V_k y \rVert_A^{2} > 0$ olur. Bu yüzden $J_k y_k = \lVert b \rVert e_1$ sisteminin tek bir çözümü vardır ve $L D L^{\mathsf T}$ ayrışımı mevcuttur.
2. $p_k = r_k + \beta_{k - 1} p_{k - 1}$ ve $r_k \perp p_{k - 1} \in \mathcal{K}_k$ olduğundan $p_k^{\mathsf T} r_k = r_k^{\mathsf T} r_k$ olur.
3. İki eşlenik doğrultu düzlemi gerer ve @prop:cgm-conjugate-directions bu düzlem üzerindeki minimumu verir.
:::

::: answer chk:cgm-polynomial
1. $p(\lambda) = 1 - \lambda q(\lambda)$.
2. Büyük olanlar: terimleri küçük $c_i^{2}$ ağırlıklarını taşır.
3. $\delta_1 = v_1^{\mathsf T} A v_1 = 4$ olduğundan $p_1(\lambda) = 1 - \lambda/4$ olur ve bu $\alpha_0 = 1/4$ ile uyuşur.
:::

::: answer chk:cgm-chebyshev
1. $x_j = 5 - 4 \cos(j\pi/2)$: 1, 5, 9. $\gamma = 5/4$ ile $T_2(\gamma) = 2\gamma^{2} - 1 = 17/8$ ve $M = 8/17$ bulunur.
2. O zaman 0, $(a, b)$ içindeki $k$ sıfırdan biri değildir, bu yüzden $d$ polinomunun $k + 1$ farklı sıfırı vardır.
3. @eq:cgm-cosh eşitliğinin iki terimi de $\gamma$ noktasında pozitiftir ve birincisi $\sigma^{-k}$'dır.
:::

::: answer chk:cgm-superlinear
1. $1 - x/\lambda_n$ çarpanı $\lambda_n$'yi yok eder ve $[a, b]$ üzerinde büyüklüğü en çok 1'dir.
2. $(10 - 0.1)/0.1 = 99$.
3. Pürüzsüz bir başlangıç, büyük özdeğerler doğrultusunda küçük bileşenlere sahiptir ve küçük özdeğerler $\lambda_1$ aracılığıyla $\kappa$'yı belirler.
:::

::: answer chk:cgm-finite
1. Ritz değerleri önce özdeğerlerin birbirinden uzak olduğu yerde, yani büyük uçta yakınsar.
2. Her $\alpha_j \lVert r_j \rVert^{2}$ terimi pozitiftir ve toplam yalnızca $\lVert e_{k + d} \rVert_A^{2} \ge 0$ kadar eksik kalır.
3. $\lVert e \rVert_A^{2} = r^{\mathsf T} A^{-1} r$ olur ve $A^{-1}$'in özdeğerleri $[1/\lambda_n, 1/\lambda_1]$ aralığındadır.
:::

::: answer chk:cgm-normal
1. @eq:cgm-ls-pythagoras eşitliğinden ikisi bir sabit kadar farklıdır.
2. Hız $\kappa^{2} = 100$ için olandır, bu yüzden $\tfrac12 (10 + 1) \ln(2 \cdot 10^{6})$ değeri yukarı yuvarlanarak 80 olur.
3. $B_k^{\mathsf T} B_k = V_k^{\mathsf T} A^{\mathsf T} A V_k$ simetriktir ve bir alt ile bir üst iki köşegenli matrisin çarpımı üç köşegenlidir.
:::

## Alıştırmalar

::: solution exr:cgm-hand
1. $r_0 = p_0 = (1, 2)$, $A p_0 = (6, 7)$, $\alpha_0 = 5/20 = 1/4$, $x_1 = (1/4, 1/2)$, $r_1 = (-1/2, 1/4)$. Sonra $\beta_0 = 1/16$, $p_1 = (-7/16, 3/8)$, $A p_1 = (-11/8, 11/16)$, $\alpha_1 = 4/11$ ve $x_2 = (1/11, 7/11)$.
2. $(1, 2) \cdot (-11/8, 11/16) = 0$.
3. $\delta_1 = 4$, $\eta_1 = \sqrt{\beta_0}/\alpha_0 = 1$, $\delta_2 = 11/4 + 1/4 = 3$. Bu yüzden $J_2 = A$ olur ve özdeğerleri $(7 \pm \sqrt{5})/2$'dir; sonlanma da bunu gerektirir.
:::

::: solution exr:cgm-sigma
$\sqrt{\kappa} = 10$ için $9/11$ bulunur. $T_1(\gamma) = \gamma = 101/99$ ve $2/(9/11 + 11/9) = 198/202 = 99/101$.
:::

::: solution exr:cgm-t3
$\cos 3t = 4 \cos^{3} t - 3 \cos t$. $\cos(j\pi/3)$ noktaları $1, \tfrac12, -\tfrac12, -1$'dir ve değerleri $1, -1, 1, -1$'dir. $x = 5.5 - 4.5 y$ dönüşümü bunları 1, 3.25, 7.75 ve 10'a götürür.
:::

::: solution exr:cgm-gamma
$\gamma = \cosh t$ olsun. İspatın 4. adımı $e^{t} = \gamma + \sqrt{\gamma^{2} - 1} = 1/\sigma$ verir, bu yüzden $T_k(\gamma) = \cosh k t = (\sigma^{-k} + \sigma^{k})/2$.
:::

::: solution exr:cgm-steps-100
$\tfrac12 \cdot 11 \cdot \ln(2 \cdot 10^{6}) = 79.8$. $\ln(11/9) = 0.20067$ ile $2\sigma^{73} = 8.7 \cdot 10^{-7}$ ve $2\sigma^{72} = 1.06 \cdot 10^{-6}$.
:::

::: solution exr:cgm-outliers-m
$m$ aykırı değer $\lambda_i$ üzerinden $q(x) = \prod_{i} (1 - x/\lambda_i) \, p^{*}_{k - m}(x)$ alın. Her çarpan $[a, b]$ üzerinde $(0, 1)$ içindedir, bu yüzden sınır $1/T_{k - m}(\gamma)$ olur.
:::

::: solution exr:cgm-small-outlier
$q(x) = (1 - x/\lambda_1) p^{*}_{k - 1}(x)$ ile $[a, b]$ üzerinde $\lvert 1 - x/\lambda_1 \rvert \le (b - \lambda_1)/\lambda_1$ olur. Bu çarpan yaklaşık $\ln((b - \lambda_1)/\lambda_1) / \ln(1/\sigma_{b/a})$ adıma mal olur; @fig:cgm-outliers içinde bu yaklaşık 11'dir.
:::

::: solution exr:cgm-cgnr
$A = U \Sigma V^{\mathsf T}$ için $A^{\mathsf T} A = V \Sigma^{2} V^{\mathsf T}$ olur. $\sqrt{\kappa(A^{\mathsf T} A)} = \kappa(A)$ ile @eq:cgm-sigma eşitliği $(\kappa - 1)/(\kappa + 1) = 1 - 2/(\kappa + 1)$ verir.
:::

::: solution exr:cgm-conjugate
İspattaki $x_{j + 1} = x_j + \zeta_{j + 1} \tilde p_{j + 1}$ ifadesini $x_{j + 1} = x_j + \alpha_j p_j$ ile karşılaştırın. Böylece $p_j$, $\tilde p_{j + 1}$'in bir katıdır ve $P_k^{\mathsf T} A P_k = D_k$ köşegendir. $\sum c_j p_j = 0$ ise $p_i^{\mathsf T} A$ ile çarpınca $c_i p_i^{\mathsf T} A p_i = 0$ elde edilir, yani $c_i = 0$.
:::

::: solution exr:cgm-stop
@sec:cgm-finite kısmındaki üçüncü soru gereğince $\lVert e_k \rVert_A \le \lVert r_k \rVert / \sqrt{\lambda_1}$ ve $\lVert e_0 \rVert_A \ge \lVert r_0 \rVert / \sqrt{\lambda_n}$ olur. Bölün. $r = (1, 0)$ için $\lVert e \rVert_A = 1$; $r = (0, 1)$ için $\lVert e \rVert_A = 1/10$.
:::

::: solution exr:cgm-minmax-unique
Her $x_j$ noktasında $(-1)^j d(x_j) \ge 0$ olur, bu yüzden $d$ polinomunun her $[x_{j - 1}, x_j]$ aralığında bir sıfırı vardır. İç bir $x_j$ noktasında $d(x_j) = 0$ ise $p^{*}_k$ ve $p$ orada yerel ekstremuma sahiptir, bu yüzden $d'(x_j) = 0$ olur ve sıfır iki katlıdır. Bu biçimde sayınca $d$ polinomunun $[a, b]$ içinde katlılıkla sayılmış $k$ sıfırı vardır ve $d(0) = 0$ bunu $k + 1$ yapar. Demek ki $d = 0$.
:::

::: solution exr:cgm-lanczos-cg
@alg:cgm-cg algoritmasından $A p_j = (r_j - r_{j + 1})/\alpha_j$ ve $A r_j = A p_j - \beta_{j - 1} A p_{j - 1}$ olur; dolayısıyla şu eşitlik elde edilir:
$$ A r_j = -\frac{r_{j + 1}}{\alpha_j} + \Bigl( \frac{1}{\alpha_j} + \frac{\beta_{j - 1}}{\alpha_{j - 1}} \Bigr) r_j - \frac{\beta_{j - 1}}{\alpha_{j - 1}} r_{j - 1} . $$
$\rho_j = \lVert r_j \rVert$ olmak üzere $r_j = (-1)^j \rho_j v_{j + 1}$ alın. $v_{j + 2}$ ve $v_j$ katsayıları $\rho_{j + 1}/(\alpha_j \rho_j) = \sqrt{\beta_j}/\alpha_j$ ve $\sqrt{\beta_{j - 1}}/\alpha_{j - 1}$ olur; ikisi de pozitiftir. Bu, $v_1$'den başlayan Lanczos indirgeme bağıntısıdır ve pozitif $\eta_j$ ile tektir.
:::

::: solution exr:cgm-error-estimate
$e_0 = e_k + x_k$ ve $x_k^{\mathsf T} A e_k = x_k^{\mathsf T} r_k = 0$ olduğundan $\lVert e_k \rVert_A^{2} = \lVert e_0 \rVert_A^{2} - \lVert x_k \rVert_A^{2}$ olur. Burada $\lVert e_0 \rVert_A^{2} = b^{\mathsf T} A^{-1} b$ ve $\lVert x_k \rVert_A^{2} = y_k^{\mathsf T} J_k y_k = \lVert b \rVert^{2} e_1^{\mathsf T} J_k^{-1} e_1$ olur; bu, $f(\lambda) = 1/\lambda$ için @thm:arn-gauss-quadrature teoremindeki Gauss kuralıdır. Ayrıca $x_k = \sum_{j < k} \alpha_j p_j$ ve $p_j$ eşlenik olduğundan $\lVert x_k \rVert_A^{2} = \sum_{j < k} \alpha_j^{2} p_j^{\mathsf T} A p_j = \sum_{j < k} \alpha_j \lVert r_j \rVert^{2}$ olur. $k$ ve $k + d$ için bulunan formülleri birbirinden çıkarın.
:::

::: solution exr:cgm-lsqr-cgls
Lanczos'taki gibi tümevarım: $A^{\mathsf T} u_j = \mu_j v_j + \nu_j v_{j - 1}$ olduğundan $u_{j + 1}^{\mathsf T} u_j = (v_j^{\mathsf T} A^{\mathsf T} u_j - \mu_j)/\nu_{j + 1} = 0$ olur; daha eski vektörler de aynı biçimde düşer. @eq:cgm-gkl-relation eşitliğinin $j$. sütunu birinci indirgeme bağıntısıdır. Sonra $B_k^{\mathsf T} B_k = V_k^{\mathsf T} A^{\mathsf T} A V_k$ olur ve $V_k$, @thm:cgm-lsqr-cgls ispatındaki üç terimli indirgeme bağıntısından gelir.
:::

::: solution exr:cgm-hestenes
@alg:cgm-cg üzerinde tümevarım $p_j = \lVert r_j \rVert^{2} \sum_{i \le j} r_i / \lVert r_i \rVert^{2}$ verir, bu yüzden bütün $i, j$ için $p_i^{\mathsf T} p_j > 0$ olur. Sonlanma ile $e_k = \sum_{j \ge k} \alpha_j p_j$ olur. Sonra $\lVert e_k \rVert^{2} - \lVert e_{k + 1} \rVert^{2} = \alpha_k p_k^{\mathsf T} (e_k + e_{k + 1})$ olur; bu pozitif terimlerin toplamıdır.
:::

::: solution exr:cgm-greenbaum
Hesaplanan indirgeme bağıntısını küçük bir pertürbasyonla kesin Lanczos olarak yazın. Onu $k$. adımın ötesinde, öncekilere ortogonal vektörlerle durana kadar sürdürün; sonuç kesin bir üç köşegenli $\hat J$ olur. Paige'in analizi $\hat J$'nin özdeğerlerini $A$'nınkilerin yakınına yerleştirir. $\hat J$ üzerinde $e_1$'den başlayan CG, hesaplanan katsayıları yeniden üretir.
:::

::: solution exr:cgm-compute
`PoissonKappa` ve `ChebyshevBound` ile `CG` eğrileri verir. Adım sayısı, $\sqrt{\kappa}$ gibi, $m$ ile yaklaşık iki katına çıkar: ilk üç ızgara için 42, 83 ve 166, @fig:cgm-opening içindeki gibi. Sınır yaklaşık $1.8$ katı kadar adım ister.
:::

::: solution exr:cgm-lean
```lean
import Mathlib

open Polynomial Polynomial.Chebyshev

example {n : ℕ} {P : ℝ[X]} {x : ℝ} (hx : 1 ≤ x) (hdeg : P.degree ≤ n)
    (hbnd : ∀ y ∈ Set.Icc (-1 : ℝ) 1, |P.eval y| ≤ 1) :
    P.eval x ≤ (T ℝ n).eval x := by
  simpa using eval_iterate_derivative_le_of_forall_abs_le_one (k := 0) hx hdeg hbnd
```
:::
