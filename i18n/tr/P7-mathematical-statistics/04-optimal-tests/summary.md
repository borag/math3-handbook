---
title: Özet
source: content/P7-mathematical-statistics/04-optimal-tests/summary.md
source_hash: "449e762b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir test $f_0 > \sum_i k_i f_i$ olan yerde reddediyorsa birden çok koşul altında en iyidir (@thm:umpt-generalized). En elverişsiz bir karışım, büyük bir hipotezi tek bir dağılıma indirger (@thm:umpt-least-favorable).
- Tek parametreli bir üstel ailede “$\theta$, $\theta_1$ ile $\theta_2$ arasındadır” için en iyi test bir aralığın içinde reddeder (@thm:umpt-equivalence).
- İki yön karşısında UMP test yoktur. UMPU testin, @eq:umpt-two-sided koşullarını sağlayan iki kesim noktası vardır (@thm:umpt-two-sided). Eşit kuyruklar yanlı bir test verebilir.
- Başka parametreler, tam bir istatistiğe koşullayarak ortadan kaldırılır (@thm:umpt-neyman-structure, @thm:umpt-umpu-nuisance). Örnekler t testi (@prop:umpt-t) ve kesim noktasında bir çekilişle Fisher testidir (@prop:umpt-fisher).
- Değişmez bir test, bir maksimal değişmezin fonksiyonudur (@prop:umpt-maximal-invariant). F testi değişmez testler arasında UMP'dir (@thm:umpt-f-test).
- En iyi testler en doğru güven kümelerini (@thm:umpt-accurate), Pratt özdeşliği gereğince de en küçük ortalama uzunluğu verir (@prop:umpt-pratt).
- İki hatanın en küçük toplamı $1 - d_{TV}(P, Q)$'dur. Afinite onu iki yandan sınırlar (@prop:umpt-affinity-bounds). Sabit bir büyüklükle ikinci hata $e^{-n D(P \Vert Q)}$ gibi azalır (@thm:umpt-stein).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\phi$ | test: verilen veri için ret olasılığı | @sec:umpt-opening |
| $\phi^*$ | en iyi test | @sec:umpt-generalized |
| $\beta(\theta)$ | güç fonksiyonu | @sec:umpt-unbiased |
| $\psi_a$ | olasılık ölçeğinde pencere | @sec:umpt-one-sided |
| $\rho(P, Q)$ | afinite | @sec:umpt-hellinger |
| $H(P, Q)$ | Hellinger uzaklığı | @sec:umpt-hellinger |
| $\beta_n(\alpha)$ | $\alpha$ büyüklüğüyle en küçük ikinci hata | @sec:umpt-hellinger |
