---
title: Özet
source: content/P7-mathematical-statistics/08-minimax-bounds/summary.md
source_hash: "06d5b154"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $h = n^{-1/(2\beta + 1)}$ olan bir çekirdek kestiriminin hata kareler ortalaması bir Hölder sınıfı üzerinde en çok $n^{-2\beta/(2\beta + 1)}$ mertebesindedir (@thm:mnlb-kernel-upper). Yerel polinomların hızı regresyon için, uçlarda da, budur (@thm:mnlb-local-polynomial).
- Hatası küçük olan bir kestirim bir test verir (@lem:mnlb-reduction). $2s$ uzaklığındaki iki parametre, en kötü risk için $\frac{s^2}{2} (1 - d_{TV})$ sınırını verir (@thm:mnlb-le-cam). Demek ki bir noktadaki hız iyileştirilemez (@thm:mnlb-point-lower).
- Çok sayıda hipotez, Fano sınırını (@lem:mnlb-fano) ve uzaklıkları büyük olan çok sayıda kelimeyi (@lem:mnlb-varshamov-gilbert) gerektirir. Bunlar integralli hata için hızı verir (@thm:mnlb-l2-lower).
- Assouad lemması (@thm:mnlb-assouad) $2^m$ dağılımlı bir küpü $m$ teste çevirir.
- Bir elipsoit üzerinde izdüşümün hızı minimaks hızdır (@thm:mnlb-projection). En iyi doğrusal kuralın ağırlıkları $(1 - \mu a_j)_+$'dır (@prop:mnlb-linear-minimax) ve limitte başka hiçbir kural daha iyi değildir (@thm:mnlb-pinsker, yalnızca ifade).
- $\sqrt{2 \ln d}$'deki yumuşak eşiklerin riski, bir birim fazla risk farkıyla, bir kâhinin riskinin en çok $2 \ln d + 1$ katıdır (@thm:mnlb-oracle). Demek ki ortak bir kuralın hızı her elipsoit için neredeyse minimaks hızdır (@cor:mnlb-adaptive).
- Mahrem cevaplar bilgi kaybeder (@lem:mnlb-privacy-contraction). Bir oran için en büyük hatanın mertebesi, $\varepsilon \le 1$ ve $n(e^\varepsilon - 1)^2 \ge \frac{16}{9}$ için, $\frac{1}{n(e^\varepsilon - 1)^2}$'dir (@prop:mnlb-private-mean).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Sigma(\beta, L)$ | Hölder sınıfı | @sec:mnlb-kernel |
| $\mathcal{P}(\beta, L)$ | Hölder sınıfındaki yoğunluklar | @sec:mnlb-kernel |
| $l$ | $\beta$'dan kesin küçük olan en büyük tam sayı | @sec:mnlb-kernel |
| $w_i$ | bir yerel polinomun ağırlıkları | @sec:mnlb-regression |
| $d_H(w, w')$ | iki kelimenin Hamming uzaklığı | @sec:mnlb-fano |
| $\Theta(\beta, Q)$ | Sobolev elipsoidi | @sec:mnlb-series |
| $\varepsilon$ | gürültü düzeyi | @sec:mnlb-series |
| $P_\beta$ | Pinsker sabiti | @sec:mnlb-series |
| $s_\lambda$ | yumuşak eşik | @sec:mnlb-adaptation |
| $\varepsilon$ | mahremiyet düzeyi | @sec:mnlb-privacy |
| $\mathrm{CV}(h)$ | çapraz doğrulama ölçütü | @sec:mnlb-computing |
