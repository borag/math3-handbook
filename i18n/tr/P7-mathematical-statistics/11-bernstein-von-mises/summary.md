---
title: Özet
source: content/P7-mathematical-statistics/11-bernstein-von-mises/summary.md
source_hash: "4b503e87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Önsel, gerçek değerin her Kullback-Leibler komşuluğuna kütle veriyorsa ve hata olasılıkları üstel hızla küçülen testler varsa sonsal dağılım tutarlıdır (@thm:brvm-schwartz).
- Hataları yalnızca $0$'a giden testler böyle testler verir (@lem:brvm-tests). Bunlar kompakt parametre kümeleri ve üstel aileler için vardır (@prop:brvm-tests-exist).
- *Bernstein-von Mises.* Model, ayrılmış $\theta_0$ iç noktasında tersinir bir bilgiyle karesel ortalamada türevlenebilir olsun ve önsel yoğunluk orada sürekli ve pozitif olsun. O zaman iyi bir $\hat\theta_n$ merkezi için olasılıkta $d_{TV}(\Pi_n, N(\hat\theta_n, (n \hat I_n)^{-1})) \to 0$ olur (@thm:brvm-main).
- Demek ki iki sonsal kantil arasındaki aralıkların ve $\hat\theta_n$ çevresindeki elipsoitlerin kapsaması limitte doğrudur (@cor:brvm-credible). Bazı inanılır kümelerin kapsaması ise doğru değildir (@pit:brvm-any-set).
- Sonsal ortancanın ve ortalaması olan bir önsel için sonsal ortalamanın limit dağılımı $N(0, I^{-1})$'dir (@thm:brvm-bayes-estimators).
- Yanlış bir modelde merkez doğru, genişlik yanlıştır (@thm:brvm-misspecified, yalnızca ifade).
- Marjinal olabilirlik, $1$'e giden bir çarpan farkıyla, $(2\pi/n)^{k/2} L_n(\hat\theta_n) \pi(\hat\theta_n)/\sqrt{\det I}$'dır (@thm:brvm-laplace). Bir parametre daha eklemenin bedeli $\frac12 \ln n$'dir (@cor:brvm-bic).
- Düzgün bir dağılımın ucu için limit üsteldir (@prop:brvm-uniform). $\Theta$'nın kenarında inanılır kümeler başarısız olabilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Pi_n$ | sonsal dağılım | @sec:brvm-posterior |
| $K_\varepsilon$ | Kullback-Leibler komşuluğu | @sec:brvm-posterior |
| $\tilde\Pi_n$ | $\sqrt n \, (\theta - \theta_0)$'ın sonsal dağılımı | @sec:brvm-theorem |
| $\hat\ell_j$ | $M_j$ modelinin en büyük log-olabilirliği | @sec:brvm-laplace |
| $B_{10}$ | $M_1$'in $M_0$'a karşı Bayes faktörü | @sec:brvm-laplace |
