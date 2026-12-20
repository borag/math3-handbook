---
title: "Lean'de adaylar"
source: content/F7-type-theory/06-girard-normalization/07-girsn-lean.md
source_hash: "49a72eae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir adayın tanımı terimler üzerinde niceleme yapar ve $\forall X.A$ ifadesinin yorumu bütün adaylar üzerinde niceleme yapar. Lean'de bir terim kümesi, `R : T → Prop` biçiminde bir yüklemdir ve bütün adaylar üzerindeki niceleyici `∀ R : T → Prop, ...` biçiminde bir terimdir. Bu kısım koşulları Lean'de yazar ve ispatı `Prop` evreninin impredikatifliğinin (@sec:sysf-impredicative) nerede taşıdığını gösterir.

Aşağıdaki kod, tek adımlık bir indirgemesi `Step` ve bir yüklemi `Neutral` olan her terim tipi `T` için çalışır. SN tümevarımsal bir yüklemdir: bir terimin bütün tek adımlık indirgenmiş terimleri SN içindeyse terim de SN içindedir. @prop:girsn-sn-candidate içindeki CR3 ispatı da bu biçimdedir. Aday, her koşul için bir alanı olan bir yapıdır.

```lean
namespace Girsn
universe u
variable {T : Type u} (Step : T → T → Prop) (Neutral : T → Prop)

inductive SN : T → Prop where
  | intro {m : T} : (∀ n, Step m n → SN n) → SN m

structure Candidate (R : T → Prop) : Prop where
  cr1 : ∀ m, R m → SN Step m
  cr2 : ∀ m n, R m → Step m n → R n
  cr3 : ∀ m, Neutral m → (∀ n, Step m n → R n) → R m

theorem sn_candidate : Candidate Step Neutral (SN Step) where
  cr1 := fun _ h => h
  cr2 := fun _ _ h hs => match h with | .intro k => k _ hs
  cr3 := fun _ _ k => .intro k
```

@prop:girsn-forall içindeki kesişim, @def:girsn-interpretation tanımındaki $\forall X.A$ maddesidir. Burada `F R`, $X$ yerine `R` okunduğunda $A$'nın yorumudur:

```lean
def Inter (F : (T → Prop) → T → Prop) : T → Prop :=
  fun m => ∀ R, Candidate Step Neutral R → F R m

theorem inter_candidate (F : (T → Prop) → T → Prop)
    (hF : ∀ R, Candidate Step Neutral R → Candidate Step Neutral (F R)) :
    Candidate Step Neutral (Inter Step Neutral F) where
  cr1 := fun m h => (hF _ (sn_candidate Step Neutral)).cr1 m (h _ (sn_candidate Step Neutral))
  cr2 := fun m n h hs R hR => (hF R hR).cr2 m n (h R hR) hs
  cr3 := fun m hn k R hR => (hF R hR).cr3 m hn (fun n hs => k n hs R hR)
end Girsn
```

`cr1` ispatı, @thm:girsn-candidates ispatının yaptığı gibi SN adayını kullanır: ailenin bir üyesi olmalıdır. Lean 4.36.0 ile dosya kontrolden geçer ve `#print axioms Girsn.inter_candidate` komutu, teoremin hiçbir aksiyoma dayanmadığını bildirir.

`Inter` fonksiyonunun tipi impredikatifliği gösterir. `#check @Girsn.Inter` komutu şunu verir:

```text
{T : Type u_1} → (T → T → Prop) → (T → Prop) → ((T → Prop) → T → Prop) → T → Prop
```

`Inter Step Neutral F m` değeri, `Type u` içindeki bir tip olan bütün `R : T → Prop` üzerinde niceleme yapar ve yine de bir `Prop`'tur. Böylece `Inter Step Neutral F` yine bir `T → Prop` yüklemidir, yani üzerinde niceleme yaptığı `R`'lerden biridir ve sonraki bir ispat onu `hF`'ye verebilir. @thm:girsn-adequacy içindeki ${\forall}\mathrm{E}$ durumunun adımı budur: orada $[\![C]\!]\rho$ adayı aynı kesişimle kurulabilir. `Type` evreninden terim kümeleriyle aynı tanım evrenin dışına çıkar:

```lean
def InterT (F : (Nat → Type) → Nat → Type) (m : Nat) := ∀ R : Nat → Type, F R m
#check @InterT   -- ((Nat → Type) → Nat → Type) → Nat → Type 1
```

Sonuç `Type 1` içindedir. Bu yüzden `InterT F`, `R : Nat → Type` yüklemlerinden biri değildir ve `F`'ye geri verilemez. Bir evren hiyerarşisi olan ve impredikatif evreni bulunmayan predikatif bir teori, $\forall X.A$ yorumunu bu biçimde ifade edemez. @thm:girsn-girard teoreminin Lean'deki tam ispatı, de Bruijn indisli F sistemi terimlerini, yerine koyma lemmalarını ve @thm:girsn-adequacy içindeki tümevarımı ekler. @exr:girsn-lean-cr2 alıştırması bu ispata başlar.
