---
title: "Paketli kategoriler"
source: content/F6-category-theory/13-mathlib/02-ctml-bundled.md
source_hash: "7b222b6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Mathlib'de grupların, halkaların, modüllerin ve uzayların kategorilerini kurar. Her nesne bir tipi yapısıyla birlikte paketler ve her morfizma bir homomorfizmayı sarmalar. Kısım sonra bu sarmalamanın bir ispatta neye mal olduğunu gösterir.

## Paketli nesneler

Mathlib'in çoğu, gruplar hakkındaki olguları *yarı paketli* biçimde ifade eder: `[Group G]` örneği olan bir `G` tipi ve bir `φ : G →* H` homomorfizması. Bir kategorinin nesneleri tek bir tipin terimleridir, bu yüzden bir gruplar kategorisi için terimleri gruplar olan tek bir tip gerekir. Mathlib her grubu bir yapıya paketler.

```lean
structure GrpCat : Type (u + 1) where
  (carrier : Type u)
  [str : Group carrier]

structure GrpCat.Hom (A B : GrpCat.{u}) where
  hom' : A →* B
```

`str`'nin çevresindeki köşeli parantezler grup yapısını bir örnek yapar, böylece Lean onu kendisi bulur. Bir `G : GrpCat` nesnesi bir tip olarak, yani taşıyıcısı olarak kullanılır ve `GrpCat.of M`, `[Group M]` örneği olan bir `M` tipini paketler. Bir `f : G ⟶ H` morfizması tek alanlı bir yapıdır. `f.hom` fonksiyonu `G →* H` homomorfizmasını verir ve `GrpCat.ofHom φ`, bir `φ : M →* N` homomorfizmasını `GrpCat.of M ⟶ GrpCat.of N` morfizması olarak sarmalar.

::: definition def:ctml-bundled (Paketli kategori)
Tipler üzerinde, gruplar, halkalar ya da topolojik uzaylar gibi bir yapı sınıfı, homomorfizmalarıyla birlikte verilsin. Nesneleri, bir tipi sınıfın bir örneğiyle birlikte paketleyen yapılar, morfizmaları ise sınıfın bir homomorfizmasını sarmalayan yapılar olan kategoriye bu sınıfın **paketli kategori**si (bundled category) denir.
:::

::: lean def:ctml-bundled
:::

`GrpCat.{u}` tipi `Type (u + 1)` içinde, morfizmaları ise `Type u` içinde yaşar, bu yüzden `GrpCat`, `Type u` gibi bir büyük kategoridir. Mathlib'de herhangi bir `c` sınıfı için, bir `α` tipi ve bir `str : c α` örneği olan genel bir `Bundled c` yapısı da vardır. Bu kısmın kategorileri bu örüntüyü, her biri kendi yapısıyla, tekrarlar. @fig:ctml-bundled içindeki resim `GrpCat`'in bir nesnesini ve bir morfizmasını çizer.

::: figure fig:ctml-bundled {fig=f6-ctml-bundled width=0.95}
`GrpCat` paketli kategorisi. Solda: `GrpCat.of (Multiplicative (ZMod 4))` nesnesi; $4$ modülündeki $4$ kalanın tipini ve onun üzerindeki `Group` örneğini tutan bir yapı. Sağda: ondan `GrpCat.of (Multiplicative (ZMod 2))`'ye giden bir morfizma; $2$ modülüne indirgeyen homomorfizmayı tutan bir yapı. Homomorfizma $0, 1, 2, 3$ kalanlarını $0, 1, 0, 1$'e gönderir ve $16$ çiftin hepsinde işlemi korur.
:::

Aynı örüntü Bölüm 1 ve 2'deki kategorileri verir.

| Kategori | Nesneler | Bir morfizmanın alanı |
| --- | --- | --- |
| `GrpCat` | gruplar | `hom' : A →* B` |
| `AddCommGrpCat` | `+` ile yazılan değişmeli gruplar | `hom' : A →+ B` |
| `RingCat` | halkalar | `hom' : R →+* S` |
| `ModuleCat R` | bir `R` halkası üzerindeki modüller | `hom' : M →ₗ[R] N` |
| `TopCat` | topolojik uzaylar | `hom' : C(X, Y)` |

Yani değişmeli gruplar `AddCommGrpCat` kategorisini, halkalar `RingCat` kategorisini, uzaylar da, uzayların homomorfizmaları olarak `C(X, Y)` sürekli dönüşümleriyle, `TopCat` kategorisini oluşturur. İşte `hom'` alanından okunan üç olgu.

```lean
example (G H : GrpCat) (f : G ⟶ H) : G →* H := f.hom
example (R S : RingCat) (f : R ⟶ S) : R →+* S := f.hom
example (X Y : TopCat) (f : X ⟶ Y) : Continuous f := f.hom.continuous
```

## Somut kategoriler ve unutkan funktör

Bu kategorilerin her biri bir [[concrete-category|somut kategoridir]] (@def:fnt-concrete): nesnelerinin elemanları vardır ve morfizmaları fonksiyonlardır. Mathlib bunu bir sınıfla kaydeder.

```lean
class ConcreteCategory (C : Type u) [Category.{v} C]
    (FC : outParam <| C → C → Type*) {CC : outParam <| C → Type w}
    [outParam <| ∀ X Y, FunLike (FC X Y) (CC X) (CC Y)] where
  (hom : ∀ {X Y}, (X ⟶ Y) → FC X Y)
  (ofHom : ∀ {X Y}, FC X Y → (X ⟶ Y))
```

Sınıfın burada kesilen geri kalanı, `hom` ile `ofHom`'un birbirinin tersi olduğunu ve `hom`'un birim morfizmaları ve bileşkeleri fonksiyonların birimlerine ve bileşkelerine gönderdiğini söyler. Burada `FC X Y` homomorfizmaların tipidir, gruplar için `X →* Y`'dir; `FunLike` ise bir homomorfizmanın elemanlara uygulandığını söyler. `ConcreteCategory GrpCat (· →* ·)` örneği `hom f` olarak `f.hom`'u alır. O zaman [[forgetful-functor|unutkan funktör]] bütün somut kategoriler için tek bir tanımdır.

```lean
abbrev forget : C ⥤ Type w where
  obj X := ToType X
  map f := ↾f
```

`ToType X` nesnesi `X`'in elemanlarının tipidir ve `↾f` morfizması `f`'nin fonksiyonudur. Yani `forget GrpCat : GrpCat ⥤ Type u` bir grubu taşıyıcısına, bir morfizmayı da fonksiyonuna gönderir. Aynı tanım `forget RingCat` ve `forget TopCat`'i verir.

## Sarmalayıcıların bedeli

Grupların bir `f : G ⟶ H` morfizması ve `x y : G` için `f x` ifadesi üç katmandan geçer. `G` grubu taşıyıcısının yerine, `f` ise `f.hom` homomorfizmasının yerine geçer; homomorfizma da fonksiyonunun yerine geçer. Lean bu üç dönüştürmeyi kendisi ekler ve sıradaki satırlar `f`'nin çarpımları koruduğunu kontrol eder.

```lean
example (G H : GrpCat) (f : G ⟶ H) (x y : G) : f (x * y) = f x * f y := by simp
example (G H : GrpCat) (f : G ⟶ H) (x y : G) : f (x * y) = f x * f y := map_mul f.hom x y
example (G H : GrpCat) (f : G ⟶ H) (x : G) : (forget GrpCat).map f x = f x := rfl
```

`simp` taktiği dönüştürmeleri açar ve `map_mul` lemmasını kullanır. İkinci ispat `f.hom`'un kendisini adlandırır, çünkü `map_mul`, `GrpCat`'in morfizmaları hakkında değil, homomorfizmalar hakkında bir lemmadır. Üçüncü satır, unutkan funktörün hiçbir şeyi değiştirmediğini gösterir: aynı fonksiyonu geri verir. Bedel, paketsiz kütüphanenin bir lemması bir kategorinin morfizmasıyla karşılaştığında ortaya çıkar. İspatın `f.hom` üzerinden geçmesi ya da bunu `simp`'e bırakması gerekir. Aynı nedenle bir `f ≫ g` bileşkesi, `ConcreteCategory.comp_apply` alanından ispatlanan `comp_apply` adlı `simp` lemmasıyla `(f ≫ g) x = g (f x)` olarak uygulanır.

::: check chk:ctml-bundled
1. `GrpCat.{2}`'nin tipi nedir ve morfizmaları hangi evrende yaşar?
2. `RingCat` içindeki `f : R ⟶ S` için `f.hom`'un tipi nedir?
3. Bir `R` halkası için `(forget RingCat).obj (RingCat.of R)` ne verir?
:::
