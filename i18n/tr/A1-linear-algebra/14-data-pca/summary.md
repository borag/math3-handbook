---
title: Özet
source: content/A1-linear-algebra/14-data-pca/summary.md
source_hash: "d66879c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $N$ örneği ve $d$ özelliği olan bir veri kümesi, $N \times d$ boyutlu bir $X$ matrisidir. Merkezleme, her satırdan $\mathbf{m}$ ortalamasını çıkarır ve $X_c = X - \mathbf{1}\mathbf{m}^{\mathsf T}$ verir. Bu matrisin sütunlarının toplamı 0'dır (@def:centred-data).
- $S = X_c^{\mathsf T}X_c/(N - 1)$ örneklem kovaryans matrisi, köşegeninde varyansları, köşegen dışında kovaryansları taşır. Simetriktir ve pozitif yarı tanımlıdır, izi de toplam varyanstır (@thm:covariance-psd).
- Verinin $\mathbf{w}$ birim vektörü doğrultusundaki varyansı $\mathbf{w}^{\mathsf T}S\mathbf{w}$ ifadesidir. Bu ifadenin en büyük değeri $S$'nin en büyük özdeğeridir ve birinci temel doğrultuda elde edilir. Sonraki her doğrultu, kendinden öncekilere dik doğrultular arasındaki en büyük varyansı verir (@thm:pca-variance).
- $Z = X_cW$ skorları, merkezlenmiş noktaların temel doğrultular boyunca koordinatlarıdır. Farklı doğrultulardaki skorlar korelasyonsuzdur ve varyansları $S$'nin özdeğerleridir.
- $X_c = U\Sigma W^{\mathsf T}$ ise temel doğrultular $W$'nin sütunlarıdır, varyanslar $\sigma_k^2/(N - 1)$ değerleridir ve skorlar $U\Sigma$ matrisidir (@thm:pca-svd). İyi programlar PCA'yı bu SVD'den hesaplar ve $S$'yi hiç oluşturmaz.
- İlk $k$ temel doğrultunun germesi, uzaklık kareleri toplamı bakımından merkezlenmiş veriye en yakın olan $k$ boyutlu alt uzaydır. Bu toplam $(N - 1)(\lambda_{k+1} + \dots + \lambda_d)$ değerine eşittir (@thm:best-subspace). En iyi afin alt uzay ortalamadan geçer.
- PCA'nın en iyi doğrusu dik uzaklıkları, regresyon doğrusu dikey farkları ölçer. PCA'nın eğimi, iki regresyon doğrusunun eğimleri arasında kalır.
- PCA birimlere bağlıdır, varyanslar eşit olduğunda cevap vermez, yalnızca düz yapıları bulur ve tek bir uzak nokta doğrultularını döndürebilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $X_c$ | merkezlenmiş veri matrisi, yani her satırından verinin ortalaması çıkarılmış veri | @sec:data-matrix |
| $S$ | bir veri matrisinin örneklem kovaryans matrisi | @sec:covariance |
