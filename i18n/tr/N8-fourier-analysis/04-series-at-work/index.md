---
title: "Fourier serileri iş başında: izoperimetrik eşitsizlik, Weyl eşit dağılımı ve çember üzerinde ısı denklemi"
source: content/N8-fourier-analysis/04-series-at-work/index.md
source_hash: "7f0e8ae6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu $2\pi$ olan kapalı bir ip alın ve onu bir masanın üzerine çember, elips ya da kare biçiminde yerleştirin (@fig:fwrk-opening). En büyük alanı çember çevreler. Uzunluğu verilmiş bütün kapalı eğriler arasında bu her zaman böyledir ve bu bölüm bunu Fourier serileriyle, Hurwitz'in 1902 tarihli akıl yürütmesiyle ispatlar.

::: figure fig:fwrk-opening {fig=n8-fwrk-opening width=0.95}
Uzunluğu $2\pi$ olan üç kapalı eğri: yarıçapı $1$ olan bir çember, yarı eksenleri $1.29705$ ve $0.64852$ olan bir elips ve kenarı $\pi/2$ olan bir kare. Alanları $3.14159$, $2.64260$ ve $2.46740$, $4\pi A/L^2$ oranları ise $1$, $0.84117$ ve $0.78540$'tır.
:::

Aynı araçlar, $\sqrt2, 2\sqrt2, 3\sqrt2, \dots$ sayılarının kesir kısımlarının $[0, 1)$'i nasıl doldurduğunu ve ısının bir halkada nasıl yayıldığını da söyler. Her seferinde fonksiyonlar üzerine bir problem, katsayılar üzerine daha kolay bir probleme dönüşür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ortalaması $0$ olan fonksiyonlar için $\lVert f \rVert_2 \le \lVert f' \rVert_2$ Wirtinger eşitsizliğini ispatlamak ve eşitlik durumlarını bulmak;
- $C^1$ sınıfından eğriler için $4\pi A \le L^2$ izoperimetrik eşitsizliğini Fourier serileriyle ispatlamak;
- bir dizinin $1$ modülünde düzgün dağılımlı olup olmadığına Weyl ölçütüyle karar vermek ve ölçütü $n\alpha$'ya ve $2^n$'nin ilk basamaklarına uygulamak;
- çember üzerinde ısı denklemini Fourier serileriyle çözmek ve çözümün başlangıç sıcaklığına yakınsadığını ispatlamak;
- çember üzerinde ısı çekirdeğini bir iyi çekirdek olarak kullanmak ve maksimum ilkesini ispatlamak;
- bir türevin yokluğunu, de la Vallée Poussin çekirdeğiyle, katsayı bloklarından okumak.

## Ön koşullar

Bölüm 1'den $\hat f(n)$ katsayıları, $\widehat{f'}(n) = in \hat f(n)$ kuralı (@prop:fser-derivative) ve çember üzerinde evrişim (@def:fser-convolution, @thm:fser-convolution) gerekir. Bölüm 2'den iyi çekirdekler (@def:fejr-good-kernel, @thm:fejr-good-kernel), Fejér çekirdeği (@prop:fejr-fejer-formula) ve Fejér teoremi (@thm:fejr-fejer) gerekir. N7'den ya da Bölüm 3'ten Parseval özdeşliği (@thm:hilb-parseval, @thm:ltwo-parseval-fejer), N7'den trigonometrik sistemin tamlığı (@thm:hilb-trig-complete) gerekir. Kısım 4.3, N2'deki Green teoremini kullanır (@prop:area-line-integral). Kısım 4.7, N3'teki Weierstrass fonksiyonunu kullanır (@def:baire-weierstrass-function).

Bölüm 1 ve 2'deki gibi, $\mathbb{T}$ çemberi üzerindeki bir fonksiyonun periyodu $2\pi$'dir ve $\lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |f|^2 \, d\theta$'dır. Parseval özdeşliği, $f \in L^2(\mathbb{T})$ için $\lVert f \rVert_2^2 = \sum_n |\hat f(n)|^2$ der.
