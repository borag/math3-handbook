---
title: Aynı özdeğerlere sahip iki matris
source: content/C3-numerical-linear-algebra/11-gmres/01-gmr-opening.md
source_hash: "1a4b1d81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$D = \operatorname{diag}(d_1, \dots, d_{100})$ olsun. Burada $d_i$ sayıları $[1, 2]$ aralığında eşit aralıklıdır. $N$ de yukarı kaydırma olsun: $(N x)_i = x_{i + 1}$. $A_\beta = D + \beta N$ matrisleri üst iki köşegenlidir, bu yüzden her $\beta$ için özdeğerleri $d_1, \dots, d_{100}$'dür. $b$'nin her elemanı $0.1$ olmak üzere $A_\beta x = b$ sistemini GMRES ile çözün.

@fig:gmr-opening üç farklı sonuç gösteriyor. Köşegen matris için, yani $\beta = 0$ için, artık 14. adımda $10^{-10}$'un altına düşer. $\beta = 1$ için 33 adım gerekir. $\beta = 2$ için artık 10. adımda $1.7 \cdot 10^{-2}$ değerine düşer, sonra 60. adıma kadar $1.38 \cdot 10^{-2}$'nin üstünde kalır.

Simetrik bir matris için özdeğerler, eşlenik gradyan yönteminin hızını belirler (@thm:itm-cg-chebyshev). Normal olmayan bir matris için özdeğerler GMRES'in hızını belirlemez. @sec:gmr-any-curve kısmında, artıkların azalmayan her eğrisinin, sıfırdan farklı gerçek özdeğerlerin her kümesiyle ortaya çıkabildiğini ispatlayacağız. $A_2$ matrisi normal olmaktan çok uzaktır. Özdeğerleri $[1, 2]$ aralığındadır, ama $\lVert A_2^{-1} \rVert$ yaklaşık $4.7 \cdot 10^{13}$'tür. Normal bir matris için bu değer en çok 1 olurdu.

::: check chk:gmr-opening
1. $A_\beta$ matrislerinin özdeğerleri neden her $\beta$ için aynıdır?
2. GMRES, $k$. adımda neyi en küçük yapar?
3. $A$ matrisinin hangi özelliği, özdeğerlerini eşlenik gradyan yönteminin hızı için iyi bir ölçüt yapar?
:::
