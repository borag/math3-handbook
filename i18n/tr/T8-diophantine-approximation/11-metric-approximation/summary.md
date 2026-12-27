---
title: Özet
source: content/T8-diophantine-approximation/11-metric-approximation/summary.md
source_hash: "1d89f181"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $W(\psi)$, $\frac{\psi(q)}q$ değerinden küçük bir uzaklıkta sonsuz çoklukta sadeleşmiş kesir bulunan $\xi \in [0, 1)$ sayılarının kümesidir (@def:dmet-approximable). $\sum\psi(q)\frac{\varphi(q)}q$ yakınsaksa ölçüsü $0$ olur (@prop:dmet-convergence) ve ölçüsü her zaman $0$ ya da $1$'dir (@thm:dmet-gallagher).
- Ortalamada bağımsız olan kümelerin üst limitinin ölçüsü pozitiftir (@lem:dmet-quasi-independence). Bu, kesişimlerin sınırıyla (@lem:dmet-overlap) birlikte Duffin ve Schaeffer teoremini (@thm:dmet-duffin-schaeffer) ve Khinchin teoremini (@cor:dmet-khinchin) verir.
- Her $\psi$ için ölçü ancak ve ancak $\sum\psi(q)\frac{\varphi(q)}q$ ıraksaksa $1$'dir (@thm:dmet-koukoulopoulos-maynard, ispatsız ifade edildi).
- $W(\tau)$ kümesinin boyutu $\tau \geq 2$ için $\frac2\tau$ olur (@thm:dmet-jarnik-besicovitch).
- Schmidt oyununun kazandıran kümelerinin boyutu $1$'dir (@thm:dmet-winning-dimension) ve aynı $\alpha$ ile kazandıran sayılabilir çokluktaki kümenin ortak noktaları vardır (@prop:dmet-winning-intersection). Kötü yaklaşılabilir sayılar böyle bir kümedir (@thm:dmet-bad-winning).
- $m \geq 2$ değişkenli form sistemleri ve artmayan bir $\psi$ için sonucu $\sum r^{m-1}\psi(r)^n$ toplamı belirler (@thm:dmet-groshev).
- Littlewood sanısı, boyutu $0$ olan bir kümenin dışında doğrudur (@thm:dmet-littlewood-exceptions, ispatsız ifade edildi).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W(\psi)$ | $[0, 1)$ aralığındaki $\psi$-yaklaşılabilir sayıların kümesi | @sec:dmet-opening |
| $\Phi(x)$ | $\varphi(n)$ değerlerinin $n \leq x$ için toplamı | @sec:dmet-opening |
| $\mathrm{Bad}$ | kötü yaklaşılabilir sayıların kümesi | @sec:dmet-schmidt-game |
| $\mathrm{Bad}(i, j)$ | $i$ ve $j$ ağırlıklarıyla kötü yaklaşılabilir ikililerin kümesi | @sec:dmet-littlewood |
