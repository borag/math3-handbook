---
title: Özet
source: content/D1-discrete-mathematics/05-inclusion-exclusion/summary.md
source_hash: "12e724bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İki küme için $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ olur (@prop:ie-two-sets). Üç küme için üçlü kesişim de gerekir (@prop:ie-three-sets). Kesişimler özenle hesaplanmalıdır: 4 ile 6'nın ortak katları 12'nin katlarıdır.
- İçerme ve dışlama ilkesi, $n$ özelliğin hiçbirine sahip olmayan elemanları $\sum_J (-1)^{\lvert J \rvert} \lvert A_J \rvert$ olarak sayar (@thm:inclusion-exclusion). İspat her elemanı sayar: $m \ge 1$ özelliğe sahip bir eleman $(1 - 1)^m = 0$ ekler. $\lvert A_J \rvert$ yalnızca $\lvert J \rvert$ sayısına bağlı olduğunda toplamın $n + 1$ terimi vardır (@cor:ie-symmetric).
- $[n]$'nin düzensiz sıralamaları, yani sabit noktası olmayan permütasyonları (@def:derangement), $D_n = n! \sum_{k=0}^{n} (-1)^k / k!$ tanedir (@thm:derangement-count) ve $D_n = n D_{n-1} + (-1)^n$ olur. Tam $\binom{n}{k} D_{n-k}$ permütasyonun $k$ sabit noktası vardır. N1 ile Bağlantı kısmında $D_n / n!$, $1/e$'ye yakınsar.
- $n$ elemanlı bir kümeden $k$ elemanlı bir kümeye örten fonksiyonların sayısı $\operatorname{Sur}(n, k) = \sum_j (-1)^j \binom{k}{j} (k-j)^n$ olur (@def:surjection-count, @thm:surjection-count) ve boş olmayan $k$ bloğa bölüntülerin sayısı $S(n, k)$ olmak üzere $\operatorname{Sur}(n, k) = k! \, S(n, k)$ olur (@prop:ie-stirling-formula).
- Euler phi fonksiyonu $\varphi(n)$, $\gcd(m, n) = 1$ olan $m \in [n]$ elemanlarını sayar (@def:euler-phi) ve çarpım $n$'nin asal bölenleri üzerinden alınmak üzere $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$ olur (@thm:totient-formula). Bir kalbur, $m \le n$ olan bütün $m$'ler için $\varphi(m)$'yi bir kerede hesaplar (@alg:totient-sieve).
- Dönüşümlü toplam $(-1)^t S_t$ teriminden sonra kesilirse, çift $t$ için bir üst sınır, tek $t$ için bir alt sınırdır (@thm:bonferroni). $t = 1$ durumu birleşim sınırıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D_n$ | $[n]$ kümesinin düzensiz sıralamalarının sayısı | @sec:derangements |
| $\operatorname{Sur}(n, k)$ | $n$ elemanlı bir kümeden $k$ elemanlı bir kümeye örten fonksiyonların sayısı | @sec:surjections |
