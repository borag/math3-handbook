---
title: Çekirdek ve görüntü
source: content/F4-formal-mathematics/09-formalizing-linear-maps/03-fla-kernel-image.md
source_hash: "eddb55a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, $T$'nin çekirdeğini $T$'nin $\mathbf{0}$'a gönderdiği vektörlerin kümesi, görüntüsünü de $T$'nin aldığı değerlerin kümesi olarak tanımlar (@def:kernel ve @def:image). Sonra ikisinin de alt uzay olduğunu ve $T$'nin ancak ve ancak çekirdeği $\{\mathbf{0}\}$ ise birebir olduğunu ispatlar. Bu kısım aynısını Lean'de yapar ve sonucu Mathlib'in `LinearMap.ker` ve `LinearMap.range` tanımlarıyla karşılaştırır.

## Küme olarak çekirdek ve görüntü

A1'i izleriz ve önce çekirdeği ve görüntüyü küme olarak tanımlarız. Bölüm 8 bir kümenin bir yüklem olduğunu gösterdi ve `{v | ...}` gösterimi onu kurar.

::: definition def:fla-kernel (Çekirdek, biçimsel) {lean="none: the definition kernel of this chapter, below"}
`T : V →ₗ[K] W` için `kernel T : Set V` kümesi `{v | T v = 0}` kümesidir. @def:kernel tanımını biçimselleştirir.
:::

::: definition def:fla-image (Görüntü, biçimsel) {lean="none: the definition image of this chapter, below"}
`T : V →ₗ[K] W` için `image T : Set W` kümesi `{w | ∃ v, T v = w}` kümesidir. @def:image tanımını biçimselleştirir.
:::

```lean
variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

def kernel (T : V →ₗ[K] W) : Set V := {v | T v = 0}

def image (T : V →ₗ[K] W) : Set W := {w | ∃ v, T v = w}
```

## İkisi de alt uzaydır

A1, bir kümenin alt uzay olduğunu alt uzay testiyle gösterir, @thm:subspace-test: küme $\mathbf{0}$'ı içerir, toplama ve skalerle çarpma altında kapalıdır. Bu üç koşulu tek bir `IsSubspace K S` yükleminde yazarız ve @prop:kernel-image-subspaces önermesini onunla ifade ederiz.

::: theorem thm:fla-kernel-image-subspaces (Çekirdek ve görüntü alt uzaydır, biçimsel) {lean="none: the theorem kernel_image_subspaces of this chapter, below"}
Her `T : V →ₗ[K] W` için hem `IsSubspace K (kernel T)` hem de `IsSubspace K (image T)` geçerlidir. @prop:kernel-image-subspaces önermesini biçimselleştirir.
:::

```lean
variable (K) in
def IsSubspace {X : Type*} [AddCommGroup X] [Module K X] (S : Set X) : Prop :=
  (0 : X) ∈ S ∧ (∀ u v, u ∈ S → v ∈ S → u + v ∈ S) ∧ ∀ (c : K) v, v ∈ S → c • v ∈ S

theorem kernel_image_subspaces (T : V →ₗ[K] W) :
    IsSubspace K (kernel T) ∧ IsSubspace K (image T) := by
  refine ⟨⟨map_zero T, ?_, ?_⟩, ⟨⟨0, map_zero T⟩, ?_, ?_⟩⟩
  · intro u v hu hv
    have hu' : T u = 0 := hu
    have hv' : T v = 0 := hv
    show T (u + v) = 0
    rw [map_add, hu', hv', add_zero]
  · intro c v hv
    have hv' : T v = 0 := hv
    show T (c • v) = 0
    rw [map_smul, hv', smul_zero]
  · rintro _ _ ⟨u, rfl⟩ ⟨v, rfl⟩
    exact ⟨u + v, map_add T u v⟩
  · rintro c _ ⟨v, rfl⟩
    exact ⟨c • v, map_smul T c v⟩
```

İspat, A1'in dört durumunu içerir: toplam ve katlar, çekirdekte ve görüntüde. Çekirdek için `have hu' : T u = 0 := hu` satırları üyeliği hesaplayarak açar ve `show` taktiği aynısını hedef için yapar. Görüntü için Kısım 8.2'deki `⟨u, rfl⟩` kalıbı, `∃ u, T u = w` biçimindeki bir üyeliği parçalar ve `w` yerine `T u` koyar.

## Kümeden alt uzaya

`IsSubspace` yüklemi bize aittir. Mathlib'de `V`'nin bir alt uzayı, `Submodule K V` yapısının bir terimidir: bir `carrier` kümesi ve üç kapanış ispatı. Teoremimiz tam olarak bu ispatları verir, böylece çekirdek bir `Submodule` olur.

```lean
def kerSub (T : V →ₗ[K] W) : Submodule K V where
  carrier := kernel T
  zero_mem' := (kernel_image_subspaces T).1.1
  add_mem' := (kernel_image_subspaces T).1.2.1 _ _
  smul_mem' := (kernel_image_subspaces T).1.2.2

def rangeSub (T : V →ₗ[K] W) : Submodule K W where
  carrier := image T
  zero_mem' := (kernel_image_subspaces T).2.1
  add_mem' := (kernel_image_subspaces T).2.2.1 _ _
  smul_mem' := (kernel_image_subspaces T).2.2.2

example (T : V →ₗ[K] W) : kerSub T = LinearMap.ker T := rfl

example (T : V →ₗ[K] W) : rangeSub T = LinearMap.range T := by
  ext w
  rfl
```

İlk `example`, çekirdeğimizin Mathlib'in çekirdeği olduğunu hesaplayarak söyler. İki alt uzay, taşıyıcı kümeleri eşitse eşittir ve iki taşıyıcı da `{v | T v = 0}` kümesine açılır. İkincisi önce `ext` ister, çünkü Mathlib `LinearMap.range T` terimini bütün uzay `⊤`'nin `T` altındaki görüntüsü olarak kurar. Bu, aynı üyelere sahip farklı bir terimdir. Bundan sonra dosya, Mathlib'de birçok lemması olan `LinearMap.ker T` ve `LinearMap.range T` terimlerini kullanır.

## Bir örnek

@fig:fla-kernel-image içindeki resim, $T(x, y, z) = (x + y,\, 2x + 2y)$ ile verilen $T \colon \mathbb{R}^3 \to \mathbb{R}^2$ dönüşümünü gösterir. Çekirdeği $x + y = 0$ düzlemidir, görüntüsü ise $(1, 2)$ noktasından geçen doğrudur. Lean her ikisinin de elemanlarını kontrol edebilir. Kısım 9.4'ün açıkladığı gibi, dönüşüm bir matrisle bir vektörün çarpımıdır ve `fin_cases` vektörlerin eşitliğini koordinat koordinat kontrol eder.

::: figure fig:fla-kernel-image {fig=f4-fla-kernel-image width=1.0}
$T(x, y, z) = (x + y, 2x + 2y)$ dönüşümü. Solda: $\mathbb{R}^3$ içinde $x + y = 0$ düzlemi `LinearMap.ker T` kümesidir ve $(1, -1, 5)$ vektörü onun içindedir. Sağda: $\mathbb{R}^2$ içinde $(1, 2)$ noktasından geçen doğru `LinearMap.range T` kümesidir. Soldaki $(1, 0, 0)$ noktası sağdaki $(1, 2)$ noktasına gider. Bütün düzlem orijine gider.
:::

```lean
noncomputable def T3 : (Fin 3 → ℝ) →ₗ[ℝ] (Fin 2 → ℝ) :=
  Matrix.mulVecLin !![1, 1, 0; 2, 2, 0]

example : ![1, -1, 5] ∈ LinearMap.ker T3 := by
  rw [LinearMap.mem_ker]
  ext i
  fin_cases i <;> simp [T3]

example : ![1, 2] ∈ LinearMap.range T3 := ⟨![1, 0, 0], by
  ext i
  fin_cases i <;> simp [T3]⟩
```

Tanım `noncomputable` işaretlidir, çünkü Mathlib'in gerçek sayıları hesaplanamaz. İspatlar hesaplamaya ihtiyaç duymaz: `simp` her koordinatı yeniden yazarak değerlendirir.

## Birebir dönüşümler

Bu kısmın son teoremi @prop:kernel-injective önermesidir. Lean'de `{0}`, tek elemanı `0` olan kümedir.

::: theorem thm:fla-kernel-injective (Ancak ve ancak çekirdek sıfır ise birebir, biçimsel) {lean="none: the theorem kernel_injective of this chapter, below"}
Her `T : V →ₗ[K] W` için `Function.Injective T ↔ kernel T = {0}` geçerlidir. @prop:kernel-injective önermesini biçimselleştirir.
:::

```lean
theorem kernel_injective (T : V →ₗ[K] W) :
    Function.Injective T ↔ kernel T = {0} := by
  constructor
  · intro h
    ext v
    constructor
    · intro hv
      have hv' : T v = T 0 := by rw [map_zero]; exact hv
      exact h hv'
    · intro hv
      rw [Set.mem_singleton_iff] at hv
      rw [hv]
      exact map_zero T
  · intro h u v huv
    have hk : u - v ∈ kernel T := by
      show T (u - v) = 0
      rw [map_sub, huv, sub_self]
    rw [h, Set.mem_singleton_iff] at hk
    exact sub_eq_zero.mp hk

end F4
```

İspat A1'i satır satır izler. $T$ birebir ise ve $T\mathbf{v} = \mathbf{0} = T\mathbf{0}$ ise $\mathbf{v} = \mathbf{0}$ olur. Tersine, $T\mathbf{u} = T\mathbf{v}$ ise $\mathbf{u} - \mathbf{v}$ çekirdekte yer alır, dolayısıyla $\mathbf{0}$'dır. Mathlib aynı teoremi `LinearMap.ker_eq_bot : LinearMap.ker f = ⊥ ↔ Function.Injective f` biçiminde içerir. Orada $\{\mathbf{0}\}$ alt uzayı `⊥` ile gösterilir; bu, alt uzaylar kafesinin en küçük elemanıdır.

::: check chk:fla-kernel-image
1. `rangeSub T = LinearMap.range T` neden `ext` ister, `kerSub T = LinearMap.ker T` ise neden `rfl` ile biter?
2. İkinci `example` içinde `![1, 2]` vektörünün görüntüde olduğunu göstermek için Lean `ℝ³` içinden hangi vektöre ihtiyaç duyar? İşe yarayan başka bir vektör verin.
3. `kernel_injective` içinde `T (u - v)` ifadesini `T u - T v` ifadesine çeviren Mathlib lemması hangisidir? Kısım 9.2'deki hangi lemmanın yerini alır?
:::
