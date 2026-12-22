---
title: "Periyodik fonksiyonların Fourier serileri"
source: content/N8-fourier-analysis/01-fourier-series/index.md
source_hash: "4af799db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıçraması olan bir fonksiyon, sinüslerin bir toplamı olabilir mi? Kare dalga $(-\pi, 0)$ üzerinde $-1$, $(0, \pi)$ üzerinde $1$'dir ve $2\pi$ periyoduyla tekrarlanır. Her sinüs pürüzsüzdür, yine de
$$ S_N(\theta) = \frac{4}{\pi} \Big( \sin \theta + \frac{\sin 3\theta}{3} + \dots + \frac{\sin N\theta}{N} \Big) \qquad (N \text{ tek}) $$
toplamları, @fig:fser-opening içindeki resmin gösterdiği gibi, $N$ büyüdükçe basamaklara yaklaşır.

::: figure fig:fser-opening {fig=n8-fser-opening width=0.95}
Solda: $[-\pi, \pi]$ üzerinde kare dalga (siyah) ve Fourier serisinin $S_1$, $S_3$ ve $S_5$ kısmi toplamları. Her toplam, $\theta = 0$ sıçramasında $0$'dır. Sağda: $(-\pi, \pi)$ üzerinde $\theta$ testere dişi ve serisinin $\pm \pi$ noktalarında $0$'a geri düşen $S_5$ kısmi toplamı.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kare dalganın, üçgen dalganın, testere dişinin ve Poisson çekirdeğinin Fourier katsayılarını hesaplamak ve öteleme, modülasyon, eşlenik alma ve yansıma kurallarını kullanmak;
- bir fonksiyonun pürüzsüzlüğünü katsayılarının azalmasından okumak ve sınırlı değişimli bir fonksiyonun katsayılarını sınırlamak;
- Riemann-Lebesgue lemmasını yoğunlukla ispatlamak ve onu, integrallenebilir bir fonksiyonun katsayılarının $0$'a yakınsadığını göstermek için kullanmak;
- çember üzerindeki fonksiyonların evrişimini almak ve bir evrişimin katsayıları için çarpım kuralını kullanmak;
- katsayıların integrallenebilir bir fonksiyonu belirlediğini ve toplanabilir katsayıların düzgün yakınsak bir seri verdiğini ispatlamak;
- tek sayı olan $k$'ler üzerinden $\sum 1/k^2$ ve $\sum \cos(k x)/k^2$ gibi serilerin toplamını basit fonksiyonların serilerinden bulmak.

## Ön koşullar

A1'den bir fonksiyonun bir ortonormal sisteme göre Fourier katsayılarını, A2'den ayrık Fourier dönüşümünü (@alg:cip-dft) bilmeniz gerekir. N1'den kısmi integrasyonu (@thm:integration-by-parts) ve M-testini (@thm:weierstrass-m-test) bilmeniz gerekir. N3'ten düzgün yakınsaklığı (@thm:nsp-uniform-limit), Weierstrass teoreminin trigonometrik biçimini (@cor:sw-trigonometric) ve sınırlı değişimli fonksiyonları (@def:bv-bounded-variation, @thm:bv-jordan) bilmeniz gerekir. N6'dan $L^p$ uzaylarını ve basamak fonksiyonlarının yoğunluğunu (@thm:lsp-dense), ötelemenin sürekliliğini (@prop:lsp-translation), $\mathbb{R}^n$ üzerinde evrişimi (@def:fub-convolution) ve Tonelli teoremini (@thm:fub-tonelli) bilmeniz gerekir. N7'den Bessel eşitsizliğini ve Parseval özdeşliğini (@prop:hilb-bessel, @thm:hilb-parseval) ve trigonometrik sistemin tamlığını (@thm:hilb-trig-complete) bilmeniz gerekir.

Bu ciltte çember üzerindeki bir fonksiyon, $\theta$'nın $2\pi$ periyotlu bir fonksiyonudur ve katsayılarda $\frac{1}{2\pi}$ çarpanı bulunur:
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta . $$
Bölüm 5, $\mathbb{R}^n$ üzerinde öteki yaygın normalleştirmeyi, yani $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$ biçimini kullanır ve onu buradakiyle ilişkilendirir.
