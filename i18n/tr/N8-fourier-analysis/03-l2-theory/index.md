---
title: "$L^2$ teorisi ve Parseval özdeşliği"
source: content/N8-fourier-analysis/03-l2-theory/index.md
source_hash: "6a6cd35b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir dalganın enerjisi harmonikleri arasında nasıl paylaşılır? $|\theta|$ üçgen dalgasının enerjisi $\frac{1}{2\pi} \int_{-\pi}^{\pi} \theta^2 \, d\theta = \frac{\pi^2}{3}$'tür. Bunun $\frac{\pi^2}{4}$'ünü dalganın ortalaması olan $\frac{\pi}{2}$, geri kalanın çoğunu $e^{\pm i\theta}$ harmonikleri taşır; daha yüksek harmonikler giderek daha azını taşır. @fig:ltwo-opening içindeki resim payların toplamının enerjinin tamamı olduğunu gösteriyor.

::: figure fig:ltwo-opening {fig=n8-ltwo-opening width=0.95}
(a) $|n| \le 7$ için üçgen dalganın $|\hat f(n)|^2$ enerjileri. $0$'daki çubuk $\frac{\pi^2}{4} \approx 2.4674$, $\pm 1$'deki çubuklar $\frac{4}{\pi^2} \approx 0.4053$'tür ve öbür çift sayılardaki çubuklar $0$'dır. (b) $N = 0, \dots, 9$ için $S_N f$'nin $\sum_{|n| \le N} |\hat f(n)|^2$ enerjisi ve $f$'nin $\frac{\pi^2}{3} \approx 3.2899$ enerjisi (kesikli çizgi).
:::

Enerjilerin böyle toplanması, N7'nin her tam ortonormal sistem için ispatladığı Parseval özdeşliğidir. Bu bölüm onu Fejér teoreminden yeniden ispatlar. Sonra $L^2(\mathbb{T})$'yi karesi toplanabilir dizilerin uzayıyla özdeşleştirir, pürüzsüzlüğü ve mutlak yakınsaklığı katsayılardan okur, katsayıları ölçülere genişletir ve $\sum 1/n^{2k}$ serilerinin toplamını bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- trigonometrik sistemin tamlığını ve Parseval özdeşliğini Fejér ortalamalarından ispatlamak ve bunları serilerin toplamını bulmak için kullanmak;
- çember için Riesz-Fischer teoremini ispatlamak ve $L^2(\mathbb{T})$'nin bir fonksiyonu ile onun katsayı dizisi arasında geçiş yapmak;
- bir fonksiyonun hangi $s$ değerleri için $H^s(\mathbb{T})$ Sobolev uzayında olduğuna karar vermek ve $s > \frac12$ iken serisinin mutlak yakınsadığını ispatlamak;
- üssü $\alpha > \frac12$ olan Hölder sürekli fonksiyonlar için mutlak yakınsaklık üzerine Bernstein teoremini ispatlamak;
- bir ölçünün Fourier-Stieltjes katsayılarını hesaplamak ve pozitif tanımlı diziler üzerine Herglotz teoremini ispatlamak;
- $\zeta(2k)$'yi Bernoulli polinomlarının Fourier serilerinden hesaplamak.

## Ön koşullar

Bölüm 1 ve 2'den $\hat f(n)$ katsayıları, $S_N f$ kısmi toplamları ve türev kuralı (@def:fser-fourier-coefficient, @def:fser-partial-sum, @prop:fser-derivative) ile Fejér ortalamaları ve Fejér teoremi (@def:fejr-cesaro-mean, @thm:fejr-fejer) gerekir. N6'dan $L^2$'nin tamlığı (@thm:lsp-riesz-fischer), mutlak sürekli fonksiyonlar (@thm:ldiff-ftc) ve Riesz temsil teoremi (@thm:rmk-riesz) gerekir. N7'den Bessel eşitsizliği ve Parseval özdeşliği (@prop:hilb-bessel, @thm:hilb-parseval) gerekir. Kısım 3.7, $\zeta$'nın N5'teki değerlerini kullanır (@eq:gz-zeta-even).
