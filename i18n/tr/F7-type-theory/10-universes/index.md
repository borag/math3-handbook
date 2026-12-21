---
title: "Evrenler, impredikatiflik ve ispat ilgisizliği"
source: content/F7-type-theory/10-universes/index.md
source_hash: "179090b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F4, Lean'in evrenlerini bir yığın olarak tanıttı: `Prop`, sonra `Type`, sonra `Type 1`; her biri bir sonrakinin bir terimidir. F4, bütün tiplerin tipine sahip bir tip teorisinin tutarsız olduğunu belirtti ve ispatı bu cilde bıraktı (@prop:typ-no-type-in-type). Bu bölüm ispatı verir. Ayrıca Lean'in bütün tiplerin tipi yerine kullandığı kuralları açıklar (@fig:univ-opening).

::: figure fig:univ-opening {fig=f7-univ-opening width=1.0}
Lean'in evrenleri ve bazı tipleri. `Prop` önermeleri tutar; bunların arasında `∀ p : Prop, p → p` vardır, bu önerme `Prop` üzerinde niceleme yapar ve `Prop` içinde kalır. `Type`, `ℕ`, `ℕ → Prop` ve `Bool` tiplerini tutar. `Type 1`, `Type` tipini ve `∀ α : Type, α → α` tipini tutar; bu tip `Type` üzerinde niceleme yapar ve bu yüzden bir düzey yukarı çıkar. Her evren, üstündeki evrenin bir terimidir.
:::

`examples/F7/univ` Go paketi, düzey ifadelerinin eşitsizliklerine karar verir ve tümevarımsal bildirimler üzerinde büyük eleme testini çalıştırır. Ayrıca Hurkens'in terimini, bütün tiplerin tipine sahip olan Bölüm 7'deki denetleyicide denetler; bu denetleyicide terim sonsuza kadar indirgenir. Lean 4.36.0 bu bölümün evrenlerini denetler ve her tip için bir kodu olan bir evrenin `False` verdiğine dair bir ispatı denetler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tip olarak evrenleri kod olarak evrenlerden ayırmak ve kümülatifliğin neyi eklediğini, onun yerine `ULift`'in ne yaptığını söylemek;
- Lean'de bir Π-tipinin evrenini `imax` ile hesaplamak ve düzey ifadeleri arasındaki bir eşitsizliğe karar vermek;
- `Prop` içine giden bir Π-tipinin neden bir önerme olduğunu ve bunun ne kazandırıp neye mal olduğunu açıklamak;
- Girard paradoksunun Hurkens biçimini terim terim izlemek ve teriminin neden normal biçimi olmadığını söylemek;
- tanımsal ispat ilgisizliğini ifade etmek ve hangi tümevarımsal önermelerin `Type` içine elenebileceğine karar vermek;
- bir evreni erişilemez büyüklükte bir küme olarak okumak.

## Ön koşullar

F4'ten Lean'in evrenlerini (@def:typ-universe), ispat ilgisizliğini (@prop:typ-proof-irrelevance) ve tümevarımsal tipleri bilmeniz gerekir. Bölüm 5'ten F sisteminde verilerin ve bağlaçların kodlamalarını (@def:sysf-encoding, @prop:sysf-connectives) bilmeniz gerekir. Bölüm 7'den saf tip sistemlerini (@def:dept-pts), onların özelliklerini (@lem:dept-pts-basic, @thm:dept-subject-reduction) ve yapılar hesabını (@def:dept-coc) bilmeniz gerekir. Bölüm 8'den tümevarımsal bildirimleri ve özyineleyicileri (@def:indt-declaration, @def:indt-recursor) bilmeniz gerekir.
