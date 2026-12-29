---
title: Özet
source: content/N24-integral-equations/02-fredholm-determinant/summary.md
source_hash: "eb40ea8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $N$ terimli dejenere bir çekirdeği olan bir integral denklemi, $N$ bilinmeyenli doğrusal bir sistemdir ve karakteristik değerleri $\det(I - \lambda A)$'nın sıfırlarıdır (@prop:fdet-degenerate).
- Zayıf tekilliği olan bir çekirdek, $C(X)$ üzerinde ve $L^2(X)$ üzerinde kompakt bir operatör verir (@thm:fdet-weak-compact). Verisi sürekli olan, $L^2(X)$'teki bir çözüm süreklidir (@lem:fdet-regularity).
- Ancak ve ancak $v = K^{\mathsf T} v$'nin her $v$ çözümü için $\int_X g v = 0$ ise $u - Ku = g$'nin bir çözümü vardır. $u = Ku$'nun ve $v = K^{\mathsf T} v$'nin çözüm uzaylarının boyutu aynıdır ve sonludur (@thm:fdet-alternative). Devrik çekirdekte karmaşık eşlenik yoktur (@pit:fdet-transpose-adjoint).
- $|a_{ij}| \le M$ olan karmaşık bir matris için $|\det A| \le M^n n^{n/2}$'dir (@thm:fdet-hadamard-inequality). Demek ki $D(\lambda)$ serisi her $\lambda$ için yakınsar ve $D(\lambda)$, $I - \lambda K_n$ matrislerinin determinantlarının limitidir (@thm:fdet-limit).
- $D$'nin mertebesi en çok 2'dir; $k$, bir değişkende $\alpha$ üslü bir Hölder koşulunu sağlarsa en çok $\frac{2}{1 + 2\alpha}$'dır (@prop:fdet-order).
- $D(\lambda) \ne 0$ ise $\frac{D(x, y; \lambda)}{D(\lambda)}$, çözümü veren çekirdektir (@thm:fdet-resolvent). $D(\lambda) = 0$ ise $\lambda$ bir karakteristik değerdir (@thm:fdet-zeros).
- $I - C = (I - A)(I - B)$ ise $D_c(1) = D_a(1) D_b(1)$'dir (@thm:fdet-product). $\lambda_0$ sıfırının mertebesi, bir $p$ için $(I - \lambda_0 K)^p u = 0$ olan bütün $u$'ların uzayının boyutudur (@thm:fdet-multiplicity).
- $\sum_j \mu_j^n = \int_a^b k_n(x, x) \, dx$ eşitliği, her sürekli çekirdek için $n \ge 3$ iken, Hölder üssü $\frac12$'den büyükse $n \ge 1$ iken geçerlidir (@thm:fdet-trace-formula). Sürekli bir çekirdek için $\sum_j |\mu_j| = \infty$ olabilir (@pit:fdet-trace-class).
- $\det_2(I - A)$ bütün Hilbert-Schmidt operatörleri için tanımlıdır. $A$'ya göre süreklidir ve ancak ve ancak $I - A$ tersinir değilse 0'dır (@thm:fdet-regularized). Sürekli bir çekirdek için $\det_2(I - \lambda K) = D(\lambda) \exp \big( \lambda \int_a^b k(x, x) \, dx \big)$'tir.
- $A$ ve $B$ Hilbert-Schmidt operatörleri olmak üzere $T = AB$ için $\operatorname{tr} T$ izi tabana bağlı değildir (@prop:fdet-trace). $\det(I + T)$ sayısı için çarpım kuralı, $\det(I + AB) = \det(I + BA)$ ve logaritmik türevi için bir formül vardır (@thm:fdet-trace-class-determinant).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K^{\mathsf T}$ | $k^{\mathsf T}(x, y) = k(y, x)$ devrik çekirdekli operatör | @sec:fdet-alternative |
| $k\binom{x_1, \dots, x_n}{y_1, \dots, y_n}$ | elemanları $k(x_i, y_j)$ olan matrisin determinantı | @sec:fdet-series |
| $D(\lambda)$, $D_k(\lambda)$ | $k$ çekirdeğinin Fredholm determinantı | @sec:fdet-series |
| $D(x, y; \lambda)$ | $k$ çekirdeğinin birinci minörü | @sec:fdet-minor |
| $k_n(x, y)$ | $K^n$ operatörünün çekirdeği | @sec:fdet-traces |
| $\mu_j$ | $K$'nin, her biri katlılığı kadar yinelenen, 0'dan farklı özdeğerleri | @sec:fdet-traces |
| $\det_2(I - A)$ | bir $A$ Hilbert-Schmidt operatörünün düzenlileştirilmiş determinantı | @sec:fdet-regularized |
| $\operatorname{tr} T$ | iki Hilbert-Schmidt operatörünün bir $T$ çarpımının izi | @sec:fdet-trace-class |
| $\det(I + T)$ | böyle bir $T$ çarpımının $\det_2(I + T) \, e^{\operatorname{tr} T}$ determinantı | @sec:fdet-trace-class |
