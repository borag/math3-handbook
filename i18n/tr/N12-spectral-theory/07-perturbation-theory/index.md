---
title: "Pertürbasyon teorisi: Kato-Rellich teoremi ve analitik aileler"
source: content/N12-spectral-theory/07-perturbation-theory/index.md
source_hash: "f6ce2397"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hidrojenin Hamilton operatörü $L^2(\mathbb{R}^3)$'te $-\Delta - 1/|x|$'tir. Potansiyel sınırlı değildir, dolayısıyla sınırlı pertürbasyonlar üzerine Bölüm 2 burada uygulanamaz. Ama tekilliğin yakınında kinetik enerji daha da büyüktür (@fig:krel-opening).

::: figure fig:krel-opening {fig=n12-krel-opening width=0.95}
(a) $V(x) = -1/|x|$ potansiyeli, $-\frac14$ temel durum enerjisi ve $r = |x|$ ile $\psi = e^{-r/2}$ temel durumunun $4\pi r^2 |\psi|^2 / \lVert \psi \rVert^2$ yoğunluğu. (b) $\lVert u \rVert = 1$ olan $u = e^{-r^2/2s^2}$ Gauss fonksiyonunun $\lVert \nabla u \rVert^2$ kinetik enerjisi ve $\langle u, V u \rangle$ potansiyel enerjisi, $s$ genişliğine göre. $s \to 0$ iken birincisi $s^{-2}$ gibi, ikincisi yalnızca $s^{-1}$ gibi büyür.
:::

Bu bölüm bu karşılaştırmayı kesinleştirir. $A$'ya göre küçük bir pertürbasyon öz-eşlenikliği, tanım kümesini ve alt sınırı korur; formlar daha tekil potansiyellere izin verir. $A + \beta B$'nin yalıtılmış bir özdeğeri $\beta$ ile analitik olarak hareket eder, ama anharmonik salınıcı için serisi ıraksar. Rezolventlerin iki tür yakınsaması, spektrumların bir limitte nasıl hareket ettiğini belirler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- göreli sınırları hesaplamak ve Kato-Rellich teoremi ile $-\Delta + V$ üzerine Kato teoremini ispatlamak;
- $-\Delta + V$ operatörlerini, Hardy eşitsizliği ve delta potansiyeliyle, KLMN teoremi yoluyla form toplamları olarak tanımlamak;
- yalıtılmış özdeğerlerin kararlı olduğunu ve (A) tipi bir analitik ailenin basit bir özdeğerinin analitik olduğunu Riesz izdüşümleriyle ispatlamak;
- Rayleigh-Schrödinger serisinin ilk terimlerini hesaplamak ve anharmonik salınıcının serisinin neden ıraksadığını açıklamak;
- norm ve güçlü rezolvent yakınsamasını spektrumların yakınsamasıyla ilişkilendirmek ve Hermite tabanında özdeğerleri hesaplamak.

## Ön koşullar

Bölüm 1-6'dan: öz tanım kümeleri, öz-eşleniklik ölçütü, rezolvent ve salınıcı (@def:ubd-core, @thm:sadj-basic-criterion, @thm:ubd-resolvent-analytic, @ex:sadj-oscillator), kompakt rezolventlerle birlikte spektral teorem (@thm:spub-spectral, @thm:spub-compact-resolvent) ve kapalı formlar (@thm:qfrm-representation). N8'den: Sobolev uzayları ve Fourier ters dönüşüm teoremi (@thm:tdis-sobolev-embedding, @thm:ftr-inversion). N7 ve N5'ten: Banach-Steinhaus teoremi ve Cauchy teoremi (@thm:omap-banach-steinhaus, @thm:cint-general).

$\mathcal{H}$'nin $\langle x, y \rangle$ iç çarpımı $y$'ye göre doğrusaldır. Kapalı bir $A$ operatörünün rezolventi, $z \in \rho(A)$ için $R(z) = (z - A)^{-1}$'dir ve öz-eşlenik bir $A$'nın $E$ izdüşüm değerli ölçüsü ve $\mu_x$ spektral ölçüleri vardır. $H^2(\mathbb{R}^n)$ üzerinde $H_0 = -\Delta$'dır. Fourier dönüşümü $\hat u(\xi) = \int u(x) e^{-2\pi i x \xi} \, dx$'tir, dolayısıyla $H_0$, $4\pi^2 |\xi|^2$ çarpanıdır. Salınıcı $-\frac{d^2}{dx^2} + x^2$'dir; Hermite fonksiyonları $g_n$, özdeğerleri $2n + 1$'dir (@ex:sadj-oscillator).
