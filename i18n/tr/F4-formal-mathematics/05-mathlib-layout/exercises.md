---
title: Alıştırmalar
source: content/F4-formal-mathematics/05-mathlib-layout/exercises.md
source_hash: "aa62da3b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mlib-guess-ten {level=1 lean=true}
Şu on olgunun adlarını Kısım 5.5'teki kurallardan tahmin edin, sonra her tahmini `#check` ile kontrol edin: $a + b = b + a$; $a \cdot (b \cdot c) = (a \cdot b) \cdot c$; $a + 0 = a$; $a \cdot 0 = 0$; $a - a = 0$; $a < b \to b < c \to a < c$; $a \le b \to b \le a \to a = b$; $0 \le |a|$; $0 < a \to 0 < b \to 0 < a + b$; $\neg (a < a)$.
:::

::: exercise exr:mlib-find-files {level=1 lean=true}
Kısım 5.2'deki `F4.moduleOf` fonksiyonuyla `Finset.card`, `Real.sqrt`, `Matrix.det`, `Nat.gcd` ve `ZMod` adlarını bildiren modülleri bulun. Her biri için üst klasörün beklediğiniz klasör olup olmadığını söyleyin.
:::

::: exercise exr:mlib-read-header {level=1}
Aşağıda Mathlib biçiminde yazılmış bir dosyanın başlığı var.

```text
module

public import Mathlib.Algebra.Order.Ring.Lemmas
public import Mathlib.Data.Nat.Prime.Defs
import Mathlib.Tactic.NormNum

/-!
# Primes are at least two
-/
```

(a) Bu dosya hangi dosyaları içe aktarıyor? (b) `B` dosyası yalnızca bu dosyayı içe aktarıyor. `B`, üç dosyadan hangilerini kullanabilir? (c) İçe aktarılan üç dosyanın derinlikleri 40, 30 ve 55 ise bu dosyanın derinliği kaçtır?
:::

::: exercise exr:mlib-dot-read {level=1 lean=true}
Gerçek sayılar için `h : a ≤ b` ve `h' : b ≤ c` olsun, bir doğal sayı `p` için de `hp : p.Prime` olsun. Her terimin neyin yerine geçtiğini söyleyin, sonra `#check` ile kontrol edin: `h.trans h'`, `h.antisymm`, `hp.two_le`, `hp.pos`, `p.succ`.
:::

::: exercise exr:mlib-names-to-statements {level=2 lean=true}
Şu beş teoremin önermelerini adlarından yazın, sonra `#check` ile karşılaştırın: `mul_self_nonneg`, `Nat.lt_succ_iff`, `neg_add_cancel`, `abs_sub_comm`, `Nat.le_of_lt_succ`.
:::

::: exercise exr:mlib-import-chain {level=2 lean=true}
`Mathlib.LinearAlgebra.Dimension.Finrank` dosyası, başka dosyalar üzerinden `Mathlib.Order.Basic` dosyasını içe aktarır. Başlıkları okuyarak birinciden ikinciye giden bir içe aktarma zinciri bulun. Zincirinizin uzunluğu kaçtır ve iki dosyanın derinliklerinin izin verdiği en küçük uzunluk kaçtır?
:::

::: exercise exr:mlib-namespace-file {level=2 lean=true}
`F4.Seq` ad alanına sahip bir dosya yazın. Bu dosya `/-- The sum of the first n odd numbers. -/ def oddSum : ℕ → ℕ` tanımını özyineleme ile yapsın ve `oddSum n = n ^ 2` önermesini `oddSum_eq_sq` teoremi olarak ispatlasın. Teoremi ad alanının dışında iki kez kullanın: bir kez tam adıyla, bir kez de `open F4.Seq in` yazdıktan sonra.
:::

::: exercise exr:mlib-section-variables {level=2 lean=true}
Bir doğrusal sıralama hakkında üç olguyu, `variable {α : Type*} [LinearOrder α] (a b c : α)` içeren tek bir `section` bloğunda yazın: `min a b ≤ a`, `min a b = min b a` ve `max a b ≤ c ↔ a ≤ c ∧ b ≤ c`. Her birini Mathlib'deki bir teoremle ispatlayın. Sonra `section` bloğu bittikten sonra her teoremi `#check` ile kontrol edin ve her birinin hangi değişkenleri aldığını söyleyin.
:::

::: exercise exr:mlib-lint-repair {level=2 lean=true}
Bu dosyada `#lint` ya da Lean'in linter'larının bulduğu dört kusur var. Kusurları bulun ve dosyayı `#lint` geçecek biçimde onarın.

```text
namespace F4

def sq (n : ℕ) : ℕ := n * n

theorem sq_pos (n : ℕ) (h : 0 < n) (m : ℕ) : 0 < sq n := by
  unfold sq
  exact Nat.mul_pos h h

@[simp] theorem sq_add_zero (n : ℕ) : sq (n + 0) = n * n := rfl

theorem sq_le (n : ℕ) (h : 1 ≤ n) : n ≤ sq n := Nat.le_mul_self n

end F4
```
:::

::: exercise exr:mlib-folder-count {level=3 compute=true}
`examples/F4/mathlibstats` programını bir Mathlib kopyası üzerinde çalıştırın ve `NumberTheory` klasörünün dosya ve satır sayısını sayın. Sonra her üst klasörde `theorem` ya da `lemma` ile başlayan satırları sayın ve her bin satır için en çok teorem içeren beş klasörü verin. Bu neden teorem sayısı değildir?
:::

::: exercise exr:mlib-rename {level=3 lean=true}
Bu teoremler doğrudur ama adları Kısım 5.5'teki kurallara uymuyor. Her birine Mathlib'in vereceği bir ad verin ve Mathlib'de zaten var olup olmadığını `#check` ile kontrol edin.

```text
theorem positive_product (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a * b := mul_pos ha hb
theorem SquareNonneg (a : ℝ) : 0 ≤ a * a := mul_self_nonneg a
theorem le_from_lt (a b : ℕ) (h : a < b) : a ≤ b := le_of_lt h
theorem two_times (n : ℕ) : n + n = 2 * n := (two_mul n).symm
theorem prime_ge_2 (p : ℕ) (hp : p.Prime) : 2 ≤ p := hp.two_le
```
:::

::: exercise exr:mlib-reverse-closure {level=3 compute=true}
`examples/F4/mathlibstats` programına, bir $b$ dosyası için onu doğrudan ya da başka dosyalar üzerinden içe aktaran dosyaları sayan bir fonksiyon ekleyin. Fonksiyonu önce `tiny` üzerinde (Kısım 5.3), sonra sabitlemede `Mathlib.Order.Basic` ve `Mathlib.LinearAlgebra.FiniteDimensional.Lemmas` üzerinde test edin; metin 7933 ve 1673 sayılarını veriyor. Sayısı büyük olan bir dosyada yapılan değişiklik neden derinliği büyük olan bir dosyadaki değişiklikten daha pahalıdır?
:::

::: exercise exr:mlib-depth-proof {level=3}
$G$ döngüsü olmayan sonlu bir yönlü çizge olsun. (a) $G$'nin çıkan ayrıtı olmayan bir köşesi olduğunu ispatlayın. (b) $G$'nin köşelerinin, her ayrıt sonraki bir köşeden önceki bir köşeye gidecek biçimde sıralanabileceğini ispatlayın. (c) @alg:mlib-count algoritmasının böyle bir listeyi nasıl verebileceğini ve bunun neden dosyaların derlenebileceği bir sıra olduğunu açıklayın.
:::

::: exercise exr:mlib-one-library {level=4 source=mathlib2020}
Mathlib'in topluluğunu ve tasarımını anlatan 2020 tarihli makaleyi okuyun. Üzerinde ayrı projeler olan bir çekirdek yerine tek bir kütüphaneyi seçmenin iki nedenini ve bu seçimin iki maliyetini anlatan bir sayfa yazın. Dayanak olarak bu bölümdeki sayıları kullanın.
:::

::: exercise exr:mlib-port {level=4 source=baanen2025}
Mathlib'in bakımı hakkındaki 2025 tarihli makalede Lean 3'ten Lean 4'e taşımanın anlatımını okuyun. Taşımanın neden içe aktarma çizgesinin sırasıyla ilerlediğini ve @fig:mlib-import-depth içindeki resmin taşımanın süresi hakkında ne söylediğini açıklayın. Adlandırma kurallarında Lean 4 ile gelen bir değişiklik verin.
:::
