---
title: Özet
source: content/P7-mathematical-statistics/06-delta-method/summary.md
source_hash: "f828d6e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $r_n (T_n - \theta) \Rightarrow T$ ise $r_n (\varphi(T_n) - \varphi(\theta)) \Rightarrow \dot\varphi_\theta T$ olur (@thm:dlth-delta). Türevin $0$ olduğu yerde ikinci mertebe belirleyicidir (@thm:dlth-second-order).
- Bir örneklem kantili neredeyse göstergelerin bir ortalamasıdır (@thm:dlth-bahadur), dolayısıyla birkaç kantilin normal bir ortak limit dağılımı vardır (@cor:dlth-quantiles).
- Hájek izdüşümü en iyi toplamdır (@thm:dlth-hajek-projection). $U$-istatistiklerinin (@thm:dlth-u-statistics) ve herhangi iki dağılım için Wilcoxon istatistiğinin (@prop:dlth-wilcoxon-projection) limit dağılımlarını verir.
- Eşit dağılımlar altında doğrusal bir rank istatistiği neredeyse düzgün değişkenlerin fonksiyonlarının bir toplamıdır (@thm:dlth-rank).
- $r$ koşullu bir hipotez için olabilirlik oranı, Wald ve skor istatistikleri neredeyse eşittir ve limit dağılımları $\chi^2_r$'dir (@thm:dlth-wilks). Hücrelerden kestirilen her parametre, Pearson istatistiğinin bir serbestlik derecesine mal olur (@thm:dlth-pearson).
- Sınırdaki tek bir parametre için limit dağılımının yarısı $0$'da bir kütle, yarısı $\chi^2_1$'dir (@thm:dlth-boundary).
- En büyük şapka değeri $0$'a gidiyorsa $F$ testi limitte normal hatalara ihtiyaç duymaz (@thm:dlth-f-test).
- Limit dağılımı bir nokta değilse bootstrap, ortalamaların pürüzsüz fonksiyonları için tutarlıdır (@thm:dlth-bootstrap). Normal dağılımın ilk düzeltmesini çarpıklık verir (@thm:dlth-edgeworth).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $o_P(\cdot)$, $O_P(\cdot)$ | olasılıkta küçük, olasılıkta sınırlı | @sec:dlth-delta |
| $\varphi$ | delta yöntemindeki dönüşüm | @sec:dlth-delta |
| $\hat T$ | $T$'nin Hájek izdüşümü | @sec:dlth-projections |
| $\zeta_1$ | $h_1(X_1)$'in varyansı | @sec:dlth-projections |
| $Q_n^L$ | olabilirlik oranı istatistiği | @sec:dlth-wilks |
| $Q_n^W$ | Wald istatistiği | @sec:dlth-wilks |
| $Q_n^S$ | skor istatistiği | @sec:dlth-wilks |
| $P^*$ | veri verildiğinde olasılık | @sec:dlth-bootstrap |
