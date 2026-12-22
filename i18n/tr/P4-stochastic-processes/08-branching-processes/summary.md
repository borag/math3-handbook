---
title: "Özet"
source: content/P4-stochastic-processes/08-branching-processes/summary.md
source_hash: "96162740"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $p_1 < 1$ ise bir soy ya tükenir ya da sonsuza gider. Ancak ve ancak $m \le 1$ ise kesin olarak tükenir (@thm:brp-criticality).
- $0$'dan başlayan $s \mapsto f(s)$ yinelemesi $q$ tükenme olasılığını bulur. Küçük bir adım küçük bir hata demek değildir, ama $f$'nin $q$'daki eğimi bir sınır verir (@alg:brp-extinction, @eq:brp-stop).
- $0 < \sigma^2 < \infty$ olan kritik bir soy $n$ anında yaklaşık $\frac{2}{\sigma^2 n}$ olasılıkla hayattadır. O zaman büyüklüğü yaklaşık $n$ çarpı ortalaması $\frac{\sigma^2}{2}$ olan üstel bir değişkendir (@thm:brp-kolmogorov-critical, @prop:brp-yaglom).
- $1 < m < \infty$ için $Z_n/m^n$ oranı bir $W$ limitine yakınsar. $\mathbb{E}[\xi \log^+ \xi] < \infty$ ise hayatta kalma hâlinde $W > 0$'dır, aksi hâlde $W = 0$'dır (@thm:brp-kesten-stigum). İspat, omurgası olan bir ağaç kullanır; omurganın üyelerinin çocukları büyüklük yanlı dağılıma uyar (@lem:brp-spine).
- $N$ toplam soyu, $S_j - j$ yürüyüşünün $-1$'de olduğu ilk zamandır ve $\mathbb{P}(N = n) = \frac1n \mathbb{P}(S_n = n - 1)$'dir (@prop:brp-dwass). Poisson yavrular için bu, Borel dağılımıdır (@cor:brp-borel).
- Birkaç tip varken ortalama matrisi ilkel olsun ve süreç tekil olmasın. O zaman en büyük $\rho$ özdeğeri $m$'nin yerini alır (@prop:brp-multitype).
- Bir Reed-Frost salgınının başlangıcı, ilk $k$ vaka için en çok $(R_0 + R_0^2) k^2/n$ hatayla, ortalaması $R_0$ olan bir dallanma sürecine yakındır (@thm:brp-epidemic). Dolayısıyla büyük bir salgın $R_0 > 1$ gerektirir ve o zaman bile yaklaşık $q$ olasılıkla gerçekleşmez.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\xi$, $p_k$ | bir bireyin çocuk sayısı ve onun dağılımı | @sec:brp-criticality |
| $Z_n$ | $n$ kuşağının büyüklüğü | @sec:brp-opening |
| $f$, $f_n$ | $\xi$'nin üreten fonksiyonu ve onun $n$-inci yinelemesi | @sec:brp-criticality |
| $m$ | ortalama çocuk sayısı | @sec:brp-criticality |
| $q$ | tükenme olasılığı | @sec:brp-criticality |
| $W_n$, $W$ | $Z_n/m^n$ oranı ve limiti | @sec:brp-martingale |
| $\hat p_k$ | büyüklük yanlı dağılım | @sec:brp-martingale |
| $\mathbb{Q}$ | omurgalı ağacın dağılımı | @sec:brp-martingale |
| $S_j$ | ilk $j$ bireyin çocuk sayısı | @sec:brp-progeny |
| $L_j$ | $j$ adımdan sonra listenin uzunluğu | @sec:brp-progeny |
| $N$ | toplam soy | @sec:brp-progeny |
| $M$, $\rho$, $u$ | ortalama matrisi, en büyük özdeğeri ve bir özvektör | @sec:brp-multitype |
| $T$ | bir salgının son büyüklüğü | @sec:brp-epidemics |
| $R_0$ | temel üreme sayısı | @sec:brp-epidemics |
