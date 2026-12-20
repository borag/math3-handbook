---
title: Arnoldi ve Lanczos
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/index.md
source_hash: "742c0a6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:arn-opening, Lanczos sürecinin 30 adımının, mertebesi 10 000 olan bir seyrek matrisin spektrumunun her iki ucunu nasıl bulduğunu gösteriyor.

::: figure fig:arn-opening {fig=c3-arn-opening width=0.85}
$100 \times 100$ ızgarasının 5 noktalı matrisi için, $n = 10\,000$, $k = 1, \dots, 30$ olmak üzere $k$ Lanczos adımının Ritz değerleri. Başlangıç vektörünün bileşenleri sözde rastgeledir. Spektrum, sağda işaretlenen $[0.0019, 7.9981]$ aralığını doldurur. 30. adımın hemen sağındaki içi boş nokta, 30 çarpımdan sonra kuvvet yönteminin Rayleigh bölümünü gösterir.
:::

A2, Krylov alt uzayını ve Arnoldi bağıntısını tanıttı. Bu bölüm, büyük bir seyrek matrisin birkaç özdeğerini bulmak için bunları kullanır. Arnoldi süreci Krylov alt uzayının bir ortonormal tabanını kurar, Rayleigh-Ritz yöntemi ise küçük bir matrisin özdeğerlerini kestirim olarak alır. Simetrik bir matris için küçük matris üç köşegenlidir, indirgeme bağıntısı üç terimlidir ve küçük matris bir Gauss kuadratürü kuralı verir. Chebyshev polinomları, spektrumun uçlarının neden önce geldiğini açıklar. Kayan noktada Lanczos vektörleri ortogonalliklerini kaybeder ve Paige'in teorisi bunun nasıl olduğunu anlatır. Yeniden başlatmalar belleği küçük tutar. Programlar `examples/C3/krylov/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Arnoldi sürecini çalıştırmak, Arnoldi bağıntısını ispatlamak ve $k$ adımın maliyetini saymak;
- Ritz değerlerini ve artıklarını hesaplamak, $H_k$ matrisinin karakteristik polinomunun en iyi monik polinom olduğunu ispatlamak;
- Lanczos indirgeme bağıntısını türetmek ve onu ortogonal polinomların bir indirgeme bağıntısı ve bir Gauss kuralı olarak okumak;
- en büyük Ritz değerinin hatasını bir Chebyshev polinomuyla sınırlamak ve spektrumun uçlarının neden önce yakınsadığını açıklamak;
- kayan noktada ortogonallik kaybını açıklamak ve bir yeniden ortogonalleştirme seçmek;
- Arnoldi sürecini kapalı biçimde yeniden başlatmak ve iç özdeğerleri kaydır-ters çevir yöntemiyle bulmak.

## Ön koşullar

A2'den: [[krylov-subspace|Krylov alt uzayı]] (@def:nla-krylov-subspace), Arnoldi bağıntısı (@prop:nla-arnoldi), [[hessenberg-matrix|Hessenberg matrisleri]] ve QR adımı (@thm:nla-qr-step). Yine A2'den: Cayley-Hamilton teoremi (@thm:minp-cayley-hamilton) ile Cauchy iç içe geçmesini içeren Courant-Fischer teoremi (@thm:man-courant-fischer, @cor:man-interlacing). A1'den: [[rayleigh-quotient|Rayleigh bölümü]] ve Gram-Schmidt. C1'den: [[power-method|kuvvet yöntemi]] ve hızı (@thm:evc-power-rate), [[inverse-iteration|ters yineleme]]. Yine C1'den: [[orthogonal-polynomial|ortogonal polinomlar]] ve indirgeme bağıntıları (@thm:bap-three-term), [[gaussian-quadrature|Gauss kuadratürü]] (@def:qdr-gauss), Chebyshev polinomları (@def:bap-chebyshev-t, @eq:bap-chebyshev-outside), [[tridiagonal-matrix|üç köşegenli matrisler]] ve [[discrete-laplacian|ayrık Laplasyen]] (@prop:itm-laplacian-eigen).
