---
title: "Lean'de kategoriler"
source: content/F6-category-theory/13-mathlib/01-ctml-categories.md
source_hash: "e4d7ca64"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Mathlib'in `Category` sınıfını, gösterimini ve iki evren düzeyini okur. Sonra Lean'de dört kategori verir: tipler kategorisi, bir ön sıralamanın kategorisi, bir monoidin kategorisi ve karşıt kategori.

## `Category` sınıfı

Mathlib kategori teorisini `CategoryTheory` ad alanında tutar ve bu bölümün her Lean satırı `open CategoryTheory Opposite`'ten sonra başlar. İşte `Mathlib/CategoryTheory/Category/Basic.lean` dosyasından, yorumları çıkarılmış olarak, kategoriler sınıfı.

```lean
class Category (obj : Type u) : Type max u (v + 1) extends CategoryStruct.{v} obj where
  id_comp : ∀ {X Y : obj} (f : X ⟶ Y), 𝟙 X ≫ f = f := by cat_disch
  comp_id : ∀ {X Y : obj} (f : X ⟶ Y), f ≫ 𝟙 Y = f := by cat_disch
  assoc : ∀ {W X Y Z : obj} (f : W ⟶ X) (g : X ⟶ Y) (h : Y ⟶ Z), (f ≫ g) ≫ h = f ≫ g ≫ h := by
    cat_disch
```

`CategoryStruct` yapısı verileri tutar: morfizmaları, birim morfizmaları ve bileşkeyi. Sınıf üç aksiyomu ekler.

::: definition def:ctml-category (Mathlib'de kategori)
`C : Type u` bir tip olsun. Mathlib'de `C` üzerindeki bir [[category|kategori]], `Category.{v} C` sınıfının bir örneğidir. Bütün `X` ve `Y` nesneleri için morfizmaların bir `X ⟶ Y : Type v` tipini ve bir `𝟙 X : X ⟶ X` birim morfizmasını verir. Ayrıca `f : X ⟶ Y` ve `g : Y ⟶ Z` için bir `f ≫ g : X ⟶ Z` bileşkesi verir. `id_comp`, `comp_id` ve `assoc` aksiyomları $f \circ 1_X = f$, $1_Y \circ f = f$ ve $h \circ (g \circ f) = (h \circ g) \circ f$ olduğunu söyler.
:::

::: lean def:ctml-category
:::

`f ≫ g` bileşkesi, okların sırasıyla yazılmış olarak kitabın $g \circ f$'sidir: önce $f$, sonra $g$. Bu, kitabın başındaki $f \gg g$ gösterimidir. Morfizmaların uzun oku `⟶`, fonksiyon tiplerinin oku `→`'dan farklıdır. `≫` bileşkesi sağdan birleşir, yani `f ≫ g ≫ h`, `f ≫ (g ≫ h)` demektir. Her aksiyomun varsayılan ispatı `by cat_disch`'tir; bu, @sec:ctml-automation kısmındaki bir taktiktir. Bu yüzden taktik aksiyomları ispatladığında bir örnek onları yazmayabilir. @fig:ctml-notation içindeki resim kitabın gösterimi ile Lean'in gösterimini karşı karşıya koyar.

::: figure fig:ctml-notation {fig=f6-ctml-notation width=0.95}
Bölüm 1 ile 6 arasındaki $12$ kavram için kitabın gösterimi ve karşısında Mathlib'in gösterimi. Lean, $f$ ile $g$'nin bileşkesini okların sırasıyla `f ≫ g` diye yazar. Bir funktörün bir nesnedeki değerini `F.obj X`, bir morfizmadaki değerini `F.map f` diye yazar. Lean'de bir doğal dönüşüm, funktörler kategorisinin bir morfizmasıdır, bu yüzden morfizmaların uzun okuyla yazılır.
:::

## Evren düzeyleri

Lean'de bir tip bir `Type u` evreninde yaşar ve `Type u : Type (u + 1)`'dir (@def:stl-universe-level). `Category.{v} C` sınıfının iki [[universe-level|evren düzeyi]] vardır; `u` nesneler için, `v` morfizmalar içindir: `C : Type u` ve `X ⟶ Y : Type v`. Mathlib iki duruma ad verir.

- *Küçük kategoride* `v = u`'dur: `C : Type u` için `SmallCategory C`, `Category.{u} C`'nin bir kısaltmasıdır (`abbrev`).
- *Büyük kategorinin* nesneleri bir evren yukarıdadır: `C : Type (u + 1)` için `LargeCategory C`, `Category.{u} C`'nin bir kısaltmasıdır.

Tipler kategorisi büyüktür. Nesneleri `X : Type u` tipleridir, bu yüzden nesnelerin tipi, `Type (u + 1)` içinde yaşayan `Type u`'dur. `X`'ten `Y`'ye giden morfizmalar `X`'ten `Y`'ye giden fonksiyonlardır ve bunlar `Type u` içinde yaşar. Tek bir evren düzeyi olsaydı, Mathlib'in her fonksiyon tipini `Type (u + 1)`'e yükseltmesi gerekirdi ve her fonksiyon bu yükseltmeyi taşırdı. İki düzey bunu önler ve Mathlib'in teoremleri bütün `v` ve `u` için ifade edilir. @fig:ctml-universes içindeki resim üç durum çizer: bir küçük kategori, bir büyük kategori ve morfizmaları nesnelerinden daha yukarıda yaşayan bir kategori.

::: figure fig:ctml-universes {fig=f6-ctml-universes width=0.95}
Üç durumda, `Type u` içindeki nesneler ve `Type v` içindeki morfizmalar. Solda: nesneleri ve morfizmaları `Type 0` içinde olan $\mathbb{N}$ ön sıralamasının kategorisi; yani $u = v = 0$. Ortada: nesneleri `X : Type 0`, morfizmaları `X ⟶ Y : Type 0` olan tipler kategorisi. Nesnelerin tipi, `Type 1` içinde yaşayan `Type 0`'ın kendisidir, bu yüzden $u = 1$ ve $v = 0$'dır. Sağda: bir `M : Type 1` monoidinin, nesnesi `Type 0` içinde, morfizmaları `Type 1` içinde olan tek nesneli kategorisi; yani $u = 0$ ve $v = 1$.
:::

## Tipler kategorisi

`CategoryTheory.types` örneği `Type u`'yu bir kategori yapar.

```lean
example : Category.{u} (Type u) := inferInstance
example : LargeCategory (Type u) := inferInstance
example (X Y : Type u) (f : X → Y) : X ⟶ Y := ↾f
```

`inferInstance` terimi, `infer_instance` taktiğinin yaptığı gibi, Lean'den örneği bulmasını ister ve ilk iki satır aynı şeyi söyler. Kitabın sabitlediği sürümde tiplerin bir `X ⟶ Y` morfizması, `X → Y` fonksiyon tipinin kendisi değildir. Fonksiyonu tutan tek alanlı bir yapı olan `TypeCat.Fun`'ın çevresindeki bir `TypeCat.Hom` yapısıdır. `\upr` ile yazılan `↾f` gösterimi bir `f : X → Y` fonksiyonunu bir morfizmaya dönüştürür ve bir `f : X ⟶ Y` morfizması `x : X`'e yine `f x` diye uygulanır. İki tip arasındaki birebir örten fonksiyon `TypeCat.homEquiv : (X ⟶ Y) ≃ (X → Y)`'dir. Bu sarmalayıcı, `Type u`'nun @sec:ctml-bundled kısmındaki paketli kategoriler gibi davranmasını sağlar.

## Ön sıralamalar, monoidler ve karşıtlar

Bir ön sıralama, iki nesne arasında en çok bir morfizması olan bir kategoridir (@ex:cat-preorder-category). Mathlib'de `Preorder.smallCategory` örneği her `α` ön sıralamasına bir küçük kategori verir:
```lean
Hom U V := ULift (PLift (U ≤ V))
```
`U ≤ V` önermesi `Prop` içinde yaşar. Bu yüzden `PLift` onu bir tipe dönüştürür, `ULift` ise o tipi `α`'nın evrenine yükseltir. `homOfLE` ve `leOfHom` fonksiyonları, `U ≤ V`'nin ispatları ile `U ⟶ V` morfizmaları arasında geçiş yapar.

::: proposition prop:ctml-preorder-thin (Ön sıralamalar ince kategorilerdir)
`α` bir ön sıralama olsun. `Preorder.smallCategory α` kategorisinde ancak ve ancak `U ≤ V` ise bir `U ⟶ V` morfizması vardır ve herhangi iki `U ⟶ V` morfizması eşittir.
:::

::: proof
`homOfLE` fonksiyonu `U ≤ V`'nin bir ispatını bir morfizmaya, `leOfHom` ise bir morfizmayı bir ispata gönderir. Bir morfizma, iki sarmalayıcının içindeki bir `U ≤ V` ispatıdır. Lean'de bir önermenin iki ispatı eşittir, bu yüzden iki morfizma eşittir ve Mathlib bunu `Preorder.subsingleton_hom` örneği olarak kaydeder.
:::

::: lean prop:ctml-preorder-thin
:::

```lean
example (m n : ℕ) (h : m ≤ n) : m ⟶ n := homOfLE h
example (m n : ℕ) (f : m ⟶ n) : m ≤ n := leOfHom f
example (m n : ℕ) (f g : m ⟶ n) : f = g := Subsingleton.elim f g
```

Önerme, `≤` ile doğal sayılara, bir tipin `⊆` ile `Set X` kümelerine ve $n$'den küçük sayılar olan `Fin n`'ye uygulanır. @sec:ctml-project kısmındaki proje `Fin 4` ve `Fin 8`'i kullanır.

Bir $M$ monoidi, tek nesneli bir $\mathsf{B}M$ kategorisidir (@ex:cat-monoid-category). Mathlib ona `SingleObj M` der; nesnesi `SingleObj.star M`, morfizmaları $M$'nin elemanlarıdır. `SingleObj.comp_as_mul` lemması `f ≫ g = g * f` olduğunu söyler; bu, kitabın $g \circ f = gf$ kuralının Lean'in sırasıyla yazılmış hâlidir. `SingleObj M` tipinin tek bir elemanı vardır, bu yüzden nesneleri `Type 0` içinde, morfizmaları ise $M$'nin evreninde yaşar. Toplamsal $\mathbb{N}$ monoidi için Lean `SingleObj (Multiplicative ℕ)` yazar, çünkü `SingleObj`, `*` çarpımını kullanır. İki örnek daha, `Multiplicative (ZMod 3)` devirli grubu ve `X → X` fonksiyonlarının `Function.End X` monoididir.

$\mathcal{C}^{\mathrm{op}}$ karşıt kategorisi (@def:cat-opposite) `Cᵒᵖ`'dir. Nesneleri `C`'nin nesnelerinin bir kopyasıdır: `Opposite C` yapısı bir `X` nesnesini `op X` olarak sarmalar, `unop` ise sarmalı açar. Bir `f : X ⟶ Y` morfizması `f.op : op Y ⟶ op X` morfizmasını verir.

```lean
example (C : Type u) [Category.{v} C] (X : C) : unop (op X) = X := rfl
example (C : Type u) [Category.{v} C] {X Y : C} (f : X ⟶ Y) : op Y ⟶ op X := f.op
```

`rfl` ispatı iki tarafın tanım gereği eşit olduğu anlamına gelir. Karşıtın karşıtı, bir kopyanın kopyasıdır: `op (op X)`, `C`'nin değil, `Cᵒᵖᵒᵖ`'nin bir nesnesidir. `opOp C : C ⥤ Cᵒᵖᵒᵖ` funktörü ve `opOpEquivalence C` denkliği iki kategoriyi birbirine bağlar.

::: check chk:ctml-categories
1. `Category.{2, 3} C`'nin nesneleri ve morfizmaları hangi evrenlerde yaşar?
2. $k \circ (h \circ g)$'yi Lean'in gösterimiyle, en az parantezle yazın.
3. $\mathbb{N}$ ön sıralamasının kategorisindeki `f : (3 : ℕ) ⟶ 5` için `leOfHom f` neyi ispatlar?
:::
