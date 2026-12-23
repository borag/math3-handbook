---
title: "Notlar"
source: content/A10-homological-algebra/02-long-exact-sequences/notes.md
source_hash: "c9a8b3e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bir tam dizi fikri Hurewicz'in 1941 tarihli bir özetinde ortaya çıkar. Kelley ve Pitcher 1947'de ona adını verdi [@kelley1947]. Zincir komplekslerinin bir kısa tam dizisi için sınır morfizmasını kurdular ve uzun homoloji dizisinin tam olduğunu ispatladılar. Ayrıca direkt limitlerin tamlığı koruduğunu, ters limitlerin ise korumadığını gösterdiler. Eilenberg ve Steenrod uzun tam diziyi homoloji teorisinin bir aksiyomu yaptı ve Mayer ile Vietoris'in dizisine adını verdi [@eilenbergsteenrod1952]. Burada tarihi [@weibel1999] içindeki gibi izliyoruz.

Bockstein 1942'de farklı katsayılarla homolojiyi inceledi [@bockstein1942] ve @sec:lexh-bockstein kısmındaki bağlantı morfizması onun adını taşır. Puppe 1958'de, uzayların bir dönüşümünün ve konisinin sonu olmadan süren bir dizi verdiğini ve dönüşümün üç adım sonra, bir işaretle, bir süspansiyon olarak geri geldiğini buldu [@puppe1958]. @thm:lexh-rotation bunun kompleksler için olan biçimidir.

## Buradan nereye

Bölüm 4, bir türetilmiş funktörün uzun tam dizisini kurmak için @thm:lexh-long-exact ve @prop:lexh-natural sonuçlarını kullanır ve bir limitin eklediği terimi bulur. Bölüm 5, @eq:lexh-bockstein dizisini parçalar. Bölüm 8, @exr:lexh-couple alıştırmasının adımını sonu olmadan tekrarlar ve bu bir spektral dizi verir. Bölüm 11, @thm:lexh-rotation teoremini ve örgüyü aksiyomlara dönüştürür. Bölüm 12'de @eq:lexh-phi içindeki $\varphi$ morfizması tersinir olur, dolayısıyla orada her kısa tam dizi bir üçgendir.

Mathlib'de [@mathlib2026] uzun tam dizi, iki eşiyle birlikte `CategoryTheory.ShortComplex.ShortExact.homology_exact₁`, bağlantı morfizması `CategoryTheory.ShortComplex.ShortExact.δ`'dır. Koni `CochainComplex.mappingCone`'dur.

## Başka kitaplar {#sec:lexh-other-books}

Kashiwara ve Schapira [@kashiwaraschapira2006, Bölüm 11] koniyi, bizim gibi, bir toplamsal kategoride ele alır. İşaretler her yerde aynı değildir.

- Mathlib'in konisi @def:lexh-cone tanımındakidir. Ama koni üçgeninin üçüncü morfizması $-\pi$'dir. Demek ki onun için @prop:lexh-triangle-sign önermesindeki $\delta$ ile karşılaştırmada işaret yoktur. @exr:lexh-negative gereğince onun üçgenleri aynı kuralla döner.
- Weibel [@weibel1994, Kısım 1.5], $f$'nin ters işaretiyle, $d(a, b) = (-da,\ db - fa)$ yazar. $(a, b) \mapsto (-a, b)$ izomorfizması bir koniden ötekine götürür. Onun kaydırması öbür yöne gider, dolayısıyla onun $A[-1]$'i bu kitabın $A[1]$'idir.

Üçgenler hakkındaki bir önermeyi kopyalamadan önce, üçüncü morfizmayı @ex:lexh-sign gibi küçük bir örnek üzerinde karşılaştırın.
