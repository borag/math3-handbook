---
title: Lean'de özyineleme
source: content/F3-set-theory/04-transfinite-recursion/07-tfr-lean.md
source_hash: "5350aa36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım tümevarımı, özyinelemeyi ve sabit noktaları Lean ve Mathlib ile gösterir. Daha önce olduğu gibi, Lean'i çalıştırmadan da okuyabilirsiniz, çünkü metin her satırı açıklar. Bütün listeler Lean 4 ve Mathlib ile kontrol edildi.

## Tümevarım

Mathlib, bir `α` tipi üzerindeki `r : α → α → Prop` bağıntısının iyi temelli olduğunu `WellFounded r` ile ifade eder. Tanım, her elemanın erişilebilir olduğunu söyler: bir elemandan sonsuza kadar aşağı inemezsiniz. Mathlib bunun @def:tfr-well-founded ile, yani boş olmayan her kümede bir minimal elemanın bulunmasıyla aynı şey olduğunu ispatlar.

```lean
example {α : Type} (r : α → α → Prop) (hr : WellFounded r) (P : α → Prop)
    (h : ∀ x, (∀ y, r y x → P y) → P x) (a : α) : P a :=
  hr.induction a h

example (P : Ordinal → Prop) (h : ∀ o, (∀ o' < o, P o') → P o) (o : Ordinal) : P o :=
  WellFoundedLT.induction o h

example : WellFounded (fun x y : ZFSet => x ∈ y) :=
  ZFSet.mem_wf
```

İlk örnek, $X$ kümesi yerine bir `P` özelliği alınmış hâliyle @prop:tfr-well-founded-induction önermesidir. `h` hipotezi şunu söyler: `P` özelliği `x` elemanının her öncülü `y` için sağlanıyorsa `x` için de sağlanır. İkinci örnek, Mathlib'in ordinalleri için @thm:tfr-induction içindeki madde 2'dir. Ad, `Ordinal` üzerindeki `<` bağıntısının iyi temelli olduğunu söyler ve `WellFoundedLT.induction` bu bağıntı üzerinde tümevarımdır. Üçüncü örnek, @prop:tfr-epsilon-well-founded içindeki madde 1'dir: Mathlib'in ZFC modelindeki kümeler üzerinde elemanlık bağıntısı iyi temellidir.

## Özyineleme

Özyineleme teoremi `WellFounded.fix` ile verilir. `x` noktasındaki değeri, `x` ve `x`'in öncüllerindeki değerlerden veren `G` kuralını alır ve @thm:tfr-recursion-wf teoremindeki $F$ fonksiyonunu döndürür.

```lean
example {α β : Type} (r : α → α → Prop) (hr : WellFounded r)
    (G : ∀ x, (∀ y, r y x → β) → β) (x : α) :
    WellFounded.fix (C := fun _ => β) hr G x
      = G x (fun y _ => WellFounded.fix (C := fun _ => β) hr G y) :=
  WellFounded.fix_eq hr G x
```

`WellFounded.fix_eq` lemması teoremin denklemidir: `x` noktasındaki değer, `G` kuralının `x`'e ve her `y` öncülünü kendi değerine gönderen fonksiyona uygulanmasıdır. Değerler bir `β` tipinde bulunur. `G`'nin ikinci argümanı, `y`'nin `x`'in bir öncülü olduğunun ispatını alır, yani $F \restriction \operatorname{pred}_R(x)$ kısıtlamasıdır. `(C := fun _ => β)` argümanı, değerlerin tipinin `x`'e bağlı olmadığını söyler.

## Üç durum

Ordinaller için Mathlib, @prop:tfr-three-cases önermesindeki üç durumlu özyinelemeyi `Ordinal.limitRecOn` olarak verir. Liste, @ex:tfr-iterates örneğindeki yinelemeleri onunla tanımlar ve üç kuralı kontrol eder.

```lean
noncomputable def iter (f : Ordinal → Ordinal) (a o : Ordinal) : Ordinal :=
  Ordinal.limitRecOn o a (fun _ b => f b) (fun o _ g => ⨆ x : Set.Iio o, g x.1 x.2)

example (f : Ordinal → Ordinal) (a : Ordinal) : iter f a 0 = a :=
  Ordinal.limitRecOn_zero ..

example (f : Ordinal → Ordinal) (a o : Ordinal) : iter f a (o + 1) = f (iter f a o) :=
  Ordinal.limitRecOn_add_one ..

example (f : Ordinal → Ordinal) (a o : Ordinal) (h : Order.IsSuccLimit o) :
    iter f a o = ⨆ x : Set.Iio o, iter f a x.1 :=
  Ordinal.limitRecOn_limit _ _ _ _ h
```

`iter f a o` tanımı, $F(0) = a$, $F(\beta + 1) = f(F(\beta))$ ve limitlerde supremum olarak verilen $F(o)$ değeridir. `o`'dan sonraki üç argüman üç durumdur. `0` noktasındaki değer `a`'dır. Ardıllar için kural, önceki `b` değerini `f b`'ye götürür. Bir `o` limiti için kural, `o`'nun altındaki her ordinaldeki değeri veren `g` fonksiyonunu alır. Bu değerlerin, `o`'nun altındaki ordinallerin kümesi `Set.Iio o` üzerinden supremumunu (`⨆`) döndürür. `noncomputable` sözcüğü, ordinaller sonlu nesneler olmadığı için Lean'in bu tanımı bir program olarak çalıştıramayacağını söyler. Üç örnek @prop:tfr-three-cases önermesinin üç kuralını ifade eder ve `Order.IsSuccLimit o`, `o`'nun bir limit olduğunu söyler.

## Normal fonksiyonlar ve sabit noktalar

```lean
example (a : Ordinal) : Order.IsNormal (a + ·) :=
  Ordinal.isNormal_add_right a

example (f : Ordinal → Ordinal) (hf : Order.IsNormal f) (a : Ordinal) :
    f (Ordinal.nfp f a) = Ordinal.nfp f a :=
  Ordinal.nfp_fp hf a

example (f : Ordinal → Ordinal) (a : Ordinal) (n : ℕ) : f^[n] a ≤ Ordinal.nfp f a :=
  Ordinal.iterate_le_nfp f a n

example : Ordinal.nfp (Ordinal.omega0 + ·) 0 = Ordinal.omega0 * Ordinal.omega0 :=
  Ordinal.nfp_add_zero Ordinal.omega0

example (f : Ordinal → Ordinal) (hf : Order.IsNormal f) (a : Ordinal) : a ≤ f a :=
  hf.strictMono.le_apply
```

`Order.IsNormal f`, @def:tfr-normal tanımıdır ve @ex:tfr-normal-examples içindeki madde 1, ilk örnekte ifade edilir. Mathlib'in bir sonraki sabit nokta olan `Ordinal.nfp f a` değeri $\sup_n f^n(a)$'dır ve $f^n(a)$ için `f^[n] a` yazılır. İkinci ve üçüncü örnekler @thm:tfr-fixed-point içindeki madde 1'dir: bu değer bir sabit noktadır ve her yinelemenin üstündedir. Dördüncü örnek @sec:tfr-normal ile ilgilidir: $\alpha \mapsto \omega + \alpha$ fonksiyonunun ilk sabit noktası $\omega \cdot \omega = \omega^2$'dir ve `Ordinal.omega0`, $\omega$'dır. Son örnek, @ex:tfr-increasing içindeki sonucun normal fonksiyonlar için ifadesidir.

## Mostowski çöküşü yok

Mathlib'de Mostowski çöküşü yoktur ve @thm:tfr-mostowski teoremi için bir liste vermiyoruz. Mathlib'de olan, @ex:tfr-collapse-well-order örneğindeki iyi sıralama durumudur: `Ordinal.type` bir iyi sıralamayı kendi ordinaline gönderir. `Ordinal.typein` bir noktayı, @sec:wo-lean kısmındaki gibi, altındaki dilimin ordinaline gönderir. Elemanlık bağıntısı için `ZFSet.mem_wf` ve `WellFounded.fix` özyinelemesi, ispatın kullandığı bütün parçaları verir.

::: check chk:tfr-lean
1. `WellFounded.fix` listesinde `G`'nin ikinci argümanının tipi nedir ve bölümdeki hangi kümenin yerine geçer?
2. `iter`'in üç durumundan hangisi supremumu kullanır ve hangi küme üzerinden?
3. `f^[n] a` ne demektir? `f a = a` olduğunda `Ordinal.nfp f a` nedir?
:::
