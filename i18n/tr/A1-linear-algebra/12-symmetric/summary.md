---
title: Özet
source: content/A1-linear-algebra/12-symmetric/summary.md
source_hash: "720afefa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Gerçek simetrik bir matrisin özdeğerleri gerçektir ve farklı özdeğerlere ait özvektörleri ortogonaldir (@thm:symmetric-real-eigenvalues). Her iki olgu da $A$'yı bir iç çarpımın bir yanından öbür yanına geçirmekten çıkar.
- Spektral teorem: her gerçek simetrik matris, özvektörlerden oluşan ortogonal bir $Q$ ve özdeğerlerden oluşan gerçek köşegen bir $\Lambda$ ile $A = Q\Lambda Q^{\mathsf T}$ biçimindedir. Özdeğerler tekrar ettiğinde de bu böyledir (@thm:spectral-real). Tersine, böyle her çarpım simetriktir.
- Aynı ifade bir toplam olarak: $A = \lambda_1\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + \dots + \lambda_n\mathbf{q}_n\mathbf{q}_n^{\mathsf T}$, birbirine dik doğrular üzerine izdüşümlerin bir doğrusal bileşimidir. $A$'nın fonksiyonları özdeğerler üzerinde etki eder: $A^k$, $A^{-1}$ ve $\sqrt A$ için $Q$ aynıdır.
- Bir $\mathbf{x}^{\mathsf T}A\mathbf{x}$ kuadratik formu, esas eksenlerin koordinatları olan $\mathbf{y} = Q^{\mathsf T}\mathbf{x}$ ile $\lambda_1y_1^2 + \dots + \lambda_ny_n^2$ olur. Düzlemde iki özdeğerin işaretleri, $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$ eğrisinin elips mi, hiperbol mü yoksa bir doğru çifti mi olduğunu belirler.
- Bir simetrik matris, enerjisi $\mathbf{x}^{\mathsf T}A\mathbf{x}$ her $\mathbf{x} \neq \mathbf{0}$ için pozitif olduğunda pozitif tanımlıdır. Beş test denktir: pozitif enerji, pozitif özdeğerler, $R$'nin sütunları bağımsız olmak üzere $A = R^{\mathsf T}R$, pozitif öncü esas minörler ve pozitif pivotlar (@thm:positive-definite-tests). Yarı tanımlı matrisler için öncü minörler yeterli değildir.
- Pozitif tanımlı bir matrisin tek bir $A = LL^{\mathsf T}$ Cholesky ayrışımı vardır (@thm:cholesky). Algoritma yaklaşık $\tfrac13 n^3$ işlem gerektirir; bu, $LU$'nun yarısıdır. Satır değiştirme gerektirmez ve tanımlılığın en ucuz testidir.
- $R(\mathbf{x})$ Rayleigh bölümü, en küçük ve en büyük özdeğer arasında yer alır ve bunlara özvektörlerde ulaşır (@thm:rayleigh). Vektördeki $\varepsilon$ hatası, tahminde $\varepsilon^2$ mertebesinde bir hata verir.
- Jacobi yöntemi, matrisi düzlem dönmeleriyle köşegen yapar. Her dönme, köşegen dışındaki karelerin toplamını $2a_{pq}^2$ kadar azaltır ve birkaç taramadan sonra yakınsama ikinci mertebedendir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\bar{\mathbf{x}}$ | bir vektörün karmaşık eşleniği, eleman eleman | @sec:real-eigenvalues |
| $\Lambda$ | özdeğerlerin köşegen matrisi | @sec:spectral-theorem |
| $Q$ | sütunları özvektör olan bir ortogonal matris | @sec:spectral-theorem |
| $\mathbf{x}^{\mathsf T}A\mathbf{x}$ | $A$'nın kuadratik formu, $\mathbf{x}$'teki enerjisi | @sec:principal-axes |
| $LL^{\mathsf T}$ | pozitif tanımlı bir matrisin Cholesky ayrışımı | @sec:cholesky |
| $R(\mathbf{x})$ | simetrik bir matrisin $\mathbf{x}$'teki Rayleigh bölümü | @sec:rayleigh |
| $\operatorname{off}(A)$ | köşegen dışındaki elemanların karelerinin toplamının karekökü | @sec:rayleigh |
