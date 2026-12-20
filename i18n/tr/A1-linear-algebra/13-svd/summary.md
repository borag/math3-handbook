---
title: Özet
source: content/A1-linear-algebra/13-svd/summary.md
source_hash: "a7d4d04e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Her gerçek $m \times n$ matris, birim küreyi bir elipsoide, belki de basık bir elipsoide dönüştürür. Yarı eksenlerinin uzunlukları $\sigma_1 \ge \sigma_2 \ge \dots$ tekil değerleridir. Bunlar $A^{\mathsf T}A$ matrisinin özdeğerlerinin karekökleridir (@prop:ellipse).
- $A = U\Sigma V^{\mathsf T}$ tekil değer ayrışımı her matris için vardır ve $U$ ile $V$ ortogonaldir (@thm:svd). $V$'nin sütunları $A^{\mathsf T}A$ matrisinin özvektörleridir ve $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$ olur. Her dönüşüm bir dönme ya da yansıma, eksenler boyunca bir uzatma ve bir dönme ya da yansımadan oluşur.
- Rank, pozitif tekil değerlerin sayısıdır. $U$ ve $V$'nin sütunları dört alt uzayın ortonormal tabanlarıdır ve $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$ ile eşleşirler (@thm:svd-rank).
- $A$, rankı bir olan $r$ parçanın toplamıdır: $\sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T}$. İlk $k$ parçayı tutmak, spektral normda ve Frobenius normunda rankı $k$ olan en iyi yaklaşımı verir (@thm:eckart-young).
- Spektral norm $\sigma_1$'dir, Frobenius normu $\sqrt{\sigma_1^2 + \dots + \sigma_p^2}$'dir ve kare $A$ için $|\det A| = \sigma_1\cdots\sigma_n$ olur (@thm:norm-sigma).
- Koşul sayısı $\kappa(A) = \sigma_1/\sigma_n$, $A\mathbf{x} = \mathbf{b}$ çözümünde $\mathbf{b}$'deki bağıl bir hatanın ne kadar büyüyebileceğini sınırlar. `float64` içinde 16 basamaktan yaklaşık $\log_{10}\kappa$ kadarını kaybedersiniz. $A^{\mathsf T}A$ matrisini kurmak $\kappa$'nın karesini alır.
- Sözde ters $A^{+} = V\Sigma^{+}U^{\mathsf T}$, pozitif tekil değerlerin tersini alır. $A^{+}\mathbf{b}$, $A\mathbf{x} = \mathbf{b}$ denkleminin en kısa en küçük kareler çözümüdür (@thm:pseudoinverse).
- İyi programlar $A^{\mathsf T}A$ matrisini hiçbir zaman kurmaz. Tek taraflı Jacobi yöntemi, $A$'nın sütunlarını ortogonal olana kadar döndürür ve küçük tekil değerleri tam bağıl doğrulukla bulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\sigma_i$ | bir matrisin azalan sırayla $i$ numaralı tekil değeri | @sec:circle-to-ellipse |
| $\Sigma$ | tekil değer ayrışımındaki tekil değerler matrisi | @sec:decomposition |
| $\lVert A \rVert$ | bir matrisin spektral normu, yani en büyük tekil değeri | @sec:norms |
| $\lVert A \rVert_F$ | bir matrisin Frobenius normu, yani elemanlarının karelerinin toplamının karekökü | @sec:norms |
| $\kappa(A)$ | tersinir bir matrisin koşul sayısı, yani en büyük ve en küçük tekil değerlerinin oranı | @sec:norms |
| $A^{+}$ | bir matrisin sözde tersi | @sec:pseudoinverse |
