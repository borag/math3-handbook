---
title: Özet
source: content/C1-numerical-analysis/04-best-approximation/summary.md
source_hash: "5ec2bc56"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu boyutlu bir alt uzaydan en iyi yaklaşım her zaman vardır (@thm:bap-existence). 2-normunda tektir (@prop:bap-unique-2-norm), 1-normunda tek olmak zorunda değildir; maksimum normunda $\mathcal{P}_n$ içinden tektir.
- Tek terimli tabanla en küçük kareler yöntemi, koşul sayısı her satırda yaklaşık 30 katına çıkan Hilbert matrisine götürür (@def:bap-hilbert, @fig:bap-hilbert). Ortogonal bir taban, normal denklemleri köşegen yapar (@eq:bap-ls-orth).
- Ortogonal polinomlar üç terimli indirgeme bağıntısını sağlar (@thm:bap-three-term) ve sıfırları gerçek, basit ve aralığın içindedir (@prop:bap-zeros-real). Legendre polinomları $w = 1$ durumudur.
- $T_n(\cos \theta) = \cos n\theta$ eşitliği Chebyshev polinomlarını tanımlar (@def:bap-chebyshev-t). Bu polinomlar $T_{n + 1} = 2x T_n - T_{n - 1}$ bağıntısını sağlar. $[-1, 1]$ üzerinde $n$ dereceli monik polinomlar arasında en küçük maksimum normuna $2^{1 - n} T_n$ sahiptir (@thm:bap-chebyshev-minimal).
- $p$, $n$ dereceli en iyi düzgün yaklaşımdır ancak ve ancak $f - p$ farkı $n + 2$ noktada eşit salınım yapıyorsa (@thm:bap-equioscillation). Herhangi $n + 2$ noktadaki dönüşümlü işaretler, $E_n(f)$ için bir alt sınır verir (@prop:bap-de-la-vallee-poussin) ve Remez algoritması en iyi yaklaşımı hesaplamak için bundan yararlanır.
- $f^{(\nu)}$ sınırlı değişimliyse $f$'nin Chebyshev katsayıları $k^{-\nu - 1}$ gibi azalır (@prop:bap-bv-decay). $f$, Bernstein elipsi $E_\rho$ içinde analitikse katsayılar $\rho^{-k}$ gibi azalır (@thm:bap-analytic-decay).
- Chebyshev interpolasyon polinomunun hatası, en iyi yaklaşımın hatasının en çok $2 + \frac{2}{\pi} \log(n + 1)$ katıdır (@prop:bap-near-best). Bu yüzden uygulamada Chebyshev noktalarında interpolasyon yapar ve Clenshaw algoritmasıyla değerlendiririz.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E_n(f)$ | $f$'nin en çok $n$ dereceli polinomlarla en iyi düzgün yaklaşımının hatası | @sec:bap-normed |
| $H_n$ | $n$ mertebeli Hilbert matrisi, elemanları $1/(i + j + 1)$ | @sec:bap-least-squares |
| $P_k$ | $k$ dereceli Legendre polinomu | @sec:bap-least-squares |
| $T_n$ | $n$ dereceli Chebyshev polinomu, $T_n(\cos \theta) = \cos n\theta$ | @sec:bap-chebyshev |
| $a_k$ | $f$'nin Chebyshev katsayıları | @sec:bap-series |
| $E_\rho$ | Bernstein elipsi, $\lvert z \rvert = \rho$ çemberinin $x = \frac{1}{2}(z + z^{-1})$ altındaki görüntüsü | @sec:bap-series |
