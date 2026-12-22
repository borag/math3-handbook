---
title: "En yüksek ağırlık modülleri"
source: content/A9-lie-algebras/11-highest-weight-modules/index.md
source_hash: "27b8a856"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2, $\mathfrak{sl}_2$'nin her boyut için yalnız bir indirgenemez modülünü buldu; bu modülün ağırlıkları bir zincir oluşturur. Daha büyük bir cebirde ağırlıklar, boyutu daha yüksek olan bir uzayın noktalarıdır. @fig:hwm-opening içindeki resim, $\mathfrak{sl}_3$'ün iki modülünün ağırlıklarını gösterir.

::: figure fig:hwm-opening {fig=a9-hwm-opening width=0.95}
$\mathfrak{sl}_3$ için solda $\mathbb{C}^3$'ün, sağda dualinin ağırlıkları. Her küme bir üçgenin köşelerinin kümesidir ve üçgenler ters yönlüdür. Çember içine alınmış nokta, vektörü $E_{12}$, $E_{23}$ ve $E_{13}$ tarafından sıfırlanan ağırlığı işaretler.
:::

Her modülün, uygun bir sıralamaya göre en yüksek olan bir ağırlığı vardır. Bu bölüm, en yüksek ağırlığın bir indirgenemez modülü belirlediğini ve Cartan alt cebiri üzerindeki her doğrusal fonksiyonun böyle bir modülün en yüksek ağırlığı olduğunu gösterir. Boyut, ancak ve ancak en yüksek ağırlığın basit eş kökler üzerindeki değerleri $\geq 0$ olan tam sayılarsa sonludur. Bu modüllerin hepsini, zarf cebirinden gelen modüllerin bölüm modülleri olarak kurarız. Zarf cebirinden gelen modüllerin hepsi sonsuz boyutludur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ağırlık kafesi, temel ağırlıklar ve Weyl grubunun yörüngeleriyle hesap yapmak;
- bir modülün en yüksek ağırlık vektörlerini ve bunların ürettiği alt modülleri bulmak;
- bir en yüksek ağırlık modülünün ağırlıklarını betimlemek ve yalnız bir indirgenemez bölüm modülü olduğunu ispatlamak;
- bir ağırlığın Verma modülünü kurmak ve bir tabanını ve katlılıklarını bulmak;
- sonlu boyutlu indirgenemez modüllerin baskın ağırlıklara ait olduğunu ispatlamak;
- $L(\lambda)$'nın ve dualinin ağırlıklarını $\mathfrak{sl}_n$ için ve rank ikide bulmak;
- $\mathfrak{sl}_2$'nin Verma modüllerinin bütün alt modüllerini bulmak ve Verma modülleri arasında hangi dönüşümlerin var olduğunu ifade etmek.

## Ön koşullar

Bölüm 2'den $\mathfrak{sl}_2$'nin indirgenemez $V(m)$ modülleri, [[primitive-vector|ilkel vektörler]] ve @eq:sltw-action formülleri gerekir. Bölüm 5'ten Weyl teoremi (@thm:ssla-weyl) gerekir. Bölüm 6; $H$ [[cartan-subalgebra|Cartan alt cebirini]], [[weight-space|ağırlık uzaylarını]], [[root-space-decomposition|kök uzayı ayrışımını]] ve [[coroot|eş kökleri]] verir. Bölüm 7 basit kökleri, pozitif kökleri ve $Q$ kök kafesini, Bölüm 8 ise $W$ [[weyl-group|Weyl grubunu]] ve yörüngelerini verir. Bölüm 10'dan [[universal-enveloping-algebra|evrensel zarf cebiri]] ve [[pbw-theorem|PBW teoremi]] gerekir. A6, değişmeli olması gerekmeyen bir halka üzerinde [[tensor-product|tensör çarpımlarını]], A2 ise dış kuvvetleri sağlar.

## Gösterim kuralları

Bütün vektör uzayları $\mathbb{C}$ üzerindedir. $\mathfrak{g}$ harfi sonlu boyutlu bir [[semisimple-lie-algebra|yarı basit Lie cebiridir]] ve $\mathfrak{g} \neq 0$'dır. Kökleri $\Phi \subseteq H^*$ ve kök uzayları $L_\alpha$ olan bir $H$ Cartan alt cebirini sabit tutarız. Bir $\alpha$ kökünün eş kökü $h_\alpha \in H$'dir. $\Phi$'nin bir $\Delta = \{\alpha_1, \dots, \alpha_\ell\}$ tabanını (@def:rsys-base), pozitif köklerin $\Phi^+$ kümesiyle birlikte (@def:rsys-positive) sabit tutarız. $\mathfrak{sl}_n$ için $H$, izi $0$ olan köşegen matrislerin kümesidir ve $\varepsilon_i$, $i$'inci köşegen elemanını verir. Orada $\alpha_i = \varepsilon_i - \varepsilon_{i+1}$'dir ve pozitif kökler, $i < j$ olan $\varepsilon_i - \varepsilon_j$'lerdir.

Modüllerin boyutu sonsuz olabilir. $\mathfrak{g}$'nin bir $V$ modülü ve $\mu \in H^*$ için $V_\mu = \{v \in V : hv = \mu(h)v \text{, şu elemanların her biri için: } h \in H\}$ koyarız. $V_\mu \neq 0$ ise $\mu$'ye $V$'nin bir ağırlığı deriz ve $\dim V_\mu$ onun katlılığıdır.
