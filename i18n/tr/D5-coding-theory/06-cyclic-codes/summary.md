---
title: "Özet"
source: content/D5-coding-theory/06-cyclic-codes/summary.md
source_hash: "ca3d1c5e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan devirli kodlar, $R_n = \mathbb{F}_q[x]/(x^n - 1)$'in idealleridir. Her birini $x^n - 1$'in monik bir $g$ böleni üretir ve boyutu $n - \deg g$'dir.
- $h = (x^n - 1)/g$ denetim polinomu bir denetim matrisi verir. Katsayıları ters sırada yazılmış ve $h(0)$'a bölünmüş hâli dual kodu üretir.
- $\deg g$ hücreli bir kaydırma yazmacı bölmeyle kodlar ve $y \bmod g$ sendromunu hesaplar. Uzunluğu en çok $n - k$ olan her hata patlaması saptanır.
- $\gcd(n, q) = 1$ için devirli bir kod, siklotomik yan kümelerin bir birleşimi olan $T$ tanımlayıcı kümesiyle verilir. Bir kelime, dönüşümü $T$ üzerinde 0 olduğunda koddadır. $s$ yan küme için böyle $2^s$ kod vardır.
- $\gcd(n, q) = 1$ için her devirli kodun tek bir üreten idempotenti vardır. Dönüşümü $T$ üzerinde 0, başka yerlerde 1'dir.
- İkili karesel kalan kodlarının uzunluğu bir $p \equiv \pm 1 \pmod 8$ asalı, boyutu $(p + 1)/2$'dir. Tek sayı olan en küçük ağırlıkları $d$ için $d^2 \ge p$'dir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R_n$ | $\mathbb{F}_q[x]/(x^n - 1)$ halkası | @sec:cycc-opening |
| $g$ | devirli bir kodun üreteç polinomu | @sec:cycc-ideals |
| $h$ | $(x^n - 1)/g$ denetim polinomu | @sec:cycc-ideals |
| $T$ | devirli bir kodun tanımlayıcı kümesi | @sec:cycc-zeros |
| $Q$, $N$ | $p$ modülünde sıfırdan farklı kareler ve kare olmayanlar | @sec:cycc-qr |
| $\mu_u$ | konumların $i \mapsto ui$ permütasyonu | @sec:cycc-limits |
