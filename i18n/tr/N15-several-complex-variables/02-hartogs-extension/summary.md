---
title: "Özet"
source: content/N15-several-complex-variables/02-hartogs-extension/summary.md
source_hash: "fe0a7a14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $n \ge 2$ için bir Hartogs şekli üzerindeki bir fonksiyon, tek değişkende çemberler üzerindeki Cauchy integraliyle bütün polidiske genişler (@thm:hart-figure). Demek ki yalıtılmış tekil nokta, yalıtılmış sıfır ve kabuklarda delik yoktur (@cor:hart-isolated).
- Bir Reinhardt bölgesi üzerindeki holomorf bir fonksiyonun, kompakt alt kümeler üzerinde normal yakınsayan bir Laurent serisi vardır (@thm:hart-laurent).
- Bir kuvvet serisinin yakınsaklık bölgesi tamdır ve logaritmik dışbükeydir (@prop:hart-log-convex). Bir Reinhardt bölgesi bütün $z_j = 0$ düzlemleriyle kesişiyorsa fonksiyonları bu türden en küçük bölgeye genişler (@thm:hart-reinhardt).
- Cauchy dönüşümü düzlemde $\frac{\partial u}{\partial \bar z} = f$'yi çözer (@prop:hart-transform). Çözüm, ancak ve ancak $f$'nin bütün momentleri 0 ise kompakt desteklidir (@cor:hart-moments).
- $n \ge 2$ için, $f$ kompakt destekli olduğunda ve $\bar\partial f = 0$ olduğunda $\bar\partial u = f$ denkleminin kompakt destekli bir çözümü vardır (@thm:hart-compact).
- Demek ki $n \ge 2$ ise ve $\Omega \setminus K$ bağlantılıysa kompakt bir $K$ deliği kapanır (@thm:hart-extension).
- Bir sıfır kümesinin yakınında sınırlı olan bir fonksiyon onun üzerine genişler (@thm:hart-riemann). Bir sıfır kümesi bir bölgeyi ayırmaz (@cor:hart-connected). Koboyutu iki olan bir kümenin üzerine her fonksiyon genişler (@prop:hart-codim2).
- Bir polidisk üzerinde, $q \ge 1$ ile $(p, q)$ tipindeki her $\bar\partial$-kapalı pürüzsüz form tamdır (@thm:hart-dolbeault, @cor:hart-polydisc). $\mathbb{C}^2 \setminus \{0\}$ üzerinde bu yanlıştır (@prop:hart-punctured).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H$ | Hartogs şekli ya da onun genel biçimi | @sec:hart-figure |
| $\lvert \Omega \rvert$ | $z \in \Omega$ olan $(\lvert z_1 \rvert, \ldots, \lvert z_n \rvert)$ noktaları | @sec:hart-reinhardt |
| $\lvert \Omega \rvert^*$ | $\lvert \Omega \rvert$'nın 0 koordinatı olmayan noktaları | @sec:hart-reinhardt |
| $T_\rho$ | merkezi 0 ve yarıçapları $\rho_j > 0$ olan simit | @sec:hart-reinhardt |
| $c_\nu$ | $\nu \in \mathbb{Z}^n$ için Laurent katsayısı | @sec:hart-reinhardt |
| $\log \lvert \Omega \rvert$ | $\lvert \Omega \rvert^*$'ın noktalarının logaritmaları | @sec:hart-reinhardt |
| $\hat\Omega$ | $\Omega$'yı içeren en küçük tam, logaritmik dışbükey Reinhardt bölgesi | @sec:hart-reinhardt |
| $m_j$ | $\int \zeta^j f \, d\lambda$ momenti | @sec:hart-pompeiu |
| $\operatorname{supp} f$ | bir fonksiyonun ya da bir formun desteği | @sec:hart-compact |
