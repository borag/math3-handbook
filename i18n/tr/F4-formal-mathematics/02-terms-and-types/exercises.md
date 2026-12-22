---
title: Alıştırmalar
source: content/F4-formal-mathematics/02-terms-and-types/exercises.md
source_hash: "3b7180e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:typ-check-ten {level=1 lean=true}
Her terimin tipini yazın. Sonra cevaplarınızı `#check` ile kontrol edin.

```lean
#check 7
#check (7 : ℤ) - 10
#check (1, (2 : ℝ))
#check [true, false]
#check fun (n : ℕ) => n = 0
#check ∃ n : ℕ, n > 3
#check @Nat.succ
#check (Nat.succ, Nat.pred)
#check ℕ × Bool
#check Fin
```
:::

::: exercise exr:typ-five-funs {level=1 lean=true}
Her fonksiyonu `fun` ile yazın ve iki değer üzerinde `#eval` ile kontrol edin. (a) `ℤ` üzerinde $x \mapsto 3x + 1$ fonksiyonu. (b) `ℕ × Bool` içindeki bir ikilinin iki parçasının yerini değiştiren fonksiyon. (c) `f : ℕ → ℕ` alıp `f 0 + f 1` veren fonksiyon. (d) `f g : ℕ → ℕ` için $g \circ f$ bileşkesi, `f` ve `g`'nin bir fonksiyonu olarak. (e) `n` sayısını `[n, n, n]` listesine gönderen fonksiyon.
:::

::: exercise exr:typ-tautologies {level=1 lean=true}
Her önermeyi bir terimle ispatlayın, taktik kullanmayın.

```lean
example (p q : Prop) : p → q → p := sorry
example (p q : Prop) : p ∧ q → p ∨ q := sorry
example (p q r : Prop) : (p → q → r) → (p → q) → p → r := sorry
example (p : Prop) : ¬(p ∧ ¬p) := sorry
example (p q : Prop) : (p ∨ q) ∧ ¬p → q := sorry
```
:::

::: exercise exr:typ-universe-of {level=1 lean=true}
Her terimin tipini verin: `Bool`, `Bool → Prop`, `Prop → Bool`, `Type → Type`, `∀ n : ℕ, n = n`, `List Prop`, `List Type`. Hangilerinin tipi `Prop`'tur ve neden?
:::

::: exercise exr:typ-curry {level=2 lean=true}
`(p ∧ q → r) ↔ (p → q → r)` önermesini bir terimle ispatlayın. Sonra bu denkliğin, @sec:typ-functions kısmındaki iki argümanlı bir fonksiyonun körlenmiş biçimiyle nasıl örtüştüğünü açıklayın.
:::

::: exercise exr:typ-de-morgan {level=2 lean=true}
De Morgan'ın aşağıdaki üç yasasını terim olarak ispatlayın. Üçüncüsü üçüncü hâlin olmazlığını ister: `(Classical.em p).elim` ile başlayın.

```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q := sorry
example (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) := sorry
example (p q : Prop) : ¬(p ∧ q) → ¬p ∨ ¬q := sorry
```
:::

::: exercise exr:typ-exists {level=2 lean=true}
Terimlerle ispatlayın. Sonra birinci önermenin karşıtının neden yanlış olduğunu, `P` ve `Q` için bir örnekle söyleyin.

```lean
example (P Q : ℕ → Prop) : (∃ x, P x ∧ Q x) → (∃ x, P x) ∧ (∃ x, Q x) := sorry
example (P : ℕ → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x := sorry
```
:::

::: exercise exr:typ-compose {level=2 lean=true}
`compose {α β γ : Type} (g : β → γ) (f : α → β) : α → γ` fonksiyonunu tanımlayın. `@compose` tipini bulun ve hangi argümanların örtük olduğunu, Lean'in onları neden bulabildiğini söyleyin.
:::

::: exercise exr:typ-tree-size {level=2 lean=true}
@sec:typ-inductive kısmındaki `BTree` tipi için, `node` düğümlerinin sayısı olan `BTree.size` fonksiyonunu tanımlayın. Her `t` ağacı için `t.mirror.size = t.size` olduğunu, `t` üzerinde tümevarımla ispatlayın.
:::

::: exercise exr:typ-append {level=2 lean=true}
@sec:typ-inductive kısmındaki `MyList` tipi için, birinci liste üzerinde özyinelemeyle `append : MyList α → MyList α → MyList α` fonksiyonunu tanımlayın. `append nil l = l` ve `append l nil = l` olduğunu ispatlayın. İki ispattan hangisi `rfl`'dir ve neden?
:::

::: exercise exr:typ-option {level=2 lean=true}
Bir listenin ilk elemanını, boş liste için ise `none` veren `head? : List α → Option α` fonksiyonunu tanımlayın. Sonra `head? (a :: l) = some a` olduğunu ve `head? l = none` eşitliğinin ancak ve ancak `l = []` ise geçerli olduğunu ispatlayın.
:::

::: exercise exr:typ-rfl-or-not {level=2 lean=true}
`n : ℕ` ile verilen her eşitlik için `rfl`'in onu ispatlayıp ispatlamadığını söyleyin ve Lean ile kontrol edin: (a) `n + 1 = Nat.succ n`; (b) `1 + n = Nat.succ n`; (c) `n * 0 = 0`; (d) `0 * n = 0`; (e) `n * 1 = n`; (f) `2 * 3 = 6`; (g) `[1, 2] ++ [3] = [1, 2, 3]`. `rfl` olmayan her biri için onu ispatlayan Mathlib lemmasını bulun.
:::

::: exercise exr:typ-add-left {level=3 lean=true source=buzzard2023}
Aşağıda F1'in `MyNat` tipi (@sec:numbers-in-lean), ikinci argüman üzerinde özyinelemeyle tanımlı toplamasıyla ve birinci argüman üzerinde özyinelemeyle tanımlı ikinci bir `add'` toplamasıyla birlikte veriliyor.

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

theorem add'_eq_add (m n : MyNat) : add' m n = add m n := sorry

end MyNat
```

`add'_eq_add` teoremini ispatlayın. Önce her fonksiyonun hangi eşitliklerinin `rfl` ile geçerli olduğunu bulun.
:::

::: exercise exr:typ-even {level=3 lean=true}
Çift sayıları bir tümevarımsal aile olarak tanımlayın:

```lean
inductive Ev : ℕ → Prop where
  | zero : Ev 0
  | step (n : ℕ) : Ev n → Ev (n + 2)

theorem ev_iff (n : ℕ) : Ev n ↔ n % 2 = 0 := sorry
```

`ev_iff` teoremini ispatlayın. Soldan sağa yön için `Ev n` ispatı üzerinde tümevarım kullanın. Öbür yön için `n` üzerinde güçlü tümevarım kullanın ya da önce her `k` için `Ev (2 * k)` önermesini ispatlayın.
:::

::: exercise exr:typ-btree-rec {level=3 lean=true}
@sec:typ-inductive kısmındaki `BTree.sum` fonksiyonunu, durumlar yerine `BTree.rec` özyineleyicisiyle yazın ve iki tanımın her ağaçta aynı sonucu verdiğini ispatlayın. Özyineleyicinin argümanlarını görmek için `#check @F4.BTree.rec` kullanın.
:::

::: exercise exr:typ-ackermann {level=4 lean=true source=avigad2024tpil}
Ackermann fonksiyonu $A(0, n) = n + 1$, $A(m + 1, 0) = A(m, 1)$ ve $A(m + 1, n + 1) = A(m, A(m + 1, n))$ ile tanımlanır. Onu Lean'de tanımlayın. Son çağrı daha küçük bir ikinci argüman üzerinde değildir, bu yüzden Lean bir ölçüye ihtiyaç duyar: iki argümandan oluşan, önce birinciye sonra ikinciye göre sıralanan ikiliyle `termination_by` verin. İkililerin bu sıralamasında her adımda küçülen sonsuz bir zincirin neden olmadığını açıklayın ve üç özyinelemeli çağrının her birinin bu sıralamada küçüldüğünü kontrol edin.
:::

::: exercise exr:typ-girard {level=4 source=hurkens1995}
`U : U` olan bir tip teorisinde Girard paradoksunun adımlarını, Hurkens'i izleyerek sözle açıklayın. Bütün iyi temelli sıralamaların topluluğunun yerini ne alıyor ve `U : U` nerede devreye giriyor? Bunu küme teorisindeki Burali-Forti paradoksuyla karşılaştırın.
:::

::: exercise exr:typ-go-checker {level=2 compute=true}
`examples/F4/stlc` tip denetleyicisini on terim üzerinde çalıştırın: kendi seçeceğiniz totolojileri ispatlayan beş terim ve başarısız olan beş terim. Her başarısızlık için programı çalıştırmadan önce iletiyi tahmin edin. Sonra `(p → q) → (p × r) → (q × r)` için terimi testlere ekleyin.
:::
