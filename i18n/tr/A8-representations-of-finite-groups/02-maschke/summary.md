---
title: "Özet"
source: content/A8-representations-of-finite-groups/02-maschke/summary.md
source_hash: "d361b98e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir temsil, indirgenemez temsillerin direkt toplamı ise tam indirgenebilirdir (@def:msk-completely-reducible); buna denk olarak, her alt temsilin değişmez bir tümleyeni varsa tam indirgenebilirdir.
- Maschke teoremi: $\operatorname{char} k \nmid |G|$ iken bir izdüşümün $\bar{\pi}$ ortalaması örgüleyen bir izdüşümdür, dolayısıyla her temsil tam indirgenebilirdir (@thm:msk-maschke) ve $k[G]$ yarı basittir (@cor:msk-semisimple). $\operatorname{char} k$, $|G|$'yi böldüğünde $N = \sum_g g$ için $N^2 = 0$ olur ve $k[G]$ yarı basit değildir (@prop:msk-converse).
- $e$ ortalama alma elemanı merkezî bir idempotent elemandır ve $\rho(e)$, $V^G$ üzerine izdüşürür (@def:msk-averaging). Karakteristik $0$ iken $\dim V^G$, izlerin ortalamasıdır (@prop:msk-invariants-dim) ve bu, Burnside lemmasını verir.
- $\mathbb{C}$ üzerinde bir iç çarpımın ortalamasını almak değişmez bir iç çarpım verir (@thm:msk-invariant-inner-product), dolayısıyla her temsil uygun bir tabanda üniterdir (@def:msk-unitary). O zaman ortogonal tümleyenler değişmezdir (@cor:msk-unitary-complement) ve her $\rho(g)$ köşegenleştirilebilirdir, özdeğerleri birim kökleridir (@prop:msk-diagonalizable).
- İndirgenemez bir $W$'nin $V$'deki katlılığı $\dim\operatorname{Hom}_G(W, V)$'dir (@prop:msk-multiplicity-hom) ve $\dim\operatorname{End}_G(V)$, katlılıkların karelerinin toplamıdır.
- $\mathbb{C}[G]$ her indirgenemez $W$'yi tam olarak $\dim W$ kez içerir, dolayısıyla $|G| = \sum (\dim W)^2$ olur (@thm:msk-regular). $\hat{f}(\rho) = \sum_g f(g)\rho(g)$ Fourier dönüşümü $\mathbb{C}[G]$'yi $\prod \operatorname{End}(W_i)$ üzerine götürür (@def:msk-fourier).
- İndirgenemez parçalar cisme bağlıdır. Mertebesi $3$ olan dönme $\mathbb{Q}$ ve $\mathbb{R}$ üzerinde indirgenemezdir ve $\mathbb{C}$ üzerinde ayrışır. $S_3$'ün düzleminin $\mathbb{F}_3$ üzerinde, tümleyeni olmayan değişmez bir doğrusu vardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\bar{\pi}$ | bir izdüşümün $G$ üzerinden ortalaması | @sec:msk-maschke |
| $e$ | $k[G]$'nin $\frac{1}{\lvert G \rvert}\sum_g g$ ortalama alma elemanı | @sec:msk-averaging |
| $\langle u, v \rangle_G$ | ortalaması alınmış, $G$ altında değişmez iç çarpım | @sec:msk-unitary |
| $m_W(V)$ | indirgenemez bir $W$'nin $V$'deki katlılığı | @sec:msk-isotypic |
| $V_W$ | $W$ tipindeki izotipik bileşen | @sec:msk-isotypic |
| $\hat{f}(\rho)$ | $f$'nin bir temsildeki Fourier dönüşümü | @sec:msk-group-algebra |
