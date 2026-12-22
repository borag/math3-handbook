---
title: "Funktörler, doğal dönüşümler ve otomasyon"
source: content/F6-category-theory/13-mathlib/03-ctml-automation.md
source_hash: "8cea1925"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım funktörleri ve doğal dönüşümleri Lean'de yazar. Bunların aksiyomları morfizmaların eşitlikleridir ve Mathlib çoğunu otomasyonla ispatlar. Kısım, bunu yapan taktiği, kullandığı `simp` lemmalarını ve `reassoc` özniteliğini gösterir.

## Funktörler

Bir [[functor|funktör]] (@def:fnt-functor) bir yapıdır.

```lean
structure Functor (C : Type u₁) [Category.{v₁} C] (D : Type u₂) [Category.{v₂} D] :
    Type max v₁ v₂ u₁ u₂ where
  obj : C → D
  map : ∀ {X Y : C}, (X ⟶ Y) → ((obj X) ⟶ (obj Y))
  map_id : ∀ X : C, map (𝟙 X) = 𝟙 (obj X) := by cat_disch
  map_comp : ∀ {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z), map (f ≫ g) = map f ≫ map g := by cat_disch
```

Funktörlerin tipi `C ⥤ D` diye yazılır. Kitabın $F(X)$ ve $F(f)$'si `F.obj X` ve `F.map f`'dir, $G \circ F$ bileşkesi yine okların sırasıyla `F ⋙ G`'dir, `𝟭 C` ise birim funktördür. İşte üç funktör.

1. *Option.* `Option X` tipi `X`'e yeni bir `none` elemanı ekler ve `Option.map f`, `f`'yi öbür elemanlara uygular. Yalnızca verileri vermek gerekir:
   ```lean
   def optionF : Type u ⥤ Type u where
     obj X := Option X
     map f := ↾(Option.map f)
   ```
   `map_id` ve `map_comp` alanları yazılmamıştır, bu yüzden Lean onları `cat_disch` ile ispatlar. Mathlib'de aynı funktör `ofTypeFunctor Option` olarak vardır; iki alanın ispatları orada elle yazılmıştır.
2. *Ardıl.* $n \mapsto n + 1$ fonksiyonu $\mathbb{N}$ üzerinde monotondur, bu yüzden ön sıralama kategorisinin bir `ℕ ⥤ ℕ` funktörüdür. @sec:ctml-project kısmı onu `Monotone.functor` ile kurar.
3. *Unutma.* @sec:ctml-bundled kısmındaki `forget GrpCat : GrpCat ⥤ Type u` funktörü bir grubu taşıyıcısına gönderir.

## Doğal dönüşümler

Bir [[natural-transformation|doğal dönüşüm]] de (@def:fnt-natural) bir yapıdır.

```lean
structure NatTrans (F G : C ⥤ D) : Type max u₁ v₂ where
  app (X : C) : F.obj X ⟶ G.obj X
  naturality ⦃X Y : C⦄ (f : X ⟶ Y) : F.map f ≫ app Y = app X ≫ G.map f := by cat_disch
```

`C ⥤ D` funktörleri bir kategori oluşturur ve onun `F ⟶ G` morfizmaları doğal dönüşümlerdir. $\alpha_X$ bileşeni `α.app X`'tir. Doğallık karesinin varsayılan ispatı `cat_disch`'tir, bu yüzden doğallığı açıkça görünen bir dönüşüm için yalnızca bileşenleri vermek yeter. `f : X ⟶ Y`, `C`'nin bir morfizması olsun. `(Functor.const J).obj X` ve `(Functor.const J).obj Y` sabit funktörleri `J`'nin her nesnesini `X`'e ve `Y`'ye, her morfizmasını da bir birim morfizmaya gönderir. `f` morfizması bunlar arasında, her bileşeni `f` olan bir dönüşüm verir.

```lean
def constNat {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) (J : Type*) [Category J] :
    (Functor.const J).obj X ⟶ (Functor.const J).obj Y where
  app _ := f
```

Doğallık karesi `𝟙 X ≫ f = f ≫ 𝟙 Y` diye okunur ve `cat_disch` onu ispatlar. İki örnek daha, bir funktörün `𝟙 F` birimi ve `𝟭 (Type u)`'dan `optionF`'ye bir dönüşüm oluşturan `X → Option X` içermeleridir. Bileşenleri eşit olduğunda iki doğal dönüşüm eşittir. Funktörler kategorisinin `F ⟶ G` morfizmaları için, `@[ext]` özniteliği olan `NatTrans.ext'` lemması bunu `ext` taktiğinin kuralı yapar.

```lean
example {C D : Type*} [Category C] [Category D] {F G : C ⥤ D} (a b : F ⟶ G)
    (h : ∀ X, a.app X = b.app X) : a = b := by
  ext X
  exact h X
```

## Otomasyon

`cat_disch` taktiği kategori teorisinin kolay eşitliklerini ispatlar. Kitabın sabitlediği sürümde varsayılan olarak `aesop_cat`'i çalıştırır: bu, `aesop` taktiğinin kategoriler için bir kural kümesiyle yaptığı, `simp`'i ve genişleme lemmalarını uygulayan bir aramadır. `mathlib.tactic.category.grind` seçeneği açık olduğunda onun yerine `grind` taktiğini çalıştırır ve Mathlib'in $9$ dosyası bu seçeneği açar. Mathlib'in önceki sürümleri varsayılan ispatlarda `aesop_cat` yazıyordu ve bu taktik hâlâ oradadır.

İşin çoğunu `simp` lemmaları yapar. Bunların bazıları aksiyomların kendileridir: `Category.id_comp`, `Category.comp_id` ve `Category.assoc`. Sonuncusu `(f ≫ g) ≫ h`'yi `f ≫ g ≫ h` olarak yeniden yazar, böylece `simp` bütün parantezleri sağa taşır. `Functor.map_id` ve `Functor.map_comp` funktör aksiyomları da `simp` lemmalarıdır; `(F ⋙ G).map f = G.map (F.map f)` olduğunu söyleyen `Functor.comp_map` de öyledir. `simp` bunlarla, bir bileşke funktörün bileşkeleri koruduğunu ispatlar.

```lean
example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z) :
    (F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g := by simp
```

`simp` taktiği bütün parantezleri sağa koyar. Bu yüzden bir `f ≫ g = h ≫ k` eşitliği, `f ≫ (g ≫ l)` demek olan daha uzun `f ≫ g ≫ l` bileşkesinin içinde artık eşleşmez. `@[reassoc]` özniteliği bunu onarır. Sonucu `f ≫ g = h ≫ k` olan bir `square` lemmasında, ikinci bir `square_assoc` lemması ekler:
```lean
square_assoc : ∀ {Z'} (l : Z ⟶ Z'), f ≫ g ≫ l = h ≫ k ≫ l
```
Yeni lemma aynı kareyi, ardından gelen bir okla ve `simp`'in ürettiği parantezlemeyle ifade eder. Mathlib doğallık karelerini bu yolla etiketler, bu yüzden `NatTrans.naturality`'nin yanında `NatTrans.naturality_assoc` vardır. @fig:ctml-reassoc içindeki resim bir kareyi ve onun `reassoc` biçimini çizer ve ikisini de sonlu kümeler arasındaki fonksiyonlar üzerinde kontrol eder.

::: figure fig:ctml-reassoc {fig=f6-ctml-reassoc width=0.95}
Sonlu kümeler arasındaki fonksiyonlar üzerinde kontrol edilen bir eşitlik ve onun `reassoc` biçimi. Solda: $W = \{0, 1, 2, 3\}$, $X = \{0, 1\}$, $Y = \{0, \dots, 9\}$ ve $Z = \{0, 1, 2\}$ ile `f ≫ g = h ≫ k` karesi. Fonksiyonlar $f(w) = w \bmod 2$, $g(x) = 2x$, $h(w) = 3w$ ve $k(y) = 2 (y \bmod 2)$'dir ve iki yol da $0, 1, 2, 3$'ü $0, 2, 0, 2$'ye gönderir. Sağda: `square_assoc` lemması kareden sonra $l(0) = 0$ ve $l(1) = l(2) = 1$ olan bir $l \colon Z \to \{0, 1\}$ fonksiyonu ekler. Ardından $l$ uygulandığında iki yol da $0, 1, 2, 3$'ü $0, 1, 0, 1$'e gönderir.
:::

`square_assoc` lemması, `simp`'in bıraktığı hâliyle `f ≫ g ≫ l`'ye uygulanır ve onu `h ≫ k ≫ l` olarak yeniden yazar. O olmasaydı ispatın önce bileşkeyi elle yeniden parantezlemesi gerekirdi.

::: check chk:ctml-automation
1. Lean'in gösterimiyle, önce `G`'yi, sonra `F`'yi uygulayan bileşke funktör nedir?
2. `@[reassoc]`, bir `foo : f ≫ g = h` lemması için hangi lemmayı ekler?
3. `constNat`'ın doğallık karesi neden her `f` için doğrudur?
:::
