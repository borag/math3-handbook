---
title: "Notlar"
source: content/A7-commutative-algebra/05-integral-extensions/notes.md
source_hash: "cb364c55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind'in, Dirichlet'nin derslerinin 1871 baskısına yazdığı Ek X, bir cebirsel sayılar cisminin tam sayılarını, katsayıları tam sayılar olan monik polinomların kökleri olarak tanımladı [@dedekind1871]. Bunların bir halka oluşturduğunu gösterdi ve $\mathbb{Z}[\sqrt{-5}]$ gibi halkalarda tek türlü çarpanlamayı yeniden kurmak için sayıların yerine idealleri koydu. Noether'in 1927 tarihli makalesi onun teorisini aksiyomlara dönüştürdü [@noether1927]. Bunların arasında halkanın tam kapalı olması koşulu vardır ve bir halka üzerinde tam bağımlılık başlı başına bir kavram oldu. Üstte bulunmayı, karşılaştırılamazlığı ve yukarı çıkmayı tamlık bölgeleri için, aşağı inmeyi ise tam kapalı bir taban üzerindeki tamlık bölgeleri için ilk olarak Krull ispatladı [@swansonhuneke2006, Kısım 2.2]. Cohen ve Seidenberg bu teoremleri 1946'da daha büyük bir genellikte ispatladı: her tam genişleme için üstte bulunmayı ve yukarı çıkmayı, taban tam kapalı bir bölge olduğunda ise aşağı inmeyi [@cohenseidenberg1946].

## Buradan nereye

Bölüm 6, Zariski lemmasını tam olmayla ispatlar ve Noether normalleştirmesi her afin cebiri bir polinom halkası üzerinde tam ve sonlu yapar. Bölüm 7, boyutları @cor:intx-dimension ve @thm:intx-going-down ile karşılaştırır. Bölüm 10, Dedekind bölgelerini, yani boyutu $1$ olan tam kapalı Noether bölgelerini inceler. @thm:intx-finite-closure gereğince bir sayı cisminin tam sayılar halkası bunlardan biridir.

Mathlib'de [@mathlib2026] tam bir eleman `IsIntegral`, bir tam genişleme ise `Algebra.IsIntegral`'dir. Sonlu bir cebir `Module.Finite`'tir ve @thm:intx-integral-criteria `IsIntegral.of_finite` üzerinden gider. Tam genişlemelerin kuleleri `isIntegral_trans` ve `Algebra.IsIntegral.trans`'tır. Tam kapanış, `IsIntegralClosure` yüklemiyle birlikte `integralClosure`'dur. Tam kapalı bir bölge, `IsIntegrallyClosed.isIntegral_iff` ile birlikte `IsIntegrallyClosed`'dır ve @prop:intx-ufd-normal, `UniqueFactorizationMonoid.instIsIntegrallyClosed` örneğidir (instance). @prop:intx-field, bir yön için `isField_of_isIntegral_of_isField` ile birlikte `Algebra.IsIntegral.isField_iff_isField`'dır. @thm:intx-lying-over, maksimal idealler için `Ideal.exists_ideal_over_maximal_of_isIntegral` ve `Ideal.isMaximal_comap_of_isIntegral_of_isMaximal` ile birlikte `Ideal.exists_ideal_over_prime_of_isIntegral`'dir. @prop:intx-incomparability `Ideal.under_lt_under_of_integral_mem_sdiff`'tir. Bir başkasının üstünde bulunan bir asal `Ideal.LiesOver`'dır. @thm:intx-going-up, `Algebra.HasGoingUp` sınıfının `Algebra.HasGoingUp.of_isIntegral` örneğidir (instance). `Ideal.exists_ideal_ge_liesOver_of_le` ve kesin bir adım için `Ideal.exists_ideal_gt_liesOver_of_lt` aracılığıyla kullanılır. @thm:intx-going-down, `Algebra.HasGoingDown` sınıfının, `Mathlib/RingTheory/IntegralClosure/GoingDown.lean` dosyasındaki, kendi adı olmayan bir örneğidir (instance). Bölüm gibi, `IsDomain` ve `FaithfulSMul` olarak üstte bir tamlık bölgesi ister. `Ideal.exists_ideal_le_liesOver_of_le` ve kesin bir adım için `Ideal.exists_ideal_lt_liesOver_of_lt` aracılığıyla kullanılır. @thm:intx-finite-closure `IsIntegralClosure.finite`'tir ve son cümlesi `IsIntegralClosure.isNoetherianRing`'dir. İz formu `Algebra.traceForm`, @lem:intx-trace-form ise `traceForm_nondegenerate`'tir. @lem:intx-trace-integral `Algebra.isIntegral_trace`'tir ve @eq:intx-discriminant ile verilen diskriminant `Algebra.discr`'dir. @cor:intx-dimension kütüphane için yenidir.

## Başka kitaplar

[@atiyahmacdonald1969, Bölüm 5] bu bölümün teoremlerini ispatlar ve sonra değerleme halkalarına döner. [@eisenbud1995] kitabının “Integral Dependence and the Nullstellensatz” bölümü tam olmayı Nullstellensatz ile birleştirir. [@matsumura1986] tam genişlemeleri, yukarı çıkma ve aşağı inmeyle birlikte kısa bir kısımda ele alır.
