---
title: Özet
source: content/D14-computational-complexity/03-space-complexity/summary.md
source_hash: "7419ea8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $n$ uzunluğunda bir girdide, en çok $s \geq 1$ çalışma hücresini ziyaret eden bir makinenin en çok $(n + 2) \, 2^{cs}$ konfigürasyonu vardır (@lem:spcx-configurations).
- $S$ alanda kurulabilir olsun. $S(n) \geq n + 1$ ise $\mathrm{NTIME}(S) \subseteq \mathrm{SPACE}(S)$ olur. $S(n) \geq \log n$ ise $\mathrm{NSPACE}(S)$, $\mathrm{DTIME}(2^{cS})$ sınıflarının birleşiminin içindedir (@thm:spcx-space-time).
- $g(n) \geq \log n$ alanda kurulabilir ve $1 \leq f(n) = o(g(n))$ ise $\mathrm{SPACE}(f) \subsetneq \mathrm{SPACE}(g)$ olur (@thm:spcx-hierarchy). Dolayısıyla $\mathrm{L} \subsetneq \mathrm{PSPACE}$ olur (@cor:spcx-l-pspace).
- $\le_{\ell}$ geçişkendir (@prop:spcx-log-composition) ve $\mathrm{PATH}$ NL-tamdır (@thm:spcx-path-nl-complete).
- $S(n) \geq \log n$ alanda kurulabilir ise $\mathrm{NSPACE}(S) \subseteq \mathrm{SPACE}(S^2)$ (@thm:spcx-savitch) ve $\mathrm{NSPACE}(S) = \mathrm{coNSPACE}(S)$ olur (@thm:spcx-immerman-szelepcsenyi). Dolayısıyla $\mathrm{NPSPACE} = \mathrm{PSPACE}$ ve $\mathrm{NL} = \mathrm{coNL}$ olur.
- $\mathrm{TQBF}$ ve genelleştirilmiş coğrafya oyunu $\le_p$ altında PSPACE-tamdır (@thm:spcx-tqbf, @thm:spcx-geography).
- $p$ asal olsun ve $P$, $\mathbb{F}_p$ üzerinde $\deg P < p - 1$ olan bir polinom olsun. O zaman $P(\lambda \tau + v)$ değerlerinin $\lambda = 1, \dots, p - 1$ üzerinden toplamı $-P(v)$'dir (@lem:spcx-dirty-sum). $m \geq 1$ için en az $m / \log(2m)$ tane, $2m$'yi aşmayan asal vardır (@lem:spcx-primes).
- Yüksekliği en çok $h$ olan, her köşesinde en çok $d \geq 2$ çocuk bulunan ve değerleri $b$ bitlik olan bir ağaç alın. Ağacın verileri $\sigma$ alanında hesaplanıyorsa, kökünün değeri $O(db + h \log(db) + \sigma)$ alanında hesaplanır (@thm:spcx-cook-mertz).
- $T(n) \geq n$ ise ve $\operatorname{bin}(T(n))$, $O(\sqrt{T \log T})$ alanında hesaplanıyorsa $\mathrm{DTIME}(T) \subseteq \mathrm{SPACE}(\sqrt{T \log T})$ olur (@thm:spcx-williams). Dolayısıyla $\mathrm{SPACE}(n)$ içindeki en az bir küme, $\mathrm{DTIME}(n^{2 - \varepsilon})$ sınıfında hiçbir $\varepsilon > 0$ için bulunmaz (@cor:spcx-williams-lower).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{SPACE}(S)$, $\mathrm{NSPACE}(S)$ | $O(S(n))$ alanında, sırasıyla tahminsiz ve tahminli olarak karar verilen kümeler | @sec:spcx-classes |
| $\mathrm{L}$, $\mathrm{NL}$ | $\mathrm{SPACE}(\log n)$ ve $\mathrm{NSPACE}(\log n)$ | @sec:spcx-classes |
| $\mathrm{PSPACE}$, $\mathrm{NPSPACE}$ | polinom alanda, sırasıyla tahminsiz ve tahminli olarak karar verilen kümeler | @sec:spcx-classes |
| $A \le_{\ell} B$ | $A$, $B$'ye logaritmik alanda indirgenir | @sec:spcx-log-space |
| $\mathrm{PATH}$ | yönlü çizgede yol problemi | @sec:spcx-log-space |
| $\mathrm{coNSPACE}(S)$, $\mathrm{coNL}$ | $\mathrm{NSPACE}(S)$ içindeki ve $\mathrm{NL}$ içindeki kümelerin tümleyenleri | @sec:spcx-counting |
| $R_i$, $r_i$ | en çok $i$ ayrıtla $s$'den ulaşılan köşeler ve bunların sayısı | @sec:spcx-counting |
| $\mathrm{TQBF}$ | doğru olan niceleyicili Boole formülleri | @sec:spcx-tqbf |
| $v_u$, $f_u$ | bir ağacın bir $u$ köşesinin değeri ve fonksiyonu | @sec:spcx-tree |
| $q_j(i)$, $g_j(i)$ | $j$ kafasının $i$ aralığının başındaki bloğu ve bu aralıktaki hareketi | @sec:spcx-williams |
