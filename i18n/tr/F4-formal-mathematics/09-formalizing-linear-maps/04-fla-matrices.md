---
title: Matrisler ve dönüşümler
source: content/F4-formal-mathematics/09-formalizing-linear-maps/04-fla-matrices.md
source_hash: "5ee60b4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, @thm:matrix-of-map içinde her $T \colon K^n \to K^m$ doğrusal dönüşümünün tek bir $m \times n$ $A$ matrisiyle çarpma olduğunu ispatlar: bu matrisin $j$. sütunu $T\mathbf{e}_j$'dir. Bu kısım teoremi Lean'de ifade edip ispatlar, sonra bir bileşkenin matrisinin matrislerin çarpımı olduğunu ispatlar.

## Mathlib'de matrisler

Mathlib'de bir matris, iki indisin fonksiyonudur.

```lean
#print Matrix
```

```text
def Matrix.{u, u', v} : Type u → Type u' → Type v → Type (max u u' v) :=
fun m n α => m → n → α
```

Yani `Matrix (Fin m) (Fin n) K`, `Fin m → Fin n → K` tipidir ve `A i j`, `i` satırı ile `j` sütunundaki elemandır. İndisler 0'dan başlar. `Kⁿ` içindeki bir vektör, `Fin n → K` fonksiyonudur. Bir matrisle bir vektörün çarpımı `A *ᵥ x` ile yazılır ve onun `i` elemanı, `A i j * x j` terimlerinin `j` üzerinden toplamıdır. `!![1, 2; 3, 4]` gösterimi bir matrisi satır satır yazar, `![1, 0]` ise bir vektör yazar.

```lean
open Matrix

#eval !![1, 2; 3, 4] *ᵥ ![1, 0]
#eval !![1, 2; 3, 4] *ᵥ ![0, 1]
```

```text
![1, 3]
![2, 4]
```

İki sonuç, matrisin sütunlarıdır. Bu kısmın bütün fikri budur: bir matrisle $\mathbf{e}_j$ birim vektörünün çarpımı, $j$. sütundur. Lean'de $\mathbf{e}_j$ birim vektörü `Pi.single j 1` ile yazılır: `j` noktasında `1`, başka yerlerde `0` olan fonksiyon.

$\mathbf{x} \mapsto A\mathbf{x}$ dönüşümü doğrusaldır ve Mathlib onu ispatlarıyla birlikte `Matrix.mulVecLin A : (Fin n → K) →ₗ[K] (Fin m → K)` olarak paketler. Değerleri, hesaplama gereğince, çarpımlardır:

```lean
example (A : Matrix (Fin 2) (Fin 3) ℚ) (x : Fin 3 → ℚ) : A.mulVecLin x = A *ᵥ x := rfl
```

## Bir dönüşümün matrisi

Doğrusal bir dönüşümün matrisini, A1'in yaptığı gibi, eleman eleman tanımlarız: `(i, j)` elemanı, $T\mathbf{e}_j$'nin `i` koordinatıdır.

```lean
open Matrix

variable {K : Type*} [Field K] {m n p : ℕ}

namespace F4

def matrixOf (T : (Fin n → K) →ₗ[K] (Fin m → K)) : Matrix (Fin m) (Fin n) K :=
  fun i j => T (Pi.single j 1) i
```

::: theorem thm:fla-matrix-of-map (Bir dönüşümün matrisi, biçimsel) {lean="none: the theorem matrix_of_map of this chapter, below"}
Her `T : (Fin n → K) →ₗ[K] (Fin m → K)` için şunlar geçerlidir: her `x` için `T x = matrixOf T *ᵥ x` olur ve her `x` için `T x = A *ᵥ x` olan her `A` matrisi `matrixOf T` matrisine eşittir. @thm:matrix-of-map teoremini biçimselleştirir.
:::

```lean
theorem matrix_of_map (T : (Fin n → K) →ₗ[K] (Fin m → K)) :
    (∀ x, T x = matrixOf T *ᵥ x) ∧
      ∀ A : Matrix (Fin m) (Fin n) K, (∀ x, T x = A *ᵥ x) → A = matrixOf T := by
  constructor
  · intro x
    have hx : x = ∑ j, x j • Pi.single j 1 := by
      ext i
      simp [Finset.sum_apply, Pi.single_apply]
    conv_lhs => rw [hx]
    rw [map_sum]
    ext i
    simp [Matrix.mulVec, dotProduct, matrixOf, Finset.sum_apply, mul_comm]
  · intro A hA
    ext i j
    simp [matrixOf, hA]
```

Varlık ispatı, A1'deki ispattır. $\mathbf{x}$ vektörü, birim vektörlerin $\sum_j x_j \mathbf{e}_j$ bileşimidir ve bu `hx` olur. `conv_lhs => rw [hx]` taktiği `x`'in bu biçimini yalnızca hedefin sol tarafına koyar, çünkü düz bir `rw [hx]` sağ taraftaki `x`'i de değiştirirdi. Sonra `map_sum` ve `map_smul` ile `simp`, $T\mathbf{x} = \sum_j x_j\, T\mathbf{e}_j$ eşitliğini verir. Bu toplamın `i` koordinatı $\sum_j T(\mathbf{e}_j)_i\, x_j$'dir ve bu, `matrixOf T *ᵥ x` ifadesinin `i` koordinatıdır. Son `simp`, `mulVec` ve `dotProduct` tanımlarını açtıktan sonra bunu görür. Çarpanların sırası için `mul_comm` kullanılır.

Teklik ispatı, `A` matrisinin `(i, j)` elemanını alır. `A *ᵥ Pi.single j 1`, `A` matrisinin `j`. sütunu olduğu için, birim vektörde `hA` hipotezi bu sütunun $T\mathbf{e}_j$ olduğunu söyler. Mathlib sütunlarla ilgili bu bilgiyi `simp` için bir lemma olarak taşır ve `simp` onu bulur. @fig:fla-matrix-map içindeki resim iki kısmı da gösterir.

::: figure fig:fla-matrix-map {fig=f4-fla-matrix-map width=1.0}
$T(x, y, z) = (x + 2y,\, y + 3z)$ dönüşümünün matrisi. Solda: $\mathbb{Q}^3$ içindeki `Pi.single 0 1`, `Pi.single 1 1` ve `Pi.single 2 1` birim vektörleri. Ortada: $j$. sütunu $T\mathbf{e}_j$ olan `matrixOf T` matrisi. Sağda: bir $\mathbf{x}$ vektörü, $T\mathbf{x}$ vektörüne gider; bu, sütunların $x_0, x_1, x_2$ ağırlıklarıyla bileşimidir.
:::

`#eval` ile bir deneme: bir matrisin dönüşümünün matrisi, yine o matristir.

```lean
def A0 : Matrix (Fin 2) (Fin 3) ℚ := !![1, 2, 0; 0, 1, 3]

#eval matrixOf A0.mulVecLin
#eval A0 *ᵥ ![1, 1, 1]
```

```text
!![1, 2, 0; 0, 1, 3]
![3, 4]
```

İlk satır her $j$ için $T\mathbf{e}_j$ değerini hesaplar ve matrisi sonuçlardan kurar. Sayılar rasyonel olduğu için `#eval` burada çalışır.

## Bir bileşkenin matrisi

A1, @thm:composition-matrix teoremini herhangi uzayların tabanları için ispatlar. Burada onu $K^n$ içindeki birim vektörler için ispatlarız ve genel biçimi aşağıda Mathlib'den alırız. İspat, @thm:fla-matrix-of-map teoreminin teklik kısmını kullanır: bir matrisin bir dönüşümün matrisi olduğunu göstermek için, matrisin dönüşümün değerlerini verdiğini göstermek yeter.

```lean
theorem matrixOf_comp (S : (Fin m → K) →ₗ[K] (Fin p → K))
    (T : (Fin n → K) →ₗ[K] (Fin m → K)) :
    matrixOf (S ∘ₗ T) = matrixOf S * matrixOf T := by
  symm
  apply (matrix_of_map (S ∘ₗ T)).2
  intro x
  rw [LinearMap.comp_apply, (matrix_of_map T).1 x, (matrix_of_map S).1, Matrix.mulVec_mulVec]

end F4
```

`symm` ve `apply` işlemlerinden sonra hedef, $S(T\mathbf{x}) = (AB)\mathbf{x}$ olur. Burada $A$ ve $B$, $S$ ile $T$ dönüşümlerinin matrisleridir. Yeniden yazmalar önce $T\mathbf{x}$ yerine $B\mathbf{x}$ koyar, sonra $S(B\mathbf{x})$ yerine $A(B\mathbf{x})$ koyar. `Matrix.mulVec_mulVec` lemması da $A(B\mathbf{x})$ ifadesini $(AB)\mathbf{x}$ ifadesine çevirir. A1 aynı olguyu, çarpımın $j$. sütununu hesaplayarak ispatlar. Buradaki ispat elemanlarla hiç hesap gerektirmez, çünkü bir önceki alt başlıktaki teorem bu işi yapmıştır.

## Mathlib'deki biçimler

Mathlib'de `matrixOf`, `LinearMap.toMatrix'` adıyla bulunur ve tersi `Matrix.toLin'`'dir. Bunlar, `Fin n → K` uzayından `Fin m → K` uzayına giden dönüşümlerle matrisler arasında doğrusal bir denklik kurar. `V` uzayının `b` tabanı ve `W` uzayının `c` tabanı için `LinearMap.toMatrix b c`, A1'deki @def:matrix-of-map tanımının matrisini verir ve `LinearMap.toMatrix_comp` lemması, @thm:composition-matrix teoreminin tam biçimidir. @exr:fla-change-of-basis alıştırması, taban değişimi için bunları kullanır.

::: check chk:fla-matrices
1. `#eval !![1, 2; 3, 4] *ᵥ ![1, 1]` ne yazdırır ve bu neden iki sütunun toplamıdır?
2. `matrix_of_map` ispatı neden `rw [hx]` değil de `conv_lhs => rw [hx]` kullanır?
3. `matrixOf_comp` ispatı bir çarpımın hiçbir elemanını hesaplamaz. Bu işi onun yerine hangi teorem yapar?
:::
