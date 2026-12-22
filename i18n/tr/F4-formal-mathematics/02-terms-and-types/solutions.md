---
title: Çözümler
source: content/F4-formal-mathematics/02-terms-and-types/solutions.md
source_hash: "4f2dacfe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:typ-terms
1. `1 / 3 : ℚ` ve `[1, 2] : List ℝ`. Listede ilk elemanın tipi ikinci elemanın tipini belirler.
2. `ℕ` bir tiptir, küme değildir ve `3 : ℕ` terim hakkında bir hükümdür, önerme değildir. `∈` işareti sağında `Set ℕ` tipinde bir terim ister ve `{n : ℕ | n < 5}` böyle bir terimdir, bu yüzden `3 ∈ {n : ℕ | n < 5}` `Prop` tipinde bir önermedir.
3. `a` ve `b` üzerine: önerme `↑a - ↑b < 0` olur ve iki sayı da çıkarmadan önce `ℤ` tipine dönüştürülür.
:::

::: answer chk:typ-functions
1. `ℕ → Bool → ℕ`.
2. `f a b + c`, `((f a) b) + c` demektir: uygulama soldan gruplanır ve `+` işaretinden daha sıkı bağlanır. `α → β → γ`, `α → (β → γ)` demektir.
3. `7`. Terim, `fun x => x + 3` fonksiyonunu `1`'e iki kez uygular.
:::

::: answer chk:typ-dependent
1. `(n : ℕ) → Fin (n + 1)`. Bu bir bağımlı fonksiyon tipidir: `n` noktasındaki değerin tipi `Fin (n + 1)`'dir ve `n`'ye bağlıdır.
2. `(x : ℝ) → 0 ≤ x ^ 2`.
3. İlk argüman `ℕ`, yani `α` tipidir. `@` olmadan Lean onu birleştirmeyle bulur: `fun n => n + 3` fonksiyonu ve `10` sayısı sırasıyla `α → α` ve `α` tiplerine sahip olmalıdır ve `10` bir doğal sayıdır.
:::

::: answer chk:typ-universes
1. `ℕ → Prop : Type`, `Prop → Prop : Type` ve `Type → Prop : Type 1`.
2. İkisi de `Type 1` içindedir ve aynı terimdir. `α → α` değerleri `Type` içinde tiplerdir, önerme değildir, bu yüzden `Prop` kuralı uygulanmaz. Argüman `Type` üzerinde dolaşır ve `Type`, `Type 1` içindedir.
3. `Type` teriminin tipi `Type 1`'dir. `Type : Type` kuralı teoriyi tutarsız yapardı (@prop:typ-no-type-in-type).
:::

::: answer chk:typ-propositions
1. `fun hpq hnq hp => hnq (hpq hp)`.
2. `p ∧ q → p`.
3. `h₁ : p` ispatı hakkındaki `P h₁` önermesi, `proof_irrel h₁ h₂` ile yeniden yazılarak `P h₂` verir. Yani bir ispat için geçerli olan her önerme, `p`'nin her ispatı için geçerlidir.
:::

::: answer chk:typ-inductive
1. Üç: `a`, `b` ve `c`. Farklı kurucular farklı terimler verir ve başka terim yoktur.
2. Kurucular `none` ve `some`'tır. Terimler `none`, `some false` ve `some true`'dur.
3. Durumlara göre bir tanım her kurucu için bir durum ister ve `False`'un hiç kurucusu yoktur. Bu yüzden durumların listesi boştur ve tanım tamdır.
:::

::: answer chk:typ-recursion
1. `l` ve `r` üzerinde, yani `BTree` tipindeki argümanlar üzerinde. `a` sayısının tipi `ℕ`'dir, `BTree` değildir.
2. Motif `fun _ => ℕ`, `0` noktasındaki değer `1` ve adım `fun _ r => 2 * r`'dir.
3. Aksi hâlde `f n = f n + 1` gibi bir tanım kabul edilirdi. O zaman `f 0 = f 0 + 1` olur, bu da `0 = 1` verir ve `False`'un bir ispatıdır.
:::

::: answer chk:typ-defeq
1. Yalnızca `3 * 1 = 3`. `1 * n` içinde ikinci argüman `n` değişkenidir, bu yüzden hesap durur. `n * 1` içinde bir adım `n * 0 + n`, sonra `0 + n` verir ve @sec:typ-defeq kısmındaki gibi orada durur.
2. `0 + n` üzerindeki hesap ikinci argümana, yani `n`'ye bakar ve `n` bir kurucu değildir. Önerme her `n` değeri için geçerlidir ama ispat `n` üzerinde tümevarım ister.
3. Hayır. `decide` önermeye karar veren bir algoritma ister ve Lean'in bütün doğal sayılar hakkındaki bir önerme için böyle bir algoritması yoktur. Bir `Decidable` tip sınıfı örneği bulamadığını bildirir.
:::

## Çözümler

::: solution exr:typ-check-ten
Lean aşağıdaki gibi cevap verir.

```text
7 : ℕ
7 - 10 : ℤ
(1, 2) : ℕ × ℝ
[true, false] : List Bool
fun n => n = 0 : ℕ → Prop
∃ n, n > 3 : Prop
Nat.succ : ℕ → ℕ
(Nat.succ, Nat.pred) : (ℕ → ℕ) × (ℕ → ℕ)
ℕ × Bool : Type
Fin (n : ℕ) : Type
```

Başka hiçbir şey belirlemediğinde `7` sayısı `ℕ` tipini alır. `Fin`, `ℕ`'den tiplere giden bir fonksiyondur, yani `ℕ → Type` içindedir. Lean onu argümanının adıyla birlikte `Fin (n : ℕ) : Type` olarak yazdırır.
:::

::: solution exr:typ-five-funs
Örneğin her biri için bir değerle:

```lean
#eval (fun (x : ℤ) => 3 * x + 1) (-2)
#eval (fun (p : ℕ × Bool) => (p.2, p.1)) (3, true)
#eval (fun (f : ℕ → ℕ) => f 0 + f 1) (fun n => n + 10)
#eval (fun (g f : ℕ → ℕ) => g ∘ f) (· + 1) (2 * ·) 5
#eval (fun (n : ℕ) => [n, n, n]) 4
```

```text
-5
(true, 3)
21
11
[4, 4, 4]
```
:::

::: hint exr:typ-tautologies
Her terime `fun` ve her hipotez için bir adla başlayın. `¬` için `¬p`'nin `p → False` olduğunu hatırlayın.
:::

::: solution exr:typ-tautologies
```lean
example (p q : Prop) : p → q → p := fun hp _ => hp
example (p q : Prop) : p ∧ q → p ∨ q := fun h => Or.inl h.1
example (p q r : Prop) : (p → q → r) → (p → q) → p → r :=
  fun f g hp => f hp (g hp)
example (p : Prop) : ¬(p ∧ ¬p) := fun h => h.2 h.1
example (p q : Prop) : (p ∨ q) ∧ ¬p → q :=
  fun h => h.1.elim (fun hp => (h.2 hp).elim) (fun hq => hq)
```

Üçüncü terim, kombinatör mantığının S kuralıdır. Son terimde `p` durumu `False` verir ve `False.elim` onu `q`'ya çevirir.
:::

::: solution exr:typ-universe-of
```lean
#check Bool
#check Bool → Prop
#check Prop → Bool
#check Type → Type
#check ∀ n : ℕ, n = n
#check List Prop
#check List Type
```

```text
Bool : Type
Bool → Prop : Type
Prop → Bool : Type
Type → Type : Type 1
∀ (n : ℕ), n = n : Prop
List Prop : Type
List Type : Type 1
```

Yalnızca `∀ n : ℕ, n = n` `Prop` içindedir. Değerleri önerme olan bir bağımlı fonksiyon tipidir, bu yüzden bir önermedir. `Bool → Prop` tipi, değerleri önerme olan fonksiyonların tipidir. Fonksiyon tipi `Type` içindedir, çünkü `Prop`, `Type`'ın bir terimidir.
:::

::: solution exr:typ-curry
```lean
example (p q r : Prop) : (p ∧ q → r) ↔ (p → q → r) :=
  ⟨fun h hp hq => h ⟨hp, hq⟩, fun h hpq => h hpq.1 hpq.2⟩
```

Bir ikilinin fonksiyonu olan `α × β → γ`, iki parçayı birer birer alan `α → β → γ` fonksiyonuyla eşleşir. Denklik, `p ∧ q` ve `p → q → r` tipleri için bu eşleşmedir: birinci yön körler, ikinci yön körlemeyi geri alır.
:::

::: hint exr:typ-de-morgan
Üçüncü yasada `p` geçerliyse `q` yanlış olmalıdır, bu yüzden `¬q`'yu ispatlayın.
:::

::: solution exr:typ-de-morgan
```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q :=
  ⟨fun h => ⟨fun hp => h (Or.inl hp), fun hq => h (Or.inr hq)⟩,
   fun h hpq => hpq.elim h.1 h.2⟩
example (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) :=
  fun h hpq => h.elim (fun hnp => hnp hpq.1) (fun hnq => hnq hpq.2)
example (p q : Prop) : ¬(p ∧ q) → ¬p ∨ ¬q :=
  fun h => (Classical.em p).elim
    (fun hp => Or.inr (fun hq => h ⟨hp, hq⟩))
    (fun hnp => Or.inl hnp)
```

İlk iki yasa hiçbir aksiyom istemez. Üçüncüde terim `¬p` ile `¬q` arasında seçim yapmalıdır ve hangisinin geçerli olduğunu yalnızca üçüncü hâlin olmazlığı söyler.
:::

::: solution exr:typ-exists
```lean
example (P Q : ℕ → Prop) : (∃ x, P x ∧ Q x) → (∃ x, P x) ∧ (∃ x, Q x) :=
  fun ⟨x, hp, hq⟩ => ⟨⟨x, hp⟩, ⟨x, hq⟩⟩
example (P : ℕ → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x :=
  ⟨fun h x hx => h ⟨x, hx⟩, fun h ⟨x, hx⟩ => h x hx⟩
```

Birinci önermenin karşıtı, `P x := x = 0` ve `Q x := x = 1` için geçersizdir. Her birinin bir tanığı vardır ama hiçbir sayı hem `0` hem `1` değildir.
:::

::: solution exr:typ-compose
```lean
def compose {α β γ : Type} (g : β → γ) (f : α → β) : α → γ :=
  fun x => g (f x)
#check @compose
#eval compose (· + 1) (2 * ·) 5
```

```text
@compose : {α β γ : Type} → (β → γ) → (α → β) → α → γ
11
```

Üç tip de örtüktür. Lean onları `g` ve `f`'nin tiplerinden bulur: `f : α → β`, `α` ve `β`'yı belirler, `g : β → γ` ise `γ`'yı belirler.
:::

::: hint exr:typ-tree-size
`node l a r` durumunda iki tümevarım hipotezi `l` ve `r` hakkındadır. Tanımlarla ve hipotezlerle `simp only` yaptıktan sonra hedef, toplamlardan oluşan bir eşitliktir.
:::

::: solution exr:typ-tree-size
```lean
namespace F4

inductive BTree where
  | leaf : BTree
  | node (l : BTree) (a : ℕ) (r : BTree) : BTree

def BTree.mirror : BTree → BTree
  | leaf => leaf
  | node l a r => node r.mirror a l.mirror

def BTree.size : BTree → ℕ
  | leaf => 0
  | node l _ r => l.size + 1 + r.size

theorem BTree.size_mirror (t : BTree) : t.mirror.size = t.size := by
  induction t with
  | leaf => rfl
  | node l a r ihl ihr =>
    simp only [BTree.mirror, BTree.size, ihl, ihr]
    omega

end F4
```

`leaf` durumu hesapla geçerlidir. `node` durumunda hedef `r.size + 1 + l.size = l.size + 1 + r.size` olur ve `omega` onu ispatlar.
:::

::: solution exr:typ-append
```lean
namespace F4

inductive MyList (α : Type) where
  | nil : MyList α
  | cons (a : α) (l : MyList α) : MyList α

def MyList.append {α : Type} : MyList α → MyList α → MyList α
  | nil, l => l
  | cons a k, l => cons a (append k l)

theorem MyList.nil_append {α : Type} (l : MyList α) :
    append nil l = l := rfl

theorem MyList.append_nil {α : Type} (l : MyList α) :
    append l nil = l := by
  induction l with
  | nil => rfl
  | cons a k ih => rw [MyList.append, ih]

end F4
```

`append nil l = l`, tanımın ilk durumudur, bu yüzden `rfl` onu ispatlar. `append l nil` içinde özyineleme bir değişken olan `l` üzerindedir, bu yüzden hesap durur ve ispat, @sec:typ-defeq kısmında `0 + n = n` için olduğu gibi `l` üzerinde tümevarım ister.
:::

::: solution exr:typ-option
```lean
def F4.head? {α : Type} : List α → Option α
  | [] => none
  | a :: _ => some a

example {α : Type} (a : α) (l : List α) : F4.head? (a :: l) = some a := rfl

example {α : Type} (l : List α) : F4.head? l = none ↔ l = [] := by
  cases l with
  | nil => simp [F4.head?]
  | cons a k => simp [F4.head?]
```

İlk olgu tanımın bir durumudur. İkincisi için `List`'in iki kurucusuna göre ayırın. `[]` için iki taraf da doğrudur. `a :: k` için ikisi de yanlıştır, çünkü `some a ≠ none` ve `a :: k ≠ []`.
:::

::: solution exr:typ-rfl-or-not
`rfl`, (a), (c), (f) ve (g)'yi ispatlar. Diğerlerinin her birinde tanımın baktığı yerde, yani ikinci argümanda `n` değişkeni vardır ve bir lemma gerekir.

```lean
example (n : ℕ) : n + 1 = Nat.succ n := rfl
example (n : ℕ) : 1 + n = Nat.succ n := Nat.one_add n
example (n : ℕ) : n * 0 = 0 := rfl
example (n : ℕ) : 0 * n = 0 := Nat.zero_mul n
example (n : ℕ) : n * 1 = n := Nat.mul_one n
example : 2 * 3 = 6 := rfl
example : [1, 2] ++ [3] = [1, 2, 3] := rfl
```

(e)'de bir hesap adımı `n * 0 + n`, sonra `0 + n` verir ve orada durur. Yani `Nat.mul_one`, sonunda `Nat.zero_add` lemmasıdır.
:::

::: hint exr:typ-add-left
Önce `add zero n = n` ve `add (succ m) n = succ (add m n)` önermelerini `n` üzerinde tümevarımla ispatlayın. Sonra ana önermeyi `m` üzerinde tümevarımla ispatlayın.
:::

::: solution exr:typ-add-left
`rfl` ile: `add m zero = m`, `add m (succ n) = succ (add m n)`, `add' zero n = n` ve `add' (succ m) n = succ (add' m n)`. İpucundaki iki lemma, `add`'in ilk argümanında `zero` ve `succ`'ı karşıya taşır.

```lean
inductive MyNat where
  | zero : MyNat
  | succ (n : MyNat) : MyNat

namespace MyNat

def add : MyNat → MyNat → MyNat
  | m, zero => m
  | m, succ n => succ (add m n)

def add' : MyNat → MyNat → MyNat
  | zero, n => n
  | succ m, n => succ (add' m n)

theorem add_succ (m n : MyNat) : add m (succ n) = succ (add m n) := rfl
theorem add'_zero (n : MyNat) : add' zero n = n := rfl
theorem add'_succ (m n : MyNat) : add' (succ m) n = succ (add' m n) := rfl

theorem zero_add (n : MyNat) : add zero n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih]

theorem succ_add (m n : MyNat) : add (succ m) n = succ (add m n) := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih, add_succ]

theorem add'_eq_add (m n : MyNat) : add' m n = add m n := by
  induction m with
  | zero => rw [add'_zero, zero_add]
  | succ k ih => rw [add'_succ, ih, succ_add]

end MyNat
```
:::

::: hint exr:typ-even
Soldan sağa, `step` durumu `n % 2 = 0` verir ve `(n + 2) % 2 = 0` ister, bunu `omega` ispatlar. Sağdan sola, `n = 2 * k` yazın ve `k` üzerinde tümevarım kullanın.
:::

::: solution exr:typ-even
```lean
inductive Ev : ℕ → Prop where
  | zero : Ev 0
  | step (n : ℕ) : Ev n → Ev (n + 2)

theorem ev_iff (n : ℕ) : Ev n ↔ n % 2 = 0 := by
  constructor
  · intro h
    induction h with
    | zero => rfl
    | step k _ ih => omega
  · intro h
    obtain ⟨k, rfl⟩ : ∃ k, n = 2 * k := ⟨n / 2, by omega⟩
    clear h
    induction k with
    | zero => exact Ev.zero
    | succ j ih =>
      have e : 2 * (j + 1) = 2 * j + 2 := by ring
      rw [e]
      exact Ev.step _ ih
```

İlk yön, `h` ispatı üzerinde bir tümevarımdır. `h`, tümevarımsal bir ailenin terimidir ve durumları `Ev`'in iki kurucusudur.
:::

::: solution exr:typ-btree-rec
Özyineleyici motifi, `leaf` için bir değeri ve `node l a r` için `l`, `a`, `r` ile `l` ve `r` noktalarındaki iki değerin bir fonksiyonunu alır.

```lean
namespace F4

def BTree.sum : BTree → ℕ
  | leaf => 0
  | node l a r => l.sum + a + r.sum

#check @BTree.rec

noncomputable def BTree.sum' (t : BTree) : ℕ :=
  BTree.rec (motive := fun _ => ℕ) 0 (fun _ a _ sl sr => sl + a + sr) t

theorem BTree.sum'_eq (t : BTree) : t.sum' = t.sum := by
  induction t with
  | leaf => rfl
  | node l a r ihl ihr =>
    show l.sum' + a + r.sum' = l.sum + a + r.sum
    rw [ihl, ihr]

end F4
```

```text
@BTree.rec : {motive : BTree → Sort u_1} →
  motive BTree.leaf →
    ((l : BTree) → (a : ℕ) → (r : BTree) → motive l → motive r → motive (l.node a r)) → (t : BTree) → motive t
```

`noncomputable` sözcüğü gerekir, çünkü Lean'in kod üreticisi `BTree.rec` özyineleyicisini desteklemez. Çekirdek onunla yine de hesap yapar ve `show` bunu kullanır.
:::

::: hint exr:typ-ackermann
`termination_by m n => (m, n)` yazın. Lean ikilileri önce ilk parçaya, sonra ikinci parçaya göre sıralar.
:::

::: solution exr:typ-ackermann
```lean
def F4.ack : ℕ → ℕ → ℕ
  | 0, n => n + 1
  | m + 1, 0 => F4.ack m 1
  | m + 1, n + 1 => F4.ack m (F4.ack (m + 1) n)
termination_by m n => (m, n)

#eval F4.ack 2 3
```

```text
9
```

`F4.ack m 1` ve `F4.ack m (...)` çağrıları, ikinci parça ne olursa olsun ilk parçada `m + 1`'den `m`'ye iner. `F4.ack (m + 1) n` çağrısı ilk parçayı korur ve ikinci parçada iner. Bu sıralamada her adımda inen bir zincir, ilk parça inmeden önce ikinci parçada yalnızca sonlu kez inebilir. İlk parça da yalnızca sonlu kez inebilir. Yani her zincir sonludur ve özyineleme durur. Ölçü verildikten sonra Lean üç inişi kendisi ispatlar. Değerler hızla büyür: $A(4, 2) = 2^{65536} - 3$ sayısı 19 729 basamaklıdır.
:::

::: solution exr:typ-girard
Hurkens'in [@hurkens1995] argümanı Girard'ı izler. `U : U` ile, bütün “sıralamaların” tipi (üzerinde iyi temelli bir bağıntı olan `U` içindeki bir tip) kendisi `U`'nun bir terimidir. Bu yüzden o da sıralanabilir: bir sıralama, diğerinin has bir başlangıç parçasına izomorfsa onun altına konur. Bu bağıntı iyi temellidir, bu yüzden bütün sıralamaların topluluğu, bu bağıntıyla birlikte, sıralamalardan biridir. O zaman kendisinin altındadır ve iyi temelli bir bağıntı buna izin vermez. Her adım bir terimdir ve son adım `False`'un bir terimidir.

`U : U` kuralı, `U` üzerinde niceleme yapan bütün sıralamalar tipinin yeniden `U` içine konduğu noktada devreye girer. Küme teorisinde Burali-Forti paradoksu aynı biçime sahiptir: ordinaller iyi sıralıdır, bu yüzden bütün ordinallerin topluluğu, kendisi de içlerinde olmak üzere her ordinalden büyük bir ordinal olurdu. Zermelo'nun küme teorisi bundan kaçınır, çünkü ordinaller bir küme oluşturmaz. Lean ise evrenler yığınıyla kaçınır: bütün sıralamalar tipini `U`'nun bir düzey üstüne koyar.
:::

::: solution exr:typ-go-checker
`examples/F4/stlc` içindeki denetleyici, `Var`, `Fun`, `App`, `Pair`, `Fst`, `Snd`, `Inl`, `Inr` ve `Case` ile kurulan terimleri alır. Hatalar için @alg:typ-type-check algoritmasının üç kuralı iletileri verir: bilinmeyen bir değişken, fonksiyon olmayan bir terimin uygulanması ve yanlış tipte bir argüman. Son maddenin terimi `f`'yi ikilinin ilk parçasına uygular ve ikinciyi korur.

```go file=examples/F4/stlc/stlc_test.go region=pair-map
term := Fun("f", Arrow(p, q), Fun("h", Prod(p, r),
    Pair(App(Var("f"), Fst(Var("h"))), Snd(Var("h")))))
want := Arrow(Arrow(p, q), Arrow(Prod(p, r), Prod(q, r)))
```

`TestPairMap` testi, `term`'in tipinin `want` olduğunu kontrol eder.
:::
