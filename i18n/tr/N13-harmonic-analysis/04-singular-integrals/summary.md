---
title: "Özet"
source: content/N13-harmonic-analysis/04-singular-integrals/summary.md
source_hash: "0ca0ad62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Her $f \in L^1$, $\alpha$ yüksekliğinde $g + \sum_k b_k$'dir: $|g| \le 2^n \alpha$'dır ve her $b_k$'nin integrali $0$'dır ve $b_k$ bir $Q_k$ dyadik küpü üzerinde yaşar. Küpler ayrıktır ve toplam ölçüleri en çok $\frac1\alpha \lVert f \rVert_1$'dir (@thm:hcz-decomposition).
- $L^2$ üzerinde bir sınırı ve Hörmander koşulunu sağlayan bir çekirdeği olan bir operatörün $L^1$ üzerinde zayıf sınırı ve $1 < p \le 2$ için $L^p$ üzerinde sınırları vardır. Devrik çekirdek de koşulu sağlarsa sınırlar $1 < p < \infty$ için geçerlidir (@thm:hcz-weak).
- Bir evrişim için $K$ üzerindeki üç koşul yeter: büyüklük, pürüzsüzlük ve kabuklar üzerinde sınırlı integraller. Kesilmelerin düzgün sınırları vardır ve kabuklar üzerindeki integraller yakınsarsa kesilmeler de yakınsar (@thm:hcz-main).
- Bir $\Omega(x / |x|) |x|^{-n}$ çekirdeği için $\int \Omega \, d\sigma = 0$ gerekir. Sembolünün bir formülü vardır (@prop:hcz-symbol). Tek fonksiyon olan $\Omega \in L^1$ için sınır, doğru üzerindeki sınırdan çıkar (@thm:hcz-rotations).
- Riesz dönüşümlerinin sembolleri $-i \xi_j / |\xi|$'dir. Demek ki $\lVert \partial_i \partial_j u \rVert_p \le \lVert H \rVert_p^2 \lVert \Delta u \rVert_p$'dir (@cor:hcz-riesz-norm). Sabit bir çarpan farkıyla, $L^2(\mathbb{R}^n)$ üzerinde ötelemelerle ve genleşmelerle değişmeli olan ve bütün ortogonal dönüşümler altında koordinatlarla birlikte dönen biricik sınırlı operatörlerdir (@prop:hcz-riesz-rotation).
- En büyük kesilme bir noktada $Tf$'nin ve $f$'nin maksimal fonksiyonlarıyla sınırlıdır (@thm:hcz-cotlar). Bu, hemen her yerde yakınsaklığı verir (@cor:hcz-pointwise).
- Zayıf sınır ve $L^p$ üzerindeki sınırlar, sonlu boyutlu Hilbert uzaylarındaki değerler için, boyutlara bağlı olmayan sabitlerle geçerlidir (@thm:hcz-vector).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $b_k$, $Q_k$ | kötü parçalar ve durma küpleri | @sec:hcz-decomposition |
| $K(x, y)$ | bir tekil integralin çekirdeği | @sec:hcz-weak |
| $T_\varepsilon$, $T_{\varepsilon,R}$ | kesilmiş integraller | @sec:hcz-main |
| $S^{n-1}$ | birim küre | @sec:hcz-homogeneous |
| $R_j$ | Riesz dönüşümleri | @sec:hcz-riesz |
| $T^* f$ | $T$'nin maksimal kesilmesi | @sec:hcz-truncations |
