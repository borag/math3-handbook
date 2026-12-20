---
title: Notlar
source: content/F4-formal-mathematics/04-structures-and-classes/notes.md
source_hash: "c266d3c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tip sınıfları programlama dillerinden gelir. Wadler ve Blott bunları 1989'da Haskell dili için önerdi. Amaçları, `+` ya da `==` gibi tek bir adı birçok fonksiyona düzenli bir biçimde vermekti [@wadler1989]. Makaleleri, derleyicilerin bugün de kullandığı çeviriyi de verdi. Bir sınıf, sözlük adı verilen bir fonksiyon kaydına dönüşür. Sınıf kısıtı olan bir fonksiyon da bir argüman fazla alan bir fonksiyona dönüşür: bu argüman sözlüktür. Bu, Kısım 4.3'teki örnek argümanıdır ve bir örnek için yapılan arama, doğru sözlüğün aranmasıdır.

İspat asistanları bu fikri matematik için aldı. Matematikte sözlükler fonksiyonların yanında ispatları da tutar. Coq'ta Mathematical Components kütüphanesi cebir hiyerarşisini kayıtlarla ve kanonik yapılarla kurdu. Kanonik yapılar, birleştirme ipuçlarından oluşan bir mekanizmadır. Garillot, Gonthier, Mahboubi ve Rideau bu tasarımı, yani paketlenmiş sınıfları 2009'da anlattı [@garillot2009]. Lean 3 kütüphanesi Mathlib, hiyerarşisi için en başından beri tip sınıflarını kullandı. 2020 tarihli makalesi tasarımı ve maliyetlerini anlatır [@mathlib2020].

Lean 3'ün örnek araması, tablo kullanmayan bir derinlik öncelikli aramaydı. Selsam, Ullrich ve de Moura, bu aramanın elmas kulelerinde üstel zaman aldığını ve örnek döngülerinde sonsuz döngüye girebildiğini gösterdi. İkisi de Mathlib büyüklüğünde bir kütüphanede ortaya çıkar. Başlattığı ve çözdüğü hedeflerin tablosunu tutan tablolu çözümleme, Lean 4'ün aramasıdır [@selsam2020]. Kısım 4.4'teki program yalnızca çözülmüş hedeflerin tablosunu tutar.

Kısım 4.4'teki elmasların bir adı ve bir çaresi vardır. Affeldt, Cohen, Kerjean, Mahboubi, Rouhling ve Sakaguchi, analiz için kurulan bir hiyerarşide birbiriyle yarışan kalıtım yollarını inceledi ve çareye unutkan kalıtım adını verdi [@affeldt2020]. Bir sınıf, altındaki bir yolun kurabileceği her yapı için bir alan tutar. `AddMonoid` içindeki `nsmul` buna örnektir. Böylece her örnek bu alanı, zaten elinde olan değerle doldurabilir.

## Buradan nereye

Bölüm 5, Mathlib klasörlerinin bir turudur. Kısım 4.5'teki sınıflar `Mathlib/Algebra` içinde yaşar. Bölüm 7, hesap yapan taktikler arasında `decide`, `norm_num` ve `push_cast` konusuna döner. Bölüm 8, bu bölümdeki alt tipleri ve zorlamaları kullanarak kümeleri, fonksiyonları ve bölüm kümelerini tip hâline getirir. Bölüm 9, A1'in bir bölümünü biçimselleştirmek için `Module` ve paketli doğrusal dönüşümleri kullanır. Başka ciltlerde A3 Gruplar, `Group` arkasındaki teoriyi verir. F7 Tip Teorisi ise yapıların arkasındaki tümevarımsal tiplerin ve kayıtların kurallarını verir.

## Başka kitaplar

*Theorem Proving in Lean 4* [@avigad2024tpil], yapılar ve kayıtlar üzerine bir bölüm ve tip sınıfları üzerine bir bölüm içerir. Çıktı parametrelerini, varsayılan örnekleri ve zorlamaları daha ayrıntılı anlatır. *Mathematics in Lean* [@avigad2020mil], hiyerarşiler üzerine bir bölüm içerir. Bu bölüm küçük bir cebirsel hiyerarşiyi elle kurar ve unutkan kalıtımı onun üzerinde açıklar. Hiyerarşinin tasarımı için Mathlib makalesini [@mathlib2020] ve paketlenmiş sınıflar makalesini [@garillot2009] okuyun. İkincisi, başka araçlara sahip bir kütüphanenin aynı sorunları nasıl çözdüğünü gösterir.
