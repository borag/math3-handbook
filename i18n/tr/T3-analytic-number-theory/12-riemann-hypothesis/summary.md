---
title: "Özet"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/summary.md
source_hash: "23dda2cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Riemann hipotezinin Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir ispatı ya da çürütmesi yoktur. Hipotez, $M(x) = O_\varepsilon(x^{1/2 + \varepsilon})$'a (@thm:anrh-mobius) ve $\psi(x)$, $\pi(x)$ ve $\log \operatorname{lcm}(1, \dots, n)$ için güçlü hata terimlerine (@cor:anrh-equivalents) denktir.
- Sonsuz sayıda sıfır kritik doğru üzerindedir (@thm:anrh-hardy). Büyük $T$ için, $T$'ye kadar olan sıfırların $\frac{5}{12}$'sinden fazlası oradadır.
- Littlewood lemması sıfırları bir doğruya uzaklıklarıyla sayar (@lem:anrh-littlewood). $N(\sigma, T) = O(T^{4\sigma(1 - \sigma)} \log^6 T)$ verir (@thm:anrh-density).
- Bir yoğunluk kestirimi ile bir sıfırsız bölge, $\theta < 1$ olmak üzere $(x, x + x^\theta]$ içinde asallar verir (@thm:anrh-hoheisel). Asimptotik formül için en iyi üs $\theta > \frac{17}{30}$'dur; hipotez $\theta > \frac12$ verir.
- Riemann hipotezi Lindelöf hipotezini gerektirir (@thm:anrh-lindelof).
- $S(t)$'nin integrali en çok $\log T$ gibi büyür (@thm:anrh-turing). Demek ki $Z(t)$'nin işaretleri, bir sıfır listesinin tam olduğunu ispatlar (@alg:anrh-turing). $3 \cdot 10^{12}$ yüksekliğine kadar bütün sıfırlar doğrunun üzerindedir.
- Genelleştirilmiş hipotez altında $p$ modülünde en küçük karesel kalan olmayan $O(\log^2 p)$'dir (@cor:anrh-nonresidue).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Z(t)$ | gerçek $e^{i\vartheta(t)} \zeta(\frac12 + it)$ fonksiyonu | @sec:anrh-hardy |
| $N(\sigma, T)$ | $\beta_\rho \ge \sigma$ ve $0 < \gamma_\rho \le T$ olan sıfırların sayısı | @sec:anrh-density |
| $\mu_\zeta(\sigma)$ | $\zeta(\sigma + it)$'nin büyüme üssü | @sec:anrh-lindelof |
| $g_n$ | $\vartheta(g_n) = \pi n$ olan Gram noktası | @sec:anrh-turing |
| $F(\alpha, T)$ | $T$'ye kadar olan sıfırlar için Montgomery'nin çift korelasyon fonksiyonu | @sec:anrh-consequences |
| $\delta_n$ | iki sıfırın normalleştirilmiş aralığı | @sec:anrh-computing |
