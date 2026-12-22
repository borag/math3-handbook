---
title: "Notlar"
source: content/A7-commutative-algebra/02-localization/notes.md
source_hash: "b26840d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Krull boyut teorisini, yalnız bir maksimal ideali olan Noether halkaları üzerine kurdu ve bunlara Stellenringe, yani yerlerin halkaları dedi [@krull1938]. Chevalley bunlar için İngilizce local ring (yerel halka) adını aldı ve maksimal idealin kuvvetlerinin tanımladığı topolojiyi inceledi [@chevalley1943]. Zariski ve Samuel kesirler halkalarını ve iki halkanın idealleri arasındaki geçişi ele aldı [@zariskisamuel1958]. Kurulumun sıfır bölenlerle de işlemesini sağlayan, @eq:lclz-equivalence içindeki $u(at - bs) = 0$ koşuludur.

## Buradan nereye

Bölüm 4, bir idealin primer bileşenlerini ayırmak için yerelleştirmeyi kullanır. Bölüm 5, tamlık bölgeleri için tam kapalı olmanın yerel olduğunu ispatlar; Bölüm 7, $\dim A_{\mathfrak{p}}$'yi bir idealin üreteç sayısıyla sınırlar. Bölüm 8-11 yerel halkaları inceler: tamlamalarını, boyutlarını ve düzenli olanlarını. Bölüm 10, bir Dedekind bölgesinin ideallerinin yerel serbest olduğunu, Bölüm 12 ise düzlüğün yerel olduğunu ispatlar.

Mathlib'de [@mathlib2026] yerelleştirme, `IsLocalization` yüklemi ve @thm:lclz-universal teoremindeki `IsLocalization.lift` dönüşümüyle birlikte `Localization`'dır. @sec:lclz-examples kısmındaki durumlar `Localization.Away` ve `Localization.AtPrime`'dır, @prop:lclz-local ise `Localization.AtPrime.isLocalRing`'dir. @thm:lclz-prime-correspondence, `IsLocalization.isPrime_iff_isPrime_disjoint` ile birlikte `IsLocalization.orderIsoOfPrime`'dır. @prop:lclz-height `IsLocalization.AtPrime.ringKrullDim_eq_height`, @prop:lclz-noetherian ise `IsLocalization.isNoetherianRing`'dir. Modüller `LocalizedModule` ve `IsLocalizedModule`'dür. @prop:lclz-exact-local, `injective_of_localized_maximal`, `surjective_of_localized_maximal` ve `exact_of_localized_maximal` ile birlikte `Module.eq_zero_of_localization_maximal`'dır. Sıfırlayan `Module.annihilator`, destek `Module.support`, @thm:lclz-support ise `Module.support_eq_zeroLocus`'tur. @prop:lclz-fitting-generators bu biçimiyle Mathlib'de yoktur.

## Başka kitaplar

[@atiyahmacdonald1969, Bölüm 3] kesirler halkalarını ve modüllerini, yerel özellikleri ve bir yerelleştirmenin asallarını ele alır; destek alıştırmalarındadır. [@eisenbud1995, Bölüm 2] yerelleştirmeyi, spektrumun geometrisini göz önünde tutarak geliştirir. [@matsumura1986, Kısım 4] yerelleştirmeyi destek ve spektrumla birlikte ele alır.
