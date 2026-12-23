---
title: "Hardy-Littlewood maksimal fonksiyonu"
source: content/N13-harmonic-analysis/01-maximal-function/index.md
source_hash: "05761cc0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f = 1_{[0, 1]}$ bloğunu ve doğrunun bir $x$ noktasını alın. $f$'nin ortalaması $x$ çevresindeki hangi aralıkta en büyüktür? $x = 2$ için aralık bloğa kadar geri uzanmalıdır ve merkezi $2$ olan en iyi aralık $(0, 4)$'tür. Ortalaması $\frac14$'tür. $x$ aralığın herhangi bir yerinde olabiliyorsa küçük bir $\varepsilon > 0$ ile $(0, 2 + \varepsilon)$ daha iyidir ve ortalaması $\frac12$'ye istediğimiz kadar yaklaşır. @fig:hmx-opening her $x$ için iki en büyük ortalamayı gösterir.

::: figure fig:hmx-opening {fig=n13-hmx-opening width=0.95}
Boyalı $f = 1_{[0, 1]}$ bloğu ve en büyük ortalamaları. Sol: $x$ merkezli aralıklar üzerinde. En büyük ortalamanın $\alpha = \frac14$'ün üstünde olduğu küme, uzunluğu $3$ olan $(-1, 2)$'dir. Sağ: $x$'i içeren bütün aralıklar üzerinde. Küme, uzunluğu $7$ olan $(-3, 4)$'tür.
:::

N6, yuvarlar üzerindeki en büyük ortalama hakkında iki olgu ispatladı. Bu ortalama yalnızca, ölçüsü en çok $3^n \lVert f \rVert_1 / \alpha$ olan bir küme üzerinde $\alpha$'nın üstündedir ve $1 < p \le \infty$ için $L^p$ normu en çok $f$'nin normunun bir sabit katıdır. Bu kitabın ispatları daha fazlasını gerektirir: yuvarların yerine küpleri, başka ölçüleri, dikdörtgenleri, ağırlıkları ve $p = 1$'deki kesin kaybı.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ortalaması yüksek olan en büyük dyadik küplerden, sabiti $1$ olan bir zayıf sınır okumak ve onları yuvarlarla karşılaştırmak;
- bir fonksiyonu, büyük olduğu kümelerin büyüklüğüyle ölçmek ve zayıf $L^p$ uzayını kullanmak;
- Besicovitch örtü teoremini ispatlamak ve bir Radon ölçüsünün başka birine göre türevini almak;
- $Mf$'nin bir yuvar üzerinde ne zaman integrallenebilir olduğunu belirlemek ve $Mf$ için ağırlıklı bir sınır ispatlamak;
- dikdörtgenler üzerindeki ortalamalar için $L^p$ sınırları ispatlamak ve bunların nerede bozulduğunu söylemek;
- bir evrişimi $Mf$ ile denetlemek ve bir Poisson genişlemesinin teğetsel olmayan limitleri olduğunu ispatlamak;
- bir tablonun maksimal fonksiyonlarını doğrusal zamanda hesaplamak.

## Ön koşullar

N6'dan, iki sınırıyla (@thm:ldiff-maximal-inequality, @prop:ldiff-maximal-lp) birlikte maksimal fonksiyon (@def:ldiff-maximal) ve Lebesgue teoremi (@thm:ldiff-lebesgue-differentiation) gerekir. Katmanlı pasta formülü (@prop:fub-layer-cake), Tonelli teoremi (@thm:fub-tonelli), Hölder eşitsizliği (@thm:lsp-holder) ve kutupsal koordinatlar (@thm:cvar-polar) da gerekir. Kısım 1.5, Radon ölçülerini (@def:rmk-radon, @thm:rmk-regular) ve Lebesgue ayrışımını (@thm:radn-lebesgue-decomposition) kullanır. Kısım 1.8, Gauss fonksiyonunun N8'deki dönüşümünü (@thm:ftr-gaussian) kullanır.

Kitabın ön sayfalarındaki gibi, $|E|$, $E$'nin Lebesgue ölçüsü, $B_r(x)$, merkezi $x$ ve yarıçapı $r$ olan açık yuvardır ve $\omega_n = |B_1(0)|$'dır. $f$'nin ortalamaları $|f|$'nin ortalamalarıdır, dolayısıyla $f$ gerçek ya da karmaşık olabilir. Bir yükseklik, bir $\alpha > 0$ sayısıdır.
