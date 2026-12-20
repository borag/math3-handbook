---
title: Normlar ve koşullanma
source: content/C3-numerical-linear-algebra/01-norms-conditioning/index.md
source_hash: "61908e68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(1, 1)$ ve $(1, 1 + 10^{-10})$ satırlarından oluşan matrisi alın. İki satırı neredeyse paraleldir, bu yüzden $Ax = b$ sisteminin iki denklemi küçük bir açıyla kesişen iki doğruyu gösterir. $b = (2, 2 + 10^{-10})$ için çözüm $x = (1, 1)$'dir. $b$'nin ikinci elemanını $10^{-10}$ kadar değiştirip $2 + 2 \cdot 10^{-10}$ yapın: çözüm $(0, 2)$ olur. Verinin on birinci basamağındaki bir değişiklik, cevabın ilk basamağını değiştirdi. @fig:cond-opening aynı etkiyi daha büyük bir açıyla gösteriyor, böylece göz bunu görebilir.

::: figure fig:cond-opening {fig=c3-cond-opening width=0.8}
$x_1 + x_2 = 2$ ve $x_1 + 1.2 x_2 = 2.2$ doğruları $(1, 1)$ noktasında kesişir. İkinci doğrunun sağ tarafı $2.2$'den $2.4$'e değişince (kesikli çizgi) kesişim noktası $(0, 2)$'ye kayar. Burada $\delta = 0.2$ ve $\kappa_\infty(A) = (2 + \delta)^2/\delta = 24.2$'dir. $\delta = 10^{-10}$ olsaydı doğrular resimde birbirinden ayırt edilemezdi ve $\kappa_\infty(A) \approx 4 \cdot 10^{10}$ olurdu.
:::

Burada suçlanacak bir algoritma yoktur. Problemin kendisi verisindeki değişiklikleri büyütür ve koşul sayısı $\kappa(A) = \lVert A \rVert \, \lVert A^{-1} \rVert$ bunun ne kadar büyüttüğünü ölçer. Bu bölüm bu ölçüyü kesinleştirir. A1 ve A2'de kullanılandan daha çeşitli vektör ve matris normlarına ihtiyaç duyar, bu yüzden onlarla başlar. Sonra doğrusal cebirin temel problemlerinin koşul sayılarını bulur. $1/\kappa(A)$ sayısının, $A$'dan en yakın tekil matrise olan bağıl uzaklık olduğunu ispatlar. Sonra değişiklikleri eleman eleman ölçer. Bu, Skeel koşul sayısına ve satırların ölçeklenmesine götürür. Son kısım, iki ünlü matris ailesinin koşul sayılarını çizer.

Programlar `examples/C3/mat/` ve `examples/C3/norms/` içindedir. Her resim, sayılarını kontrol eden ve `figs/C3/` içinde bulunan bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir vektörün $p$-normlarını hesaplamak, Hölder eşitsizliğini ispatlamak ve bir normun dualini bulmak;
- bir normun ne zaman mutlak ya da monoton olduğunu söylemek ve bu iki özelliğin aynı olduğunu ispatlamak;
- bir matrisin 1, 2, $\infty$ ve Frobenius normlarını hesaplamak ve birini diğerleriyle sınırlamak;
- üniter değişmez normları tanımlamak, Schatten ve Ky Fan normlarını tekil değerlerden hesaplamak;
- $x \mapsto Ax$, $b \mapsto A^{-1} b$ ve $A \mapsto A^{-1}$ için koşul sayılarını bulmak;
- $A$ ve $b$ içindeki değişikliklerle $Ax = b$ için pertürbasyon teoremini ispatlamak ve sınırın keskin olduğunu göstermek;
- $1/\kappa(A)$ sayısının $A$'dan tekil matrislere olan bağıl uzaklık olduğunu ispatlamak;
- Skeel koşul sayısını hesaplamak ve satırların ölçeklenmesini kullanarak $\kappa_\infty$'u küçültmek;
- Hilbert ve Vandermonde matrislerinin neden kötü koşullu olduğunu ve bunun ne kadar hızlı gerçekleştiğini açıklamak.

## Ön koşullar

N2'den $\mathbb{R}^n$ üzerindeki [[norm|norm]] (@def:rn-norm), [[max-norm|maksimum normu]] ve [[one-norm|1-normu]] (@def:max-norm), [[equivalent-norms|denk normlar]] (@def:equivalent-norms) ve [[operator-norm|operatör normu]] (@def:operator-norm) bilgisine ihtiyacınız var. A1'den [[singular-value|tekil değerler]] (@def:singular-value), tekil değer ayrışımı (@thm:svd) ve birim kürenin görüntüsü (@prop:ellipse) gerekir. Ayrıca [[spectral-norm|spektral norm]] ve [[frobenius-norm|Frobenius normu]] (@thm:norm-sigma), [[condition-number|koşul sayısı]] (@def:condition-number) ve Eckart ile Young teoremi (@thm:eckart-young) gerekir. A2'den operatör normları ve formülleri (@def:man-operator-norm, @prop:man-norm-formulas), [[spectral-radius|spektral yarıçap]] (@prop:man-rho-norm), tersinir bir matrisin yakınındaki matrislere dair lemma (@lem:man-near-invertible) ve pertürbasyon teoremi (@thm:man-perturbation) gerekir. C1'den [[relative-condition-number|bağıl koşul sayısı]] (@def:flp-condition-number), [[unit-roundoff|birim yuvarlama]] $u$, [[hilbert-matrix|Hilbert matrisi]] (@def:bap-hilbert), [[vandermonde-matrix|Vandermonde matrisi]] ve [[chebyshev-points|Chebyshev noktaları]] gerekir.
