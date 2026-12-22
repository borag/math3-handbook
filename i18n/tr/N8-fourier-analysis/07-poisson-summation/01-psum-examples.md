---
title: "Bir integralle bir toplam"
source: content/N8-fourier-analysis/07-poisson-summation/01-psum-examples.md
source_hash: "83e12c01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dönüşümü bilinen bir fonksiyonla başlayın. @ex:ftr-four gereğince $\frac{1}{\pi(1 + x^2)}$ Cauchy yoğunluğunun dönüşümü $e^{-2\pi|\xi|}$'dir. Demek ki $f(x) = \frac{1}{1 + x^2}$'nin dönüşümü $\hat f(\xi) = \pi e^{-2\pi|\xi|}$'dir. $f$'nin ve $\hat f$'nin tam sayılar üzerinden toplamlarını karşılaştırın.

| $N$ | $\sum_{\lvert n \rvert \le N} f(n)$ | $K$ | $\sum_{\lvert k \rvert \le K} \hat f(k)$ |
| --- | --- | --- | --- |
| 10 | 2.9635856 | 0 | 3.1415927 |
| 100 | 3.1334484 | 1 | 3.1533261 |
| 1000 | 3.1513491 | 2 | 3.1533481 |

Sol sütun, $\frac2N$'ye yakın bir hatayla, ağır ağır yükselir. Sağ sütun bir geometrik seridir ve toplamı şudur:
$$ \pi \Big( 1 + 2 \sum_{k=1}^{\infty} e^{-2\pi k} \Big) = \pi \, \frac{1 + e^{-2\pi}}{1 - e^{-2\pi}} = \pi \coth \pi = 3.1533481 . $$
Kısım 7.3, sol sütunun aynı sayıya yakınsadığını ispatlar.

İkinci örnek $f(x) = e^{-x^2}$ Gauss fonksiyonudur. Bu, $\delta = \frac1\pi$ ile $e^{-\pi \delta x^2}$'dir, dolayısıyla @thm:ftr-gaussian $\hat f(\xi) = \sqrt\pi \, e^{-\pi^2 \xi^2}$ verir. İki toplam şunlardır:
$$ \sum_{n \in \mathbb{Z}} e^{-n^2} = 1.7726372, \qquad \sqrt\pi \sum_{k \in \mathbb{Z}} e^{-\pi^2 k^2} = \sqrt\pi \, \big( 1 + 2 e^{-\pi^2} + \cdots \big) = 1.7726372 . $$
Sağdaki $k = 0$ terimi $\sqrt\pi = 1.7724539$'dur. Bu terim daha şimdiden $9000$'de bir duyarlıkla doğrudur, çünkü iki $k = \pm 1$ terimi $2 e^{-\pi^2} = 0.000103$ bağıl miktarını ekler, öbürleri ise $10^{-16}$'dan azını ekler.

## İki toplam neden aynı olabilir?

Sağdaki $k = 0$ terimi $\hat f(0) = \int_{-\infty}^{\infty} f(x) \, dx$'tir. Soldaki $\sum_n f(n)$, genişlikleri $1$, yükseklikleri $f(n)$ olan dikdörtgenlerin alanlarının toplamı, yani aynı integral için adımı $1$ olan bir Riemann toplamıdır. Demek ki $k \ne 0$ olan terimler Riemann toplamının hatasıdır.

$k \ne 0$ olan bir terim $\hat f(k) = \int f(x) e^{-2\pi i k x} \, dx$'tir; bu, $f$'nin, iki tam sayı arasında tam sayıda periyotla salınan kısmıdır. $n \in \mathbb{Z}$ noktaları bu salınımı göremez, çünkü her $n$ için $e^{-2\pi i k n} = 1$'dir. Onlara göre $k$ frekanslı dalga $1$ sabiti gibi görünür.

Kısım 7.2, $f$'den $1$ periyotlu $\sum_n f(x + n)$ fonksiyonunu kurar, Kısım 7.3 onun Fourier serisini $x = 0$'da hesaplar. Kısım 7.4 ve 7.5, formülü Gauss fonksiyonlarına uygular: teta fonksiyonu, zeta fonksiyonu ve Gauss toplamları. Kısım 7.6, $f$ ile $\hat f$'nin rollerini birbiriyle değiştirir ve örnekleme teoremini ispatlar. Kısım 7.7, formülün ayrık biçimine bakar.

::: check chk:psum-examples
1. $f(x) = e^{-2\pi|x|}$ için $\hat f$'yi bulun ve eşit olması gereken iki toplamı yazın.
2. $f(x) = e^{-\pi x^2}$ için iki toplam aynı seridir. Onu altı ondalık basamağa kadar hesaplayın.
3. $f$, $(-\frac12, \frac12)$'nin gösterge fonksiyonu olsun. $\sum_n f(n)$ ve $\sum_k \hat f(k)$ toplamlarını hesaplayın.
:::
