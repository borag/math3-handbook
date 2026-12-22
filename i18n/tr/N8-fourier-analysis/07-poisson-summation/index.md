---
title: "Poisson toplama formülü ve teta fonksiyonları"
source: content/N8-fourier-analysis/07-poisson-summation/index.md
source_hash: "b9b60b7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sum_{n \in \mathbb{Z}} \frac{1}{1 + n^2}$ ne kadar büyüktür? Terimler yavaş küçülür. $|n| \le 1000$ üzerinden toplam $3.1513491$'dir ve dışarıda kalan kısım hâlâ yaklaşık $0.002$'dir. Şimdi başka bir toplam, $\sum_{k \in \mathbb{Z}} \pi e^{-2\pi |k|}$ toplamını alın. $|k| \le 1$ olan terimleri $3.1533261$, $|k| \le 3$ olanlar ise $10^{-10}$'dan küçük bir hatayla $3.1533481$ verir. @fig:psum-opening içinde çizilen iki serinin toplamı aynıdır.

::: figure fig:psum-opening {fig=n8-psum-opening width=0.95}
Toplamı $\pi \coth \pi = 3.1533481$ olan iki seri. (a) $|n| \le 10$ için $\frac{1}{1 + n^2}$ terimleri; $\frac{1}{n^2}$ gibi küçülürler. (b) $|k| \le 3$ için $\pi e^{-2\pi |k|}$ terimleri: ortadaki $\pi$'dir, sonraki ikisinin her biri $0.00587$'dir, öbürleri görülemez.
:::

Sağdaki terimler, $\frac{1}{1 + x^2}$'nin Fourier dönüşümünün tam sayılardaki değerleridir. Dönüşümüyle birlikte iyi azalan her fonksiyon için, fonksiyonun tam sayılar üzerinden toplamı, dönüşümün tam sayılar üzerinden toplamına eşittir. İspat bu kitabın iki yarısını birleştirir. Doğru üzerindeki bir fonksiyonu çemberin çevresine sarar ve sonucu bir Fourier serisine açar.

Formül, çember üzerinde ısı çekirdeğini Gauss fonksiyonlarının toplamı olarak verir ve teta fonksiyonunun yasasını ispatlar. Zeta fonksiyonunun fonksiyonel denklemi ve bir Gauss toplamının değeri bu yasadan çıkar. Formül, bir sesin neden bir sayı listesi olarak saklanabildiğini de açıklar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- integrallenebilir bir fonksiyonu çemberin çevresine sarmak ve sonucun Fourier katsayılarını Fourier dönüşümünden bulmak;
- Poisson toplama formülünü $\mathbb{R}$ üzerinde ve $\mathbb{R}^n$'deki bir kafes için ifade edip ispatlamak ve formülün geçerli olmadığı bir fonksiyon vermek;
- yavaş yakınsayan bir toplamı hızlı yakınsayan bir toplamdan hesaplamak ve yamuk kuralının bir Gauss fonksiyonu için neden bu kadar doğru olduğunu açıklamak;
- teta fonksiyonunun dönüşüm yasasını ispatlamak ve her $t > 0$ için $\vartheta(t)$'yi en çok yedi terimle tam duyarlıkta hesaplamak;
- herhangi bir pozitif tam sayı modülünde karesel Gauss toplamını hesaplamak;
- örnekleme teoremini ispatlamak, bir sinyalin Nyquist hızını bulmak ve kesilmiş bir toplamın hatası ile fazla düşük bir hızın hatasını sınırlamak.

## Ön koşullar

Bölüm 1'den Fourier katsayıları (@def:fser-fourier-coefficient), teklik (@thm:fser-uniqueness) ve toplanabilir katsayılar üzerine teorem (@thm:fser-absolute-convergence) gerekir. Bölüm 3 ve 4'ten Parseval özdeşliği (@thm:ltwo-parseval-fejer) ve ısı çekirdeği (@def:fwrk-heat-kernel) gerekir. Bölüm 5'ten @ex:ftr-four örneğindeki dönüşümler, @prop:ftr-rules önermesindeki kurallar, Gauss fonksiyonu (@thm:ftr-gaussian), Schwartz uzayı (@def:ftr-schwartz) ve ters çevirme (@thm:ftr-inversion) gerekir. Kısım 7.6, $L^2(\mathbb{R})$ üzerindeki dönüşümü de kullanır (@def:plch-transform-l2, @thm:plch-plancherel). N5'ten özdeşlik teoremi (@thm:cif-identity) ve teta fonksiyonu (@def:gz-theta) gerekir.
