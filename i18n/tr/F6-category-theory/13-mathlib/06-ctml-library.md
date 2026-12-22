---
title: "Kütüphaneyi okumak"
source: content/F6-category-theory/13-mathlib/06-ctml-library.md
source_hash: "6da9cf52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım `Mathlib/CategoryTheory` klasörünün haritasını çıkarır, Bölüm 8 ile 12 arasının oradaki adlarını verir ve bir adın nasıl bulunacağını gösterir. Mathlib'in seçimlerinin kitabınkilerden farklı olduğu yerlerle biter.

## Klasörler

Kitabın sabitlediği sürümde `Mathlib/CategoryTheory` klasöründe $1140$ Lean dosyası vardır. Bunların $57$'si en üsttedir; `Iso.lean`, `NatTrans.lean`, `Equivalence.lean` ve `Yoneda.lean` bunların arasındadır. Öbürleri $60$ klasörü doldurur. @fig:ctml-folders içindeki resim en büyük klasörleri gösterir. Kısa bir betik her klasörün dosyalarını sayar.

```python
import os
from collections import Counter

root = "Mathlib/CategoryTheory"
count = Counter()
for folder, _, files in os.walk(root):
    top = os.path.relpath(folder, root).split(os.sep)[0]
    count[top] += sum(f.endswith(".lean") for f in files)
for name, n in count.most_common(15):
    print(n, name)
```

`"."` girişi en üstteki $57$ dosyayı toplar; öbür girişlerin her biri, alt klasörlerinin dosyalarıyla birlikte bir klasördür. Betik en üst düzeyi ve en büyük $14$ klasörü yazdırır.

::: figure fig:ctml-folders {fig=f6-ctml-folders width=0.95}
Kitabın sabitlediği sürümde Mathlib/CategoryTheory'nin en büyük $14$ klasörü, alt klasörler dâhil Lean dosyalarının sayısına göre. Limits'te $214$, Sites'ta $119$, Monoidal'da $100$ dosya vardır. Renkli çubuklar Bölüm 1, 2, 5, 6, 7, 9, 10, 11 ve 12'nin tanımlarını tutan klasörleri işaretler. $14$ klasörde birlikte $1140$ dosyanın $827$'si vardır.
:::

Bölüm 8 ile 12 arasının adları şu klasörlerdedir.

- *Monadlar* (Bölüm 8) `Monad` içindedir: `Monad.η` birimi ve `Monad.μ` çarpmasıyla `Monad` yapısı, `Monad.Algebra` cebirleri, `Kleisli` kategorisi ve bir eşlenikliğin `Adjunction.toMonad` monadı.
- *Abel kategorileri* (Bölüm 9) `Preadditive` ve `Abelian` içindedir: `Preadditive` ve `Abelian` sınıfları; `Limits.kernel` ve `Limits.cokernel` ise `Limits` içindedir.
- *Monoidal ve kapalı kategoriler* (Bölüm 10) `Monoidal` içindedir: `MonoidalCategory` sınıfı, `BraidedCategory` sınıfı ve $14$ dosyalık `Monoidal/Closed` alt klasöründe `MonoidalClosed` sınıfı ile `ihom` iç hom'u. En üstte bir `Closed` klasörü yoktur. Kartezyen kapalı bir kategori, `MonoidalClosed` olan bir `CartesianMonoidalCategory`'dir.
- *Kan genişlemeleri* (Bölüm 11) $13$ dosyalık `Functor/KanExtension` içindedir: `Functor.LeftExtension`, `Functor.IsLeftKanExtension` ve `Functor.lanAdjunction` eşlenikliği.
- *Demetler* (Bölüm 12), `GrothendieckTopology`'si olan bir kategori üzerindeki demetler için `Sites` içinde, bir uzay üzerindeki demetler için ise $30$ dosyalık `Mathlib/Topology/Sheaves` içindedir: `TopCat.Sheaf` ve `TopCat.Presheaf.stalk`.

## Bir ad bulmak

`#check` komutu bir adın tipini örtük argümanlarıyla birlikte yazdırır. Adın önünde `@` olduğunda ifadeyi, yeni `u_1` ve `u_2` evren adlarıyla, tek bir ∀-formülü olarak yazdırır.

```lean
#check @Category.assoc
```

Lean aksiyomun ifadesiyle yanıt verir: `W X Y Z` nesneleri ve `f`, `g` ve `h` morfizmaları için `(f ≫ g) ≫ h = f ≫ g ≫ h` eşitliği. `exact?` taktiği kütüphanede hedefi kapatan bir terim arar ve onu yazdırır. Bağlamda ℕ ön sıralamasının bir `f : m ⟶ n` morfizması varken `m ≤ n` hedefini alın. O zaman @prop:ctml-preorder-thin önermesindeki `leOfHom f` gibi bir ispat bulur; `f.le` takma adını da yazdırabilir.

Adlar kurallara uyar, bu yüzden çoğu zaman tahmin edilebilirler. Bir teorem, ifadesine göre, küçük harflerle ve alt çizgilerle adlandırılır: `Functor.map_comp`, `map`'in `comp`'u koruduğunu söyler; `limit.hom_ext` ise `limit F`'ye giden morfizmaların genişleme ilkesidir. Bir yapının ya da sınıfın adı, `IsLimit` ya da `HasLimit` gibi, büyük harfle başlar. `_assoc` ile biten bir ad `@[reassoc]`'tan gelir. İçinde `Iso` olan bir ad bir `X ≅ Y` izomorfizması hakkındadır; bu, @def:cat-isomorphism için Mathlib'in yapısıdır.

## Mathlib'in kitaptan ayrıldığı yerler

1. *Hom-kümeleri bir evrende yaşar.* Kitap yerel olarak küçük kategoriler ister; bunlarda her $\operatorname{Hom}(X, Y)$ bir kümedir. Mathlib, her `X ⟶ Y`'nin, kategoriyle birlikte sabitlenen tek bir `Type v` evreninde yaşamasını ister. Kitabın kümesi `Type v`'nin bir tipi olur ve `LocallySmall.{w}` sınıfı bir kategoriyi başka bir evrenle karşılaştırır.
2. *Tiplerin morfizmaları sarmalanmıştır.* `Type u`'nun morfizmaları fonksiyonların kendileri değil, `↾f` ile yapılan, fonksiyonların çevresindeki bir `TypeCat.Hom` yapısının terimleridir (@sec:ctml-categories).
3. *Nesneler paketlidir.* Kitabın $\mathsf{Grp}$'sinin nesneleri gruplardır. Mathlib'de nesneleri `GrpCat` tipindeki yapılardır, morfizmaları homomorfizmaları sarmalar ve paketsiz kütüphaneye geçiş `GrpCat.of`, `f.hom` ve `GrpCat.ofHom` üzerinden yapılır (@sec:ctml-bundled).
4. *Bileşkeler okların sırasıyla gider.* Kitabın $g \circ f$'si `f ≫ g`, kitabın funktörler için $G \circ F$'si `F ⋙ G`'dir.
5. *Varlık veriden ayrıdır.* Kitap “bir limit” der, sonra tek bir izomorfizma farkıyla tek olan “limit”ten söz eder. Mathlib `HasLimit F` önermesini `IsLimit` verisinden ayırır ve `limit F` bir seçimdir (@sec:ctml-limits).

Bunların hiçbiri kitabın bir teoremini değiştirmez. Bir ifadenin nasıl yazıldığını değiştirirler ve Lean'deki ispatların, kitabın örtük bıraktığı evrenleri, sarmalayıcıları ve seçimleri ele almasını gerektirirler.

::: check chk:ctml-library
1. Kitabın sabitlediği sürümde Bölüm 8'in tanımları hangi klasördedir ve bu klasörde, alt klasörler dâhil, kaç dosya vardır?
2. `#check @Functor.map_comp` ne yazdırır? Sözcüklerle söyleyin.
3. $X$ ve $Y$ grupları için kitabın $\operatorname{Hom}(X, Y)$'si Mathlib'de nasıl görünür?
:::
