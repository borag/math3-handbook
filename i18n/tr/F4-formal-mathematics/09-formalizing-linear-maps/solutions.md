---
title: Çözümler
source: content/F4-formal-mathematics/09-formalizing-linear-maps/solutions.md
source_hash: "bfdaeeee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:fla-plan
1. Denetleyici, önermesini ispatlamayan bir ispat bulur. Kitaptan farklı bir tanımı ya da kitaptakinden başka bir şey söyleyen bir önermeyi bulamaz, çünkü kitabın ne demek istediğini bilmez.
2. İki ok: biri @cor:injective-iff-surjective sonucundan @thm:rank-nullity-maps teoremine, öbürü aynı sonuçtan @prop:kernel-injective önermesine.
3. Teorem `V`'nin, çekirdeğin ve görüntünün boyutunu sayar. Çekirdek `V`'nin bir alt uzayıdır ve görüntü `V`'nin görüntüsüdür, bu yüzden `V` sonlu boyutluysa ikisi de sonlu boyutludur. `W` uzayının bir rolü yoktur ve A1'in teoremden sonra belirttiği gibi sonsuz boyutlu olabilir.
:::

::: answer chk:fla-maps
1. `toFun : V → W` fonksiyonu `K`'yi anmaz; yalnızca `map_smul` yasası anar. Aynı grup birkaç cisim üzerinde bir vektör uzayı olabilir. Örneğin `ℂ`, hem `ℂ` hem `ℝ` üzerinde bir vektör uzayıdır. Bir dönüşüm `ℝ` üzerinde doğrusal olup `ℂ` üzerinde doğrusal olmayabilir, karmaşık eşlenik alma böyledir.
2. `map_add` ve `map_smul` alanları ispattır. Aynı önermenin iki ispatı ispat ilgisizliği ile eşittir, bu yüzden `congr` bu eşitlikleri yardımsız kapatır.
3. `σ`, `V`'nin skalerlerinden `W`'nin skalerlerine giden bir halka dönüşümüdür. `V →ₗ[K] W` içinde `RingHom.id K` olur ve `σ m` ifadesi `m`'ye indirgenir.
:::

::: answer chk:fla-kernel-image
1. `LinearMap.ker T`, `{v | T v = 0}` taşıyıcısıyla tanımlanır; bu `kernel T` ile aynı kümedir, bu yüzden iki yapı hesaplamayla eşittir. `LinearMap.range T`, `⊤`'nin `T` altındaki görüntüsü olarak kurulur ve taşıyıcısı `{w | ∃ v, v ∈ ⊤ ∧ T v = w}` kümesidir. `image T` ile aynı üyelere sahiptir ama farklı bir terimdir, bu yüzden ispat üyeleri karşılaştırır.
2. `![1, 0, 0]` vektörü. $x + y = 1$ olan her $(x, y, z)$ vektörü olur, örneğin `![0, 1, 7]`.
3. Mathlib'in `map_sub` lemması. Kısım 9.2'deki `LinMap.map_sub` lemmasının yerini alır.
:::

::: answer chk:fla-matrices
1. `![3, 7]` yazdırır. `![1, 1]` vektörü $\mathbf{e}_0 + \mathbf{e}_1$'dir ve bir birim vektörle çarpım bir sütundur, bu yüzden sonuç $(1, 3)$ ve $(2, 4)$ sütunlarının toplamıdır.
2. Düz bir `rw [hx]`, hedefteki her `x`'i değiştirir, sağ taraftaki `matrixOf T *ᵥ x` içindeki `x`'i de. O zaman sağ taraf da uzun bir toplam olur ve son `simp`, `matrixOf T *ᵥ x` ifadesinin koordinatlarını görmez. `conv_lhs`, yeniden yazmayı sol tarafla sınırlar.
3. `matrix_of_map` teoreminin teklik kısmı. İddiayı dönüşümün vektörler üzerindeki değerlerine indirger ve gerisini `Matrix.mulVec_mulVec` yapar.
:::

::: answer chk:fla-dimension
1. Sonuç `0`'dır. `ℕ → ℝ` uzayı sonsuz boyutludur ve `finrank` böyle bir uzay için `0` değerini verir; bu değerin bir anlamı yoktur.
2. $\mathbf{0}$'dan geçen ve $x + y = 0$ düzleminde yatmayan her doğru, örneğin $(0, 1, 0)$ noktasından ya da $(1, 1, 1)$ noktasından geçen doğru.
3. Her cisim bir bölme halkasıdır. Mathlib'de bir `Field K`'den `DivisionRing K` veren bir tip sınıfı örneği vardır ve bir lemma bölme halkası istediğinde tip sınıfı örneği araması onu bulur.
:::

::: answer chk:fla-rank-nullity
1. `hspan : C.map T = LinearMap.range T` adımı.
2. Alt uzaylardaki `≤` sıralaması kapsamadır, bu yüzden hedef `∀ w, w ∈ LinearMap.range T → w ∈ C.map T` biçimine açılır. `rintro` taktiği `w`'yi ve `∃ v, T v = w` ispatını getirir; `⟨v, rfl⟩` örüntüsü ispatı parçalar ve `w`'yi `T v` ile değiştirir.
3. `hdim` ve `hCdim` eşitliklerini bilir; bunlarda `finrank K C` bir bilinmeyen sayı daha olur. Hedef, iki eşitlikten doğrusal aritmetikle çıkar ve bunu `omega` yapar.
:::

::: answer chk:fla-corollaries
1. `V ≃ₗ[K] W` tipi veridir: terimleri doğrusal denkliklerdir. Bir önerme `Prop` tipinde olmalıdır ve `Nonempty (V ≃ₗ[K] W)`, tipin bir terimi olduğunu söyleyen önermedir.
2. `Module.finBasis K W`, `Fin (finrank K W)` ile indekslenir ve `Module.Basis.constr`, `W`'nin vektörlerinin `V`'nin tabanıyla aynı tiple, yani `Fin (finrank K V)` ile indekslenmesini ister. Bu iki tip yalnızca `hd` hipoteziyle eşittir, hesaplamayla değil; bu yüzden ispat Mathlib'den doğru indeks tipine sahip bir `W` tabanı ister.
3. Kısım 9.3'ün parçası, A1'in yaklaşık 1300 sözcüğüne karşılık 67 satırla. Mathlib'in hazır verdiğini elle kurar: çekirdeği ve görüntüyü küme olarak, bunların alt uzay olduğunun ispatını ve aynı kümeleri yeniden, Mathlib'in alt uzayları olarak. A1 bu tanımlar ve ispat için yalnızca birkaç satıra ihtiyaç duyar.
:::

## Çözümler

::: solution exr:fla-state-five
Bütün çözümlerin Lean kodu tek bir dosya oluşturur. Ortak değişkenlerle, Kısım 9.2'deki `LinMap` tanımıyla ve onun zorlamasıyla başlar.

```lean
open Module Matrix

variable {K V W U : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W] [AddCommGroup U] [Module K U]

namespace F4.Sol

structure LinMap (K V W : Type*) [Field K] [AddCommGroup V] [Module K V]
    [AddCommGroup W] [Module K W] where
  toFun : V → W
  map_add : ∀ u v, toFun (u + v) = toFun u + toFun v
  map_smul : ∀ (c : K) (v : V), toFun (c • v) = c • toFun v

instance : CoeFun (LinMap K V W) (fun _ => V → W) := ⟨LinMap.toFun⟩
```

Her önerme `Prop` tipinde bir tanımdır. Lean tiplerini ve adlarını kontrol eder ve `#check` bunun bir önerme olduğunu gösterir.

```lean
section
variable (K V W)

def FibersStatement : Prop :=
  ∀ (T : V →ₗ[K] W) (v₀ v : V) (w : W), T v₀ = w → (T v = w ↔ v - v₀ ∈ LinearMap.ker T)

def DimensionBoundStatement : Prop :=
  FiniteDimensional K V → FiniteDimensional K W →
    ∀ T : V →ₗ[K] W, Function.Injective T → finrank K V ≤ finrank K W

def MapFromBasisStatement : Prop :=
  ∀ (n : ℕ) (b : Module.Basis (Fin n) K V) (w : Fin n → W),
    ∃! T : V →ₗ[K] W, ∀ i, T (b i) = w i

def InverseLinearStatement : Prop :=
  ∀ T : V →ₗ[K] W, Function.Bijective T →
    ∃ S : W →ₗ[K] V, (∀ w, T (S w) = w) ∧ ∀ v, S (T v) = v

def SimilarTraceStatement : Prop :=
  ∀ (n : ℕ) (A P : Matrix (Fin n) (Fin n) K), IsUnit P → (P⁻¹ * A * P).trace = A.trace

end

#check FibersStatement
```

```text
F4.Sol.FibersStatement.{u_1, u_2, u_3} (K : Type u_1) (V : Type u_2) (W : Type u_3) [Field K] [AddCommGroup V]
  [Module K V] [AddCommGroup W] [Module K W] : Prop
```

(b) şıkkında sonlu boyutluluk hipotezleri bir koşullu önermenin öncülleri olarak görünür, çünkü `Prop` tipinde bir tanım `:=` işaretinden sonra tip sınıfı örneği argümanı alamaz. Başka bir yol, onları `variable` satırına koymaktır.
:::

::: solution exr:fla-read-statement
@cor:injective-iff-surjective önermesinin ikinci yarısını, yani operatör durumunu biçimselleştirmeye çalışır. `[FiniteDimensional K V]` hipotezi eksiktir. Bütün dizilerin `ℕ → K` uzayında `fun f n => if n = 0 then 0 else f (n - 1)` sağa kaydırması doğrusaldır ve bire birdir. Örten değildir, çünkü her değerin `n = 0` noktasındaki elemanı `0`'dır. A1 bu örneği sonuçtan sonra verir.
:::

::: solution exr:fla-eval-matrix
```lean
#eval !![1, 2; 3, 4] *ᵥ ![2, -1]
#eval (!![1, 2; 3, 4] * !![0, 1; 1, 0] : Matrix (Fin 2) (Fin 2) ℚ)
#eval (Matrix.mulVecLin !![1, 2; 3, 4] : (Fin 2 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)) ![2, 5]
```

```text
![0, 2]
!![2, 1; 4, 3]
![12, 26]
```

İlki, birinci sütunun $2$ katından ikinci sütunun çıkarılmasıdır. İki koordinatın yerini değiştiren matrisle çarpım iki sütunun yerini değiştirir. Sonuncusu $2 (1, 3) + 5 (2, 4)$'tür.
:::

::: solution exr:fla-ker-member
```lean
example : ![2, 1, -1] ∈ LinearMap.ker (Matrix.mulVecLin !![(1 : ℚ), -1, 1; 0, 1, 1]) := by
  rw [LinearMap.mem_ker]
  ext i
  fin_cases i <;> norm_num

example : ![1, 0] ∈ LinearMap.range (Matrix.mulVecLin !![(1 : ℚ), -1, 1; 0, 1, 1]) :=
  ⟨![1, 0, 0], by
    ext i
    fin_cases i <;> simp⟩
```

`![1, 0]` vektörü birinci sütundur, bu yüzden `![1, 0, 0]` ona gönderilir.
:::

::: solution exr:fla-linear-map-rules
```lean
theorem LinMap.map_zero (T : LinMap K V W) : T 0 = 0 := by
  have h := T.map_smul 0 0
  rwa [zero_smul, zero_smul] at h

theorem LinMap.map_finsum (T : LinMap K V W) {ι : Type*} (s : Finset ι) (f : ι → V) :
    T (∑ i ∈ s, f i) = ∑ i ∈ s, T (f i) := by
  classical
  induction s using Finset.induction_on with
  | empty => simpa using T.map_zero
  | insert a s ha ih => rw [Finset.sum_insert ha, Finset.sum_insert ha, T.map_add, ih]

theorem LinMap.map_combination (T : LinMap K V W) {n : ℕ} (c : Fin n → K) (v : Fin n → V) :
    T (∑ i, c i • v i) = ∑ i, c i • T (v i) := by
  rw [T.map_finsum]
  simp only [T.map_smul]
```

Finset üzerindeki tümevarımın iki durumu vardır. Boş finset için iki taraf `T 0` ve `0`'dır. `a ∉ s` olan `insert a s` için iki toplam da `a`'daki terimi ayırır ve gerisini `map_add` ile tümevarım hipotezi yapar.
:::

::: solution exr:fla-projection-kernel
```lean
def proj : LinMap K (K × K) (K × K) where
  toFun p := (p.1, 0)
  map_add p q := by simp
  map_smul c p := by simp

example : {p | proj (K := K) p = 0} = {p | p.1 = 0} := by
  ext p
  show (p.1, (0 : K)) = 0 ↔ p.1 = 0
  simp [Prod.ext_iff]

example : {w | ∃ p, proj (K := K) p = w} = {p | p.2 = 0} := by
  ext w
  constructor
  · rintro ⟨p, rfl⟩
    exact rfl
  · intro hw
    have hw' : w.2 = 0 := hw
    exact ⟨w, Prod.ext rfl hw'.symm⟩
```

`(K := K)` argümanı cismi adlandırır; Lean onu kümeden kendi başına bulamaz.
:::

::: solution exr:fla-rotation
```lean
def ofMatrix {m n : ℕ} (A : Matrix (Fin m) (Fin n) K) : LinMap K (Fin n → K) (Fin m → K) where
  toFun x := A *ᵥ x
  map_add x y := Matrix.mulVec_add A x y
  map_smul c x := Matrix.mulVec_smul A c x

noncomputable def rot (θ : ℝ) : LinMap ℝ (Fin 2 → ℝ) (Fin 2 → ℝ) :=
  ofMatrix !![Real.cos θ, -Real.sin θ; Real.sin θ, Real.cos θ]

example (θ : ℝ) : rot θ ![1, 0] = ![Real.cos θ, Real.sin θ] := by
  ext i
  fin_cases i <;> simp [rot, ofMatrix]

example (θ φ : ℝ) (x : Fin 2 → ℝ) : rot θ (rot φ x) = rot (θ + φ) x := by
  ext i
  fin_cases i <;> simp [rot, ofMatrix, Real.cos_add, Real.sin_add] <;> ring
```

Toplam formülleriyle `simp` çalıştıktan sonra her koordinat, $\cos\theta$, $\sin\theta$, $\cos\varphi$, $\sin\varphi$ ve $\mathbf{x}$'in koordinatlarından oluşan polinomların bir eşitliğidir ve `ring` onu ispatlar.
:::

::: solution exr:fla-zero-map
```lean
def zeroMap : LinMap K V W where
  toFun _ := 0
  map_add _ _ := by simp
  map_smul _ _ := by simp

example : {v | (zeroMap : LinMap K V W) v = 0} = Set.univ := by
  ext v
  simp only [Set.mem_univ, iff_true]
  exact rfl

example : {w | ∃ v, (zeroMap : LinMap K V W) v = w} = {0} := by
  ext w
  simp only [Set.mem_singleton_iff]
  constructor
  · rintro ⟨v, rfl⟩
    exact rfl
  · rintro rfl
    exact ⟨0, rfl⟩
```

@ex:kernel-image örneğinin 4. maddesi iki olguyu da söyler. Görüntü $\{\mathbf{0}\}$ alt uzayıdır, bu yüzden rank $0$'dır; çekirdek $V$'nin tamamıdır, bu yüzden sıfırlık $\dim V$'dir. Rank-sıfırlık teoremi $\dim V = \dim V + 0$ olur.
:::

::: solution exr:fla-equiv-id
```lean
def LinMap.id : LinMap K V V where
  toFun v := v
  map_add _ _ := rfl
  map_smul _ _ := rfl

def LinMap.comp (S : LinMap K W U) (T : LinMap K V W) : LinMap K V U where
  toFun v := S (T v)
  map_add u v := by rw [T.map_add, S.map_add]
  map_smul c v := by rw [T.map_smul, S.map_smul]

def LinMap.toLinearMap (T : LinMap K V W) : V →ₗ[K] W where
  toFun := T
  map_add' := T.map_add
  map_smul' := T.map_smul

def LinMap.ofLinearMap (T : V →ₗ[K] W) : LinMap K V W where
  toFun := T
  map_add := T.map_add
  map_smul := T.map_smul

example : (LinMap.id : LinMap K V V).toLinearMap = LinearMap.id := rfl

example (S : W →ₗ[K] U) (T : V →ₗ[K] W) :
    LinMap.ofLinearMap (S ∘ₗ T) = (LinMap.ofLinearMap S).comp (LinMap.ofLinearMap T) := rfl
```

İki taraf da aynı fonksiyondan, yani `fun v => v` ya da `fun v => S (T v)` fonksiyonundan, ve ispatlardan kurulmuş yapılardır. Fonksiyonlar tanımları açarak eşit çıkar; ispatlar ise ispat çekirdeğinin tanımsal eşitlik denetiminde kullandığı ispat ilgisizliği ile eşit çıkar.
:::

::: solution exr:fla-dimension-bounds
```lean
theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega

theorem le_of_injective [FiniteDimensional K V] [FiniteDimensional K W] (T : V →ₗ[K] W)
    (h : Function.Injective T) : finrank K V ≤ finrank K W := by
  have h1 := rank_nullity T
  have h2 := Submodule.finrank_le (LinearMap.range T)
  rw [LinearMap.ker_eq_bot.mpr h, finrank_bot] at h1
  omega

theorem le_of_surjective [FiniteDimensional K V] (T : V →ₗ[K] W)
    (h : Function.Surjective T) : finrank K W ≤ finrank K V := by
  have h1 := rank_nullity T
  rw [LinearMap.range_eq_top.mpr h, finrank_top] at h1
  omega
```

Bire bir bir dönüşümde çekirdek `⊥`'dır ve boyutu $0$'dır, bu yüzden $\dim V = \dim \operatorname{im} T \le \dim W$ olur. Örten bir dönüşümde görüntü `⊤`'dır ve boyutu $\dim W$'dir, bu yüzden $\dim V = \dim \ker T + \dim W$ olur. İkinci yarı `W`'nin sonlu boyutlu olmasını gerektirmez: eşitlikten çıkar.
:::

::: solution exr:fla-map-from-basis
```lean
theorem map_from_basis {n : ℕ} (b : Module.Basis (Fin n) K V) (w : Fin n → W) :
    ∃! T : V →ₗ[K] W, ∀ i, T (b i) = w i := by
  refine ⟨b.constr K w, fun i => b.constr_basis K w i, ?_⟩
  intro S hS
  apply b.ext
  intro i
  rw [hS, b.constr_basis]
```

`b.constr K w`, A1'in dönüşümüdür: $\sum c_i \mathbf{b}_i$ vektörünü $\sum c_i \mathbf{w}_i$ vektörüne gönderir. Teklik için `Module.Basis.ext`, bir tabanda aynı değerleri alan iki doğrusal dönüşümün eşit olduğunu söyler.
:::

::: solution exr:fla-matrix-rank-nullity
`#print Matrix.rank`, `A.rank` değerinin `finrank R ↥A.mulVecLin.range`, yani sütun uzayının boyutu olduğunu gösterir.

```lean
theorem matrix_rank_nullity {m n : ℕ} (A : Matrix (Fin m) (Fin n) K) :
    A.rank + finrank K (LinearMap.ker A.mulVecLin) = n := by
  rw [Matrix.rank, LinearMap.finrank_range_add_finrank_ker, Module.finrank_fin_fun]
```

Bu, A1, Bölüm 2'nin $n$ bilinmeyenli bir $A\mathbf{x} = \mathbf{0}$ sistemi için yaptığı sayımdır. Rank ile serbest değişken sayısının toplamı $n$'dir ve serbest değişkenler sıfır uzayının bir tabanını verir.
:::

::: solution exr:fla-nonzero-kernel
```lean
theorem exists_ne_zero_of_lt [FiniteDimensional K V] [FiniteDimensional K W]
    (T : V →ₗ[K] W) (h : finrank K W < finrank K V) : ∃ v, v ≠ 0 ∧ T v = 0 := by
  have h1 := rank_nullity T
  have h2 := Submodule.finrank_le (LinearMap.range T)
  have h3 : LinearMap.ker T ≠ ⊥ := by
    intro hk
    rw [hk, finrank_bot] at h1
    omega
  obtain ⟨v, hv, hne⟩ := Submodule.exists_mem_ne_zero_of_ne_bot h3
  exact ⟨v, hne, hv⟩
```

$m$ satırlı ve $n > m$ sütunlu bir matris için `Kⁿ`'den `Kᵐ`'ye giden `T = A.mulVecLin` dönüşümünü alın. O zaman $A\mathbf{x} = \mathbf{0}$ sisteminin $\mathbf{x} \neq \mathbf{0}$ olan bir çözümü vardır.
:::

::: solution exr:fla-inverse-linear
```lean
noncomputable def LinMap.inverse (T : LinMap K V W) (h : Function.Bijective T) :
    LinMap K W V where
  toFun := Function.surjInv h.2
  map_add u w := by
    apply h.1
    rw [T.map_add]
    simp only [Function.surjInv_eq h.2]
  map_smul c w := by
    apply h.1
    rw [T.map_smul]
    simp only [Function.surjInv_eq h.2]
```

`Function.surjInv h.2`, her `w` için `T`'nin `w`'ye gönderdiği bir vektörü seçim aksiyomuyla seçer, bu yüzden tanım `noncomputable` işaretlidir. `V`'deki vektörlerin bir eşitliğini ispatlamak için `apply h.1`, aynı eşitliği `T` uygulandıktan sonra ister. Orada iki taraf da `map_add` ve seçilen vektörlerin `Function.surjInv_eq` özelliği ile `u + w` olur. Bu, A1'in ispatıdır.
:::

::: solution exr:fla-change-of-basis
```lean
theorem change_of_basis {n : ℕ} (b b' : Module.Basis (Fin n) K V) (T : V →ₗ[K] V) :
    LinearMap.toMatrix b' b' T =
      (b.toMatrix b')⁻¹ * LinearMap.toMatrix b b T * b.toMatrix b' := by
  have hinv : (b.toMatrix b')⁻¹ = b'.toMatrix b :=
    Matrix.inv_eq_left_inv (b'.toMatrix_mul_toMatrix_flip b)
  rw [hinv, basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix]
```

`b.toMatrix b'` matrisinin `j`. sütunu, `b' j` vektörünün `b` içindeki koordinatlarıdır; bu, A1'in $P$ matrisidir. Tersi, ters yöndeki `b'.toMatrix b` matrisidir, çünkü ikisinin çarpımı `Module.Basis.toMatrix_mul_toMatrix_flip` ile birim matristir. `basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix` lemması, her birinin iki tabanı olan iki uzay arasındaki bir dönüşüm için taban değişimidir; bizim durumumuz dört tabanın da `V` içinde olduğu durumdur. `rw?` araması ya da `LinearMap.toMatrix, Module.Basis.toMatrix` ile Loogle bunu bulur.
:::

::: solution exr:fla-section-six
A1'de bir izomorfizma, eşleme olan bir doğrusal dönüşümdür. Lean'de bunu bir yüklem olarak yazarız ve ters, dönüşümü tersiyle paketleyen `LinearEquiv.ofBijective` ile gelir.

```lean
def IsIsomorphism (T : V →ₗ[K] W) : Prop := Function.Bijective T

noncomputable def inverseOf (T : V →ₗ[K] W) (h : IsIsomorphism T) : W →ₗ[K] V :=
  (LinearEquiv.ofBijective T h).symm.toLinearMap

example (T : V →ₗ[K] W) (h : IsIsomorphism T) (w : W) : T (inverseOf T h w) = w :=
  (LinearEquiv.ofBijective T h).apply_symm_apply w

theorem isomorphic_iff_finrank [FiniteDimensional K V] [FiniteDimensional K W] :
    Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W :=
  FiniteDimensional.nonempty_linearEquiv_iff_finrank_eq

theorem invertible_matrix {n : ℕ} (A : Matrix (Fin n) (Fin n) K) :
    (Function.Injective A.mulVecLin ↔ Function.Surjective A.mulVecLin) ∧
      (Function.Injective A.mulVec ↔ IsUnit A) ∧ (IsUnit A ↔ IsUnit A.det) :=
  ⟨LinearMap.injective_iff_surjective_of_finrank_eq_finrank rfl,
    Matrix.mulVec_injective_iff_isUnit, Matrix.isUnit_iff_isUnit_det A⟩

end F4.Sol
```

Kısım 9.7, @thm:isomorphic-iff-dimension teoremini elle ispatlar. Mathlib onu, güçlü rank koşulunu sağlayan halkalar üzerinde sonlu rankli serbest modüller için `FiniteDimensional.nonempty_linearEquiv_iff_finrank_eq` olarak hazır verir. @thm:invertible-matrix teoreminin bire bir ve örten dönüşümlerle ilgili kısmı, bölme halkaları için `LinearMap.injective_iff_surjective_of_finrank_eq_finrank` lemmasıdır ve `rfl` ispatı eşit boyutları verir, çünkü iki taraf da `finrank K (Fin n → K)` ifadesidir. Mathlib bir matrisin tersinirliğini `IsUnit A` olarak yazar. A1 teoreminin öbür önermeleri `Matrix.mulVec_injective_iff_isUnit` ve `Matrix.isUnit_iff_isUnit_det` ile gelir; determinant ise A1'de ancak Bölüm 7'de gelir. Mathlib bu olguların çoğunu yalnızca cisimler için değil değişmeli halkalar için de yazar ve `Fin n` yerine herhangi bir sonlu indeks tipi kullanır.
:::
