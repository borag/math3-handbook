---
title: Özet
source: content/C3-numerical-linear-algebra/03-lu-cholesky/summary.md
source_hash: "f0249bb5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $W_n$ matrisinde kısmi pivotlama, $\kappa_\infty(W_n) = n$ olmasına rağmen $\rho_n = 2^{n - 1}$ büyüme çarpanını verir. $n = 60$ için çift duyarlıkta hesaplanan çözümün altı elemanı yanlıştır (@thm:luc-wilkinson-matrix, @fig:luc-wilkinson-solve). Böyle matrislere uygulamada az rastlanır.
- LU, rankı bir olan güncellemelerin bir dizisidir (@eq:luc-outer). Bloklu algoritma flop'larının çoğunu blokların matris çarpımlarında yapar. Bunlar 3. düzey BLAS işlemleridir ve flop başına $O(1)$ yerine $O(1/n)$ sayı taşırlar (@def:luc-blocked, @eq:luc-blocked, @def:luc-blas, @prop:luc-blas-ratio).
- Tam pivotlamanın sınırı @eq:luc-complete-bound içindeki $f(n)$'dir, kale pivotlamanın sınırı $\rho_n \le 1.5 \, n^{\frac{3}{4} \ln n}$'dir, kısmi pivotlamanın sınırı ise $2^{n - 1}$'dir (@def:luc-rook, @prop:luc-growth-order). Rastgele matrislerde büyüme çok daha küçüktür ve stratejileri kısmi, kale, tam sırasıyla dizer (@fig:luc-growth-random).
- Schur tümleyeni $S = A_{22} - A_{21} A_{11}^{-1} A_{12}$, $k$ yok etme adımından sonraki etkin bloktur. $\det A = \det A_{11} \det S$ eşitliğini verir ve pozitif tanımlılığı ile kesin olarak köşegen baskınlığı korur (@def:luc-schur-complement, @prop:luc-schur-det, @thm:luc-schur-spd, @prop:luc-dominance-kept).
- Simetrik ve belirsiz bir matris, $D$ içinde 1. ve 2. mertebeden bloklar bulunan $P A P^{\mathsf T} = L D L^{\mathsf T}$ ayrışımına sahiptir. Bunch-Kaufman pivotlama bu blokları $\alpha = (1 + \sqrt{17})/8$ sabitiyle seçer, her adımda en çok iki sütunu tarar ve $\rho_n \le 2.57^{n - 1}$ sağlar (@def:luc-ldlt, @def:luc-bunch-kaufman, @eq:luc-alpha, @thm:luc-bunch-kaufman-growth).
- Bir koşul kestiricisi, $A$ ayrıştırıldıktan sonra $O(n^{2})$ işlemle $\lVert A^{-1} \rVert$ için bir alt sınır verir. Hager yöntemi, 1-normun birim yuvarı üzerinde dışbükey bir fonksiyonu tırmanır ve çoğu zaman kesin sonuç verir (@def:luc-condition-estimator, @alg:luc-hager, @thm:luc-hager).
- LU çarpanları $u_f$ duyarlığında, artıklar $u$ duyarlığında hesaplanan yinelemeli iyileştirme, $u_f \kappa(A)$ 1'in epeyce altında olduğunda yakınsar. $u$ duyarlığındaki geriye doğru kararlı bir çözümün doğruluğuna ulaşır (@alg:luc-mixed-refinement, @thm:luc-mixed-refinement, @fig:luc-refinement).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W_n$ | köşegeninde ve son sütununda 1, köşegenin altında $-1$, başka yerlerde 0 bulunan, mertebesi $n$ olan matris | @sec:luc-opening |
| $b$ | bloklu bir algoritmanın blok boyutu | @sec:luc-lu |
| $f(n)$ | tam pivotlamanın büyüme çarpanı için Wilkinson sınırı | @sec:luc-pivoting |
| $S$ | $A_{11}$ bloğunun $A_{22} - A_{21} A_{11}^{-1} A_{12}$ Schur tümleyeni | @sec:luc-schur |
| $\alpha$ | Bunch-Kaufman pivotlamanın $(1 + \sqrt{17})/8 \approx 0.6404$ sabiti | @sec:luc-symmetric |
| $\lambda$, $\sigma$ | Bunch-Kaufman pivotlamada etkin bloğun $k$. ve $r$. sütunlarındaki köşegen dışı en büyük elemanlar | @sec:luc-symmetric |
| $\gamma$ | Hager yönteminde $\lVert B \rVert_1$ için kestirim | @sec:luc-estimate |
| $u_f$ | çarpanların hesaplandığı duyarlığın birim yuvarlaması | @sec:luc-refinement |
