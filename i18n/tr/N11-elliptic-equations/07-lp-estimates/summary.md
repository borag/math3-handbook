---
title: "Özet"
source: content/N11-elliptic-equations/07-lp-estimates/summary.md
source_hash: "e72adfbd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $p = 2$ için $|D^2 u|^2$ ve $(\Delta u)^2$'nin integralleri eşittir. $p = 1$ ve $p = \infty$ için hiçbir sabit $\lVert \partial_{12} u \rVert_p$'yi $\lVert \Delta u \rVert_p$ ile sınırlamaz. Örnekler $\Phi$ ve $xy \log r$'dir (@prop:ecz-endpoint).
- $f$'nin $t$ yüksekliğindeki durma küplerinin ortalamaları $t$ ile $2^n t$ arasındadır ve dışarıda $|f| \le t$'dir. Demek ki $f = g + b$'dir; burada $g$ parçası sınırlıdır ve $b$ parçasının her küp üzerindeki ortalaması $0$'dır (@lem:ecz-stopping-cubes).
- $T$, $-\Delta u$'yu $\partial_{ij} u$'ya götürür. Plancherel teoremi gereğince $L^2$ üzerinde sınırlıdır ve ortalaması $0$ olan fonksiyonların görüntüleri uzakta küçüktür (@lem:ecz-cancellation). Bu, $|\{ |Tf| > t \}| \le C \lVert f \rVert_1 / t$ verir (@thm:ecz-weak-bound).
- İnterpolasyon ve dualite, $1 < p < \infty$ için $\lVert D^2 u \rVert_p \le C \lVert \Delta u \rVert_p$ verir (@thm:ecz-inequality). Aynısı sabit katsayılar için ve yarı uzayda geçerlidir (@lem:ecz-half-space).
- Dondurma, baş katsayılar sürekliyse işler. İçeride $\lVert u \rVert_{W^{2,p}(V)} \le C (\lVert u \rVert_p + \lVert f \rVert_p)$'dir (@thm:ecz-interior). $C^2$ sınıfından bir sınır ve $0$ iziyle bu, $U$'nun tümünde geçerlidir (@thm:ecz-global). Süreklilik olmadan teklik bozulabilir (@pit:ecz-discontinuous).
- Pürüzsüz ve sınırlı bir $U$ için $-\Delta$, $W^{2,p}(U) \cap W_0^{1,p}(U)$'dan $L^p(U)$'nun üzerine bir izomorfizmadır (@thm:ecz-solvability). Açısı $\pi$'nin üstünde olan bir köşe bunu yok eder.
- $T$ sınırlı fonksiyonları ortalama salınımı sınırlı fonksiyonlara götürür (@prop:ecz-bounded-oscillation) ve bunların küçük bir katının üstel fonksiyonu integrallenebilirdir (@lem:ecz-exponential).
- $g^q$'nun her yuvar üzerindeki ortalaması, $g$'nin iki kat büyük yuvar üzerindeki ortalamasının $q$'uncu kuvvetinin en çok bir sabit katıysa $g$, $L^{q + \varepsilon}$'dadır (@lem:ecz-gehring). Demek ki bir zayıf çözümün gradyanı, bütün sınırlı ölçülebilir katsayılar için, bir $p > 2$ için $L^p$'dedir (@thm:ecz-meyers). Düzlemde çözümler Hölder süreklidir (@cor:ecz-plane).
- Bir ızgara üzerinde durma küpleri kısa bir özyinelemedir (@alg:ecz-cubes) ve hızlı Fourier dönüşümü bütün ikinci türevleri sağ taraftan verir (@alg:ecz-symbol).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T$ | $f$'yi, $-\Delta u = f$'nin $u$ çözümünün bir ikinci türevine götüren operatör | @sec:ecz-weak-bound |
| $K$ | $T$'nin çekirdeği, temel çözümün bir ikinci türevi | @sec:ecz-weak-bound |
| $m$ | $T$'nin çarpanı, frekansın yönünün bir fonksiyonu | @sec:ecz-weak-bound |
| $f_Q$ | $f$'nin $Q$ küpü üzerindeki ortalaması | @sec:ecz-cubes |
| $\mathbb{R}^n_+$ | $\mathbb{R}^n$'nin son koordinatı pozitif olan noktalarının açık yarı uzayı | @sec:ecz-inequality |
| $\omega$ | baş katsayıların süreklilik modülü | @sec:ecz-variable |
| $\Lambda$ | bir operatörün düşük mertebeli katsayıları için bir sınır | @sec:ecz-variable |
| $M$ | bir ortalama salınım için bir sınır ya da bir ters Hölder eşitsizliğinin sabiti | @sec:ecz-oscillation |
