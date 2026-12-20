---
title: Özet
source: content/G2-classical-geometry/10-hyperboloid/summary.md
source_hash: "7fd5b241"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Lorentz formu $\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3$, vektörleri zaman benzeri, uzay benzeri ve ışık benzeri olarak ayırır (@def:hyb-lorentz-form, @def:hyb-timelike). Zaman benzeri vektörler için Cauchy-Schwarz eşitsizliği ters döner (@thm:hyb-reverse-cauchy-schwarz).
- Hiperboloit modeli, $\langle x, x \rangle = -1$ ile verilen üst kanattır ve uzaklık $\cosh d(x, y) = -\langle x, y \rangle$ ile verilir (@def:hyb-hyperboloid). Doğruları, normalleri uzay benzeri olan $n^{\perp}$ düzlemleriyle kesilir (@prop:hyb-line-normal) ve $x$ ile $y$'den geçen doğrunun normali $J(x \times y)$'dir (@prop:hyb-unique-line).
- İzometriler $\mathrm{O}^+(2,1)$ grubunun matrisleridir (@thm:hyb-isometries) ve her biri en çok üç yansımanın çarpımıdır (@thm:hyb-three-reflections, @lem:hyb-swap).
- Determinantı $1$ olan bir izometri, izi $3$'ten küçükse eliptik, $3$'e eşitse parabolik, $3$'ten büyükse bir öteleme olur (@thm:hyb-classification).
- Kosinüs ve sinüs teoremleri $\cosh$ ve $\sinh$ ile geçerlidir (@thm:hyb-law-cosines, @thm:hyb-law-sines), açılar kenarları belirler (@thm:hyb-dual-law-cosines) ve açı toplamı $\pi$'den küçüktür (@thm:hyb-angle-sum).
- İki doğru, $|\langle m, n \rangle|$ değeri $1$'den küçükse kesişir, $1$'e eşitse limit paraleldir, $1$'den büyükse ultraparaleldir (@prop:hyb-two-reflections). Paralellik açısı $\tan(\Pi(d)/2) = e^{-d}$ bağıntısını sağlar (@thm:hyb-angle-of-parallelism).
- $\mathbf{H}^2$, Playfair aksiyomunun geçersiz olduğu bir Hilbert düzlemidir, bu yüzden paralellik aksiyomu bağımsızdır (@thm:hyb-independence). @alg:hyb-decompose ve @alg:hyb-classify izometrilerle hesap yapar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\langle x, y \rangle$ | Lorentz formu | @sec:hyb-lorentz |
| $\mathbf{H}^2$ | hiperbolik düzlemin hiperboloit modeli | @sec:hyb-model |
| $L_n$ | birim normali $n$ olan doğru | @sec:hyb-model |
| $\mathrm{O}(2,1)$ | Lorentz grubu | @sec:hyb-lorentz-group |
| $\mathrm{O}^+(2,1)$ | Lorentz grubunun üst kanadı koruyan alt grubu | @sec:hyb-lorentz-group |
| $r_n$ | $L_n$ doğrusuna göre yansıma | @sec:hyb-lorentz-group |
| $R_\theta$, $B_t$, $P_s$ | modeldeki dönme, öteleme ve parabolik dönüşüm | @sec:hyb-classification |
| $\Pi(d)$ | paralellik açısı | @sec:hyb-parallels |
