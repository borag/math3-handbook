---
title: Kompaktlık
source: content/G1-topology/05-compact-spaces/index.md
source_hash: "16af1b73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3'te kompakt bir metrik uzayı örtülerle tanımlamıştık: açık kümelerden oluşan her örtünün sonlu bir alt örtüsü vardır. Tanım yalnızca açık kümeleri kullanır, bu yüzden her topolojik uzayda anlamlıdır. @fig:tcpt-opening, her açık örtüsünün sonlu bir alt örtüsü bulunan $[0, 1]$ ile bir örtüsünün hiç sonlu alt örtüsü bulunmayan $(0, 1]$ arasındaki farkı gösteriyor.

::: figure fig:tcpt-opening {fig=g1-tcpt-opening width=0.9}
Üstte: $[0, 1]$ aralığının aralıklardan oluşan bir açık örtüsü ve vurgu renginde sonlu bir alt örtüsü. Altta: $(0, 1]$ aralığının $(1/n, 2]$ aralıklarından oluşan örtüsü. Bu örtünün her sonlu parçası $0$'a yakın noktaları kaçırır.
:::

Bir metrik uzayda kompaktlığın birçok biçimi vardır: örtülerle, dizilerle, tümüyle sınırlılık ve tamlıkla. Bir topolojik uzayda bu biçimler birbirinden ayrılır ve en iyi taşınan biçim örtü biçimidir. Örtü biçimi, metrik uzayların sahip olduğu ama genel uzayların sahip olmak zorunda olmadığı bir ayırma özelliğiyle birlikte çalışır: iki nokta ayrık açık kümeler içinde yer alır. Bu bölüm ikisini birlikte inceler. Böyle bir uzayın kompakt kümeleri kapalıdır, kompakt bir uzaydan başlayan sürekli bire bir örten dönüşümler çoğu zaman homeomorfizmadır ve kompakt uzayların sonlu çarpımları kompakttır. Sonra kompaktlığın diğer biçimlerini, ana örnek olarak sayılabilir ordinallerle karşılaştırırız. Sonunda bir uzaya bir nokta ekleyerek onu kompakt yaparız ve kompakt kümeleri kompakt kümelere geri çeken dönüşümleri inceleriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir uzayın kompakt olduğunu örtülerle ya da sonlu kesişim özelliğine sahip kapalı kümelerle ispatlamak;
- Hausdorff uzaylarındaki kompakt kümelere ilişkin şu bilgileri kullanmak: bu kümeler kapalıdır, sürekli görüntüleri kompakttır ve kompakt bir uzaydan bir Hausdorff uzayına giden sürekli bire bir örten dönüşüm bir homeomorfizmadır;
- kompakt uzayların sonlu çarpımının kompakt olduğunu tüp lemmasıyla ispatlamak;
- kompaktlığı yığılma noktası kompaktlıktan, sayılabilir kompaktlıktan ve dizisel kompaktlıktan ayırt etmek ve her fark için bir örnek vermek;
- yerel kompakt bir Hausdorff uzayının tek nokta kompaktlaştırmasını kurmak ve $\mathbb{R}^n$ için bunun bir küre olduğunu görmek;
- bir dönüşümün has olup olmadığını test etmek ve has dönüşümleri kapalı dönüşümler olarak kullanmak.

## Ön koşullar

N3'ten açık örtüleri, kompakt metrik uzayları ve dizisel kompaktlığı bilmeniz gerekir. Ayrıca sonlu kesişim özelliğini ve Heine-Borel teoremini (@def:cpt-open-cover, @def:cpt-compact, @def:cpt-sequentially-compact, @def:cpt-fip, @thm:cpt-heine-borel) ve kompakt metrik uzaylardaki sürekli dönüşümlere ilişkin bilgileri (@thm:mcont-compact-image, @thm:mcont-compact-bijection) bilmeniz gerekir. F3'ten ilk sayılamaz ordinal $\omega_1$'i (@sec:wo-countable) bilmeniz gerekir. Bölüm 1 ile 3 arasından kapalı kümeleri, yığılma noktalarını, sıralama topolojisini, homeomorfizmaları, kapalı dönüşümleri, alt uzayları ve çarpımları (@def:tsp-closed, @def:tsp-limit-point, @def:tsp-order-topology, @def:tmap-homeomorphism, @def:tmap-closed-map, @def:spq-subspace, @def:spq-product) bilmeniz gerekir.
