---
title: "Sınırsız öz-eşlenik operatörler için spektral teorem"
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/index.md
source_hash: "f42a74a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fiziğin operatörleri sınırsızdır. $H^2(\mathbb{R}^n)$ üzerindeki $-\Delta$ Laplasyeni, $-\frac{d^2}{dx^2} + 4\pi^2 x^2$ salınıcısı ve $-i \frac{d}{dx}$ momentumu öz-eşlenik ve sınırsızdır, dolayısıyla Bölüm 3 onlara uygulanmaz. Yine de Fourier dönüşümü $-\Delta$'yı $4\pi^2 |\xi|^2$ ile çarpmaya dönüştürür (@prop:sadj-laplacian) ve bir çarpma operatörü, bir operatör ne kadar köşegen olabilirse o kadar köşegendir (@fig:spub-opening).

::: figure fig:spub-opening {fig=n12-spub-opening width=0.95}
(a) $-\frac{d^2}{dx^2}$'nin $4\pi^2 \xi^2$ sembolü. Görüntüsü $[0, \infty)$'dur ve her pozitif düzey yalnızca iki noktada alınır. Düşey eksendeki $\Omega = [20, 60]$ aralığının ters görüntüsü $\xi$ ekseninde boyalıdır. (b) $E(\Omega)$ spektral izdüşümünün $\chi_\Omega(4\pi^2 \xi^2)$ çarpanı, yani bu ters görüntünün gösterge fonksiyonu.
:::

Bu bölüm her öz-eşlenik operatörün bu türden olduğunu ispatlar. Sınırsız fonksiyonların izdüşüm değerli bir ölçüye göre integralini alır, $A = \int \lambda \, dE(\lambda)$ spektral teoremini Bölüm 2'nin Cayley dönüşümüyle ispatlar ve $A$'yı gerçek bir fonksiyonla çarpmaya üniter olarak denk kılar. O zaman $f(A)$, her $f$ Borel fonksiyonu için tanımlıdır; $e^{-tA}$ ısı operatörleri ve $e^{-itA}$ üniter grupları özel durumlardır. Sonraki kısımlar değişmeli aileleri, Laplasyeni, yarı doğruyu, salınıcıyı ve kompakt rezolventli operatörleri ele alır ve $f(-\frac{d^2}{dx^2})$'yi hızlı Fourier dönüşümüyle hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sınırsız bir Borel fonksiyonunun izdüşüm değerli bir ölçüye göre integralini almak ve integralin tanım kümesini bulmak;
- sınırsız öz-eşlenik bir operatör için spektral teoremi, izdüşüm değerli biçimiyle ve çarpma biçimiyle ifade edip ispatlamak;
- bir $f$ Borel fonksiyonu için $f(A)$'yı tanımlamak ve $-\Delta$'nın, momentumun ve salınıcının spektral izdüşümlerini, spektral ölçülerini ve ısı operatörünü hesaplamak;
- iki sınırsız öz-eşlenik operatörün ne zaman değişmeli olduğuna karar vermek ve değişmeli bir aileyi birlikte köşegenleştirmek;
- kompakt rezolventli bir operatörü özdeğerlerinden tanımak;
- $f(-\frac{d^2}{dx^2})$'yi periyodik bir kutuda ve bir aralıkta hızlı Fourier ve sinüs dönüşümleriyle hesaplamak.

## Ön koşullar

Bölüm 1-3'ten bir çarpma operatörünün spektrumu (@thm:ubd-multiplication-spectrum), eşlenikler ve öz-eşleniklik (@def:sadj-adjoint, @def:sadj-self-adjoint) ve Cayley dönüşümü (@def:sadj-cayley, @prop:sadj-cayley) gerekir. Ayrıca, çarpma biçimi ve normal durumuyla birlikte, sınırlı spektral teorem (@thm:spbd-spectral, @thm:spbd-multiplication-form, @thm:spbd-normal) gerekir. N8'den Plancherel teoremi (@thm:plch-plancherel), Gauss fonksiyonu (@thm:ftr-gaussian), çarpan olarak Laplasyen (@prop:fpde-laplacian-multiplier), ısı çekirdeği (@def:fpde-heat-kernel) ve Hermite tabanı (@thm:plch-hermite-basis, @prop:uncp-oscillator) gerekir. N7'den kompakt öz-eşlenik operatörler için spektral teorem (@thm:cst-spectral) ve Hilbert-Schmidt operatörleri (@prop:cst-hs-compact) gerekir. N6'dan monoton ve baskın yakınsaklık (@thm:mct-monotone, @thm:mct-dominated) gerekir.

$\mathcal{H}$, $y$'ye göre doğrusal olan $\langle x, y \rangle$ iç çarpımıyla karmaşık bir Hilbert uzayıdır. $A$, tanım kümesi $D(A)$ olan öz-eşlenik bir operatör, $R(z) = (z - A)^{-1}$ onun rezolventi ve $\mathcal{F}$, $\hat u(\xi) = \int u(x) e^{-2\pi i x \xi} \, dx$ ile Fourier dönüşümüdür.
