---
title: "Bağlantı: N10'daki durağan zincirler"
source: content/P4-stochastic-processes/02-countable-chains/08-cmc-link-n10.md
source_hash: "07500e09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Kısım 2.6'yı N10'un ergodik teorisiyle karşılaştırır. Sonraki hiçbir şey ona bağlı değildir.

## Dinamik sistem olarak durağan zincirler {#sec:cmc-stationary-shift link=N10}

N10, kompakt bir $X$ metrik uzayının sürekli bir $f$ dönüşümünü ve bir $\varphi$ fonksiyonunun $x$'in yörüngesi boyunca $A_n \varphi(x)$ Birkhoff ortalamalarını inceler (@def:erg-birkhoff-average). En az iki durumu olan sonlu bir $S$ kümesi üzerindeki bir zincir böyle bir dönüşüm verir. $X = S^{\mathbb{N}}$, ilk kez $k$ anında farklılaşan iki yol arasındaki uzaklık $2^{-k}$ olmak üzere, yollar uzayı olsun. Bu uzay kompakttır. $\theta(\omega)_n = \omega_{n+1}$ kaydırması süreklidir ve $\theta^k \omega$, $k$ anından başlayan yoldur. $\varphi(\omega) = f(\omega_0)$ için $A_n \varphi(\omega)$ Birkhoff ortalaması, @thm:cmc-ergodic teoremindeki $\frac1n \sum_{k<n} f(\omega_k)$ zaman ortalamasıdır.

$\pi$ bir durağan dağılım olsun. $\mathbb{P}_\pi$ altında $1$ anından başlayan yol, başlangıç dağılımı $\pi P = \pi$ olan bir zincirdir, dolayısıyla $\theta$, $X$ üzerindeki $\mathbb{P}_\pi$ dağılımını değiştirmez. Demek ki $J(\varphi) = \int \varphi \, d\mathbb{P}_\pi$, $\theta$'nın bir değişmez integralidir (@def:erg-invariant-integral). Kaydırmanın başka birçok değişmez integrali vardır. Sabit bir $(x, x, \ldots)$ yolundaki nokta kütlesi bunlardan biridir ve $S$ üzerinde, durağan dağılımı $\nu$ olan her başka zincirin $\mathbb{P}_\nu$ dağılımı da öyledir. Dolayısıyla kaydırma tek türlü ergodik değildir (@def:erg-uniquely-ergodic) ve ortalamaları düzgün yakınsamaz. Yağmur zinciri için, hiç yağışlı günü olmayan yolda yağışlı günlerin oranı $0$'dır, ama bu yolun $\mathbb{P}_\pi$ altındaki olasılığı $0$'dır. Zincirler için ergodik teorem hemen hemen her yol için geçerlidir, her yol için geçerli olduğu doğru değildir.

N10, Birkhoff'un noktasal ergodik teoremini N6'ya bağlantısında ifade eder. Bu teorem, bütün yolun integrallenebilir her $\varphi$ fonksiyonu için, $A_n \varphi$'nin $\mathbb{P}_\pi$ altında hemen hemen kesin olarak, $\theta$'nın değiştirmediği bir limite yakınsamasını verir. @thm:cmc-ergodic teoreminin gezintilerle ispatı yalnızca tek bir durumun ya da @exr:cmc-pairs alıştırmasındaki gibi birkaç ardışık durumun fonksiyonlarını ele alır. Buna karşılık yalnızca $\pi$'ye değil, her başlangıç dağılımına izin verir ve limitin $\pi(f)$ sabiti olduğunu gösterir. N10'un sözleriyle, zincir indirgenemez olduğunda $\mathbb{P}_\pi$ kaydırma için ergodiktir. @eq:cmc-kac Kac formülü, o bağlantıdaki Kac lemmasının, kütlesi $\pi(x)$ olan, $\omega_0 = x$ koşulunu sağlayan yolların kümesi için özel hâlidir.

Krylov ve Bogolyubov teoremi (@thm:erg-krylov-bogolyubov), sonlu bir küme üzerindeki her zincir için, yörüngeler boyunca alınan ortalamaların bir limiti olarak, kaydırmanın bir değişmez integralini verir. Sonsuz sayılabilir bir küme üzerindeki bir zincir için yollar uzayı kompakt değildir ve bu geçerli değildir. $p > \frac12$ olan yansıtılmış yürüyüş sonsuza sürüklenir, $X_0, \ldots, X_{n-1}$'in dağılımlarının ortalamaları her duruma $0$'a yakınsayan bir kütle verir ve hiçbir durağan dağılım yoktur. Pozitif kalıcılık, kütleyi $S$ üzerinde tutan koşuldur.
