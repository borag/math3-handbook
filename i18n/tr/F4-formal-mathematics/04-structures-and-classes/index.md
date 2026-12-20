---
title: Yapılar, sınıflar ve örnekleri
source: content/F4-formal-mathematics/04-structures-and-classes/index.md
source_hash: "a9ebc9d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1'de bir vektör uzayı, iki işlemi ve sekiz aksiyomu olan bir kümedir. Mathlib'de ise bir yapıdır: işlemleri ve aksiyomların ispatlarını alanlarında tutan bir değerdir. Lean bu yapıları sizin için bulur. `Fin 3 → ℝ` tipinden iki vektör için `u + v` yazdığınızda Lean toplamayı bir tip sınıfı örnekleri tablosunda arar. Vektör uzayları hakkındaki bir lemma `Module ℝ (Fin 3 → ℝ)` istediğinde de Lean onu daha küçük parçalardan kurar. @fig:cls-opening, Mathlib'in cebir için kullandığı sınıfların bir bölümünü gösteriyor.

::: figure fig:cls-opening {fig=f4-cls-opening width=1.0}
Mathlib'in cebirsel hiyerarşisinin bir bölümü. Düz bir ok, bir sınıftan onu genişleten sınıfa gider ve aradaki bazı sınıflar çizilmemiştir. Kesikli oklar, `Module R M` için `Semiring R` ve `AddCommMonoid M` örneklerinin argüman olarak gerektiğini gösterir. Sağda, A1'deki vektör uzayının sekiz aksiyomu var ve her birinin yanında onu ifade eden Mathlib lemması yazılı.
:::

Bölüm, Lean'in kayıtları olan yapılarla ve bir değere bir ispat ekleyen alt tiplerle başlar. Kısım 4.3 bir yapıyı sınıfa çevirir. Kısım 4.4, Lean'in sınıfların örneklerini nasıl bulduğunu ve bir örneği bulmanın iki yolunun neden aynı cevabı vermesi gerektiğini anlatır. Kısım 4.5 resimdeki hiyerarşiyi okur ve `Module` sınıfını A1'in aksiyomlarıyla karşılaştırır. Son iki kısım, her ispatta karşılaşacağınız iki sınıf ailesini ele alır: bir sayıyı `ℕ` tipinden `ℝ` tipine taşıyan zorlamalar ve bir programın test edebildiği, karar verilebilir önermeler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- veri ve ispat içeren bir yapı tanımlamak, değerlerini kurmak ve izdüşümlerini kullanmak;
- bir alt tipi kullanmak ve Mathlib'in bir dönüşümü ispatlarıyla ne zaman paketlediğini söylemek;
- bir sınıf ve örneklerini tanımlamak, örnek argümanı alan bir fonksiyon yazmak;
- `#synth` çıktısını okumak, Lean'in bir örneği nasıl bulduğunu ve elmasın ne olduğunu açıklamak;
- `Group` ve `Module` alanlarını okumak ve bunları A3 ile A1'in aksiyomlarıyla eşleştirmek;
- `ℕ`, `ℤ`, `ℚ` ve `ℝ` arasında zorlamalarla geçmek ve zorlamaları `push_cast` ile `norm_cast` kullanarak sadeleştirmek;
- bir önermenin ne zaman karar verilebilir olduğunu ve `decide` ile `if` için ondan ne gerektiğini söylemek.

## Ön koşullar

Bu kitaptan Bölüm 2'ye ve Bölüm 3'e ihtiyacınız var: tümevarımsal tipler ve kurucuları (@def:typ-inductive-type) ile taktik ispatları. A1'den vektör uzayının aksiyomlarına ihtiyacınız var (@def:vector-space). Gruplar bir örnek olarak geçer. Teorilerini A3 verir, burada yalnızca aksiyomlarını bilmeniz yeterlidir.
