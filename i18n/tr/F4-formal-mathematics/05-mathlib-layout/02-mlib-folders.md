---
title: Klasörler
source: content/F4-formal-mathematics/05-mathlib-layout/02-mlib-folders.md
source_hash: "4e09f538"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib'in her dosyası bir modüldür ve modülün adı, dosyanın yolunun noktalarla yazılmış hâlidir: `Mathlib/LinearAlgebra/Matrix/ToLin.lean` dosyası `Mathlib.LinearAlgebra.Matrix.ToLin` modülüdür. Dosyalar 33 üst klasörde bulunur. Bu kısım büyük olanları gezer. Küçük klasörlerden birinin adı `Basic` ve 52 dosyası var. README dosyasına göre bu klasör, bütün alanların kullandığı ve az sayıda içe aktarma isteyen nesneleri tutar. Örnekler: boş olmayan, sonlu ve sayılabilir tipler, temel mantık, ayrıca gerçek ve karmaşık sayılar ile bunların cebiri ve sıralaması.

## Üst klasörler

Tablo, dosya sayısına göre en büyük on iki üst klasörü, sabitlemedeki satır sayılarıyla birlikte veriyor. Bunları Kısım 5.3'teki program saydı.

| Klasör | Dosya | Satır | İçerdiği konular |
| ------------------ | -----: | -------: | ------------------------------------------------------------ |
| `Algebra` | 1400 | 337 163 | gruplar, halkalar, cisimler, modüller, sıralı cebir, toplamlar ve çarpımlar |
| `CategoryTheory` | 1140 | 278 033 | kategoriler, funktörler, limitler, değişmeli kategoriler |
| `Analysis` | 817 | 256 242 | normlu uzaylar, türevler, özel fonksiyonlar, iç çarpım uzayları |
| `RingTheory` | 735 | 193 835 | idealler, halkalar üzerinde polinomlar, yerelleştirme, Noether halkaları |
| `Topology` | 707 | 201 318 | topolojik uzaylar, metrik uzaylar, kompaktlık, süreklilik |
| `Data` | 663 | 143 584 | sayılar, listeler, sonlu kümeler, matrisler, polinomlar |
| `Tactic` | 420 | 84 922 | Mathlib'in taktikleri, örneğin `ring`, `linarith` ve `positivity` |
| `LinearAlgebra` | 391 | 115 088 | germeler, tabanlar, boyut, dönüşüm olarak matrisler, özdeğerler |
| `MeasureTheory` | 342 | 124 287 | ölçüler, integral, $L^p$ uzayları |
| `Order` | 335 | 101 344 | kısmi sıralamalar, kafesler, filtreler |
| `NumberTheory` | 254 | 79 557 | asallar, denklikler, aritmetik fonksiyonlar, $p$-adik sayılar |
| `Combinatorics` | 192 | 60 298 | çizgeler, kümelerin sonlu kümeleri, toplamsal kombinatorik |

`Data` temel tipleri tutar: doğal sayılar için `Data/Nat`, listeler için `Data/List`, elemanlardan oluşan dizilimler olarak matrisler için `Data/Matrix`. Bir yapının teorisi, konusunun klasöründe bulunur. Matrisin tanımı `Data/Matrix` içindedir, determinantı ise `LinearAlgebra/Matrix/Determinant` içindedir. `Tactic` teorem değil program tutar: Bölüm 7'deki her taktiğin orada bir dosyası vardır.

F1'in içeriği birkaç klasöre dağılmıştır. Temel mantık `Basic/Logic` ve `Logic` içindedir, kümeler `Data/Set` içindedir, sayı sistemleri `Data/Nat`, `Data/Int`, `Data/Rat` ve `Basic/Real` içindedir. Eşlemeler `Logic/Equiv` içindedir, bağıntılar ve sıralamalar `Order` içindedir, kardinal sayılar `SetTheory/Cardinal` içindedir, denklikler ise `Data/ZMod` ve `NumberTheory` içindedir. @fig:mlib-a1-map ile gösterildiği gibi, A1'in içeriğinin çoğu iki yerdedir. Cebir `LinearAlgebra` içindedir. Uzunlukların ve açıların geçtiği bölümler `Analysis/InnerProductSpace` içindedir, çünkü Mathlib iç çarpımı analizin bir parçası olarak ele alır. Dizilim olarak matrisler `Data/Matrix` içindedir, doğrusal diferansiyel denklemler ise `Analysis/ODE` içindedir.

::: figure fig:mlib-a1-map {fig=f4-mlib-a1-map width=0.8}
Solda A1'in bölümleri var; her bölüm içeriğini tutan Mathlib klasörlerine bağlanmıştır. Altı bölüm `LinearAlgebra/Matrix` dosyalarını kullanır. Vektörler bölümü ve ortogonallikten SVD'ye kadar olan bölümler `Analysis/InnerProductSpace` klasörüne gider (renkli çizgiler). Mathlib'de temel bileşen analizi için bir klasör yoktur.
:::

## Bir adın modülü

Mathlib'in web üzerindeki belgelerinde her modül için bir sayfa vardır ve sayfadaki her bildirimin kaynağına bir bağlantı bulunur. Lean'de ortam, her bildirimin modülünü bilir. Bu fonksiyon onu sorar:

```lean
open Lean in
/-- The module that declares the constant `n`. -/
def F4.moduleOf (n : Name) : CoreM Name := do
  let env ← getEnv
  let some i := env.getModuleIdxFor? n | throwError "{n} is not imported"
  return env.header.moduleNames[i.toNat]!

#eval F4.moduleOf ``Nat.Prime
#eval F4.moduleOf ``Module.finrank
#eval F4.moduleOf ``LinearMap.ker
#eval F4.moduleOf ``LinearMap.finrank_range_add_finrank_ker
#eval F4.moduleOf ``Real
#eval F4.moduleOf ``Real.pi
#eval F4.moduleOf ``Nat.succ_le_iff
#eval F4.moduleOf ``Function.Injective
```

```text
`Mathlib.Data.Nat.Prime.Defs
`Mathlib.LinearAlgebra.Dimension.Finrank
`Mathlib.Algebra.Module.Submodule.Ker
`Mathlib.LinearAlgebra.FiniteDimensional.Lemmas
`Mathlib.Basic.Real.Basic
`Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic
`Init.Data.Nat.Basic
`Init.Data.Function
```

Çift ters tırnak (``` ``Nat.Prime ``` ifadesindeki gibi) bir ad oluşturur ve bu adda bir bildirimin var olduğunu kontrol eder. Çıktı üç şey gösterir. Birincisi, A1'deki biçimiyle rank-sıfırlık teoremi, rank-sıfırlık adlı bir dosyada değil, daha ileri sonuçların dosyası olan `FiniteDimensional/Lemmas` içindedir. İkincisi, `Real` tipi `Basic/Real` içindedir ama $\pi$ sayısı özel fonksiyonların klasöründe tanımlanır, çünkü Mathlib onu kosinüsten tanımlar. Üçüncüsü, bazı adlar Lean'in kendisinden gelir ve modülleri `Init` ile başlar: Lean'in doğal sayılar ve fonksiyonlar için kendi küçük bir kütüphanesi vardır ve Mathlib onun üzerine kurulur.

Modül adları çoğu zaman `Defs`, `Basic` ya da `Lemmas` ile biter. `Defs` dosyası tanımları tutar ve az lemma ile az içe aktarma içerir. `Basic` dosyası ilk olguları tutar. Klasörün öbür dosyaları teoriyi tutar. Kısım 5.3'ün açıkladığı gibi, bu bölünme tanımların içe aktarılmasını ucuz tutar.

::: check chk:mlib-folders
1. Sürekli bir fonksiyonun tanımını hangi üst klasörde beklersiniz? Türevi? Asal sayıları?
2. Adı küçük harfle yazılmış `#eval F4.moduleOf ``nat.prime` ne yapar ve ne zaman hata verir?
3. Bir matrisin determinantı neden `Data/Matrix` klasöründe değildir?
:::
