---
title: Özet
source: content/N20-geometric-measure-theory/10-varifolds-allard/summary.md
source_hash: "f88bf994"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Varifold, bir nokta ile bir düzlemden oluşan ikililer üzerinde bir Radon ölçüsüdür (@def:vrfd-varifold). Katlılıkları olan bir yüzey doğrultulabilir bir varifold verir ve limitlerin bir noktada birkaç yönü olabilir (@ex:vrfd-zigzag).
- Birinci varyasyon $\int \operatorname{div}_S X \, dV$, kütlenin türevidir (@thm:vrfd-first-variation). Pürüzsüz bir yüzey için bu, $- \int \vec H \cdot X$ ile sınırdaki bir terimin toplamıdır (@prop:vrfd-smooth).
- $|\vec H| \le \Lambda$ için $e^{\Lambda r} r^{-m} \lVert V \rVert(B(x, r))$ fonksiyonu azalmaz (@thm:vrfd-monotonicity). Bu yüzden yoğunluk vardır ve üstten yarı süreklidir (@cor:vrfd-density).
- Sınırlı kütleler yakınsak bir alt dizi verir ve ortalama eğrilik için sınırlar limite geçer (@thm:vrfd-compactness).
- Yükseklik, eğimi sınırlar (@lem:vrfd-caccioppoli). Neredeyse düz olan bir integral varifold, ölçüsü $C E$ olan bir küme farkıyla bir Lipschitz grafiğidir (@lem:vrfd-lipschitz-approximation).
- Grafik neredeyse harmoniktir, bu yüzden fazlalık $\theta^{2\alpha}$ çarpanıyla düşer (@thm:vrfd-decay). Bu, her noktada tekrarlanınca $C^{1,\alpha}$ sınıfından bir grafik verir (@thm:vrfd-allard).
- Regüler noktalar açık ve yoğundur (@cor:vrfd-dense), ama tekil kümenin ölçüsü pozitif olabilir (@ex:vrfd-big-singular).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbf{G}(n, m)$, $P_S$ | $\mathbb{R}^n$'nin $m$ boyutlu doğrusal alt uzaylarının uzayı ve $S$ üzerine ortogonal izdüşüm | @sec:vrfd-varifolds |
| $\lVert V \rVert$ | bir $V$ varifoldunun ağırlığı | @sec:vrfd-varifolds |
| $\mathbf{v}(M, \theta)$ | bir $M$ kümesinin $\theta$ katlılıklı varifoldu | @sec:vrfd-varifolds |
| $\operatorname{div}_S X$ | $X$ alanının $S$ düzlemi boyunca diverjansı | @sec:vrfd-first-variation |
| $\delta V$ | $V$'nin birinci varyasyonu | @sec:vrfd-first-variation |
| $\vec{H}$ | genelleştirilmiş ortalama eğrilik | @sec:vrfd-first-variation |
| $E(x, r, T)$ | $T$ düzlemi için $B(x, r)$ içindeki eğim fazlalığı | @sec:vrfd-excess |
