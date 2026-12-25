---
title: Özet
source: content/T8-diophantine-approximation/08-roth/summary.md
source_hash: "cda79e09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Cebirsel bir irrasyonel $\alpha$ ve $\varepsilon > 0$ için yalnızca sonlu sayıda kesir $\lvert\alpha - p/q\rvert < q^{-2-\varepsilon}$ eşitsizliğini sağlar (@thm:drot-roth).
- $1/d_1, \dots, 1/d_m$ ağırlıklarıyla alınan indeks çarpımlar için toplamsaldır ve bir türevde en çok o türevin ağırlığı kadar düşer (@prop:drot-index-rules).
- Kutunun, ağırlığı en çok $m(\frac12 - \varepsilon)$ olan noktalarının payı en çok $e^{-2\varepsilon^2m}$ olur (@lem:drot-counting).
- Siegel lemması, katsayıları en çok $c^{d_1+\dots+d_m}$ olan ve indeksi en az $m(\frac12 - \varepsilon)$ olan bir tam sayı katsayılı polinom verir; bu indeks $(\alpha, \dots, \alpha)$ noktasındadır (@prop:drot-polynomial).
- $q_h^{d_h}$ değerleri neredeyse eşit olan iyi kesirlerde indeks büyük kalır (@prop:drot-index-at-fractions).
- Genelleştirilmiş Wronskiyenler doğrusal bağımsızlığı test eder (@lem:drot-wronskian). Roth lemması bunlarla, dereceler hızlı düşüyorsa, büyük paydalı kesirlerdeki indeksin küçük olduğunu gösterir (@thm:drot-roth-lemma).
- Seçimlerin sırası şöyledir: $\varepsilon$, $m$, $\omega$, kesirler, dereceler. İspat, çözümlerin sayısı için bir sınır verir (@thm:drot-davenport-roth), ama büyüklükleri için hiçbir sınır vermez.
- Ridout teoremi, verilen asallardan oluşan paylar ve paydalar için üssü düşürür (@thm:drot-ridout). Bu teorem @cor:drot-lacunary ve @cor:drot-mahler sonuçlarını verir. Lang teoremi sayı cisimlerini kapsar (@thm:drot-lang).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\partial_JP$ | $P$'nin $J$ çoklu indisi için bölünmüş türevi, $\frac1{j_1!\cdots j_m!}\frac{\partial^{j_1+\dots+j_m}P}{\partial x_1^{j_1}\cdots\partial x_m^{j_m}}$ | @sec:drot-index |
| $\operatorname{ind}P$ | çok değişkenli bir $P$ polinomunun, değişkenlerin verilen ağırlıkları için, bir noktadaki indeksi | @sec:drot-index |
| $H(x)$ | bir sayı cisminin bir $x$ elemanının mutlak yüksekliği, $\max(1, \lvert x\rvert_v)$ değerlerinin bütün $v$ yerleri üzerinden çarpımı | @sec:drot-places |
