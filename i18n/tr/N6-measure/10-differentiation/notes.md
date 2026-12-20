---
title: Notlar
source: content/N6-measure/10-differentiation/notes.md
source_hash: "941c1a38"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Henri Lebesgue, 1904 tarihli derslerinde bir fonksiyonun türevinden nasıl geri kazanılacağını inceledi [@lebesgue1904]. Orada sürekli ve artan bir fonksiyonun hemen her yerde türevinin olduğunu ispatladı ve fonksiyonun türevinin integrali olmak zorunda olmadığını gösterdi. 1910'da integrali ve türevi birçok değişkene taşıdı ve integrallenebilir bir fonksiyonun ortalamalarının hemen her yerde fonksiyona yakınsadığını ispatladı [@lebesgue1910]. Bir noktaya düzenli biçimde büzülen küme aileleri üzerinden ortalamalar kullandı. Bu kümeler @sec:ldiff-nicely içindeki kümelerdir ve @def:ldiff-lebesgue-point içindeki noktalar bugün onun adını taşır.

Giuseppe Vitali, aralıklar için örtü teoremini 1908'de ispatladı ve integralleri türevlemek için kullandı [@vitali1908]. @exr:ldiff-vitali1908 onun doğru üzerindeki teoremidir. Maksimal fonksiyon daha sonra geldi. G. H. Hardy ve J. E. Littlewood onu 1930'da doğru üzerinde, bir noktada biten aralıklar üzerinden alınan ortalamalarla tanıttı [@hardylittlewood1930]. Problemi bir kriket oyuncusunun vuruş ortalamaları cinsinden ifade ettiler ve sınırları fonksiyonu azalan sırada yeniden düzenleyerek ispatladılar.

Norbert Wiener, 1939'da birçok boyutta yuvarlar üzerinden alınan ortalamalar için zayıf tip eşitsizliğini, @thm:ldiff-vitali-lemma teoremindekine benzer bir örtü argümanıyla ispatladı [@wiener1939]. Onu ergodik teorem için kullandı. Elias Stein, maksimal fonksiyonu harmonik analizin merkezî bir aracı yaptı [@stein1970, Bölüm I].

## Buradan nereye

Bölüm 11, bir $C^1$ dönüşümü $\varphi$ için değişken değiştirme formülünü, $E \mapsto m(\varphi(E))$ ölçüsünü bu bölümün teoremleriyle türevleyerek ispatlar. Bölüm 12, @prop:ldiff-measure-derivative önermesinin $\mathbb{R}^n$ üzerinde ihtiyaç duyduğu Radon ölçülerini kurar. Bölüm 13 her boyuttaki kümeleri ölçer ve aynı türden bir örtü teoremi kullanır. N5 Karmaşık Analiz, dairedeki Dirichlet problemini Poisson çekirdeği ile çözer. @prop:ldiff-approximate-identity önermesinin, radyal olarak azalan integrallenebilir bir majorantı olan çekirdekler için bir çeşitlemesi Poisson çekirdeğini kapsar ve sınırlı harmonik fonksiyonların sınır değerlerini hemen her yerde verir. Fourier analizi üzerine sonraki bir cilt, tekil integralleri maksimal fonksiyonla sınırlar.

## Başka kitaplar

Folland [@folland1999, Bölüm 3], maksimal fonksiyonu, $\mathbb{R}^n$ üzerindeki türev teoremini ve sınırlı değişimli fonksiyonları aynı sırayla işler. Stein ve Shakarchi [@steinshakarchi2005, Bölüm 3], maksimal teoremi Vitali lemması ile ispatlar, sonra doğru üzerindeki teoremleri verir. Tao [@tao2011, Kısım 1.6] önce doğru üzerinde çalışır, @exr:ldiff-hardylittlewood1930 içindeki doğan güneş lemmasını kullanır, sonra $\mathbb{R}^n$ üzerine geçer.

Mathlib'de [@mathlib2026] yerel integrallenebilir fonksiyon `MeasureTheory.LocallyIntegrable` ile gösterilir. Örtü lemması `Vitali.exists_disjoint_subfamily_covering_enlargement` adını taşır. Mathlib, bir Vitali ailesi `v` için türev teoremini `VitaliFamily.ae_tendsto_average` ile, yuvarlar için `IsUnifLocDoublingMeasure.ae_tendsto_average` ile ispatlar. Yoğunluk teoremi `Besicovitch.ae_tendsto_measure_inter_div`, bir ölçünün türevi `VitaliFamily.ae_tendsto_rnDeriv` adını taşır. Doğru üzerinde `Monotone.ae_differentiableAt`, @thm:ldiff-monotone teoreminin 1. maddesidir. `AbsolutelyContinuousOnInterval`, @def:ldiff-absolutely-continuous tanımıdır ve `intervalIntegral.integral_eq_sub_of_hasDerivAt`, türevin integrallenebilir olduğu biliniyorsa @cor:ldiff-bounded-derivative sonucunu verir. Mathlib'de $\mathbb{R}^n$ üzerinde Hardy-Littlewood maksimal fonksiyonu henüz yoktur.
