---
title: Özet
source: content/D7-extremal-combinatorics/01-turan-stability/summary.md
source_hash: "89c724b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $n$ köşeli ve $\lfloor n^2/4 \rfloor + 1$ ayrıtlı bir çizgede en az $\lfloor n/2 \rfloor$ üçgen vardır (@thm:tstb-rademacher). Bir ayrıt eklenmiş Turán çizgesinde üçgen sayısı kesin olarak budur.
- $k_s(G) > 0$ ve $s \ge 2$ ise $\frac{k_{s+1}}{k_s} \ge \frac{1}{s^2 - 1} \left( \frac{s^2 k_s}{k_{s-1}} - n \right)$ olur (@thm:tstb-moon-moser). Bu yüzden ayrıt sayısı Turán sınırından $\varepsilon \frac{n^2}{2}$ fazla olan bir çizgede en az $c\, n^{r+1}$ tane $K_{r+1}$ kopyası vardır; burada $c > 0$ yalnızca $r$ ve $\varepsilon$ değerlerine bağlıdır (@cor:tstb-many-cliques).
- $K_{r+1}$ içermeyen bir $G$ çizgesi için, aynı köşeler üzerinde en çok $r$ parçalı öyle bir $H$ tam çok parçalı çizgesi vardır ki her $v$ için $d_H(v) \ge d_G(v)$ olur (@thm:tstb-degree-majorization). Her parça, kalan köşeler içinde en büyük dereceli bir köşeden ve onun kalan köşeler içindeki komşu olmayan köşelerinden oluşur. Turán teoremi, eşitlik durumuyla birlikte buradan çıkar.
- $K_{r+1}$ içermeyen ve $t_r(n) - t$ ayrıtı olan bir çizge, en çok $t$ ayrıt silindikten sonra $r$-parçalı olur (@thm:tstb-furedi).
- Her $\varepsilon > 0$ için, $K_{r+1}$ içermeyen ve en az $t_r(n) - \delta n^2$ ayrıtı olan bir çizgenin $T_r(n)$ çizgesine düzenleme uzaklığı en çok $\varepsilon n^2$ olur; burada $\delta = \min \left( \frac{\varepsilon}{6}, \frac{\varepsilon^2}{2r} \right)$ alınır (@thm:tstb-stability).
- Üçgen içermeyen ve iki parçalı olmayan bir çizgenin en çok $\lfloor \frac{(n-1)^2}{4} \rfloor + 1$ ayrıtı vardır (@prop:tstb-nonbipartite). Bütün $r$ değerleri için sınır, $n \ge 2r + 1$ olduğunda $t_r(n) - \lfloor \frac{n}{r} \rfloor + 1$ sayısıdır; bu, Brouwer'in yalnızca ifade ettiğimiz bir teoremidir.
- $n$ köşeli ve $m$ ayrıtlı bir çizgenin iki parçalı olması için en az $D$ ayrıt silmek gerekiyorsa, bu çizgede en az $\frac{n}{6} \left( m + D - \frac{n^2}{4} \right)$ üçgen vardır (@lem:tstb-far).
- $K_{r+1}$ içermeyen ve $\delta(G) > \frac{3r - 4}{3r - 1}\, n$ koşulunu sağlayan bir çizge, $r \ge 2$ için, $r$-parçalıdır (@thm:tstb-aes). Beşgenin şişirilmesi ile bağımsız kümelerin birleştirmesi, bu sayının en iyi sayı olduğunu gösterir (@ex:tstb-join).
- Üçgen içermeyen bir çizge, en çok $\min \left( \frac{m}{2}, m - \frac{4m^2}{n^2} \right) \le \frac{n^2}{16}$ ayrıt silindikten sonra iki parçalı olur (@thm:tstb-efps). Erdős, $\frac{n^2}{25}$ sınırını sanı olarak öne sürdü ve bu sanı çözülmemiştir.
- Parçalar kısa bir algoritmayla bulunur (@alg:tstb-partition). Silinecek ayrıtların kesin sayısını bulmak bir en büyük kesim problemidir ve bir program bunu küçük çizgeler için çözer.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e(G)$ | $G$ çizgesinin ayrıt sayısı; $e(V_i)$, $V_i$ kümesinin içindeki ayrıtları sayar | @sec:tstb-furedi |
| $k_s(G)$ | $s$ köşeli tam alt çizgelerin sayısı | @sec:tstb-supersaturation |
| $N(v)$ | $v$ köşesinin komşuluğu | @sec:tstb-supersaturation |
| $T_r(n)$ | $n$ köşe üzerinde $r$ parçalı Turán çizgesi | @sec:tstb-supersaturation |
| $t_r(n)$ | $T_r(n)$ Turán çizgesinin ayrıt sayısı | @sec:tstb-majorization |
| $t(v)$ | $v$ köşesini içeren üçgenlerin sayısı | @sec:tstb-stability |
| $\delta(G)$ | $G$ çizgesinin en küçük derecesi | @sec:tstb-minimum-degree |
