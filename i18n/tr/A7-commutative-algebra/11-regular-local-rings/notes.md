---
title: "Notlar"
source: content/A7-commutative-algebra/11-regular-local-rings/notes.md
source_hash: "d39e4174"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Krull'un 1938 tarihli makalesi yerel halkaların boyut teorisi üzerinedir [@krull1938] ve düzenli yerel halka kavramı ona dayanır. Zariski'nin 1947 tarihli makalesi, soyut bir cebirsel varyetenin basit noktası kavramı üzerinedir [@zariski1947]. Mükemmel olmayan bir cisim üzerinde düzenli bir nokta türevlerle yapılan testi geçemeyebilir (@exr:rlr-zariski). 1959'da Auslander ve Buchsbaum her düzenli yerel halkanın bir tek türlü çarpanlama bölgesi olduğunu ispatladı [@auslanderbuchsbaum1959]. Nagata'nın 1962 tarihli kitabı yerel halkalara ayrılmıştır [@nagata1962]. Tekil noktaları olan bir varyetenin yerine, o noktaların dışında onunla çakışan düzenli bir varyete konabilir mi? Hironaka 1964'te, karakteristiği $0$ olan her cisim üzerinde bunun yapılabildiğini ispatladı [@hironaka1964].

## Buradan nereye

Bölüm 12, bir halkanın boyutunu düz bir dönüşümün liflerinin boyutlarıyla karşılaştırır. A16, @sec:rlr-regular-rings kısmının ifade ettiği iki teoremi ispatlar. Orada bir yerel Noether halkası ancak ve ancak her sonlu üreteçli modülün sonlu bir serbest çözülümü varsa düzenlidir. G7, bir varyetenin teğet uzayını $\mathfrak{m}/\mathfrak{m}^2$'nin duali olarak tanımlar ve @thm:rlr-jacobian teoremindeki matrisin rankı bir noktada $n - d$ olduğunda o noktaya pürüzsüz der. Pürüzsüz bir noktanın yalnız bir bileşen üzerinde bulunduğunu göstermek için @thm:rlr-domain teoremini kullanır. Boyutu $1$ olan düzenli yerel halkalar, pürüzsüz eğrilerin ve tam sayılar halkalarının yerel halkalarıdır.

Mathlib'de [@mathlib2026] kotanjant uzay `IsLocalRing.CotangentSpace`'tir; bu, `Ideal.Cotangent`'ın bir özel durumudur. @prop:rlr-dim-edim önermesinin 1. maddesi `IsLocalRing.spanFinrank_maximalIdeal_eq_finrank_cotangentSpace`, 2. maddesi `ringKrullDim_le_spanFinrank_maximalIdeal`'dır. Düzenli bir yerel halka `IsRegularLocalRing`'dir. Kütüphane, `isRegularLocalRing_iff` içindeki gibi, boyutu $\mathfrak{m}$'nin üreteçlerinin en az sayısıyla karşılaştırır ve `IsRegularLocalRing.iff_finrank_cotangentSpace` bizim tanımımızı verir. @def:rlr-regular-local tanımından sonraki test `IsRegularLocalRing.of_spanFinrank_maximalIdeal_le`'dir. Gömme boyutunun $0$ olması ve en çok $1$ olması `IsLocalRing.finrank_cotangentSpace_eq_zero_iff` ve `IsLocalRing.finrank_cotangentSpace_le_one_iff`'tir. Düzenli bir halka, buradaki gibi bütün asal ideallerle tanımlanan `IsRegularRing`'dir. Halka olarak düzenli olan bir yerel halka, `IsRegularLocalRing.of_isRegularRing_of_isLocalRing` gereğince düzenli bir yerel halkadır. Karşıtı Serre teoremidir. @prop:rlr-polynomial `Polynomial.isRegularRing_of_isRegularRing`, sonlu sayıda değişken için ise `MvPolynomial.isRegularRing_of_isRegularRing`'dir. Kütüphanede her Dedekind bölgesini düzenli bir halka yapan bir örnek (instance) de vardır. `Ideal.subset_union_prime` teoremi ailedeki iki idealin asal olmamasına izin verir, dolayısıyla @lem:rlr-avoid ondan doğrudan çıkar. Kontrol ettiğimiz sürümde düzenli yerel halkalar, tanımlar ve polinom halkalarıyla birlikte, iki dosyadadır. @thm:rlr-domain, @thm:rlr-graded, @prop:rlr-quotient ve @thm:rlr-jacobian bunların önermeleri arasında değildir.

## Başka kitaplar

[@atiyahmacdonald1969] kitabının boyut teorisi üzerine olan son bölümü, düzenli yerel halkaları dereceli halka aracılığıyla ele alır. [@matsumura1986], Serre teoremini ve Auslander ile Buchsbaum teoremini homolojik yöntemlerle ispatlar. [@eisenbud1995] kitabında geometriden birçok örnek vardır.
