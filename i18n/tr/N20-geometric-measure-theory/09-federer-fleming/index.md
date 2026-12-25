---
title: "Federer ve Fleming'in kompaktlık teoremi"
source: content/N20-geometric-measure-theory/09-federer-fleming/index.md
source_hash: "ea590d2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim kareyi ince yatay tellere kesin. $k$ tel alın ve her biri bir birim akışın $\frac1k$ payını taşısın. @fig:fefl-opening içinde teller çoğalır ve incelir, paylarla birlikte toplam uzunluk ise her zaman $1$'dir. Limitte artık tel yoktur, yalnızca bütün kareden geçen bir akış vardır. Eğrilerin bir limiti, eğri olmayan bir şey olabilir.

::: figure fig:fefl-opening {fig=n20-fefl-opening width=0.95}
$k = 2, 5, 14$ için katlılığı $\frac1k$ olan paralel doğru parçaları. Kalınlık katlılığı gösterir. Kütle her karede $1$'dir ve limit kareye yayılmıştır.
:::

Her tel bir tam sayı taşıyorsa bu olamaz. Federer ve Fleming 1960'ta, integral akımların sınırlı bir dizisinin, yine bir integral akım olan bir limiti olduğunu ispatladı. Bu bölüm onların teoremini ispatlar. Sonra akımlar için Plateau problemini çözer: her kapalı sınırın en küçük kütleli bir dolgusu vardır. Karmaşık polinomların sıfır kümeleri gibi bazı yüzeyler için, tek bir diferansiyel form onların en iyi olduğunu ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir akımı bütün kütleleri denetim altında tutarak bir ızgaraya itmek ve bir devri izoperimetrik bir sınırla doldurmak;
- dilimleri koordinat izdüşümleriyle hesaplamak ve bir akımın doğrultulabilir olup olmadığını onlardan okumak;
- kapanış teoremini, sınır teoremini ve kompaktlık teoremini ifade etmek ve ispatlamak;
- verilen bir sınıra sahip en küçük kütleli akımları bulmak ve bunun neyi vermediğini söylemek;
- bir yüzeyin en küçük alana sahip olduğunu bir kalibrasyonla ispatlamak ve bir ızgara üzerinde en küçük zincirleri hesaplamak.

## Ön koşullar

A2'den: gerçek normal operatörlerin normal biçimi (@cor:spec-real-normal-form). N6'dan: Tonelli teoremi (@thm:fub-tonelli), Fatou lemması (@thm:mct-fatou) ve Radon ile Nikodym'in teoremi (@thm:radn-radon-nikodym). Bölüm 1'den: örtüler, yoğunluklar ve zayıf limitler (@thm:hcov-besicovitch, @thm:hcov-density-comparison, @thm:hcov-weak-compactness). Bölüm 2'den: Lipschitz dönüşümlerinin genişletilmesi (@thm:lipf-kirszbraun). Bölüm 4'ten: teğet düzlemleriyle birlikte doğrultulabilir kümeler ve koalan formülü (@def:rcfb-rectifiable, @thm:rcfb-tangent, @thm:rcfb-coarea). Bölüm 6'dan: $BV$ içinde kompaktlık ve Poincaré eşitsizliği (@thm:fper-compactness, @thm:fper-poincare).

Bölüm 8 her sayfada kullanılır. Akımlara ve kütlelerine (@def:curr-current, @prop:curr-finite-mass), görüntülere ve konilere (@prop:curr-lipschitz-image, @cor:curr-cone), normal akımlara ve integral akımlara (@def:curr-normal, @def:curr-integral), dilimlere (@thm:curr-slicing) ve düz norma (@def:curr-flat-norm) ihtiyacımız var.

“Kısım 9.3” ve benzerleri bu bölüme gönderme yapar. Köşeleri $\mathbb{Z}^n$ içinde olan birim küpler ve onların $\varepsilon$ ile çarpılmış katları ızgaraları oluşturur. Bir *yüz* her zaman kapalıdır ve doğal yönlendirmesini taşır.
