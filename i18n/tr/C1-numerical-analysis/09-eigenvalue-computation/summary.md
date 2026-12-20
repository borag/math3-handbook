---
title: Özet
source: content/C1-numerical-analysis/09-eigenvalue-computation/summary.md
source_hash: "6b3f3b7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Basit bir özdeğerin koşul sayısı $\kappa(\lambda) = \lVert y \rVert \lVert x \rVert / \lvert y^{*} x \rvert$ ile verilir (@def:evc-eigenvalue-condition). $E$ değişimi onu $y^{*} E x / y^{*} x + O(\lVert E \rVert^{2})$ kadar kaydırır (@prop:evc-condition-first-order). Normal matrisler için $\kappa = 1$ olur. $n$ boyutlu bir Jordan bloğu, $\varepsilon$ değişimini $\varepsilon^{1/n}$ mertebesinde bir kaymaya dönüştürür (@prop:evc-jordan-perturbation).
- Kuvvet yöntemi baskın özvektöre $\lvert \lambda_2 / \lambda_1 \rvert$ hızıyla yakınsar (@thm:evc-power-rate). Simetrik bir matris için Rayleigh bölümünün hatası $(\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta$ olur, bu yüzden bu hızın karesiyle yakınsar (@thm:evc-rayleigh-symmetric).
- $\sigma$ kaydırmalı ters yineleme $\lvert \lambda_j - \sigma \rvert / \lvert \lambda_k - \sigma \rvert$ hızıyla yakınsar (@prop:evc-inverse-rate) ve neredeyse tekil sistemin çözülmesi zarar vermez. Rayleigh bölümü yinelemesi simetrik matrisler için kübik yakınsar (@thm:evc-rqi-cubic).
- QR algoritması birim matris üzerinde eş zamanlı yinelemedir: $A^{k} = \bar Q_k \bar R_k$ ve $A_k = \bar Q_k^{\mathsf T} A \bar Q_k$ (@thm:evc-qr-simultaneous). Hessenberg biçiminde, deflasyon ve Wilkinson kaydırması (@def:evc-wilkinson-shift) ile her özdeğer için birkaç adım yeterlidir; hepsi için yaklaşık $10 n^{3}$ flop gerekir.
- Simetrik üç köşegenli bir matris için $\nu(x)$ Sturm sayımı, yani $T - xI$ matrisinin negatif pivotlarının sayısı, $x$'ten küçük özdeğerlerin sayısıdır (@thm:evc-sturm-count). İkiye bölme yöntemi istenen herhangi bir özdeğeri bit başına $O(n)$ flop ile bulur. Jacobi yöntemi her dönmede $\operatorname{off}(A)^{2}$ değerini $2 a_{pq}^{2}$ kadar azaltır (@prop:evc-jacobi-off).
- Bir polinomun kökleri, eşlik matrisinin özdeğerleridir (@prop:evc-companion). Gauss düğümleri de ortogonal polinomların Jacobi matrisinin özdeğerleridir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\kappa(\lambda)$ | basit bir özdeğerin koşul sayısı | @sec:evc-conditioning |
| $R(x)$ | $x^{\mathsf T} A x / x^{\mathsf T} x$ Rayleigh bölümü | @sec:evc-power |
| $\operatorname{off}(A)$ | bir matrisin köşegen dışındaki elemanlarının karelerinin toplamının karekökü | @sec:evc-sturm |
| $\nu(x)$ | Sturm sayımı, $x$'ten küçük özdeğerlerin sayısı | @sec:evc-sturm |
