---
title: "Notlar"
source: content/F6-category-theory/13-mathlib/notes.md
source_hash: "09893b7e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

2020 tarihli Mathlib makalesi, Lean 3'teki kütüphaneyi betimler [@mathlib2020]. Aralık 2019'da `category_theory` klasöründe, limitler ve kolimitler, monadik eşleniklikler ve monoidal kategorilerle birlikte, $6299$ satır kod ve $1560$ bildirim vardı. Makale @sec:ctml-bundled kısmındaki seçimleri açıklar: yarı paketli `group X` biçimindeki yapı sınıfları ve ispatlarıyla birlikte paketlenen morfizmalar. @sec:ctml-automation kısmındaki otomasyonu da adlandırır. Kategori teorisi kütüphanesindeki pek çok yapının aksiyomlarında `obviously` otomatik parametresi vardı. Bu parametre `tidy` taktiğini çalıştırıyordu, böylece funktörsüllük ve doğallık ispatları yazılmayabiliyordu. `reassoc` özniteliği `simp` için `_assoc` lemmalarını üretiyordu.

Mathlib sonra Lean 4'e taşındı ve kitap Lean 4 kütüphanesinin bir sürümünü sabitler [@mathlib2026]. Orada aksiyomların varsayılan ispatı `cat_disch`'tir; bu, `aesop` taktiğinin bir kural kümesi olan `aesop_cat`'i çalıştırır. `Type u`'nun ve paketli kategorilerin morfizmaları, fonksiyonların ve homomorfizmaların çevresindeki, `TypeCat.Hom` ve `GrpCat.Hom` gibi yapılardır. Bir `TypeCat.Hom`, fonksiyonu tutan tek alanlı bir yapı olan bir `TypeCat.Fun` tutar.

## Buradan nereye

F7 Tip Teorisi, @sec:ctml-categories kısmındaki evrenler de aralarında olmak üzere, Lean'in denetlediği kuralları ifade eder; F24 Büyük Ölçekli Biçimselleştirme ise Mathlib gibi büyük bir kütüphanenin yönetimini ele alır. `Math3/F6` Lean dosyaları kitabın her bölümünü bu bölümün adlarına bağlar. Mathlib'de daha fazlasını okumak için @fig:ctml-map içindeki bir dosyadan başlayın ve içe aktardığı dosyaları izleyin.

## Mathlib

Bölümün her kısmı kendi tanımlarını adlandırır. Tanımlar şöyle bağlanmıştır: `CategoryTheory.Category`, @def:ctml-category tanımına; `CategoryTheory.Bundled`, `CategoryTheory.ConcreteCategory` ve `GrpCat`, @def:ctml-bundled tanımına; `CategoryTheory.Limits.HasLimit`, @def:ctml-has-limit tanımına. Sonuçlar şöyle bağlanmıştır: `CategoryTheory.Limits.Types.limitCone`, @prop:ctml-types-limits önermesine; `GrpCat.adj`, @thm:ctml-free-group-adjunction teoremine; `CategoryTheory.yonedaEquiv`, @thm:ctml-yoneda teoremine. Proje, `Monotone.functor`'ı @prop:ctml-functor-monotone önermesine ve `GaloisConnection.adjunction`'ı @thm:ctml-galois-adjunction teoremine bağlar.

## Başka kitaplar

Mathlib makalesi [@mathlib2020], kütüphanenin tasarımının, tip sınıfları ve ad kurallarıyla birlikte, yazarlarının kaleminden bir anlatımıdır. Kitabın sabitlediği sürümün kaynağından üretilen Mathlib belgeleri [@mathlib2026], bölümdeki her adı ifadesi ve dosyasıyla birlikte listeler.
