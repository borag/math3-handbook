---
title: "Özet"
source: content/P4-stochastic-processes/09-gaussian-processes/summary.md
source_hash: "ccfaca91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir küme üzerindeki kovaryans fonksiyonları, matrisleri pozitif yarı tanımlı olan simetrik fonksiyonlardır. Bunların her biri, her ortalamayla birlikte, sonlu boyutlu dağılımları biricik olan bir Gauss sürecine aittir (@thm:gpr-existence).
- Negatif olmayan çarpanlarla toplamlar, çarpımlar, noktasal limitler ve zaman değişiklikleri yeni kovaryans fonksiyonları verir (@prop:gpr-closure).
- Kovaryansın köşegen üzerinde sürekli olması kareler ortalamasında süreklilik demektir. Bu, yolları sürekli yapmaz (@lem:gpr-mean-square).
- Gauss süreçleri için zayıf ve kesin durağanlık aynıdır. $\mathbb{R}$ üzerindeki sürekli durağan kovaryanslar, sonlu simetrik ölçülerin kosinüs dönüşümleridir (@prop:gpr-stationary, @thm:gpr-spectral).
- Olasılıkta sürekli olan durağan bir Gauss-Markov sürecinin kovaryansı $\sigma^2 e^{-\lambda |s - t|}$'dir ve $\sigma, \lambda > 0$ için bu, Brown hareketinin bir zaman değişikliği olan Ornstein-Uhlenbeck sürecidir (@prop:gpr-doob, @prop:gpr-ou-time-change).
- $B_t - tB_1$ Brown köprüsü $B_1$'den bağımsızdır ve dağılımı, $|B_1| \le \varepsilon$ verildiğinde $B$'nin dağılımlarının $\varepsilon \to 0$ iken limitidir (@prop:gpr-bridge). Kesirli Brown hareketi $0 < H < 1$ için vardır (@prop:gpr-fbm).
- $[0, 1]$ üzerinde, yolları ve kovaryansı sürekli olan merkezlenmiş bir Gauss süreci, kareler ortalamasında, belirli fonksiyonların bağımsız normal katlarının bir serisidir (@thm:gpr-karhunen-loeve).
- Tersinir bir $A$ matrisiyle, gürültülü değerler verildiğinde bir Gauss süreci yine bir Gauss sürecidir; ortalaması ve kovaryansı açıkça verilir (@thm:gpr-posterior). Bant ancak seçilen kovaryans kadar iyidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K(s, t)$, $m(t)$ | kovaryans fonksiyonu ve ortalama | @sec:gpr-covariance |
| $r(h)$ | durağan bir sürecin $h$ farkındaki kovaryansı | @sec:gpr-stationary |
| $\ell$ | kareli üstel kovaryansın uzunluğu | @sec:gpr-covariance |
| $\mu$ | spektral ölçü | @sec:gpr-stationary |
| $\sigma$, $\lambda$ | bir Ornstein-Uhlenbeck sürecinin standart sapması ve hızı | @sec:gpr-ou |
| $H$, $K_H$ | Hurst indeksi ve kesirli Brown hareketinin kovaryansı | @sec:gpr-bridge |
| $\lambda_k$, $e_k$, $Z_k$ | açılımın özdeğerleri, özfonksiyonları ve katsayıları | @sec:gpr-karhunen |
| $\hat m_y$, $\hat K$ | $y$ değerleri verildiğinde ortalama ve kovaryans | @sec:gpr-regression |
| $\theta$ | bir kovaryansın parametreleri | @sec:gpr-regression |
