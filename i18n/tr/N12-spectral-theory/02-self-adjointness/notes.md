---
title: "Notlar"
source: content/N12-spectral-theory/02-self-adjointness/notes.md
source_hash: "08c5376b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hellinger ve Toeplitz 1910'da, $\ell^2$'nin tamamında tanımlı simetrik bir operatörün sınırlı olduğunu ispatladı [@hellingertoeplitz1910]. Demek ki kuantum mekaniğinin, simetrik ve sınırsız olan operatörleri her yerde tanımlanamaz ve tanım kümesi operatörün bir parçası olur.

Aynı yıl Weyl, tekil bir ucu olan $-(p u')' + q u = \lambda u$ denklemini inceledi [@weyl1910b]. @lem:sadj-weyl-circles içindeki iç içe çemberleri buldu, limit nokta ve limit çember durumlarını ayırdı ve keyfî fonksiyonları çözümler cinsinden açtı; @exr:sadj-weyl-1910 onun akıl yürütmesini izler. Çalışması soyut teoriden yirmi yıl önce geldi ve tekil bir ucun yalnızca limit çember durumunda bir sınır koşuluna ihtiyaç duyduğunu daha o zaman gösterdi.

Von Neumann bu teoriyi 1930'da, yeni kuantum mekaniğine sağlam bir temel vermek için kurdu [@vonneumann1930]. Sınırsız bir operatörün eşleniğini tanımladı ve simetrik operatörleri, hipermaksimal dediği öz-eşlenik operatörlerden ayırdı. Cayley dönüşümüyle simetrik operatörlerin incelenmesini izometrilerin incelenmesine dönüştürdü. Eksiklik indeksleri ve @thm:sadj-extensions ile @exr:sadj-von-neumann-1930 içindeki gibi, bütün simetrik ve öz-eşlenik genişlemelerin betimlenmesi onundur. Bir eşlenik alma dönüşümüyle verilen ölçüt, yani @thm:sadj-von-neumann-conjugation da ona uzanır. Stone, 1932 tarihli kitabında teorinin tam bir anlatımını verdi [@stone1932].

## Buradan nereye

Bölüm 4, sınırsız öz-eşlenik operatörler için spektral teoremi @prop:sadj-cayley önermesindeki Cayley dönüşümü üzerinden ispatlar. Bölüm 5, öz-eşlenik operatörlerin tam olarak üniter grupların üreteçleri olduğunu gösterir. Bölüm 6, alttan sınırlı simetrik bir operatörün bir genişlemesini, Friedrichs genişlemesini seçer; $C_c^\infty(0, 1)$ üzerindeki $-\frac{d^2}{dx^2}$ için bu, Dirichlet koşuludur. Bölüm 7, @exr:sadj-bounded-perturbation alıştırmasını Kato-Rellich teoremine genişletir.

## Başka kitaplar

[@reedsimon1972, Kısım VIII.2] temel ölçütü ispatlar, [@reedsimon1975, Kısım X.1] ise eksiklik indekslerini ve von Neumann'ın genişlemelerini ele alır. [@schmudgen2012, Bölüm 3] simetrik ve öz-eşlenik operatörleri, Bölüm 13 Cayley dönüşümüyle genişlemeleri, Bölüm 15 ise iki tekil uç için atladığımız bütün ayrıntılarla Sturm-Liouville operatörlerini ve Weyl alternatifini ele alır. [@teschl2014, Bölüm 2] öz-eşlenikliğe ve öz-eşlenik genişlemelere kısa bir giriştir; Bölüm 9'u bir boyutlu Schrödinger operatörlerini ve Weyl alternatifini ele alır.

@prop:sadj-inverse-square önermesindeki $\frac{c}{x^2}$ potansiyeli için $\infty$ ucu, @prop:sadj-bounded-below gereğince limit noktadır. Demek ki @cor:sadj-weyl-self-adjoint sonucunun iki tekil uç için olan sürümü gereğince [@teschl2014, Bölüm 9], $C_c^\infty(0, \infty)$ üzerindeki minimal operatör, ancak ve ancak $c \ge \frac{3}{4}$ ise esasen öz-eşleniktir. $c = l(l + 1)$ için bu, $\mathbb{R}^3$'teki $-\Delta$'nın, açısal momentumu $l$ olan fonksiyonlar üzerindeki radyal kısmıdır ve yalnızca $l = 0$ bir koşul gerektirir; bu, @exr:sadj-punctured-laplacian alıştırmasının arkasındaki koşuldur.

Mathlib'de tanım kümesi olan operatörler `E →ₗ.[𝕜] F` diye yazılan `LinearPMap` olarak, yoğun tanımlı bir operatörün eşleniği ise, tanım kümesi `LinearPMap.adjointDomain` olan `LinearPMap.adjoint` olarak vardır [@mathlib2026]. Eşlenik, `LinearPMap.adjoint_isClosed` gereğince kapalıdır. `IsSelfAdjoint A`, `A`'nın eşleniğine eşit olması demektir (`LinearPMap.isSelfAdjoint_def`); `IsSelfAdjoint.dense_domain` ve `IsSelfAdjoint.isClosed` ise tanım kümesinin yoğun olduğunu ve operatörün kapalı olduğunu söyler. Simetrik operatörler `LinearPMap.IsFormalAdjoint` aracılığıyla ortaya çıkar. Temel ölçüt ve von Neumann'ın genişleme teorisi Mathlib'de yoktur.
