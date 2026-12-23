---
title: "Özet"
source: content/N13-harmonic-analysis/05-littlewood-paley/summary.md
source_hash: "15c47be5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\sum_{j \le N} e_{2^j}$ ve $\sum_{j \le N} e_j$ toplamlarının $L^2$'deki normu aynıdır. $L^4$'te ikincisi, büyüklüğü $N^{1/4}$ olan bir çarpanla daha büyüktür (@ex:hlp-opening).
- Rastgele işaretli $\sum a_j r_j$ toplamlarının $0 < p < \infty$ olan bütün $L^p$'lerdeki normları denktir (@thm:hlp-khinchin). Demek ki sınırlı bir doğrusal operatör fonksiyon listeleri üzerinde sınırlıdır (@prop:hlp-marcinkiewicz-zygmund).
- $\Delta_j f$ parçalarının toplamı $f$'dir (@prop:hlp-decomposition) ve $1 < p < \infty$ için $Sf$'nin ve $f$'nin $L^p$'deki normları denktir (@thm:hlp-littlewood-paley).
- Doğru üzerinde $2$'nin kuvvetlerindeki keskin kesimler aynı sonucu verir (@thm:hlp-sharp). Keyfî aralıklar için yalnızca $p \ge 2$ olanaklıdır (@rem:hlp-rubio).
- $1 < p, r < \infty$ için bir listenin maksimal fonksiyonları, $L^p$'nin sınırını $\ell^r$'deki değerlerle sağlar (@thm:hlp-fefferman-stein). $r = 1$'de bu geçersizdir (@ex:hlp-many-intervals).
- $g(f)$, $Af$ ve $f$'nin $L^p$'deki normları $1 < p < \infty$ için denktir ve $\lVert g(f) \rVert_2 = \frac12 \lVert f \rVert_2$'dir (@thm:hlp-g-function).
- $f$'nin frekansları $|\xi| \le R$'deyse her türev bir $R$ çarpanına, $L^p$'den $L^q$'ya geçiş bir $R^{n(1/p - 1/q)}$ çarpanına mal olur (@prop:hlp-bernstein).
- $\sum_j 2^{2js} \lVert \Delta_j f \rVert_2^2$ sonlu olduğunda $f$, $H^s$'dedir. $0 < \gamma < 1$ için sınırlı bir $f$ ancak ve ancak $\lVert \Delta_j f \rVert_\infty \le C 2^{-j\gamma}$ ise $C^{0,\gamma}$'dadır (@thm:hlp-holder).
- $f \in L^p(\mathbb{T})$ ve $1 < p < \infty$ için hemen her yerde $S_{2^j} f \to f$'dir (@thm:hlp-lacunary). Boşluklu serilerin $p < \infty$ olan bütün $L^p$'lerdeki normları denktir (@prop:hlp-lacunary-series).
- Hızlı Fourier dönüşümü parçaları hesaplar (@alg:hlp-pieces) ve büyüklüklerinin logaritmalarının eğimi Hölder üssünü verir (@alg:hlp-exponent).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $r_j$ | Rademacher fonksiyonları | @sec:hlp-khinchin |
| $\Delta_j f$ | $f$'nin, büyüklüğü $2^j$ olan frekanslardaki parçası | @sec:hlp-decomposition |
| $\Delta_{<j} f$ | $j$'nin altındaki parçaların toplamı | @sec:hlp-decomposition |
| $Sf$ | $f$'nin kare fonksiyonu | @sec:hlp-decomposition |
| $S_I f$ | $f$'nin, frekansları $I$'da olan parçası | @sec:hlp-sharp |
| $D_j f$ | $f$'nin, $2^j$'den $2^{j+1}$'e kadar olan frekanslardaki keskin parçası | @sec:hlp-sharp |
| $g(f)$ | Littlewood ve Paley'in, Poisson genişlemesinden elde edilen fonksiyonu | @sec:hlp-g-function |
| $Af$ | alan integrali | @sec:hlp-g-function |
| $[f]_\gamma$ | Hölder yarı normu | @sec:hlp-norms |
| $V_j f$ | çember üzerindeki pürüzsüz kısmi toplam | @sec:hlp-lacunary |
