---
title: Özet
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/summary.md
source_hash: "8a9375ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Basit bir özdeğer yaklaşık $\kappa(\lambda) \lVert E \rVert$ kadar, bir özvektör ise yaklaşık $\lVert E \rVert$ bölü bir boşluk kadar kayar (@def:ept-left-eigenvector, @alg:ept-eigencondition).
- Bauer-Fike teoremi kaymayı $\kappa(V) \lVert E \rVert$ ile, Henrici teoremi ise normallikten sapma ve bir $n$-inci kök ile sınırlar (@def:ept-departure, @thm:ept-henrici).
- Hermitsel matrislerin özdeğerleri en çok $\lVert E \rVert$ kadar, kareler toplamı için ise $\lVert E \rVert_F$ kadar kayar. Bir Rayleigh bölümü bir özdeğere en çok $\lVert r \rVert$ uzaklıktadır; bu uzaklık en çok $\lVert r \rVert^{2}$ bölü bir boşluk kadardır da (@thm:ept-hoffman-wielandt, @prop:ept-residual, @prop:ept-kato-temple).
- Bir değişmez alt uzay, en çok $\lVert E \rVert$ bölü öbür özdeğerlere olan boşluk kadar döner. Bu dönme kanonik açılarla ölçülür (@def:ept-canonical-angles, @thm:ept-davis-kahan).
- $\Lambda_\varepsilon(A)$ sözde spektrumu, $\lVert E \rVert < \varepsilon$ olan bütün $A + E$ matrislerinin özdeğerlerini içerir. Bu küme $\sigma_{\min}(z I - A) < \varepsilon$ koşuluyla verilir (@thm:ept-pseudospectra, @prop:ept-normal-pseudospectra, @alg:ept-pseudospectra-grid).
- Değerler alanı dışbükeydir ve özdeğerleri içerir. $2 \times 2$ boyutlu bir matris için bir elips bölgesidir (@prop:ept-spectrum-in-field, @prop:ept-elliptical-range, @thm:ept-toeplitz-hausdorff, @alg:ept-field-boundary).
- Sayısal apsis, $\lVert e^{tA} \rVert$ ifadesinin başlangıçtaki büyüme hızıdır. Kreiss sabiti $\sup_k \lVert A^k \rVert$ değerini alttan sınırlar, $e n$ çarpanı farkıyla da üstten sınırlar (@thm:ept-kreiss).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{dep}(A)$ | $A$'nın normallikten sapması | @sec:ept-normality |
| $\Theta(\mathcal{X}, \mathcal{Y})$ | $\mathcal{X}$ ile $\mathcal{Y}$ arasındaki kanonik açıların köşegen matrisi | @sec:ept-subspaces |
| $\Lambda_\varepsilon(A)$ | $A$'nın $\varepsilon$-sözde spektrumu | @sec:ept-pseudospectra |
| $W(A)$ | $A$'nın değerler alanı | @sec:ept-field |
| $\omega(A)$ | $A$'nın sayısal apsisi | @sec:ept-field |
| $K(A)$ | $A$'nın Kreiss sabiti | @sec:ept-field |
