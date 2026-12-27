---
title: Özet
source: content/F9-forcing/06-independence-of-ch/summary.md
source_hash: "f1d5e512"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{Fn}(\kappa \times \omega, 2)$ kısmi sıralı kümesi $\kappa$ tane farklı yeni gerçek sayı ekler (@lem:cnch-rows). CH'yi çürütmek için $\omega_2^M$'nin hâlâ ikinci sayılamaz kardinal olduğunu da bilmemiz gerekir.
- Sonlu kümelerden oluşan her sayılamaz ailenin, ortak bir kökü olan ve geri kalan kısımları ayrık olan sayılamaz bir alt ailesi vardır (@lem:cnch-delta-system).
- Bu yüzden $J$ sayılabilir ise $\operatorname{Fn}(I, J)$, her $I$ kümesi için sayılabilir zincir koşulunu sağlar (@prop:cnch-ccc).
- $\mathbb{P}$, $M$ içinde ccc'yi sağlıyorsa, $M[G]$'nin eski kümeler arasındaki her fonksiyonunun her noktada yalnızca sayılabilir sayıda olanaklı değeri vardır (@lem:cnch-approximation). Bu yüzden $M[G]$'nin kardinalleri ve kofinaliteleri $M$'ninkilerdir (@thm:cnch-ccc-cardinals).
- $\omega_2^M$ satırla elde edilen genişlemede CH yanlıştır (@thm:cnch-not-ch). ZF tutarlıysa ZFC ne CH'yi ne de $\neg$CH'yi ispatlar (@thm:cnch-independence).
- $M$ içinde $\kappa^{\aleph_0} = \kappa$ ise $\kappa$ satır, güzel adların sayılmasıyla, kesin olarak $2^{\aleph_0} = \kappa$ verir (@thm:cnch-continuum). $\aleph_\omega$ değeri olanaksızdır.
- Sayılabilir koşullar hiçbir gerçek sayı eklemez ve bütün gerçek sayıların $\omega_1$ uzunluğunda bir listesini verir. Bu yüzden CH her $M$ üzerinde zorlanabilir (@thm:cnch-force-ch).
- Bir gerçek sayı, ancak ve ancak $M$ içinde kodu olan her kapalı ve hiçbir yerde yoğun olmayan kümeden kaçınıyorsa $M$ üzerinde bir Cohen gerçek sayısıdır (@thm:cnch-cohen-real). Eski gerçek sayıları sıfır ölçülü bir küme yapar (@prop:cnch-ground-null) ve bütün eski fonksiyonları baskılayan bir fonksiyon vermez (@prop:cnch-no-dominating).
- Kısmi sıralı kümenin otomorfizmaları adlar üzerinde etki eder (@lem:cnch-symmetry). Kalıtsal simetrik adlar ZF'nin bir $N$ modelini verir (@thm:cnch-symmetric-zf). $N$ içinde yeni gerçek sayıların kümesi sonsuzdur ve bir listesi yoktur, bu yüzden seçim aksiyomu yanlıştır (@thm:cnch-no-choice).
- Bir program sonlu ailelerde Δ-sistemleri bulur (@alg:cnch-delta).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $g_\alpha$ | jenerik tablonun $\alpha$ satırı, yeni bir gerçek sayı | @sec:cnch-opening |
| $\omega_\alpha^M$ | $M$'nin $\omega_\alpha$ dediği ordinal | @sec:cnch-opening |
| $G_x$ | $x \in 2^\omega$ elemanının sonlu parçalarının filtresi | @sec:cnch-cohen-reals |
| $M[x]$ | $M[G_x]$ genişlemesi; burada $x$, $M$ üzerinde bir Cohen gerçek sayısıdır | @sec:cnch-cohen-reals |
| $[T]$ | $T$ ağacının dallarının kapalı kümesi | @sec:cnch-cohen-reals |
| $N_s$ | $x \in 2^\omega$ elemanlarından $s$ ile başlayanların kümesi | @sec:cnch-cohen-reals |
| $\pi \tau$ | $\tau$ adının $\pi$ otomorfizmasıyla taşınmış hâli | @sec:cnch-symmetric |
| $a_n$, $A$ | bir sayı kümesi olarak $n$ satırı ve bütün satırların kümesi | @sec:cnch-symmetric |
| $\operatorname{fix}(E)$ | $E$'nin her elemanını sabit bırakan permütasyonlar | @sec:cnch-symmetric |
| $\mathrm{HS}$ | $M$ içindeki kalıtsal simetrik adların sınıfı | @sec:cnch-symmetric |
| $N$ | $\{\tau_G : \tau \in \mathrm{HS}\}$ simetrik alt modeli | @sec:cnch-symmetric |
| $p \Vdash_N \varphi$ | $p$ koşulu, $\varphi$'nin $N$ içinde doğru olmasını zorlar | @sec:cnch-symmetric |
