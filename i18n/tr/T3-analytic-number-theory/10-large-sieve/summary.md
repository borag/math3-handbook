---
title: "Özet"
source: content/T3-analytic-number-theory/10-large-sieve/summary.md
source_hash: "822d92f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Büyük elek eşitsizliği, aralarındaki uzaklıklar en az $\delta$ olan noktalar için $\sum_r |S(\alpha_r)|^2$'yi $(N + \frac1\delta) \sum |a_n|^2$ ile sınırlar (@thm:anls-additive). Paydaları en çok $Q$ olan bütün kesirler için sabit $N + Q^2$'dir (@cor:anls-farey).
- Bir matris için bir sınır, devriği için de bir sınırdır (@lem:anls-duality). İspat bunu ve genelleştirilmiş Hilbert eşitsizliğini kullanır (@thm:anls-hilbert).
- $p$ modülünde $\nu(p)$ sınıfa hiç uğramayan bir kümenin kesirlerdeki toplamları büyüktür. Bu; eleği (@thm:anls-sieve), bir aralıktaki ya da bir sınıftaki asallar için 2 çarpanını (@thm:anls-brun-titchmarsh) ve ikiz asallar için Brun'un mertebesini (@cor:anls-twin) verir.
- Gauss toplamları eşitsizliği ilkel karakterlere taşır (@thm:anls-multiplicative). $mn \le u$ üzerinden bir maksimumun bedeli tek bir logaritmadır (@thm:anls-bilinear).
- $\big|\sum a_n n^{-it}\big|^2$'nin $T$ uzunluğundaki bir aralık üzerindeki integrali $\sum |a_n|^2 (T + O(n))$'dir (@thm:anls-mean-value). Demek ki $\int_0^T |\zeta(\frac12 + it)|^2 \, dt = T \log T + O(T)$'dir (@thm:anls-zeta-mean-square).
- $N$'ye kadar asallardan yalnız sınırlı sayıda olanının $N^\varepsilon$'a kadar karesel kalan olmayanı yoktur (@thm:anls-linnik).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S(\alpha)$ | $M < n \le M + N$ üzerinden $\sum a_n e(n\alpha)$ | @sec:anls-opening |
| $\Delta$ | büyük elek eşitsizliğinde bir sabit | @sec:anls-opening |
| $\delta$ | noktaların çember üzerindeki en küçük uzaklığı | @sec:anls-points |
| $\nu(p)$ | bir kümenin $p$ modülünde hiç uğramadığı sınıfların sayısı | @sec:anls-sieve |
| $h(q)$, $L$ | $\frac{\nu(p)}{p - \nu(p)}$'nin $p \mid q$ üzerinden çarpımı ve bunun karesiz $q \le Q$ üzerinden toplamı | @sec:anls-sieve |
| $\pi(x; q, a)$ | $p \equiv a \pmod q$ olan $p \le x$ asallarının sayısı | @sec:anls-sieve |
| $n_p$ | $p$ modülünde en küçük karesel kalan olmayan | @sec:anls-nonresidues |
