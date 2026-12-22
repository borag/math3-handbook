---
title: Özet
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/summary.md
source_hash: "69d4efc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- CG, $\mathcal{K}_k(A, b)$ içinden $\lVert x \rVert_A$ enerji normunda hatası en küçük olan vektörü seçer. Bu, $J_k$ için $L D L^{\mathsf T}$ ayrışımı kullanan Lanczos yöntemidir ve doğrultuları eşleniktir (@thm:cgm-lanczos-cg, @prop:cgm-conjugate-directions).
- Hata, @eq:cgm-weighted içindeki ağırlıklı normda en iyi $p_k \in \mathcal{P}_k^0$ ile $p_k(A) e_0$ biçimindedir. Bu yüzden özdeğerler üzerindeki problem hatayı sınırlar (@eq:cgm-minmax).
- $[a, b]$ aralığında kaydırılmış Chebyshev polinomu, min-max problemini $1/T_k(\gamma) = 2/(\sigma^{k} + \sigma^{-k})$ değeriyle çözer (@thm:cgm-chebyshev-minmax, @prop:cgm-cosh-form). Bu, $2\sigma^{k}$ sınırını ve yaklaşık $\tfrac12 \sqrt{\kappa} \ln(2/\varepsilon)$ adımı verir (@cor:cgm-kappa-bound, @prop:cgm-steps).
- Büyük bir aykırı özdeğer bir adıma mal olur, küçük bir aykırı özdeğer ise birkaç adım daha ister (@thm:cgm-outlier). Kümeler ve uç özdeğerlere yakınsayan Ritz değerleri, CG'yi sınırdan daha hızlı yapar (@prop:cgm-cluster).
- Kayan noktalı aritmetikte Lanczos vektörleri ortogonalliklerini kaybeder ve CG daha çok adım atar. CG, özdeğerleri $A$'nınkilere yakın olan daha büyük bir matris üzerinde kesin CG gibi davranır (@thm:cgm-greenbaum).
- $d$ adım daha için $\alpha_j \lVert r_j \rVert^{2}$ toplamı, hatanın enerji normunu aşağıdan kestirir (@thm:cgm-error-estimate). Artık tek başına $\sqrt{\kappa}$ çarpanıyla yanıltabilir (@eq:cgm-stop).
- CGNR ya da CGLS, $A^{\mathsf T} A$ matrisini oluşturmadan normal denklemler üzerinde CG çalıştırır ve $\kappa(A)^{2}$ hızıyla yakınsar. LSQR, Golub-Kahan iki köşegenleştirmesini kullanır ve kesin aritmetikte aynı yaklaşık çözümleri verir (@thm:cgm-lsqr-cgls).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lVert x \rVert_A$ | enerji normu $\sqrt{x^{\mathsf T} A x}$ | @sec:cgm-derivation |
| $e_k$ | $k$. adımın hatası $x^{*} - x_k$ | @sec:cgm-derivation |
| $r_k$ | $k$. adımın artığı $b - A x_k$ | @sec:cgm-derivation |
| $p_k$ | $k$. adımın arama doğrultusu | @sec:cgm-derivation |
| $\mathcal{P}_k^0$ | derecesi en çok $k$ olan ve $p(0) = 1$ koşulunu sağlayan polinomlar | @sec:cgm-polynomial |
| $T_k$ | $k$. dereceden Chebyshev polinomu | @sec:cgm-chebyshev |
| $\gamma$ | aralığın dışındaki $(b + a)/(b - a)$ noktası | @sec:cgm-chebyshev |
| $\sigma$ | $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ hızı | @sec:cgm-chebyshev |
| $\kappa$ | koşul sayısı $\lambda_n/\lambda_1$ | @sec:cgm-chebyshev |
