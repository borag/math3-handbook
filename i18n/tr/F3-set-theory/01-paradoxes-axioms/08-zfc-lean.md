---
title: Lean'de aksiyomlar
source: content/F3-set-theory/01-paradoxes-axioms/08-zfc-lean.md
source_hash: "91a46f93"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib'de, elemanları ZFC kümeleri gibi davranan bir `ZFSet` tipi vardır. Bu kısım, bu bölümün aksiyomlarını `ZFSet` hakkında olgular olarak gösterir. F1, Kısım 10.9'daki gibi, bu kısmı Lean çalıştırmadan okuyabilirsiniz ve metin her satırı açıklar. Bütün kod listeleri Lean 4 ve Mathlib ile kontrol edilmiştir.

## ZFSet tipi

Lean'de her nesnenin bir tipi vardır ve `Set α` anlamındaki bir küme, tek bir `α` tipinin nesnelerinden oluşan bir kümedir. Böyle bir küme kendini içeremez, çünkü elemanları ile küme farklı tiplerdedir. Bu, Russell'ın Kısım 1.1'deki çıkış yoludur. Zermelo'nun kümelerini incelemek için Mathlib, nesneleri aynı tipteki nesnelerin kümeleri olan ve aralarında `x ∈ y` elemanlık bağıntısı bulunan tek bir `ZFSet` tipi kurar. Bölüm 11, `ZFSet` tipinin ağaçlardan nasıl kurulduğunu gösterir. Burada yalnızca aksiyomlarını kullanırız. Mathlib bu aksiyomları teorem olarak ispatlar.

```lean
example (x y : ZFSet) (h : ∀ z : ZFSet, z ∈ x ↔ z ∈ y) : x = y :=
  ZFSet.ext h

example (x : ZFSet) : x ∉ (∅ : ZFSet) :=
  ZFSet.notMem_empty x
```

İlk liste genişleme aksiyomudur: `x` ile `y` aynı elemanlara sahiptir diyen `h` hipotezinden, `ZFSet.ext` teoremi `x = y` sonucunu verir. İkincisi, `ZFSet` tipinin boş kümesi `∅` hiçbir eleman içermez der. `example` sözcüğü bir olguyu ifade eder ve onu adsız olarak ispatlar. `:=` işaretinden sonraki terim ispattır.

## Küme üreten aksiyomlar

```lean
example (a b z : ZFSet) : z ∈ ({a, b} : ZFSet) ↔ z = a ∨ z = b :=
  ZFSet.mem_pair

example (A y : ZFSet) : y ∈ A.sUnion ↔ ∃ z ∈ A, y ∈ z :=
  ZFSet.mem_sUnion

example (A y : ZFSet) : y ∈ A.powerset ↔ y ⊆ A :=
  ZFSet.mem_powerset

example (A y : ZFSet) (p : ZFSet → Prop) : y ∈ ZFSet.sep p A ↔ y ∈ A ∧ p y :=
  ZFSet.mem_sep
```

Her satır, “$y$, ancak ve ancak bir koşul sağlanıyorsa yeni kümededir” biçimindedir. Bu, Kısım 1.3 ve 1.4'teki bir aksiyomun güçlü biçimidir. `{a, b}` ikilisinin elemanları `a` ve `b`'dir. Metinde $\bigcup A$ diye yazılan `A.sUnion` birleşiminin elemanları, `A`'nın elemanlarının elemanlarıdır. `A.powerset` kuvvet kümesinin elemanları `A`'nın alt kümeleridir. `ZFSet.sep p A` kümesi $\{y \in A : p(y)\}$ kümesidir. Burada `p`, yalnızca Kısım 1.2'deki bir formül değil, kümelerin `ZFSet → Prop` tipindeki herhangi bir özelliği olabilir. Lean özellikler üzerinde niceleme yapabilir, bu yüzden tek bir `ZFSet.mem_sep` teoremi, ayırma şemasının tamamının yerini tutar.

Değiştirme de aynı biçimdedir. Kümelerden kümelere giden bir `f` fonksiyonu için `ZFSet.image f A`, $f[A]$ kümesidir. `ZFSet.mem_image` teoremi, `y ∈ ZFSet.image f A` ifadesinin, ancak ve ancak bir `z ∈ A` için `f z = y` ise doğru olduğunu söyler. Mathlib, `f` fonksiyonunun, `ZFSet.Definable₁ f` tip sınıfı örneği anlamında tanımlanabilir olmasını ister. Bu kitaptaki fonksiyonlar için Lean bu örneği kendisi bulur, örneğin `ZFSet.image (fun x => ({x} : ZFSet)) A` ifadesinde olduğu gibi.

## Sonsuzluk ve temel

```lean
example : (∅ : ZFSet) ∈ ZFSet.omega :=
  ZFSet.omega_zero

example (n : ZFSet) (h : n ∈ ZFSet.omega) : insert n n ∈ ZFSet.omega :=
  ZFSet.omega_succ h

example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ :=
  ZFSet.regularity x h

example (x : ZFSet) : x ∉ x :=
  ZFSet.mem_irrefl x
```

`ZFSet.omega` kümesi $\omega$'dır. İlk iki satır onun tümevarımsal olduğunu söyler: `∅` onun elemanıdır ve her `n` ile birlikte, $n \cup \{n\} = S(n)$ olan `insert n n` de onun elemanıdır. Üçüncü satır, @def:zfc-foundation içindeki biçimiyle temel aksiyomudur: boş olmayan her `x` kümesinin, $x \cap y = \emptyset$ olan bir `y` elemanı vardır. Son satır, @thm:zfc-no-self-member içindeki madde 1'dir.

## Russell'ın argümanı

Kısım 1.1'deki Russell paradoksunun ispatı yalnızca bir bağıntının mantığını kullanır. Bu yüzden onu herhangi bir `α` tipi üzerindeki herhangi bir `mem` bağıntısı için ifade edebilir ve iki durumla ispatlayabiliriz.

```lean
theorem no_russell_set {α : Type} (mem : α → α → Prop) :
    ¬ ∃ r, ∀ x, mem x r ↔ ¬ mem x x := by
  rintro ⟨r, hr⟩
  by_cases hrr : mem r r
  · exact (hr r).mp hrr hrr
  · exact hrr ((hr r).mpr hrr)

theorem no_universal_set (U : ZFSet) : ∃ x, x ∉ U := by
  let r := ZFSet.sep (fun x => x ∉ x) U
  refine ⟨r, fun hU => ?_⟩
  by_cases h : r ∈ r
  · exact (ZFSet.mem_sep.mp h).2 h
  · exact h (ZFSet.mem_sep.mpr ⟨hU, h⟩)
```

`no_russell_set` içinde `rintro ⟨r, hr⟩` satırı bir `r` ve `hr` olgusunu alır. `hr` olgusu, her `x` için `mem x r` ifadesinin, ancak ve ancak `mem x x` doğru değilse doğru olduğunu söyler. İki durum, @fig:zfc-russell içindeki resmin iki durumudur. `mem r r` ise `(hr r).mp` onu `¬ mem r r` hâline getirir. Bu, `hrr` üzerine uygulanınca çelişki verir. Değilse `(hr r).mpr`, `mem r r` sonucunu verir.

`no_universal_set` teoremi, metindeki @thm:zfc-no-universal-set ile aynıdır. `r` kümesi $\{x \in U : x \notin x\}$ kümesidir ve `refine` satırından sonraki hedef, `hU : r ∈ U` hipotezinden bir çelişki türetmektir. `r ∈ r` ise `ZFSet.mem_sep`, `r ∉ r` olduğunu söyler. `r ∉ r` ise `r`, `U` içindedir ve $x \notin x$ koşulunu sağlar, bu yüzden `ZFSet.mem_sep` onu `r` içine koyar. Mathlib'de ayrıca `ZFClass` tipi olarak sınıflar vardır ve bütün kümelerin sınıfının kendi elemanı olmadığını `ZFClass.univ_notCMem_univ` olarak ispatlar.

::: check chk:zfc-lean
1. Bu kısmın hangi teoremi ayırma şemasıdır ve Lean'de neden tek bir teorem yeter?
2. `ZFSet.omega_succ` içinde `insert n n`, Kısım 1.5'teki gösterimde neyin yerine geçer?
3. `no_universal_set` içinde ikinci durum, `r ∈ r` sonucunu göstermek için hangi hipotezi kullanır?
:::
