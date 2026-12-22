---
title: Lean'de iyi sıralamalar ve ordinaller
source: content/F3-set-theory/03-well-orders-ordinals/08-wo-lean.md
source_hash: "314193ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, Lean ve Mathlib'in bu bölümün ana sonuçlarını nasıl ifade ettiğini gösterir. F1'deki gibi, Lean'i çalıştırmadan da okuyabilirsiniz ve metin her satırı açıklar. Bütün listeler Lean 4 ve Mathlib ile kontrol edildi.

Mathlib, bu bölümün kümelerle çalıştığı yerde tiplerle çalışır. Biz $W$ üzerinde $<$ yazdığımız yerde, o bir `α` tipi üzerinde `r : α → α → Prop` bağıntısını kullanır. Mathlib'in ordinalleri von Neumann'ın kümeleri değildir: izomorfizma farkıyla iyi sıralamalardır, tıpkı @sec:wo-order-types içindeki gibi. Von Neumann'ın ordinalleri de kısmın sonunda, Mathlib'in ZFC modelinin içinde görünür.

## İyi sıralamalar

`IsWellOrder α r` sınıfı, `r` bağıntısının `α` üzerinde kesin bir doğrusal sıralama olduğunu ve iyi temelli olduğunu söyler. Boş olmayan her kümenin altında hiçbir şey bulunmayan bir elemanı varsa bağıntı iyi temellidir. Doğrusal bir sıralama için bu, en küçük eleman demektir. Yani sınıf, @def:wo-well-order ile aynı şeyi söyler.

```lean
example : IsWellOrder ℕ (· < ·) := inferInstance

example : ¬ WellFounded ((· < ·) : ℤ → ℤ → Prop) := by
  intro h
  obtain ⟨m, -, hm⟩ := h.has_min Set.univ ⟨0, trivial⟩
  exact hm (m - 1) trivial (by omega)
```

İlk satır, Lean'den `<` bağıntısının $\mathbb{N}$ kümesini iyi sıraladığının ispatını bulmasını ister ve `inferInstance` onu kütüphanede bulur. Bu, F1'deki iyi sıralama ilkesidir. İkinci liste, @ex:wo-not-well örneğindeki madde 1'dir. Alt küme içermeyen bir biçimde yazılmıştır: $\mathbb{Z}$'nin tamamının en küçük elemanı yoktur. `h`, `<` bağıntısının `ℤ` üzerinde iyi temelli olduğunu söylesin. `h.has_min` lemması, 0'ı içerdiği için boş olmayan bütün tam sayılar kümesine uygulanınca bir `m` tam sayısı ve kümenin hiçbir elemanının `m` değerinin altında olmadığını söyleyen bir `hm` ispatı verir. Ama `m - 1` kümededir ve `m` değerinin altındadır. `omega` taktiği de `m - 1 < m` önermesini ispatlar. Böylece `hm` bir çelişki verir.

## İyi sıralamaların karşılaştırılması

Mathlib, başlangıç dilimi gömmesini `InitialSeg r s` ya da `r ≼i s` diye yazar. Bu, `α` tipinin `β` tipine artan bir birebir gömülmesidir ve görüntüsü `β` tipinin bir başlangıç dilimidir. Bu dilim `β` tipinin tamamı da olabilir. Yani `Nonempty (InitialSeg r s)`, @sec:wo-comparison içindeki $A \preceq B$ bağıntısıdır. Mathlib, @thm:wo-comparison sonucunu ordinaller üzerindeki sıralama yoluyla ispatlar. Aşağıdaki liste teoremi ondan geri kazanır.

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    Nonempty (InitialSeg r s) ∨ Nonempty (InitialSeg s r) := by
  rcases le_total (type r) (type s) with h | h
  · exact Or.inl (type_le_iff.mp h)
  · exact Or.inr (type_le_iff.mp h)

example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] (f g : InitialSeg r s) : f = g :=
  Subsingleton.elim f g
```

Burada `type r`, `r` iyi sıralamasının ordinalidir. Bu, @def:wo-order-type anlamında onun sıra tipidir. Mathlib'de ordinaller doğrusal sıralıdır ve `le_total`, $\operatorname{type}(r) \le \operatorname{type}(s)$ ya da bunun tersini verir. `type_le_iff` lemması, $\operatorname{type}(r) \le \operatorname{type}(s)$ önermesinin ancak ve ancak `r` bağıntısının `s` içine bir başlangıç dilimi gömmesi varsa geçerli olduğunu söyler. `rcases` komutu iki durumu ayırır, `Or.inl` ve `Or.inr` de tarafı seçer.

İkinci örnek, teoremin @prop:wo-iso-unique önermesini de içeren teklik kısmıdır. Mathlib, `r` bağıntısının `s` içine başlangıç dilimi gömmeleri tipinin en çok bir elemanı olduğunu ispatlar. Böyle bir tipin adı `Subsingleton` olup `Subsingleton.elim`, onun herhangi iki elemanının eşit olduğunu söyler.

## Sıra tipleri, dilimler ve limitler

```lean
open Ordinal in
example : type ((· < ·) : ℕ → ℕ → Prop) = ω := type_nat_lt

open Ordinal in
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a : α) :
    typein r a < type r :=
  typein_lt_type r a

open Ordinal in
example (o : Ordinal) : o = 0 ∨ o ∈ Set.range Order.succ ∨ Order.IsSuccLimit o :=
  zero_or_succ_or_isSuccLimit o

open Ordinal in
example : Order.IsSuccLimit ω := isSuccLimit_omega0
```

İlk satır, @ex:wo-order-types örneğindeki gibi, $\mathbb{N}$'nin sıra tipinin $\omega$ olduğunu söyler. `typein r a` fonksiyonu, `a` elemanının altındaki dilimin sıra tipidir. Bu, @eq:wo-typein içindeki $\operatorname{type}(W_a)$ ordinalidir. İkinci örnek, onun bütün sıralamanın tipinin altında olduğunu söyler. Onun tersi `Ordinal.enum r` fonksiyonudur ve `type r` değerinin altındaki bir ordinali, o yerdeki `α` elemanına götürür.

Üçüncü örnek @prop:wo-three-kinds ile aynıdır. Bir ordinal ya `0`'dır, ya `Order.succ` ardıl fonksiyonunun görüntü kümesindedir, ya da bir limittir. Mathlib'in limit için kullandığı ad `Order.IsSuccLimit`'tir ve onu her sıralama için tanımlar: minimal olmayan ve hemen altında hiçbir eleman bulunmayan bir eleman. Dördüncü örnek, $\omega$ ordinalinin bir limit olduğunu söyler; bu, @ex:wo-limits örneğindeki madde 1'dir.

## Von Neumann ordinalleri ve Burali-Forti

Mathlib'in Lean içinde bir ZFC modeli vardır: `ZFSet` tipi. Bu modelde `ZFSet.IsOrdinal x`, `x` kümesinin @def:wo-ordinal içindeki gibi bir von Neumann ordinali olduğunu söyler. `Ordinal.toZFSet` dönüşümü, Mathlib'in her ordinalini onun von Neumann kümesine gönderir.

```lean
example (x y : ZFSet) (hx : x.IsOrdinal) (hy : y ∈ x) : y.IsOrdinal :=
  hx.mem hy

example (x : ZFSet) (hx : x.IsOrdinal) : x.IsTransitive :=
  hx.isTransitive

example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b :=
  Ordinal.toZFSet_mem_toZFSet_iff

example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
```

İlk örnek, @prop:wo-ordinal-elements içindeki madde 1'dir: bir ordinalin elemanı bir ordinaldir. İkincisi, bir ordinalin geçişken küme olduğunu söyler. Üçüncüsü, Mathlib'in ordinalleri üzerindeki sıralamanın, onların von Neumann kümeleri arasındaki elemanlık bağıntısı olduğunu söyler. Bu, @prop:wo-ordinal-trichotomy içindeki $\alpha < \beta \iff \alpha \in \beta$ ifadesidir.

Son satır Burali-Forti paradoksudur, yani @thm:wo-burali-forti. Lean'de öz sınıf yoktur. Onun yerine bir evren hiyerarşisi vardır: 0. evrenin tipleri kümelerin rolünü oynar ve böyle tipler üzerindeki iyi sıralamaların ordinallerinden oluşan `Ordinal.{0}`, 1. evrenin bir tipidir. `Small.{0} Ordinal.{0}` ifadesi, bu ordinallerin 0. evrenin bir tipiyle birebir eşlendiğini söylerdi. `not_small_ordinal` lemması bunun doğru olmadığını söyler: kümelerin ordinalleri bir küme oluşturmaz.
