---
title: Çözümler
source: content/F4-formal-mathematics/06-lemma-search/solutions.md
source_hash: "30b83b29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:srch-guess
1. En son uygulanan fonksiyon adda ilk gelir, bu yüzden $e^{\ln x} = x$ eşitliğinin adı `Real.exp_log`'dur. $0 < x$ hipotezi adın içinde yoktur.

```text
Real.exp_log {x : ℝ} (hx : 0 < x) : Real.exp (Real.log x) = x
```

2. Lemma $\ln 3 \le 3 - 1$ verir ve `linarith` $3 - 1 = 2$ işlemini hesaplar.

```lean
example : Real.log 3 ≤ 2 := by
  have h := Real.log_le_sub_one_of_pos (x := 3) three_pos
  linarith
```

3. `le` yerine `lt` yazın ya da tersini yapın, ayrıca `_of_pos` gibi bir kuyruk ekleyin ya da çıkarın. Ad alanını da kontrol edin: adı `Real.` öneki ile ve öneksiz deneyin.
:::

::: answer chk:srch-library-search
1. `Nat.lt_two_pow_self` lemması, hipotez olmadan her $n$ için $n < 2^n$ önermesini verir. Sonucu hedefle birleşir ve yeni hedef kalmaz, bu yüzden arama hedefi `h` olmadan kapatır.
2. `apply?` yalnızca lemmanın sonucunun hedefle birleştiğini kontrol eder. Yeni hedeflerin doğru olduğunu kontrol etmez, bu yüzden bir öneri `1 < 1` gibi yanlış bir hedef bırakabilir.
3. Sezgisel yöntemler aramanın hangi terimleri deneyeceğini seçer. Aramanın tuttuğu terim, diğer her terim gibi çekirdekten geçer, bu yüzden yanlış bir terim reddedilir. `exact?` ile bulunan bir ispat, sizin yazdığınız bir ispat kadar güvenilirdir.
:::

::: answer chk:srch-pattern
1. `Real.sqrt (?x ^ 2) = |?x|` sorgusu, bu sabitleri içeren 8 bildirim arasındaki tek eşleşme olan `Real.sqrt_sq_eq_abs` lemmasını bulur (2026-12-15 tarihinde).
2. Evet, bulabilir. Her `_` kendi başına bir boşluktur, bu yüzden kalıp $a \ne b$ olan $\ln a \le b - 1$ ifadesiyle de eşleşir. İki `?x` boşluğu aynı terimi almak zorundadır. 2026-12-15 tarihinde iki sorgu da aynı tek lemmayı buldu, çünkü Mathlib'de daha geniş biçimli bir lemma yoktur.
3. Hizmet, projenizin sabitlediği sürümden daha yeni bir Mathlib çalıştırıyor olabilir; bu yüzden lemma yeni olabilir ya da adı değişmiş olabilir. Ya da dosyanız lemmanın modülünü içe aktarmıyordur; Loogle bu modülü lemmanın adının altında gösterir.
:::

::: answer chk:srch-words
1. Motor, sorgunun anlamını, bir dil modelinin her lemma için yazdığı biçimsel olmayan önermelerle karşılaştırır. Lemmanın adı bu karşılaştırmaya katılmaz.
2. Dosya lemmadan önce `namespace Real` açar, bu yüzden lemma tam adında `Real.` önekini alır. Belgeler tam adları gösterir.
3. Editörünüzdeki `exact?`, `apply?` ve `rw?` taktikleri ile projenizin `.lake/packages/mathlib` klasöründeki Mathlib kaynağı üzerinde yapılan bir `grep`. İkisi de kendi makinenizde çalışır.
:::

::: answer chk:srch-missing
1. Özdeşlik yalnızca bir $x$ elemanının kuvvetlerini kullanır ve bunlar her halkada birbiriyle değişmelidir. Yani matematiğin değişme kuralına ihtiyacı yoktur. İspatın ise vardır: `nlinarith` yalnızca değişmeli halkalarda çalışır ve `[Ring α]` ile sabitlenmiş sürümde `linarith failed to find a contradiction` hatasıyla başarısız olur. `Ring` için bir sürüm elle yazılmış bir ispat ister.
2. Adlandırma kurallarına göre ad `sq_add_one_pos` olur. Sabitlenmiş sürümde `#check sq_add_one_pos` komutu `Unknown identifier` verir ve 2026-12-15 tarihinde `⊢ 0 < _ ^ 2 + 1` Loogle sorgusu 447 bildirim arasında eşleşme bulmadı. `positivity` taktiği bu olguyu ispatlar.
3. `nlinarith`'i tanımlayan dosyalar sıralamanın ve halkaların alt düzey dosyalarını içe aktarır. Alt düzey bir dosya `nlinarith`'i içe aktarsaydı içe aktarma çizgesinde bir döngü olurdu ve Lean döngüyü reddeder.
:::

::: answer chk:srch-worked
1. Birleştirme cebir yapmaz. `Real.log ?y < ?y - 1` ifadesinde sol taraf `?y := 1 + x` verir, sonra sağ taraf `1 + x - 1` terimi olur ve bu `x` terimi değildir. İkinci hedefte sağ taraf yazıldığı gibi `1 + x - 1`'dir, bu yüzden terimler aynıdır.
2. `h3 : Real.log (1 + x) < 1 + x - 1` hipotezini kullanır. `Real.log (1 + x)` ifadesini tek bir bilinmeyen sayar ve $1 + x - 1 = x$ doğrusal aritmetiktir.
3. $\ln(1 + x) \le x$ önermesini verir, `<` ile değil `≤` ile. Hedef kesin eşitsizliği ister. Ayrıca sabitlenmiş sürümde bu lemma yoktur.
:::

## Çözümler

::: solution exr:srch-exact-ten
Her `exact?` sunucuda bir satır yazdırdı ve bu satırlar onun yerine geçer.

```lean
example (a b : ℝ) : |a * b| = |a| * |b| := abs_mul a b
example (a : ℝ) : a ≤ |a| := le_abs_self a
example (x : ℝ) : 0 < Real.exp x := Real.exp_pos x
example (a b : ℝ) (h : a < b) : Real.exp a < Real.exp b := Real.exp_lt_exp.mpr h
example (x : ℝ) : 0 ≤ Real.sqrt x := Real.sqrt_nonneg x
example : Real.log 1 = 0 := Real.log_one
example (n : ℕ) : n < n + 1 := lt_add_one n
example (m n : ℕ) : Nat.gcd m n ∣ m := Nat.gcd_dvd_left m n
example (s t : Finset ℕ) (h : s ⊆ t) : s.card ≤ t.card := Finset.card_le_card h
example (a b : ℝ) : min a b ≤ a := Std.min_le_left
```

\(j) şıkkının cevabı Mathlib'de değil, Lean'in temel kütüphanesindeki `Std` ad alanındadır. Arama içe aktarılan tüm adları dener.
:::

::: solution exr:srch-loogle-five
2026-12-15 tarihinde hizmet şu cevapları verdi.

| Olgu | Sorgu | İlk adım | Ad |
| --- | --- | --- | --- |
| (a) | `Real.exp (_ + _) = _` | 40 | `Real.exp_add` |
| (b) | `Real.log ?a < Real.log ?b ↔ _` | 25 | `Real.log_lt_log_iff` |
| (c) | `Nat.Prime ?p → ?p ∣ _ * _ → _` | 35 | `Nat.Prime.dvd_or_dvd` |
| (d) | `|?a - ?b| = |?b - ?a|` | 118 | `abs_sub_comm` |
| (e) | `?a ∣ ?b → 0 < ?b → ?a ≤ ?b` | 60 | `Nat.le_of_dvd`, `Int.le_of_dvd` |

\(b) şıkkında lemmanın $0 < x$ ve $0 < y$ hipotezleri vardır ve kalıp bunlardan söz etmez. (e) şıkkında kalıp, hipotezler başka sırayla geldiğinde de lemmayı bulur, çünkü Loogle bir hipotezi önermenin herhangi bir yerinde eşleştirir.
:::

::: solution exr:srch-guess-family
```lean
#check Real.add_one_lt_exp
#check Real.exp_pos
#check Real.exp_le_exp
#check Real.exp_lt_exp
```

```text
Real.add_one_lt_exp {x : ℝ} (hx : x ≠ 0) : x + 1 < Real.exp x
Real.exp_pos (x : ℝ) : 0 < Real.exp x
Real.exp_le_exp {x y : ℝ} : Real.exp x ≤ Real.exp y ↔ x ≤ y
Real.exp_lt_exp {x y : ℝ} : Real.exp x < Real.exp y ↔ x < y
```

\(a) şıkkında kesin biçim `lt` ekler ve hipotezi adın dışında tutar. (c) ve (d) şıklarında `↔`, sol tarafının adını taşır.
:::

::: solution exr:srch-rw-choose
Sunucuda `rw?` şunu yazdırdı:

```text
Try this:
  [apply] rw [NonUnitalNormedCommRing.mul_comm]
  -- no goals
```

Bu lemma, normlu halkalar için değişme kuralıdır. $\mathbb{R}$ böyle bir halka olduğu için uygulanır, ama normların hedefle ilgisi yoktur. Genel `mul_comm` kuralı aynı yeniden yazmayı yapar:

```lean
example (a b c : ℝ) : (a + b) * c = c * (a + b) := by rw [mul_comm]
```

Yeniden yazma sol tarafı `c * (a + b)` biçimine getirir ve `rw` hedefi sonra `rfl` ile kapatır.
:::

::: solution exr:srch-f1-steps
`exact?` araması beş lemmanın dördünü bulur. İkinci hedefte başarısız olur, çünkü bu olgu `Nat.factorial_pos` sonrasında bir aritmetik adımı ister.

```lean
open Nat

example (n : ℕ) : 0 < n ! := factorial_pos n
example (n : ℕ) : n ! + 1 ≠ 1 := by have := factorial_pos n; omega
example (m : ℕ) (h : m ≠ 1) : (Nat.minFac m).Prime := Nat.minFac_prime h
example (m : ℕ) : Nat.minFac m ∣ m := Nat.minFac_dvd m
example (p n : ℕ) (hp : 0 < p) (h : p ≤ n) : p ∣ n ! := dvd_factorial hp h
```

Üçüncü hedef için `exact?` `Nat.minFac_prime_iff.mpr h` yazdırdı. `Nat.minFac_prime` adı kurallardan çıkar ve daha kısadır.
:::

::: solution exr:srch-missing-style
Sabitlenmiş sürümde hedef üzerinde `exact?`, hedefi kapatamadığını bildirir. 2026-12-15 tarihinde `⊢ 0 < _ ^ 2 + _ + 1` Loogle sorgusu 447 bildirim arasında eşleşme bulmadı. Kareler toplamı $2(x^2 + x + 1) = (x + 1)^2 + x^2 + 1$ olur ve `nlinarith` bunu iki ipucundan bulur.

```lean
example (x : ℝ) : 0 < x ^ 2 + x + 1 := by
  nlinarith [sq_nonneg (x + 1), sq_nonneg x]

namespace F4

/-- In a strictly ordered commutative ring, `x ^ 2 + x + 1` is positive. -/
theorem sq_add_self_add_one_pos {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (x : α) : 0 < x ^ 2 + x + 1 := by
  nlinarith [sq_nonneg (x + 1), sq_nonneg x]

end F4
```

Ad, Kısım 6.5'teki `F4.sq_sub_self_add_one_pos` gibi sonucu soldan sağa okur.
:::

::: solution exr:srch-apply-read
Sunucudaki ilk on öneri, `a < b` ile şu hedefleri bırakır:

| | Öneri | Kalan hedefler | Doğru mu? |
| --- | --- | --- | --- |
| 1 | `Nat.add_lt_add` | `a ^ 2 < b ^ 2`, `1 < 1` | hayır |
| 2 | `Nat.add_lt_add_right` | `a ^ 2 < b ^ 2` | evet |
| 3 | `Nat.add_lt_add_iff_right.mpr` | `a ^ 2 < b ^ 2` | evet |
| 4 | `Nat.add_lt_add_of_lt_of_le` | `a ^ 2 < b ^ 2`, `1 ≤ 1` | evet |
| 5 | `Nat.add_lt_add_of_le_of_lt` | `a ^ 2 ≤ b ^ 2`, `1 < 1` | hayır |
| 6 | `Nat.add_lt_of_lt_sub` | `a ^ 2 < b ^ 2 + 1 - 1` | evet |
| 7 | `Nat.add_lt_of_lt_sub'` | `1 < b ^ 2 + 1 - a ^ 2` | evet |
| 8 | `Nat.lt_sub_iff_add_lt.mp` | `a ^ 2 < b ^ 2 + 1 - 1` | evet |
| 9 | `Nat.add_lt_iff_lt_sub_right.mpr` | `a ^ 2 < b ^ 2 + 1 - 1` | evet |
| 10 | `Nat.lt_sub_iff_add_lt'.mp` | `1 < b ^ 2 + 1 - a ^ 2` | evet |

1 ve 5 numaralı öneriler `1 < 1` yanlış hedefini bırakır. 2 numaralı öneri en kolay doğru hedefi bırakır.

```lean
example (a b : ℕ) (h : a < b) : a ^ 2 + 1 < b ^ 2 + 1 := by
  refine Nat.add_lt_add_right ?_ 1
  exact Nat.pow_lt_pow_left h two_ne_zero
```
:::

::: solution exr:srch-worked-exp
Bağlamda $1 + x > 0$ ve $1 + x < e^x$ hipotezi varken `exact?` `exact (Real.log_lt_iff_lt_exp h1).mpr h` yazdırdı. Lemma, $a > 0$ için $\ln a < b \leftrightarrow a < e^b$ önermesini verir.

```lean
example {x : ℝ} (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < x := by
  have h1 : 0 < 1 + x := by linarith
  have h := Real.add_one_lt_exp h0
  exact (Real.log_lt_iff_lt_exp h1).mpr (by linarith)
```

İspat, Kısım 6.6'daki beş adıma karşılık üç adımdır, çünkü $x \ne 0$ zaten `Real.add_one_lt_exp` lemmasının hipotezidir. `linarith`, $x + 1 < e^x$ önermesini $1 + x < e^x$ önermesine çevirir.
:::

::: solution exr:srch-unify
(a) `?a := a`, `?b := b`, `?c := c`.

(b) `?a := x`.

(c) Yok. Hedefin sol tarafı bir toplamdır, sonucun sol tarafı ise bir çarpımdır. İki taraf yer değiştirirse hedef `2 * x = x + x` olur ve `?a := x`.

(d) `?a := x`, `?b := y`.

(e) Yok. Sol taraflar `?y := 1 + x` verir, sonra `?y - 1` terimi `1 + x - 1` olur ve bu `x` terimi değildir.

Bağlamda her lemmanın ihtiyaç duyduğu hipotezler varsa arama (a), (b) ve (d) şıklarını, yer değiştirmeyle de (c) şıkkını kapatabilir. (e) şıkkını kapatamaz.
:::

::: solution exr:srch-words-translate
```lean
example {α β γ : Type*} (f : β → γ) (g : α → β) (hf : Function.Injective f)
    (hg : Function.Injective g) : Function.Injective (f ∘ g) :=
  Function.Injective.comp hf hg
example (p m n : ℕ) (hp : p.Prime) : p ∣ m * n ↔ p ∣ m ∨ p ∣ n :=
  Nat.Prime.dvd_mul hp
example (x : ℝ) : Real.sqrt (x ^ 2) = |x| := Real.sqrt_sq_eq_abs x
example (f g : ℝ → ℝ) (hf : Continuous f) (hg : Continuous g) :
    Continuous (fun x => f x + g x) :=
  Continuous.fun_add hf hg
```

Dört ad da `exact?` ile bulundu. (d) şıkkında `fun x => f x + g x` biçimi `Continuous.fun_add` adını verir. `Continuous.add` lemması aynı olguyu `f + g` için söyler.
:::

::: solution exr:srch-a1-fact
İlk sorgu, `Function.Injective ⇑?f ↔ Function.Surjective ⇑?f`, `cannot coerce to function ?f` hatasını verdi: kalıp `?f`'nin ne olduğunu söylemiyor. Sabitlerle yapılan sorgu, `LinearMap, Function.Injective, Function.Surjective, FiniteDimensional`, 2026-12-15 tarihinde 10 bildirim buldu ve bunların ikincisi bu olgudur. Önerme üzerinde `exact?` araması aynı lemmayı buldu.

```lean
example {K V : Type*} [Field K] [AddCommGroup V] [Module K V] [FiniteDimensional K V]
    (f : V →ₗ[K] V) : Function.Injective f ↔ Function.Surjective f :=
  LinearMap.injective_iff_surjective
```

Lemma `K` için yalnızca bir bölme halkası ister, bu yüzden A1'in önermesinden daha geneldir.
:::

::: solution exr:srch-time-imports
Aşağıdaki `#f4time` komutu, süreç içinde tek bir komutun süresini ölçer. Komutu üç aramalı bir dosyaya koyuyoruz, her içe aktarma için bir kez.

```text
import Mathlib.Order.Basic
open Lean Elab Command in
elab "#f4time " c:command : command => do
  let t0 ← IO.monoMsNow
  elabCommand c
  let t1 ← IO.monoMsNow
  logInfo m!"{t1 - t0} ms"

#f4time example (a b c : ℕ) (h : a ≤ b) : a + c ≤ b + c := by exact?
#f4time example (a b : ℕ) (h : a < b) : a ≤ b := by exact?
#f4time example (a b : ℕ) : a + b = b + a := by exact?
```

Sunucuda, yük altında, üç arama şu süreleri aldı:

| İçe aktarma | İlk arama | İkinci | Üçüncü |
| --- | --- | --- | --- |
| `Mathlib.Order.Basic` | 4.7 s | 0.08 s | 0.15 s |
| `Mathlib` | 120.9 s | 0.37 s | 2.6 s |

İlk arama, 1. adımın ağacını içe aktarılan tüm bildirimlerden kurar ve süreç boyunca geçerli global bir referans bu ağacı tutar. Sonraki aramalar aynı ağacı kullanır, bu yüzden yalnızca 2. ve 3. adımların bedelini öder. İkinci dosyanın üçüncü araması ikincisinden daha pahalıdır. Olası bir neden, Mathlib'deki pek çok lemmanın sonucunun `_ + _ = _ + _` biçiminde olması ve aramanın bunların her birini, iki tarafının yeri değiştirilmiş hâlleriyle de test etmesidir.
:::

::: solution exr:srch-generalize
$\mathbb{R}$ üzerindeki arama `two_mul_le_add_sq a b` yazdırdı. İspat yalnızca $(a - b)^2 \ge 0$ ve halka kurallarını ister, bu yüzden kesin sıralı bir değişmeli halkada çalışır.

```lean
theorem F4.two_mul_le_add_sq {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (a b : α) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by
  nlinarith [sq_nonneg (a - b)]

#check two_mul_le_add_sq
```

```text
two_mul_le_add_sq.{u} {R : Type u} [CommSemiring R] [LinearOrder R] [ExistsAddOfLE R] [MulPosStrictMono R]
  [AddLeftReflectLE R] [AddLeftMono R] (a b : R) : 2 * a * b ≤ a ^ 2 + b ^ 2
```

Mathlib bu lemmaya `F4` öneki olmadan aynı adı verir. Onun sınıfları bizimkilerden daha zayıftır: toplamaya göre tersleri olmayan bir değişmeli yarı halka ve birkaç sıralama sınıfı. Bu yüzden lemma $\mathbb{N}$ içinde de geçerlidir. Bizim ispatımız ise orada başarısız olur, çünkü orada $a - b$ gerçek fark değildir. Mathlib'in ispatı $(a - b)^2$ ifadesini kullanamaz. Genel bir sürüm daha çok emek ister ve kütüphane bu yüzden olguyu bir kez, tüm bu tipler için söyler.
:::

::: solution exr:srch-discrimination-tree
Arama, içe aktarılan her bildirimin tipini `forallTelescope` ile açar, böylece hipotezler yerel değişken olur ve yalnızca sonuç tutulur. `InitEntry.fromExpr` fonksiyonu sonucu bir etiket listesine çevirir: argüman sayısıyla birlikte baş sabit, sonra argümanların etiketleri sırayla. Her değişken ya da bilinmeyen, her terimle eşleşen `*` etiketini alır. Ağaç tembeldir: ilk arama ona ihtiyaç duyduğunda 6500 bildirimlik görevlerle kurulur ve süreç boyunca geçerli global bir referans onu sonraki aramalar için tutar.

Sonucu yalnızca `?p` olan bir lemmanın tek etiketi `*`'dır ve üç bilinmeyenli bir denklemin etiketleri `Eq * * *`'dır. Böyle bir lemma her hedef için aday olurdu. Kaynak bu iki biçimi ağaçtan çıkarır. Bunları ayrı bir listede tutar ve yalnızca ilk geçiş hiçbir şey bulmadığında dener.

Sonucu bir `↔` olan bir lemma ağaca üç kez girer. Bir kez, `↔` olan hedefler için olduğu gibi girer; `Iff.mp` ve `Iff.mpr` ile de birer kez, `↔`'nin bir tarafı olan hedefler için girer. Cevapta @exr:srch-exact-ten içindeki `Real.exp_lt_exp.mpr h` örneğindeki gibi `.mp` ya da `.mpr` görünür. Arama ayrıca kullanımdan kaldırılmış adları ve metaprogramlama adlarını dışarıda bırakır.
:::

::: solution exr:srch-history
Makale, Lean 3'teki `tidy` ve `simp` çeşitlerinin kullandıkları betiği ve lemmaları listeleyebildiğini söyler. İz, aramadan daha hızlı ve daha az kırılgandır, bu yüzden çağrı dosyada kendi yerine geçebilir [@mathlib2020].

Lean 4'te bu, tüm arama taktikleri için kuraldır. `exact?` taktiği bir `exact` satırı yazdırır, `apply?` ise kalan hedeflerle birlikte bir `refine` satırı yazdırır. `simp?` taktiği, kullandığı lemmaların listesiyle bir `simp only` çağrısı yazdırır:

```lean
example (a b : ℝ) : (a + b) * 0 + a = a := by simp?
```

```text
Try this:
  [apply] simp only [mul_zero, zero_add]
```

Kazanç Lean 3'tekiyle aynıdır: yazdırılan satırı kontrol etmek ucuzdur ve aramaya bağlı değildir. Kütüphanede sonradan yapılan bir değişiklik, aramanın dosyanızda başka bir lemma seçmesine yol açamaz. Sınır şudur: satır kütüphanenin adlarına bağlıdır. Bir lemmanın adı değiştiğinde ya da lemma kullanımdan kaldırıldığında satır bozulur, oysa `simp` çağrısı hâlâ çalışabilir. Ayrıca bir `simp only` listesi uzun ve okunması zor olabilir. Mathlib, listesiz `simp`'i bir ispatın son adımı olarak tutar ve başka yerlerde `simp only` ister, böylece simp lemmaları kümesindeki bir değişiklik daha az ispatı bozar.
:::
