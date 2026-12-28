---
title: Özet
source: content/F14-monoidal-categories/12-deligne-theorem/summary.md
source_hash: "740a1b9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kompakt kapalı kategoride $X^{\otimes n}$'nin bir $w$ permütasyonunun izi, $t = \dim X$ olmak üzere $t^{\operatorname{cyc}(w)}$'dir (@prop:dlgn-cycles).
- Karakteristik 0'da $S_n$'nin indirgenemez temsilleri $X^{\otimes n}$'yi Schur funktörlerine ayırır (@thm:dlgn-schur-decomposition). $S_\lambda(X)$'in boyutu, $(t + c) / h$ sayılarının $\lambda$'nın kutuları üzerinden çarpımıdır (@thm:dlgn-dimension).
- Büyümesi ılımlı olan bir nesneyi bir Schur funktörü sıfırlar ve nesnenin boyutu bir tam sayıdır (@prop:dlgn-growth-schur, @cor:dlgn-integer).
- Karakteristiği 0 olan cebirsel kapalı bir cisim üzerinde ılımlı büyüme, süper uzaylara giden bir funktör için tek koşuldur ve o zaman kategoriye bir süper grup karşılık gelir (@thm:dlgn-deligne, yalnızca ifade).
- $\operatorname{Rep}(S_t)$ bölüntü diyagramlarından kurulur. $t = n$ için $\operatorname{Rep}_K(S_n)$'ye giden tam bir funktörü vardır (@cor:dlgn-interpolation). Öbür $t$'ler için süper uzaylara giden hiçbir funktörü yoktur (@prop:dlgn-no-fibre).
- İhmal edilebilir morfizmalar en büyük öz tensör idealini oluşturur (@thm:dlgn-negligible) ve nilpotent endomorfizmaların izi 0 ise onlara göre bölüm yarı basittir (@thm:dlgn-semisimplification).
- Karakteristik $p$'de bu, $\mathsf{Ver}_p$'yi verir. $\mathsf{Ver}_5$ kategorisinin büyümesi ılımlıdır ve $X \otimes X \cong I \oplus X$ olan bir nesnesi vardır, dolayısıyla süper uzaylara giden hiçbir funktörü yoktur (@prop:dlgn-verlinde-small).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P_w$ | $w \in S_n$'nin $X^{\otimes n}$ üzerindeki etkisi | @sec:dlgn-permutations |
| $\operatorname{cyc}(w)$ | $w$'nin devirlerinin sayısı | @sec:dlgn-permutations |
| $\operatorname{ptr}_X$ | $X$ üzerinden kısmi iz | @sec:dlgn-permutations |
| $J_i$ | $K[S_n]$'deki Jucys-Murphy elemanı | @sec:dlgn-permutations |
| $S_\lambda(X)$ | $\lambda$'nın Schur funktörü | @sec:dlgn-schur |
| $\operatorname{Rep}_K(G, \varepsilon)$ | üzerlerinde $\varepsilon$'un parite olduğu temsiller | @sec:dlgn-theorem |
| $\mathsf{Par}(t)$ | bölüntü kategorisi | @sec:dlgn-partitions |
| $\operatorname{Rep}(S_t)$ | Deligne kategorisi | @sec:dlgn-partitions |
| $\mathcal{N}$ | ihmal edilebilir morfizmaların ideali | @sec:dlgn-negligible |
| $\mathsf{Ver}_p$ | Verlinde kategorisi | @sec:dlgn-negligible |
| $L_j$ | $J_j$ Jordan bloğunun $\mathsf{Ver}_p$'deki görüntüsü | @sec:dlgn-negligible |
