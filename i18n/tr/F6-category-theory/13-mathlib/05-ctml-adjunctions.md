---
title: "Eşleniklikler, Yoneda ve eşlenik funktör teoremi"
source: content/F6-category-theory/13-mathlib/05-ctml-adjunctions.md
source_hash: "cb4c7a4a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Bölüm 6'daki eşleniklikleri, ana örnek serbest grup olmak üzere, Mathlib'de okur. Sonra Bölüm 4'teki Yoneda lemmasını ve Bölüm 7'deki genel eşlenik funktör teoremini Mathlib'in ifade ettiği gibi ifade eder.

## Eşleniklikler

Bir $F \dashv G$ [[adjunction|eşlenikliği]] (@def:adj-adjunction), Mathlib'de birimi ve kobirimiyle (@thm:adj-unit-counit) verilen bir yapıdır.

```lean
structure Adjunction (F : C ⥤ D) (G : D ⥤ C) where
  unit : 𝟭 C ⟶ F.comp G
  counit : G.comp F ⟶ 𝟭 D
  left_triangle_components (X : C) :
    dsimp% F.map (unit.app X) ≫ counit.app (F.obj X) = 𝟙 (F.obj X) := by cat_disch
  right_triangle_components (Y : D) :
    dsimp% unit.app (G.obj Y) ≫ G.map (counit.app Y) = 𝟙 (G.obj Y) := by cat_disch
```

`F ⊣ G` tipi `Adjunction F G`'dir ve `F.comp G`, `F ⋙ G`'dir. Kobirimden sonraki iki alan, her seferinde bir bileşen olmak üzere üçgen özdeşlikleridir. Kitabın gösterimiyle $\varepsilon_{FX} \circ F(\eta_X) = 1_{FX}$ ve $G(\varepsilon_Y) \circ \eta_{GY} = 1_{GY}$ diye okunurlar. `dsimp%` işareti, Lean'den önce ifadeyi tanımlarla sadeleştirmesini ister; böylece `(F ⋙ G).obj X`, `G.obj (F.obj X)` olarak görünür.

@def:adj-adjunction tanımı ise hom-kümeleri arasındaki doğal bir birebir örten fonksiyonu kullanır. `Adjunction.mkOfHomEquiv` fonksiyonu böyle bir birebir örten fonksiyonu bir eşlenikliğe dönüştürür. Girdisi, bir `homEquiv X Y : (F.obj X ⟶ Y) ≃ (X ⟶ G.obj Y)` alanı ve iki doğallık eşitliği olan bir yapıdır. Birebir örten fonksiyondan, `𝟙 (F.obj X)`'in görüntüsü olarak birimi ve kobirimi kurar. Bir `adj : F ⊣ G` terimi birebir örten fonksiyonu `adj.homEquiv X Y` olarak geri verir.

## Serbest grup

Bir `α` tipi üzerindeki serbest grup `FreeGroup α`'dır ve evrensel özelliği, her `G` grubu için `FreeGroup.lift : (α → G) ≃ (FreeGroup α →* G)` birebir örten fonksiyonudur. `GrpCat.free : Type u ⥤ GrpCat` funktörü `α`'yı `GrpCat.of (FreeGroup α)`'ya gönderir.

::: theorem thm:ctml-free-group-adjunction (Mathlib'de serbest grup eşlenikliği)
`GrpCat.free` funktörü, `forget GrpCat` unutkan funktörünün sol eşleniğidir. Mathlib'de bu eşleniklik `GrpCat.adj : GrpCat.free ⊣ forget GrpCat.{u}`'dur.
:::

::: proof
Mathlib, `Adjunction.mkOfHomEquiv`'i şu birebir örten fonksiyona uygular:
```lean
(GrpCat.free.obj α ⟶ G) ≃ (α ⟶ (forget GrpCat).obj G)
```
Bu fonksiyon üç adımda kurulur. `GrpCat`'in bir morfizması `ConcreteCategory.homEquiv` ile bir `FreeGroup α →* G` homomorfizması olur, bir homomorfizma `FreeGroup.lift.symm` ile bir `α → G` fonksiyonu olur ve bir fonksiyon `TypeCat.homEquiv.symm` ile tiplerin bir morfizması olur. `α`'daki doğallık, bir serbest gruptan çıkan ve üreteçlerde uyuşan iki homomorfizmanın eşit olmasından gelir; bu, `FreeGroup.ext_hom`'dur. Bu, @prop:adj-free-group ispatıdır.
:::

::: lean thm:ctml-free-group-adjunction
:::

Mathlib'in iki serbest funktörü daha aynı biçimdedir. `AddCommGrpCat.adj` serbest değişmeli grubun eşlenikliğidir; `CommRingCat.adj` ise `α` değişkenleriyle $\mathbb{Z}$ üzerindeki polinomların `MvPolynomial α ℤ` değişmeli halkasının eşlenikliğidir. Bunlar @ex:adj-free-three örneğindeki serbest nesnelerdir. Bir eşlenikliğin üçgen özdeşlikleri birer alandır, bu yüzden bunların her biri için kullanıma hazırdır.

```lean
example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C} (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  adj.right_triangle_components Y
```

## Yoneda lemması

Morfizmaları `Type v₁` içinde olan bir `C` kategorisi için Yoneda gömmesi (@def:yon-embedding) `yoneda : C ⥤ Cᵒᵖ ⥤ Type v₁`'dir. `X`'i, değerleri `unop Y ⟶ X` olan `yoneda.obj X` ön demetine gönderir. `C`'nin morfizmaları `Type v₁` içinde yaşadığından ön demet `Type v₁` içinde değer alır ve `C`'nin yerel olarak küçük olması koşulu evren düzeyleri gereğince sağlanır.

::: theorem thm:ctml-yoneda (Mathlib'de Yoneda lemması)
`C`'nin bir `X` nesnesi ve bir `F : Cᵒᵖ ⥤ Type v₁` ön demeti için Mathlib'de şu birebir örten fonksiyon vardır:
```lean
yonedaEquiv : (yoneda.obj X ⟶ F) ≃ F.obj (op X)
```
Bu fonksiyon bir `η` doğal dönüşümünü `η.app (op X) (𝟙 X)`'e gönderir. Tersi, `ξ`'yi, bileşenleri `f ↦ F.map f.op ξ` olan dönüşüme gönderir.
:::

::: proof
Bu, $\alpha \mapsto \alpha_X(1_X)$ ve tersi $\alpha^x_Y(f) = F(f)(x)$ ile @thm:yon-lemma teoreminin 1. maddesidir. Mathlib'de iki fonksiyonun birbirinin tersi olduğunun ispatı, `η`'nın doğallığını `NatTrans.naturality_apply` biçiminde kullanan, `ext` ve ardından `simp`'tir.
:::

::: lean thm:ctml-yoneda
:::

Kitabın $\operatorname{Hom}(-, X)$'i `yoneda.obj X`, kitabın $F(X)$'i `F.obj (op X)`'tir ve kitabın $f \colon Y \to X$ morfizması `Cᵒᵖ` içinde `f.op` olarak görünür. Lemmanın üç örneği: `F = yoneda.obj X'` için, temsil edilebilir ön demetlerin doğal dönüşümleri ile `X ⟶ X'` morfizmaları arasındaki birebir örten fonksiyonu, yani @thm:yon-embedding teoremindeki Yoneda gömmesini verir. Bir ön sıralamanın ön demeti için, ancak ve ancak her `W ≤ U` için `W ≤ V` ise `U ≤ V` olduğunu söyler. Bir monoidin tek nesneli kategorisi için, $M$'den bir $S$ sağ $M$-kümesine giden sağ $M$-kümesi dönüşümlerinin $S$'nin elemanlarına karşılık geldiğini söyler.

## Genel eşlenik funktör teoremi

Genel eşlenik funktör teoremi (@thm:aft-general) `Adjunction/AdjointFunctorTheorems.lean` dosyasındadır. Çözüm kümesi koşulu (@def:aft-solution-set), çözüm kümesinin `ι` indis tipinin sabit bir `Type w` evreninde yaşadığı `SolutionSetCondition G` tanımıdır. Teorem şöyle okunur.

```lean
lemma isRightAdjoint_of_preservesLimits_of_solutionSetCondition [HasLimitsOfSize.{w, w} D]
    [PreservesLimitsOfSize.{w, w} G] (hG : SolutionSetCondition.{w} G)
    [LocallySmall.{w} D] : G.IsRightAdjoint
```

Kitabın “tam” dediği, `HasLimitsOfSize.{w, w} D`'dir, yani biçimleri `Type w` içinde küçük olan diyagramların limitleridir. Kitabın kümeleri `Type w`'nin tipleridir ve `LocallySmall.{w} D`, `D`'nin her hom-tipinin `Type w`'nin bir tipine denk olmasını ister. `G.IsRightAdjoint` sonucu bir önermedir: bir sol eşleniğin var olduğunu söyler ve `G.leftAdjoint` seçimle bir tane alır. @thm:aft-general teoreminin ters yönü aynı dosyada `solutionSetCondition_of_isRightAdjoint` olarak vardır; sağ eşleniklerin limitleri koruduğu olgusu (@thm:adj-preserves-limits) ise `Adjunction/Limits.lean` dosyasındaki `Adjunction.rightAdjoint_preservesLimits`'tir. Mathlib'deki ispat kitabın ispatını izler: her virgül kategorisinde, çözüm kümesinden ve çarpımlardan bir zayıf başlangıç nesnesi, sonra ondan ve geniş eşitleyicilerden bir başlangıç nesnesi.

::: check chk:ctml-adjunctions
1. Bir `α` tipi için `GrpCat.adj.unit.app α`'nın tipi nedir?
2. `F = yoneda.obj X'` için @thm:ctml-yoneda içindeki `F.obj (op X)` tipi nedir?
3. Mathlib'deki genel eşlenik funktör teoreminin hangi varsayımının kitabın ifadesinde karşılığı yoktur ve neden?
:::
