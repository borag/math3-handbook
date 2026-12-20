---
title: Argüman ilkesi ve Rouché teoremi
source: content/N5-complex-analysis/07-argument-principle/index.md
source_hash: "1d63b249"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p(z) = z^3 - z + 1/2$ olsun ve $z$, $|z| = 3/2$ çemberi üzerinde bir kez dolaşsın. @fig:argp-opening içindeki resimde görüldüğü gibi, $p(z)$ değeri orijin çevresinde üç kez dolaşır. Bu üç dolanım bir rastlantı değildir: $p$'nin çemberin içinde üç sıfırı vardır. Bu bölümün argüman ilkesi, görüntü eğrisinin $0$ çevresindeki dolanım sayısının her zaman eğrinin içindeki sıfırların sayısından kutupların sayısının çıkarılmasıyla elde edilen sayıya eşit olduğunu söyler.

::: figure fig:argp-opening {fig=n5-argp-opening width=1}
(a) $|z| = 3/2$ çemberi ve içindeki $p(z) = z^3 - z + 1/2$ fonksiyonunun üç sıfırı. (b) Çemberin $p$ altındaki görüntüsü; $0$ çevresinde üç kez dolanır ve $0$ merkezli $1.375$ yarıçaplı diskin dışında kalır.
:::

İspat, rezidü teoremi bilindiğinde kısadır ve sonuçları çoktur. Rouché teoremi, bir fonksiyonun sıfırlarını onu daha basit bir fonksiyonla karşılaştırarak sayar. Yerel biçim, mertebesi $m$ olan bir sıfırın yakınında holomorf bir fonksiyonun yeni bir koordinatta $m$. kuvvet olduğunu gösterir ve açık dönüşüm teoremi bundan çıkar. Hurwitz teoremi limitlerin sıfırlarını denetler; bu, Bölüm 10'daki Riemann dönüşüm teoremi için bir araçtır. Bölüm, sıfırları bir eğri üzerindeki değerlerden sayan ve hesaplayan yöntemlerle ve polinomların kararlılığıyla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun bir eğrinin içindeki sıfır sayısı ile kutup sayısının farkını $f'/f$ integraliyle ya da argümanın değişimiyle bulmak;
- Rouché teoremiyle bir polinomun ya da başka bir holomorf fonksiyonun bir diskteki ya da bir dairesel halkadaki sıfırlarını saymak;
- bir holomorf fonksiyonun yerel biçimini, açık dönüşüm teoremini ve yalınkat bir fonksiyonun tersinin holomorfluğunu ispatlamak;
- limitlerin sıfırlarına ve yalınkat fonksiyonların limitlerine ilişkin Hurwitz teoremini kullanmak;
- bir holomorf fonksiyonun bir diskteki sıfırlarını kuvvet toplamları ve Newton özdeşlikleriyle hesaplamak, bir çokgendeki sıfırları argümanın değişimiyle saymak;
- gerçek bir polinomun kararlılığına, sanal eksen boyunca argümanın değişiminden ya da Routh ve Hurwitz ölçütünden karar vermek.

## Ön koşullar

Bölüm 6'dan rezidüleri ve rezidü teoremini bilmeniz gerekir (@def:res-residue, @thm:res-residue-theorem). Bölüm 5'ten kutupları, mertebelerini ve meromorf fonksiyonları bilmeniz gerekir (@def:laur-pole, @thm:laur-pole-order, @def:laur-meromorphic). Bölüm 4'ten sıfırın mertebesini, sıfırların yalıtılmışlığını, özdeşlik teoremini ve yerel düzgün limitler üzerine Weierstrass teoremini bilmeniz gerekir (@prop:cif-factor, @prop:cif-zeros-isolated, @thm:cif-identity, @thm:cif-weierstrass). Bölüm 3'ten bir eğrinin indisini ve sıfırı olmayan bir fonksiyonun logaritmasını bilmeniz gerekir (@def:cint-index, @thm:cint-index-integer, @cor:cint-log-simply-connected). N3'ten kompaktlığı ve ters fonksiyon teoremini bilmeniz gerekir (@thm:cpt-heine-borel, @thm:bder-inverse-function).
