---
title: "Özet"
source: content/N9-partial-differential-equations/10-conservation-laws/summary.md
source_hash: "5aad1203"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $u_t + f(u)_x = 0$ korunum yasası, bir aralıktaki miktarın yalnızca aralığın uçlarından geçen akıyla değiştiğini söyler. Pürüzsüz çözümler sonlu bir zamanda sona erebilir.
- Bir integral çözümünde bir sıçramanın hızı $s = \frac{[f(u)]}{[u]}$ olmalıdır (@thm:pcs-rankine-hugoniot).
- İntegral çözümleri biricik değildir. Kesin dışbükey $f$ için bir sıçrama aşağı, kesin içbükey $f$ için yukarı doğru olmalıdır. Öteki yönde sıçrayan veriler bir yelpaze verir (@prop:pcs-fan).
- Bir entropi çözümü bütün $k$ sabitleri için @eq:pcs-entropy eşitsizliklerini sağlar ve verilerini ortalamada alır. Bir sıçramada bu, $f$'nin kirişi üzerine bir koşuldur (@prop:pcs-entropy-jump).
- İki entropi çözümü ortalamada hiçbir zaman birbirinden uzaklaşmaz, dolayısıyla en çok bir entropi çözümü vardır (@thm:pcs-kruzkov).
- Düzgün dışbükey $f$ için entropi çözümü $u = (f')^{-1}(\frac{x - y}{t})$'dir; burada $y$, $tL(\frac{x - y}{t}) + G(y)$'yi en küçük yapar (@thm:pcs-lax-oleinik).
- Riemann probleminin çözümü bir şok ya da bir yelpazedir (@thm:pcs-riemann). Düzgün dışbükey $f$ ve sınırlı, integrallenebilir veriler için çözüm en az $\frac{1}{\sqrt t}$ gibi düşer (@prop:pcs-decay).
- Cole-Hopf dönüşümü ısı denklemini verir. $\varepsilon \to 0$ iken viskoziteli çözümler hemen her noktada entropi çözümüne yakınsar (@thm:pcs-vanishing).
- Korunumlu bir şema şokları doğru hızla verir. Godunov şeması monotondur ve toplam değişimi artırmaz (@prop:pcs-godunov).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f$ | bir korunum yasasının akısı, $u$ değerinin bir fonksiyonu | @sec:pcs-opening |
| $u_-$ | bir sıçramada $u$'nun soldan limiti | @sec:pcs-integral |
| $u_+$ | bir sıçramada $u$'nun sağdan limiti | @sec:pcs-integral |
| $[q]$ | $q$'nun bir eğri boyunca sıçraması, sağdan limit eksi soldan limit | @sec:pcs-integral |
| $Q(u, k)$ | $k$ sabitli Kruzkov entropisinin akısı | @sec:pcs-entropy |
| $A(y; x, t)$ | $y$ üzerinden minimumu $(x, t)$'deki çözümü veren fonksiyon | @sec:pcs-lax-oleinik |
| $N_t$ | $t$ anında birden çok minimum noktası olan $x$ noktalarının sayılabilir kümesi | @sec:pcs-lax-oleinik |
| $u^\varepsilon$ | $\varepsilon$ viskoziteli çözüm | @sec:pcs-burgers |
| $F(a, b)$ | değerleri $a$ ve $b$ olan iki hücre arasındaki akı | @sec:pcs-godunov |
| $U_j^k$ | $k \tau$ anında $j$ numaralı hücre üzerinde hesaplanan ortalama | @sec:pcs-godunov |
