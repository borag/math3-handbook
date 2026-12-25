---
title: "Özet"
source: content/T3-analytic-number-theory/09-exponential-sums/summary.md
source_hash: "27b3a1f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $e(n\alpha)$'nın bir toplamı mutlak değerce en çok $\frac{1}{2 \lVert \alpha \rVert}$'dır (@lem:anex-geometric) ve $\alpha$'ya yakın bir $\frac aq$ kesri, böyle sınırların bir toplamını denetler (@lem:anex-sum-minima). Tam sayılardan uzak duran monoton bir türev, $N$'nin bulunmadığı bir sınır verir (@thm:anex-kusmin-landau).
- Weyl, faz doğrusal oluncaya kadar toplamın karesini alır (@thm:anex-weyl).
- Van der Corput yalnız kısa farkları kullanır (@lem:anex-van-der-corput). Bu, türev testlerini verir (@thm:anex-second-derivative, @thm:anex-kth-derivative).
- Bunlar $\zeta(\frac12 + it) = O(t^{1/6} \log t)$'yi (@thm:anex-zeta-half), daha geniş bir sıfırsız bölgeyi (@thm:anex-littlewood) ve bölen ile çember problemlerindeki $\frac13$ üssünü (@thm:anex-divisor) ispatlar.
- Vaughan özdeşliği $\Lambda$'yı I. tip ve II. tip toplamlara ayırır (@thm:anex-vaughan, @lem:anex-type-one, @lem:anex-type-two). Böylece asallar üzerinden toplamları sınırlayabiliriz (@thm:anex-vinogradov) ve $p\alpha$, irrasyonel $\alpha$ için 1 modülünde eşit dağılımlıdır (@thm:anex-alpha-p).
- Dördüncü moment bir Kloosterman toplamını sınırlar (@thm:anex-kloosterman). Tam toplamlar, eksik toplamlar için sınırlar verir (@lem:anex-completion).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e(x)$ | $e^{2\pi i x}$ | @sec:anex-opening |
| $\lVert x \rVert$ | en yakın tam sayıya uzaklık | @sec:anex-slow |
| $b(x)$ | $\{x\} - \frac12$ | @sec:anex-uses |
| $\Lambda_{\le U}$, $\Lambda_{> U}$ | $\Lambda$'nın $U$'ya kadar olan ve $U$'nun üstündeki parçaları | @sec:anex-vaughan |
| $S(a, b; q)$ | Kloosterman toplamı | @sec:anex-complete |
| $\hat g(h)$ | $e(\frac{hn}{q})$ ile sonlu Fourier dönüşümü | @sec:anex-complete |
