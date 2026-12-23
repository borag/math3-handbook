---
title: Notlar
source: content/N5-complex-analysis/07-argument-principle/notes.md
source_hash: "9c6594ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Cauchy, 1830'lu yıllarda rezidü hesabı ve indis hesabı ile bir denklemin kapalı bir eğri içindeki köklerini saydı. $f'/f$ integraliyle yapılan sayım, @thm:argp-argument-principle içindeki biçimiyle aynı düşüncedir.

Eugène Rouché aynı soruyu Lagrange serileri için inceledi. Bu seri, $z = a + t \varphi(z)$ denkleminin bir kökünü $t$ cinsinden bir kuvvet serisi olarak yazar. 1862 tarihli makalesinde, kapalı bir eğri üzerinde $|g| < |f|$ ise $f$ ile $f + g$'nin eğrinin içinde aynı sayıda sıfıra sahip olduğunu ispatladı [@rouche1862]. Serinin denklemin hangi kökünü verdiğine karar vermek için buna ihtiyaç duydu.

Adolf Hurwitz teoremini 1889'da, Bessel fonksiyonlarının sıfırları üzerine yazdığı bir makalede ispatladı [@hurwitz1889]. Bessel fonksiyonlarının sıfırlarını, onlara yakınsayan polinomların sıfırlarının limitleri olarak buldu. 1895'te mühendis Aurel Stodola ona, gerçek katsayılı bir polinomun bütün köklerinin ne zaman negatif gerçek kısma sahip olduğunu sordu. Bu soru türbinlerin denetiminden geliyordu. Hurwitz, @thm:argp-routh-hurwitz içindeki determinantlarla yanıt verdi [@hurwitz1895]. Edward Routh, 1877'de Sturm dizileriyle sayarak denk bir kural bulmuştu.

Harry Nyquist, Bell Telephone Laboratories'te geri beslemeli yükselteçler üzerinde çalıştı. 1932'de @thm:argp-nyquist içindeki kuralı verdi [@nyquist1932]. Döngü için işaret kabulü farklıdır, bu yüzden kuralı $-1$ yerine $1$ noktasıyla ifade etti. Gábor Szegő 1924'te, $e^z$ fonksiyonunun kısmi toplamlarının ölçeklenmiş sıfırlarının @eq:argp-szego içindeki eğriye yakınsadığını ispatladı [@szego1924]. Delves ve Lyness 1967'de @thm:argp-power-sums içindeki kuvvet toplamlarını bir programa dönüştürdü [@delveslyness1967]. Büyük bir diski, her parça az sıfır içerene kadar daha küçük disklere böldüler. @exr:argp-delves-lyness bu yöntemi işler.

## Buradan nereye

Bölüm 9, yalınkat dönüşümlerin her noktada konform olduğunu göstermek için @prop:argp-univalent-derivative önermesini kullanır. Bölüm 10, Riemann dönüşüm teoreminin ispatındaki dönüşümlerin limitinin yalınkat olduğunu göstermek için @cor:argp-univalent-limits sonucunu kullanır. Bölüm 11, tam fonksiyonların büyük disklerdeki sıfırlarını, argüman ilkesine yakın bir integral olan $\log |f|$ integralini içeren Jensen formülüyle sayar. Bölüm 13, @thm:argp-argument-principle teoremini bir periyot paralelkenarına uygular ve bir eliptik fonksiyonun her değeri, kutuplarının sayısı kadar kez aldığını gösterir.

## Başka kitaplar

[@ahlfors1979, Bölüm 4], argüman ilkesini döngüler için, Rouché teoremini ve @thm:argp-local-form içindeki yerel biçimi ispatlar. [@steinshakarchi2003, Bölüm 3], argüman ilkesini, Rouché teoremini ve açık dönüşüm teoremini oyuncak konturlarla verir.

Mathlib'de [@mathlib2026] logaritmik türev `logDeriv` ile, `logDeriv_mul` ve `logDeriv_comp` teoremleriyle birlikte verilir. Açık dönüşüm teoremi, bir noktada `AnalyticAt.eventually_constant_or_nhds_le_map_nhds`, bir bölgede ise `AnalyticOnNhd.is_constant_or_isOpen` olarak yer alır. @exr:argp-lean bunu işler. `AnalyticOnNhd.eq_const_of_re_eq_const` teoremi, bir bölgede gerçek kısmı sabit olan bir fonksiyonun sabit olduğunu söyler. Bir polinomun köklerinin sayısı, `Polynomial.card_roots'` ile derecesiyle sınırlanır. Argüman ilkesi, Rouché teoremi ve Hurwitz teoremi henüz Mathlib'de yoktur.
