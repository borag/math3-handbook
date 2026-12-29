---
title: Euler-Maclaurin toplama formülü ve Stirling formülü
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/index.md
source_hash: "e26c57c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir milyon terimli bir toplam bir milyon toplama işlemi gerektirir. Aynı fonksiyonun integrali çoğu zaman bir satır tutar. Toplam integralden ne kadar uzaktadır ve aradaki farkı hesaplayabilir miyiz? @fig:eums-staircase, $[1, 5]$ üzerinde $f(x) = 4/x$ fonksiyonu için ikisini karşılaştırır. $f(2) + f(3) + f(4) + f(5)$ toplamı dört dikdörtgenin alanıdır ve integralden 1.304 eksiktir. $f(1) - f(5)$'in yarısı 1.6'dır ve açığın çoğunu kapatır: sağdaki resimdeki yamuklar integrali 0.296 aşar. Bir düzeltme daha, $\frac{1}{12} (f'(5) - f'(1)) = 0.32$, yalnızca iki uçtaki türevleri kullanır.

::: figure fig:eums-staircase {fig=n23-eums-staircase width=1}
$[1, 5]$ üzerinde $f(x) = 4/x$ fonksiyonu. Solda: $k = 2, 3, 4, 5$ için $[k - 1, k]$ üzerindeki dikdörtgenin yüksekliği $f(k)$'dir. Dikdörtgenler ile grafik arasındaki gölgeli alan $4 \ln 5 - \frac{77}{15} = 1.304$'tür. Sağda: aynı aralıklar üzerindeki kirişler. Kirişler ile grafik arasındaki gölgeli alan $\frac{101}{15} - 4 \ln 5 = 0.296$'dır.
:::

Euler ve Maclaurin'in formülü bu düzeltme listesini istediğimiz kadar sürdürür. Her düzeltme iki uçta tek mertebeli bir türev daha gerektirir ve katsayısı bir Bernoulli sayısından gelir. Formülün kesin bir kalanı vardır, dolayısıyla bu bölümdeki her yaklaşım bir hata sınırıyla birlikte gelir.

Formülle Euler sabitini ve zeta fonksiyonunu on terimden birçok basamakla hesaplarız. Negatif eksen dışındaki bütün düzlemde gama fonksiyonu için Stirling formülünü ispatlarız. Formülün düzeltme serisi ıraksar; yine de doğru terimde durursak $\Gamma(10)$'u $3 \cdot 10^{-29}$'dan küçük bir bağıl hatayla verir. Bazı toplamlar için bütün düzeltmeler 0'dır. O zaman yamuk kuralının hatası adımın her kuvvetinden çok daha küçüktür ve kuralın ne kadar iyi olduğunu rezidü teoremi söyler. Aynı konturlar Abel ve Plana'nın bir formülünü verir; bu formül düzeltmelerin yerine bir integral koyar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Bernoulli polinomlarıyla ve onların periyodik genişlemeleriyle hesap yapmak;
- Euler-Maclaurin formülünü kalanıyla birlikte kullanmak ve hatanın ne zaman dışarıda bırakılan ilk terimin işaretini taşıdığını söylemek;
- yavaş yakınsayan bir toplamı veya ıraksak bir toplamın büyümesindeki sabiti birçok basamakla hesaplamak;
- Stirling formülünü karmaşık argümanlar için bir hata sınırıyla kullanmak ve $\Gamma$'nın düşey doğrular üzerindeki büyüklüğünü bulmak;
- ıraksak bir düzeltme serisinin hangi terimden sonra kesilmesi gerektiğine karar vermek;
- holomorf bir fonksiyon için yamuk kuralının hatasını bir şeridin genişliğinden öngörmek;
- bir toplamı Abel ve Plana'nın formülüyle bir integral olarak yazmak.

## Ön koşullar

N1'den kısmi integrasyon, [[trapezoidal-rule]], [[euler-constant|Euler sabiti]] (@cor:euler-constant) ve faktöriyeller için Stirling formülü (@thm:stirling) gerekir.

N5'ten esas logaritma ile esas kuvvet (@def:cps-principal-log, @def:cps-power), [[identity-theorem]] (@thm:cif-identity), limitler üzerine Weierstrass teoremi (@thm:cif-weierstrass), holomorf integraller (@prop:cif-integral-holomorphic) ve [[residue-theorem]] (@thm:res-residue-theorem) gerekir. Ayrıca [[gamma-function]] için çarpımlar (@thm:gz-gamma-product) ve [[riemann-zeta-function]] için devam (@thm:gz-functional-equation) gerekir. $B_n$ Bernoulli sayıları, $B_1 = -\frac12$ ile, @eq:laur-bernoulli içindeki sayılardır.

N3'ten Weierstrass testi (@prop:nsp-m-test) gerekir. N6'dan baskın yakınsaklık ile Tonelli ve Fubini teoremleri (@thm:mct-dominated, @thm:fub-tonelli, @thm:fub-fubini) gerekir. Onları karmaşık değerli fonksiyonlar için, gerçek kısma ve sanal kısma bakarak kullanırız. N8'den Bernoulli polinomlarının Fourier serisi (@prop:ltwo-bernoulli), mutlak yakınsak Fourier serileri (@thm:fser-absolute-convergence) ve Poisson toplama formülü (@thm:psum-poisson) gerekir.

$x > 0$ için $\ln x$ doğal logaritmadır. Karmaşık $z \ne 0$ için $\operatorname{Log} z = \ln |z| + i \operatorname{Arg} z$, $-\pi < \operatorname{Arg} z \le \pi$ ile, esas logaritmadır ve $z^s = e^{s \operatorname{Log} z}$'dir. *Yarıklı düzlem* $\mathbb{C} \setminus (-\infty, 0]$'dır. $\lfloor x \rfloor$ sayısı, en çok $x$ olan en büyük tam sayıdır.
