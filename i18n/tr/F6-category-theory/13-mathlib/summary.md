---
title: "Özet"
source: content/F6-category-theory/13-mathlib/summary.md
source_hash: "01699c87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Mathlib'de bir kategori, `C : Type u` için `Category.{v} C`'nin, morfizmaları `X ⟶ Y : Type v` olan bir örneğidir (@def:ctml-category). `𝟙 X` birim morfizmaları ve okların sırasıyla yazılan `f ≫ g` bileşkeleri vardır. Küçük kategorilerde `v = u`'dur; `Type u` gibi büyük kategorilerin nesneleri bir evren yukarıdadır.
- Bir ön sıralama, `homOfLE` ve `leOfHom` ile, ince bir kategoridir (@prop:ctml-preorder-thin). Bir monoid `SingleObj M`'yi verir; karşıt kategori ise `op` ve `unop` ile `Cᵒᵖ`'dir.
- Gruplar, halkalar, modüller ve uzaylar, `GrpCat`, `RingCat`, `ModuleCat R` ve `TopCat` gibi, nesneleri bir tipi bir örnekle paketleyen ve morfizmaları bir homomorfizmayı sarmalayan paketli kategoriler oluşturur (@def:ctml-bundled). `ConcreteCategory` sınıfı `f.hom`'u ve `forget` funktörünü verir.
- Funktörler ve doğal dönüşümler yapılardır. `cat_disch` taktiği, `Category.assoc` ve `Functor.map_comp` adlı `simp` lemmalarıyla ve `@[reassoc]` ile üretilen `_assoc` lemmalarıyla, aksiyomlarını varsayılan olarak ispatlar.
- Bir limit konisi `IsLimit` verisini taşır; `HasLimit F` ise bir önermedir ve `limit F` ondan seçilir (@def:ctml-has-limit). Tiplerin limitleri, `Types.limitCone` ile, kesitlerin tipleridir (@prop:ctml-types-limits).
- Bir eşleniklik, bir birimi, bir kobirimi ve üçgen özdeşlikleri olan bir yapıdır. Serbest grup eşlenikliği `GrpCat.adj` (@thm:ctml-free-group-adjunction), Yoneda lemması `yonedaEquiv`'dir (@thm:ctml-yoneda); genel eşlenik funktör teoremi ise ayrıca `D`'nin yerel olarak küçük olmasını ister.
- Kitabın sabitlediği sürümde `Mathlib/CategoryTheory` klasöründe $1140$ dosya vardır. Bölüm 8 ile 12 arasının adları `Monad`, `Preadditive`, `Abelian`, `Monoidal`, `Functor/KanExtension`, `Sites` ve `Mathlib/Topology/Sheaves` içindedir.
- Bir monoton fonksiyon `Monotone.functor` ile bir funktördür (@prop:ctml-functor-monotone), bir Galois bağlantısı ise `GaloisConnection.adjunction` ile bir eşlenikliktir (@thm:ctml-galois-adjunction). Üçgen özdeşlikleri `Subsingleton.elim` ile sağlanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f \gg g$ | bir kategorinin iki morfizmasının okların sırasıyla bileşkesi, önce soldaki, sonra sağdaki | @sec:ctml-categories |
