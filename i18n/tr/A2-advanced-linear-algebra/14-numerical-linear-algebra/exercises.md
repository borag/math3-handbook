---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/exercises.md
source_hash: "3618513e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:nla-epsilon {level=1}
1. `float32` biçimi 24 ikili basamak, `bfloat16` biçimi 8 ikili basamak saklar. Her biri için $\varepsilon_{\mathrm{mach}}$ ve $u$ değerlerini ve vaat ettikleri doğru ondalık basamak sayısını bulun.
2. `float64` biçiminde $\operatorname{fl}(1 + u)$ nedir? Tam ortada kalma durumu için @rem:num-ieee içindeki kuralı kullanın.
3. $\varepsilon_{\mathrm{mach}}$, $\operatorname{fl}(1 + x) > 1$ olan en küçük $x > 0$ sayısı mıdır?
:::

::: exercise exr:nla-hessenberg-3 {level=1}
$A = \begin{bmatrix} 1 & 2 & 1 \\ 3 & 1 & 1 \\ 4 & 0 & 2 \end{bmatrix}$ olsun. 2 ve 3 numaralı koordinatlarda etki eden ve $(3, 4)$ vektörünü $(-5, 0)$ vektörüne götüren $P$ yansımasını bulun ve $Q = \operatorname{diag}(1, P)$ için $H = Q^{\mathsf T} A Q$ matrisini hesaplayın. $H$ matrisinin üst Hessenberg olduğunu ve izinin $A$'nın izine eşit olduğunu kontrol edin.
:::

::: exercise exr:nla-wilkinson-matrix {level=1}
@prop:nla-growth içindeki $W_4$ matrisine kısmi pivotlamalı yok etmeyi elle uygulayın. Her adımdan sonra matrisi yazın ve $U$ ile $\rho_4$ değerlerini bulun.
:::

::: exercise exr:nla-krylov-dim {level=1}
$A = \operatorname{diag}(1, 2, 3)$ ve $b = (1, 1, 0)$ olsun. $k = 1, 2, 3$ için $\mathcal{K}_k(A, b)$ uzayını bulun. Boyutun neden 2'de durduğunu ve $Ax = b$ sistemine uygulanan eşlenik gradyan yönteminin neden iki adımda bittiğini açıklayın.
:::

::: exercise exr:nla-qr-by-hand {level=2}
$H = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ olsun; özdeğerleri $3$ ve $-1$'dir.

1. $s = 0$ ile bir QR adımı yapın. $(2, 1)$ elemanı nasıl değişti?
2. $s = h_{22} = 1$ Rayleigh kaydırmasının $H' = H$ verdiğini, yani adımın hiçbir şey yapmadığını gösterin.
3. Bir özdeğer olan $s = 3$ kaydırmasıyla bir adım yapın. $h'_{21}$ ve $h'_{22}$ nedir?
:::

::: exercise exr:nla-cg-two-steps {level=2}
$A = \begin{bmatrix} 4 & 1 \\ 1 & 3 \end{bmatrix}$ ve $b = (1, 2)$ için $Ax = b$ sistemine eşlenik gradyan yöntemini elle uygulayın. $r_1 \perp r_0$, $p_1^{\mathsf T} A p_0 = 0$ ve $x_2 = A^{-1} b$ olduğunu kontrol edin.
:::

::: exercise exr:nla-outer-product {level=2}
`float64` biçiminde $\varepsilon = 2^{-52}$ ve $x = y = (1, 1 + \varepsilon)$ olsun. $\operatorname{fl}(x y^{\mathsf T})$ matrisini eleman eleman hesaplayın ve rankının 2 olduğunu gösterin. Dış çarpımın neden her elemanda küçük bir bağıl hatayla hesaplandığını ama yine de geriye doğru kararlı olmadığını açıklayın.
:::

::: exercise exr:nla-ritz-bounds {level=2}
$A$ simetrik olsun ve $\theta^{(k)}_{\max}$, kesin aritmetikte $k$ Lanczos adımından elde edilen $T_k$ matrisinin en büyük özdeğeri olsun. $\theta^{(k)}_{\max} \le \theta^{(k + 1)}_{\max} \le \lambda_{\max}(A)$ olduğunu gösterin.
:::

::: exercise exr:nla-qr-power {level=2}
$H_0 = A$, $H_{k - 1} = Q_k R_k$ ve $H_k = R_k Q_k$ olsun. $\bar{Q}_k = Q_1 \cdots Q_k$ ve $\bar{R}_k = R_k \cdots R_1$ olmak üzere $H_k = \bar{Q}_k^{\mathsf T} A \bar{Q}_k$ ve $A^k = \bar{Q}_k \bar{R}_k$ olduğunu tümevarımla gösterin.
:::

::: exercise exr:nla-rsvd-exact {level=2 compute=true}
`examples/A2/rsvd` içindeki `Test` ile, tekil değerleri $1, \frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \frac{1}{16}$ olan, rankı 5 olan $300 \times 200$ boyutlu bir matris kurun. `RangeFinder` fonksiyonunu $\ell = 4, 5, 8$ için çalıştırın ve `Error` değerini yazdırın. Üç sayıyı açıklayın.
:::

::: exercise exr:nla-tridiagonal {level=3}
$A$ gerçek simetrik olsun. $A$'nın Hessenberg biçiminin simetrik ve üç köşegenli olduğunu, bir QR adımından sonra da simetrik ve üç köşegenli kaldığını gösterin. Bir adımın maliyetinin $O(n)$ işlem olduğu sonucunu çıkarın.
:::

::: exercise exr:nla-shift-exact {level=3}
$H$ indirgenmemiş bir üst Hessenberg matrisi ve $s$, $H$ matrisinin bir özdeğeri olsun. Bu kaydırmayla yapılan @thm:nla-qr-step QR adımında $h'_{n, n - 1} = 0$ ve $h'_{nn} = s$ olduğunu gösterin.
:::

::: exercise exr:nla-lanczos-from-arnoldi {level=3}
Simetrik bir $A$ için @eq:nla-lanczos bağıntısını Arnoldi yönteminden türetin ve $\alpha_j = q_j^{\mathsf T} A q_j$ ile $\beta_j = \lVert A q_j - \alpha_j q_j - \beta_{j - 1} q_{j - 1} \rVert_2$ olduğunu gösterin.
:::

::: exercise exr:nla-cg-chebyshev {level=3}
$T_k$, $T_k(\cos t) = \cos kt$ olan Chebyshev polinomu olsun. @eq:nla-cg-bound içindeki ikinci eşitsizliği ispatlamak için $p(\lambda) = T_k\bigl((\lambda_{\max} + \lambda_{\min} - 2\lambda)/(\lambda_{\max} - \lambda_{\min})\bigr) / T_k\bigl((\kappa + 1)/(\kappa - 1)\bigr)$ polinomunu kullanın.
:::

::: exercise exr:nla-francis {level=4 source=francis1962}
Bir karmaşık özdeğer çifti olan gerçek bir matris için $s$ ve $\bar{s}$ karmaşık kaydırmaları gerekir. Bu kaydırmalarla yapılan iki QR adımının gerçek bir matris verdiğini ve $(H - sI)(H - \bar{s}I)$ matrisinin ilk sütununda sıfırdan farklı yalnızca üç eleman olduğunu gösterin. Sonra Francis'in, Hessenberg matrisi boyunca küçük bir şişkinliği aşağı doğru kovalayarak çift adımı gerçek aritmetikte nasıl yaptığını okuyun.
:::

::: exercise exr:nla-wilkinson-analysis {level=4 source=wilkinson1961}
Yok etme işleminde hesaplanan çarpanların $\lvert \Delta A \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert$ olmak üzere $\hat{L} \hat{U} = A + \Delta A$ koşulunu sağladığını @eq:nla-model ve @lem:nla-gamma ile ispatlayın. Sonra ispatınızı, büyüme çarpanına rolünü veren Wilkinson'ın çözümlemesiyle karşılaştırın.
:::

## Konuşalım

- Bir arkadaşınıza ileri hata ile geri hata arasındaki farkı, @fig:nla-backward-error içindeki resim ve 100 gram yanlış tartan bir banyo tartısı yardımıyla açıklayın.
- @fig:nla-growth-factor içindeki resim, kısmi pivotlamanın en kötü durumunun uygulamada nadir olduğunu gösteriyor. En kötü durumu bu kadar kötü olan bir yönteme bir kütüphanenin güvenip güvenmemesi gerektiğini tartışın.
- Küçük proje: `examples/A2/qralg` içindeki `Eigenvalues` fonksiyonunu mertebesi 10 ile 200 arasında olan matrislerde çalıştırın, adımları sayın ve özdeğer başına adım sayısının grafiğini çizin.
