---
title: Özet
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/summary.md
source_hash: "1a9987a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Arnoldi süreci (@alg:arn-arnoldi), $\mathcal{K}_k(A, v)$ için $A V_k = V_{k + 1} \tilde{H}_k$ eşitliğini sağlayan bir ortonormal taban $V_k$ kurar ve $H_k = V_k^{\mathsf T} A V_k$ üst Hessenberg olur (@thm:arn-arnoldi-relation). Süreç ancak ve ancak $\mathcal{K}_k$ değişmez ise durur ve o zaman $H_k$ matrisinin özdeğerleri $A$ matrisinin özdeğerleridir (@prop:arn-breakdown).
- Rayleigh-Ritz yöntemi (@def:arn-ritz), $H_k$ matrisinin özçiftlerini yaklaşık değerler olarak alır. Bir Ritz çiftinin artığı $\lvert h_{k + 1, k} \rvert \lvert e_k^{\mathsf T} s \rvert$ değeridir ve Ritz vektörü bilinmeden bulunur (@prop:arn-residual). $H_k$ matrisinin karakteristik polinomu, $v_1$ üzerinde en küçük olan monik polinomdur (@thm:arn-minimal).
- Simetrik $A$ için $H_k$ üç köşegenli $T_k$ olur ve Lanczos sürecinin (@def:arn-lanczos) üç terimli indirgeme bağıntısı her adımda sabit bir maliyetle çalışır. Lanczos vektörleri $A$ cinsinden ortogonal polinomlardır ve $T_k$, spektral ölçünün Gauss kuralını verir (@thm:arn-gauss-quadrature). Ritz değerleri iç içe geçer (@prop:arn-ritz-interlace).
- En büyük Ritz değeri, $\gamma = (\lambda_1 - \lambda_2)/(\lambda_2 - \lambda_n)$ ile belirlenen bir hızla yakınsar (@thm:arn-kaniel-paige). Küçük $\gamma$ için adım başına çarpan yaklaşık $1 - 4 \sqrt{\gamma}$ olur. Pozitif tanımlı $A$ için kuvvet yönteminin çarpanı ise $(\lambda_2 / \lambda_1)^{2}$ değeridir.
- Kayan noktada Lanczos vektörleri, bir Ritz çifti yakınsar yakınsamaz Paige bağıntısı @eq:arn-paige gereğince ortogonalliğini yitirir (@thm:arn-paige). Sonuç, tam, seçici ya da kısmi yeniden ortogonalleştirmenin ortadan kaldırdığı hayalet özdeğerlerdir.
- Kapalı yeniden başlatma, istenmeyen Ritz değerlerini kök olarak taşıyan $\psi(A)$ filtresini, $H_m$ üzerinde kaydırmalı QR adımlarıyla ve hiç çarpım yapmadan uygular (@thm:arn-implicit-restart). Kaydır-ters çevir yöntemi, $\sigma$ yakınındaki özdeğerleri $(A - \sigma I)^{-1}$ matrisinin spektrumunun uçlarına taşır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{K}_k(A, v)$ | $v, A v, \dots, A^{k - 1} v$ vektörlerinin gerdiği Krylov alt uzayı | @sec:arn-arnoldi |
| $V_k$ | $v_1, \dots, v_k$ ortonormal vektörlerinin matrisi | @sec:arn-arnoldi |
| $\tilde{H}_k$ | @eq:arn-arnoldi içindeki $(k + 1) \times k$ boyutlu üst Hessenberg matrisi | @sec:arn-arnoldi |
| $H_k$ | $V_k^{\mathsf T} A V_k$ olan $k \times k$ boyutlu üst Hessenberg matrisi | @sec:arn-arnoldi |
| $\theta_i$ | bir Ritz değeri, yani $H_k$ ya da $T_k$ matrisinin bir özdeğeri | @sec:arn-ritz |
| $T_k$ | Lanczos matrisi, $\alpha_j$ ve $\beta_j$ ile simetrik üç köşegenli | @sec:arn-lanczos |
| $C_k$ | $k$ dereceli Chebyshev polinomu, C1 içinde $T_k$ diye yazılır | @sec:arn-convergence |
