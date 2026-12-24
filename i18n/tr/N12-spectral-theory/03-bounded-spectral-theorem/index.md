---
title: "Sınırlı öz-eşlenik operatörler için spektral teorem"
source: content/N12-spectral-theory/03-bounded-spectral-theorem/index.md
source_hash: "ba48250e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Öz-eşlenik bir matris, özvektörlerden oluşan ortonormal bir tabanda köşegendir; N7 bunu kompakt öz-eşlenik operatörlere genişletti (@thm:cst-spectral). $L^2[0, 1]$ üzerindeki $M_x$ çarpma operatörü öz-eşleniktir ve hiçbir özvektörü yoktur. Yine de bir operatör ne kadar köşegen olabilirse o kadar köşegendir: her $x$ noktasında $x$ sayısıyla çarpar. $\ell^2(\mathbb{Z})$ üzerindeki ayrık Laplasyenin de özvektörü yoktur ve bir Fourier serisi onu bir çarpmaya dönüştürür (@fig:spbd-opening).

::: figure fig:spbd-opening {fig=n12-spbd-opening width=0.95}
(a) $[-\pi, \pi]$ üzerinde $2 - 2 \cos \theta$ fonksiyonu. (b) Eşit aralıklı $20000$ tane $\theta$ noktasındaki değerlerinin histogramı, $1 / (\pi \sqrt{\lambda (4 - \lambda)})$ arksinüs yoğunluğuyla karşılaştırmalı olarak. Değerler, grafiğin yatay olduğu $0$ ve $4$'te yığılır.
:::

Bu bölüm her sınırlı öz-eşlenik operatörün bu türden olduğunu ispatlar. N7'nin sürekli fonksiyonel hesabını sınırlı Borel fonksiyonlarına genişletir, değerleri ortogonal izdüşümler olan bir $E$ ölçüsüyle $A = \int \lambda \, dE(\lambda)$ yazar ve $A$'yı bir çarpma operatörüne üniter olarak denk kılar. Vektörlerin spektral ölçüleri bundan sonra spektrumu saf nokta, mutlak sürekli ve tekil sürekli kısımlara ayırır. Son kısımlar normal ve üniter operatörleri ele alır ve spektral ölçüleri Lanczos süreciyle hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- matrisler, çarpma operatörleri ve ayrık Laplasyen için bir vektörün spektral ölçüsünü hesaplamak;
- sınırlı bir $f$ Borel fonksiyonu için $f(A)$'yı tanımlamak ve güçlü limitler de içinde olmak üzere kurallarını kullanmak;
- spektral teoremi izdüşüm değerli biçimiyle ve çarpma biçimiyle ifade edip ispatlamak;
- bir Hilbert uzayını bir operatörün saf nokta, mutlak sürekli ve tekil sürekli kısımlarına ayırmak ve üç spektrumu bulmak;
- teoremi normal ve üniter operatörlere genişletmek ve Fourier dönüşümünün dört spektral izdüşümünü bulmak;
- spektral bir ölçünün momentlerini ve Gauss kurallarını Lanczos süreciyle hesaplamak.

## Ön koşullar

N7'den sürekli fonksiyonel hesap ve sonuçları (@thm:gelf-functional-calculus, @prop:gelf-spectral-mapping, @prop:gelf-square-root) ile öz-eşlenik bir operatörün ve normal bir operatörün spektrumu (@thm:sptr-self-adjoint, @thm:sptr-normal-radius) gerekir. Ayrıca $M$ çarpma operatörü (@prop:sptr-multiplication) ve Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) gerekir. N6'dan Riesz temsil teoremi (@thm:rmk-riesz, @thm:rmk-regular), baskın yakınsaklık (@thm:mct-dominated) ve Lebesgue ayrışımı (@thm:radn-lebesgue-decomposition) gerekir. N8'den Herglotz teoremi (@thm:ltwo-herglotz) ve Hermite tabanı (@thm:plch-hermite-basis, @cor:plch-eigenvalues) gerekir. N3'ten Stone-Weierstrass teoremi (@thm:sw-stone-weierstrass), Bölüm 1'den bir çarpma operatörünün spektrumu (@thm:ubd-multiplication-spectrum) gerekir.

$\mathcal{H}$, $y$'ye göre doğrusal olan $\langle x, y \rangle$ iç çarpımıyla karmaşık bir Hilbert uzayıdır. N7, $H$ ve $T$ yazar; burada $A$ sınırlı öz-eşlenik bir operatör, $T$ ise sınırlı normal bir operatördür. @sec:spbd-multiplication kısmından itibaren $\mathcal{H}$ ayrılabilirdir.
