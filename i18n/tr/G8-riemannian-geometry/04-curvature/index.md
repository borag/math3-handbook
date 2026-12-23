---
title: "Eğrilik"
source: content/G8-riemannian-geometry/04-curvature/index.md
source_hash: "7e7a3f17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde, $\nabla$ Levi-Civita koneksiyonu için, $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$'dir ve bu işaretle birim kürenin eğriliği $+1$'dir. Soru, koordinatları seçmenize izin verildiğinde bir metrikten geriye ne kaldığıdır. Tek bir noktada $(g_{ij})$ matrisine birim matris biçimini verebilir ve birinci türevlerini sıfır yapabilirsiniz. İkinci türevler ise bunun için gereğinden çoktur. @fig:rcur-count onları sayıyor.

::: figure fig:rcur-count {fig=g8-rcur-count width=1.0}
Bir metriği bir noktada betimleyen sayılar. (a) $n = 2, 3, 4$ için: $g_{ij}$ değerleri, birinci türevleri ve ikinci türevleri (sütunlar) ve her birinin bir koordinat değişiminin yok edebileceği kısmı (gri). (b) $n = 2$'den $6$'ya kadar, en iyi değişimden sonra geriye kalan: ilk iki grupta hiçbir şey, üçüncüsünde $\frac{1}{12} n^2(n^2 - 1)$ sayı.
:::

$n = 2$ için geriye tek bir sayı kalır ve bu, Gauss eğriliğidir. $n = 3$ için $6$, $n = 4$ için $20$ sayı vardır. Bunlar bir tensörün bileşenleridir.

Kısım 4.2-4.4 bu tensörü, düzlemler üzerindeki değerlerini ve ortalamalarını bulur. Kısım 4.5 ve 4.6 onu küçük yuvarlardan ve altmanifoldlardan okur. Kısım 4.7 ve 4.8 onu hesaplar, Kısım 4.9 ise Gauss-Bonnet teoremini ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir metriğin düz olup olmadığına karar vermek;
- çarpımların, bükülmüş çarpımların ve konform metriklerin kesit eğriliğini, Ricci eğriliğini ve skaler eğriliğini hesaplamak;
- eğrilik tensörünü skaler kısmına, Ricci kısmına ve Weyl kısmına ayırmak;
- eğriliği küçük yuvarlardan ve bir ikinci temel formdan okumak;
- iki yanlı değişmez metriklerin ve bir Riemann batırmasının tabanının eğriliğini hesaplamak;
- soyut bir kompakt yüzey için Gauss-Bonnet teoremini ispatlamak.

## Ön koşullar

Bölüm 1 ve 2: bükülmüş çarpımlar, [[riemannian-submersion|Riemann batırması]], [[levi-civita-connection|Levi-Civita koneksiyonu]] ve bir [[curvature-of-connection|koneksiyonun eğriliği]]. Bölüm 3: üstel dönüşüm (@def:rgeo-exp), normal koordinatlar (@prop:rgeo-normal-coordinates) ve küçük yuvarlar (@thm:rgeo-locally-shortest). G3'ten: $\mathbb{R}^3$'teki bir yüzeyin [[gauss-curvature|Gauss eğriliği]] ve [[second-fundamental-form|ikinci temel formu]]. G4'ten: Stokes teoremi, birimin ayrışımları ve üçgenlemeler. A2'den: bir vektör uzayının ikinci dış kuvveti.
