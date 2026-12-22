---
title: "Özet"
source: content/G7-algebraic-varieties/07-bezout-theorem/summary.md
source_hash: "4da18f02"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $i_p(F, G)$ kesişim sayısı, düzlemin $p$'deki yerel halkasının $F$ ve $G$ modülündeki boyutudur (@def:bzt-number). Ancak ve ancak $p$'den ortak bir bileşen geçmiyorsa sonludur (@prop:bzt-finite).
- Onu yedi kural belirler ve bunlar bir algoritmadır (@thm:bzt-rules, @alg:bzt-number).
- $F$'nin pürüzsüz bir noktasında bu sayı $G$'nin mertebesidir (@prop:bzt-order). Genel olarak $i_p(F, G) \ge m_p(F)\,m_p(G)$'dir; eşitlik ancak ve ancak ortak teğet yoksa geçerlidir (@prop:bzt-multiplicities).
- Dereceleri $d$ ve $e$ olan ve ortak bileşeni olmayan iki eğri için $\sum_p i_p(F, G) = de$'dir (@thm:bzt-bezout). Resültant, bir noktadan geçen doğrular üzerindeki sayıları toplar (@prop:bzt-resultant).
- Pürüzsüz eğriler indirgenemezdir (@cor:bzt-smooth-irreducible). Derecesi $d$ olan indirgenemez bir eğri için $\sum_p \frac{1}{2}m_p(m_p - 1) \le \frac{1}{2}(d - 1)(d - 2)$'dir (@prop:bzt-singular-bound).
- Karakteristik $0$'da derecesi $d \ge 2$ olan pürüzsüz bir eğrinin, katlılıklarıyla sayıldığında, $3d(d - 2)$ büküm noktası vardır (@cor:bzt-flexes).
- Bir $H$ formu ancak ve ancak her ortak noktada $F$ ve $G$'nin idealinin içindeyse $AF + BG$'dir (@thm:bzt-noether). $F$'nin pürüzsüz noktaları için bu, sayılar arasında bir eşitsizliktir (@cor:bzt-noether-smooth).
- İki kübik dokuz farklı noktada kesişiyorsa bunların sekizinden geçen her kübik dokuzuncudan da geçer (@thm:bzt-cayley-bacharach).
- $P_X$ Hilbert polinomunun derecesi $\dim X$, başkatsayısı $\deg X/(\dim X)!$'dir (@prop:bzt-hilbert-dimension, @def:bzt-degree).
- Derecesi $e$ olan ve indirgenemez bir $X$ üzerinde özdeş olarak $0$ olmayan bir form, $X$'i, derecelerinin katlılıklarıyla toplamı $e \cdot \deg X$ olan bileşenlerde keser (@thm:bzt-hypersurface). Boyutu $0$ olan genel bir doğrusal kesitin $\deg X$ noktası vardır (@prop:bzt-linear-section).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(F, G)_p$ | düzlemin $\mathcal{O}_p$ yerel halkasında $F$ ve $G$'nin ideali | @sec:bzt-number |
| $i_p(F, G)$, $i_p(f, g)$ | $p$'deki kesişim sayısı | @sec:bzt-number |
| $S_m$, $A_m$ | $S$'nin ve $S/(F, G)$'nin derecesi $m$ olan parçaları | @sec:bzt-theorem |
| $\operatorname{Res}_y(F, G)$ | $y$'ye göre resültant | @sec:bzt-theorem |
| $P_X$ | $X$'in Hilbert polinomu | @sec:bzt-degree |
| $\deg X$ | $X$'in derecesi | @sec:bzt-degree |
| $M(-a)$ | dereceleri $a$ kadar kaydırılmış dereceli $M$ modülü | @sec:bzt-degree |
| $i_Z(X, F)$ | $X \cap V(F)$'nin $Z$ bileşeninin katlılığı | @sec:bzt-degree |
