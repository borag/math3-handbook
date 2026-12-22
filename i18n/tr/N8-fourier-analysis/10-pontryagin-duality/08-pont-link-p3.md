---
title: "Olasılıkta Bochner teoremi"
source: content/N8-fourier-analysis/10-pontryagin-duality/08-pont-link-p3.md
source_hash: "d32f4875"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 10.5'i P3'ün karakteristik fonksiyonlarıyla karşılaştırırız.

## Pozitif tanımlı fonksiyonlar ve dağılımlar {#sec:pont-p3-link link=P3}

P3, bir $X$ rastgele değişkeninin $\mu$ dağılımını onun $g(t) = \int e^{itx} \, d\mu(x)$ karakteristik fonksiyonuyla (@def:chf-characteristic) inceler. Bizim terimlerimizle $\mu$, karakterleri $e^{itx}$ olarak yazılan $\mathbb{R}$'nin duali üzerinde bir olasılık ölçüsüdür. $\nu$, $\frac{X}{2\pi}$'nin dağılımı ise $g(t) = \int e^{2\pi i t \xi} \, d\nu(\xi)$ olur. @prop:pont-positive-measure gereğince $g$ sürekli ve pozitif tanımlıdır ve $g(0) = 1$'dir; P3 bu olguyu aynı yolla ispatlar.

P3 karşıtı da ifade eder (@prop:chf-bochner). Bu, $n = 1$ ve $\varphi(0) = 1$ için @thm:pont-bochner teoremidir, dolayısıyla Kısım 10.5'in ispatı onu tamamlar.

@prop:chf-polya önermesindeki $\max(0, 1 - |t|)$ üçgeni, @ex:pont-positive örneğinin çadırıdır. Ölçüsünün $\xi$'ye göre yoğunluğu $\big( \frac{\sin \pi\xi}{\pi\xi} \big)^2$'dir ve $x = 2\pi \xi$ ile bu, P3'ün $\frac{1 - \cos x}{\pi x^2}$ yoğunluğuna dönüşür. Bir $\rho$ olasılık ölçüsüyle $s > 0$ üzerinden alınan bir $\int \max\big( 0, 1 - \frac{|t|}{s} \big) \, d\rho(s)$ karışımı yine pozitif tanımlı ve süreklidir, dolayısıyla bir karakteristik fonksiyondur. Örneğin $\int_0^\infty \max\big( 0, 1 - \frac{|t|}{s} \big) \, s e^{-s} \, ds = e^{-|t|}$ eşitliği, $e^{-|t|}$'nin pozitif tanımlı olduğunu yeniden verir. Dağılımı Cauchy dağılımıdır.

::: check chk:pont-link-p3
1. $\mathbb{R}$ üzerindeki hangi sonlu ölçü $\cos t$'yi $\int e^{itx} \, d\mu(x)$ biçiminde temsil eder ve rastgele değişken nedir?
2. $\max(0, 1 - t^2)$ neden bir dağılımın karakteristik fonksiyonu değildir? $0, \frac12, 1$ noktalarını kullanın.
3. Yukarıdaki $e^{-|t|}$ formülünü doğrulayın.
:::
