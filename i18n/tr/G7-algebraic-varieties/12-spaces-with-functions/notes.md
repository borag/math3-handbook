---
title: "Notlar"
source: content/G7-algebraic-varieties/12-spaces-with-functions/notes.md
source_hash: "f52dae63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

André Weil'in 1946 tarihli kitabı bir “soyut varyete”yi, afin uzaylardaki temsilciler ve bunların arasındaki birasyonel karşılıklarla tanımlar [@weil1946]. Bir eğrinin Jacobi varyetesini her karakteristikte kurmak için böyle varyetelere gereksinimi vardı. 1955'te Jean-Pierre Serre bir varyeteyi, açık kümeler üzerindeki fonksiyon halkalarıyla betimledi [@serre1955]. @sec:vspc-spaces kısmı bu düşünceyi izler.

Chow lemması, Wei-Liang Chow'un 1957 tarihli bir makalesinden gelir [@chow1957]. Masayoshi Nagata 1962'de her varyetenin bir tam varyetenin açık bir kısmı olduğunu gösterdi [@nagata1962b]. Aynı yılın bir makalesinde Heisuke Hironaka, boyutu $3$ olan, tam ve pürüzsüz, projektif olmayan bir varyete kullandı [@hironaka1962]. Sonlu bir grubun değişmezlerinin halkasının her karakteristikte sonlu üreteçli olduğunun, tam elemanlar ve sonlu modüllerle yapılan ispatı, Emmy Noether'in 1926 tarihli ispatıdır [@noether1926].

## Buradan nereye

A11 Cebirsel Gruplar doğrusal bir grubu kapalı bir alt grubuna böler. G13 Şemalar fonksiyonların yerine halkaların elemanlarını koyar.

Mathlib'de [@mathlib2026] bu bölümün nesneleri özel şemalardır. Şemaların türü `AlgebraicGeometry.Scheme`'dir; yapıştırma verileri `AlgebraicGeometry.Scheme.GlueData`, özellik ise `AlgebraicGeometry.Scheme.IsSeparated`'dır. `Mathlib/AlgebraicGeometry/Normalization.lean` dosyası bir şemanın bir morfizmaya göre normalleştirmesini ele alır. Bir grubun değişmezleri `FixedPoints.subalgebra`'dır ve `Algebra.IsInvariant.isIntegral`, bir halkanın sonlu bir grubun değişmezleri üzerinde tam olduğunu söyler. @def:vspc-space anlamında, değerleri $k$ içinde olan fonksiyonlarla bir fonksiyonlu uzay tanımı bulamadık.

## Başka kitaplar

Mumford'un I. bölümü ön varyeteleri, çarpımları, varyeteleri ve tam varyeteleri Kısım 5, 6 ve 9'da tanımlar [@mumford1999]. Shafarevich normal varyeteleri Bölüm II, Kısım 5'te, sonlu gruplara göre bölümleri ise Bölüm I ve II'nin örneklerinde ele alır [@shafarevich2013]. Hartshorne, Kısım II.6'da bölenleri ve doğru demetlerini karşılaştırır [@hartshorne1977]. Serre'in cebirsel gruplar ve sınıf cisimleri üzerine kitabı, varyetelerin sonlu gruplara göre bölümlerini Bölüm III'te ele alır [@serre1959].
