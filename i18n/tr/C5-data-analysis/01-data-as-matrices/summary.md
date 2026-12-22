---
title: "Özet"
source: content/C5-data-analysis/01-data-as-matrices/summary.md
source_hash: "4d32533a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $X \in \mathbb{R}^{n \times p}$ veri matrisinin her satırında bir nesne, her sütununda bir değişken vardır. Ölçümleri tam olan 342 penguen $342 \times 4$ bir matris verir.
- Nitel bir değişken $X$'e one-hot kodlamayla girer. Bir sabit terimle birlikte, $k$ göstergeden oluşan tam bir takımın rankı $k + 1$ değil, $k$'dir (@prop:dmx-one-hot-rank).
- $Z = X_c D_s^{-1}$ standartlaştırılmış verisinin kovaryansı $R = D_s^{-1} S D_s^{-1}$ korelasyon matrisidir ve $R$ birimlerle değişmez (@prop:dmx-correlation-scaling). Temel bileşenler ise değişir: ham penguen kütlesi varyansın $\%99.99$'unu, standartlaştırılmış birinci bileşen $\%68.84$'ünü alır.
- Mahalanobis uzaklığı $S^{-1}$'i kullanır ve tersinir afin dönüşümler altında değişmezdir (@thm:dmx-mahalanobis-invariance). $S$'nin Cholesky çarpanıyla beyazlatma onu Öklid uzaklığına dönüştürür (@prop:dmx-whitening).
- Uzaklıkların kareleri Gram matrisinden gelir: $D = g \mathbf{1}^{\mathsf T} + \mathbf{1} g^{\mathsf T} - 2G$ (@thm:dmx-gram-distance). Bir yıldızın yol uzunlukları gibi bazı benzemezlik matrisleri hiçbir nokta kümesinden gelmez.
- Değerler tamamen rastgele, rastgele ya da rastgele olmayan biçimde eksik olabilir (@def:dmx-missing-mechanisms). Ortalama atama varyansı $(m - 1)/(n - 1)$ katına indirir (@prop:dmx-mean-imputation).
- Yuvar, küpün gitgide sıfıra inen bir kesrini doldurur (@prop:dmx-ball-volume) ve bağımsız koordinatlar için bir noktadan olan bütün uzaklıklar $d$ büyüdükçe neredeyse eşit olur (@thm:dmx-distance-concentration). Rakamlar gibi gerçek verilerde yoğunlaşma çok daha azdır.
- Serpilme grafiği matrisleri, paralel koordinatlar ve $R$'nin ısı haritaları ikiden çok sütun gösterir ve her grafik, yapıyı gizleyebilen bir izdüşümdür.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\bar{x}$ | satırların ortalaması | @sec:dmx-opening |
| $X_c$ | merkezlenmiş veri $X - \mathbf{1} \bar{x}^{\mathsf T}$ | @sec:dmx-opening |
| $S$ | örneklem kovaryans matrisi | @sec:dmx-opening |
| $E$ | bir one-hot kodlama | @sec:dmx-variables |
| $D_s$ | standart sapmaların köşegen matrisi | @sec:dmx-scaling |
| $Z$ | standartlaştırılmış veri | @sec:dmx-scaling |
| $R$ | örneklem korelasyon matrisi | @sec:dmx-scaling |
| $d_M(x, y)$ | Mahalanobis uzaklığı | @sec:dmx-distances |
| $G$ | Gram matrisi $X X^{\mathsf T}$ | @sec:dmx-distances |
| $D$ | uzaklık kareleri matrisi | @sec:dmx-distances |
| $J$ | merkezleme matrisi $I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$ | @sec:dmx-distances |
| $V_d$ | $\mathbb{R}^d$'deki birim yuvarın hacmi | @sec:dmx-dimension |
