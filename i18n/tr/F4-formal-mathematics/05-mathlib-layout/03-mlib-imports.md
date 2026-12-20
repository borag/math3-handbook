---
title: İçe aktarmalar ve içe aktarma çizgesi
source: content/F4-formal-mathematics/05-mathlib-layout/03-mlib-imports.md
source_hash: "03c7c7c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Lean dosyası, bir bildirimi ancak o bildirimi bildiren dosya doğrudan ya da başka dosyalar yoluyla içe aktarılmışsa kullanabilir. Önceki bölümlerdeki `import Mathlib` satırı, kütüphanenin 8712 dosyasının her birini içe aktaran `Mathlib.lean` dosyasını içe aktarır. Bu kısımda tek bir dosyanın içe aktarmalarına, bütün dosyaların içe aktarmalarının oluşturduğu çizgeye ve bir içe aktarmanın neye mal olduğuna bakıyoruz.

## Bir dosyanın başlığı

A1'deki doğrusal dönüşümler için rank-sıfırlık teoremi, `Mathlib/LinearAlgebra/FiniteDimensional/Lemmas.lean` dosyasının 173. satırındaki `LinearMap.finrank_range_add_finrank_ker` teoremidir. Dosya şu satırlarla başlar.

```text
/-
Copyright (c) 2019 Chris Hughes. All rights reserved.
Released under Apache 2.0 license as described in the file LICENSE.
Authors: Chris Hughes
-/
module

public import Mathlib.LinearAlgebra.Dimension.DivisionRing
public import Mathlib.LinearAlgebra.Dimension.FreeAndStrongRankCondition
public import Mathlib.LinearAlgebra.FiniteDimensional.Basic
public import Mathlib.Tactic.IntervalCases

/-!
# Finite-dimensional vector spaces

This file contains some further development of finite-dimensional vector spaces, their dimensions,
and linear maps on such spaces.

Definitions are in `Mathlib/LinearAlgebra/FiniteDimensional/Defs.lean`
and results that require fewer imports are in `Mathlib/LinearAlgebra/FiniteDimensional/Basic.lean`.
-/

@[expose] public section

assert_not_exists Monoid.exponent Module.IsTorsion
```

Mathlib'in her dosyası bu biçimdedir. Bir yorum, telif hakkını, lisansı ve yazarları verir. `module` sözcüğü, dosyanın Lean'in modül sistemini kullandığını söyler: bildirimler, herkese açık olarak işaretlenmedikçe özeldir ve `public section` kendisinden sonra gelen bütün bildirimleri herkese açık yapar. `@[expose]` özniteliği, başka dosyaların tanımları açabilmesini de sağlar. Bir `public import`, içe aktarılan bildirimleri bu dosyayı içe aktaran her dosyaya iletir. Düz bir `import` ise onları yalnızca bu dosya için tutar. `/-!` ile başlayan yorum modülü belgeler ve webdeki belge sayfaları bu yorumlardan üretilir.

Son satır bir testtir. `assert_not_exists` komutu, adını verdiği bildirimler kapsamdaysa başarısız olur. Burada, dosyanın bir monoidin üssüne ya da burulma modüllerine bağlı olmaması gerektiğini söyler. Başka bir yerde yapılan ve böyle bir içe aktarma ekleyen bir değişiklik bu satırı başarısız kılar ve değişikliği yapan kişi, dosyanın içe aktarılmasının daha pahalı hâle geldiğini görür.

## İçe aktarma çizgesi

::: definition def:mlib-import-graph (İçe aktarma çizgesi) {lean="none: a graph made from the headers of the files, not a declaration"}
Bir kütüphanenin **içe aktarma çizgesi** (import graph), her dosya için bir köşesi olan ve $a$ dosyası $b$ dosyasını içe aktardığında $a \to b$ ayrıtı bulunan yönlü çizgedir. Lean, bir döngüyü kapatan içe aktarmayı reddeder, bu yüzden çizgede döngü yoktur. Bir dosyanın *derinliği*, kütüphanenin hiçbir dosyasını içe aktarmıyorsa $0$'dır, aksi hâlde içe aktardığı dosyaların en büyük derinliğinin bir fazlasıdır.
:::

Lean'in kendi dosyaları gibi kütüphane dışından yapılan içe aktarmalar köşe değildir. Bir dosya, çizgede bir yolla ulaşabildiği dosyaların bildirimlerini kullanabilir. Çizgede döngü olmadığı için derinlik iyi tanımlıdır ve doğrudan bir anlamı vardır.

::: proposition prop:mlib-depth (Derinlik en uzun yoldur) {lean="none: a fact about finite graphs, used here for files"}
Döngüsü olmayan sonlu bir yönlü çizgede, bir $a$ köşesinin derinliği, $a$'dan başlayan bir yolun en büyük uzunluğudur. Her $a \to b$ ayrıtı için $a$'nın derinliği $b$'nin derinliğinden büyüktür.
:::

::: proof
Döngüsü olmayan bir çizgede bir yol hiçbir köşeye iki kez uğramaz. Bu yüzden $a$'dan başlayan bir yolun ayrıt sayısı çizgenin köşe sayısından azdır ve $a$'dan başlayan en uzun bir yol vardır. Onun uzunluğu $\ell(a)$ olsun. $\ell(a)$ üzerinde tümevarım kullanalım. $\ell(a) = 0$ ise $a$'dan çıkan ayrıt yoktur ve derinliği $0$'dır. Aksi hâlde her $a \to b$ ayrıtı ve ardından $b$'den başlayan en uzun bir yol, $a$'dan başlayan bir yoldur, dolayısıyla $\ell(b) + 1 \le \ell(a)$ olur. $a$'dan başlayan en uzun bir yol bir $a \to b$ ayrıtıyla başlar ve sonra $b$'den başlayan bir yolla sürer, dolayısıyla bu $b$ için $\ell(a) \le \ell(b) + 1$ olur. Bu nedenle $\ell(a)$, $a \to b$ ayrıtları üzerinden $\ell(b) + 1$ değerlerinin en büyüğüdür ve böyle her $b$ için $\ell(b) < \ell(a)$ olur. Tümevarımla $\ell(b)$, $b$'nin derinliğidir, dolayısıyla tanım gereği $\ell(a)$, $a$'nın derinliğidir. İkinci iddia, $\ell(b) + 1 \le \ell(a)$ eşitsizliğidir.
:::

Derinlik, bir derleme için önemlidir. Bir dosya ancak içe aktardığı bütün dosyalardan sonra derlenebilir. Bu yüzden yeterli çekirdek varsa derinliği $d$ olan dosyalar, daha küçük derinlikli dosyalardan sonra aynı anda derlenir. En büyük derinlik, birbiri ardına derlenmesi gereken en uzun dosya zincirinin uzunluğudur.

## Çizgeyi saymak

`examples/F4/mathlibstats` programı bir Mathlib kopyasını okur ve içe aktarma çizgesini hesaplar. Programın `Imports` fonksiyonu her dosyanın başlığını okur: yorumları ve `module`, `public` ile `meta` sözcüklerini atlar, içe aktarma olmayan ilk satırda durur. Sonra her dosya bir kez ziyaret edilir: derinliği, içe aktardığı dosyaların derinliklerinden hesaplanır, sonra saklanır. Henüz ziyaret edilirken yeniden karşılaşılan bir dosya bir döngü üzerindedir.

::: algorithm alg:mlib-count (İçe aktarma çizgesinde derinlikler)
1. girdi: her biri kendi içe aktarmalarıyla birlikte, bir kütüphanenin dosyaları
2. derinliği henüz bilinmeyen her $a$ dosyası için $a$'yı ziyaret edin
3. $a$'yı ziyaret etmek: $a$'yı meşgul olarak işaretleyin ve $d \leftarrow 0$ olsun
4. | $a$'nın kütüphane dosyası olan her $b$ içe aktarması için
5. | | $b$'nin derinliği bilinmiyorsa ve $b$ meşgulse durun: içe aktarmalarda döngü var
6. | | $b$'nin derinliği bilinmiyorsa $b$'yi ziyaret edin
7. | | $d \leftarrow \max(d, \operatorname{depth}(b) + 1)$ olsun
8. | $\operatorname{depth}(a) \leftarrow d$ olarak belirleyin
:::

Her dosya bir kez ziyaret edilir ve her içe aktarmaya bir kez bakılır, bu yüzden süre dosya sayısı artı içe aktarma sayısıyla orantılıdır. Go ile:

```go file=examples/F4/mathlibstats/mathlibstats.go region=depth
// Depths gives each file its depth in the import graph: 0 for a file that
// imports no file of the library, and otherwise one more than the largest
// depth of the files that it imports. Imports from outside the library,
// such as Lean itself, do not count.
func Depths(files map[string]*File) (map[string]int, error) {
    depth := map[string]int{}
    busy := map[string]bool{}
    var visit func(m string) (int, error)
    visit = func(m string) (int, error) {
        if d, ok := depth[m]; ok {
            return d, nil
        }
        if busy[m] {
            return 0, fmt.Errorf("import cycle through %s", m)
        }
        busy[m] = true
        d := 0
        for _, im := range files[m].Imports {
            if _, ok := files[im]; !ok {
                continue
            }
            e, err := visit(im)
            if err != nil {
                return 0, err
            }
            d = max(d, e+1)
        }
        depth[m] = d
        return d, nil
    }
    for m := range files {
        if _, err := visit(m); err != nil {
            return nil, err
        }
    }
    return depth, nil
}
```

Programın testleri, onu dört dosyalı küçük bir `tiny` kütüphanesinde test eder. Bu kütüphanede içe aktarmalar bir elmas oluşturur: altta `Logic.Basic`, onun üstünde `Order.Basic` ve `Algebra.Group`, en üstte ikisini de içe aktaran `Algebra.Order`. Derinlikler 0, 1, 1 ve 2'dir. En üst dosyanın derinliği 3 değil 2'dir, çünkü iki yol alttaki dosyayı paylaşır.

`TestMathlib` testi aynı kodu sabitlemedeki kopya üzerinde çalıştırır. Bir içe aktarma yalnızca iki dosya da kütüphanedeyse sayılır. Test şu sayıları buldu:

```text
files 8712, lines 2368060, imports 23893
mean depth 77.7, deepest Mathlib.NumberTheory.ModularForms.DimensionFormulas.LevelOne at 178
depth of Mathlib.LinearAlgebra.FiniteDimensional.Lemmas 85, files it needs 1394
```

Bir dosya ortalama olarak kütüphaneden üçten az içe aktarma yapar ama zincirler uzundur. @fig:mlib-import-depth her derinlikte kaç dosya olduğunu gösteriyor. Derinlik 6'nın altında, çoğu linter olan 41 `Tactic`, `Lean` ve `Util` dosyası vardır. Derinlik 6'da, linter'ları içe aktaran `Mathlib.Init` bulunur ve böylece onun üstündeki her dosyada linter'lar bulunur. Yalnızca `Mathlib.Init`'i içe aktaran 193 dosya, bunların 109'u taktik, derinlik 7'deki sivri tepeyi oluşturur. Kütüphanenin yarısı derinlik 54 ile derinlik 98 arasındadır. En derin dosya, cebiri, analizi ve topolojiyi aynı anda kullanan modüler formlar hakkındadır.

::: figure fig:mlib-import-depth {fig=f4-mlib-import-depth width=0.9}
Sabitlemede, içe aktarma çizgesinin her derinliğindeki Mathlib dosyalarının sayısı. Kesikli çizgi, 77.7 olan ortalama derinliktir. Renkli çubuk, derinliği 85 olan rank-sıfırlık teoreminin dosyasını içerir. En derin dosyanın derinliği 178'dir.
:::

Rank-sıfırlık teoreminin dosyasının derinliği ortalamaya yakın olan 85'tir ve kendisi dahil 1394 dosyaya ihtiyaç duyar. @fig:mlib-imports-slice onun altındaki ilk iki düzeyi gösteriyor. Dört içe aktarma, bir halka üzerindeki modülün boyutundan sınırlı sayılar üzerinde durum ayırımı yapan bir taktiğe kadar on iki dosyaya daha götürür.

::: figure fig:mlib-imports-slice {fig=f4-mlib-imports-slice width=0.85}
`FiniteDimensional.Lemmas` dosyası, onun dört içe aktarması ve bunların içe aktardığı on iki dosya. Adlardaki `Mathlib.LinearAlgebra.` öneki yazılmamıştır. Bu düzeylerin altında dosya, toplamda 1394 dosyaya ihtiyaç duyar.
:::

## Bir içe aktarmanın maliyeti

Bir dosyayı içe aktarmak, o dosyanın ve altındaki her dosyanın derlenmiş biçimini yüklemek demektir. Daha az içe aktaran bir dosya daha hızlı başlar. Bu dosya, teoremin tek dosyasını içe aktarır:

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

#check LinearMap.finrank_range_add_finrank_ker
```

```text
LinearMap.finrank_range_add_finrank_ker.{u, v, v'} {K : Type u} {V : Type v} [Ring K] [HasRankNullity.{v, u} K]
  [StrongRankCondition K] [AddCommGroup V] [Module K V] {V₂ : Type v'} [AddCommGroup V₂] [Module K V₂]
  [Module.Finite K V] (f : V →ₗ[K] V₂) : Module.finrank K ↥f.range + Module.finrank K ↥f.ker = Module.finrank K V
```

Önerme A1'dekinden daha geneldir. Skalerler bir `K` halkası oluşturur ve bu halkanın modülleri üzerine iki koşul konur. Bir cisim ikisini de sağlar, dolayısıyla önerme A1'deki her vektör uzayını kapsar. Bu kitabın sunucusunda, diğer işlerden gelen yüksek yük altında bu dosyanın denetlenmesi 14 ile 17 saniye sürdü ve 2.2 GB bellek gerektirdi. `import Mathlib`'ten sonraki aynı `#check` ise 29 ile 41 saniye sürdü ve 6.6 GB gerektirdi.

Dar bir içe aktarmanın bir riski vardır: ad, içe aktardığınız dosyaların içinde olmalıdır. Adı doğru görünen `Dimension.RankNullity` dosyası derinlik 82'dedir ve `FiniteDimensional.Lemmas`'ı içe aktarmaz:

```text
import Mathlib.LinearAlgebra.Dimension.RankNullity

#check LinearMap.finrank_range_add_finrank_ker
#check Real.pi
```

```text
error: Unknown constant `LinearMap.finrank_range_add_finrank_ker`
error: Unknown identifier `Real.pi`
```

Kendi projeleriniz için `import Mathlib` basit seçimdir ve bu kitap onu kullanır. Mathlib'in kendisi dar içe aktarmak zorundadır, çünkü bir dosyadaki değişiklik, çizgede onun üstündeki her dosyanın yeniden derlenmesi demektir. 8712 dosyanın 7933'ü `Mathlib.Order.Basic`'i doğrudan ya da başka dosyalar yoluyla içe aktarır ve 1673'ü rank-sıfırlık teoreminin dosyasını içe aktarır. `Order.Basic`'teki bir değişiklik, kütüphanenin neredeyse tamamının yeniden derlenmesine yol açar. Mathlib'in, `lake exe cache get` komutunun indirdiği derlenmiş dosyalardan oluşan bir önbelleği olmasının ve bir gözden geçirenin alttaki bir dosyadaki her yeni içe aktarmayı sormasının nedeni budur.

::: check chk:mlib-imports
1. `Mathlib.Algebra.Group` dosyası `Mathlib.Order.Basic`'i de içe aktarırsa `tiny` kütüphanesinin dört dosyasının derinliklerini verin.
2. İki dosya birbirini içe aktarıyorsa bir dosyanın derinliği neden hesaplanamaz?
3. `Mathlib.Order.Basic` dosyasının üstünde 7933 dosya vardır. Başka hiçbir dosyanın içe aktarmadığı bir dosyada değişiklik yapıldıktan sonra hangi dosyalar yeniden derlenmelidir?
:::
