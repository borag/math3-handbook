---
title: "Özet"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/summary.md
source_hash: "777add57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kapalı bir kümeye uzaklık, türevlenebilir olduğu yerde $|\nabla u| = 1$ eikonal denklemini çözer (@prop:phj-distance). Bir diskte, sınır üzerinde $u = 0$ olan hiçbir $C^1$ çözüm yoktur.
- $F(\nabla u, u, x) = 0$'ın karakteristik sistemi $x' = D_pF$, $z' = p \cdot D_pF$, $p' = -D_xF - pF_z$'dir (@prop:phj-characteristics). Veriler seçilen eğim için karakteristik değilse, noktanın yakınında tek bir $C^2$ çözüm vardır (@thm:phj-local).
- Bir çözüm ailesinin zarfı bir çözümdür (@prop:phj-envelope).
- Pürüzsüz bir eğriye uzaklık, en çok $\frac1\kappa$ uzaklıktaki odak noktasına kadar, normaller boyunca uzunluktur (@prop:phj-eikonal). $x_2 = x_1^2$ için ilk odak noktası $(0, \frac12)$'dir.
- $u_t + H(\nabla u) = 0$ için karakteristikler, üzerlerinde $\nabla u$ eğimi sabit olan doğrulardır. Pürüzsüz çözüm sonlu bir zamanda sona erebilir (@prop:phj-smooth).
- Dışbükey ve süperlineer $H$ için $L(q) = \max_p (p \cdot q - H(p))$ fonksiyonu dışbükey ve süperlineerdir ve $H(p) = \max_q (p \cdot q - L(q))$'dur (@prop:phj-duality).
- $u(x, t) = \min_y \{ tL(\frac{x - y}{t}) + g(y) \}$ Hopf-Lax formülü, denklemi türevlenebilir olduğu her yerde, dolayısıyla hemen her yerde çözen bir Lipschitz fonksiyonu verir (@thm:phj-hopf-lax, @prop:phj-rademacher).
- Denklemin hemen her yerde sağlanması $u$'yu belirlemez. $H$, $C^2$ sınıfından ve düzgün dışbükeyse, Hopf-Lax çözümü $\frac{1}{\theta t}$ sabitiyle yarı içbükeydir (@prop:phj-semiconcave) ve bu türden başka çözüm yoktur (@thm:phj-unique).
- Doğrunun bir ızgarası üzerinde minimum, parabollerin bir alt zarfıyla doğrusal zamanda bulunur. Dört sırayla yapılan taramalar düzlemde bir uzaklığı hesaplar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d_K$ | bir noktadan kapalı $K$ kümesine uzaklık | @sec:phj-opening |
| $H$ | Hamilton fonksiyonu, $p$ eğiminin bir fonksiyonu | @sec:phj-hamilton |
| $L$ | bir $H$ Hamilton fonksiyonunun Lagranjiyeni, onun dışbükey eşleniği | @sec:phj-duality |
| $\theta$ | $H$ Hamilton fonksiyonunun düzgün dışbükeylik sabiti | @sec:phj-uniqueness |
