---
title: Özdeğer hesabına ilk bakış
source: content/C1-numerical-analysis/09-eigenvalue-computation/index.md
source_hash: "852262be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\operatorname{diag}(1, 2, \dots, 6)$ köşegen matrisini ve aynı köşegene sahip, köşegenin üstündeki her elemanı 50 olan bir üst üçgen matrisi alın. İki matrisin özdeğerleri aynıdır. Her birini normu $2 \cdot 10^{-8}$ olan 200 rastgele matrisle değiştirin ve özdeğerleri yeniden hesaplayın. Sonuç @fig:evc-opening içindeki resimdedir. Köşegen matrisin özdeğerleri en çok $2 \cdot 10^{-8}$ kadar kayar. Üçgen matrisin özdeğerleri ise $0.3$'e kadar kayar; bu, yedi büyüklük mertebesi daha fazladır. Algoritma yanlış bir şey yapmadı: ikinci problem kötü koşulludur ve bu bölüm ne kadar kötü koşullu olduğunu ölçer.

::: figure fig:evc-opening {fig=c1-evc-opening width=0.95}
$\lVert E \rVert_2 = 2 \cdot 10^{-8}$ olan 200 rastgele karmaşık $E$ için $A + E$ matrisinin özdeğerleri. (a) $A = \operatorname{diag}(1, \dots, 6)$: 1200 noktanın hepsi $1, \dots, 6$ noktalarındaki küçük çemberlerin altında kalır. (b) $A$, aynı köşegenli ve köşegenin üstünde her elemanı 50 olan üst üçgen matris: noktalar bulutlar hâlinde yayılır ve her bulut, @prop:evc-condition-first-order ile öngörülen, yarıçapı $\kappa(\lambda) \cdot 2 \cdot 10^{-8}$ olan kesikli çemberin içinde kalır.
:::

A1, en büyük özdeğeri kuvvet yöntemiyle, A2 ise bütün özdeğerleri QR algoritmasıyla buldu. Burada bu yöntemlere bir sayısal analizci gözüyle bakacağız. Özdeğerlerin ne kadar duyarlı olduğunu, her yöntemin ne kadar hızlı yakınsadığını ve neden öyle yakınsadığını soracağız. Kuvvet yöntemi ters yinelemeye ve simetrik matrisler için kübik yakınsayan Rayleigh bölümü yinelemesine götürür. Kuvvet yöntemini aynı anda birkaç vektör üzerinde çalıştırmak QR algoritmasına götürür. Simetrik üç köşegenli matrislerde Sturm dizileri, istenen tek bir özdeğeri ikiye bölme yöntemiyle bulur. Bölüm, bu ciltten üç uygulamayla biter: kuvvet tabanında ve Chebyshev tabanında verilen bir polinomun kökleri ve Gauss kuadratürünün düğümleri.

Programlar `examples/C1/eigen/` içinde, şekil programları ise `figs/C1/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- basit bir özdeğerin koşul sayısını hesaplamak ve normal matrislerin özdeğerlerinin neden iyi koşullu olduğunu, Jordan bloklarınınkilerin neden olmadığını açıklamak;
- kuvvet yönteminin hızını ve simetrik matrislerde Rayleigh bölümünün bu hızın karesiyle yakınsadığını ispatlamak;
- ters yineleme için bir kaydırma seçmek ve Rayleigh bölümü yinelemesinin simetrik matrisler için kübik yakınsadığını ispatlamak;
- kaydırmasız QR algoritmasını eş zamanlı yineleme olarak, deflasyonun ve Wilkinson kaydırmasının etkisini de açıklamak;
- simetrik üç köşegenli bir matrisin bir sayının altında kalan özdeğerlerini bir Sturm dizisiyle saymak, bir özdeğeri ikiye bölme yöntemiyle bulmak ve Jacobi özdeğer yöntemini çalıştırmak;
- bir polinomun köklerini ve Gauss kuadratürünün düğümlerini ve ağırlıklarını özdeğer olarak bulmak.

## Ön koşullar

A1'den bir matrisin [[eigenvalue|özdeğerlerini]] ve özvektörlerini, kuvvet yöntemini (@alg:power-method) ve ters yinelemeyi (@alg:inverse-iteration), [[rayleigh-quotient|Rayleigh bölümünü]] (@def:eig-rayleigh), [[qr-factorization|QR ayrışımını]] ve [[householder-reflection|Householder yansımalarını]], ayrıca Jacobi dönmesini (@eq:jacobi-angle) bilmeniz gerekir. A2'den [[normal-operator|normal matrisleri]], Bauer ve Fike teoremini (@prop:man-bauer-fike), bozulmuş [[jordan-block|Jordan bloğunu]] (@prop:jor-perturbation), Weyl (@cor:man-weyl) ve Cauchy (@cor:man-interlacing) sonuçlarını ve bir [[hessenberg-matrix|Hessenberg matrisi]] üzerinde QR algoritmasını (@alg:nla-qr) bilmeniz gerekir. Bu ciltten Bölüm 7'deki [[tridiagonal-matrix|üç köşegenli matrisleri]], Bölüm 2'deki [[companion-matrix|eşlik matrisini]] ve Bölüm 6'daki Gauss kuadratürünü (@prop:qdr-golub-welsch) bilmeniz gerekir.
