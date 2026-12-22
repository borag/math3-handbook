---
title: "Yakınsaklık ve toplanabilirlik: Dirichlet ve Fejér çekirdekleri"
source: content/N8-fourier-analysis/02-convergence-summability/index.md
source_hash: "b8eae8dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kare dalga $(0, \pi)$ üzerinde $1$, $(-\pi, 0)$ üzerinde $-1$'dir. Fourier serisi $\frac{4}{\pi} \big( \sin\theta + \frac13 \sin 3\theta + \frac15 \sin 5\theta + \cdots \big)$'dır. $\theta = 0$'da her terim $0$'dır, dolayısıyla seri, sıçramanın iki yanının ortalaması olan $0$'ı verir. @fig:fejr-opening içindeki resim, $S_9$'un yerleşmeden önce $1$'i geçip $1.18233$'e çıktığını gösteriyor. Daha çok terim eklemek bu tepeyi sıçramaya doğru kaydırır, ama alçaltmaz.

::: figure fig:fejr-opening {fig=n8-fejr-opening width=0.95}
$[-\pi, \pi]$ üzerinde kare dalga ve $S_9$ kısmi toplamı. Sıçramada kısmi toplam, $0$ ortalama değerini alır. En büyük değeri, $\theta = \pi/10$'da, dalganın $1$ düzeyinin üstünde olan $1.18233$'tür.
:::

Bölüm 1, $S_N f$ kısmi toplamını $f$ ile $D_N$ Dirichlet çekirdeğinin evrişimi olarak yazdı. Bu çekirdeğin ortalaması $1$'dir, ama işaret değiştirir ve mutlak değerinin ortalaması $\log N$ gibi büyür. Bu yüzden bazı sürekli fonksiyonların kısmi toplamları ıraksar. Kısmi toplamların ortalamaları bunun yerine pozitif olan Fejér çekirdeğini kullanır. Bu ortalamalar her sürekli fonksiyon için yakınsar ve aşma yapmaz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $S_N f$'yi Dirichlet çekirdeğiyle yazmak ve bu çekirdeğin Lebesgue sabitlerini kestirmek;
- bir noktadaki yakınsaklığa yerelleştirme ilkesi, Dini testi ve Dirichlet-Jordan testi ile karar vermek;
- iyi bir çekirdeğin sürekli fonksiyonlar için düzgün yakınsaklık ve $L^p$'de yakınsaklık verdiğini ispatlamak;
- Fejér teoremini ispatlamak ve trigonometrik polinomların $C(\mathbb{T})$'de yoğun olduğunu çıkarmak;
- bir Fourier serisini Abel yöntemiyle toplamak ve bunu diskteki Dirichlet problemine bağlamak;
- Gibbs olayının aşmasını hesaplamak: $-1$'den $1$'e bir sıçrama için $\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$;
- Fourier serisi bir noktada ıraksayan sürekli bir fonksiyon kurmak.

## Ön koşullar

Bölüm 1'den $\hat f(n)$ Fourier katsayılarını, $S_N f$ kısmi toplamlarını, çember üzerinde evrişimi ve Riemann-Lebesgue lemmasını bilmeniz gerekir. N3'ten Kısım 9.6'daki Dirichlet çekirdeğini ve Lebesgue sabitlerini (@eq:baire-dirichlet-kernel, @prop:baire-lebesgue-constants), sınırlı değişimli fonksiyonları (@thm:bv-jordan) ve Weierstrass teoremini (@lem:sw-landau-kernel, @cor:sw-trigonometric) bilmeniz gerekir. N5'ten Poisson çekirdeğini ve diskteki Dirichlet problemini (@def:harm-poisson-kernel, @thm:harm-dirichlet-disc) bilmeniz gerekir. N6'dan $L^p$ uzaylarını, Lebesgue noktalarını ve maksimal eşitsizliği (@def:ldiff-lebesgue-point, @thm:ldiff-maximal-inequality) bilmeniz gerekir. Kısım 2.8, N7'deki Banach-Steinhaus teoremini (@thm:omap-banach-steinhaus) kullanır.

$\mathbb{T}$ çemberi üzerindeki fonksiyonlar, $\mathbb{R}$ üzerinde $2\pi$ periyotlu fonksiyonlardır. Çember üzerindeki integraller $[-\pi, \pi]$ üzerinden alınır ve $\lVert f \rVert_p$, $d\theta / 2\pi$ ölçüsüyle normdur. Skalerler karmaşıktır.
