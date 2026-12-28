---
title: Alıştırmalar
source: content/F14-monoidal-categories/07-enriched-categories/exercises.md
source_hash: "bdb79816"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:enrc-truth {level=1}
$P$ ve $Q$, doğruluk değerleri üzerinde zenginleştirilmiş kategoriler olarak görülen ön sıralamalar olsun. $P \to Q$ zenginleştirilmiş funktörleri nelerdir ve bunların ikisi arasında ne zaman bir zenginleştirilmiş doğal dönüşüm vardır?
:::

::: exercise exr:enrc-graph-distance {level=1}
$X$ bir küme, $w \colon X \times X \to [0, \infty]$ da $w(x, x) = 0$ olan bir fonksiyon olsun. $t(x, y)$, $x_0 = x$'ten $x_n = y$'ye bütün zincirler üzerinden $w(x_0, x_1) + \dots + w(x_{n - 1}, x_n)$ toplamlarının infimumu olsun. $t$'nin $t \le w$ olan bir Lawvere metriği olduğunu ve bunların en büyüğü olduğunu gösterin.
:::

::: exercise exr:enrc-table {level=1}
Başlangıç satırda olmak üzere, bu tablo bir Lawvere metrik uzayı mıdır? Değilse onun altındaki en büyük Lawvere metriğini bulun.
$$ \begin{pmatrix} 0 & 3 & 8 \\ 2 & 0 & 4 \\ 1 & 5 & 0 \end{pmatrix} $$
:::

::: exercise exr:enrc-underlying-metric {level=1}
Bir Lawvere metrik uzayının altta yatan kategorisini betimleyin. Bu, bir metrik uzay için nedir, tek yönlü doğru için nedir?
:::

::: exercise exr:enrc-line-functors {level=2}
$[0, \infty]$'un uzaklığı $d(u, v) = (v - u)^+$ olsun.

1. Tek noktalı uzaydan $[0, \infty]$'a bütün zenginleştirilmiş funktörleri bulun.
2. $h \colon [0, \infty] \to [0, \infty]$'un ancak ve ancak azalmayan ise ve $u \le v < \infty$ için $h(v) \le h(u) + (v - u)$ ise bir zenginleştirilmiş funktör olduğunu gösterin.
:::

::: exercise exr:enrc-graded {level=2}
$G$ değişmeli bir grup olsun. $\mathsf{Vect}_K(G)$ üzerinde tek nesneli bir kategori nedir? Bunların ikisi arasındaki zenginleştirilmiş funktörler ve zenginleştirilmiş doğal dönüşümler nelerdir?
:::

::: exercise exr:enrc-free-linear {level=2}
$S \mapsto K[S]$ serbest vektör uzayı funktörü, $(\mathsf{Set}, \times)$'ten $\mathsf{Vect}_K$'ye güçlü monoidaldir. Yerel olarak küçük bir $\mathcal{C}$ kategorisinin $K[\mathcal{C}]$ zenginleştirme değişimini betimleyin. Her $\mathcal{D}$ $K$-doğrusal kategorisi için $K[\mathcal{C}] \to \mathcal{D}$ $K$-doğrusal funktörlerinin $\mathcal{C} \to \mathcal{D}_0$ funktörleri olduğunu gösterin.
:::

::: exercise exr:enrc-isometry {level=2}
Her $F_{a, b}$ bir izomorfizma ise bir $F$ $\mathcal{V}$-funktörüne *tam sadık* denir. Lawvere metrik uzayları arasındaki hangi dönüşümler böyledir? Birebir olmaları gerekir mi? Metrik uzaylar için durum farklı mıdır?
:::

::: exercise exr:enrc-zero-distance {level=2}
$h, k \colon X \to Y$ uzaklığı büyütmeyen dönüşümler olsun. Bir $h \Rightarrow k$ zenginleştirilmiş doğal dönüşümünün ancak ve ancak $\sup_x d(h(x), k(x)) = 0$ ise var olduğunu gösterin. Tek yönlü doğru üzerinde bu özellikte $h \neq k$ bulun. Bu, bir $Y$ metrik uzayında olabilir mi?
:::

::: exercise exr:enrc-free-module {level=2}
$A$, $K$ üzerinde bir cebir, $\mathcal{B}$ de sol $A$-modüllerinin $K$-doğrusal kategorisi olsun. $\mathcal{B}$'nin tensörlü olduğunu ve $X \otimes A$'nın, $A$'nın $X$ uzayıyla tensörü olduğunu gösterin. Kotensör nedir?
:::

::: exercise exr:enrc-lean {level=2 lean=true}
Lean'de $[0, \infty]$ sıralamasının karşıtı, toplam ile bir monoidal kategori olsun. Bunun üzerinde zenginleştirilmiş bir kategori için @def:enrc-lawvere içindeki iki kuralı ispatlayın.

```lean
import Mathlib.CategoryTheory.Enriched.Basic
import Mathlib.Basic.ENNReal.Basic
open CategoryTheory MonoidalCategory ENNReal OrderDual

example [MonoidalCategory ℝ≥0∞ᵒᵈ]
    (hI : 𝟙_ ℝ≥0∞ᵒᵈ = toDual 0)
    (hT : ∀ u v : ℝ≥0∞ᵒᵈ, u ⊗ v = toDual (ofDual u + ofDual v))
    {X : Type*} [EnrichedCategory ℝ≥0∞ᵒᵈ X] (d : X → X → ℝ≥0∞)
    (hd : ∀ x y : X, (x ⟶[ℝ≥0∞ᵒᵈ] y) = toDual (d x y)) (x y z : X) :
    d x x = 0 ∧ d x z ≤ d x y + d y z := by
  sorry
```
:::

::: exercise exr:enrc-degrees {level=3}
$G$ değişmeli bir grup olsun, $\mathcal{V} = \mathsf{Vect}_K(G)$'nin simetrisi takas olsun, $A$ da $G$-dereceli bir cebir olsun. $F$, tek nesneli $\mathsf{B}A$ $\mathcal{V}$-kategorisinin birim funktörü olsun. $\mathcal{V}$'nin $[\mathsf{B}A, \mathsf{B}A](F, F)$ nesnesini bulun. $\mathcal{V}$-doğal dönüşümler bunun hangi parçasıdır? Örnek olarak $G = \mathbb{Z}$ ve derecesi $1$ olan $x$ ile $A = K[x]$ alın.
:::

::: exercise exr:enrc-completion {level=3}
$(f, g)$ ve $(f', g')$, bir $X$ metrik uzayı üzerinde eşlenik çiftler, $p$ ve $p'$ de bunların $\widehat X$ içindeki noktaları olsun. Şunu gösterin:
$$ d(p, p') = \inf_{x \in X} \bigl( g(x) + f'(x) \bigr) = \sup_{x \in X} \bigl( f'(x) - f(x) \bigr)^+ . $$
:::

::: exercise exr:enrc-hausdorff {level=3}
$X$ bir Lawvere metrik uzayı olsun. Boş olmayan bir $A$ alt kümesi için $f_A(x) = \inf_{a \in A} d(x, a)$ olsun.

1. $f_A$'nın bir $X^{\mathrm{op}} \to [0, \infty]$ zenginleştirilmiş funktörü olduğunu gösterin.
2. $f_A$'dan $f_B$'ye $\sup_x (f_B(x) - f_A(x))^+$ uzaklığının $\sup_{a \in A} f_B(a)$ olduğunu gösterin.
3. $|x - y|$ ile $\mathbb{R}$ içinde $A = \{0\}$ ve $B = [0, 1]$ için her iki yönü hesaplayın. Alt kümelerin simetrik bir uzaklığını nasıl elde edersiniz?
:::

::: exercise exr:enrc-ultrametric {level=4 source=lawvere1973}
$([0, \infty], \max, 0)$ tabanı üzerinde bir eşlenik çiftin kurallarını yazın. Bir ultrametrik uzayda bu çiftlerin yine tamlamanın noktaları olduğunu gösterin.
:::

## Konuşalım

- Öğretin: bir uzaklığın neden bir morfizmalar kümesi gibi olduğunu bir arkadaşınıza tek yönlü sokakların bir haritasıyla açıklayın.
- Gününüzde simetrik olmayan bir uzaklık bulun. Hangi kurallara uyar?
- Proje: Go paketini, sonlu bir Lawvere metrik uzayında ağırlıklı limitleri bulacak biçimde genişletin.
