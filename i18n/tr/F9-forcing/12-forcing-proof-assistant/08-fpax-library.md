---
title: Lean 4 ile küçük bir kütüphane
source: content/F9-forcing/12-forcing-proof-assistant/08-fpax-library.md
source_hash: "b8fd7151"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu cildin bir parçasını kendiniz kontrol edebilirsiniz. Bu kısımda kısmi sıralı kümeler, sonlu fonksiyonlar, Δ-sistemleri ve adlar hakkında dört kısa Lean 4 parçası var. Bunlar, çözümlerdeki kodlarla birlikte tek bir dosya oluşturur. Mathlib ile birlikte Lean 4, sürüm 4.36.0, bu dosyayı kabul etti ve `#print axioms` komutu, dosyanın teoremleri için yalnızca Lean'in alışılmış üç aksiyomunu sayar. Her parçadan sonra size bir soru var ve @chk:fpax-library bu dört soruyu bir araya toplar.

Parçaları Lean olmadan da okuyabilirsiniz. Önce ifadelere bakın. `by` sözcüğünden sonraki satırlar program için komutlardır.

## Kısmi sıralı kümeler ve jenerik filtreler

```lean
import Mathlib.Order.Ideal
import Mathlib.Order.Zorn
import Mathlib.Data.Set.Countable
import Mathlib.Data.Set.Pairwise.Lattice
import Mathlib.SetTheory.ZFC.Basic

namespace Forcing

section Posets

open Order OrderDual

variable {P : Type*} [Preorder P]

/-- Smaller conditions know more. -/
def IsDense (D : Set P) : Prop := ∀ p, ∃ d ∈ D, d ≤ p

structure IsFilter (G : Set P) : Prop where
  nonempty : G.Nonempty
  up : ∀ q ∈ G, ∀ r, q ≤ r → r ∈ G
  common : ∀ q ∈ G, ∀ r ∈ G, ∃ s ∈ G, s ≤ q ∧ s ≤ r

theorem exists_generic {ι : Type*} [Countable ι] (p : P) (D : ι → Set P)
    (hD : ∀ i, IsDense (D i)) :
    ∃ G : Set P, IsFilter G ∧ p ∈ G ∧ ∀ i, ∃ d ∈ D i, d ∈ G := by
  have := Encodable.ofCountable ι
  let C (i : ι) : Cofinal Pᵒᵈ := ⟨ofDual ⁻¹' D i, fun q => hD i (ofDual q)⟩
  let I := idealOfCofinals (toDual p) C
  have hp : toDual p ∈ I := mem_idealOfCofinals _ C
  refine ⟨toDual ⁻¹' I, ⟨⟨p, hp⟩, ?_, ?_⟩, hp, ?_⟩
  · exact fun q hq r hqr => I.lower (toDual_le_toDual.2 hqr) hq
  · exact fun q hq r hr => I.directed (toDual q) hq (toDual r) hr
  · exact fun i => cofinal_meets_idealOfCofinals _ C i

end Posets
```

Bu, @lem:fpos-rasiowa-sikorski ile verilen lemmadır. Yoğun kümeler ailesinin sayılabilir bir indis tipi `ι` vardır ve `p` filtrenin içindedir. Mathlib'de bu lemma idealler dilinde bulunur. O dilde daha büyük elemanlar daha çok şey bilir, bu yüzden ispat `toDual` ile sıralamayı ters çevirir.

*Sıra sizde.* İki yoğun kümenin kesişmesi gerekmez. `D` ve `E` yoğunsa ve `D` açıksa, yani daha güçlü koşullar altında kapalıysa, `D ∩ E` kümesinin yoğun olduğunu Lean'de ispatlayın.

## Sonlu kısmi fonksiyonlar

Bir koşul, fonksiyon olan sonlu bir ikililer kümesidir. Mathlib'in `Finset` tipi “sonlu” olmayı tipin bir parçası yapar.

```lean
structure Fn (I J : Type*) where
  graph : Finset (I × J)
  func : ∀ i j k, (i, j) ∈ graph → (i, k) ∈ graph → j = k

namespace Fn

variable {I J : Type*}

instance : Preorder (Fn I J) where
  le q p := p.graph ⊆ q.graph
  le_refl _ := Finset.Subset.refl _
  le_trans _ _ _ h₁ h₂ := Finset.Subset.trans h₂ h₁

open Classical in
/-- The condition `p` with one more pair `(i, j)`, for a new `i`. -/
noncomputable def add (p : Fn I J) (i : I) (j : J) (h : ∀ k, (i, k) ∉ p.graph) : Fn I J where
  graph := insert (i, j) p.graph
  func a b c hb hc := by
    simp only [Finset.mem_insert, Prod.mk.injEq] at hb hc
    rcases hb with ⟨rfl, rfl⟩ | hb <;> rcases hc with ⟨h', rfl⟩ | hc
    · rfl
    · exact absurd hc (h c)
    · exact absurd (h' ▸ hb) (h b)
    · exact p.func a b c hb hc

theorem mem_add (p : Fn I J) (i : I) (j : J) (h) : (i, j) ∈ (p.add i j h).graph := by
  simp [add]

open Classical in
theorem add_le (p : Fn I J) (i : I) (j : J) (h) : p.add i j h ≤ p :=
  Finset.subset_insert _ _

theorem dense_dom [Nonempty J] (i : I) :
    IsDense {p : Fn I J | ∃ j, (i, j) ∈ p.graph} := by
  intro p
  by_cases h : ∃ j, (i, j) ∈ p.graph
  · exact ⟨p, h, le_refl p⟩
  · obtain ⟨j⟩ := ‹Nonempty J›
    exact ⟨p.add i j (not_exists.1 h), ⟨j, mem_add ..⟩, add_le ..⟩

end Fn
```

`add` tanımı bir ispat içerir, çünkü bir ikili daha eklendiğinde koşul yine bir fonksiyon olmalıdır. Noktayla başlayan dört satır dört durumdur. Kâğıt üzerinde bu, “$i \notin \operatorname{dom}(p)$ olduğundan” yarım cümlesidir. Son teorem, @prop:fpos-generic-function içindeki yoğunluktur. $I$ sayılabilirse `exists_generic` bütün bu kümelerle kesişen bir filtre verir, dolayısıyla bu filtrenin birleşimi $I$'nın tamamından $J$'ye bir fonksiyondur.

*Sıra sizde.* $I$ sonsuz olsun, $J$'nin iki elemanı olsun ve $g: I \to J$ bir fonksiyon olsun. $g$'den en az bir yerde farklı olan koşulların yoğun olduğunu ispatlayın.

## Δ-sistemleri

`delta_system` ifadesi @ex:fpax-three-languages içinde yer alır. Lean'deki ispatı yaklaşık 60 satırdır ve onu çözümlerde bulursunuz. Adımlar, kâğıt üzerindeki bir ispatın adımlarıdır. Öyle bir $n$ vardır ki sayılamaz çoklukta üyenin büyüklüğü $n$'dir, bu yüzden bütün üyelerin $n$ elemanlı olduğunu varsayabiliriz. Sonra $n$ üzerinde tümevarım kullanırız.

1. Bir $x$ noktası sayılamaz çoklukta üyenin içindedir. Bu üyeleri alın ve her birinden $x$'i çıkarın. $n - 1$ için hipotez, kökü $R$ olan bir Δ-sistemi verir. $x$'i geri koyun. Yeni kök $R \cup \{x\}$ olur.
2. Her nokta yalnızca sayılabilir çoklukta üyenin içindedir. Zorn lemması gereğince, ikişer ikişer ayrık üyelerden oluşan maksimal bir $D$ ailesi vardır. $D$ sayılabilir olsaydı, yalnızca sayılabilir çoklukta üye $D$'nin bir üyesiyle kesişirdi. O zaman bir üye bunların hepsinden ayrık olurdu ve $D$ maksimal olmazdı. Demek ki $D$ sayılamazdır ve kökü $\emptyset$ olur.

Durum 2'nin Lean'deki başlangıcı şöyledir. `h` hipotezi, her noktanın sayılabilir çoklukta üyenin içinde olduğunu söyler.

```lean
      obtain ⟨D, hD⟩ := zorn_subset {D | D ⊆ F ∧ D.PairwiseDisjoint id} fun c hc hch =>
        ⟨⋃₀ c, ⟨Set.sUnion_subset fun s hs => (hc hs).1,
          (Set.pairwiseDisjoint_sUnion hch.directedOn).2 fun s hs => (hc hs).2⟩,
          fun s => Set.subset_sUnion_of_mem⟩
```

Kâğıt üzerinde “Zorn lemması gereğince” yazılır. Burada ise bir zincirin birleşiminin, `F` ailesinin ikişer ikişer ayrık üyelerden oluşan bir alt ailesi olduğunu göstermek gerekir.

*Sıra sizde.* `delta_system` teoremini kullanarak, sonlu kümelerden oluşan sayılamaz bir ailenin $A \cap B = A \cap C$ koşulunu sağlayan üç farklı $A, B, C$ üyesi olduğunu gösterin.

## Adlar ve değerleri

Burada bir adın sonlu sayıda girdisi vardır ve `G` hangi koşulların filtrede olduğunu söyler.

```lean
/-- A name with finitely many entries `(name i, cond i)`. -/
inductive Name (P : Type) : Type
  | mk (n : ℕ) (name : Fin n → Name P) (cond : Fin n → P)

namespace Name

variable {P : Type}

noncomputable def value (G : P → Bool) : Name P → ZFSet.{0}
  | mk _ s p => ZFSet.range fun i : {i // G (p i)} => (s i.1).value G

def same (G : P → Bool) : Name P → Name P → Bool
  | mk _ s p, mk _ t q =>
    decide ((∀ i, G (p i) → ∃ j, G (q j) ∧ (s i).same G (t j)) ∧
      ∀ j, G (q j) → ∃ i, G (p i) ∧ (s i).same G (t j))

end Name
```

`value` tanımı @def:fnam-value ile verilen tanımdır ve sonucu, Kısım 12.2'deki anlamda bir kümedir. Böyle bir küme ekrana yazdırılamaz. `same` fonksiyonu `true` ya da `false` verir ve aşağıdaki teorem, verdiği cevabın doğru olduğunu söyler. Her iki ad üzerinde tümevarımla yapılan ispat çözümlerdedir.

```lean
theorem Name.same_iff {P : Type} (G : P → Bool) :
    ∀ σ τ : Name P, σ.same G τ ↔ σ.value G = τ.value G
```

Böylece kümeler arasındaki bir eşitliği bir hesapla ispatlayabiliriz.

```lean
inductive Cond
  | one | a | b

def Ga : Cond → Bool
  | .b => false
  | _ => true

def zero : Name Cond := ⟨0, Fin.elim0, Fin.elim0⟩

def ofConds {n : ℕ} (p : Fin n → Cond) : Name Cond := ⟨n, fun _ => zero, p⟩

example : (ofConds ![.a, .b]).value Ga = (ofConds ![.one]).value Ga :=
  (Name.same_iff _ _ _).1 (by decide)
```

Kısmi sıralı küme Kısım 5.1'dekidir, filtre $\mathbb{1}$ ve $a$ koşullarını içerir, adlar ise $\{(\emptyset, a), (\emptyset, b)\}$ ve $\{(\emptyset, \mathbb{1})\}$ adlarıdır.

*Sıra sizde.* $\sigma \in \tau$ için bir `isIn` fonksiyonu yazın ve doğru olduğunu ispatlayın.

::: check chk:fpax-library
1. Açık bir `D` için `IsDense (D ∩ E)` ifadesini ispatlayın. Önce kâğıt üzerinde: $p$'den $d \in D$ koşuluna gidin, peki sonra nereye?
2. `g` fonksiyonundan farklı olan koşulların yoğun olduğunu ispatlayın.
3. Üç üyeyi, yani `A`, `B` ve `C` kümelerini bulun.
4. `isIn` fonksiyonunu yazın ve `isIn_iff` ifadesini ispatlayın.
:::
