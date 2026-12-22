---
title: Lean'de karmaşıklık
source: content/D12-algorithms/11-np-reductions/07-npc-lean.md
source_hash: "035e0efb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Lean'de problemler ve doğrulayıcılar {#sec:npc-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. İkili dizgiler üzerindeki bir karar problemi, Boole değerlerinin listeleri üzerinde bir yüklemdir. Aşağıdaki liste `Problem` tanımını bu biçimde verir ve örnek olarak @ex:npc-palindromes içindeki palindromları gösterir. Bir `DecidablePred` örneği, `decide` komutunun cevabı hesaplamasını sağlar, böylece Lean onu değerlendirebilir.

```lean
def Problem := List Bool → Prop

def Palindrome : Problem := fun w => w = w.reverse

instance : DecidablePred Palindrome := fun w => inferInstanceAs (Decidable (w = w.reverse))

#eval decide (Palindrome [true, false, false, true])
-- true
#eval ((List.range 16).filter fun n =>
    decide (Palindrome ((Nat.toDigits 2 n).map (· == '1')))).length
-- 7
```

İkinci değerlendirme $0, \dots, 15$ sayılarını ikili düzende yazar ve aralarındaki palindromları sayar: 0, 1, 11, 101, 111, 1001 ve 1111.

Sonraki liste, `SimpleGraph.fromRel` ile beş köşeli bir çizge kurar. Bu fonksiyon bir bağıntıyı simetrik yapar ve ilmekleri kaldırır. İki köşenin toplamı tek sayı olduğunda köşeler komşudur, ayrıca 0 ile 2 de komşudur. `verifyClique` fonksiyonu bu çizge için @alg:npc-verify-clique algoritmasıdır: uzunluğu, elemanların birbirinden farklı olduğunu ve bütün çiftlerin komşu olduğunu test eder.

```lean
def G : SimpleGraph (Fin 5) :=
  SimpleGraph.fromRel fun i j => (i.val + j.val) % 2 = 1 ∨ (i.val = 0 ∧ j.val = 2)

instance : DecidableRel G.Adj := fun i j =>
  decidable_of_iff _ (SimpleGraph.fromRel_adj _ i j).symm

def verifyClique (k : ℕ) (c : List (Fin 5)) : Bool :=
  c.length == k && c.Nodup && c.all fun u => c.all fun v => u == v || decide (G.Adj u v)

#eval verifyClique 3 [0, 1, 2]
-- true
#eval verifyClique 3 [0, 1, 3]
-- false

theorem verifyClique_sound (k : ℕ) (c : List (Fin 5)) (h : verifyClique k c = true) :
    G.IsNClique k c.toFinset := by
  simp only [verifyClique, Bool.and_eq_true, beq_iff_eq, decide_eq_true_eq, List.all_eq_true,
    Bool.or_eq_true] at h
  obtain ⟨⟨hk, hd⟩, ha⟩ := h
  refine ⟨fun u hu v hv huv => ?_, by rw [List.toFinset_card_of_nodup hd, hk]⟩
  rcases ha u (by simpa using hu) v (by simpa using hv) with h | h
  · exact absurd h huv
  · exact h

example : ¬ ∃ s : Finset (Fin 5), G.IsNClique 4 s := by decide
```

`verifyClique_sound` teoremi, doğrulayıcının yanlış bir sertifikayı asla kabul etmediğini ispatlar: `true` döndürürse, elemanlar Mathlib'in `SimpleGraph.IsNClique` anlamında $k$ köşeli bir klik oluşturur. Son satır `decide` komutundan köşelerin 32 alt kümesinin hepsini kontrol etmesini ister ve çizgenin 4 köşeli bir kliği olmadığını ispatlar. Bu, @thm:npc-np-in-exp içindeki bütün sertifikaları tarama işlemidir ve onu çekirdek yapar.

## Mathlib'de polinom zaman ve indirgemeler

Mathlib'de Turing makineleri birkaç biçimde bulunur. `Turing.TM0.Machine`, @def:npc-turing-machine tanımına yakın, tek şeritli bir makinedir. `Turing.TM2ComputableInPolyTime` ise birkaç yığını olan bir makinenin, kodlanmış girdinin uzunluğuna göre polinom bir sınır içinde bir fonksiyonu hesapladığını söyler. Bir tipin sonlu bir alfabe üzerindeki dizgilerle kodlanması `Computability.Encoding` ile yapılır, eski adı `Computability.FinEncoding`'dir. P ve NP sınıfları ile polinom zamanlı indirgemeler henüz Mathlib'de yoktur. Aşağıdaki liste, @def:npc-reduction içindeki indirgemeleri `TM2ComputableInPolyTime` üzerine kurar ve her problemin kendisine indirgendiğini ispatlar.

```lean
def PolyReducible (A B : Problem) : Prop :=
  ∃ f : List Bool → List Bool,
    Nonempty (Turing.TM2ComputableInPolyTime (fun w : List Bool => w) (fun w => w) f) ∧
    ∀ w, A w ↔ B (f w)

theorem PolyReducible.refl (A : Problem) : PolyReducible A A :=
  ⟨id, ⟨Turing.idComputableInPolyTime _⟩, fun _ => Iff.rfl⟩

example {p q r : ℕ → Prop} (h₁ : ManyOneReducible p q) (h₂ : ManyOneReducible q r) :
    ManyOneReducible p r :=
  h₁.trans h₂
```

`PolyReducible.refl` ispatı, Mathlib'in özdeşlik makinesi olan `Turing.idComputableInPolyTime` makinesini kullanır. @thm:npc-reduction-transitive ispatı iki makinenin bileşkesini gerektirir ve bu daha çok iş ister. Mathlib bunu, her hesaplanabilir fonksiyona izin veren hesaplanabilirlik teorisindeki çoktan bire indirgemeler için sağlar: son örneğin gösterdiği gibi, `ManyOneReducible.trans` bunları birleştirir.

@sec:npc-reductions içindeki çizge olguları Mathlib'dedir. `SimpleGraph.isClique_compl`, köşe kümeleri için @prop:npc-independent-clique önermesidir. `SimpleGraph.Walk.IsHamiltonianCycle` ise @def:hamiltonian-cycle içindeki Hamilton döngüsüdür ve kapalı bir yürüyüş olarak tanımlanır.

```lean
example {V : Type} (H : SimpleGraph V) (s : Set V) : Hᶜ.IsClique s ↔ H.IsIndepSet s :=
  SimpleGraph.isClique_compl H

example {V : Type} [DecidableEq V] (H : SimpleGraph V) (a : V) (p : H.Walk a a) :
    p.IsHamiltonianCycle → p.IsCycle :=
  fun h => h.isCycle
```

Bu parçalarla, bir problemin NP'de olduğunun Lean'de ispatı bir doğrulayıcı, onun için bir makine ve adımları üzerinde bir sınır verirdi. Makineler bu tür ispatları uzatır ve Mathlib'de henüz böyle ispatlar yoktur.
