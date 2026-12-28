---
title: Çözümler
source: content/F9-forcing/12-forcing-proof-assistant/solutions.md
source_hash: "a7284c6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fpax-opening
1. Hayır. Dosya doğrudur. CH'nin aksiyomlar olmadan türetilemeyeceğini, yani CH'nin saf mantığın bir doğrusu olmadığını ispatlar. Bu doğrudur ve ZFC hakkında hiçbir şey söylemez. Bir insanın `ZFC` tanımını okuması gerekir.
2. Sonsuz sayıda ayırma ve yerine koyma aksiyomu vardır. Dosya, aksiyomlar kümesini bir formül alıp bir aksiyom veren bir kuralla tanımlamalıdır.
3. Hayır. Teorem, ZFC tutarlıysa ZFC'nin bunu ispatlamadığını söyler. Lean'in tip teorisi ZFC'den daha güçlüdür.
:::

::: answer chk:fpax-sets
1. $2 \cdot 2 = 4$ ağaç vardır, çünkü iki dalın her biri iki ağaçtan biridir. Bunlar üç küme verir: $\{0\}$, $\{\{0\}\}$ ve iki kez $\{0, \{0\}\}$.
2. Hayır. İki boş dalı olan ağaç ile tek bir boş dalı olan ağaç aynı $\{0\}$ kümesidir ve dal sayıları farklıdır.
3. $(x_i)_{i : \alpha}$ ağacının kuvvet kümesinin ağacı `Set α` indis tipine sahiptir. $\mathcal{U}$ üzerinde bir ağacın tanımı, $\mathcal{U}$ içinde bir indis tipi ister.
:::

::: answer chk:fpax-syntax
1. Dışarıdan: $\exists\, \forall\, \neg\, 1 \in 0$. İçeriden: $\exists\, \forall\, \neg\, 0 \in 1$.
2. ZFC'nin formülleri sonlu metinlerdir. Sonsuz listelerle bir formül “ZFC'nin bütün aksiyomları” diyebilirdi ve sayılamaz çoklukta formül olurdu. Kompaktlık teoremi geçerli olmazdı.
3. $\{x \in x\}$ kümesinden $\forall x\, x \in x$ türetebilirdik. Varsayım tek bir elemandan, sonuç ise bütün elemanlardan söz eder. Bir elemanın kendisinin elemanı olduğu, başka bir elemanın ise olmadığı bir yapı, bunun yanlış olduğunu gösterir.
4. $\Gamma = \{\varphi\}$ ile `ax` satırı. Tam metin aşağıdadır. Metin, eşitliği ve elemanlığı bir tam Boole cebirinde değer alan her `BModel` yapısı için Kısım 12.5'teki sağlamlık teoremini de içerir. Son teorem şunu söyler: $T$'nin tamamı $1$ değerini alıyor ve $\varphi$ almıyorsa, $\varphi$ $T$'den türetilemez.

```lean
import Mathlib.Data.Fin.VecNotation
import Mathlib.Order.CompleteBooleanAlgebra

inductive Fml : ℕ → Type
  | fls {n} : Fml n
  | mem {n} (i j : Fin n) : Fml n
  | eq {n} (i j : Fin n) : Fml n
  | imp {n} (φ ψ : Fml n) : Fml n
  | all {n} (φ : Fml (n + 1)) : Fml n

namespace Fml

def neg {n} (φ : Fml n) : Fml n := imp φ fls

def map : {n m : ℕ} → (Fin n → Fin m) → Fml n → Fml m
  | _, _, _, fls => fls
  | _, _, f, mem i j => mem (f i) (f j)
  | _, _, f, eq i j => eq (f i) (f j)
  | _, _, f, imp φ ψ => imp (φ.map f) (ψ.map f)
  | _, _, f, all φ => all (φ.map (Fin.cons 0 fun i => (f i).succ))

/-- The variable 0 becomes `i`, and each variable `k + 1` becomes `k`. -/
def inst {n} (φ : Fml (n + 1)) (i : Fin n) : Fml n := φ.map (Fin.cons i id)

end Fml

open Fml

inductive Prf : {n : ℕ} → Set (Fml n) → Fml n → Prop
  | ax {n} {Γ : Set (Fml n)} {φ} : φ ∈ Γ → Prf Γ φ
  | impI {n} {Γ : Set (Fml n)} {φ ψ} : Prf (insert φ Γ) ψ → Prf Γ (imp φ ψ)
  | impE {n} {Γ : Set (Fml n)} {φ ψ} : Prf Γ (imp φ ψ) → Prf Γ φ → Prf Γ ψ
  | raa {n} {Γ : Set (Fml n)} {φ} : Prf (insert (neg φ) Γ) fls → Prf Γ φ
  | allI {n} {Γ : Set (Fml n)} {φ} : Prf (map Fin.succ '' Γ) φ → Prf Γ (all φ)
  | allE {n} {Γ : Set (Fml n)} {φ} (i) : Prf Γ (all φ) → Prf Γ (inst φ i)
  | eqI {n} {Γ : Set (Fml n)} (i) : Prf Γ (eq i i)
  | eqE {n} {Γ : Set (Fml n)} {i j} (φ) :
      Prf Γ (eq i j) → Prf Γ (inst φ i) → Prf Γ (inst φ j)

def Independent (T : Set (Fml 0)) (φ : Fml 0) : Prop :=
  ¬ Prf T φ ∧ ¬ Prf T (neg φ)

/-- If no set is a member of itself, then no set contains all sets. -/
theorem no_universal_set :
    Prf (n := 0) {all (neg (mem 0 0))} (all (neg (all (mem 0 1)))) :=
  .allI (.impI (.impE
    (.allE (φ := neg (mem 0 0)) 0 (.ax (.inr ⟨_, rfl, rfl⟩)))
    (.allE (φ := mem 0 1) 0 (.ax (.inl rfl)))))

/-- A structure whose equality and membership have values in `B`. -/
structure BModel (B : Type*) [CompleteBooleanAlgebra B] where
  M : Type*
  E : M → M → B
  R : M → M → B
  refl : ∀ x, E x x = ⊤
  symm : ∀ x y, E x y ≤ E y x
  trans : ∀ x y z, E x y ⊓ E y z ≤ E x z
  left : ∀ x y z, E x y ⊓ R x z ≤ R y z
  right : ∀ x y z, E x y ⊓ R z x ≤ R z y

namespace BModel

variable {B : Type*} [CompleteBooleanAlgebra B] (V : BModel B)

def val : {n : ℕ} → Fml n → (Fin n → V.M) → B
  | _, fls, _ => ⊥
  | _, mem i j, v => V.R (v i) (v j)
  | _, eq i j, v => V.E (v i) (v j)
  | _, imp φ ψ, v => val φ v ⇨ val ψ v
  | _, all φ, v => ⨅ x, val φ (Fin.cons x v)

theorem val_map {n} (φ : Fml n) : ∀ {m} (f : Fin n → Fin m) (v : Fin m → V.M),
    V.val (φ.map f) v = V.val φ (v ∘ f) := by
  induction φ with
  | fls | mem | eq => intros; rfl
  | imp φ ψ h₁ h₂ => intro m f v; simp only [Fml.map, val, h₁, h₂]
  | all φ h =>
    intro m f v
    simp only [Fml.map, val, h]
    refine iInf_congr fun x => congrArg _ (funext fun i => ?_)
    refine Fin.cases rfl (fun i => rfl) i

theorem val_inst {n} (φ : Fml (n + 1)) (i : Fin n) (v : Fin n → V.M) :
    V.val (inst φ i) v = V.val φ (Fin.cons (v i) v) := by
  rw [inst, val_map]
  exact congrArg _ (funext fun k => Fin.cases rfl (fun _ => rfl) k)

theorem val_congr {n} (φ : Fml n) : ∀ (b : B) (v w : Fin n → V.M),
    (∀ i, b ≤ V.E (v i) (w i)) → b ≤ V.val φ v → b ≤ V.val φ w := by
  induction φ with
  | fls => exact fun _ _ _ _ h => h
  | mem i j =>
    intro b v w h hv
    exact (le_inf (h j) ((le_inf (h i) hv).trans (V.left _ _ _))).trans (V.right _ _ _)
  | eq i j =>
    intro b v w h hv
    exact (le_inf ((le_inf ((h i).trans (V.symm _ _)) hv).trans (V.trans _ _ _)) (h j)).trans
      (V.trans _ _ _)
  | imp φ ψ h₁ h₂ =>
    intro b v w h hv
    refine le_himp_iff.2 (h₂ _ v w (fun i => inf_le_left.trans (h i)) ?_)
    have := h₁ (b ⊓ V.val φ w) w v
      (fun i => inf_le_left.trans ((h i).trans (V.symm _ _))) inf_le_right
    exact (le_inf (inf_le_left.trans hv) this).trans himp_inf_le
  | all φ ih =>
    intro b v w h hv
    refine le_iInf fun x => ih b (Fin.cons x v) (Fin.cons x w) (fun i => ?_)
      (hv.trans (iInf_le _ x))
    exact Fin.cases (le_top.trans (V.refl x).ge) h i

theorem soundness {n} {Γ : Set (Fml n)} {φ} (h : Prf Γ φ) : ∀ (b : B) (v : Fin n → V.M),
    (∀ ψ ∈ Γ, b ≤ V.val ψ v) → b ≤ V.val φ v := by
  induction h with
  | ax h => exact fun b v H => H _ h
  | impI _ ih =>
    intro b v H
    refine le_himp_iff.2 (ih _ v fun ψ hψ => ?_)
    rcases hψ with rfl | hψ
    · exact inf_le_right
    · exact inf_le_left.trans (H ψ hψ)
  | impE _ _ h₁ h₂ =>
    exact fun b v H => (le_inf (h₁ b v H) (h₂ b v H)).trans himp_inf_le
  | @raa n Γ φ _ ih =>
    intro b v H
    have := ih (b ⊓ (V.val φ v)ᶜ) v fun ψ hψ => ?_
    · exact (disjoint_compl_right_iff.1 (disjoint_iff_inf_le.2 this))
    · rcases hψ with rfl | hψ
      · exact inf_le_right.trans (himp_bot _).ge
      · exact inf_le_left.trans (H ψ hψ)
  | allI _ ih =>
    intro b v H
    refine le_iInf fun x => ih b (Fin.cons x v) ?_
    rintro _ ⟨ψ, hψ, rfl⟩
    rw [val_map]
    exact H ψ hψ
  | allE i _ ih =>
    intro b v H
    rw [val_inst]
    exact (ih b v H).trans (iInf_le _ (v i))
  | eqI i => exact fun b v _ => le_top.trans (V.refl _).ge
  | @eqE n Γ i j φ _ _ h₁ h₂ =>
    intro b v H
    have := h₂ b v H
    rw [val_inst] at this ⊢
    refine V.val_congr φ b _ _ (fun k => ?_) this
    exact Fin.cases (h₁ b v H) (fun k => le_top.trans (V.refl _).ge) k

theorem independent {T : Set (Fml 0)} {φ : Fml 0} (hT : ∀ ψ ∈ T, V.val ψ ![] = ⊤)
    (h : V.val φ ![] ≠ ⊤) : ¬ Prf T φ := fun p =>
  h (top_le_iff.1 (V.soundness p ⊤ _ fun ψ hψ => (hT ψ hψ).ge))

end BModel
```
:::

::: answer chk:fpax-boolean
1. $\lVert \emptyset \in \sigma \rVert = a \wedge \lVert \emptyset = \emptyset \rVert = a$. İkinci değer için $\lVert \check{1} \subseteq \tau \rVert = \lVert \emptyset \in \tau \rVert = 1$. Ayrıca $\lVert \tau \subseteq \check{1} \rVert = (1 \Rightarrow 1) \wedge (b \Rightarrow \lVert \check{1} \in \check{1} \rVert) = (b \Rightarrow 0) = a$. O hâlde $\lVert \tau = \check{1} \rVert = a$.
2. $\rho = \{(\emptyset, 0)\}$. Girdinin değeri $0$'dır, bu yüzden hiçbir şey söylemez.
3. Değeri $0$ olan bir girdi sayılmaz. Bu yüzden bir ad, özyinelemeyle, değeri $1$ olan girdilerinin bütün kümelerinin kümesinin yerine geçer. Adlar, Kısım 12.2'deki ağaçların bazı yararsız dallar eklenmiş hâlidir.
4. İkinci yarıda $\sigma$ ile $\rho$'nun yerlerini değiştiririz. O zaman daha küçük üçlünün ilk adı $\rho$'dan gelir ve düzeyinin $\sigma$'nın düzeyinden küçük olması gerekmez. Üç düzeyin en büyüğü her iki yarıda da küçülür.
:::

::: answer chk:fpax-bvm-zfc
1. raa kuralı: $z \wedge \neg v = 0$ eşitliğinden $z \le v$ sonucunu çıkardık ve bunun için $\neg \neg v = v$ gerekir. Bu yasanın geçerli olmadığı bir cebir için, örneğin bir uzayın açık kümeleri için, öbür kurallar sağlam kalır. Çelişkiyle ispatları yitiririz ve sezgici mantığın bir modelini elde ederiz.
2. Bunlar $v = 0, a, b, 1$ için $\{(\emptyset, v)\}$ adlarıdır. $\chi \subseteq \sigma$ önermesinin değeri $v \Rightarrow a$'dır. Bu değer $v = 0$ ve $v = a$ için $1$'dir.
3. Belirli bir en küçük ordinal vardır, ama bu düzeyde değeri $v$ olan birçok ad, hatta sonsuz sayıda ad bulunabilir. Bunlar arasında bir seçim yapmamız gerekmez, çünkü bir düzeye kadar bütün adları alırız.
4. Sonuç “ZFC tutarlıysa” diye başlar. ZFC $\lVert \bot \rVert = 0 \ne 1$ olduğunu ispatlar. ZFC tutarsızsa da ispatlar, çünkü o zaman her şeyi ispatlar. $\varphi = \bot$ için sonuç yalnızca şunu söyler: ZFC tutarlıysa ZFC $\bot$'yi ispatlamaz.
:::

::: answer chk:fpax-cohen
1. “Öyle bir $n$ vardır ki $(\alpha, n)$ ve $(\beta, n)$, $\operatorname{dom}(p)$ içinde değildir” adımı geçerli olmaz. $\alpha$ ve $\beta$ satırları aynı olan tabloların kümesi açık, kapalı ve boş olmayan bir kümedir, bu yüzden $\lVert c_\alpha = c_\beta \rVert \ne 0$. Böyle olmak zorundadır, çünkü $5$ kümesinin yalnızca $32$ alt kümesi vardır.
2. Değer $U_{\alpha, 0} \cup U_{\beta, 0}$'dır. Bu küme açık ve kapalıdır, bu yüzden supremumdur. $x(\alpha, 0) = 0$ ve $x(\beta, 0) = 1$ olan bir tablo bu kümededir.
3. $2^{\aleph_0} \ge \aleph_5$ önermesinin değeri $1$'dir. $\mathbf{V}$ içinde birebir bir $h: \omega_5 \to \mathcal{P}(\omega)$ fonksiyonu alın. @lem:fpax-check gereğince $\check{h}$, $1$ değeriyle birebirdir ve değerleri $\check{\omega}$'nın alt kümeleridir. $\mathbf{V}$'nin bütün kardinalleri $1$ değerini korur.
4. @lem:fpax-ccc geçerli olmaz: $\omega_1$ tane $\{(0, \alpha)\}$ koşulu ikişer ikişer bağdaşmaz. Jenerik fonksiyon $\omega$'yı $\omega_1$ üzerine örten biçimde gönderir, çünkü her $\alpha < \omega_1$ için görüntü kümesinde $\alpha$ bulunan koşullar yoğundur. O hâlde “$\check{\omega}_1$ sayılabilirdir” önermesinin değeri $1$'dir.
:::

::: answer chk:fpax-ctm
1. $\neg$CH, $\omega_2$'den söz eder. İspat, $\aleph_1$ ve $\aleph_2$'nin $M$ içinde ve $M[G]$ içinde var olmasını ve $M$ içinde sayılabilir kümelerin sayılabilir bir birleşiminin sayılabilir olmasını gerektirir. Bütün bunlar sıra tiplerini kullanır.
2. Boole değerleri, kümelerin tam tipi üzerinde hesaplanır. Bu tip, yerine koymayı bütün fonksiyonlar için sağlar, bu yüzden program hiçbir zaman tek tek bir örnek istemez.
3. Alt yolda. Üst yolda $\mathbf{V}$'ninki olan $\omega_2$ ve onun $\check{\omega}_2$ adı vardır. “$\check{\omega}_2$ ikinci sayılamaz kardinaldir” cümlesinin değeri $1$'dir.
:::

::: answer chk:fpax-library
1. $p$'den $d \le p$ olan bir $d \in D$'ye, sonra $d$'den $e \le d$ olan bir $e \in E$'ye geçin. $D$ açık olduğundan $e \in D$.

```lean
theorem IsDense.inter {P : Type*} [Preorder P] {D E : Set P} (hD : IsDense D) (hE : IsDense E)
    (open' : ∀ p ∈ D, ∀ q ≤ p, q ∈ D) : IsDense (D ∩ E) := fun p =>
  let ⟨d, hd, hdp⟩ := hD p
  let ⟨e, he, hed⟩ := hE d
  ⟨e, ⟨open' d hd e hed, he⟩, hed.trans hdp⟩
```

2. $p$'nin tanım kümesi sonludur ve $I$ sonsuzdur. O hâlde tanım kümesinin dışında bir $i$ vardır. $j \ne g(i)$ olan bir $(i, j)$ ikilisini ekleyin. Aşağıdaki ikinci teorem bunu `exists_generic` ile birleştirir: sayılabilir bir $I$ için $I$'dan $J$'ye öyle bir $g$ fonksiyonu vardır ki sonlu parçaları bir filtrenin koşullarıdır.

```lean
namespace Fn

variable {I J : Type*}

open Classical in
theorem dense_differs [Infinite I] [Nontrivial J] (g : I → J) :
    IsDense {p : Fn I J | ∃ i j, (i, j) ∈ p.graph ∧ j ≠ g i} := by
  intro p
  obtain ⟨i, hi⟩ := Infinite.exists_notMem_finset (p.graph.image Prod.fst)
  obtain ⟨j, hj⟩ := exists_ne (g i)
  exact ⟨p.add i j fun k hk => hi (Finset.mem_image_of_mem Prod.fst hk),
    ⟨i, j, mem_add .., hj⟩, add_le ..⟩

theorem exists_generic_function [Countable I] [Nonempty J] (p : Fn I J) :
    ∃ g : I → J, ∃ G : Set (Fn I J), IsFilter G ∧ p ∈ G ∧
      ∀ i j, g i = j ↔ ∃ q ∈ G, (i, j) ∈ q.graph := by
  obtain ⟨G, hG, hp, h⟩ := exists_generic p _ (dense_dom (J := J))
  choose d hd hdG using h
  choose g hg using hd
  refine ⟨g, G, hG, hp, fun i j => ⟨?_, ?_⟩⟩
  · rintro rfl
    exact ⟨d i, hdG i, hg i⟩
  · rintro ⟨q, hq, hj⟩
    obtain ⟨s, -, hs, hs'⟩ := hG.common _ (hdG i) q hq
    exact s.func i _ _ (hs (hg i)) (hs' hj)

end Fn
```

3. Önce Δ-sistemi lemmasının ispatı.

```lean
theorem delta_system_card {α : Type*} [DecidableEq α] (n : ℕ) :
    ∀ F : Set (Finset α), ¬ F.Countable → (∀ A ∈ F, A.card = n) →
      ∃ R, ∃ D ⊆ F, ¬ D.Countable ∧ ∀ A ∈ D, ∀ B ∈ D, A ≠ B → A ∩ B = R := by
  induction n with
  | zero =>
    intro F hF hn
    exact absurd ((Set.countable_singleton ∅).mono fun A hA =>
      Finset.card_eq_zero.1 (hn A hA)) hF
  | succ n ih =>
    intro F hF hn
    by_cases h : ∃ x, ¬ {A ∈ F | x ∈ A}.Countable
    · -- Case 1: one point `x` is in uncountably many members.
      obtain ⟨x, hx⟩ := h
      have inj : Set.InjOn (fun A => A.erase x) {A ∈ F | x ∈ A} := fun A hA B hB e => by
        rw [← Finset.insert_erase hA.2, ← Finset.insert_erase hB.2]
        exact congrArg (insert x) e
      obtain ⟨R, D, hD, hDu, hR⟩ := ih ((fun A => A.erase x) '' {A ∈ F | x ∈ A})
        (fun hc => hx (Set.countable_of_injective_of_countable_image inj hc))
        (by rintro _ ⟨A, hA, rfl⟩; simp [Finset.card_erase_of_mem hA.2, hn A hA.1])
      have back : ∀ B ∈ D, x ∉ B ∧ insert x B ∈ F := fun B hB => by
        obtain ⟨A, hA, rfl⟩ := hD hB
        exact ⟨Finset.notMem_erase x A, by simpa [Finset.insert_erase hA.2] using hA.1⟩
      refine ⟨insert x R, insert x '' D, ?_, fun hc => hDu ?_, ?_⟩
      · rintro _ ⟨B, hB, rfl⟩
        exact (back B hB).2
      · refine Set.countable_of_injective_of_countable_image (fun A hA B hB e => ?_) hc
        rw [← Finset.erase_insert (back A hA).1, ← Finset.erase_insert (back B hB).1]
        exact congrArg (fun C => C.erase x) e
      · rintro _ ⟨A, hA, rfl⟩ _ ⟨B, hB, rfl⟩ hAB
        rw [← Finset.insert_inter_distrib, hR A hA B hB fun e => hAB (e ▸ rfl)]
    · -- Case 2: each point is in countably many members. Take a maximal disjoint family.
      have h : ∀ x, {A ∈ F | x ∈ A}.Countable := fun x => not_not.1 fun hx => h ⟨x, hx⟩
      obtain ⟨D, hD⟩ := zorn_subset {D | D ⊆ F ∧ D.PairwiseDisjoint id} fun c hc hch =>
        ⟨⋃₀ c, ⟨Set.sUnion_subset fun s hs => (hc hs).1,
          (Set.pairwiseDisjoint_sUnion hch.directedOn).2 fun s hs => (hc hs).2⟩,
          fun s => Set.subset_sUnion_of_mem⟩
      refine ⟨∅, D, hD.prop.1, fun hDc => ?_, fun A hA B hB hAB =>
        Finset.disjoint_iff_inter_eq_empty.1 (hD.prop.2 hA hB hAB)⟩
      have hU : (⋃ A ∈ D, ⋃ x ∈ A, {B ∈ F | x ∈ B}).Countable :=
        hDc.biUnion fun A _ => A.countable_toSet.biUnion fun x _ => h x
      obtain ⟨A, hA, hAU⟩ := Set.not_subset.1 fun hs => hF (hU.mono hs)
      have disj : ∀ B ∈ D, ∀ x ∈ B, x ∉ A := fun B hB x hxB hxA =>
        hAU (Set.mem_biUnion hB (Set.mem_biUnion hxB ⟨hA, hxA⟩))
      have hAD : A ∈ D := hD.le_of_ge ⟨Set.insert_subset hA hD.prop.1,
        hD.prop.2.insert fun B hB _ => Finset.disjoint_right.2 (disj B hB)⟩
        (Set.subset_insert A D) (Set.mem_insert A D)
      obtain ⟨x, hx⟩ := Finset.card_pos.1 (by rw [hn A hA]; exact n.succ_pos)
      exact disj A hAD x hx hx

theorem delta_system {α : Type*} [DecidableEq α] (F : Set (Finset α)) (hF : ¬ F.Countable) :
    ∃ R, ∃ D ⊆ F, ¬ D.Countable ∧ ∀ A ∈ D, ∀ B ∈ D, A ≠ B → A ∩ B = R := by
  obtain ⟨n, hn⟩ : ∃ n : ℕ, ¬ {A ∈ F | A.card = n}.Countable := by
    by_contra! h
    exact hF ((Set.countable_iUnion h).mono fun A hA =>
      (Set.mem_iUnion (s := fun n => {A ∈ F | A.card = n})).2 ⟨A.card, hA, rfl⟩)
  obtain ⟨R, D, hD, h⟩ := delta_system_card n {A ∈ F | A.card = n} hn fun A hA => hA.2
  exact ⟨R, D, fun A hA => (hD hA).1, h⟩
```

Sayılamaz bir $D$ kümesi sonsuzdur, bu yüzden üç farklı elemanı vardır. Bütün kesişimler köktür.

```lean
example {α : Type*} [DecidableEq α] (F : Set (Finset α)) (hF : ¬ F.Countable) :
    ∃ A ∈ F, ∃ B ∈ F, ∃ C ∈ F, A ≠ B ∧ A ≠ C ∧ B ≠ C ∧ A ∩ B = A ∩ C := by
  obtain ⟨R, D, hD, hc, h⟩ := delta_system F hF
  have hinf : D.Infinite := fun hf => hc hf.countable
  obtain ⟨t, ht, h3⟩ := hinf.exists_subset_card_eq 3
  obtain ⟨A, B, C, hAB, hAC, hBC, rfl⟩ := Finset.card_eq_three.1 h3
  have hA := ht (show A ∈ _ by simp)
  have hB := ht (show B ∈ _ by simp)
  have hC := ht (show C ∈ _ by simp)
  exact ⟨A, hD hA, B, hD hB, C, hD hC, hAB, hAC, hBC, by rw [h A hA B hB hAB, h A hA C hC hAC]⟩
```

4. Önce `same` fonksiyonunun doğru olduğunun ispatı. Bir yanda sayılan her girdinin öbür yanda sayılan bir eşi varsa iki ad aynı değere sahiptir.

```lean
theorem Name.same_iff {P : Type} (G : P → Bool) :
    ∀ σ τ : Name P, σ.same G τ ↔ σ.value G = τ.value G
  | mk _ s p, mk _ t q => by
    simp only [same, value, decide_eq_true_eq, same_iff G (s _) (t _)]
    constructor
    · rintro ⟨h₁, h₂⟩
      ext z
      simp only [ZFSet.mem_range, Subtype.exists]
      constructor
      · rintro ⟨i, hi, rfl⟩
        obtain ⟨j, hj, e⟩ := h₁ i hi
        exact ⟨j, hj, e.symm⟩
      · rintro ⟨j, hj, rfl⟩
        obtain ⟨i, hi, e⟩ := h₂ j hj
        exact ⟨i, hi, e⟩
    · intro h
      simp only [ZFSet.ext_iff, ZFSet.mem_range, Subtype.exists] at h
      refine ⟨fun i hi => ?_, fun j hj => ?_⟩
      · obtain ⟨j, hj, e⟩ := (h _).1 ⟨i, hi, fun _ => .rfl⟩
        exact ⟨j, hj, ZFSet.ext fun z => (e z).symm⟩
      · obtain ⟨i, hi, e⟩ := (h _).2 ⟨j, hj, fun _ => .rfl⟩
        exact ⟨i, hi, ZFSet.ext e⟩
```

$\tau$'nun, koşulu `G` içinde olan bir girdisi $\sigma$ ile aynı değere sahipse $\sigma$ adı $\tau$'nun içindedir.

```lean
def Name.isIn {P : Type} (G : P → Bool) (σ : Name P) : Name P → Bool
  | mk _ t q => decide (∃ j, G (q j) ∧ σ.same G (t j))

theorem Name.isIn_iff {P : Type} (G : P → Bool) (σ : Name P) :
    ∀ τ : Name P, σ.isIn G τ ↔ σ.value G ∈ τ.value G
  | mk _ t q => by
    simp only [isIn, value, same_iff, decide_eq_true_eq, ZFSet.mem_range, Subtype.exists]
    exact ⟨fun ⟨j, hj, e⟩ => ⟨j, hj, e.symm⟩, fun ⟨j, hj, e⟩ => ⟨j, hj, e.symm⟩⟩

end Forcing
```
:::

::: answer chk:fpax-open
1. Hiçbir şey. `h` varsayımı sonucun kendisidir. Çekirdek bunu kabul eder, çünkü “A ise A” doğrudur.
2. Bu sizin seçiminize bırakılmıştır. $\mathbf{L}$ içinde GCH için yoğunlaşma lemması, ondan önce de $L_\alpha$ düzeylerinin sağlama bağıntısının bir küme fonksiyonu olarak verilmesi gerekir. Scott'ın teoremi için, bir şema olarak Łoś teoremiyle birlikte, bir sınıfın ultrakuvveti gerekir.
:::

## Alıştırmalar

::: solution exr:fpax-tree-three
$n$'nin ağacının dalları $0, 1, \dots, n - 1$ sayılarının ağaçlarıdır. $n = 3$ için nokta sayıları üç dalda $1$, $2$, $4$'tür ve kökle birlikte $8$ nokta vardır. Genel olarak $2^n$ nokta vardır. Tümevarımla, sayı $1 + 2^0 + 2^1 + \cdots + 2^{n-1} = 2^n$ olur.
:::

::: solution exr:fpax-tree-one
$e$, hiç dalı olmayan ağaç olsun. Bir elemanlı `Unit` indis tipini $e$ dalıyla, $\mathbb{N}$ indis tipini de bütün dalları $e$ olacak şekilde alın. Birinci ağacın her dalı, küme olarak ikincinin $0$ dalına eşittir. İkinci ağacın her dalı, küme olarak birincinin biricik dalına eşittir. Her iki durumda da $e$'yi $e$ ile karşılaştırırız ve orada her iki koşul da boştur.
:::

::: solution exr:fpax-reflexive
$\lVert \emptyset \in \rho \rVert = (a \wedge 1) \vee (b \wedge \lVert \emptyset = \check{1} \rVert) = a \vee (b \wedge 0) = a$ ve $\lVert \check{1} \in \rho \rVert = (a \wedge 0) \vee (b \wedge 1) = b$. O hâlde $\lVert \rho \subseteq \rho \rVert = (a \Rightarrow a) \wedge (b \Rightarrow b) = 1$.

Bütün adlar için bu, @prop:fpax-bvm-equality içindeki madde 1'dir. Kısım 12.4'teki `BSet` tipi için Lean'deki ispat şöyledir.

```lean
namespace BSet

variable {B : Type u} [CompleteBooleanAlgebra B]

theorem eq_refl : ∀ x : BSet B, x.eq x = ⊤
  | mk _ s p => by
    have h i : p i ≤ p i ⊓ (s i).eq (s i) := by rw [eq_refl (s i), inf_top_eq]
    refine top_le_iff.1 (le_inf (le_iInf fun i => ?_) (le_iInf fun i => ?_)) <;>
      exact le_himp_iff.2 (inf_le_right.trans ((h i).trans (le_iSup_of_le i le_rfl)))

end BSet
```
:::

::: solution exr:fpax-pairing-data
İçeriden bakınca $w, z, y, x$ değişkenleri $0, 1, 2, 3$'tür. O hâlde aksiyom $\forall\, \forall\, \exists\, \forall\, (0 \in 1 \leftrightarrow 0 = 3 \vee 0 = 2)$ olur. $\exists$ olmadan $\forall\, \forall\, \neg \forall\, \neg \forall\, (0 \in 1 \leftrightarrow 0 = 3 \vee 0 = 2)$ olur. Dört niceleyici vardır. $\neg$ işareti hiçbir değişkeni bağlamaz, bu yüzden sayılar aynı kalır.
:::

::: solution exr:fpax-tree-ext
Önce, ağaç üzerinde tümevarımla, her ağaç küme olarak kendisine eşittir: $x_i$ dalı için $x_i$ dalını seçin. O hâlde her $x_i$ dalı $x$'in bir elemanıdır.

$x = (x_i)_{i : \alpha}$ ve $y = (y_j)_{j : \beta}$ aynı elemanlara sahip olsun. $i : \alpha$ için $x_i$ ağacı $x$'in bir elemanıdır, bu yüzden $y$'nin de bir elemanıdır. Bu, $x_i$ ile $y_j$ küme olarak eşit olacak şekilde bir $j$ bulunduğunu söyler. Aynı yolla her $j$ için bir $i$ buluruz. Bunlar @def:fpax-pset içindeki iki koşuldur.
:::

::: solution exr:fpax-three-atoms
$\lVert \sigma = \emptyset \rVert = (\{1\} \Rightarrow 0) = \{2, 3\}$ ve $\lVert \sigma = \sigma \rVert = \{1, 2, 3\}$ olur. O hâlde şunu elde ederiz:
$$ \lVert \sigma \in \tau \rVert = (\{1, 2\} \cap \{2, 3\}) \cup \{2, 3\} = \{2, 3\}, \qquad \lVert \emptyset \in \tau \rVert = \{1, 2\} \cup (\{2, 3\} \cap \{2, 3\}) = \{1, 2, 3\} . $$
$1$ dünyasında $\sigma = \{\emptyset\}$ ve $\tau = \{\emptyset\}$, bu yüzden $\sigma \notin \tau$. $2$ dünyasında $\sigma = \emptyset$ ve $\emptyset$ her iki girdi nedeniyle $\tau$'nun içindedir. $3$ dünyasında $\sigma = \emptyset$ ve $\tau = \{\sigma\} = \{\emptyset\}$. O hâlde bütün dünyalarda $\emptyset \in \tau$, $2$ ve $3$ dünyalarında da $\sigma \in \tau$ olur.
:::

::: solution exr:fpax-eight-names
Supremum yasası $\lVert \emptyset \in \sigma_T \rVert = \bar{T}$ verir. O hâlde $\lVert \sigma_S \subseteq \sigma_T \rVert = \bigwedge_{s \in S} (s \Rightarrow \bar{T}) = (\bar{S} \Rightarrow \bar{T})$ olur ve formül bundan çıkar.

Madde 1: $x \Rightarrow x$, $1$'dir. Madde 2: formül simetriktir. Madde 3: $z$, $S, T$ için ve $T, R$ için olan değerlerin infimumu olsun. @eq:fpax-implies gereğince $z \wedge \bar{S} \le \bar{T}$ ve $z \wedge \bar{T} \le \bar{R}$. O hâlde $z \wedge \bar{S} \le \bar{R}$ ve aynı yolla $z \wedge \bar{R} \le \bar{S}$.

Değer ancak ve ancak $\bar{S} = \bar{T}$ ise $1$'dir. Supremum $\emptyset$ için $0$, $\{a\}$ için $a$, $\{b\}$ için $b$ ve öbür beş küme için $1$'dir. O hâlde $1 + 1 + 1 + 25 = 28$ ikili vardır.
:::

::: solution exr:fpax-bounded
$\forall x \in \sigma\ \varphi(x)$ formülü $\neg \exists x \in \sigma\ \neg \varphi(x)$ demektir. O hâlde değeri şudur:
$$ \neg \bigvee_{(\pi, a) \in \sigma} a \wedge \neg \lVert \varphi(\pi) \rVert = \bigwedge_{(\pi, a) \in \sigma} \neg a \vee \lVert \varphi(\pi) \rVert . $$
Örnek için $\lVert \emptyset \in \sigma \rVert = a$ ve $\lVert \check{1} \in \sigma \rVert = a \wedge \lVert \check{1} = \emptyset \rVert = 0$. O hâlde değer $(1 \Rightarrow a) \wedge (b \Rightarrow 0) = a$ olur. $a$ dünyasında her iki ad da $\{\emptyset\}$'dir, $b$ dünyasında ise $\tau$ kümesi $\sigma = \emptyset$ kümesinin bir alt kümesi değildir.
:::

::: solution exr:fpax-supremum
@thm:fpos-completion ispatından üç olgu biliyoruz. $q \le p$ ise $e(q) \le e(p)$ olur. $p \perp q$ olması ancak ve ancak $e(p) \wedge e(q) = 0$ ise doğrudur. Her $c \in \mathbb{B}$, bütün $e(p) \le c$ elemanlarının supremumudur. O hâlde $c \ne 0$ için $e(p) \le c$ olan bir $p$ vardır. Bundan başka $c \le e(p')$ ise $p$ ile $p'$ bağdaşır ve $e(r) \le c$ olan bir $r \le p, p'$ vardır. Buna (∗) diyelim.

*İddia 1.* $e(p) \le \bigvee S$ olduğunu varsayalım ve $q \le p$ olsun. O zaman $0 \ne e(q) = \bigvee_{s \in S} e(q) \wedge s$. O hâlde en az bir $s$ için $e(q) \wedge s \ne 0$ olur ve (∗), $e(r) \le s$ olan bir $r \le q$ verir. Tersine, küme $p$'nin altında yoğun olsun ve $c = e(p) \wedge \neg \bigvee S \ne 0$ olduğunu varsayalım. (∗) gereğince $e(r) \le c$ olan bir $r \le p$ vardır. Bir $q \le r$ için $e(q) \le s \le \bigvee S$ olur. Ama $e(q) \le e(r) \le \neg \bigvee S$, bu bir çelişkidir.

*İddia 2.* $e(p) \le (v \Rightarrow w)$, $q \le p$ ve $e(q) \le v$ ise $e(q) \le e(p) \wedge v \le w$ olur. Tersine, $c = e(p) \wedge v \wedge \neg w \ne 0$ olduğunu varsayalım. (∗) gereğince $e(q) \le c$ olan bir $q \le p$ vardır. O hâlde $e(q) \le v$ olur ve varsayım $e(q) \le w$ verir. Ama $e(q) \le \neg w$, bu bir çelişkidir.

*$\in$ ve $=$ için madde 1.* @def:fnam-star içindeki tümevarımı kullanırız. $\pi^e \in \tau^e$ önermesinin değeri, $(\rho, r) \in \tau$ olmak üzere $e(r) \wedge \lVert \pi^e = \rho^e \rVert$ elemanlarının supremumudur. İddia 1 ve varsayım gereğince $e(p)$'nin bunun altında olması, ancak ve ancak en az bir $(\rho, r) \in \tau$ için $e(q) \le e(r)$ ve $q \Vdash^* \pi = \rho$ olan bütün $q$'ların kümesi $p$'nin altında yoğun ise doğrudur. $\Vdash^*$ tanımının maddesinde $e(q) \le e(r)$ yerine $q \le r$ vardır. Bu, yoğunluk için fark yaratmaz: $e(q) \le e(r)$ ise $q$ ile $r$ bağdaşır ve ikisinin de altında olan bir koşula geçeriz.

$\sigma = \tau$ için önce şunu gösterelim:
$$ \lVert \sigma^e = \tau^e \rVert = \bigwedge_{\pi} \bigl( \lVert \pi^e \in \sigma^e \rVert \Leftrightarrow \lVert \pi^e \in \tau^e \rVert \bigr) , $$
burada $\pi$, $\operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$ üzerinde değişir ve $v \Leftrightarrow w$, $(v \Rightarrow w) \wedge (w \Rightarrow v)$ demektir. Burada “$\le$”, @prop:fpax-bvm-equality içindeki madde 5'tir ve “$\ge$”, $(\pi, r) \in \sigma$ için $e(r) \le \lVert \pi^e \in \sigma^e \rVert$ olduğundan geçerlidir. İddia 2 ve varsayım gereğince $e(p)$'nin sağ tarafın altında olması, ancak ve ancak bütün $\pi$ ve bütün $q \le p$ için şu geçerliyse doğrudur: $q \Vdash^* \pi \in \sigma$ ancak ve ancak $q \Vdash^* \pi \in \tau$ ise. Bu, tanımın maddesidir.

*Formüller için madde 1.* $\wedge$ için iddia doğrudan görülür. $\neg$ için iddia 2'yi $w = 0$ ile kullanın: hiçbir $q$ için $e(q) \le 0$ olmaz. $\forall x\, \varphi(x)$ için tanımın maddesi bütün $\mathbb{P}$-adları $\rho$'yu ister, değer ise bütün $\mathbb{B}$-adları üzerinden bir infimumdur. O hâlde her $\mathbb{B}$-adı $\rho$'nun $\lVert \rho = (\rho_-)^e \rVert = 1$ eşitliğini sağladığını göstermeliyiz. Tümevarım kullanırız. $(\pi, a) \in \rho$ olsun. $e(p) \le a$ olan her $p$ için $((\pi_-)^e, e(p))$ ikilisi $(\rho_-)^e$ içindedir. Bu $e(p)$'lerin supremumu $a$'dır, bu yüzden $\pi$ için varsayım gereğince $a \le \lVert (\pi_-)^e \in (\rho_-)^e \rVert = \lVert \pi \in (\rho_-)^e \rVert$. Tersine, $e(p) \le a \le \lVert \pi \in \rho \rVert = \lVert (\pi_-)^e \in \rho \rVert$. O hâlde her iki kapsamanın değeri $1$'dir ve önermenin 6 numaralı maddesi gereğince, $\mathbb{P}$-adları $\rho$'nun $\rho^e$ adları üzerinden alınan infimum aynıdır.

*Madde 2.* Değer, altındaki bütün $e(p)$'lerin supremumudur ve madde 1 gereğince bunlar $p \Vdash^* \varphi(\sigma)$ olan $e(p)$'lerdir.
:::

::: solution exr:fpax-union
$\upsilon = \{(\rho, a \wedge b) : (\pi, a) \in \sigma,\ (\rho, b) \in \pi\}$ olsun. @lem:fpax-bounded ve $a \wedge \bigvee S = \bigvee \{a \wedge s : s \in S\}$ yasası gereğince şu geçerlidir:
$$ \lVert \exists y \in \sigma\ \xi \in y \rVert = \bigvee_{(\pi, a) \in \sigma} a \wedge \bigvee_{(\rho, b) \in \pi} b \wedge \lVert \xi = \rho \rVert = \bigvee_{(\pi, a) \in \sigma} \bigvee_{(\rho, b) \in \pi} a \wedge b \wedge \lVert \xi = \rho \rVert = \lVert \xi \in \upsilon \rVert . $$
Bu her $\xi$ adı için geçerlidir, bu yüzden “$\upsilon$, $\sigma$'nın birleşimidir” önermesinin değeri $1$'dir.
:::

::: solution exr:fpax-maximum
$\lVert \varphi(\tau) \rVert$ değerleri $\mathbb{B}$'nin bir alt kümesini oluşturur. Seçim aksiyomu gereğince bunu $(v_\xi)_{\xi < \lambda}$ olarak yazarız. Her $\xi$ için değeri $v_\xi$ olan en küçük düzeyli bir $\tau_\xi$ adı seçin. $v = \bigvee_\xi v_\xi = \lVert \exists x\, \varphi(x) \rVert$ olsun ve $a_\xi$ ipucundaki gibi olsun.

$\eta < \xi$ için $a_\eta \wedge a_\xi \le v_\eta \wedge \neg v_\eta = 0$ olur. $a_\xi$'lerin supremumu $v$'dir. Değilse, $c = v \wedge \neg \bigvee_\xi a_\xi \ne 0$ olsun ve $\xi$, $c \wedge v_\xi \ne 0$ olan en küçük indis olsun. O zaman $c \wedge v_\xi \le a_\xi$ ve $c \wedge a_\xi = 0$, bu bir çelişkidir.

$\tau = \{(\pi, a_\xi \wedge b) : \xi < \lambda,\ (\pi, b) \in \tau_\xi\}$ olsun. $a_\xi \le \lVert \tau = \tau_\xi \rVert$ olduğunu iddia ediyoruz. $(\pi, b) \in \tau_\xi$ için $a_\xi \wedge b \le \lVert \pi \in \tau \rVert$ olur, bu yüzden $a_\xi \le \lVert \tau_\xi \subseteq \tau \rVert$. Şimdi $\tau$'nun bir $(\pi, a_\eta \wedge b)$ girdisini alın. $\eta \ne \xi$ ise $a_\xi \wedge a_\eta \wedge b = 0$. $\eta = \xi$ ise $a_\xi \wedge b \le \lVert \pi \in \tau_\xi \rVert$. O hâlde $a_\xi \le \lVert \tau \subseteq \tau_\xi \rVert$.

@prop:fpax-bvm-equality içindeki madde 6 gereğince her $\xi$ için $a_\xi = a_\xi \wedge v_\xi \le \lVert \varphi(\tau) \rVert$. O hâlde $v \le \lVert \varphi(\tau) \rVert \le v$.
:::

::: solution exr:fpax-con
`ZFSet.{0}` tipi `Type 1` içindedir. İspat bu evreni kullanır. @thm:inc-second, ZFC tutarlıysa ZFC'nin ZFC'nin tutarlılığını ispatlamadığını söyler. Daha güçlü teoriler hakkında hiçbir şey söylemez ve evrenleriyle birlikte Lean daha güçlüdür. Aynı yolla, erişilemez bir $\kappa$ kardinali eklenmiş ZFC, $V_\kappa$ modeliyle ZFC'nin tutarlı olduğunu ispatlar.

Teorem Lean'in kendisi için de geçerlidir: Lean tutarlıysa kendi tutarlılığını ispatlamaz. Lean'deki her ispat sonlu sayıda evren kullanır ve bir evreni daha olan bir teori bu parçanın tutarlı olduğunu gösterebilir. O hâlde her $n$ için ilk $n$ evren ele alınabilir, ama hepsi birden ele alınamaz.
:::

::: solution exr:fpax-atomic
$I$'nın alt kümeleri için şunlar geçerlidir: $i \in \bigvee S$ olması ancak ve ancak $i$, $S$'nin en az bir elemanının içindeyse doğrudur ve $i \in (v \Rightarrow w)$ olması ancak ve ancak $i \in v$ önermesi $i \in w$ önermesini gerektiriyorsa doğrudur. Aynısı infimumlar için de geçerlidir.

*Atomik formüller.* Düzeyler üzerinde tümevarımla, $i \in \lVert \pi \in \tau \rVert$ olması ancak ve ancak $i \in B$ ve $\pi_i = \rho_i$ olan bir $(\rho, B) \in \tau$ varsa, yani ancak ve ancak $\pi_i \in \tau_i$ ise doğrudur. Sonra, $i \in \lVert \sigma \subseteq \tau \rVert$ olması ancak ve ancak $i \in A$ olan her $(\pi, A) \in \sigma$ için $\pi_i \in \tau_i$ ise, yani ancak ve ancak $\sigma_i \subseteq \tau_i$ ise doğrudur.

*Formüller.* $\to$ için yukarıdaki kuralı kullanın. $\forall x\, \varphi(x)$ için $i$'nin değerin içinde olması, ancak ve ancak her $\rho$ adı için $\varphi(\rho_i)$ doğruysa geçerlidir. Her $x$ kümesi, $\rho = \check{x}$ ile $\rho_i$ biçimindedir. O hâlde bu, $\varphi(x)$'in bütün $x$ kümeleri için doğru olduğunu söyler. Bu bir şemadır, her $\varphi$ için bir teoremdir.

O hâlde ad içermeyen bir cümlenin değeri, cümle $\mathbf{V}$ içinde doğruysa $I = 1$, değilse $\emptyset = 0$ olur. Özel olarak bu, CH için geçerlidir. Böyle bir cebir, $\mathbf{V}$'nin yan yana duran $\lvert I \rvert$ kopyasını verir ve bunların hiçbirinde yeni bir şey doğru olmaz.
:::

::: solution exr:fpax-foundation
Aksiyom, boş olmayan her $x$ kümesinin, hiçbir elemanı $x$ içinde olmayan bir $y$ elemanı olduğunu söyler. $\sigma$ bir ad olsun ve $c$, “$\sigma$'nın bir elemanı vardır ve her $y \in \sigma$ için $z \in \sigma$ olan bir $z \in y$ vardır” önermesinin değeri olsun. $c = 0$ olduğunu gösterelim.

$c \ne 0$ olduğunu varsayalım. O zaman $c \le \bigvee_\pi \lVert \pi \in \sigma \rVert$, bu yüzden $c \wedge \lVert \pi \in \sigma \rVert \ne 0$ olan bir $\pi$ adı vardır. En küçük düzeyli böyle bir $\pi$ alın ve $d = c \wedge \lVert \pi \in \sigma \rVert$ olsun. Önermenin ikinci kısmı ve @lem:fpax-bounded gereğince şu geçerlidir:
$$ d \le \lVert \exists z \in \pi\ z \in \sigma \rVert = \bigvee_{(\rho, b) \in \pi} b \wedge \lVert \rho \in \sigma \rVert . $$
O hâlde $d \wedge \lVert \rho \in \sigma \rVert \ne 0$ olan bir $\rho \in \operatorname{dom}(\pi)$ vardır. O zaman $c \wedge \lVert \rho \in \sigma \rVert \ne 0$ olur ve $\rho$'nun düzeyi $\pi$'nin düzeyinden küçüktür. Bu bir çelişkidir. İspat, $\mathbf{V}$ içinde temel aksiyomunu şu biçimde kullanır: ordinallerin boş olmayan her sınıfının bir en küçük elemanı vardır ve her adın bir düzeyi vardır.
:::

::: solution exr:fpax-ultrafilter
@prop:fpax-bvm-equality gereğince $\sim$ bir denklik bağıntısıdır ve adların yerine denk adlar koyarsak $E$ değişmez. O hâlde $\sim$ eşitliğin rolünü oynayabilir.

Her formül için şunu gösterelim: $\varphi(\sigma)$'nın yapıda doğru olması, ancak ve ancak $\lVert \varphi(\sigma) \rVert \in U$ ise geçerlidir. Atomik formüller için bu, tanımdır. Bir ultrafiltre $v$ ve $\neg v$ elemanlarından yalnız birini içerir ve $v \wedge w$ elemanını ancak ve ancak her ikisini de içeriyorsa içerir. Bu, $\neg$ ve $\wedge$ için adımları verir. $\exists x\, \varphi(x)$ için, $v$ değerinin $U$ içinde olduğunu varsayalım. Maksimum ilkesi gereğince $\lVert \varphi(\tau) \rVert = v \in U$ olan bir $\tau$ adı vardır, bu yüzden önerme yapıda doğrudur. Burada ilkeye ihtiyacımız vardır, çünkü $U$'nun, içerdiği bir supremumun bir elemanını içermesi gerekmez. Tersine, $\lVert \varphi(\tau) \rVert \in U$, $\exists x\, \varphi(x)$ önermesinin değerinin altındadır.

O hâlde ZFC'nin bütün aksiyomları yapıda doğrudur ve Kısım 12.6'daki cebir için CH yapıda yanlıştır. Bu yine bir şemadır.

$E$ bağıntısının iyi temelli olması gerekmez. $(a_n)_{n \in \omega}$, supremumu $1$ olan, sıfırdan farklı ve ikişer ikişer ayrık elemanlar olsun ve $U$ hiçbir $a_n$'yi içermesin. Böyle bir $U$ vardır, çünkü $\neg a_n$'lerin sonlu infimumları $0$ değildir. $j \in \omega$ için $\nu_j = \{(\check{k}, \bigvee_{n > k + j} a_n) : k \in \omega\}$ olsun. $n \ge j$ için, $m = n - j$ olmak üzere $a_n \le \lVert \nu_j = \check{m} \rVert$ olur. O hâlde $n > j$ için $a_n \le \lVert \nu_{j+1} \in \nu_j \rVert$. Bu $a_n$'lerin supremumu $\neg (a_0 \vee \cdots \vee a_j) \in U$'dur. Dolayısıyla bütün $j$ için $\nu_{j+1} \mathrel{E} \nu_j$ olur, bu da sonsuz bir azalan zincirdir.
:::

::: solution exr:fpax-replacement
1. $(F(x_i))_{i : \alpha}$ ağacını alın. İndis tipi $\alpha$'dır, bu yüzden $\mathcal{U}$ üzerinde bir ağaçtır. $u$, $x$'in bir elemanı olsun. O zaman $u$ bir $x_i$'nin kümesidir ve $f(u)$, $F(x_i)$'nin kümesidir. $u$ başka bir $t$ ağacının da kümesiyse $t$ ile $x_i$ küme olarak eşittir, $F(t)$ ile $F(x_i)$ de öyledir. O hâlde yeni ağacın kümesinin elemanları tam olarak $u \in x$ olan $f(u)$'lardır. Hiçbir şey seçilmedi.
2. $i : \alpha$ için $T_i$, $u$ $x_i$'nin kümesi olmak üzere, kümesi $f(u)$ olan bütün ağaçların tipi olsun. $T_i$'lerin hiçbiri boş değildir. Seçim aksiyomu gereğince her $i$ için $T_i$ içinde bir $y_i$ ağacı veren bir fonksiyon vardır. $(y_i)_{i : \alpha}$ ağacının kümesi $x$'in görüntüsüdür.
3. Her $i$ için $T_i$ içinde bir ağaç bulunduğunu yine biliriz. Ama indis tipi $\alpha$ olan bir ağaç, $\alpha$ üzerinde bir *fonksiyondur*. Lean'de “her $i$ için bir $y$ vardır” önermesi böyle bir fonksiyon içermez, çünkü bir önermenin bütün ispatları eşit sayılır. Aczel'in çalışmasındaki [@aczel1978] tip teorisinde “her $i$ için bir $y$ vardır” önermesinin bir ispatı, değerleri bu $y$'ler olan bir fonksiyondur. Orada indis tipleri için seçim bir teoremdir. Werner [@werner1997], modeli için Coq'un tip teorisine seçim aksiyomları ekler.
4. Bir cevap şu aksiyomdur. $\alpha$, $\mathcal{U}$ içinde bir tip olsun ve $T_i$ tipleri boş olmasın. O zaman $\mathcal{U}$ içinde bir $\beta$ tipi, $\beta$'dan $\alpha$'ya örten bir $g$ fonksiyonu ve her $j : \beta$ için $T_{g(j)}$ içinde bir $y_j$ veren bir fonksiyon vardır. O zaman $(y_j)_{j : \beta}$ ağacının kümesi $x$'in görüntüsüdür, çünkü her $i$ bir $g(j)$'dir. Bu aksiyom aynı $T_i$'den birden fazla eleman alabilir. Bu yüzden karar vermek zorunda değildir ve yalnızca topluluğun $\mathcal{U}$ içinde kalmasını ister. Kümeler teorisindeki toplama aksiyomuna yakındır.
:::

::: solution exr:fpax-table
$256^2 = 65\,536$ ikili vardır. $0$, $a$, $b$ ve $1$ değerleri sırasıyla $24\,336$, $15\,600$, $15\,600$ ve $10\,000$ kez ortaya çıkar. `examples/F9/boolean` içindeki testler tabloyu hesaplar. $16$ sınıf vardır.

*Neden.* Bir ad, $1$ değeri farkıyla, $a$ ve $b$ dünyalarındaki kümeleriyle belirlenir. Her dünyada küme, $\{\emptyset, 1\}$ kümesinin dört alt kümesinden biridir. O hâlde $4 \cdot 4 = 16$ sınıf vardır. $a$ dünyasında $\{(\emptyset, v)\}$ adı $v = a, 1$ için $1$, $v = 0, b$ için $\emptyset$'dir. O hâlde bir $N_1 \to \mathbb{B}$ fonksiyonu bu dünyada dört alt kümeyi $16$ durumun $1$, $3$, $3$ ve $9$ tanesinde verir. İki ad bu dünyada $256$ durum ikilisinin $1 + 9 + 9 + 81 = 100$ tanesinde eşittir. İki dünya bağımsızdır. O hâlde $1$ değeri $100 \cdot 100$ kez, $a$ ve $b$'nin her biri $100 \cdot 156$ kez ve $0$ değeri $156 \cdot 156$ kez ortaya çıkar.
:::

::: solution exr:fpax-delta-pairs
*Durum 1.* Bir $x$ noktası sayılamaz çoklukta elemanın içindedir. $D$, bu elemanların ailesi olsun. Her ikisi de $x$'i içeren, iki elemanlı iki farklı kümenin kesişimi $\{x\}$'tir. O hâlde $D$, kökü $\{x\}$ olan bir Δ-sistemidir.

*Durum 2.* Her nokta yalnızca sayılabilir çoklukta elemanın içindedir. Zorn lemması gereğince, ikişer ikişer ayrık elemanlardan oluşan maksimal bir $D$ ailesi alın. $D$ sayılabilir olsaydı, $D$'nin birleşimi sayılabilir olurdu ve yalnızca sayılabilir çoklukta eleman onunla kesişirdi. O zaman bir $A$ elemanı $D$'nin bütün elemanlarından ayrık olurdu ve $D \cup \{A\}$ daha büyük bir aile olurdu. O hâlde $D$ sayılamazdır ve kökü $\emptyset$'dir.

```lean
import Mathlib.Order.Zorn
import Mathlib.Data.Set.Countable
import Mathlib.Data.Set.Pairwise.Lattice

theorem delta_pairs {α : Type*} [DecidableEq α] (F : Set (Finset α)) (hF : ¬ F.Countable)
    (h2 : ∀ A ∈ F, A.card = 2) :
    ∃ R, ∃ D ⊆ F, ¬ D.Countable ∧ ∀ A ∈ D, ∀ B ∈ D, A ≠ B → A ∩ B = R := by
  by_cases h : ∃ x, ¬ {A ∈ F | x ∈ A}.Countable
  · obtain ⟨x, hx⟩ := h
    refine ⟨{x}, {A ∈ F | x ∈ A}, fun A hA => hA.1, hx, fun A hA B hB hAB => ?_⟩
    have hsub : {x} ⊆ A ∩ B := by simp [hA.2, hB.2]
    refine (Finset.eq_of_subset_of_card_le hsub ?_).symm
    by_contra! hc
    have hA2 := h2 A hA.1
    have hB2 := h2 B hB.1
    have e₁ := Finset.eq_of_subset_of_card_le (Finset.inter_subset_left (s₁ := A) (s₂ := B))
      (by simp at hc; omega)
    have e₂ := Finset.eq_of_subset_of_card_le (Finset.inter_subset_right (s₁ := A) (s₂ := B))
      (by simp at hc; omega)
    exact hAB (e₁.symm.trans e₂)
  · have h : ∀ x, {A ∈ F | x ∈ A}.Countable := fun x => not_not.1 fun hx => h ⟨x, hx⟩
    obtain ⟨D, hD⟩ := zorn_subset {D | D ⊆ F ∧ D.PairwiseDisjoint id} fun c hc hch =>
      ⟨⋃₀ c, ⟨Set.sUnion_subset fun s hs => (hc hs).1,
        (Set.pairwiseDisjoint_sUnion hch.directedOn).2 fun s hs => (hc hs).2⟩,
        fun s => Set.subset_sUnion_of_mem⟩
    refine ⟨∅, D, hD.prop.1, fun hDc => ?_, fun A hA B hB hAB =>
      Finset.disjoint_iff_inter_eq_empty.1 (hD.prop.2 hA hB hAB)⟩
    have hU : (⋃ A ∈ D, ⋃ x ∈ A, {B ∈ F | x ∈ B}).Countable :=
      hDc.biUnion fun A _ => A.countable_toSet.biUnion fun x _ => h x
    obtain ⟨A, hA, hAU⟩ := Set.not_subset.1 fun hs => hF (hU.mono hs)
    have disj : ∀ B ∈ D, ∀ x ∈ B, x ∉ A := fun B hB x hxB hxA =>
      hAU (Set.mem_biUnion hB (Set.mem_biUnion hxB ⟨hA, hxA⟩))
    have hAD : A ∈ D := hD.le_of_ge ⟨Set.insert_subset hA hD.prop.1,
      hD.prop.2.insert fun B hB _ => Finset.disjoint_right.2 (disj B hB)⟩
      (Set.subset_insert A D) (Set.mem_insert A D)
    obtain ⟨x, hx⟩ := Finset.card_pos.1 (by rw [h2 A hA]; exact Nat.two_pos)
    exact disj A hAD x hx hx
```
:::
