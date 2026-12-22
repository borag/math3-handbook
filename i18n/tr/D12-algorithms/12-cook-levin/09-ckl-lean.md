---
title: Lean'de sağlanabilirlik ve boyamalar
source: content/D12-algorithms/12-cook-levin/09-ckl-lean.md
source_hash: "f3e33849"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Lean'de formüller {#sec:ckl-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. Aşağıdaki liste, literalleri, tümceleri ve CNF formüllerini liste olarak tanımlar ve bir formülü bir atama altında değerlendirir. Bir literalin, 0'dan başlayarak numaralanmış bir değişkeni ve değilleme için bir bayrağı vardır. `Satisfiable n f`, $0, \dots, n - 1$ değişkenlerinin bir atamasının $f$'yi sağladığını söyler. Böyle $2^n$ atama vardır, bu yüzden Lean bu önermeye, `BruteSAT` gibi hepsini deneyerek karar verir.

```lean
structure Lit where
  var : ℕ
  neg : Bool
deriving DecidableEq, Repr

abbrev Clause := List Lit
abbrev CNF := List Clause

def Lit.eval (x : ℕ → Bool) (l : Lit) : Bool := x l.var != l.neg

def CNF.eval (x : ℕ → Bool) (f : CNF) : Bool := f.all fun c => c.any (Lit.eval x)

def Satisfiable (n : ℕ) (f : CNF) : Prop :=
  ∃ x : Fin n → Bool, f.eval (fun i => if h : i < n then x ⟨i, h⟩ else false) = true

instance (n : ℕ) (f : CNF) : Decidable (Satisfiable n f) := by
  unfold Satisfiable; infer_instance

def phi : CNF :=
  [[⟨0, false⟩, ⟨1, true⟩, ⟨2, false⟩],
   [⟨0, true⟩, ⟨1, false⟩, ⟨2, false⟩],
   [⟨0, true⟩, ⟨1, true⟩, ⟨2, true⟩]]

#eval phi.eval fun i => i != 2
-- true
example : Satisfiable 3 phi := by decide
example : ¬ Satisfiable 1 [[⟨0, false⟩], [⟨0, true⟩]] := by decide
```

`phi` formülü çalışılan örnektir (@ex:ckl-running). Burada $x_1, x_2, x_3$ değişkenleri 0, 1, 2 olarak numaralanmıştır. Değerlendirme, yalnızca $x_3$'ü yanlış yapan atamayı kullanır. Son satır, $(x_1) \wedge (\neg x_1)$ formülünün sağlanabilir olmadığını gösterir.

## Bir formülün çizgesi

Sıradaki liste, @sec:ckl-independent-set içindeki $G_\varphi$ çizgesini kurar. $v$ köşesi, $\lfloor v / 3 \rfloor$ numaralı tümcenin $v \bmod 3$ numaralı literalidir. İki köşe, aynı tümcede bulunuyorsa ya da zıt literaller taşıyorsa çatışır. `SimpleGraph.fromRel` bağıntıyı simetrik yapar ve ilmekleri kaldırır. Mathlib'in `IsNIndepSet` ifadesi, sonlu bir köşe kümesinin bağımsız olduğunu ve verilen büyüklükte olduğunu söyler. `decide` bunu çizge üzerinde kontrol eder.

```lean
def litAt (f : CNF) (v : ℕ) : Lit := (f.getD (v / 3) []).getD (v % 3) ⟨0, false⟩

def conflict (f : CNF) (u v : ℕ) : Bool :=
  u != v && (u / 3 == v / 3 ||
    ((litAt f u).var == (litAt f v).var && (litAt f u).neg != (litAt f v).neg))

def isGraph (f : CNF) (n : ℕ) : SimpleGraph (Fin n) :=
  SimpleGraph.fromRel fun u v => conflict f u v = true

instance (f : CNF) (n : ℕ) : DecidableRel (isGraph f n).Adj := fun u v =>
  decidable_of_iff _ (SimpleGraph.fromRel_adj _ u v).symm

#eval (List.range 9).flatMap fun u =>
  (List.range 9).filterMap fun v => if u < v && conflict phi u v then some (u, v) else none

example : (isGraph phi 9).IsNIndepSet 3 {0, 4, 8} := by decide
example : ¬ (isGraph phi 9).IsNIndepSet 3 {0, 1, 8} := by decide
```

Ayrıt listesinde üç üçgenin 9 ayrıtı ve zıt literaller arasındaki 6 ayrıt vardır. 0, 4 ve 8 köşelerinden oluşan küme, @fig:ckl-independent-set içindeki resimde görülen bağımsız kümedir. 0, 1 ve 8 köşelerinden oluşan küme bağımsız değildir, çünkü 0 ve 1 aynı tümcededir.

## Mathlib'de boyamalar

Mathlib, renkleri $\alpha$ tipinden olan bir boyamayı `G.Coloring α` olarak tanımlar. Bu, komşu köşelere farklı değerler veren, $\alpha$'ya giden bir dönüşümdür. `G.Colorable k`, `Fin k` ile bir boyamanın var olduğunu söyler. Aşağıdaki liste, beş köşeli döngüyü üç renkle boyar.

```lean
def C5 : SimpleGraph (Fin 5) := SimpleGraph.fromRel fun i j => j.val = (i.val + 1) % 5

instance : DecidableRel C5.Adj := fun u v =>
  decidable_of_iff _ (SimpleGraph.fromRel_adj _ u v).symm

def c5Coloring : C5.Coloring (Fin 3) :=
  SimpleGraph.Coloring.mk (fun v => if v.val = 4 then 2 else ⟨v.val % 2, by omega⟩) (by decide)

theorem C5_three : C5.Colorable 3 := ⟨c5Coloring⟩
```

Üç renkli bir boyama, `Colorable.mono` ile dört renkli bir boyama da olur. İki renkli bir boyama yoktur, çünkü döngünün uzunluğu tek sayıdır. İspat, bir `C` boyaması alır, beş ayrıt için beş `C.valid` olgusunu toplar ve `Fin 2` içinde beş değer seçmenin $2^5$ yolunun hepsini `decide`'ın denemesine bırakır.

```lean
example : C5.Colorable 4 := C5_three.mono (by norm_num)

example : ¬ C5.Colorable 2 := by
  rintro ⟨C⟩
  have h0 := C.valid (show C5.Adj 0 1 by decide)
  have h1 := C.valid (show C5.Adj 1 2 by decide)
  have h2 := C.valid (show C5.Adj 2 3 by decide)
  have h3 := C.valid (show C5.Adj 3 4 by decide)
  have h4 := C.valid (show C5.Adj 4 0 by decide)
  have key : ∀ a b c d e : Fin 2,
      ¬ (a ≠ b ∧ b ≠ c ∧ c ≠ d ∧ d ≠ e ∧ e ≠ a) := by decide
  exact key _ _ _ _ _ ⟨h0, h1, h2, h3, h4⟩
```

Bu, boyamanın kolay yarısıdır: sabit bir çizge ve durumlara ayırarak yapılan bir ispat. @sec:ckl-colouring içindeki indirgeme için polinom zamanın biçimsel bir modeli gerekirdi. Mathlib'de Turing makineleri için polinom zamanlı hesaplanabilirlik vardır ama Cook-Levin teoreminin bir ispatı yoktur.
