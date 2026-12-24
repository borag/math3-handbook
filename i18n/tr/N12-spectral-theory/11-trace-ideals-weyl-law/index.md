---
title: "İz idealleri ve Dirichlet Laplasyeni için Weyl yasası"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/index.md
source_hash: "d4fad474"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U \subset \mathbb{R}^n$ sonlu ölçülü ve açık olsun, $\lambda_1 \le \lambda_2 \le \cdots$ de $-\Delta_U$'nun özdeğerleri olsun. $e^{t\Delta_U}$'nun $\sum_k e^{-t\lambda_k}$ izi, $t \to 0$ iken $|U| / (4\pi t)^{n/2}$ gibi davranır ve bir kare için sonraki terimleri sınırı ve köşeleri görür (@fig:trid-opening). Bu bölüm izi tekil değerlerden kurar, sonra da davranışından sonlu ölçülü her açık küme için Weyl yasasını çıkarır.

::: figure fig:trid-opening {fig=n12-trid-opening width=0.95}
(a) Kenarı $\pi$ olan karenin ısı izi (düz çizgi) ve @eq:trid-square-trace içindeki ilk bir, iki ve üç terim (kesikli). (b) Hataların 10 tabanında logaritmaları. Üç terimle hata $t = 1$'de $7 \cdot 10^{-5}$'tir, $t \le 0.2$ için ise $10^{-20}$'nin altındadır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Schatten sınıflarını, Hölder eşitsizliğini ve dualiteyi kullanmak;
- bir izi herhangi bir ortonormal tabanda hesaplamak;
- Birman-Schwinger ilkesiyle bağlı durumları saymak;
- ısı izini $O(\sqrt t)$ farkıyla bulmak ve bundan Weyl yasasını çıkarmak;
- Dirichlet özdeğerlerinin toplamlarını alttan sınırlamak ve ısı izlerini hesaplamak.

## Ön koşullar

Bölüm 4-9'dan: kompakt rezolventler, $-\Delta_U$ Dirichlet Laplasyeni (@def:qfrm-dirichlet-laplacian), ısı operatörlerinin baskınlığı (@prop:qfrm-domination), $-\Delta + V$ ve sayma fonksiyonu (@def:mmax-counting-function). N7'den: tekil değerler ve iz sınıfı operatörler. N8'den: Fourier dönüşümü, $K_t$ ısı çekirdeği ve teta özdeşliği (@thm:psum-theta).

Bölüm 8'deki gibi $\langle x, y \rangle$, $y$'ye göre doğrusaldır ve $-\Delta$, $4\pi^2 |\xi|^2$ çarpanıdır. $\omega_n$, $\mathbb{R}^n$'deki birim yuvarın hacmidir ve $\lambda_k = \mu_k(-\Delta_U)$'dur. N7'nin $V$ dediği Volterra operatörü için $J$ yazarız.
