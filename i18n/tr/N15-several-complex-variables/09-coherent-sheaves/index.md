---
title: "Koherent demetler ve Oka teoremi"
source: content/N15-several-complex-variables/09-coherent-sheaves/index.md
source_hash: "1dd6a677"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}^2$ üzerinde $z$ ve $w$ fonksiyonlarını alın ve $az + bw = 0$ olan bütün $(a, b)$ holomorf fonksiyon ikililerini arayın. Bunlardan biri $(w, -z)$'dir ve öteki her ikili onun bir katıdır. Bu, $0$ yakınında geçerlidir; aynı ikiliyle, öteki her noktanın yakınında da geçerlidir. @fig:ochr-relations içinde, solda, ikili gerçek noktalarda bir ok olarak çizilmiştir.

::: figure fig:ochr-relations {fig=n15-ochr-relations width=1.0 panels=2}
Solda: $z$ ve $w$ fonksiyonlarının $(w, -z)$ bağıntısı, gerçek noktalarda. Sağda: $\mathbb{R}$ üzerinde, $x \le 0$ için $0$ olan pürüzsüz bir $\varphi$ fonksiyonu ve $\psi\varphi = 0$ olan bir $\psi$ fonksiyonu.
:::

Sağdaki fonksiyonlar $\mathbb{R}$ üzerinde pürüzsüz fonksiyonlardır. $\psi\varphi = 0$ olan bir $\psi$ fonksiyonu, $\varphi$'nin $0$ olmadığı yerde $0$ olmak zorundadır. $0$ yakınında böyle birçok $\psi$ vardır ve bunların hiçbir sonlu listesi ötekileri üretmez.

Bir noktadaki holomorf fonksiyonlar için cebir sonlu bir liste verir, çünkü $\mathcal{O}_n$ halkası Noether halkasıdır. Ama bir fonksiyon bir açık küme üzerinde tanımlıdır. $0$ noktasında işe yarayan liste, yakındaki her noktada da işe yarar mı? Oka bunun doğru olduğunu ispatladı. Bu ifade noktaları birbirine bağlar ve bölümün geri kalanı onu tekrar tekrar kullanır.

Üreteçler için ve bağıntılar için böyle sonlu listeleri olan bir demete koherent denir. Çekirdeklerin, bölüm demetlerinin ve sonlu dönüşümler altındaki direkt görüntülerin koherent kaldığını gösteririz. Analitik bir küme üzerinde sıfır olan fonksiyonlar hakkındaki Cartan teoremini ispatlarız. Onunla bir kümenin tekil noktalarını denklemlerle buluruz, karmaşık analitik uzayları tanımlarız ve bir lifin noktalarını katlılıklarıyla birlikte sayarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modül demetinin sonlu tipli olup olmadığına ve koherent olup olmadığına karar vermek;
- Oka koherentlik teoremini ispatlamak ve verilen fonksiyonların bağıntılarını bir komşuluğun bütün noktalarının yakınında bulmak;
- iki terimi koherent olan bir tam diziden bir demetin koherent olduğunu göstermek;
- koherent bir demetin desteğini ve yerel serbest olduğu noktaları bulmak;
- analitik bir kümenin ideal demetinin koherent olduğunu ispatlamak ve tekil noktaları denklemlerle betimlemek;
- sonlu bir dönüşüm altındaki direkt görüntüyü ve dönüşümün liflerinin sayılarını hesaplamak;
- filizlerden oluşan bir modülün bir serbest çözülümünü yazmak.

## Ön koşullar

Bölüm 1: @prop:hsev-equations, @thm:hsev-inverse, @thm:hsev-identity.

Bölüm 7: @lem:wprp-regular, @lem:wprp-good, @thm:wprp-preparation, @thm:wprp-division, @cor:wprp-polynomial-quotient, @thm:wprp-noetherian, @prop:wprp-free, @thm:wprp-puiseux.

Bölüm 8: @def:aset-analytic, @lem:aset-identity, @thm:aset-hypersurface, @ex:aset-umbrella, @thm:aset-parametrization, @thm:aset-nullstellensatz, @thm:aset-dimension, @cor:aset-dimension, @thm:aset-riemann, @def:aset-finite, @thm:aset-finite.

F6: @def:shv-sheaf, @def:shv-stalk, @thm:shv-abelian, @prop:shv-exponential, @def:shv-images. A4: @prop:noeth-pid, @prop:noeth-fg-module, @thm:snf-smith. A6: @thm:jrad-nakayama, @cor:jrad-lift-generators. A7: @thm:acmp-krull-intersection.

A10: yalnızca @sec:ochr-syzygies kısmı için @thm:exto-tor-balance ve @thm:exto-koszul-regular, @sec:ochr-grauert kısmı için de @def:drvf-sheaf-cohomology. G4: bir örnek için @prop:tgt-hadamard.

Bu bölümde $n \ge 0$'dır ve $\Omega$, $\mathbb{C}^n$'de bir açık kümedir. $n$ boyutlu bir *karmaşık manifold*, haritaları $\mathbb{C}^n$'nin açık kümelerine giden ve geçiş dönüşümleri biholomorf olan bir Hausdorff uzayıdır. Üzerindeki holomorf fonksiyonlar, analitik kümeler ve filizler haritalarla tanımlanır. Bütün sorularımız yereldir, dolayısıyla $X$'i $\mathbb{C}^n$'de bir açık küme olarak okuyabilirsiniz. $X$ üzerindeki holomorf fonksiyonların demeti için $\mathcal{O}$ ya da $\mathcal{O}_X$ yazarız. Bunun $\mathcal{O}_{X, x}$ sapı $\mathcal{O}_n$'ye izomorftur ve maksimal ideali $\mathfrak{m}_x$'tir. “$x$ yakınında”, “$x$'in bir açık komşuluğu üzerinde” demektir.

Programlar `examples/N15/syzygies/` içindedir.
