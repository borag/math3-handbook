---
title: Özet
source: content/C3-numerical-linear-algebra/04-qr-least-squares/summary.md
source_hash: "9e84d47e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Klasik Gram-Schmidt, değiştirilmiş Gram-Schmidt, iki kez çalıştırılan klasik Gram-Schmidt ve Householder QR, ortogonalliği sırasıyla $u \kappa^{2}$, $u \kappa$, $u$ ve $u$ düzeyinde kaybeder (@fig:qrl-orthogonality).
- Householder QR, $\alpha$ işaretini $x_1$'in tersine seçer, $1 \le \beta \le 2$ sağlar ve $2 m n^{2} - \tfrac23 n^{3}$ flop tutar. Sıkıştırılmış WY biçimi $I - Y T Y^{\mathsf T}$, bir yansıma bloğunu matris çarpımlarıyla uygular (@eq:qrl-beta, @prop:qrl-householder-cost, @def:qrl-wy, @prop:qrl-wy).
- Bir Givens dönmesi tek bir elemanı sıfır yapar ve @alg:qrl-givens, $c$ ve $s$ değerlerini taşma olmadan hesaplar. Dönmeler bir Hessenberg matrisini $O(n^{2})$ flopla ayrıştırır ve $R Q$ yine Hessenberg olur (@def:qrl-givens, @prop:qrl-givens-safe, @eq:qrl-hessenberg-qr).
- Householder QR geriye doğru kararlıdır: $A + \Delta A = Q [\hat{R}; 0]$ ve burada $Q$ kesin olarak ortogonaldir, $\lVert \Delta a_j \rVert_2 \le \tilde{\gamma}_{mn} \lVert a_j \rVert_2$ sağlanır (@thm:qrl-householder-stable).
- $A$ üzerinde değiştirilmiş Gram-Schmidt, kayan noktalı hesapta da, $n$ sıfır satırıyla doldurulmuş $A$ üzerinde Householder QR'dir. Onun $\hat{R}$ matrisi geriye doğru kararlıdır ve $\hat{Q}$ matrisi ortogonalliği $u \kappa$ düzeyinde kaybeder (@thm:qrl-mgs-householder, @thm:qrl-mgs-orthogonality).
- En küçük kareler çözümünün koşul sayısı $2 \kappa / \cos \theta + \kappa^{2} \tan \theta$ değeridir ve burada $\theta$, $b$ ile $A$'nın görüntü uzayı arasındaki açıdır. QR geriye doğru kararlıdır, normal denklemler ise $\theta = 0$ için bile $u \kappa^{2}$ büyüklüğünde hatalar verir (@thm:qrl-ls-perturbation, @thm:qrl-ls-backward-stable, @fig:qrl-ls-sensitivity).
- $K_\alpha$ genişletilmiş sistemi, $\alpha$ ve $\alpha/2 \pm \sqrt{\alpha^{2}/4 + \sigma_i^{2}}$ özdeğerleriyle simetrik belirsizdir. $\alpha$, $\sigma_n$'ye yakınsa koşul sayısı $\kappa$ mertebesindedir (@def:qrl-augmented-system, @prop:qrl-augmented).
- Sütun pivotlama, $\lvert r_{11} \rvert \ge \lvert r_{22} \rvert \ge \dots$ sağlar ve çoğu matrisin rankını belirler. Kahan matrisinde hiçbir sütun değişimi yapmaz ve $n = 50$ için $\lvert r_{nn} \rvert$, $\sigma_n$'yi $2.0 \cdot 10^{6}$ çarpanıyla aşar. Güçlü rank belirleyen QR bu çarpanı $n$'nin bir polinomuyla sınırlar (@def:qrl-column-pivoting, @def:qrl-kahan-matrix, @prop:qrl-kahan, @fig:qrl-kahan).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\alpha$ | $x$'in Householder yansıması altındaki görüntüsü $\alpha e_1$, $\alpha = -\operatorname{sign}(x_1) \lVert x \rVert_2$ | @sec:qrl-householder |
| $\beta$ | Householder vektörü $v$ ile birlikte saklanan $2/(v^{\mathsf T} v)$ sayısı | @sec:qrl-householder |
| $Y$, $T$ | Householder vektörlerinin matrisi ve sıkıştırılmış WY biçiminin üst üçgen matrisi | @sec:qrl-householder |
| $c$, $s$ | bir Givens dönmesinin kosinüsü ve sinüsü | @sec:qrl-givens |
| $\tilde{\gamma}_k$ | küçük bir $c$ tam sayı sabiti için $c k u/(1 - c k u)$ sabiti | @sec:qrl-stability |
| $\theta$ | bir en küçük kareler probleminde $b$ ile $A$'nın görüntü uzayı arasındaki açı | @sec:qrl-ls-condition |
| $K_\alpha$ | $\alpha I$, $A$, $A^{\mathsf T}$ ve 0 bloklarından oluşan genişletilmiş matris | @sec:qrl-ls-condition |
| $\Pi$ | sütun pivotlamalı QR'de sütunların permütasyonu | @sec:qrl-pivoting |
| $K_n(\theta)$ | $n$ mertebesinden Kahan matrisi | @sec:qrl-pivoting |
