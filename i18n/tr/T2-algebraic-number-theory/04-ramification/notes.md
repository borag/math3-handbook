---
title: "Notlar"
source: content/T2-algebraic-number-theory/04-ramification/notes.md
source_hash: "359b4fe7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarih

Kummer, idealler ortada yokken $\mathbb{Q}(\zeta_p)$'deki asalları çarpanlarına ayırdı. $q \neq p$'nin çarpanlarını, $q$'nun $p$ modülündeki mertebesinin yönettiğini buldu ve çarpanlarına ideal asal sayılar adını verdi [@kummer1847]. Dedekind bunu her sayı cismine taşıdı. 1878'de @thm:ramk-kummer-dedekind ve @thm:ramk-criterion teoremlerini ispatladı ve @prop:ramk-no-power-basis önermesindeki kübik cismi verdi [@dedekind1878]. 1882'de diferenti tanıttı ve onun diskriminantla bağıntısını ispatladı [@dedekind1882].

Hilbert 1894'te bir Galois genişlemesinin asallarını, grubunun alt gruplarıyla inceledi [@hilbert1894a]. Ayrışma grubu ve eylemsizlik grubu adları, onun *Zerlegungsgruppe* ve *Trägheitsgruppe* sözcüklerinin çevirileridir ve o, bunları 1897 tarihli raporunda yeniden kullandı [@hilbert1897]. Frobenius, devir tiplerinin yoğunlukları üzerine teoremini 1896'da yayımladı [@frobenius1896]. Chebotarev eşlenik sınıfları için olan biçimi ispatladı [@chebotarev1926].

## Buradan nereye

Bölüm 5, $\mathbb{Q}$'dan başka bir cismin dallanan bir asalı olduğunu gösterir. Bölüm 8, @prop:ramk-quadratic önermesindeki kuralı $p$'nin tek bir fonksiyonuyla, cismin karakteriyle yazar. Bölüm 9, @thm:ramk-cyclotomic teoremini siklotomik cisimlerin aritmetiği için kullanır, Bölüm 10 ise bütün asalların biçimlerini bir çarpıma, $K$'nin zeta fonksiyonuna dönüştürür. Herhangi bir sayı cisminin değişmeli bir genişlemesinde hangi asalların tam parçalandığı sorusu, sınıf cismi teorisinin konusudur.

Mathlib'de [@mathlib2026] @thm:ramk-fundamental, `Ideal.sum_ramification_inertia_eq_finrank`'tir. Kummer ve Dedekind'in teoremi `KummerDedekind.normalizedFactorsMapEquivNormalizedFactorsMinPolyMk`'dır ve sayı cisimleri için `NumberField.Ideal.primesOverSpanEquivMonicFactorsMod` vardır. @thm:ramk-discriminant `NumberField.not_dvd_discr_iff_isUnramifiedIn`, @thm:ramk-different-norm ise `NumberField.absNorm_differentIdeal`'dır. $efg = [L : K]$ eşitliği `Ideal.ncard_primesOver_mul_ramificationIdxIn_mul_inertiaDegIn`'dir ve @eq:ramk-frobenius özelliği `IsArithFrobAt`'tir.

## Başka kitaplar

[@marcus2018, Bölüm 3 ve 4] aynı konuyu aynı sırayla ele alır; Galois teorisi kendi bölümündedir ve birçok alıştırma vardır. [@neukirch1999, Bölüm I] daha kısadır ve Dedekind bölgelerinin genişlemeleriyle çalışır; oradaki Bölüm III diferenti ve diskriminantı ele alır. [@cox2013], $x^2 + ny^2$ biçimindeki asallarla başlar ve onlardan sınıf cismi teorisine götürür.
