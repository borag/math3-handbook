---
title: "Bağlantı: Wiener'in teoremi"
source: content/T3-analytic-number-theory/03-prime-number-theorem/10-anpt-link-n7.md
source_hash: "2f8a4687"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N7 okurları içindir. Sonraki bölümler ona bağlı değildir.

## Tek bir çekirdekle ve bütün çekirdeklerle bir ortalama {#sec:anpt-n7-link link=N7}

@prop:anpt-ikehara-smooth ispatının iki yarısı vardır. Birinci yarı @eq:anpt-mean-limit bağıntısını gösterir: her $\lambda > 0$ için $\int_0^\infty B(u)\, K_\lambda(y - u)\, du$ ortalaması, $y \to \infty$ iken $c \int_{-\infty}^\infty K_\lambda(v)\, dv$'ye yakınsar. İkinci yarı bu ortalamalardan $B$'nin kendisine geçer.

N7'nin Kısım 11.7'si Wiener'in bir teoremini ifade eder; teorem şunu söyler. $B$ sınırlı olsun ve $k$, Fourier integrali hiçbir noktada 0 olmayan, integrallenebilir bir fonksiyon olsun. $B$'nin $k$ çekirdeğiyle ortalamaları $c \int k$'ye yakınsıyorsa, integrallenebilir her $j$ çekirdeğiyle ortalamaları $c \int j$'ye yakınsar. Asallar için $B(u) = \psi(e^u)\, e^{-u}$, @thm:cheb-bounds gereğince sınırlıdır. Kısa bir aralık üzerinden bir ortalama ile $\psi$'nin azalmaması, o zaman, Adım 4 ve 5'teki gibi, $B(y) \to 1$ verir.

$K_\lambda$ çekirdeği Wiener'in koşulunu sağlamaz: Fourier integrali, $\lvert t \rvert < 2\lambda$ için $1 - \frac{\lvert t \rvert}{2\lambda}$'nın bir katı, dışarıda ise 0'dır. Ama limiti bütün $\lambda$'lar için biliyoruz ve her $t$ noktası için $2\lambda > \lvert t \rvert$ olan bir $\lambda$ vardır. Ailenin ortak sıfırı yoktur ve Wiener'in teoremi böyle bir aile için de geçerlidir.
