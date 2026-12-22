---
title: "Özet"
source: content/C8-classical-mechanics/11-perturbation-kam/summary.md
source_hash: "00e4d4b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- İntegrallenebilir bir sistemin yakınında açılar hızlı, etkiler yavaştır: $\varphi' = \nu(I) + O(\varepsilon)$ ve $I' = O(\varepsilon)$ (@eq:kam-equations). $\varepsilon$'un sabit frekanslı kuvvet serilerinin $t$ ile büyüyen seküler terimleri vardır.
- Ortalama alma, hızlı bir salınımın yerine ortalamasını koyar. Bir hızlı açı için hata, $T/\varepsilon$ anına kadar en çok $C\varepsilon$'dur (@thm:kam-averaging). Birkaç açıyla bu yalnızca bir ilkedir ve rezonanslarda bozulur (@def:kam-averaging-principle, @ex:kam-averaging-fails).
- Askı noktası hızlı titreşen bir sarkaç, ortalaması alınmış $V$ potansiyelinde hareket eder. Dik konum ancak ve ancak $d^2\Omega^2 > 2g\ell$ ise $V$'nin bir minimumudur (@prop:kam-kapitza).
- Bir parametre yavaşça değişirse etki bir adyabatik değişmezdir (@def:kam-adiabatic-invariant, @prop:kam-adiabatic). Enerji değildir.
- $\varepsilon H_1$'i gidermek için, $\langle z, \nu\rangle$ küçük bölenleri olan homolojik denklem çözülür (@prop:kam-homological).
- Küçük bölenler her zaman vardır (@prop:kam-dirichlet), ama neredeyse bütün $\nu$'ler için Diofant koşulu onları denetler (@def:kam-diophantine, @prop:kam-diophantine-measure).
- Bir Lindstedt serisi frekansı her mertebede düzeltir (@def:kam-lindstedt-series, @alg:kam-lindstedt). Duffing osilatörü için $\nu \approx 1 + \frac38\varepsilon A^2$'dir (@prop:kam-lindstedt-duffing).
- $H_0$ dejenere değilse, küçük $\varepsilon$ için Diofant frekanslı torlar varlığını korur ve geri kalanın ölçüsü küçüktür (@def:kam-nondegenerate, @thm:kam-kam). Dejenere Kepler problemi daha fazlasını gerektirir.
- Darbeli rotor, alanı koruyan bir dönüşümdür (@def:kam-kicked-rotor, @prop:kam-section-area). Değişmez çemberleri duvarlardır ve küçük $K$ için vardırlar (@thm:kam-twist).
- Bir rezonansın yakınında sistem, genişliği $4\sqrt{\varepsilon\lvert c/a\rvert}$ olan bir sarkaçtır (@prop:kam-resonance-pendulum). Bu katmanlar örtüştüğünde büyük ölçekli kaos olasıdır.
- $n = 2$ için torlar enerji yüzeyini böler. $n \ge 3$ için bölmezler ve Arnold difüzyonu mümkündür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H_0$, $H_1$ | bir Hamilton fonksiyonunun integrallenebilir kısmı ve pertürbasyon | @sec:kam-opening |
| $\varepsilon$ | küçük parametre | @sec:kam-opening |
| $\bar f$, $\bar g$ | bir fonksiyonun zaman üzerinden ve tor üzerinden ortalaması | @sec:kam-averaging |
| $V$ | sarsılan sarkacın ortalaması alınmış potansiyeli | @sec:kam-averaging |
| $S$, $h_z$ | homolojik denklemin çözümü ve bir Fourier katsayısı | @sec:kam-small-divisors |
| $\lvert z\rvert$ | bir tam sayı vektörünün en büyük $\lvert z_j\rvert$'si | @sec:kam-small-divisors |
| $\gamma$, $\tau$ | Diofant koşulunun sabitleri | @sec:kam-small-divisors |
| $\nu_*$, $I_*$ | bir torun frekans vektörü ve etkisi | @sec:kam-theorem |
| $K$ | rotorun darbe şiddeti | @sec:kam-standard-map |
| $\psi$, $J$ | bir rezonanstaki yavaş açı ve momentumu | @sec:kam-resonances |
