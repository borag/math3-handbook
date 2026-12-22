---
title: "Alıştırmalar"
source: content/F6-category-theory/13-mathlib/exercises.md
source_hash: "9883d00f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ctml-assoc-check {level=1}
`#check @Category.assoc` komutu şunu yazdırır:
```lean
@Category.assoc : ∀ {obj : Type u_2} [self : Category.{u_1, u_2} obj] {W X Y Z : obj}
  (f : W ⟶ X) (g : X ⟶ Y) (h : Y ⟶ Z), (f ≫ g) ≫ h = f ≫ g ≫ h
```
Örtük argümanları, örnek argümanını ve açık argümanları adlandırın. Hangi evren düzeyi nesnelere, hangisi morfizmalara aittir? Eşitliği kitabın gösterimiyle, $\circ$ kullanarak yazın.
:::

::: exercise exr:ctml-preorder-instance {level=1}
`Fin 3` ön sıralamasının kategorisinde morfizmaları listeleyin ve sayın. `(0 : Fin 3) ⟶ 2` morfizmasını `homOfLE` ile yazın. `(2 : Fin 3) ⟶ 0` tipinin neden hiç elemanı olmadığını `leOfHom` ile açıklayın. Aynı sayımı, $2$ elemanlı bir kümenin $\subseteq$ ile sıralanan alt kümeleri için yapın.
:::

::: exercise exr:ctml-op-op {level=1}
`C`'nin bir `X` nesnesi için `op (op X) = X` eşitliğinin Lean'de neden iyi tipli bir ifade bile olmadığını açıklayın. `opOp C` ve `opOpEquivalence C` bunun yerine ne verir? Bir `α` ön sıralaması için `αᵒᵖ`'nin morfizmalarını betimleyin.
:::

::: exercise exr:ctml-forget-grp {level=1}
`G = GrpCat.of (Multiplicative (ZMod 4))` ve `H = GrpCat.of (Multiplicative (ZMod 2))` olsun ve `f : G ⟶ H`, @fig:ctml-bundled içindeki $2$ modülüne indirgeme olsun. `(forget GrpCat).obj G`'yi ve `(forget GrpCat).map f`'yi betimleyin. `forget GrpCat`'in sadık olduğunu gösterin ve iki taşıyıcı arasında, bir morfizmanın görüntüsü olmayan bir fonksiyon verin.
:::

::: exercise exr:ctml-double-direct {level=2}
`obj n := 2 * n` olan `ℕ ⥤ ℕ` funktörünü, `Monotone.functor` kullanmadan, `obj` ve `map` alanlarıyla doğrudan tanımlayın. `map` için `leOfHom`, `homOfLE` ve `omega` kullanın ve `map_id` ile `map_comp` alanlarının neden yazılmayabileceğini açıklayın.
:::

::: exercise exr:ctml-iso-epi {level=2}
Lean'de bir izomorfizmanın bir epimorfizma olduğunu ispatlayın. Mathlib'de `Epi f`, `left_cancellation : ∀ g h, f ≫ g = f ≫ h → g = h` alanı olan bir sınıftır. `inv f` terimi, bir `[IsIso f]` örneği olduğunda `f`'nin tersidir.

```lean
example {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) [IsIso f] : Epi f := by
  sorry
```
:::

::: exercise exr:ctml-const-nat {level=2}
`constNat f J`, @sec:ctml-automation kısmındaki, `X`'teki ve `Y`'deki sabit funktörler arasındaki doğal dönüşüm olsun. `constNat (𝟙 X) J = 𝟙 _` ve `constNat (f ≫ g) J = constNat f J ≫ constNat g J` olduğunu gösterin. `X ↦ (Functor.const J).obj X`'in `C`'den `J ⥤ C`'ye bir funktör olduğu sonucunu çıkarın ve o funktörü Mathlib'de bulun.
:::

::: exercise exr:ctml-map-comp {level=2}
Bir bileşke funktörün bileşkeleri koruduğunu, yani `(F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g` olduğunu ispatlayın. `simp only`'yi yalnızca `Functor.comp_map` ve `Functor.map_comp` lemmalarıyla kullanın. Aynı ispatı kitabın gösterimiyle yazın.
:::

::: exercise exr:ctml-reassoc-read {level=2}
`#check @NatTrans.naturality_assoc` komutu, `h : G.obj Y ⟶ Z` için `F.map f ≫ self.app Y ≫ h = self.app X ≫ G.map f ≫ h` ifadesini yazdırır. Onu `NatTrans.naturality`'den elle türetin ve `simp`'in, yalın doğallık karesini kullanamadığı yerde onu neden kullanabildiğini söyleyin. @fig:ctml-reassoc içindeki `square_assoc`'u $W$'nin $4$ elemanının hepsinde kontrol edin.
:::

::: exercise exr:ctml-floor {level=3}
@thm:ctml-galois-adjunction teoremini $\mathbb{Z} \to \mathbb{Q}$ içermesi ve $\mathbb{Q} \to \mathbb{Z}$ taban fonksiyonu için ispatlayın: $n \in \mathbb{Z}$ ve $x \in \mathbb{Q}$ için, ancak ve ancak $n \le \lfloor x \rfloor$ ise $n \le x$ olduğunu gösterin. `(Int.gc_coe_floor (α := ℚ)).adjunction` eşlenikliğinin birimini ve kobirimini betimleyin ve hangisinin bir izomorfizma olduğunu söyleyin. Taban fonksiyonu aynı zamanda içermenin bir sol eşleniği midir?
:::

::: exercise exr:ctml-product-types {level=3}
`X Y : Type u` olsun. `pair X Y` funktörünün kesitlerini betimleyin ve `(Types.limitCone (pair X Y)).pt` ile `X × Y` arasında birebir örten bir fonksiyon kurun. Bu fonksiyon altında koninin bacakları nedir ve tepe nesnesi `W`, bacakları `a : W ⟶ X` ve `b : W ⟶ Y` olan bir koninin yükseltmesi nedir?
:::

::: exercise exr:ctml-right-triangle {level=3}
Bir `G` grubu için `GrpCat.adj`'nin sağ üçgen özdeşliğini kitabın gösterimiyle ve Lean'de ifade edin. İki tarafı bir $g \in G$ elemanı üzerinde hesaplayın. `G`'nin taşıyıcısındaki birim $g$'yi, $G$ kümesi üzerindeki serbest grubun $g$ üretecine gönderir; kobirim ise bir kelimeyi $G$ içinde çarpar. Sonra özdeşliği Lean'de `right_triangle_components` alanıyla ispatlayın.
:::

::: exercise exr:ctml-terminal-iso {level=3}
`h : IsTerminal T` ve `h' : IsTerminal T'` olsun. `T ≅ T'` izomorfizmasını `IsTerminal.uniqueUpToIso` ile yazın ve tek izomorfizmanın o olduğunu `IsTerminal.hom_ext` ile ispatlayın. `Type u` içinde iki son nesne ve aralarındaki izomorfizmayı verin.
:::

::: exercise exr:ctml-yoneda {level=3}
`F = yoneda.obj X'` ön demeti için Yoneda lemmasını `yonedaEquiv` ile ifade edin ve birebir örten fonksiyonun bir `η` doğal dönüşümünü `η.app (op X) (𝟙 X) : X ⟶ X'` morfizmasına gönderdiğini gösterin. `X = 1` ve `X' = 2` ile `Fin 3` ön sıralamasının kategorisi için iki tarafı da sayın.
:::

::: exercise exr:ctml-design {level=4 source=mathlib2020}
Mathlib makalesi, bir grup taşıyıcısıyla birlikte tek bir yapı olduğunda grupların bir tanımına *paketli* der. Taşıyıcı ve işlemin ikisi de parametre olduğunda ona *paketsiz*, `Group G`'deki gibi yalnızca taşıyıcı parametre olduğunda *yarı paketli* der. `[Group G]` örneğini, `G : GrpCat` nesnesini ve `G →* H` morfizma tipini bu terimlerle sınıflandırın. Makale paketli morfizmaları tercih eder, çünkü paketli fonksiyonların bir bileşkesi, onun bir homomorfizma olduğunun ispatı için tip sınıfı araması gerektirmez ve çünkü fonksiyonların tipi yapı taşıyabilir. İki nedeni de `GrpCat` ile ve `ModuleCat R`'nin `M →ₗ[R] N` doğrusal dönüşümleriyle örnekleyin. `GrpCat`'in nesneleri neden tamamen paketli olmak zorundadır?
:::

::: exercise exr:ctml-gaft {level=4 source=mathlib2026}
`Adjunction/AdjointFunctorTheorems.lean` dosyasındaki `isRightAdjoint_of_preservesLimits_of_solutionSetCondition` ispatını @thm:aft-general ispatıyla karşılaştırarak okuyun. Kitabın ispatının her adımını Mathlib'in bir adıyla eşleyin. İspatın neden `LocallySmall.{w} D`'ye ihtiyaç duyduğunu ve kitabın aynı varsayımı adını vermeden nerede kullandığını açıklayın.
:::

::: exercise exr:ctml-compute {level=2 compute=true}
@sec:ctml-library kısmındaki betiğin kökünü `Mathlib/CategoryTheory/Limits` olarak değiştirin ve en üstündeki ve alt klasörlerinin her birindeki Lean dosyalarının sayısını yazdırın. En büyük üç alt klasör hangileridir ve sayıların toplamı @fig:ctml-folders içindeki $214$ dosyayı verir mi? Aynısını, @sec:ctml-bundled kısmındaki paketli kategorileri tutan `Mathlib/Algebra/Category` için tekrarlayın. Mathlib'in sonraki bir sürümünde sayılar farklı olacaktır.
:::

::: exercise exr:ctml-lean {level=2 lean=true}
`obj n = 2 * n` olan `ℕ ⥤ ℕ` funktörünü, $n \mapsto 2n$'nin monoton olduğunun bir ispatından `Monotone.functor` ile kurun ve $3$'ü $6$'ya gönderdiğini kontrol edin.

```lean
import Mathlib.CategoryTheory.Category.Preorder
open CategoryTheory

def double : ℕ ⥤ ℕ := Monotone.functor (f := fun n : ℕ => 2 * n) (by sorry)

example : double.obj 3 = 6 := rfl
```
:::

::: lean exr:ctml-lean
:::

## Konuşalım

- Lean, kitabın $g \circ f$'si için `f ≫ g` yazar. Uzun bir diyagram takibinde hangi sıra daha iyi okunur? Ya argümanlara uygulanan funktörlerin olduğu bir formülde?
- `HasLimit F` önermesi ve `IsLimit t` verisi “bir limit vardır” ve “bu bir limittir” der. Bölüm 5'in yalnızca birincisine ihtiyaç duyan bir teoremini ve ikincisine ihtiyaç duyan bir teoremini bulun.
- Küçük bir proje: bir `Fin 3 → Fin 2` fonksiyonu boyunca görüntü ve ters görüntüyle verilen, `Fin 3`'ün alt kümeleri ile `Fin 2`'nin alt kümeleri arasındaki eşlenikliği kurun. `Monotone.functor` ve `GaloisConnection.adjunction` kullanın ve üçgen özdeşliklerini kontrol edin.
