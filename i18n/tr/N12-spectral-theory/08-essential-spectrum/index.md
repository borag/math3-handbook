---
title: "Ayrık spektrum, esas spektrum ve Weyl teoremi"
source: content/N12-spectral-theory/08-essential-spectrum/index.md
source_hash: "e48ee1bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$-2 \operatorname{sech}^2 x$ kuyusunda $-\frac{d^2}{dx^2} + V$'nin bir bağlı durumu vardır, daha derin olan $-6 \operatorname{sech}^2 x$ kuyusunda ise iki. $0$'ın yukarısında iki operatörün de spektrumu, sanki kuyular orada değilmiş gibi, serbest operatörün $[0, \infty)$ spektrumudur (@fig:essp-opening).

::: figure fig:essp-opening {fig=n12-essp-opening width=0.95}
(a) $-2 \operatorname{sech}^2 x$ kuyusu, $-1$ özdeğeri ve $\operatorname{sech} x$ özfonksiyonuyla. (b) $-6 \operatorname{sech}^2 x$ kuyusu, $-4$ ve $-1$ özdeğerleri ile $\operatorname{sech}^2 x$ ve $\operatorname{sech} x \tanh x$ özfonksiyonlarıyla. Her özfonksiyon, özdeğerinin yüksekliğinde çizilmiştir; $0$'ın yukarısındaki boyalı şerit $[0, \infty)$ spektrumudur.
:::

Bu bölüm, öz-eşlenik bir operatörün spektrumunu ayrık bir parça, yani sonlu katlı yalıtılmış özdeğerler, ile esas bir parçaya ayırır. Weyl teoremi gereğince esas parça göreli kompakt pertürbasyonlar altında değişmez. Demek ki azalan bir potansiyel $[0, \infty)$'u yerinden oynatmaz, büyüyen bir potansiyel yalnızca özdeğerler bırakır ve periyodik bir potansiyel bantlar verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir operatörün ayrık ve esas spektrumunu, spektral izdüşümlerinden ya da Weyl dizilerinden bulmak;
- Weyl teoremini ispatlamak ve onu, aralarında hidrojenin de bulunduğu, azalan potansiyelli $-\Delta + V$'ye uygulamak;
- hapsedici potansiyellerin kompakt rezolventler verdiğini ispatlamak ve esas spektrumu Fredholm operatörleriyle ilişkilendirmek;
- periyodik Jacobi operatörlerinin ve Kronig-Penney modelinin bantlarını ve büyük kutulardaki kuyuların özdeğerlerini hesaplamak.

## Ön koşullar

Bölüm 1-7'den: spektral teorem ve kompakt rezolventler (@thm:spub-spectral, @prop:spub-spectrum-support, @thm:spub-compact-resolvent), kapalı formlar (@thm:qfrm-representation, @lem:qfrm-compact-embedding) ve Kato ile Rellich'in teoremleri (@thm:krel-kato-rellich, @thm:krel-kato). N7'den: kompakt operatörler ve Fredholm operatörleri (@prop:fred-weak-to-norm, @def:fred-operator, @thm:fred-index-stable). N6 ve N8'den: Kolmogorov-Riesz teoremi, Plancherel teoremi ve Fourier serileri (@thm:lsp-kolmogorov-riesz, @thm:plch-plancherel, @thm:ltwo-riesz-fischer).

Bölüm 7'nin kabulleri geçerlidir: $\langle x, y \rangle$, $y$'ye göre doğrusaldır, $R(z) = (z - A)^{-1}$'dir, $E$ öz-eşlenik bir $A$'nın izdüşüm değerli ölçüsü, $\mu_x$ ise $x$'in spektral ölçüsüdür. $H^2(\mathbb{R}^n)$ üzerinde $H_0 = -\Delta$, $\hat u(\xi) = \int u(x) e^{-2\pi i x \xi} \, dx$ Fourier dönüşümünün $4\pi^2 |\xi|^2$ çarpanıdır.
