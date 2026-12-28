---
title: "Kuadratik formlar ve Friedrichs genişlemesi"
source: content/N12-spectral-theory/06-quadratic-forms/index.md
source_hash: "3dd99146"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir davulun modları, $-\Delta$'nın sınırda $u = 0$ olan özfonksiyonlarıdır. İç köşesi olan bir bölgede operatörün tanım kümesi $H^2$'nin içinde değildir, ama $\int |\nabla u|^2$ enerjisini yazmak kolaydır (@fig:qfrm-opening).

::: figure fig:qfrm-opening {fig=n12-qfrm-opening width=0.95}
Üç birim kareden oluşan L biçimli bölge, birinci Dirichlet özfonksiyonunun düzey eğrileriyle. İç köşenin yakınında özfonksiyon $r^{2/3}$ gibi büyür. Birinci özdeğer yaklaşık $9.6397$'dir.
:::

Bu bölüm enerjilerden öz-eşlenik operatörler kurar. Alttan sınırlı kapalı bir form, tek bir öz-eşlenik $A$ için $\langle u, A u \rangle$'dur, dolayısıyla her yarı sınırlı simetrik operatörün bir Friedrichs genişlemesi vardır. $C_c^\infty(U)$ üzerindeki $-\Delta$ için bu, Dirichlet Laplasyenidir; onun sınırlı $U$ için kompakt rezolventi ve pozitif bir ısı yarı grubu vardır ve özdeğerlerini sonlu elemanlar hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formun kapalı ya da kapatılabilir olup olmadığına karar vermek;
- kapalı bir formun operatörünü ve yarı sınırlı simetrik bir operatörün Friedrichs genişlemesini kurmak;
- sınırlı açık bir kümenin Dirichlet Laplasyeninin, özfonksiyonlardan oluşan bir ortonormal tabanı olduğunu ispatlamak;
- Beurling ve Deny ölçütüyle bir ısı yarı grubunun pozitifliğini test etmek;
- Dirichlet, Neumann ve Robin koşullarını formlarla kurmak ve özdeğerleri sonlu elemanlarla hesaplamak.

## Ön koşullar

Öz-eşlenik operatörler ve $-\frac{d^2}{dx^2}$'nin genişlemeleri (@sec:sadj-extensions), kompakt rezolventlerle birlikte spektral teorem (@thm:spub-spectral), Euler formülü (@prop:ston-euler), $\mathbb{R}^n$ üzerinde Sobolev uzayları (@def:tdis-sobolev), Riesz-Fréchet teoremi ve Kolmogorov-Riesz teoremi.

$\mathcal{H}$, $\langle x, y \rangle$ iç çarpımı $y$'ye göre doğrusal olan karmaşık bir Hilbert uzayıdır. Bir $A$ operatörü için $R(z) = (z - A)^{-1}$'dir ve $\hat u(\xi) = \int u(x) e^{-2\pi i x \cdot \xi} \, dx$ Fourier dönüşümüdür. Bir form $q(u, v)$ olarak yazılır ve $q(u) = q(u, u)$'dur.
