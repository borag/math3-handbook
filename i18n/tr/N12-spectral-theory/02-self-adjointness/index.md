---
title: "Eşlenikler, öz-eşleniklik ve eksiklik indeksleri"
source: content/N12-spectral-theory/02-self-adjointness/index.md
source_hash: "e8a66132"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuantum mekaniğinde $[0, 1]$ aralığındaki bir parçacığın momentumu, $L^2(0, 1)$ üzerindeki $-i \frac{d}{dx}$ operatörüdür. Formül operatörü belirlemez: Bölüm 1, tanım kümesinin bir operatörün parçası olduğunu gösterdi. Her $\theta$ açısı için $u(1) = e^{i\theta} u(0)$ koşulu, üzerinde $-i \frac{d}{dx}$'in $k \in \mathbb{Z}$ olmak üzere $\theta + 2\pi k$ özdeğerlerinin ve özfonksiyonlardan oluşan ortonormal bir tabanının olduğu bir tanım kümesi verir (@fig:sadj-opening). Bu operatörlerin her biri momentum için iyi bir adaydır ve spektrumları farklıdır. Bu bölüm, neden bu kadar çok aday olduğunu ve $[0, \infty)$ yarı doğrusu üzerinde neden hiç aday yokken bütün doğru üzerinde neden yalnız bir aday olduğunu açıklar.

::: figure fig:sadj-opening {fig=n12-sadj-opening width=0.85}
$u(1) = e^{i\theta} u(0)$ koşuluyla $-i \frac{d}{dx}$'in $\theta + 2\pi k$ özdeğerleri; $k = -2, \dots, 1$'dir ve $\theta$, $[0, 2\pi]$'yi dolaşır. $\theta = 2\pi$'de özdeğerler kümesi yine $\theta = 0$'daki kümedir. Noktalar periyodik $\theta = 0$ durumunu ve antiperiyodik $\theta = \pi$ durumunu gösteriyor.
:::

Araç, tanım kümesi yoğun olan bir operatörün eşleniğidir. Bölüm 4'ün spektral teoremi yalnızca, tanım kümeleri de içinde olmak üzere, eşleniğine eşit olan operatörler için vardır. Simetrik bir operatörün bir ya da birçok öz-eşlenik genişlemesi olabilir ya da hiç olmayabilir. Von Neumann bunları eksiklik indeksleriyle saydı, Weyl ise bir yarı doğru üzerindeki Sturm-Liouville operatörleri için bir test buldu.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formül ve bir tanım kümesiyle verilen bir operatörün eşleniğini hesaplamak ve grafiğini kullanarak operatörün kapatılabilir olup olmadığına karar vermek;
- simetrik bir operatörün öz-eşlenik ya da esasen öz-eşlenik olup olmadığına $A \pm i$'nin görüntüleriyle karar vermek;
- çarpma operatörleri, bütün uzay üzerindeki $-i \frac{d}{dx}$ ve $-\Delta$ ve salınıcı için öz-eşlenikliği ispatlamak;
- bir diferansiyel operatörün eksiklik indekslerini, $A^* u = \pm i u$'nun karesi integrallenebilir çözümlerinden bulmak;
- bütün öz-eşlenik genişlemeleri von Neumann teoremiyle, sınır koşulları olarak betimlemek;
- bir yarı doğru üzerindeki $-\frac{d^2}{dx^2} + q$'nun sonsuzda bir koşula ihtiyaç duyup duymadığına Weyl alternatifiyle karar vermek.

## Ön koşullar

- Bölüm 1: tanım kümesi olan operatörler (@def:ubd-operator), kapanışlar ve öz tanım kümeleri (@def:ubd-closable, @def:ubd-closure, @prop:ubd-closable-criterion, @def:ubd-core, @prop:ubd-laplacian-core), spektrumlar (@def:ubd-spectrum) ve çarpma operatörleri (@prop:ubd-multiplication-dense, @thm:ubd-multiplication-spectrum).
- N7: kapalı operatörler (@def:omap-closed-operator), @thm:omap-hellinger-toeplitz, @thm:hilb-riesz-frechet, sınırlı eşlenikler (@def:sptr-hilbert-adjoint, @prop:sptr-kernel-range) ve @thm:hilb-decomposition gereğince, $M^{\perp\perp}$'in $M$ alt uzayının kapanışı olması.
- N8: @thm:plch-plancherel, Sobolev uzayları (@def:tdis-sobolev, @prop:tdis-sobolev-integer), @prop:fpde-laplacian-multiplier, @prop:uncp-oscillator ve @thm:plch-hermite-basis.
- N3: Kısım 2.8'de Picard ve Lindelöf teoremi (@thm:cmap-picard-lindelof).

$\mathcal{H}$ Hilbert uzayı karmaşıktır ve $\langle x, y \rangle$ iç çarpımı, N7'deki gibi, $y$'ye göre doğrusal, $x$'e göre eşlenik doğrusaldır. $L^2$ üzerinde $\langle f, g \rangle = \int \overline{f} g$'dir. Bir $A$ operatörünün tanım kümesi $D(A)$, görüntüsü $\operatorname{ran} A$, çekirdeği $\ker A$'dır. $B$, $A$'nın bir genişlemesiyse $A \subset B$ yazarız; kapanış için $\bar A$ yazarız. Kapalı bir $A$ ve $z \in \rho(A)$ için $R(z) = (z - A)^{-1}$'dir. Fourier dönüşümü $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$'tir. Bölüm 1'deki gibi, sınırlı bir aralık için $H^1(a, b)$, $v \in L^2(a, b)$ olmak üzere $u(x) = c + \int_a^x v$ fonksiyonlarının uzayıdır ve $u' = v$'dir; $H^2(a, b)$ ise $u' \in H^1(a, b)$ olan $u \in H^1(a, b)$ fonksiyonlarının uzayıdır.
