---
title: Özet
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/summary.md
source_hash: "40fcc771"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Steiner simetrizasyonu hacmi korur ve çevreyi artırmaz. Çevre aynı kalırsa hemen hemen bütün kesitler aralıktır (@thm:isop-steiner).
- $|E| < \infty$ için $P(E) \ge n \omega_n^{1/n} |E|^{(n-1)/n}$ olur (@thm:isop-inequality). İspat, üçgensel Knothe dönüşümünü (@def:isop-knothe) ve ortalamalar eşitsizliğini kullanır. Eşitliği yalnızca yuvarlar verir (@thm:isop-equality).
- $|A + B|^{1/n} \ge |A|^{1/n} + |B|^{1/n}$ (@thm:isop-brunn-minkowski). Fonksiyonlar için olan biçimi @thm:isop-prekopa-leindler ile verilir.
- $p = 1$ için keskin Sobolev eşitsizliği izoperimetrik eşitsizliğe denktir (@thm:isop-sobolev).
- $u^*$ yeniden düzenlemesinin değer dağılımı $|u|$ ile aynıdır ve gradyanının $L^p$ içindeki normu en çok aynı büyüklüktedir (@thm:isop-polya-szego). Bu yüzden aynı hacimli sınırlı açık kümeler arasında birinci özdeğeri en küçük olan yuvardır (@thm:isop-faber-krahn).
- Çevrenin birinci varyasyonu, teğetsel diverjansın integralidir (@thm:isop-first-variation). Sınırı pürüzsüz olan bir kritik kümenin ortalama eğriliği sabittir (@cor:isop-critical).
- Çevrenin bir $f(\nu)$ ağırlığı varsa yuvarın yerini Wulff şekli alır (@thm:isop-wulff).
- Tekrarlanan simetrizasyon bir çokgeni yuvarlaklaştırır (@alg:isop-steiner).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E^s$ | bir $E$ kümesinin $e_n$ yönündeki Steiner simetrizasyonu | @sec:isop-steiner |
| $h_K$ | bir $K$ dışbükey kümesinin destek fonksiyonu | @sec:isop-inequality |
| $u^*$ | $u$'nun simetrik azalan yeniden düzenlemesi | @sec:isop-rearrangement |
| $\operatorname{div}_E X$ | bir $X$ alanının $\partial^*E$ üzerindeki teğetsel diverjansı | @sec:isop-first-variation |
| $P_f(E)$ | $E$'nin $f(\nu_E)$ ağırlıklı çevresi | @sec:isop-neighbors |
| $W$ | bir $f$ ağırlığının Wulff şekli | @sec:isop-neighbors |
