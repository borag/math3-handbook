---
title: "Notlar"
source: content/N11-elliptic-equations/02-sobolev-embeddings/notes.md
source_hash: "37ff089f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ortalaması $0$ olan bir fonksiyon ile gradyanı arasındaki eşitsizlikler, Poincaré'nin 1890'larda özdeğerler üzerine çalışmasına uzanır. Periyodik fonksiyonlar için olan eşitsizlik Wirtinger'in adını taşır. Payne ve Weinberger dışbükey kümeler için $\frac d\pi$ sabitini buldu [@payneweinberger1960]. İspatlarında $n \ge 3$ için bir boşluk vardır; onu 2003'te Bebendorf kapattı [@bebendorf2003].

Rellich 1930'da, iyi bir sınırı olan sınırlı bir bölge üzerinde, $H^1$'deki sınırlı bir dizinin $L^2$'de yakınsayan bir alt dizisi olduğunu ispatladı [@rellich1930]. Sobolev $p^*$ üssünü 1938'de buldu [@sobolev1938]. $u$'yu gradyanının bir potansiyeli olarak yazdı ve bu yöntem $p > 1$ için işler. Kondrachov 1945'te kompaktlığı $p^*$'ın altındaki bütün üslere genişletti [@kondrachov1945]. Morrey 1938'de, düzlemde doğrusal olmayan eliptik denklemlerin çözümlerinin Hölder sürekli olduğunu gösterdi [@morrey1938].

Doğrular boyunca integral alarak yapılan ispat yirmi yıl sonra geldi. Onu Gagliardo ve Nirenberg birbirinden bağımsız olarak buldu ve ispat $p = 1$'i de içerir [@gagliardo1958; @nirenberg1959]. Arkasındaki geometrik lemma, Loomis ve Whitney'nin iki sayfalık bir makalesindendir [@loomiswhitney1949].

Trudinger, $p = n$ için olan eşitsizliği 1967'de üstel fonksiyonun serisiyle ispatladı [@trudinger1967]. Yudovich 1961'de bu türden bir eşitsizlik yayımlamıştı [@yudovich1961]. Moser üstteki en iyi sabiti buldu [@moser1971]. $1 < p < n$ için en iyi sabitler Aubin ve Talenti'nindir [@aubin1976; @talenti1976].

## Buradan nereye

Bölüm 3, $H_0^1(U)$'da denklemleri çözmek için Poincaré eşitsizliklerini, izin verilen sağ tarafları bulmak için Sobolev üssünü kullanır. Bölüm 4 $L^2$'de çok sayıda türevi sınırlar ve @thm:esm-embedding bunları sürekli türevlere çevirir. Hölder uzayları Bölüm 6'nın ortamıdır. Bölüm 8'de kompaktlık özdeğerleri, $p^*$'da kompaktlığın yitirilmesi ise çözümü olmayan denklemleri verir. Bölüm 9 @thm:esm-sobolev teoremini küçük yuvarlar üzerinde tekrar tekrar kullanır. N20, sonlu çevreli kümeler için izoperimetrik eşitsizliği ispatlar.

## Başka kitaplar

[@evans2010, Kısım 5.6-5.8] eşitsizlikleri, kompaktlık teoremini ve hemen her yerde türevlenebilirliği, sınırı $C^1$ sınıfından olan bölgeler üzerinde içerir. [@gilbargtrudinger2001, Kısım 7.7-7.12], bizim $p \ge n$ için yaptığımız gibi, potansiyeller üzerinden gider ve Trudinger eşitsizliğini de ispatlar. [@brezis2011, Kısım 9.3] kısa ve açıktır ve sınır durumları üzerine birçok not içerir.

Mathlib, @lem:esm-loomis-whitney lemmasının eşitsizliğini ispatın gerektirdiği biçimde, @thm:esm-sobolev teoremini ise sonlu boyutlu bir gerçek normlu uzay üzerinde kompakt destekli, $C^1$ sınıfından fonksiyonlar için içerir [@mathlib2026]. Ana önermeler, $p = 1$ için `eLpNorm_le_eLpNorm_fderiv_one` ve $p < n$ için `eLpNorm_le_eLpNorm_fderiv_of_eq`'dur; ikisi de `MeasureTheory` ad alanındadır. Sınırlı destekler için `eLpNorm_le_eLpNorm_fderiv_of_le` daha küçük üsleri içerir. Kullandığımız Mathlib sürümünde bölgeler üzerinde Sobolev uzayları, dolayısıyla Rellich ve Kondrachov teoremi yoktur.
