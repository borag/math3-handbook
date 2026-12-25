---
title: Özet
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/summary.md
source_hash: "28473b98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- En küçükleyen bir küme, kendisinden kompakt bir kümede farklı olan bütün kümeler arasında en küçük çevreye sahiptir (@def:mnsr-minimizer). Bir kesme, bir köşenin, bir çarpının ve geniş bir şeridin en küçükleyen olmadığını gösterir.
- Bir sınır noktası etrafındaki küçük bir yuvarda $E$'nin, tümleyeninin ve çevrenin iki yandan sınırları vardır (@prop:mnsr-density). En küçükleyenlerin limitleri en küçükleyendir; çevreler ve sınırlar da yakınsar (@thm:mnsr-compactness).
- Lipschitz sınır pürüzsüzdür ve minimal yüzey denklemini çözer (@thm:mnsr-lipschitz-smooth). Her çözümün altındaki bölge bir en küçükleyendir (@thm:mnsr-graph-minimizes).
- Bir yuvarda küçük yönlü fazlalık, pürüzsüz bir grafik verir (@thm:mnsr-epsilon). Dolayısıyla tekil küme kapalıdır ve $\mathcal{H}^{n-1}$ için bir sıfır kümesidir (@cor:mnsr-reduced-regular).
- $r^{1-n} P(E; B(x, r))$ oranı azalmaz ve büyütmeler en küçükleyen konilerdir (@thm:mnsr-cones). Bir nokta ancak ve ancak bir büyütme konisi yarı uzay ise ya da yoğunluk $1$ ise regülerdir (@cor:mnsr-regular-cone).
- $k < N$ için $\mathbb{R}^k$'de tekil en küçükleyen koni yoksa, tekil kümenin boyutu $n \ge N$ için en çok $n - N$'dir (@thm:mnsr-dimension-reduction).
- Her ikisi için de regüler olan bir noktada birbirine değen iki en küçükleyen $E \subset F$, bu noktanın yakınında çakışır (@prop:mnsr-maximum-principle). $\mathbb{R}^2$ ve $\mathbb{R}^3$'teki en küçükleyen koniler yarı uzaylardır (@prop:mnsr-cones-low).
- Hacim üzerindeki bir kısıt ya da bir engel, bir hemen hemen en küçükleyen verir (@prop:mnsr-volume, @prop:mnsr-obstacle).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P(E; U)$ | $E$'nin $U$ içindeki çevresi | @sec:mnsr-minimizers |
| $\partial^* E$, $\nu_E$ | $E$'nin indirgenmiş sınırı ve dış normali | @sec:mnsr-minimizers |
| $\operatorname{reg}(E)$ | yakınında $E$'nin sınırının pürüzsüz olduğu ve $E$'nin bu sınırın bir yanı olduğu noktalar | @sec:mnsr-epsilon |
| $\operatorname{sing}(E)$ | $U$ içindeki diğer sınır noktaları | @sec:mnsr-epsilon |
| $\mathbf{e}(E; x, r, \nu)$ | $B(x, r)$ içinde $\nu$ yönü için yönlü fazlalık | @sec:mnsr-epsilon |
| $E_{x,r}$ | $x$ noktasında $1/r$ çarpanıyla büyütülmüş $E$ kümesi | @sec:mnsr-cones |
| $\Theta(E, x)$, $\Theta_\infty(E)$ | sınırın $x$ noktasındaki yoğunluğu ve sonsuzdaki yoğunluk | @sec:mnsr-cones |
