---
title: Kofinalite, düzenli kardinaller ve König teoremi
source: content/F3-set-theory/08-cofinality-konig/index.md
source_hash: "1a933f0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı sonsuz kardinallere aşağıdan kısa bir yol çıkar, bazılarına çıkmaz. $\aleph_\omega$ kardinali $\aleph_0, \aleph_1, \aleph_2, \dots$ dizisinin limitidir, bu yüzden $\omega$ uzunluğunda bir dizi ona ulaşır. $\omega$ uzunluğunda hiçbir dizi $\aleph_1$ ya da $\aleph_{\omega_1}$ kardinaline ulaşmaz. Böyle bir yolun en küçük uzunluğu kofinaliteyi verir. Kofinalite sonsuz kardinalleri ikiye ayırır: kendisine daha kısa hiçbir yolun ulaşmadığı düzenli kardinaller ve tekil kardinaller. @fig:cof-opening iki yolu gösteriyor.

::: figure fig:cof-opening {fig=f3-cof-opening width=0.8}
Alefler boyunca yukarı çıkan iki yol. Üst satırda $\omega$ adım, yani $\aleph_0, \aleph_1, \aleph_2, \dots$, $\aleph_\omega$ kardinaline ulaşır, bu yüzden $\operatorname{cf} \aleph_\omega = \omega$. Alt satırda adımlar $\aleph_\omega$ ve $\aleph_{\omega+1}$ kardinallerini geçer ve $\aleph_{\omega_1}$ kardinaline ulaşmak için $\omega_1$ adım gerekir.
:::

Kofinalite, kardinallerin kuvvetlerini denetler. König teoremi, kardinallerin bir toplamının, daha büyük kardinallerin bir çarpımından küçük olduğunu söyler. Bu teorem $\kappa < \kappa^{\operatorname{cf} \kappa}$ sonucunu verir ve dolayısıyla $2^{\aleph_0} \ne \aleph_\omega$ olur. ZFC'nin sürekliliğin büyüklüğü hakkında ispatladığı şeyin neredeyse tamamı budur: Gödel, Cohen ve Easton diğer değerlerin tutarlı olduğunu gösterdi. Bölüm, genelleştirilmiş süreklilik hipotezi altında $\kappa^\lambda$ kuvvetleri, Hausdorff formülü ve Mathlib ifadeleriyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ordinalin kofinalitesini ve @alg:cof-ordinal ile $\varepsilon_0$'ın altındaki her ordinalin kofinalitesini hesaplamak;
- $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$ eşitliğini, her ardıl kardinalin düzenli olduğunu ve $\alpha$ bir limit olduğunda $\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$ eşitliğini ispatlamak;
- König teoremini köşegen yöntemiyle ispatlamak ve sonlu bir aile için köşegen noktasını @alg:cof-konig-finite ile hesaplamak;
- $\kappa < \kappa^{\operatorname{cf} \kappa}$ ve $\operatorname{cf} 2^\kappa > \kappa$ sonuçlarını ispatlamak ve $2^{\aleph_0} \ne \aleph_\omega$ sonucunu çıkarmak;
- $\mathsf{CH}$, $\mathsf{GCH}$ ve Easton teoremini ifade etmek ve ZFC'nin $2^\kappa$ hakkında neyi ispatladığını söylemek;
- $\mathsf{GCH}$ altında $\kappa^\lambda$ değerini hesaplamak ve Hausdorff formülünü kullanmak;
- `Ordinal.cof`, `Cardinal.IsRegular`, `Cardinal.sum_lt_prod` ve `Cardinal.lt_power_cof_ord` Mathlib ifadelerini okumak.

## Ön koşullar

Bölüm 3'ten ordinaller, ardıllar ve limitler (@def:wo-ordinal, @def:wo-successor, @def:wo-limit) ile Bölüm 5'teki normal biçim (@thm:oar-cantor-normal-form) gerekir. Bölüm 6'dan alefleri, kardinallerin toplamlarını, çarpımlarını ve kuvvetlerini ve birleşim sınırını (@def:crd-aleph, @def:crd-family-sum, @def:crd-power, @thm:crd-union-bound, @thm:crd-hessenberg) bilmeniz gerekir. Kısım 8.2'den itibaren, Bölüm 7'de olduğu gibi seçim aksiyomunu kullanıyoruz (@cor:cho-cardinal).
