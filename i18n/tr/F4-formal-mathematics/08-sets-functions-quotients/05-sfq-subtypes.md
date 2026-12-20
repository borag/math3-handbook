---
title: Kümeler tip olarak
source: content/F4-formal-mathematics/08-sets-functions-quotients/05-sfq-subtypes.md
source_hash: "30f574b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir `s : Set α` kümesi bir yüklemdir, ama birçok önerme bir tip ister: bir fonksiyonun tanım kümesi, bir `Equiv` içindeki terimlerin tipi ya da bir yapının taşıyıcısı. Kısım 4.2, `{x : α // p x}` alt tipini tanıtmıştı (@def:cls-subtype). Bu kısım, Mathlib'in her kümeyi böyle bir alt tipe çevirdiğini ve bunun fonksiyonlar ile ispatları için ne anlama geldiğini gösterir.

## Kümelerden tiplere zorlama

Lean'in bir tip beklediği yerde bir küme göründüğünde Lean `↥s` zorlamasını ekler. Bu, `{x : α // x ∈ s}` alt tipidir ve onun bir terimi, bir elemanla üyelik ispatından oluşan bir ikilidir:

```lean
def F4.nonneg : Set ℝ := {x | 0 ≤ x}

def F4.two : F4.nonneg := ⟨2, by norm_num [F4.nonneg]⟩

#check F4.two
#check (F4.two : ℝ)
```

```text
F4.two : ↑F4.nonneg
↑F4.two : ℝ
```

`F4.two` teriminin tipi `↑F4.nonneg` olarak yazdırılır: ok, kümenin bir tipe zorlandığını gösterir. İkinci satır geri zorlar: alt tipin bir teriminden, `ℝ` içindeki değerine gider, bu da `Subtype.val` işlemidir. `x : ↥s` için değer `x.val` ya da `(x : α)` ile, üyelik ispatı ise `x.property` ya da `x.2` ile yazılır. @fig:sfq-subtype iki yönü çizer.

::: figure fig:sfq-subtype {fig=f4-sfq-subtype width=1.0}
Negatif olmayan gerçek sayıların `s` kümesinin `↥s` alt tipi. Terimlerinin her biri, bir gerçek sayı ile bu sayının `s` içinde olduğunu söyleyen bir `h` ispatından oluşan bir ikilidir ve `Subtype.val` ikiliyi sayıya gönderir. `-1` sayısı bir gerçek sayıdır, ama `↥s` içindeki hiçbir terim ona gitmez.
:::

Zorlama her küme için çalışır. Bütün küme `Set.univ` bir tip olur ve bir fonksiyon önce bir küme, sonra onun bir elemanını alabilir:

```lean
#check ((Set.univ : Set ℕ) : Type)
#check fun (s : Set ℕ) (x : s) => x.val + 1
```

```text
↑Set.univ : Type
fun s x => ↑x + 1 : (s : Set ℕ) → ↑s → ℕ
```

İkinci tip, Bölüm 2'deki gibi bir bağımlı fonksiyon tipidir: `x` argümanının tipi `s` argümanına bağlıdır.

## Bir küme üzerinde fonksiyonlar

F1 bir fonksiyonu sık sık tanım kümesinin bir parçasıyla sınırlar. Kare alma `ℝ` üzerinde bire bir değildir, ama negatif olmayan gerçek sayılar üzerinde bire birdir. Lean'de bunu söylemenin iki yolu vardır. Birinci yol, alt tip üzerinde bir fonksiyon tanımlar. Değerleri yine alt tipin içinde kalmalıdır, bu yüzden her değer bir ispat taşır:

```lean
def F4.sq : F4.nonneg → F4.nonneg := fun x => ⟨(x : ℝ) ^ 2, by
  show (0 : ℝ) ≤ (x : ℝ) ^ 2
  positivity⟩

example : Function.Injective F4.sq := by
  intro x y h
  have hx : (0 : ℝ) ≤ x := x.2
  have hy : (0 : ℝ) ≤ y := y.2
  have h' : (x : ℝ) ^ 2 = (y : ℝ) ^ 2 := congrArg Subtype.val h
  apply Subtype.ext
  nlinarith [sq_nonneg ((x : ℝ) - y), sq_nonneg ((x : ℝ) + y)]
```

`show` satırı, `(x : ℝ) ^ 2 ∈ F4.nonneg` üyeliğini `positivity` taktiğinin ispatladığı bir eşitsizliğe açar. Bire birlik ispatında `h`, ikililer arasında bir eşitliktir. `congrArg Subtype.val h` terimi onu değerler arasında bir eşitliğe çevirir ve `Subtype.ext`, `x = y` hedefini aynı biçimde `(x : ℝ) = y` hedefine indirger. Üyelik ispatları, ispat ilgisizliği sayesinde eşitlikte rol oynamaz.

İkinci yol fonksiyonu `ℝ` üzerinde tutar ve bire birliği küme üzerinde `Set.InjOn` ile söyler:

```lean
example : Set.InjOn (fun x : ℝ => x ^ 2) {x | 0 ≤ x} := by
  intro x hx y hy h
  have hx' : 0 ≤ x := hx
  have hy' : 0 ≤ y := hy
  simp only at h
  nlinarith [sq_nonneg (x - y), sq_nonneg (x + y)]

example : ¬ Function.Injective (fun x : ℝ => x ^ 2) := by
  intro h
  have := @h (-1) 1 (by norm_num)
  norm_num at this
```

İkinci yol çoğu zaman daha kolaydır, çünkü hiçbir değer için ispat gerekmez. Mathlib onu analiz önermeleri için kullanır: `Set.InjOn f s`, `Set.MapsTo f s t` ve `Set.SurjOn f s t`. Sonucun bir tip olması gerektiğinde, örneğin bir `Equiv` için, birinci yol gereklidir. Bire bir bir dönüşüm, tipe çevrilmiş bir küme olan görüntü kümesi üzerine bir paketli eşleme verir:

```lean
#check Equiv.ofInjective (fun n : ℕ => 2 * n) (fun a b h => by simpa using h)
```

```text
Equiv.ofInjective (fun n => 2 * n) ⋯ : ℕ ≃ ↑(Set.range fun n => 2 * n)
```

Bu, F1'deki doğal sayılar ile çift sayılar arasındaki eşlemedir, @def:sfq-equiv biçiminde.

::: check chk:sfq-subtypes
1. `s : Set ℝ` olmak üzere `x : ↥s` için `x.val` ve `x.2` nedir?
2. `F4.sq` tanımı neden bir ispat ister, `fun x : ℝ => x ^ 2` ise istemez?
3. Hangi önerme doğrudur: `Function.Injective (fun x : ℝ => x ^ 2)` mi, yoksa `Set.InjOn (fun x : ℝ => x ^ 2) {x | 0 ≤ x}` mi?
:::
