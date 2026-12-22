---
title: "Mathlib'de limitler"
source: content/F6-category-theory/13-mathlib/04-ctml-limits.md
source_hash: "e043b3f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Bölüm 5'teki limitleri Mathlib'de okur. Mathlib, veri olarak verilen bir limiti, önerme olarak bir limitin var olduğu olgusundan ayırır. Kısım ikisini de, tiplerin limitlerini ve geri çekme karelerini gösterir.

## Koniler ve limit konileri

Bu kısmın adları `CategoryTheory.Limits` ad alanında yaşar. `C` içinde `J` biçimli bir diyagram bir `F : J ⥤ C` funktörüdür ve bir [[cone-over-diagram|koni]] (@def:lim-cone), bir tepe nesnesi ve bir doğal dönüşümü olan bir yapıdır.

```lean
structure Cone (F : J ⥤ C) where
  pt : C
  π : (Functor.const J).obj pt ⟶ F
```

Tepe nesnesi `t.pt`, `F.obj j`'ye giden bacak ise `t.π.app j`'dir. Bir limit konisi (@def:lim-limit), evrensel özelliği olan bir konidir ve Mathlib evrensel özelliği veri olarak saklar.

```lean
structure IsLimit (t : Cone F) where
  lift : ∀ s : Cone F, s.pt ⟶ t.pt
  fac : ∀ (s : Cone F) (j : J), lift s ≫ t.π.app j = s.π.app j := by cat_disch
  uniq : ∀ (s : Cone F) (m : s.pt ⟶ t.pt) (_ : ∀ j : J, m ≫ t.π.app j = s.π.app j), m = lift s := by
    cat_disch
```

Bir `h : IsLimit t` terimi, her `s` konisi için bir `h.lift s` morfizması, onun bacaklarla değişmeli olduğunun `fac` ispatını ve böyle tek morfizma olduğunun `uniq` ispatını tutar. `uniq`, `lift`'i belirlediğinden `IsLimit t`'nin iki terimi eşittir ve Mathlib'de `Subsingleton (IsLimit t)` örneği vardır. Aynısı son nesneler için de geçerlidir: `IsTerminal T` boş diyagramın bir limitidir ve `IsTerminal.uniqueUpToIso`, @prop:lim-terminal-unique önermesindeki, iki son nesne arasındaki izomorfizmayı verir.

## `HasLimit` önermesi

Bir limitin varlığı bir önermedir.

::: definition def:ctml-has-limit (HasLimit)
Bir `F : J ⥤ C` funktörü için `HasLimit F` önermesi, `F`'nin bir limit konisinin var olduğunu söyler. Alanı `exists_limit : Nonempty (LimitCone F)`'tir; burada bir `LimitCone F`, `IsLimit`'in bir terimiyle birlikte bir konidir.
:::

::: lean def:ctml-has-limit
:::

Bir önermenin ispatı veri taşımaz, bu yüzden `HasLimit F`'nin bir ispatı hangi limit olduğunu söylemez. O zaman Mathlib seçim aksiyomuyla bir tane seçer: `getLimitCone F`, `Classical.choice HasLimit.exists_limit`'tir. Seçilen koninin tepe nesnesi `limit F`, bacakları `limit.π F j`'dir. Bir `c` konisinden ona giden morfizma `limit.lift F c : c.pt ⟶ limit F`'dir. `limit.hom_ext` lemması, her `j` için `f ≫ limit.π F j = f' ≫ limit.π F j` olduğunda iki `f f' : X ⟶ limit F` morfizmasının eşit olduğunu söyler. Bu, @def:lim-limit tanımındaki evrensel özelliğin teklik parçasıdır, bir ispatın kullandığı biçimde. @fig:ctml-limits içindeki resim iki biçimi yan yana koyar.

::: figure fig:ctml-limits {fig=f6-ctml-limits width=0.95}
Tipler kategorisinde $X = \{0, 1\}$ ile $Y = \{0, 1, 2\}$'nin çarpımı için, `IsLimit` verisi ve karşısında `HasLimit` önermesi. Solda: tepe nesnesi $X \times Y$ olan $t$ konisi için `IsLimit t`'nin bir terimi. Bu terim her $s$ konisinin yükseltmesini tutar; resimde, tepe nesnesi $\{0, 1, 2, 3\}$ ve bacakları $n \mapsto n \bmod 2$ ile $n \mapsto n \bmod 3$ olan koni için gösterilmiştir. Yükseltme $0, 1, 2, 3$'ü $(0, 0), (1, 1), (0, 2), (1, 0)$'a gönderir ve bacaklarla değişmeli olan tek fonksiyon budur. Sağda: `HasLimit F`'nin bir ispatı veri tutmaz ve `limit F`, `Classical.choice` ile seçilen bir koninin tepe nesnesidir.
:::

İki biçim iki amaca hizmet eder. Aşağıdaki tiplerin limiti gibi, limitini adlandıran bir inşa `IsLimit` verir ve hesap yapar. Yalnızca herhangi bir limite ihtiyaç duyan bir teorem `HasLimit`'i varsayar, sonra `limit F`, `limit.lift` ve `limit.hom_ext` ile çalışır. Bir kategorinin belirli bir büyüklükteki bütün limitlerinin olması `HasLimitsOfSize.{v₁, u₁} C` sınıfıyla ifade edilir. Bu sınıf, `J : Type u₁` ve morfizmaları `Type v₁` içinde olmak üzere her `F : J ⥤ C` için `HasLimit F` ister. `HasLimits C` sınıfı, `J`'nin ve morfizmalarının, `C`'nin morfizmalarının evreninde yaşadığı durumdur.

## Tiplerin limitleri

@prop:lim-set gereğince bir küme diyagramının limiti, uyumlu ailelerinin kümesidir. Mathlib bu limiti tipler için kurar.

::: proposition prop:ctml-types-limits (Tiplerin limitleri)
`J : Type v` bir kategori ve `F : J ⥤ Type (max v u)` bir funktör olsun. `Types.limitCone F` konisinin tepe nesnesi, `x j : F.obj j` olan `x` ailelerinin `F.sections` tipidir. Böyle bir aile her `f : j ⟶ j'` için `F.map f (x j) = x j'` eşitliğini sağlar. Bacakları `x ↦ x j` fonksiyonlarıdır. `Types.limitConeIsLimit F` gereğince bu bir limit konisidir.
:::

::: proof
Bir `s` konisi ve tepe nesnesinin bir `v` elemanı için yükseltme, `v`'yi `j ↦ s.π.app j v` ailesine gönderir. Aile `s.π`'nin doğallığı gereğince uyumludur ve yükseltme, tanımı gereğince bacaklarla değişmelidir. Bacaklarla değişmeli olan bir `m` morfizması için her `j`'de `(m v) j = s.π.app j v` olur, bu yüzden `m` yükseltmedir. Bu, @prop:lim-set ispatıdır ve `Types.limitConeIsLimit`'in tanımı onu izler.
:::

::: lean prop:ctml-types-limits
:::

`max v u` evreni, `J` biçiminin diyagramın tiplerinden daha aşağıdaki bir evrende yaşamasına izin verir. Aynı dosyadaki bir örnekle `Type u` kategorisinin bütün limitleri vardır ve `example : HasLimits (Type u) := inferInstance` satırı bunu kontrol eder. İşte tiplerin üç limiti.

1. *Çarpımlar.* `X Y : Type u` için `pair X Y` funktörünün biçimi, iki nesneli ayrık kategoridir. Bir kesit, `X`'in bir elemanı ile `Y`'nin bir elemanıdır, bu yüzden `(Types.limitCone (pair X Y)).pt`, `X` ile `Y`'nin bir çarpımıdır.
2. *Bir son tip.* Boş diyagramın tek bir kesiti, yani boş aile vardır. Bu yüzden limiti tek elemanlı bir tip, yani `Type u`'nun bir son nesnesidir.
3. *Geri çekmeler.* `f : X ⟶ Z` ve `g : Y ⟶ Z` için kospanın kesitleri $f(x) = z = g(y)$ olan $(x, y, z)$ üçlüleridir; bu, @ex:lim-pullbacks örneğindeki geri çekmedir.

## Geri çekme kareleri

Geri çekmeler için Mathlib'de, önceden çizilmiş bir kare hakkında bir önerme de vardır.

```lean
structure IsPullback {P X Y Z : C} (fst : P ⟶ X) (snd : P ⟶ Y) (f : X ⟶ Z) (g : Y ⟶ Z) : Prop
    extends CommSq fst snd f g where
  isLimit' : Nonempty (IsLimit (PullbackCone.mk _ _ w))
```

`IsPullback fst snd f g` ifadesi, `CommSq` ile karenin değişmeli olduğunu ve konisinin bir limit olduğunu söyler. `isLimit'` alanı `IsLimit` verisini `Nonempty` ile sarmalar, böylece `IsPullback` bir önerme olur. Böyle bir ifade, @prop:lim-pasting yapıştırma lemmasındaki gibi, verilerin taşıdığı seçimler olmadan aktarılabilir ve birleştirilebilir.

::: check chk:ctml-limits
1. `IsLimit t`, `HasLimit F` ve `IsPullback fst snd f g`'den hangileri önermedir?
2. Tipler kategorisinde, `J`'nin tek bir nesnesi ve yalnızca onun birim morfizması varsa `Types.limitCone F`'nin tepe nesnesi nedir?
3. `limit F` neden seçim aksiyomuna ihtiyaç duyar?
:::
