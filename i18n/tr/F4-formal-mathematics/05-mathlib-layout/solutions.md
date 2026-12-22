---
title: Çözümler
source: content/F4-formal-mathematics/05-mathlib-layout/solutions.md
source_hash: "d3508a68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:mlib-what
1. Lean, birçok komut için kendi bildirimlerini üretir. Bir `match` ifadesinin yardımcı tanımları ve özyinelemeli bir tanımın denklemleri bunlara örnektir. Bunları hiçbir insan yazmadı ve onları saymak kütüphaneyi gerçekte olduğundan daha büyük gösterirdi.
2. Bir tanım, yalnızca onunla ilgili olgularla birlikte işe yarar. Her yeni kavram birçok küçük lemmayla gelir: kavramın toplamayla, sıralamayla, her dönüşümle ve her özel durumla nasıl davrandığı.
3. Bir pull request beklerken başka değişiklikler birleştirilir ve tek başına derlenen iki değişiklik birlikte kütüphaneyi bozabilir. Bors, güncel master dalının üzerine derleme yapar, bu yüzden master dalı her zaman derlenir.
:::

::: answer chk:mlib-folders
1. Sürekli fonksiyonlar `Topology` içindedir, türevler `Analysis` içindedir (`Analysis/Calculus` içinde), asal sayılar ise `Data/Nat/Prime` içindedir. Daha derin teori `NumberTheory` içindedir.
2. Lean, komutu ayrıntılandırırken `Unknown constant` hatasını bildirir, bu yüzden `#eval` hiç çalışmaz: çift ters tırnak adı o anda denetler. `nat.prime` adı mathlib3'e aittir. Mathlib 4 `Nat.Prime` yazar.
3. Determinant, permütasyonlar üzerinden toplamları ve onlarla ilgili olguları gerektirir. `Data/Matrix` temel veriyi tutar, böylece birçok dosya onu düşük maliyetle içe aktarabilir. Permütasyon teorisi ise bunu pahalı yapardı.
:::

::: answer chk:mlib-imports
1. `Mathlib.Logic.Basic` derinliğini 0 olarak, `Mathlib.Order.Basic` ise 1 olarak korur. `Mathlib.Algebra.Group` artık derinliği 1 olan bir dosyayı içe aktarır, bu yüzden derinliği 2'dir. `Mathlib.Algebra.Order` ise derinlikleri 1 ve 2 olan dosyaları içe aktarır, bu yüzden derinliği 3'tür.
2. Her birinin derinliği, en az, diğerinin derinliğinden bir fazla olurdu. Bu yüzden her biri kendisinden büyük olurdu. Hiçbir sayı bu özelliğe sahip değildir. Program `import cycle through ...` hatasıyla durur ve Lean ikinci içe aktarmayı reddeder.
3. Yalnızca dosyanın kendisi. Çizgede onun üstünde hiçbir dosya yoktur, bu yüzden başka hiçbir dosya ona bağlı değildir.
:::

::: answer chk:mlib-namespaces
1. Bu, `F4.double` demektir. Ad alanının dışında `F4.double` yazarsınız ya da `open F4` sonrasında `double` yazarsınız.
2. `Function.Injective.comp hf hg`, çünkü `hf`'nin tipinin başı `Function.Injective`'dir. Teorem, `f` ve `g` birebir ise `f ∘ g` fonksiyonunun da birebir olduğunu söyler.
3. `h`'nin tipi `LT.lt a b` olduğundan Lean `LT.lt.trans` adını arar ve bu ad `lt_trans` için bir takma addır. Yazarın yalnızca `h`'nin bir kesin eşitsizlik olduğunu bilmesi yeterlidir.
:::

::: answer chk:mlib-naming
1. `mul_comm` ve `add_nonneg`. İkisi de Mathlib içinde bu önermelerle bulunur.
2. `m < n.succ ↔ m ≤ n`: sol tarafta `lt` ve `succ` bu sırayla bulunur ve `iff` onları izler.
3. `a / a = 1`. Bunun için `a ≠ 0` gerekir, çünkü Lean'de `0 / 0 = 0` olur. `#check div_self` çıktısı `(h : a ≠ 0)` hipotezini gösterir.
:::

::: answer chk:mlib-style
1. Bir uyarı, derlemenin sürmesine izin verir, bu yüzden kusurlar birikirdi. Hata olunca kusur, CI içinde derlemeyi durdurur. Yazar kusuru onarana ya da bildirimi `@[nolint ...]` ve bir gerekçeyle işaretleyene kadar pull request birleştirilemez.
2. `simp`, önce `mul_one` ile `x * 1` ifadesini `x` olarak yeniden yazar. Bu yüzden `simp` onu ararken sol taraf hiç oluşmaz. Kural `x` için yazılmalıdır.
3. Kaldırmak, adı kullanan her projeyi hemen bozardı. Takma ad, her projeye geçmesi için zaman verir ve uyarı ona yeni adı bildirir.
:::

## Çözümler

::: solution exr:mlib-guess-ten
```lean
#check add_comm
#check mul_assoc
#check add_zero
#check mul_zero
#check sub_self
#check lt_trans
#check le_antisymm
#check abs_nonneg
#check add_pos
#check lt_irrefl

example (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a + b := add_pos ha hb
```

On adın hepsi vardır. İkisinde bir sürpriz var. `mul_assoc`, `a * b * c = a * (b * c)` önermesini söyler: Lean `a * b * c` ifadesini `(a * b) * c` diye okur, bu yüzden teorem sol gruplamadan sağ gruplamaya gider ve verilen olgunun tersi yöndedir. `add_pos` ise sabitlemede daha genel bir önermeye sahiptir: `b < c → 0 < a → b < c + a`. Verilen olgu onun $b = 0$ durumudur ve `add_pos ha hb` bunu ispatlar, çünkü Lean bu durumu birleştirme yoluyla bulur.
:::

::: solution exr:mlib-find-files
```lean
open Lean in
/-- The module that declares the constant `n`. -/
def F4.moduleOf (n : Name) : CoreM Name := do
  let env ← getEnv
  let some i := env.getModuleIdxFor? n | throwError "{n} is not imported"
  return env.header.moduleNames[i.toNat]!

#eval F4.moduleOf ``Finset.card
#eval F4.moduleOf ``Real.sqrt
#eval F4.moduleOf ``Matrix.det
#eval F4.moduleOf ``Nat.gcd
#eval F4.moduleOf ``ZMod
```

```text
`Mathlib.Data.Finset.Card
`Mathlib.Analysis.Real.Sqrt
`Mathlib.LinearAlgebra.Matrix.Determinant.Basic
`Init.Data.Nat.Gcd
`Mathlib.Data.ZMod.Defs
```

Karekök `Analysis` içindedir, çünkü Mathlib onu gerçek sayıların sıralamasından ve tamlığından, analizin araçlarıyla tanımlar. `Nat.gcd` Lean'in kendisindedir, `Init` içinde, çünkü Lean kendi aritmetiği için ona ihtiyaç duyar.
:::

::: solution exr:mlib-read-header
(a) `Mathlib.Algebra.Order.Ring.Lemmas`, `Mathlib.Data.Nat.Prime.Defs` ve `Mathlib.Tactic.NormNum`, bunların içe aktardığı bütün dosyalarla birlikte.

(b) `B`, dosyanın kendi herkese açık bildirimlerini ve `public import` ile içe aktardığı iki dosyanın bildirimlerini kullanabilir. `Mathlib.Tactic.NormNum` dosyasının sade içe aktarımı yalnızca bu dosyaya hizmet eder, bu yüzden `B` onu kullanmak için kendisi içe aktarmalıdır.

(c) İçe aktardıklarının en büyük derinliğinin bir fazlası: $55 + 1 = 56$.
:::

::: solution exr:mlib-dot-read
```lean
section

variable (a b c : ℝ) (h : a ≤ b) (h' : b ≤ c) (p : ℕ) (hp : p.Prime)

#check h.trans h'
#check h.antisymm
#check hp.two_le
#check hp.pos
#check p.succ

end
```

```text
LE.le.trans h h' : a ≤ c
LE.le.antisymm h : b ≤ a → a = b
Nat.Prime.two_le hp : 2 ≤ p
Nat.Prime.pos hp : 0 < p
p.succ : ℕ
```

`h.trans h'`, `LE.le.trans h h'` demektir ve `a ≤ c` önermesinin bir ispatıdır. `h.antisymm`, `LE.le.antisymm h` demektir ve hâlâ `b ≤ a` ispatını bekler, sonra `a = b` verir. `hp.two_le` ve `hp.pos`, `Nat.Prime.two_le hp` ve `Nat.Prime.pos hp` demektir. `p.succ`, Lean'in `p.succ` diye yazdırdığı `Nat.succ p` sayısıdır.
:::

::: solution exr:mlib-names-to-statements
`mul_self_nonneg a : 0 ≤ a * a`. `Nat.lt_succ_iff : m < n.succ ↔ m ≤ n`. `neg_add_cancel a : -a + a = 0`. `abs_sub_comm a b : |a - b| = |b - a|`. `Nat.le_of_lt_succ : m < n.succ → m ≤ n`. Her biri, Kısım 5.5'teki ya da aşağıdaki `#check` çıktısıyla uyuşur:

```lean
#check abs_sub_comm
#check Nat.le_of_lt_succ
```

```text
abs_sub_comm.{u_1} {α : Type u_1} [Lattice α] [AddGroup α] (a b : α) : |a - b| = |b - a|
Nat.le_of_lt_succ {m n : ℕ} : m < n.succ → m ≤ n
```
:::

::: solution exr:mlib-import-chain
Yedi adımlı bir zincir şöyledir:

```text
Mathlib.LinearAlgebra.Dimension.Finrank
→ Mathlib.LinearAlgebra.Dimension.Basic
→ Mathlib.Data.Set.Card
→ Mathlib.SetTheory.Cardinal.Finite
→ Mathlib.Data.ZMod.Defs
→ Mathlib.Data.Nat.ModEq
→ Mathlib.Data.Int.GCD
→ Mathlib.Order.Basic
```

Daha kısa bir zincir yoktur: ilk dosyadan başlayan içe aktarma çizgesi araması, en az adım sayısı olarak yediyi verir. Derinlikler daha zayıf bir sınır verir. `Dimension.Finrank` dosyasının derinliği 69, `Order.Basic` dosyasınınki 20'dir. Her adım derinliği en az bir azaltır (@prop:mlib-depth) ama bir adım onu daha fazla da azaltabilir, bu yüzden derinlikler tek başına bir adımlık zincire izin verir. Derinlikler, en uzun zincirin uzunluğuna bir üst sınır verir: 49 adım.
:::

::: solution exr:mlib-namespace-file
```lean
namespace F4.Seq

/-- The sum of the first n odd numbers. -/
def oddSum : ℕ → ℕ
  | 0 => 0
  | n + 1 => oddSum n + (2 * n + 1)

theorem oddSum_eq_sq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => rfl
  | succ n ih =>
    rw [oddSum, ih]
    ring

end F4.Seq

example : F4.Seq.oddSum 10 = 100 := F4.Seq.oddSum_eq_sq 10

open F4.Seq in
example : oddSum 7 = 49 := oddSum_eq_sq 7
```
:::

::: solution exr:mlib-section-variables
```lean
section

variable {α : Type*} [LinearOrder α] (a b c : α)

theorem F4.min_le_left' : min a b ≤ a := min_le_left a b

theorem F4.min_comm' : min a b = min b a := min_comm a b

theorem F4.max_le_iff' : max a b ≤ c ↔ a ≤ c ∧ b ≤ c := max_le_iff

end

#check F4.min_le_left'
#check F4.min_comm'
#check F4.max_le_iff'
```

```text
F4.min_le_left'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : min a b ≤ a
F4.min_comm'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : min a b = min b a
F4.max_le_iff'.{u_1} {α : Type u_1} [LinearOrder α] (a b c : α) : max a b ≤ c ↔ a ≤ c ∧ b ≤ c
```

İlk iki teorem `α`'yı, tip sınıfı örneğini, `a`'yı ve `b`'yi alır, `c`'yi almaz, çünkü önermeleri onu kullanmaz. Üçüncüsü üçünü de alır.
:::

::: solution exr:mlib-lint-repair
Dört kusur vardır. `sq` tanımının docstring'i yoktur ve `sq_pos` kullanılmayan `m` argümanına sahiptir. `sq_add_zero` simp kuralının sol tarafı `sq (n + 0)` olur ve `simp` onu önce `add_zero` ile `sq n` olarak yeniden yazar. `sq_le` ise kullanılmayan `h` hipotezine sahiptir, çünkü `n ≤ n * n` her doğal sayı için, $0$ dahil, geçerlidir. Onarılmış dosya aşağıdadır. `#lint` raporu, bu çözümler dosyasındaki bütün bildirimleri sayar.

```lean
namespace F4

/-- The square of a natural number. -/
def sq (n : ℕ) : ℕ := n * n

theorem sq_pos (n : ℕ) (h : 0 < n) : 0 < sq n := by
  unfold sq
  exact Nat.mul_pos h h

@[simp] theorem sq_eq (n : ℕ) : sq n = n * n := rfl

theorem sq_le (n : ℕ) : n ≤ sq n := Nat.le_mul_self n

end F4

#lint only docBlame unusedArguments simpNF
```

```text
-- Found 0 errors in 10 declarations (plus 8 automatically generated ones) in the current file with 3 linters


-- All linting checks passed!
```
:::

::: solution exr:mlib-folder-count
`NumberTheory` sabitlemede 254 dosya ve 79 557 satıra sahiptir. Teoremleri saymak için `File` yapısına bir `Theorems` alanı ekleyin, `Read` içinde onu `theorem ` ya da `lemma ` ile başlayan satırların sayısına eşitleyin ve `Folders` içinde toplayın. En az 40 dosyası olan klasörler arasında her bin satır için en çok teorem satırı `SetTheory` (126), `Basic` (113), `Data` (111), `Order` (103) ve `Logic` (95) klasörlerindedir. Bu klasörler temel nesneler hakkında birçok kısa lemma tutar. En azı `Tactic` (16) ve `CategoryTheory` (45) klasörlerindedir, çünkü bunların dosyaları programlar ve uzun inşalar tutar.

Bir satırın `theorem` ile başlaması, her durumda bir teorem olduğu anlamına gelmez. Bir teorem, tek satırda `protected theorem`, `private theorem` ya da `@[simp] theorem` ile başlayabilir ve bunlar kaçırılır. `to_additive` özniteliği, tek satırdan ikinci bir teorem üretir. Bir yorumun içindeki satır da bu sözcükle başlayabilir.
:::

::: solution exr:mlib-rename
`positive_product`, `mul_pos` olur. `SquareNonneg`, `snake_case` ile ve `a * a` ifadesinin sözcükleriyle `mul_self_nonneg` olur. `le_from_lt`, `le_of_lt` olur. `prime_ge_2`, `ge` yerine `le` kullanılarak ve hipotezinin ad alanında `Nat.Prime.two_le` olur. Dördü de vardır. `two_times` için sol taraf `n + n` olur, bu yüzden bir ad `add_self` ile başlardı. Mathlib bu biçime sahip değildir: `two_mul : 2 * n = n + n` önermesini söyler ve bir ispat `(two_mul n).symm` kullanır ya da `← two_mul` ile yeniden yazar.
:::

::: solution exr:mlib-reverse-closure
Her ayrıtı ters çevirin: her dosyayı onu içe aktaran dosyalara götüren bir sözlük kurun. Sonra $b$ dosyasından ters çevrilmiş ayrıtlar üzerinde bir genişlik öncelikli arama, $b$ dosyasını doğrudan ya da başkaları üzerinden içe aktaran her dosyayı ziyaret eder ve sayı, $b$ hariç ziyaret edilen dosyaların sayısıdır. `tiny` üzerinde sayılar şöyledir: `Mathlib.Logic.Basic` için 3, `Mathlib.Order.Basic` ve `Mathlib.Algebra.Group` için 1, `Mathlib.Algebra.Order` için 0. Sabitlemede arama, metindeki gibi 7933 ve 1673 verir.

Bir dosyadaki değişiklik, onun üstündeki her dosyanın yeniden derlenmesine yol açar, bu yüzden değişikliğin maliyeti sayıyla birlikte artar. Bir dosyanın derinliği, onun altındaki ve ondan önce derlenmesi gereken zinciri ölçer ve dosya değiştiğinde bu iş yeniden yapılmaz. `Order.Basic` dosyasının derinliği 20 ve sayısı 7933'tür. En derin dosyanın derinliği 178 ve sayısı 0'dır.
:::

::: solution exr:mlib-depth-proof
(a) Herhangi bir köşeden başlayın ve gidebildiğiniz kadar çıkan ayrıtları izleyin. Çizgede hiçbir döngü olmadığından hiçbir köşe iki kez gelmez, bu yüzden yürüyüş köşe sayısından daha az adımda, çıkan ayrıtı olmayan bir köşede biter.

(b) Köşe sayısı üzerinden tümevarımla. En başa, (a)'nın verdiği, çıkan ayrıtı olmayan bir $v$ köşesini koyun. Çizgenin $v$ çıkarılmış hâlinde döngü yoktur, bu yüzden tümevarım gereğince köşelerinin böyle bir listesi vardır. Bu listeyi $v$ köşesinden sonra koyun. Bütün çizgenin her ayrıtı ya küçük çizgededir ve orada sonradan gelenden öncekine gider, ya da en başta gelen $v$ köşesinde biter. $v$ köşesinden hiçbir ayrıt çıkmaz.

(c) Köşeleri, aynı derinlik içinde herhangi bir sırayla, artan derinliğe göre sıralayın. @prop:mlib-depth gereğince bir $a \to b$ ayrıtında $\operatorname{depth}(a) > \operatorname{depth}(b)$ olur, bu yüzden $a$, $b$ köşesinden sonra gelir. Dosyaları bu sırayla derleyin: her dosya, içe aktardığı bütün dosyalardan sonra gelir.
:::

::: solution exr:mlib-one-library
Tek bir kütüphane için iki neden. Birincisi, parçalar birbirine uyar: grup hakkındaki bir teorem, onu kullanan halka teoremiyle aynı tanımlarla ifade edilir, bu yüzden projeler arasında çeviri gerekmez. 2020 tarihli makale, yazarların “projelerini birbirleriyle ve mathlib'in kendisiyle bütünleştirdiğini” söyler [@mathlib2020]. İkincisi, temel bir tanımın değişikliği bir kez, tek bir pull request'te yapılır ve CI bozulan her dosyayı hemen gösterir, böylece bütün kütüphane birlikte ilerler.

İki maliyet. Birincisi, derleme: 7933 dosya `Order.Basic` dosyasına bağlıdır ve orada yapılan bir değişiklik kütüphanenin neredeyse tamamını yeniden derler, bu yüzden alttaki dosyalardaki değişiklikler özen ve inceleme ister. İkincisi, inceleme: aynı anda yaklaşık 1500 pull request açıktır ve her biri kendi alanının bir gözden geçireni için bekler. Ayrı bir proje kimseyi beklemezdi. İçe aktarma çizgesinin ortalama derinliği 77.7 olan uzun zincirleri, alanların birbirine bağlı olduğunu gösterir. Bu, tek bir kütüphanenin hem kazancı hem de maliyetidir.
:::

::: solution exr:mlib-port
Bir dosya ancak içe aktardığı dosyalardan sonra taşınabilir, çünkü çevrilen dosya onlara karşı derlenmelidir. Bu yüzden taşıma, derinlik 0'dan başlayarak içe aktarma çizgesinde yukarı doğru ilerledi ve her seferinde taşınabilecek dosyalar, bütün içe aktarmaları tamamlanmış olanlardı. Derinlik, bunun ne kadar hızlı gidebileceğini sınırlar. $d$ derinliğindeki bir dosya, altındaki $d$ dosyalık bir zinciri bekler, bu yüzden en uzun zincir, kaç kişi olursa olsun zamana bir alt sınır koyar. Birçok kişi @fig:mlib-import-depth içindeki resmin geniş orta kısmında aynı anda çalışabildi ve büyük derinlikli dosyalar zincirlerini bekledi.

Lean 4 yeni büyük küçük harf kuralları getirdi. mathlib3'te bütün adlar `snake_case` idi: asal sayılar `nat.prime` ve teorem `nat.prime.two_le` idi. Mathlib 4'te tipler ve önermeler `UpperCamelCase` ile yazılır ve ad alanları onları izler, bu yüzden adlar `Nat.Prime` ve `Nat.Prime.two_le` olur.
:::
