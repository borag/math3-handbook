---
title: Terimler, tipler ve önermeler
source: content/F4-formal-mathematics/02-terms-and-types/index.md
source_hash: "950a27bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de Lean'i bir araç olarak kullandınız: bir ispat yazdınız ve infoview geriye ne kaldığını gösterdi. Bu bölüm aracın kapağını açıyor. Lean tek türden bir nesne tanır, yani terimi, ve her terimin bir tipi vardır. Bir sayı, `ℕ` tipinde bir terimdir. Bir fonksiyon, bir fonksiyon tipinde bir terimdir. Bir önerme de bir tiptir ve önermenin ispatı o tipte bir terimdir. @fig:typ-opening bu iki okumayı yan yana koyuyor.

::: figure fig:typ-opening {fig=f4-typ-opening width=1.0}
Tek bir resmin iki okuması. Solda küme teorisi: 3 sayısı $\mathbb{N}$ kümesinin bir elemanıdır. Sağda tip teorisi: `3` terimi `ℕ` tipindedir ve `h` terimi `2 + 2 = 4` tipindedir. Bir önerme bir tiptir ve ispatı o tipte bir terimdir.
:::

Bölüm, Lean'in dilini bu tek fikirden kurar. Önce terimlerle ve tipleriyle, sonra fonksiyonlarla başlar. Ardından sonucun tipinin argümana bağlı olduğu bağımlı fonksiyon tipleri ve tiplerin tipleri olan evrenler gelir. Bunlarla önermeler tip olur ve F1'deki her mantık kuralı terimler için bir kurala dönüşür. Son üç kısım yeni tipler yapar: tümevarımsal tipler, bu tipler üzerinde özyineleme ve tümevarım, ve Lean'in hesaplayarak kontrol ettiği eşitlik.

Bölümü, Bölüm 1'deki gibi Lean açıkken okuyun. Her listeyi yazın, imleci her satırın üzerine koyun ve Lean'in ne cevap verdiğini okuyun.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- `#check` ile bir terimin tipini bulmak ve `(2 : ℕ)` ile `(2 : ℝ)` terimlerinin neden farklı olduğunu söylemek;
- `fun` ile fonksiyon yazmak, onları uygulamak ve `α → β → γ` biçimindeki körlenmiş tipi okumak;
- bir bağımlı fonksiyon tipini okumak ve `∀` işaretini bunlardan biri olarak görmek;
- bir evrenin ne olduğunu ve `Prop` ile `Type` tiplerinin neden farklı olduğunu söylemek;
- F1'deki her bağlaç ve niceleyici için ispatı bir terim olarak yazmak;
- bir tümevarımsal tip tanımlamak ve onun üzerinde örüntü eşleme ve özyinelemeyle fonksiyonlar tanımlamak;
- `Nat.rec` özyineleyicisini okumak ve tümevarımı `Prop` içine özyineleme olarak görmek;
- `rfl` teriminin bir eşitliği ne zaman ispatladığını ve ne zaman bir ispatın tümevarım gerektirdiğini ayırt etmek.

## Ön koşullar

Bu kitabın Bölüm 1'ine ihtiyacınız var: editör, infoview ve dört tür hata. F1'den Bölüm 1 ve 2'deki mantığa, Bölüm 7'deki tümevarıma, Bölüm 11'deki Peano sistemine ve özyineleme teoremine (@def:peano-system, @thm:recursion-theorem) ihtiyacınız var. F1, @sec:quantifiers-in-lean ve @sec:numbers-in-lean bu bölümün bir kısmını Lean içinde zaten göstermişti. Burada ona gerekçeleri veriliyor.
