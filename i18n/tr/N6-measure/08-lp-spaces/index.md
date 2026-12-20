---
title: "$L^p$ uzayları"
source: content/N6-measure/08-lp-spaces/index.md
source_hash: "3728cd81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyon ne kadar büyüktür? $[0, \frac14]$ üzerinde $f = 2$ ve $(\frac14, 1]$ üzerinde $f = 1$ fonksiyonunu alın. @fig:lsp-opening içindeki resim onu gösterir. $|f|$ altındaki alan $\frac54$'tür. $f^2$ altındaki alan $\frac74$'tür, bu bir enerji ölçüsüdür ve karekökü $\sqrt{7/4} \approx 1.32$'dir. $f$'nin yüksekliği $2$'dir. Her sayı $f$'nin büyüklüğünü kendi yolunca ölçer ve her biri iki fonksiyon arasında bir uzaklık verir.

::: figure fig:lsp-opening {fig=n6-lsp-opening width=0.95}
$[0, 1]$ üzerinde tek bir $f$ fonksiyonunun üç büyüklüğü. Solda: $|f|$ altındaki alan $\lVert f \rVert_1 = 1.25$'tir. Ortada: $f^2$ altındaki alan $\frac74$'tür ve $\lVert f \rVert_2 = \sqrt{7/4} \approx 1.32$'dir. Sağda: yükseklik $\lVert f \rVert_\infty = 2$'dir.
:::

Bu bölüm, her tür büyüklük için o büyüklüğü sonlu olan fonksiyonların $L^p$ uzaylarını inceler. $\lVert f \rVert_p$ büyüklüğü $1 \le p \le \infty$ için tanımlanır (@sec:lsp-norms). Young, Hölder ve Minkowski eşitsizlikleri onu bir norm yapar (@sec:lsp-holder). Bu normla her $L^p$ tamdır (@sec:lsp-complete). $p < \infty$ için basit fonksiyonlar $L^p$ içinde yoğundur, basamak fonksiyonları ve sürekli fonksiyonlar ise $L^p(\mathbb{R}^n)$ içinde yoğundur (@sec:lsp-dense). Fonksiyonlar birkaç farklı biçimde yakınsayabilir ve @sec:lsp-modes bunları karşılaştırır. Dar bir tümsekle evrişim bir fonksiyonu yumuşatır ve onu $L^p$ içinde az değiştirir (@sec:lsp-convolution). $L^2$ uzayının bir iç çarpımı vardır ve bu uzayda her noktanın, kapalı dışbükey bir kümede kendisine en yakın bir noktası vardır (@sec:lsp-hilbert). @sec:lsp-compact, $L^p$ içindeki hangi kümelerin kompakt olduğunu söyler ve son kısım bölümü P1'in diliyle okur (@sec:lsp-link-p1).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun $L^p$ normlarını bulmak, onun hangi $p$ için $L^p$ içinde olduğuna karar vermek ve farklı $p$ değerleri için $L^p$ uzaylarını karşılaştırmak;
- Young, Hölder, Minkowski ve Jensen eşitsizliklerini ispatlamak ve integralleri sınırlamak için kullanmak;
- $L^p$ uzayının tam olduğunu, $p < \infty$ için basit fonksiyonların onda yoğun olduğunu ve basamak ile sürekli fonksiyonların $L^p(\mathbb{R}^n)$ içinde yoğun olduğunu ispatlamak;
- hemen her yerde yakınsamayı, ölçüde yakınsamayı ve $L^p$ içinde yakınsamayı birbirinden ayırmak ve eksik her gerektirme için bir karşı örnek vermek;
- bir fonksiyonu bir yumuşatıcıyla yumuşatmak ve $L^2$ içindeki kapalı dışbükey bir kümenin en yakın noktasını bulmak;
- $L^p(\mathbb{R}^n)$ içindeki bir kümeyi Kolmogorov ve Riesz teoremiyle kompaktlık için test etmek.

## Ön koşullar

Bölüm 2 ile 4 arasından ölçüleri, düzenliliği ve basit fonksiyon merdivenlerini bilmeniz gerekir (@def:salg-measure, @thm:salg-continuity, @thm:omeas-regularity, @thm:mfn-simple-approx). Bölüm 5'ten integrali ve kurallarını bilmeniz gerekir (@def:lint-integrable, @prop:lint-zero-ae, @prop:lint-finite-ae, @prop:lint-markov, @prop:lint-translation). Bölüm 6'dan yakınsaklık teoremlerini (@thm:mct-monotone, @thm:mct-dominated, @prop:mct-borel-cantelli), Bölüm 7'den Tonelli teoremini ve evrişimi (@thm:fub-tonelli, @def:fub-convolution) bilmeniz gerekir. N3'ten normlu uzayları, tamlığı ve kompaktlığı bilmeniz gerekir (@def:nsp-normed-space, @def:nsp-banach-space, @cor:cpt-closed-totally-bounded, @thm:asc-arzela-ascoli). A1'den iç çarpımları bilmeniz gerekir (@def:inner-product-space).
