---
title: "Özet"
source: content/T3-analytic-number-theory/07-explicit-formula/summary.md
source_hash: "a7178ddd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\frac{y^s}{s}$'nin düşey bir doğru parçası üzerindeki integrali $y < 1$ için $0$'a, $y > 1$ için $1$'e yakındır (@lem:anxf-perron-kernel). Bu yüzden Perron formülü, katsayıların bir toplamını Dirichlet serisinden, bir hatayla bulur (@thm:anxf-perron). $C^2$ sınıfından bir ağırlık için integral mutlak yakınsar (@prop:anxf-mellin-inversion).
- $N(T)$, $\frac{T}{2\pi} \log \frac{T}{2\pi e} + \frac78 + S(T) + O(\frac1T)$'dir (@thm:anxf-riemann-von-mangoldt) ve $S(T) = O(\log T)$'dir (@prop:anxf-s-bound). $L(s, \chi)$ için bkz. @thm:anxf-count-l.
- Uzunluğu $1$ olan bir aralık $O(\log T)$ yükseklik içerir (@lem:anxf-unit-interval). Ayrıca $\frac{\zeta'}{\zeta}$, yakın sıfırlar üzerinden toplam artı $O(\log T)$'dir (@prop:anxf-local-sum) ve iyi yüksekliklerde $O(\log^2 T)$'dir (@lem:anxf-good-heights).
- $\psi_0(x)$, $x$ eksi $\frac{x^\rho}{\rho}$'ların toplamı eksi küçük terimlerdir (@thm:anxf-explicit). Pürüzsüz bir ağırlıkla toplam mutlak yakınsar (@thm:anxf-smooth).
- Sıfırı olmayan bir bölge bir hata terimi verir (@prop:anxf-region-to-error). Klasik bölge $\psi$, $\pi$ ve $M$ için $O(x e^{-c \sqrt{\log x}})$ verir (@thm:anxf-prime-number-error).
- Bir $\chi \neq \chi_0$ karakteri için $x$ terimi yoktur ve sabitler $q$'ya bağlı değildir (@thm:anxf-explicit-l).
- Riemann hipotezi $\psi(x) = x + O(\sqrt x \log^2 x)$ ifadesine denktir (@thm:anxf-rh-error). Fark hiçbir zaman $o(\sqrt x)$ değildir (@thm:anxf-oscillation). Genelleştirilmiş hipotez, $q \le x$ olan bütün aritmetik diziler için bir hata verir (@cor:anxf-grh-progressions).
- Argümanın değişimi sıfırları bir ispatla sayar (@alg:anxf-zero-count) ve bir sıfır listesi $\psi(x)$'i verir (@alg:anxf-psi-from-zeros).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\rho = \beta_\rho + i\gamma_\rho$ | aşikâr olmayan bir sıfır | @sec:anxf-opening |
| $A_0(x)$, $\psi_0(x)$ | $x$'teki terimin yarısı alınan toplam | @sec:anxf-perron |
| $\langle x \rangle$ | en yakın başka asal kuvvetine uzaklık | @sec:anxf-perron |
| $W(s)$ | $w$ ağırlığının Mellin dönüşümü | @sec:anxf-perron |
| $N(T)$, $N(T, \chi)$ | $T$ yüksekliğine kadar olan sıfırların sayısı; bir karakter için iki yanda | @sec:anxf-counting |
| $S(T)$ | argüman fonksiyonu | @sec:anxf-counting |
| $M(x)$ | Möbius fonksiyonunun toplamı | @sec:anxf-error |
