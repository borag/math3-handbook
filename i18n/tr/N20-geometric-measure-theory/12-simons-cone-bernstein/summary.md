---
title: Özet
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/summary.md
source_hash: "448d97fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $S^k \times S^k$ simetrisine sahip bir hiperyüzey, çeyrek düzlemde bir eğridir ve alanı, $(uv)^k$ ağırlığıyla alınan uzunluktur (@prop:scon-weight). Koni, maliyeti $\frac{\sqrt2}{2k+1}$ olan köşegendir.
- Alanın ikinci varyasyonu $\int_M \lvert \nabla \varphi \rvert^2 - \lvert A \rvert^2 \varphi^2$ ifadesidir (@thm:scon-second-variation). Çevreyi en küçükleyen bir kümenin regüler kısmı kararlıdır (@prop:scon-minimizer-stable).
- $\lvert A \rvert^2 = c / r^2$ olan bir minimal koni ancak ve ancak $c \le \frac{(n-3)^2}{4}$ ise kararlıdır (@prop:scon-cone-stability).
- Bir minimal hiperyüzey üzerinde $\frac12 \Delta \lvert A \rvert^2 = \lvert \nabla A \rvert^2 - \lvert A \rvert^4$ olur (@thm:scon-simons-identity).
- $3 \le n \le 7$ için, tepe noktası dışında pürüzsüz olan kararlı bir minimal koni bir hiperdüzlemdir (@thm:scon-stable-cones).
- $\mathbb{R}^n$ içinde çevreyi en küçükleyen bir kümenin sınırı $n \le 7$ için pürüzsüzdür. Tekil noktaları $n = 8$ için yalıtılmıştır ve tekil kümenin boyutu $n \ge 9$ için en çok $n - 8$'dir (@thm:scon-regularity).
- $S^k \times S^k$ üzerindeki koni, $k \ge 3$ için en küçük alana sahiptir; bu, diverjansı her bir tarafta belli bir işaret taşıyan bir vektör alanıyla gösterilir (@thm:scon-simons). Dolayısıyla $8$ boyutu keskindir (@cor:scon-sharp).
- Minimal yüzey denkleminin bütün $\mathbb{R}^m$ üzerindeki bir çözümü $m \le 7$ için afindir (@thm:scon-bernstein); gradyanı sınırlıysa her $m$ için afindir (@thm:scon-moser). $\mathbb{R}^8$ üzerinde başkaları da vardır (@rem:scon-nonaffine).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $M_\gamma$ | çeyrek düzlemdeki bir $\gamma$ eğrisi üzerindeki hiperyüzey | @sec:scon-opening |
| $A$, $\lvert A \rvert$ | bir hiperyüzeyin ikinci temel formu ve asli eğriliklerin kareleri toplamının karekökü | @sec:scon-second-variation |
| $H$ | ortalama eğrilik, yani asli eğriliklerin toplamı | @sec:scon-second-variation |
| $Q(\varphi)$ | alanın $\varphi$ yönündeki ikinci varyasyonu | @sec:scon-second-variation |
| $\delta_i f$ | $f$'nin bir hiperyüzey boyunca gradyanının $i$ bileşeni | @sec:scon-simons-identity |
| $\lvert \nabla A \rvert$ | ikinci temel formun türevinin uzunluğu | @sec:scon-simons-identity |
| $\xi$ | Simons konisinin $\nabla f / \lvert \nabla f \rvert$ vektör alanı | @sec:scon-simons-cone |
| $\lambda_1(R)$ | bir koninin $1 < r < R$ halkası üzerinde ikinci varyasyonun birinci özdeğeri | @sec:scon-computing |
