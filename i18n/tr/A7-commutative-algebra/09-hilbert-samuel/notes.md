---
title: "Notlar"
source: content/A7-commutative-algebra/09-hilbert-samuel/notes.md
source_hash: "6ef38f0c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert'in 1890 tarihli makalesi taban teoremini ve onun sizijiler teorisini içerir [@hilbert1890]. Bir uygulama olarak bu bölümün arkasındaki teoremi verir. Bir $I$ homojen ideali için, derecesi $n$ olan bir formu $I$'nın içine koyan bağımsız doğrusal koşulları sayın. Büyük $n$ için bunların sayısı $n$'ye göre bir polinomdur. Bu sayı, $I$'ya göre bölüm halkasının Hilbert fonksiyonudur. Hilbert'in ispatı idealin serbest modüllerle bir çözülümünü kurar; A10 bu yolu ele alır. Burada kullanılan, üreteçler üzerindeki tümevarım daha kısadır ve bir Artin halkası üzerinde işler. Krull 1938'de yerel halkaların boyut teorisini asal zincirlerinden kurdu [@krull1938]. Chevalley'nin 1943 tarihli makalesi bir yerel halkanın topolojisini ve tamlamasını inceledi [@chevalley1943]. Samuel, bir tanım idealinin katlılığını, bu idealin kuvvetlerine göre bölüm halkalarının uzunluklarıyla tanımladı ve varyetelerin kesişimleri için kullandı [@samuel1951]. Serre'in dersleri aynı sayıyı homoloji modüllerinin uzunluklarının işaret değiştiren bir toplamı olarak yazdı ve kesişim katlılıklarını Tor ile tanımladı [@serre1965].

## Buradan nereye

A6, uzunluk hakkındaki bölümünü, uzunluğun katlılıkları ölçtüğü açıklamasıyla bitirmişti. @prop:hsam-plane-curve bu sözü tutar. Bölüm 11, @eq:hsam-embedding içinde eşitliğin sağlandığı yerel halkaları, yani düzenli olanları inceler; bunların katlılığı $1$'dir. Bölüm 13, Hilbert fonksiyonlarını baş terim ideallerinden hesaplar. A16, parametre sistemlerinin ürettiği $\mathfrak{q}$ idealleri için $e(\mathfrak{q}, A) = \ell(A/\mathfrak{q})$ olan Cohen-Macaulay halkalarını inceler. G7'de bir projektif varyetenin derecesi ve Bézout teoremi Hilbert polinomundan gelir.

Mathlib'de [@mathlib2026] bir dereceli halka `GradedRing`, bir taban halkası üzerinde ise `GradedAlgebra`'dır. Bir homojen ideal `Ideal.IsHomogeneous` ya da `HomogeneousIdeal`'ın bir terimidir, bir form ise `MvPolynomial.IsHomogeneous`'tur. Bir $p(t)/(1 - t)^d$ serisinin polinomu, `Polynomial.existsUnique_hilbertPoly` ile birlikte `Polynomial.hilbertPoly`'dir. Dosya, @thm:hsam-hilbert teoreminin 3. maddesindeki gibi, bunun derecesini de verir: `Polynomial.natDegree_hilbertPoly_of_ne_zero_of_rootMultiplicity_lt`. Uzunluk, değerleri `ℕ∞` içinde olan `Module.length`'tir ve `Module.length_eq_add_of_exact` gereğince toplamsaldır. Maksimal ideal ve kalan sınıfı cismi `IsLocalRing.maximalIdeal` ve `IsLocalRing.ResidueField`'dır. @eq:hsam-embedding eşitsizliği, sağ tarafı $\mathfrak{m}$'nin üreteçlerinin en az sayısı olan `ringKrullDim_le_spanFinrank_maximalIdeal`'dır. $\dim A = \delta(A)$ eşitliği orada yükseklikler dilinde vardır. `Ideal.exists_finset_card_eq_height_of_isNoetherianRing` ve `Ideal.height_le_iff_exists_minimalPrimes`'ı, `IsLocalRing.maximalIdeal_height_eq_ringKrullDim` ile birlikte $\mathfrak{m}$'ye uygulayın. @prop:hsam-hypersurface önermesinin 3. maddesi `ringKrullDim_quotient_span_singleton_succ_eq_ringKrullDim`'dir. Kütüphanede modüller için Hilbert teoremi, Hilbert-Samuel fonksiyonu, parametre sistemi ya da bir yerel halkanın katlılığını bulamadık, dolayısıyla bunlar yeni olurdu.

## Başka kitaplar

[@atiyahmacdonald1969, Bölüm 11] aynı yolu birkaç sayfada izler. [@eisenbud1995] kitabının “Dimension and Hilbert-Samuel Polynomials” bölümü geometriden birçok örnek verir. [@matsumura1986, Kısım 14] parametre sistemleri ve katlılıkla daha ileri gider ve bir ideali, içindeki parametre idealleriyle karşılaştırır.
