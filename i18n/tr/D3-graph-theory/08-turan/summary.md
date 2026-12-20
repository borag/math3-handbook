---
title: Özet
source: content/D3-graph-theory/08-turan/summary.md
source_hash: "d533ad7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\operatorname{ex}(n, H)$ ekstremal sayısı, $n$ köşeli ve $H$ içermeyen bir çizgenin sahip olabileceği en büyük ayrıt sayısıdır.
- Mantel: $\operatorname{ex}(n, K_3) = \lfloor n^2/4 \rfloor$ ve tek ekstremal çizge $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$'dir. $m$ ayrıtlı bir çizgenin en az $m(4m - n^2)/(3n)$ üçgeni vardır.
- Turán çizgesi $T_r(n)$, parçaları hemen hemen eşit olan tam $r$ parçalı çizgedir ve $t_r(n) \le (1 - \frac{1}{r}) \frac{n^2}{2}$ olur. Turán: $\operatorname{ex}(n, K_{r+1}) = t_r(n)$ ve tek ekstremal çizge $T_r(n)$'dir. İspatlar: bir $K_r$ üzerinde tümevarım ve bir köşeyi daha büyük dereceli bir köşenin üzerine kopyalayan Zykov simetrileştirmesi.
- Caro-Wei: rastgele bir sıralamayla $\alpha(G) \ge \sum_v 1/(\deg v + 1)$ bulunur. Tümleyende bu, Turán sınırını verir. Motzkin-Straus: simpleks üzerinde $\sum_{uv \in E} x_u x_v$ ifadesinin en büyük değeri $\frac{1}{2}(1 - 1/\omega)$'dir.
- Kararlılık: üçgeni olmayan ve $\delta > 2n/5$ olan bir çizge iki parçalıdır. $C_5$'in şişirilmesi, $2/5$'in keskin olduğunu gösterir.
- Kővári-Sós-Turán: yıldızların çifte sayımıyla $\operatorname{ex}(n, K_{s,t}) = O(n^{2 - 1/s})$ bulunur. $\operatorname{ER}_p$ kutupluluk çizgesinde $C_4$ yoktur, bu yüzden $\operatorname{ex}(n, C_4) = (\frac{1}{2} + o(1)) n^{3/2}$ olur.
- Erdős-Stone: $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ ayrıt, $K_{r+1}(t)$'yi zorunlu kılar. Böylece $\operatorname{ex}(n, H) = (1 - \frac{1}{\chi(H) - 1} + o(1)) \frac{n^2}{2}$ olur ve Turán yoğunluğu $\pi(H) = 1 - \frac{1}{\chi(H) - 1}$'dir. İki parçalı $H$ için $\operatorname{ex}(n, H)$'nin mertebesi çoğu zaman açıktır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{ex}(n, H)$ | $H$'nin ekstremal sayısı | @sec:tur-mantel |
| $T_r(n)$ | Turán çizgesi | @sec:tur-turan |
| $t_r(n)$ | $T_r(n)$'nin ayrıt sayısı | @sec:tur-turan |
| $\operatorname{ER}_p$ | $\mathbb{F}_p$ üzerindeki kutupluluk çizgesi | @sec:tur-bipartite |
| $\pi(H)$ | $H$'nin Turán yoğunluğu | @sec:tur-erdos-stone |
