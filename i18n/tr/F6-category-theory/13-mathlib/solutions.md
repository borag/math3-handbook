---
title: "Çözümler"
source: content/F6-category-theory/13-mathlib/solutions.md
source_hash: "e1011e95"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ctml-categories
1. Birinci düzey morfizmalarınkidir, bu yüzden `X ⟶ Y : Type 2` ve `C : Type 3`'tür.
2. `g ≫ h ≫ k`. Bu, `g ≫ (h ≫ k)` demektir, yani $(k \circ h) \circ g$'dir ve birleşme özelliği gereğince $k \circ (h \circ g)$'ye eşittir.
3. `3 ≤ 5` olduğunu ispatlar.
:::

::: answer chk:ctml-bundled
1. `GrpCat.{2} : Type 3` ve morfizmaları `Type 2` içinde yaşar.
2. `f.hom : R →+* S`, bir halka homomorfizması.
3. `R` tipinin kendisini verir. `(forget RingCat).obj (RingCat.of R) = R` eşitliği `rfl` ile sağlanır.
:::

::: answer chk:ctml-automation
1. `G ⋙ F`, yani kitabın $F \circ G$'si.
2. `foo_assoc : ∀ {Z'} (l : Z ⟶ Z'), f ≫ g ≫ l = h ≫ l`.
3. İki sabit funktör de `J`'nin her morfizmasını bir birim morfizmaya gönderir, bu yüzden kare `𝟙 X ≫ f = f ≫ 𝟙 Y` diye okunur. `Category.id_comp` ve `Category.comp_id` gereğince iki taraf da `f`'ye eşittir.
:::

::: answer chk:ctml-limits
1. `HasLimit F` ve `IsPullback fst snd f g` önermedir. `IsLimit t`, en çok bir elemanı olan bir veri tipidir.
2. Bir kesit, `F.obj j`'nin bir `x j` elemanıdır ve tek koşul, her zaman sağlanan `F.map (𝟙 j) (x j) = x j`'dir. Bu yüzden tepe nesnesi `F.obj j`'nin bir kopyasıdır.
3. `HasLimit F`'nin bir ispatı yalnızca bir limit konisinin var olduğunu söyler. Birini adlandırmak için Lean'in `Nonempty (LimitCone F)`'den bir eleman çıkarması gerekir ve bu `Classical.choice` ister.
:::

::: answer chk:ctml-adjunctions
1. `(𝟭 (Type u)).obj α ⟶ (GrpCat.free ⋙ forget GrpCat).obj α`. Açıldıktan sonra bu, tiplerin `α`'dan `FreeGroup α`'ya giden bir morfizmasıdır ve `a`'yı `FreeGroup.of a` üretecine gönderir.
2. `(yoneda.obj X').obj (op X)`, `unop (op X) ⟶ X'`, yani `X ⟶ X'`'dür.
3. `LocallySmall.{w} D` varsayımı. Kitabın kategorileri tanım gereğince yerel olarak küçüktür. Mathlib'de `D`'nin morfizmaları `Type w`'den daha büyük bir evrende yaşayabilir, bu yüzden varsayımın belirtilmesi gerekir.
:::

::: answer chk:ctml-library
1. $12$ dosyalık `Monad` klasöründedir.
2. `F.map (f ≫ g) = F.map f ≫ F.map g` eşitliğini yazdırır. Burada `F : C ⥤ D` bir funktör, `f : X ⟶ Y` ve `g : Y ⟶ Z` ise `C`'nin morfizmalarıdır.
3. `X Y : GrpCat` için `X ⟶ Y` tipi olarak. Terimleri, bir `X →* Y` homomorfizmasını sarmalayan `GrpCat.Hom X Y` tipindeki yapılardır.
:::

::: answer chk:ctml-project
1. $2 \lfloor 5/2 \rfloor = 4$ olduğundan $j = 5$'te $4 \to 5$ morfizmasıdır. $j = 6$'da $6$'nın birim morfizmasıdır.
2. Evet. $o(i) = 2i + 1$ olsun. O zaman ancak ve ancak $j < 2i + 2$, yani $j \le 2i + 1$ ise $\lfloor j/2 \rfloor \le i$ olur. Bu yüzden `half`'ın üst eşleniği $o$'dur ve `half` hem bir üst hem bir alt eşleniktir.
3. Her üçgen özdeşliği, bir ön sıralamanın kaynağı ve hedefi aynı olan iki morfizmasını eşitler ve `Preorder.subsingleton_hom` örneği gereğince bu morfizmaların tipinin en çok bir elemanı vardır.
:::

## Alıştırmalar

::: solution exr:ctml-assoc-check
Örtük argümanlar, nesnelerin `obj` tipi ile `W`, `X`, `Y` ve `Z` nesneleridir. Örnek argümanı `self : Category.{u_1, u_2} obj`, açık argümanlar ise `f`, `g` ve `h`'dir. `obj : Type u_2` olduğundan `u_2` düzeyi nesnelere, `u_1` ise morfizmalara aittir. Kitabın gösterimiyle eşitlik $h \circ (g \circ f) = (h \circ g) \circ f$ diye okunur.
:::

::: solution exr:ctml-preorder-instance
$\{0, 1, 2\}$ içindeki her $i \le j$ çifti için bir `i ⟶ j` morfizması vardır; yani $3$ birim morfizma ve $3$ tane daha, toplam $6$. Morfizma `homOfLE (by decide) : (0 : Fin 3) ⟶ 2`'dir. Bir `f : (2 : Fin 3) ⟶ 0` morfizması, yanlış olan `leOfHom f : 2 ≤ 0`'ı verirdi. $\{a, b\}$'nin $A \subseteq B$ alt kümeleri için her eleman ya iki kümede de değildir ya yalnızca $B$'dedir ya da ikisindedir, bu yüzden $3^2 = 9$ morfizma vardır.
:::

::: solution exr:ctml-op-op
`op (op X)` teriminin tipi `Cᵒᵖᵒᵖ`, `X`'in tipi ise `C`'dir. Lean'de bir eşitlik tek bir tipin iki terimini karşılaştırır, bu yüzden ifade daha ispata gelmeden reddedilir. `opOp C : C ⥤ Cᵒᵖᵒᵖ` funktörü `X`'i `op (op X)`'e, `f`'yi `f.op.op`'a gönderir; `opOpEquivalence C : Cᵒᵖᵒᵖ ≌ C` ise iki kategorinin denk olduğunu söyler. `αᵒᵖ` içinde bir `op a ⟶ op b` morfizması `α`'nın bir `b ⟶ a` morfizmasıdır, bu yüzden ancak ve ancak `b ≤ a` ise vardır: bu, ters sıralamanın kategorisidir.
:::

::: solution exr:ctml-forget-grp
Nesne, `G`'nin $4$ elemanlı bir tip olan taşıyıcısıdır; morfizma ise $0, 1, 2, 3$ kalanlarını $0, 1, 0, 1$'e gönderen fonksiyondur. İki `f f' : G ⟶ H` morfizmasının fonksiyonu aynıysa, homomorfizmaların genişleme ilkesi gereğince `f.hom = f'.hom` olur; `GrpCat.ofHom`, `hom`'u geri aldığından `f = f'` olur. Bu yüzden funktör sadıktır. Değeri `ZMod 2`'nin $1$'i olan sabit fonksiyon bir homomorfizma değildir, çünkü bir homomorfizma $0$ birimini $0$ birimine gönderir.
:::

::: solution exr:ctml-double-direct
```lean
def double2 : ℕ ⥤ ℕ where
  obj n := 2 * n
  map {m n} f := homOfLE (show 2 * m ≤ 2 * n by have := leOfHom f; omega)
```
`f : m ⟶ n` için `leOfHom f`, `m ≤ n`'yi ispatlar, `omega` taktiği `2 * m ≤ 2 * n`'yi ispatlar ve `homOfLE` onu bir morfizmaya dönüştürür. `map_id` ve `map_comp` alanları, ℕ ön sıralamasının kaynağı ve hedefi aynı olan morfizmaları arasındaki eşitliklerdir. Bunlar @prop:ctml-preorder-thin gereğince eşittir ve `cat_disch` bunu ispatlar.
:::

::: solution exr:ctml-iso-epi
```lean
example {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) [IsIso f] : Epi f :=
  ⟨fun g h w => by simpa using congrArg (inv f ≫ ·) w⟩
```
`w : f ≫ g = f ≫ h`'den, solda `inv f` ile bileşke almak `inv f ≫ f ≫ g = inv f ≫ f ≫ h` verir. `IsIso.inv_hom_id_assoc` adlı `simp` lemması `inv f ≫ f`'yi sadeleştirir ve geriye `g = h` kalır. Mathlib'de bu bir örnek olarak da vardır, bu yüzden `inferInstance` da onu ispatlar.
:::

::: solution exr:ctml-const-nat
Bileşenleri eşit olduğunda iki doğal dönüşüm eşittir. `constNat (𝟙 X) J`'nin ve `𝟙 _`'nin bileşenlerinin hepsi `𝟙 X`'tir. `constNat (f ≫ g) J`'nin ve `constNat f J ≫ constNat g J`'nin bileşenlerinin hepsi `f ≫ g`'dir. Bu yüzden `ext` iki eşitliği de ispatlar. Bunlar, `X`'i `X`'teki sabit funktöre ve `f`'yi `constNat f J`'ye gönderen bir `C ⥤ (J ⥤ C)` funktörünün iki aksiyomudur. Bu, Mathlib'in `Functor.const J` funktörüdür; `constNat`'ın tanımı onun nesnelerini zaten kullanır.
:::

::: solution exr:ctml-map-comp
```lean
example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z) :
    (F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g := by
  simp only [Functor.comp_map, Functor.map_comp]
```
Kitabın gösterimiyle: $(G \circ F)(g \circ f) = G(F(g \circ f)) = G(F(g) \circ F(f)) = G(F(g)) \circ G(F(f)) = (G \circ F)(g) \circ (G \circ F)(f)$.
:::

::: solution exr:ctml-reassoc-read
`F.map f ≫ α.app Y = α.app X ≫ G.map f`'nin iki tarafının sağda `h` ile bileşkesini alın ve parantezleri `Category.assoc` ile sağa taşıyın. `simp` normal biçimindeki bir terim `F.map f ≫ (α.app Y ≫ h)` içerir ve bunda `F.map f ≫ α.app Y` bir alt terim değildir. Bu yüzden yalın kare eşleşmez, `_assoc` biçimi ise eşleşir. $W$ üzerinde: $f, g, l$ yolu $0, 1, 2, 3$'ü $0, 1, 0, 1$ ve $0, 2, 0, 2$ üzerinden $0, 1, 0, 1$'e gönderir. $h, k, l$ yolu onları $0, 3, 6, 9$ ve $0, 2, 0, 2$ üzerinden $0, 1, 0, 1$'e gönderir.
:::

::: solution exr:ctml-floor
$\lfloor x \rfloor$ tabanı, en çok $x$ olan en büyük tam sayıdır. $n \le \lfloor x \rfloor$ ise $n \le \lfloor x \rfloor \le x$ olur. $n \le x$ ise $n$, en çok $x$ olan bir tam sayıdır, bu yüzden $n \le \lfloor x \rfloor$ olur. Mathlib'de bu `Int.gc_coe_floor`'dur ve eşleniklik `(Int.gc_coe_floor (α := ℚ)).adjunction`'dır. $n$'deki birim $n \le \lfloor n \rfloor = n$'dir; bu bir birim morfizmadır, dolayısıyla bir izomorfizmadır. $x$'teki kobirim $\lfloor x \rfloor \le x$'tir ve ancak ve ancak $x$ bir tam sayı ise bir izomorfizmadır. Taban fonksiyonu içermenin bir sol eşleniği değildir: $\lfloor 1/2 \rfloor \le 0$'dır ama $1/2 \not\le 0$'dır. Tavan fonksiyonu sol eşleniktir.
:::

::: solution exr:ctml-product-types
`pair X Y`'nin biçimi, `left` ve `right` olmak üzere iki nesneli, yalnızca birim morfizmaları olan ayrık kategoridir. Bir kesit, `left`'te `X`'in bir elemanı ve `right`'ta `Y`'nin bir elemanı olan bir ailedir; uyumluluk koşulu birim morfizmalar için sağlanır. Birebir örten fonksiyon bir `x` kesitini iki bileşeninin çiftine, bir çifti de geri aileye gönderir. Bu fonksiyon altında koninin bacakları iki izdüşümdür ve bacakları `a` ve `b` olan koninin yükseltmesi `w`'yi $(a(w), b(w))$ çiftine gönderir.
:::

::: solution exr:ctml-right-triangle
`forget GrpCat` için $U$ yazın. Özdeşlik $U(\varepsilon_G) \circ \eta_{UG} = 1_{UG}$ diye okunur; Lean'de ise şöyledir:
```lean
example (G : GrpCat.{u}) :
    GrpCat.adj.unit.app ((forget GrpCat).obj G) ≫ (forget GrpCat).map (GrpCat.adj.counit.app G)
      = 𝟙 _ :=
  GrpCat.adj.right_triangle_components G
```
Bir eleman üzerinde: $\eta_{UG}$, $g$'yi $G$ kümesi üzerindeki serbest grubun $1$ uzunluğundaki $g$ kelimesine gönderir; $\varepsilon_G$ ise bir kelimenin harflerini $G$ içinde çarpar. Bu yüzden o kelimeyi yine $g$'ye gönderir. Bileşke, taşıyıcının birim fonksiyonudur.
:::

::: solution exr:ctml-terminal-iso
İzomorfizma `IsTerminal.uniqueUpToIso h h' : T ≅ T'`'dür. `e e' : T ≅ T'` iki izomorfizma ise `h'.hom_ext` gereğince `e.hom = e'.hom` olur, çünkü ikisi de `T'`'ye giden birer morfizmadır; `hom`'u aynı olan iki izomorfizma da eşittir. `Type 0` içinde `Unit` ve `Fin 1` tiplerinin her birinin bir elemanı vardır. Bu yüzden her tipten bunların her birine tek bir fonksiyon gider ve izomorfizma birinin elemanını ötekinin elemanına gönderir.
:::

::: solution exr:ctml-yoneda
`F = yoneda.obj X'` için teorem `(yoneda.obj X ⟶ yoneda.obj X') ≃ (X ⟶ X')` verir. Fonksiyon, `𝟙 X : unop (op X) ⟶ X` ile `η ↦ η.app (op X) (𝟙 X)`'tir. `X = 1` ve `X' = 2` ile `Fin 3` için sağ taraf `1 ⟶ 2`'nin tek bir elemanı vardır. Solda, bir doğal dönüşümün her `op W`'de bir bileşeni vardır; bu, `W ⟶ 1`'den `W ⟶ 2`'ye bir fonksiyondur. `W ≤ 1` için iki tipin de tek bir elemanı vardır, `W = 2` için birincisi boştur, bu yüzden tek bir dönüşüm vardır. İki tarafın da tek bir elemanı vardır.
:::

::: solution exr:ctml-design
`[Group G]` örneği yarı paketlidir: `G` taşıyıcısı bir parametredir ve işlem örneğin içinde yaşar. `G : GrpCat` nesnesi paketlidir: tek bir terim taşıyıcıyı ve örneği tutar. `G →* H` tipi paketli bir morfizmadır: tek bir yapı fonksiyonu ve işlemi koruduğunun ispatlarını tutar. Paketli fonksiyonların bir bileşkesi, ispatıyla birlikte kurulan yeni bir yapıdır, yani `g.comp f`'dir; bu yüzden hiçbir sınıf aramasının $g \circ f$'nin bir homomorfizma olduğunu ispatlaması gerekmez. `M →ₗ[R] N` doğrusal dönüşümleri toplama altında bir değişmeli grup oluşturur, bu yüzden `ModuleCat R`'nin hom-tipleri, Bölüm 9'daki ön toplamsal kategorilerin ihtiyaç duyduğu yapıyı taşır. Bir kategorinin nesneleri tek bir tipin terimleridir; yarı paketli bir grup ise iki şeydir, bir tip ve bir örnektir. Bu yüzden bir gruplar kategorisi paketli biçime ihtiyaç duyar.
:::

::: solution exr:ctml-gaft
Kitabın ispatındaki $(X \downarrow G)$ virgül kategorisi Mathlib'de `StructuredArrow X G`'dir ve tamlığı, `D`'nin, `G`'nin koruduğu limitlerinden gelir. 2. adım, yani bir çözüm kümesinden ve bir çarpımdan bir zayıf başlangıç nesnesi, `has_weakly_initial_of_weakly_initial_set_and_hasProducts`'tır. 3. ve 4. adımlar, yani bütün endomorfizmaların ortak eşitleyicisinden bir başlangıç nesnesi, `hasInitial_of_weakly_initial_and_hasWideEqualizers`'tır. Her virgül kategorisinin bir başlangıç nesnesi bir evrensel oktur ve `isRightAdjointOfStructuredArrowInitials` bunları sol eşleniğe dönüştürür. Geniş eşitleyici, zayıf başlangıç nesnesinin endomorfizmalarıyla indislenir ve `HasLimitsOfSize.{w, w} D` yalnızca biçimleri `Type w` içinde yaşayan diyagramların limitlerini verir. Bu yüzden ispat, bu endomorfizmaların `Type w`'nin bir tipine karşılık gelmesine ihtiyaç duyar ve bunu `LocallySmall.{w} D` sağlar. Kitap aynı varsayımı, virgül kategorisinin tam ve yerel olarak küçük olduğu 1. adımda kullanır, çünkü kategorileri tanım gereğince yerel olarak küçüktür.
:::

::: solution exr:ctml-compute
Kitabın sabitlediği sürümde betik, `Limits`'in en üstünde $42$ dosya ve $12$ alt klasör yazdırır. En büyükleri $75$ dosyayla `Shapes`, $32$ dosyayla `Preserves` ve $18$ dosyayla `Types`'tır ve bütün sayıların toplamı $214$'tür. `Mathlib/Algebra/Category` klasöründe $154$ dosya vardır ve en büyük alt klasörleri $76$ dosyayla `ModuleCat`, $27$ dosyayla `Grp` ve $17$ dosyayla `Ring`'dir.
:::

::: solution exr:ctml-lean
Monotonluğun ispatı $m \le n$'yi $2m \le 2n$'ye götürür. `show`, hedefi, `fun n => 2 * n` fonksiyonu argümanlarına uygulanmış olarak ifade eder ve `omega` eşitsizliği ispatlar.

```lean
def double : ℕ ⥤ ℕ :=
  Monotone.functor (f := fun n : ℕ => 2 * n) (fun a b h => show 2 * a ≤ 2 * b by omega)

example : double.obj 3 = 6 := rfl
```
:::
